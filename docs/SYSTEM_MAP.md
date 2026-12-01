# SƠ ĐỒ LUỒNG DỮ LIỆU HỆ THỐNG (SYSTEM MAP)
- Mã hóa: [Tệp gốc (rb)] -> Đọc khối 64 KB -> Tính CRC32 -> PKCS#7 Padding (Hoán vị) -> Hàm thuật toán -> Ghi Header + Dữ liệu ra tệp tạm -> Đổi tên thành tệp đích.
- Giải mã: [Tệp mã hóa (rb)] -> Kiểm tra Magic Header -> Giải mã khối 64 KB -> Tháo Padding -> Đối chiếu CRC32 -> Khớp: đổi tên / Lệch: xóa tệp tạm và báo lỗi.
