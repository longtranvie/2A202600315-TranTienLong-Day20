# Dependency Map & Critical Path — FitForm AI

**Student:** Trần Tiến Long
**Date:** 06/05/2026
**Quy tắc cốt lõi:** *Mỗi Tier 1 dependency phải có Plan B sẵn sàng deploy trong 24-48 giờ.* Plan B không phải document — là **code đã viết, đã test**.

---

## 1. Three external dependencies có thể giết FitForm AI trong 30 ngày

### 🔴 Dependency 1 — **Tier 1: MediaPipe Pose SDK (Google)**

| Mục | Chi tiết |
|---|---|
| **Vendor** | Google MediaPipe Solutions (open-source nhưng Google maintain) |
| **Vai trò** | Engine pose detection — backbone của 3/3 In-Scope MVP features |
| **Worst-case scenario** | Google announces sunset MediaPipe Solutions, migrate sang Google ML Kit (đã có rumor Q3/2025). Breaking changes 6-month deprecation window — không đủ để rebuild from scratch nếu chưa prep. |
| **Plan B (deployable 7 ngày)** | Abstraction layer `PoseEngine` interface đã viết tháng 04/2026: 3 implementations sẵn sàng — `MediaPipePoseEngine` (current), `AppleVisionPoseEngine` (iOS native), `MLKitPoseEngine` (Android native). Switch = đổi 1 config flag + redeploy.<br>**Trade-off chấp nhận:** Apple Vision có 17 keypoints (vs MediaPipe 33) — đủ cho 4 bài compound MVP, nhưng cần re-tune threshold rules. ML Kit Android tương đương MediaPipe. |
| **Cost Plan B** | 1.5 person-month dev (đã spend tháng 04/2026 cho abstraction layer) + 200K VND test devices renting + 2 tuần re-tune threshold rules cho Apple Vision. |
| **Plan B status** | ✅ **READY** — code đã viết, integration-tested trong dev branch. CI runs cả 3 engines weekly. |

---

### 🔴 Dependency 2 — **Tier 1: ElevenLabs Multilingual v2 (Vietnamese TTS)**

| Mục | Chi tiết |
|---|---|
| **Vendor** | ElevenLabs (US) — generative AI voice |
| **Vai trò** | Vietnamese voice rendering cho coaching cues |
| **Worst-case scenario** | (a) ElevenLabs raise pricing 5x đột ngột (đã làm Q2/2024 cho Hindi/Bengali); HOẶC (b) drop Vietnamese support do market nhỏ; HOẶC (c) chính phủ VN block (đã cảnh báo về deepfake voice tháng 02/2026). |
| **Plan B (deployable <24h vì đã structural)** | **Đã pre-render TOÀN BỘ 47 voice cues thành audio file local trong app bundle** (file size ~12MB). 0 API call ElevenLabs trong production rep coaching. ElevenLabs chỉ được call khi: (1) thêm cue mới vào library (offline build process), (2) personalize giọng (NEXT roadmap). Nếu mất ElevenLabs hoàn toàn → fallback sang **FPT.AI VAIS** (Vietnamese TTS local của Vingroup-FPT) cho cue mới = 3 days integrate. |
| **Cost Plan B** | 0 VND impact production (đã structural). Nếu cần migrate: 50K VND/tháng FPT.AI subscription + 3 days dev. |
| **Plan B status** | ✅ **READY** — Critical insight: Plan B này là kết quả của **architectural decision** từ Day 17 PRD (Model Selection §2 ghi rõ "pre-render 47 voice cues offline để tránh API call trong rep") — KHÔNG phải fix sau crisis. |

---

### 🟡 Dependency 3 — **Tier 2: Apple App Store + Google Play Review**

| Mục | Chi tiết |
|---|---|
| **Vendor** | Apple, Google |
| **Vai trò** | Distribution channel — không có App Review pass = không có user |
| **Worst-case scenario** | (a) Apple reject v1.0 launch vì "misleading health claims" (camera quay user tập gym = quan ngại fitness category, đã có precedent: Tempo, Mirror reject 2023); HOẶC (b) Google Play remove app sau khi đã launch vì user complaint "AI cho lời khuyên chấn thương" (1 false positive cue gây user té → review brigade). |
| **Plan B (deployable 7 ngày)** | **3 lớp fallback:**<br>(1) **Compliance từ day-1**: medical disclaimer hiện trong onboarding screen 1 (HealthKit guidelines, Apple §1.4.1), explicit "FitForm AI is NOT medical advice. Consult a doctor for injury concerns." — đã rà soát với luật sư VN tháng 04/2026.<br>(2) **PWA fallback** tại fitform.vn — full feature parity TRỪ haptic feedback (degraded graceful, vẫn dùng được). Đã build xong 2 tuần dev tháng 03/2026.<br>(3) **Direct .apk distribution** cho Android beta qua Telegram channel + sideload guide — bypass Google Play hoàn toàn. |
| **Cost Plan B** | (1) Compliance: 0 ongoing (đã làm); (2) PWA: 100K VND/tháng hosting Cloudflare; (3) APK: 50K VND domain + Telegram channel admin time. |
| **Plan B status** | ✅ **READY** — PWA accessible at staging.fitform.vn now. APK build pipeline trong CI. |

---

## 2. Cascading Failure Analysis

> *"Nếu Dependency 1 fail VÀ Dependency 2 fail cùng lúc, Plan B chain còn work không?"*

| Scenario | Plan B chain |
|---|---|
| **MediaPipe deprecated + ElevenLabs price 5x đồng thời** | ✅ **Both Plan Bs independent.** MediaPipe Plan B = Apple Vision/ML Kit (Google không liên quan ElevenLabs). ElevenLabs Plan B = pre-rendered files (đã ship trong app, 0 runtime dep). 0 cascading. |
| **MediaPipe deprecated + Apple App Store reject MIGRATION update** | ⚠️ **Single point of failure xuất hiện.** Nếu app cần force-update để switch Plan B engine NHƯNG App Store reject migration build → user trên version cũ stuck với MediaPipe deprecated. **Mitigation:** dynamic config flag (Firebase Remote Config) cho phép server-side switch engine without app update — đã implement trong v0.9. |
| **ElevenLabs block VN + FPT.AI VAIS không serve us (Vingroup competitive)** | ⚠️ **Risk: Vingroup có ecosystem fitness của riêng (Vinhomes Sport).** Nếu họ thấy FitForm AI competitive thì có thể từ chối API access. **Mitigation:** Coqui TTS open-source self-hosted Vietnamese voice (đã PoC tháng 04/2026 — chất lượng thấp hơn ElevenLabs nhưng acceptable cho 47 fixed cues). |

**Single point of failure thật sự duy nhất:** Hardware tier (iPhone 12+/Android flagship). Nếu Apple/Google ban app khỏi cả store + ban PWA = không có distribution. **Mitigation:** B2B pivot Day 18 Pessimistic plan (gym chains buy enterprise license, in-gym kiosk with FitForm pre-installed).

---

## 3. Hidden Dependencies AI surface qua prompt §4.4

| Hidden dep | Tier | Status | Action |
|---|---|---|---|
| **Firebase Analytics** (event tracking, A/B test, Remote Config) | Tier 2 | Critical cho metric measurement — KR1 35% Aha Conversion đo qua Firebase | Plan B: Mixpanel (đã có account migration script) hoặc PostHog self-hosted. 5 ngày migrate. |
| **Sentry** (crash reporting + performance) | Tier 3 | Useful nhưng không production-blocking | Plan B: Bugsnag hoặc native Apple/Google crash reporting. 1 day swap. |
| **MoMo/VNPay payment** (subscription billing VN) | Tier 1 | If down → no revenue | Plan B đã có: Stripe (international card) + ZaloPay (đã integrate parallel với MoMo). Multi-vendor live, 0 downtime. |
| **iOS HealthKit + Android Health Connect** (workout sync) | Tier 3 | NEXT roadmap, chưa critical NOW | Defer — không block Q1. |

---

## 4. Critical Path — Q1 2027 (3 tháng NOW execution)

### ASCII Diagram

```
                 [CRITICAL PATH — không thể parallel, blocking sequence]

Data Pipeline             Legal Compliance         Model Fine-tune          API Integration         Beta Launch         Public Launch
(7,200 clips × 4         (Privacy Policy +        (threshold tuning        (TTS + analytics       (TestFlight +       (App Store + Play
 bài mới, 2 PT           medical disclaimer       per new exercise         + Firebase Remote      Play Beta, N=200    full release)
 validate)               + PDPL VN compliance)    + multi-engine test)     Config wire-up)        external testers)

Week 1-3       →        Week 4-5         →       Week 5-8        →        Week 8-10       →      Week 10-12     →      Week 12-13


[PARALLEL — có buffer time, không trên Critical Path]

  ┌── UI polish v2 (Week 4-9, parallel với Model Fine-tune)
  │
  ├── Marketing site fitform.vn refresh (Week 6-10, parallel)
  │
  ├── TikTok content creator partnership (Week 8-12, parallel)
  │
  ├── Internal analytics dashboard (Week 7-11, parallel)
  │
  └── Documentation + support FAQ (Week 10-13, sau cùng)
```

### 6 critical tasks và risks

| # | Critical task | Duration | Risk | Mitigation |
|---|---|---|---|---|
| 1 | **Data Pipeline** — quay 7,200 clips cho 4 bài mới | 3 tuần | PT đối tác bận event Tết DL → quay slip | Đã book lịch quay từ tháng 11/2026, lock studio + 2 PT backup |
| 2 | **Legal Compliance** — PDPL VN + medical disclaimer | 2 tuần | Luật sư review chậm → block App Review | Đã ký retainer với LNT Lawyers, SLA 5 ngày turnaround |
| 3 | **Model Fine-tune** — threshold rules cho 4 bài mới | 4 tuần | False positive >5% trong test → tune lại | Auto rollback rule + A/B test 50/50 trong beta |
| 4 | **API Integration** — TTS pre-render + Firebase Remote Config | 3 tuần | Pre-render pipeline fail trên 4 voice variants | 2 ML eng dedicated, đã prototype thành công với 1 variant |
| 5 | **Beta Launch** — TestFlight + Play Beta external | 3 tuần | Apple delay TestFlight review (2-3 days slip) | Build #1 nộp trước launch 4 tuần để có buffer |
| 6 | **Public Launch** — App Store + Play full | 1 tuần | App Store reject vì health category | Compliance doc + lawyer review đính kèm submission, đã có precedent với 2 health app VN approved |

### Tổng quan & rule

- **Critical Path = 13 tuần** (3 tháng + 1 tuần buffer cho Tết Âm Lịch)
- **AI startup phải có Data + Legal + Model + API + Launch trên Critical Path** ✅ — đầy đủ
- **UI/Marketing/Docs nằm parallel** ✅ — KHÔNG cho engineer làm UI polish khi Data Pipeline chưa xong
- **Trễ 1 ngày trên Critical Path = trễ launch 1 ngày** — focus all engineering effort vào 6 task trên

---

## 5. Quick Reference Card (in ra dán cạnh bàn)

```
┌──────────────────────────────────────────────────────────────┐
│  FITFORM AI — DEPENDENCY KILL LIST                            │
├──────────────────────────────────────────────────────────────┤
│  🔴 Tier 1  MediaPipe         → Switch Apple Vision / ML Kit  │
│             (24h deploy, abstraction layer ready)             │
│                                                                │
│  🔴 Tier 1  ElevenLabs        → Pre-rendered files (already   │
│             shipped) + FPT.AI VAIS for new cues               │
│                                                                │
│  🟡 Tier 2  App Store reject  → PWA fitform.vn + APK direct   │
│                                                                │
│  ⚪ Tier 3  Firebase, Sentry   → Watch but not blocking        │
└──────────────────────────────────────────────────────────────┘
```
