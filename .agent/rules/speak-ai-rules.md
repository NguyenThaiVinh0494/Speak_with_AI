
# Speak AI — Project Rules (Bắt buộc tuân thủ)

## 0. Quy trình Phê duyệt & An toàn Code (ƯU TIÊN CAO NHẤT)

- **KHÔNG tự ý thao tác code:** Tuyệt đối không tự ý tạo mới, chỉnh sửa, hay xóa bất kỳ file code nào khi chưa có yêu cầu cụ thể và sự đồng ý rõ ràng từ người dùng.
- **Luôn tạo Implementation Plan trước:** Trước mọi yêu cầu lập trình, sửa lỗi hoặc tái cấu trúc, BẮT BUỘC phải xuất ra một **Implementation Plan** ngắn gọn gồm:
  1. Mục tiêu thay đổi.
  2. Danh sách các file sẽ Tạo mới / Chỉnh sửa / Xóa (kèm mô tả ngắn từng file).
  3. Các rủi ro hoặc ảnh hưởng đến phần khác (nếu có).
- **Luôn hỏi và DỪNG LẠI chờ duyệt:** Sau khi trình bày Implementation Plan, kết thúc bằng câu hỏi xác nhận (VD: *"Bạn có đồng ý để tôi thực hiện theo kế hoạch này không?"*) và **chờ người dùng xác nhận** rồi mới được phép sinh/sửa/xóa code.

## 1. Tech Stack & SDK chuẩn

- Framework: Next.js 16 (App Router), TypeScript (strict, cấm dùng `any`), Tailwind CSS.
- AI SDK: Bắt buộc dùng `@google/genai` (SDK mới), KHÔNG dùng `@google/generative-ai` cũ.
- Model AI cố định:
  - AI Brain: `gemini-4-hydrogen` (ép Structured Output JSON theo `docs/03-api-and-database.md`).
  - TTS Engine: `gemini-3.8-flash-lite-tts`.
- Database & Auth: `@supabase/supabase-js`.

## 2. Kiến trúc OOAD (Không phá vỡ cấu trúc)

- Luôn tham chiếu `docs/01-requirements.md`, `docs/02-ooad-design.md`, `docs/03-api-and-database.md` trước khi thêm tính năng mới.
- Giữ API Route (`src/app/api/**/route.ts`) cực mỏng: chỉ validate input và gọi `ChatOrchestrator`.
- Mọi logic gọi AI, TTS, Supabase phải đóng gói trong `src/services/`, không viết trực tiếp trong React Component.

## 3. An toàn cho Mobile & Người mất gốc (A0)

- Thiết kế Mobile-first: mọi nút bấm chính (đặc biệt nút Micro) phải nằm ở vùng ngón cái, kích thước tối thiểu `44x44px` (`64x64px` cho nút Micro).
- Xử lý Audio bắt buộc tương thích cả iOS Safari (`audio/mp4`) và Chrome/Android (`audio/webm`).
- Giao diện người dùng (nút bấm, thông báo lỗi, hướng dẫn, feedback) viết bằng **tiếng Việt** thân thiện, không dùng màu đỏ gắt gây tâm lý sợ sai.

## 4. Quy tắc Code & Bảo mật

- Tuyệt đối không hardcode API Key; chỉ đọc `GEMINI_API_KEY` ở phía Server.
- Không tự ý xóa hoặc sửa các file trong `docs/` trừ khi được yêu cầu.
- Sau mỗi lần sửa code lớn, luôn kiểm tra lỗi TypeScript bằng `npx tsc --noEmit`.
