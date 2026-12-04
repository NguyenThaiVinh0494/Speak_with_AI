
---
description: Quy trình xây dựng tính năng mới bám sát tài liệu OOAD và kiểm tra lỗi TypeScript
---
---
description: Quy trình xây dựng tính năng mới bám sát tài liệu OOAD, có bước duyệt Implementation Plan
---
1. Đọc kỹ các file liên quan trong `docs/01-requirements.md`, `docs/02-ooad-design.md`, `docs/03-api-and-database.md`.
2. Lập **Implementation Plan** chi tiết (mục tiêu, danh sách file sẽ Tạo/Sửa/Xóa theo đúng cấu trúc `src/domain/`, `src/services/`, `src/components/`, `src/app/`).
3. **DỪNG LẠI và hỏi xác nhận của người dùng.** Tuyệt đối chưa tạo, sửa hay xóa bất kỳ file nào khi chưa được duyệt.
4. Sau khi người dùng đồng ý, tiến hành viết code theo thứ tự: Entity/Types -> Service/Logic -> UI Component (áp dụng `frontend-design` và `web-design-guidelines`).
5. Chạy lệnh `npx tsc --noEmit` để kiểm tra lỗi TypeScript. Nếu có lỗi, trình bày lỗi và đề xuất cách sửa để người dùng duyệt trước khi sửa tiếp.
6. Tóm tắt ngắn gọn những gì đã làm và cách test nhanh trên trình duyệt.
