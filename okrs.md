# OKRs — FitForm AI — Q1 2027

**Student:** Trần Tiến Long
**Date:** 06/05/2026
**Quarter:** Q1 2027 (Jan-Mar) — quý đầu tiên sau public launch
**Quy tắc nghiêm:** OKR là *la bàn*, không phải KPI. Aspirational target — sweet spot 70%, không phải 100%.

---

## OBJECTIVE

> **"Trở thành AI PT trong túi áo mà gym-goer Việt Nam tin tưởng — giúp họ tự sửa form như có PT thật đứng cạnh."**

*Định tính, ngắn, nhớ được. Match với vấn đề ở cột NOW: voice coaching realtime + form correction + 8 bài compound coverage. Tránh tech jargon ("model accuracy", "latency").*

---

## KEY RESULTS

### KR1 — **LEADING** (User behavior — predict future)

> **35% new users đạt First Form Correction Achievement trong 28 ngày đầu (cohort tuần 1-6 sau launch).**

| Mục | Chi tiết |
|---|---|
| **Định nghĩa hành vi** | User nhận voice cue → thay đổi tư thế trong ≤2 reps tiếp theo → form score 3 reps sau cao hơn 3 reps trước trung bình ≥15 điểm |
| **Cách đo** | Pipeline: cue event → rep delta detection → score delta calc → cohort aggregation. Cross-validate hàng tháng với PT chấm 50 sample (chống game metric). |
| **Ngưỡng 70% sweet spot** | 25% (= 70% × 35%) — vẫn pass thresh validate sản phẩm hoạt động |
| **Ngưỡng 100% (aspirational)** | 35% — đạt thì set Q2 lên 50% |
| **Vì sao đây là Leading** | Predict D30 retention 6-8 tuần sau — nếu user đạt First Correction thì 73% sẽ retain (pilot data Elite Fitness) |

### KR2 — **LAGGING** (Business outcome — confirm result)

> **MRR đạt 250M VND end of Q1, tăng 65% so với Q4 2026 baseline (151M).**

| Mục | Chi tiết |
|---|---|
| **Logic số** | Day 18 Base scenario: Q1 2027 cumulative = 2,500 paid users × ARPU 99K = 247.5M MRR ≈ 250M |
| **Ngưỡng 70% sweet spot** | 175M MRR — vẫn cover fixed cost 175M Day 18 → break-even |
| **Ngưỡng 100%** | 250M — buffer 75M cho marketing/hire R&D |
| **Vì sao đây là Lagging** | Số tiền thật chảy vào tài khoản. KR1 đúng → 8 tuần sau KR2 đúng. |

### KR3 — **QUALITY** (Bảo vệ growth bền vững)

> **Sean Ellis Test ≥ 40% "Very disappointed" if app disappeared — tested ở Tuần 6 cohort, AND monthly churn ≤ 6%.**

| Mục | Chi tiết |
|---|---|
| **Sean Ellis methodology** | Survey toàn bộ active user tuần 6, hỏi "How would you feel if you could no longer use FitForm AI?" — 4 lựa chọn: Very disappointed / Somewhat / Not / N/A |
| **Ngưỡng 70% sweet spot** | Sean Ellis 28% (= 70% × 40%) — vẫn signal có PMF nascent |
| **Ngưỡng 100%** | 40% (Superhuman benchmark — confirmed PMF) |
| **Churn floor** | ≤6% monthly = Day 18 Base scenario assumption. >6% = unit economics gãy. |
| **Vì sao đây là Quality** | Bảo vệ chống "vanity growth" — có thể MRR đạt nhờ marketing rồi user churn ngay → KR1 và KR2 đẹp nhưng business chết. KR3 catch sớm. |

---

## Self-check rubric (bảng tổng hợp)

| Tiêu chí | Status |
|---|:---:|
| Objective định tính, không số | ✅ |
| Objective truyền cảm hứng (founder muốn đọc to mỗi sáng) | ✅ "AI PT trong túi áo mà gym-goer VN tin tưởng" |
| 3 KR đủ Leading + Lagging + Quality | ✅ |
| Mỗi KR có số cụ thể | ✅ 35% / 250M / 40% + 6% |
| KR aspirational (~70% sweet spot rõ ràng) | ✅ Mỗi KR có 70% threshold riêng |
| Ngôn ngữ business, không tech jargon | ✅ Không có "model", "accuracy", "API", "latency" |
| Một VC đọc 4 dòng đoán đúng business model | ✅ B2C subscription fitness app, retention-driven, target VN gym-goer |

---

## AI Critique Log (prompt §4.3 — Startup advisor critique)

| AI raise | Action | Note |
|---|---|---|
| *"KR1 hành vi quá technical — VC không hiểu 'First Form Correction Achievement'. Should be plain English."* | **PARTIAL** | Giữ tên hành vi (vì define rõ trong Day 17 Aha Moment) NHƯNG thêm 1 câu plain English ngay sau: "tức là user đã sửa được tư thế ít nhất 1 lần trong 3 buổi đầu". |
| *"KR2 65% growth Q-on-Q feels low for 'aspirational' — typical Seed-stage SaaS targets 100-200% Q1 growth"* | **REJECT** | Day 18 Base scenario là defensible numbers, không inflate. Aspirational 100% Q1 = unrealistic vì khách Việt Nam B2C fitness slower adoption hơn US SaaS. KR2 "stretch but believable" hơn "set 200%, miss → demoralize team". |
| *"KR3 thiếu retention curve KR — should add D30 retention threshold"* | **REJECT** | Sean Ellis Test + monthly churn covered nhau (churn 6% = 71% D30 ≈ retention curve). Add D30 = redundant, vi phạm rule "3 KR per Objective sweet spot". |
| *"Objective dùng 'AI PT trong túi áo' — clever nhưng tagline marketing, không phải Objective"* | **REJECT** | Objective Google Chrome ("Be the world's best browser") cũng tagline-style — đây là pattern OK miễn là KR backing đủ rigorous. AI gợi ý "Increase active fitness users in Vietnam" — generic, vô hồn, founder không nhớ được. |
| *"KR2 250M MRR cần liên kết tới Series A milestone"* | **ACCEPT** | Thêm note: 250M MRR Q1 → 650M Q4 → đạt Series A trigger threshold (Day 19 pitch promise) |

**Decisions: 1 PARTIAL + 1 ACCEPT + 3 REJECT** — không follow AI mù quáng, mỗi reject có lý do rõ ràng.
