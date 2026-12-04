
---
description: Rà soát giao diện Mobile-first, tương thích iOS Safari và tối ưu trải nghiệm 1 tay
---
1. Kiểm tra toàn bộ component trong `src/components/` và `src/app/` theo `web-design-guidelines`:
   - Kiểm tra tràn ngang (`overflow-x`) trên màn hình `375px` (iPhone SE/mini).
   - Kiểm tra `100dvh` thay vì `100vh` để không bị thanh địa chỉ Safari/Chrome che mất nút Micro.
   - Kiểm tra vùng an toàn đáy màn hình (`pb-safe` / padding đáy đủ thoáng cho thanh vuốt iPhone).
2. Kiểm tra `AudioRecorderClient.ts`:
   - Đã có fallback MIME type cho iOS Safari (`audio/mp4`) chưa?
   - Đã xử lý trường hợp trình duyệt chặn Autoplay chưa?
   - Đã chặn gửi request khi ghi âm < 0.5 giây chưa?
3. Liệt kê các điểm cần sửa (nếu có) và tiến hành tối ưu trực tiếp.
