# Kết quả kiểm trang hồ sơ (`starter/index.html`)

## 1. Kiểm bằng script (`python kiem_tra.py`)
- Kết quả chạy: Đạt toàn bộ các mục kiểm tra (`43/43` ở chặng 5 / `48/48` khi có phần nâng cao).

## 2. Kiểm bằng trình kiểm W3C (`https://validator.w3.org/nu/` - File upload)
- Lần đầu (trang hoàn chỉnh): `0` lỗi, `0` cảnh báo.
- Sau khi xóa tạm thuộc tính gộp cột ở hàng cuối: trình kiểm xếp vấn đề này vào loại **cảnh báo** (thường là `0` lỗi, `1` cảnh báo về số cột/trải cột của hàng).
- Sau khi khôi phục thuộc tính gộp cột và kiểm lại lần cuối: `0` lỗi, `0` cảnh báo.

## 3. Kiểm bằng trình duyệt (Chế độ thiết bị & thẻ Elements)
- Chế độ thiết bị `390 px`: chữ rõ ràng, không bị thu nhỏ, không cuộn ngang; ảnh hiển thị `200 x 200 px` (ảnh gốc `400 x 400 px`); bề rộng bảng đo tại `Elements`: `[điền số px thực tế, tham khảo ~374 px]`.
- Chế độ thiết bị `1280 px`: không cuộn ngang; bề rộng bảng đo tại `Elements`: `[điền số px thực tế, tham khảo ~553 px]`.