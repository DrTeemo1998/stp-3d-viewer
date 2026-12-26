# STP 3D Viewer — Xem bản vẽ 3D (v1.0.0)

Ứng dụng web xem file bản vẽ 3D **.stp / .step** (hỗ trợ thêm .igs/.iges, .brep) ngay trong trình duyệt — điện thoại và máy tính. File được xử lý hoàn toàn trên máy của bạn, **không tải lên máy chủ**.

## Tính năng
- Mở file bằng nút chọn file hoặc kéo & thả; nút **Mở file mẫu** để thử ngay.
- Xoay / di chuyển / phóng to (chuột + cảm ứng), hệ trục Z hướng lên như CAD.
- Góc nhìn: Đẳng cự, Trước, Sau, Trên, Dưới, Trái, Phải, Vừa màn hình; chiếu phối cảnh ⇄ song song; tự xoay; toàn màn hình.
- Hiển thị: tô bóng, bóng + cạnh, khung dây, X-quang; màu gốc / một màu / màu theo chi tiết; nền sáng/tối; lưới + trục XYZ.
- Danh sách chi tiết: tìm kiếm, chọn & làm nổi bật, ẩn/hiện, chỉ hiện một chi tiết, hiện/ẩn tất cả.
- Thông tin: tên file, dung lượng, số chi tiết, số tam giác, kích thước bao X×Y×Z (mm), diện tích & thể tích ước tính.
- Đo khoảng cách giữa 2 điểm trên bề mặt (mm, kèm ΔX/ΔY/ΔZ).
- Mặt cắt theo trục X/Y/Z với thanh trượt; tách chi tiết (explode).
- Xuất ảnh PNG và file STL (các chi tiết đang hiện).
- Phím tắt: F, 1–7, W, E, M, R, Esc (nút ⌨️ trong app).
- PWA: thêm vào màn hình chính, mở lại được khi không có mạng sau lần tải đầu.

## Công nghệ
- [three.js](https://threejs.org/) 0.160.0 (CDN jsDelivr) — dựng hình 3D.
- [occt-import-js](https://github.com/kovacsv/occt-import-js) 0.0.23 (OpenCascade biên dịch WebAssembly, giấy phép LGPL-2.1) — đọc STEP/IGES/BREP, xuất đơn vị mm.

## File mẫu
`sample.stp` là file STEP AP214 do dự án này tự tạo (10 chi tiết có màu: đế, 2 cột, xà ngang, gân tam giác, trụ lục giác, 4 bu-lông; kích thước bao 140 × 90 × ~154 mm) để thử app ngay mà không cần sẵn file.

## Chạy thử tại chỗ
Cần phục vụ qua HTTP (không mở trực tiếp `file://` vì module/WASM):
`python3 -m http.server 8000` rồi mở `http://localhost:8000/`.
