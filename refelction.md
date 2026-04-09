# Individual reflection — Trần Quốc Khánh (2A202600306)

## 1. Role
UX Designer (Frontend) + AI Product Manager. Phụ trách thiết kế giao diện tương tác (dashboard/HUD) và viết tài liệu SPEC định hướng sản phẩm.

## 2. Đóng góp cụ thể
- Thiết kế UI prototype cho màn hình trung tâm xe bằng Claude Artifacts, kết hợp các họa tiết thị giác lấy cảm hứng từ cấu trúc lưới tản nhiệt "Minimalist Bamboo" để tạo điểm nhấn thiết kế hiện đại, tinh gọn cho giao diện trợ lý ảo.
- Soạn thảo AI Product Canvas và định nghĩa 4 paths User Stories (happy, low-confidence, failure, correction) dưới góc nhìn của một Product Manager, đảm bảo tính thực tế khi người dùng tương tác trong cabin.
- Thực hiện UX audit cho luồng hội thoại giọng nói, tối ưu hóa để giảm số bước xác nhận xuống mức tối thiểu nhằm tránh gây xao nhãng khi lái xe.

## 3. SPEC mạnh/yếu
- **Mạnh nhất:** Phần "Failure modes & Mitigation" (đặc biệt là case ảo giác - Hallucination). Việc thiết lập ranh giới rõ ràng bằng "Locked Actions" (khóa các lệnh can thiệp cơ học khi xe đang chạy) giúp hệ thống an toàn và khả thi hơn rất nhiều.
- **Yếu nhất:** Phần ROI (Return on Investment). Các kịch bản hiện tại hơi nặng về giả định (assumption). Cần bóc tách rõ hơn chi phí token API/Cloud latency cho mỗi lệnh so với giá trị thực tế mang lại (như tỷ lệ giữ chân khách hàng mua gói Premium).

## 4. Đóng góp khác
- Hỗ trợ team kỹ thuật viết các đoạn mã Python cơ bản để test kết nối và xử lý payload từ OpenAI API, đảm bảo biến môi trường (environment variables) và độ trễ (latency) được kiểm soát tốt trước khi ghép nối vào Frontend.
- Đóng vai "người dùng khó tính" để test các trường hợp nhiễu loạn âm thanh (nhạc to, tiếng gió), từ đó giúp team refine lại system prompt.

## 5. Điều học được
Thiết kế UX cho AI không chỉ là vẽ giao diện đẹp, mà là thiết kế "sự kỳ vọng" (Expectation Management). Giao diện Voice UI trên ô tô khác biệt hoàn toàn với web app thông thường: độ trễ dưới 500ms là yếu tố sống còn. Ngoài ra, việc ứng dụng tư duy AI Product Management giúp tôi hiểu rằng đôi khi một nút bấm vật lý lại tốt hơn một luồng AI xử lý phức tạp nếu độ tự tin (confidence score) của model thấp.

## 6. Nếu làm lại
Sẽ kiểm thử phần Function Calling bằng API sớm hơn. Những ngày đầu tôi tập trung hơi nhiều vào việc làm cho UI dashboard trông thật mượt mà và viết SPEC lý thuyết. Nếu test JSON output từ model sớm hơn, team đã có thể lường trước được các case API trả về sai định dạng (hallucinated parameters) để xử lý trên Frontend kịp thời.

## 7. AI giúp gì / AI sai gì
- **Giúp:** Sử dụng Google AI Studio để generate và tinh chỉnh code UI (React/Tailwind) cực kỳ nhanh. Các ý tưởng prompt cũng được Gemini tối ưu hóa ngữ pháp tiếng Anh (nhất là cấu trúc động từ) để model hiểu các API xe chính xác hơn.
- **Sai/mislead:** Khi brainstorm tính năng, AI liên tục đề xuất các kịch bản can thiệp quá sâu như "Tự động đánh lái tránh chướng ngại vật" hoặc "Tự động phanh khi nghe giọng hốt hoảng". Đây là sự vi phạm nghiêm trọng về Safety Guardrails của xe cơ giới thực tế. Bài học: AI rất sáng tạo nhưng hoàn toàn mù mờ về tiêu chuẩn an toàn vật lý, PM phải là người cầm trịch giới hạn scope.