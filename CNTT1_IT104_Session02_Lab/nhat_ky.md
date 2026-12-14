| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
| :--- | :--- | :--- | :--- |
| `<html lang="vi">` (dòng 2) | Giữ | Nội dung tiếng Việt, khai báo đúng ngôn ngữ | Script: mục "Phần tử gốc html có lang" đạt; W3C không báo lỗi/cảnh báo ở dòng này |
| `<meta charset="UTF-8">` (dòng 4) | Giữ | Khai báo bảng mã tiếng Việt đứng đầu `<head>` | Script: mục "Khai báo bảng mã UTF-8 đứng đầu head" đạt; hiển thị tiếng Việt có dấu bình thường |
| `<meta name="viewport" ...>` / `<style>` | Sửa | Bổ sung `viewport` chuẩn cho thiết bị di động và bỏ CSS/thuộc tính trình bày ngoài phạm vi Session 01 | Chế độ thiết bị `390 px`: chữ không bị thu nhỏ, hết cuộn ngang; W3C báo `0` lỗi, `0` cảnh báo |
| `<img src="images/tram-sac.png" ...>` | Sửa | Đảm bảo đường dẫn đúng, có `alt` mô tả sản phẩm và giữ đúng tỷ lệ gốc `560 x 420` (`4:3`) | Thẻ `Elements` và chế độ `390 px`: ảnh hiển thị đúng tỷ lệ `4:3`, không méo, không vỡ khung |
| Tiêu đề / liên kết / bảng | Sửa | Sửa cấp tiêu đề không nhảy bậc, bổ sung thuộc tính liên kết tab mới và chuẩn hóa cấu trúc bảng | `python kiem_tra.py` đạt `17/17` mục; trình kiểm W3C báo `0` lỗi, `0` cảnh báo |

### Ghi chú việc sử dụng AI (Chặng 7)
- Đã hỏi AI để giải thích các lỗi/cảnh báo từ script, W3C và cách kiểm tra trên DevTools (`390 px` và thẻ `Elements`).
- Giữ các đề xuất sửa đúng phạm vi HTML Session 01 và đã được xác minh qua cả 3 lớp kiểm tra.
- Loại bỏ mọi đề xuất dùng CSS, JavaScript hoặc viết lại toàn bộ nội dung làm mất câu chữ gốc của trang.