# Đặc tả Yêu cầu Phần mềm (SRS) — Web App Luyện Nói Tiếng Anh AI

## 1. Tổng quan & Mục tiêu

Xây dựng Web App (Mobile-first PWA) giúp mọi người luyện giao tiếp tiếng Anh 1-1 với AI, đặc biệt tối ưu cho người **mất gốc hoàn toàn (A0)**. Ứng dụng chạy mượt trên cả PC và điện thoại (iOS Safari, Android Chrome).

## 2. Tác nhân (Actors)

- **Learner (Người học):** Tương tác qua trình duyệt web/PWA để luyện nói, nghe phản hồi và lưu từ vựng.
- **AI Brain (`gemini-4-hydrogen`):** Nhận audio/text, hiểu ngữ cảnh (bao gồm tiếng Việt) và trả về JSON cấu trúc.
- **TTS Engine (`gemini-3.8-flash-lite-tts`):** Chuyển câu trả lời tiếng Anh thành giọng nói tự nhiên.
- **Supabase (Auth & DB):** Quản lý tài khoản, lịch sử hội thoại và sổ từ vựng.

## 3. Danh sách Ca sử dụng (Use Cases)

| Mã UC         | Tên Ca sử dụng                            | Mô tả                                                                                                                                                                                                                                        |
| :------------- | :------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **UC01** | Chọn ngữ cảnh & Cấp độ                 | Chọn chủ đề Roleplay (Chào hỏi, Gọi cà phê, Hỏi đường...) và cấp độ (`A0`, `A1`, `A2, B1`).                                                                                                                             |
| **UC02** | Giao tiếp giọng nói (Core)                | Bấm Micro để nói (tiếng Anh hoặc tiếng Việt), nhận phản hồi bằng giọng nói và văn bản.                                                                                                                                        |
| **UC03** | Sử dụng trợ lực người mới             | Bật/tắt phụ đề tiếng Việt, xem 2–3 câu gợi ý mẫu kèm nghĩa, xem thẻ sửa lỗi nhẹ nhàng.                                                                                                                                      |
| **UC04** | Điều khiển âm thanh                      | Nghe lại câu AI vừa nói, điều chỉnh tốc độ phát (`0.75x` / `1.0x`).                                                                                                                                                             |
| **UC05** | Lưu từ vựng / Mẫu câu                   | Lưu câu/từ hay từ khung chat vào sổ tay cá nhân.                                                                                                                                                                                       |
| **UC06** | Quản lý phiên học                        | Đăng nhập, xem lại lịch sử luyện tập và theo dõi chuỗi ngày học (Streak).                                                                                                                                                         |
| **UC07** | Giao tiếp rảnh tay (Hands-free)            | Bật chế độ tự động thu âm (VAD): AI nói xong micro tự mở, người dùng nói xong im lặng ~2 giây hệ thống tự gửi đi mà không cần bấm nút.                                                                              |
| **UC08** | Gọi điện thời gian thực (Realtime Call) | Dành cho trình độ A2/B1. Kết nối âm thanh 2 chiều độ trễ thấp (< 1s), cho phép ngắt lời AI tự nhiên như gọi điện thoại. Sau khi kết thúc cuộc gọi, hệ thống tạo thẻ tổng kết lỗi sai và từ vựng nổi bật. |

## 4. Đặc tả luồng cốt lõi (UC02 — Giao tiếp giọng nói)

### Luồng chính (Main Flow)

1. Người học nhấn nút Micro trên giao diện.
2. Hệ thống chuyển sang trạng thái `Recording` và bắt đầu thu âm qua `MediaRecorder`.
3. Người học nói câu tiếng Anh (hoặc nói tiếng Việt nếu bí từ) rồi nhấn dừng/nhả nút.
4. Hệ thống gửi file audio và `sessionId` lên `/api/chat`, chuyển sang trạng thái `Processing`.
5. Server gọi `gemini-4-hydrogen` để phân tích audio và sinh JSON phản hồi, sau đó gọi `gemini-3.8-flash-lite-tts` để tạo file âm thanh.
6. Client nhận JSON + Audio, chuyển sang trạng thái `Speaking`, tự động phát giọng AI và hiển thị văn bản, nút dịch, thẻ sửa lỗi cùng 2–3 câu gợi ý.
7. Phát xong âm thanh, hệ thống quay về trạng thái `Idle`.

### Luồng ngoại lệ (Exception Flows)

- **E1 — Từ chối quyền Micro:** Hiển thị thông báo hướng dẫn bật quyền Micro trong cài đặt trình duyệt và tự động mở ô nhập văn bản dự phòng.
- **E2 — Ghi âm quá ngắn (< 0.5 giây) hoặc im lặng:** Hủy request, không gọi API, hiển thị toast nhắc *"Bạn hãy giữ nút và nói rõ hơn nhé"*.
- **E3 — Mất kết nối mạng / API Timeout (> 10s):** Chuyển về `Error`, hiển thị nút "Thử lại" với bản ghi âm vừa lưu tạm trên client.
- **E4 — iOS Safari chặn Autoplay / kén định dạng:** Tự động chọn MIME type `audio/mp4` trên Safari (`audio/webm` trên Chrome/Android). Nếu trình duyệt chặn tự động phát, hiển thị nút "Bấm để nghe AI trả lời" nổi bật ngay trên tin nhắn mới nhất.
- **E5 — Nhiễu âm / Tiếng vọng ở chế độ Rảnh tay & Gọi điện:** Bắt buộc bật `echoCancellation: true`, `noiseSuppression: true`, `autoGainControl: true` trong `getUserMedia`. Tạm khóa thu âm VAD trong lúc loa đang phát giọng AI (chế độ `hands_free`).
- **E6 — Đứt kết nối WebSocket (Realtime Call):** Tự động thông báo mất kết nối, lưu lại transcript đã nói đến thời điểm hiện tại và hiển thị nút "Gọi lại" hoặc chuyển về chế độ `tap_to_talk`.

## 5. Yêu cầu phi chức năng (NFRs)

- **Hiệu năng:** Tổng độ trễ từ lúc ngừng nói đến khi phát giọng AI **< 3 giây**.
- **Đa thiết bị:** Giao diện Mobile-first (nút Micro nằm ở 1/3 dưới màn hình để thao tác 1 tay), hỗ trợ cài đặt PWA (`manifest.json`).
- **Bảo mật:** 100% API Key lưu ở biến môi trường phía Server (`.env.local` / Vercel), chạy bắt buộc qua HTTPS.
