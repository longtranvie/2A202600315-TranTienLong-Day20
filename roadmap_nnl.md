# Roadmap Now / Next / Later — FitForm AI

**Student:** Trần Tiến Long
**Date:** 06/05/2026
**Quy tắc nghiêm:** Mỗi ô là **vấn đề** (problem), không phải tính năng. **KHÔNG ngày tháng** — chỉ thứ tự ưu tiên.

---

## NOW

> *Đang code quý này — Q1 2027 (3 tháng đầu sau soft-launch).*

**Vấn đề 1 — Voice cue tiếng Việt còn delay vào giờ peak Bluetooth gym đông**
**Đang code:** Pre-render toàn bộ 47 voice cues thành audio file local trong app bundle (không API call runtime); thêm caching layer cho TTS động; certify với 3 dòng bone-conduction headphones phổ biến tại VN (Shokz OpenRun, Soundcore AeroFit).
*Evidence:* 30% pilot users phản hồi voice cue có delay 400-500ms vào giờ peak (19h-21h Elite Fitness HN — gym đông + nhiều Bluetooth interference). Đây là **mất "as if PT đứng cạnh" feel** — phá killer feature.

**Vấn đề 2 — Sau set, user xem form score nhưng không biết phải sửa gì cụ thể trong set tiếp theo**
**Đang code:** Form Score Card v2 — chỉ hiện **1 cue ưu tiên duy nhất** (không phải list 5 lỗi); 3-second slow-mo replay của rep tệ nhất; 1 prescriptive instruction cho set sau ("Set sau, focus thở ra mạnh khi đẩy lên — sẽ giúp giữ thẳng lưng").
*Evidence:* PT đối tác Phạm Quốc Thái review pilot data: user xem dashboard 3 lỗi cùng lúc → cognitive overload → set sau không cải thiện. 1 cue/set = behavior change rõ rệt.

**Vấn đề 3 — 4 bài compound chưa cover hết workout split phổ biến VN, gym-goer phải tắt app khi tập bài 5+**
**Đang code:** Mở rộng pose-detection từ **4 → 8 bài** với cùng pose-tuning quality bar (pull-up, lunge, romanian deadlift, dumbbell shoulder press). Thêm 600 video × 4 bài mới × 3 variants (correct/error-A/error-B) = 7,200 clips, validate với 2 PT NSCA-CPT.
*Evidence:* Pilot data: trung bình 1 buổi tập = 5.3 bài. Khi user tắt app cho 1.3 bài còn lại → habit gãy → D7 retention drop 18%.

---

## NEXT

> *3-6 tháng sau khi NOW xong — Q2-Q3 2027.*

**Vấn đề 4 — Khi gym đông giờ peak, multi-person trong frame phá pose tracking**
**Sẽ làm:** Person-of-interest tracking — onboarding lần đầu yêu cầu user "đứng trong khung hình 3 giây" → MediaPipe Face ID + body proportions lock vào user đó, ignore all other bodies in frame. Đã test prototype với 87% accuracy trong 3-person frame.
*Evidence:* Workshop 4 Dependency analysis xác định đây là Tier-2 risk; pilot data có 12% buổi tập bị "tracking lost" do người đi qua.

**Vấn đề 5 — Pilot users muốn upsell "PT thật review video sau" để confirm AI không miss lỗi**
**Sẽ làm:** Async PT review marketplace — 5K VND/tuần (1 video/tuần được PT chứng chỉ chấm trong 24h). Build thành 2-sided platform: 50 PT đối tác Elite/California Fitness onboarded từ MOU 04/2026.
*Evidence:* 23/50 pilot users hỏi: "Có ai chấm form thật không, AI có miss không?". Price ladder validate qua 12 phỏng vấn — 5K VND/tuần là sweet spot (3K quá rẻ → không nghiêm túc; 10K quá đắt → quay lại PT 200K/buổi).

**Vấn đề 6 — User tập home gym (không gương) muốn check form từ angle phía sau, phone chỉ chụp 1 góc**
**Sẽ làm:** Multi-angle support — iPhone + iPad concurrent tracking qua Bluetooth handshake (research feasibility); HOẶC fallback dùng Apple Watch IMU (gyroscope + accelerometer) làm second-angle proxy.
*Evidence:* 31% TAM tập tại nhà (Day 16 Customer Segment), nhưng pilot all 50 user đều ở gym thương mại. Gap chưa được test.

---

## LATER

> *6-18 tháng — vision dài hạn. **Có thể bỏ** nếu evidence không support.*

**Vấn đề 7 — User muốn AI tạo personalized program theo goal + history + current strength level**
**Có thể làm:** LLM-based program generation (Claude/GPT-4 fine-tuned trên fitness curriculum) với mandatory PT safety review trước khi ship cho user.
**Lý do có thể bỏ:** (1) Strong Lifts + Stronger by the Day đã chiếm thị trường program-gen — defensibility yếu; (2) FitForm có thể defensible chỉ ở real-time form coaching (không cần program generation); (3) Liability cao — program AI sai cho user mới có thể gây chấn thương; (4) RICE Workshop 1 cho score 208 — Non-starter quadrant.

**Vấn đề 8 — Gym-goer muốn check cardio form (chạy bộ, đạp xe) ngoài compound lifts**
**Có thể làm:** Retrain pose detection cho motion patterns khác (running gait analysis, cycling cadence + posture).
**Lý do có thể bỏ:** (1) Đối tác chiến lược của FitForm là gym chains (Elite, California Fitness) — họ bán cardio class với HLV thật, FitForm cardio = cannibalize positioning, có thể vỡ MOU; (2) TAM cardio nhỏ hơn weight training tại VN (gym thương mại VN 73% revenue đến từ weight training); (3) Cần dataset hoàn toàn mới (running biomechanics ≠ squat biomechanics).

---

## Insight quan trọng

**Tại sao NOW chỉ có 3 vấn đề?**
Tránh load engineer quá tải — 3 vấn đề × ~2 person-month = 6 person-month workload, vừa khít với 2 ML eng + 2 mobile eng × 3 tháng = 12 person-month total (50% buffer cho bug + integration).

**Tại sao 8 bài compound (NOW Vấn đề 3) chứ không phải 47 như pitch Day 19?**
Pitch Day 19 hứa "47 exercise library" là LATER vision (12 tháng). NOW = 8 bài cover 80% workout split phổ biến. Roadmap honest hơn pitch — nhưng pitch không sai (Day 19 nói 47 → 120 ở M12, tức là tới M12 mới đạt 47, không phải Q1).

**Tại sao "PT thật review" trong NEXT, không phải LATER?**
Có signal mạnh (23/50 pilot users đã hỏi) + revenue stream rõ ràng (5K VND/tuần × 9K user = 45M MRR thêm). Đây là Strategic Bet thứ 2 (sau pose detection) — Day 18 financial model chưa tính revenue stream này, nên đây là upside.
