# CHƯƠNG 2: CẤU TRÚC DỮ LIỆU, ĐỊNH DẠNG HEADER VÀ QUẢN LÝ BỘ NHỚ
- Cấu trúc `ThongTinTep`, cấu trúc `Key` và bảng con trỏ hàm điều phối 4 thuật toán.
- Định dạng Header nhị phân đọc/ghi bằng phép dịch bit (Little-Endian) gồm Magic bytes, mã thuật toán, kích thước gốc và CRC32.
- Cơ chế xử lý luồng theo khối cố định 64 KB (`rb`/`wb`), đảm bảo không tăng RAM khi xử lý tệp 100 MB.
