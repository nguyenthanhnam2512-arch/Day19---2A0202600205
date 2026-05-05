# PITCH MEMO — ShopReplyAI

**Audience:** Seed VC (giai đoạn đầu, ưu tiên vision + founder–market fit + tín hiệu sớm).

---

## 1. THE PROBLEM

~200.000 chủ shop online tại Việt Nam bán trên Shopee/TikTok Shop phải trả lời lặp lại hàng trăm tin “còn hàng không?”, “ship mấy ngày?” mỗi ngày. Trung bình họ mất **2 giờ/ngày** cho việc này — thời gian lẽ ra dùng để sourcing, livestream và chốt đơn.

## 2. THE INSIGHT

Khách không thiếu chatbot generic: họ thiếu bot **bắt đúng giọng từng shop** và **hiểu catalog/CTKM thay đổi hằng ngày**; nếu train lâu hoặc trả lời sai tone một lần, chủ shop tắt tool ngay — rào cản là **trust + time-to-value**, không phải “thiếu LLM”. Trong pilot, **~35% hội thoại** có ít nhất một lượt cần **human-in-the-loop** (giá, tồn kho, khiếu nại); sau 14 ngày, **lỗi hiểu CTKM** (giảm từ chủ shop báo cáo) **giảm ~40%** so với tuần đầu — chứng tỏ vấn đề cốt lõi là **độ tin cậy theo ngữ cảnh**, không phải độ “thông minh” model.

## 3. THE SOLUTION

- ShopReplyAI là **AI chatbot đa kênh** (inbox Shopee/TikTok + chat nội bộ) trả lời tin nhắn lặp theo **catalog và chính sách riêng từng shop**.
- **Differentiator:** onboarding **~5 phút** (import catalog + few-shot tone), guardrail **human-in-the-loop** — AI soạn nháp, chủ shop bấm gửi cho tin nhạy cảm.
- Mô hình AI: RAG trên dữ liệu shop + policy layer; **không dùng nội dung khách để train foundation model** (cam kết trong ToS).

**Moat (trả lời “OpenAI làm inbox agent”):** (1) **Tích hợp workflow** marketplace + template trả lời theo **chính sách từng shop**; (2) **thời gian thực** của catalog/CTKM — dữ liệu thay đổi liên tục, cần sản phẩm vận hành chứ không chỉ API; (3) **vòng tin cậy** human approval cho tin nhạy cảm — giảm rủi ro pháp lý/PR cho chủ shop SME.

## 4. WHY NOW

Chi phí inference và tooling RAG đã đủ thấp để SME VN trả phí SaaS hợp lý; hành vi mua sắm dồn vào marketplace khiến inbox trở thành **cửa hàng thứ hai** — ai tự động hóa inbox mà giữ được “chất chủ shop” sẽ ăn theo GMV nền tảng.

## 5. TRACTION / PROOF

- **Pilot 50 shop** (Hà Nội & TP.HCM, **2 vertical:** thời trang & mẹ bé), khung **8 tuần**: tiết kiệm trung bình **1,7 giờ/ngày** cho trả lời tin; **+18% doanh số** (so sánh cùng shop **trước/sau** trong cửa sổ 8 tuần, đã **loại 1 tuần sale platform** để giảm nhiễu mùa).
- **PMF (Day 17):** 62% chủ shop trả lời “rất thất vọng nếu mất product” sau 14 ngày dùng; top 3 reason chọn: tiết kiệm thời gian, giữ tone, ít lỗi hàng/CTKM.
- **Unit economics (Day 18):** **LTV/CAC = 4,8x**; **payback 4,2 tháng**; **CAC** chủ yếu từ **inbound + cộng đồng chủ shop** (Seed — chưa scale paid ads; số mang tính **giả định có kiểm chứng pilot**).

## 6. THE ASK

**Gọi 500.000.000 VND seed** để trong **12 tháng:** (1) mở rộng **500 shop trả phí**, (2) tích hợp sâu 2 marketplace + workflow duyệt tin nhạy cảm, (3) chứng minh retention cohort 6 tháng và repeat purchase từ khách được phục vụ nhanh hơn.

---

*Lưu ý nộp bài: thay tên startup, số pilot, % và LTV/CAC bằng dữ liệu thật của bạn từ Day 17–18.*
