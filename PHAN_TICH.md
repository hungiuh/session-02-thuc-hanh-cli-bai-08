# Phân tích và thiết kế: kiểm tra voucher Lazada

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 Xem lô | Chế độ 1/2 và k nếu xem gần nhất | Toàn bộ hoặc k voucher gần nhất; dòng tổng khi xem toàn bộ | k không dương: `Lỗi: Số voucher phải là số nguyên dương`; lô rỗng |
| 2 Phát voucher | Mã, giá trị | `Đã phát <mã> trị giá <giá trị>k. Lô có <n> voucher.` | Mã sai hoặc giá trị không thuộc 10/20/50/100 |
| 3 Kiểm tra trùng | Chọn giải pháp 1/2 | `Mã trùng: ...` hoặc `Không có mã trùng.` | Phụ chọn sai |
| 4 Benchmark | sizes cố định | Bảng ms theo n | Không có |
| 5 Thoát | Không có | `Đã khóa lô voucher. Tạm biệt!` | Menu chính sai |

## 2. Luồng chương trình

Tạo bản sao lô mẫu. Với chế độ xem, lấy toàn bộ hoặc phần cuối đảo ngược. Phát voucher append vào cuối dù mã trùng. Kiểm tra trùng bằng một trong hai giải pháp và in mã tăng dần. Chọn 5 thì thoát.

## 3. Hai giải pháp tìm mã trùng

### Giải pháp 1

Tạo danh sách mã duy nhất bằng cách duyệt lô; với mỗi mã duy nhất, duyệt lại toàn bộ lô đếm số lần xuất hiện. Mẫu cho LZ3M9P0B xuất hiện 2 lần và LZ8K2Q1A xuất hiện 3 lần.

Mã giả: unique=[]; với voucher kiểm tra, append mã chưa có; với mỗi mã, count=0 và duyệt lại lô.

### Giải pháp 2

Dùng dictionary đếm từng mã trong một lượt, sau đó lọc count>=2 và sort theo mã. Mẫu cho hai mã trùng giống giải pháp 1.

Mã giả: counts[code]=counts.get(code,0)+1; lọc count>=2; sorted theo code.

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | O(n*u), 32.6/127.6/404.0 ms | O(n) trung bình, 0.18/0.19/0.44 ms |
| Bộ nhớ phụ | O(u) | O(u) |
| Độ dễ đọc | Trực tiếp, dễ thấy quy trình đếm | Ngắn gọn, cần hiểu dictionary |
| Dễ bảo trì | Hai vòng lặp và danh sách mã | Một lượt đếm, lọc kết quả |
| Phù hợp lô 200.000 mã | Không, tăng cấp bậc hai | Có |

Phiên bản Python, máy đo:

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 32.638 | 0.177 |
| 2.000 | 127.602 | 0.188 |
| 4.000 | 403.990 | 0.441 |

Lựa chọn giải pháp 2 vì đếm mọi mã trong một lượt O(n) trung bình, phù hợp 200.000 voucher.
