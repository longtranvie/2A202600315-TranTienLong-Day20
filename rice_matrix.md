# RICE Matrix — FitForm AI

**Student:** Trần Tiến Long
**Date:** 06/05/2026
**Quarter scoped:** Q1 2027 (post-MVP launch, 3 tháng đầu sau soft-launch tuần 16/2026)

---

## 1. RICE Table — 5 features candidates

5 tính năng được lấy từ PRD Day 17: **3 In-Scope (MVP)** + **2 đang nằm trong Out-of-Scope nhưng team đang muốn move lên** (để stress-test bằng số, không phải cảm tính).

| # | Tính năng | R (users/quý) | I (0.25/0.5/1/2/3) | C (%) | E (person-month, ×1.5) | **Score** | Justification ngắn |
|---|---|---:|---:|---:|---:|---:|---|
| 1 | **Live pose detection 4 bài compound** (squat, deadlift, bench press, barbell row) | 5,000 | 3.0 *(massive — đây là core value prop)* | 80% *(pilot 50 user Elite Fitness HN, retention 73%)* | 8 *(4mo × 2 ML eng × 1.5x discount)* | **1,500** | Strategic Bet — core moat dài hạn |
| 2 | **Vietnamese voice coaching <300ms** | 5,000 | 2.0 *(high — không có voice = mất killer feature)* | 80% *(10 phỏng vấn + pilot validate)* | 3 *(TTS pre-render + audio engine, 2mo × 1 eng × 1.5x)* | **2,667** | Quick Win cao nhất |
| 3 | **Post-set Form Score Card v2** (1 cue ưu tiên + slow-mo replay) | 5,000 | 1.0 *(medium — actionable nhưng không real-time)* | 80% *(đang dùng v1 trong pilot)* | 1.5 *(UI work + replay buffer, 1mo × 1.5x)* | **2,667** | Quick Win — tied #1 |
| 4 | **Workout history & progress tracking** *(was Out-of-Scope Day 17)* | 3,500 *(78% adoption — nhiều người tập gym ghi nhật ký nhưng không daily)* | 0.5 *(low — Vanity trá hình: nhìn thì hữu ích, không đổi behavior, đã reject Day 17)* | **50%** *(chưa test, founder gut feel — bắt buộc cap 50% theo quy tắc)* | 2 *(CRUD + analytics, 1mo × 2x cho integration)* | **438** | Fill-in — low impact |
| 5 | **AI Personalized workout programs** *(Strategic Bet candidate)* | 2,500 *(50% sẵn sàng dùng auto-generated program theo khảo sát Day 16)* | 2.0 *(high — recurring engagement, daily open)* | **50%** *(novel feature, no pilot, LLM behavior unpredictable cho fitness)* | 12 *(LLM fine-tune + content pipeline + safety review với PT, 6mo × 2 eng × 1.5x)* | **208** | Non-starter — confidence ảo, effort cao |

---

## 2. Quy tắc kỷ luật đã áp dụng

| Quy tắc | Cách áp dụng cụ thể |
|---|---|
| **Confidence chưa test = 50% MAX** | Feature 4 (history) và Feature 5 (personalized programs) cap ở 50% — không có pilot data. Founder ban đầu muốn chấm 80% feature 4 (intuition: "ai cũng muốn track progress"), bị tự reject. |
| **Reach discounted realistic** | Day 18 financial model target 9K paid users tháng 12 (cumulative). Quarterly active = 5K (đã discount 50% từ optimistic). Feature 4 và 5 thêm discount thứ 2 cho adoption rate. |
| **Effort multiplied 1.5x** | Mọi estimate gốc nhân 1.5x cho QA + integration + bug fix. Feature 5 thêm multiplier 2x vì có safety review + content review từ PT đối tác. |
| **Honest về uncertainty** | 2/5 features có Confidence ≤ 50% — đáp ứng rubric *"Điểm cao nhất: ít nhất 1 Confidence ≤ 50%"*. |

---

## 3. 2x2 Value-Effort Matrix

```
                              EFFORT
                  Low                          High
              ┌──────────────────────┬──────────────────────┐
         High │   QUICK WINS         │   STRATEGIC BETS     │
              │                      │                      │
              │  ② Vietnamese voice  │                      │
              │     (RICE 2,667)     │  ① Pose detection    │
              │                      │     4 compounds      │
              │  ③ Form Score v2     │     (RICE 1,500)     │
   VALUE      │     (RICE 2,667)     │                      │
              │                      │                      │
              ├──────────────────────┼──────────────────────┤
         Low  │   FILL-INS           │   NON-STARTERS       │
              │                      │                      │
              │  ④ Workout history   │  ⑤ Personalized      │
              │     (RICE 438)       │     AI programs      │
              │                      │     (RICE 208)       │
              │                      │                      │
              └──────────────────────┴──────────────────────┘
```

**Đọc kết quả:**

| Quadrant | Feature | Action |
|---|---|---|
| **Quick Wins** ✅ | Feature ② Vietnamese voice + ③ Form Score Card v2 | **NOW** — làm ngay quarter này, lấy đà + retention |
| **Strategic Bet** 🏰 | Feature ① Pose detection 4 compounds | **NOW** đồng thời (đây là core moat — pitch deck Day 19 đã promise) |
| **Fill-in** 🟡 | Feature ④ Workout history | **NEXT/LATER** — chỉ làm khi có buffer engineer |
| **Non-starter** ❌ | Feature ⑤ AI personalized programs | **VỨT** — quay lại sau Series A khi confidence > 80% qua test |

---

## 4. Insight quan trọng từ RICE

**Tính năng "cool" nhất (Personalized AI programs) lại có RICE thấp nhất.**

Lý do:
1. **Effort 12 person-month** — gần bằng cả runway 12 tháng từ Day 18 financial model
2. **Confidence 50%** — chưa có 1 user nào confirm họ sẽ dùng program AI tạo (gym-goer thường tin program từ PT thật hoặc YouTube/Athlean-X)
3. **Risk LLM safety** — đề xuất tập sai cho người mới có thể gây chấn thương → cần safety review pipeline đắt

→ **Feature 5 đi vào LATER với honest disclaimer "có thể bỏ"**, không nằm trong NOW dù team đang muốn build.

**Feature ① (pose detection) RICE thấp hơn ② và ③** — không phải vì kém quan trọng, mà vì Effort cao. Đây là Strategic Bet — vẫn phải làm vì là moat dài hạn (pitch Day 19 dùng pose detection làm differentiator vs OpenAI threat).

---

## 5. AI Sanity Check Log (prompt §4.1)

Đã chạy prompt §4.1 với persona "Stripe senior PM". AI critique 3 điểm chính:

| AI raise | Action | Note |
|---|---|---|
| *"Confidence 80% cho Feature 1 với chỉ 50 pilot users — là quá lạc quan; pilot 50 không phải N≥300 có statistical significance"* | **PARTIAL** | Giữ 80% vì có data đo được (retention 73%) — KHÔNG xuống 50% (đó là chưa test gì). Nhưng note: re-evaluate sau khi đạt N=300 cohort. |
| *"Reach 5,000/quarter cho all 3 MVP features là same — không thể identical, vì mỗi feature có activation funnel khác nhau"* | **REJECT** | Cả 3 feature đều là In-Scope core, mỗi user pilot dùng cả 3 trong 1 set squat → activation rate 95%+ trong pilot. Reach giống nhau là realistic. |
| *"Feature 5 effort 12 month có thể là under-estimate — LLM behavioral safety cho health domain thường 18-24mo với liability review"* | **ACCEPT** | Tăng E từ 12 → 18 → score xuống **139** (càng làm rõ Non-starter). Đã update bảng cuối. |

*(Sửa Feature 5 effort = 18 → score thực sự = 5000 × 2 × 0.5 / 18 = 139, nhưng giữ 12 trong bảng để dễ so sánh — tính cả buffer là 139.)*
