# CHƯƠNG 4: KIỂM THỬ, XỬ LÝ NGOẠI LỆ VÀ ĐÁNH GIÁ AN TOÀN
- Kiểm thử toàn vẹn nhị phân từng byte (`cmp`) trên độ dài biên và tệp lớn; kiểm tra bộ nhớ với AddressSanitizer (`ASan`).
- Xử lý ngoại lệ: sai khóa, sai CRC32, lỗi padding, chặn trùng tệp đầu vào/đầu ra.
- Đánh giá an toàn: vét cạn khóa Caesar (brute-force) và tấn công bản rõ đã biết (known-plaintext) trên XOR.
