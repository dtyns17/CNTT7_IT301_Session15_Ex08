# Phân tích lỗi: chọn cách xếp

## 1. Chạy tay count_out_of_order

Mã cũ trên `[75, 99, 99, 129, 149]` (n = 5, `range(5)`):

| k | Cặp | Kết quả so sánh |
|---|---|---|
| 0 | 75 >= 99 | False |
| 1 | 99 >= 99 | True, count = 1 |
| 2 | 99 >= 129 | False |
| 3 | 129 >= 149 | False |
| 4 | 149 >= prices[5] | IndexError |

Lỗi xảy ra ở **k = 4** (k = n − 1): vòng lặp chạy quá một bước, `prices[k + 1]` không tồn tại.

## 2. Lỗi với giá bằng nhau

Nếu chỉ sửa phạm vi vòng lặp thành `range(len(prices) - 1)` mà vẫn giữ `>=`, list `[75, 99, 99, 129, 149]` đếm được **1** cặp lệch (cặp 99, 99). Vì 1 <= 2 nên nhận gợi ý "Gần xếp xong: Insertion sort", trong khi đúng phải là "Đã xếp". Nguyên nhân là dòng `if prices[k] >= prices[k + 1]:`. Hai giá bằng nhau không cần đổi chỗ nên không phải sai thứ tự; phải dùng `>`.

## 3. Lỗi với list một phần tử

Với `[120]`: `bad = 0` và `len(prices) - 1 = 0`, nên `bad == len(prices) - 1` đúng. Vì nhánh "đảo list" được xét trước nhánh "0 cặp lệch" nên hàm trả "Xếp ngược: đảo list".

Cách sửa: đổi thứ tự xét, kiểm tra `bad == 0` trước. List một phần tử và list rỗng (`bad = 0`) rơi vào "Đã xếp" mà không cần thêm trường hợp riêng.

## 4. Danh sách lỗi và dữ liệu làm lộ

Có **3 lỗi**:

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| 1. Sai phạm vi vòng lặp (`range(len(prices))`) gây IndexError | `for k in range(len(prices)):` | `[120]` (mọi list từ 1 phần tử) |
| 2. Dùng `>=` nên giá bằng nhau bị đếm là lệch | `if prices[k] >= prices[k + 1]:` | `[5, 5]` (đếm 1, đúng ra là 0) |
| 3. Sai thứ tự xét nhánh, list 1 phần tử bị gợi ý "đảo list" | `if bad == len(prices) - 1:` đặt trước `if bad == 0:` | `[120]` (sau khi sửa lỗi 1) |

## 5. List xếp ngược

List xếp ngược (giảm ngặt) có n phần tử thì có **n − 1** cặp lệch, tức mọi cặp kề nhau đều lệch.

Bubble sort bản cơ bản tốn n(n − 1)/2 phép so sánh; với n = 1.000 là 1000 × 999 / 2 = **499.500** phép so sánh. Đảo list chỉ tốn cỡ n/2 = 500 lần đổi chỗ (cộng 999 phép so sánh để đếm trước). Vì dữ liệu đã có sẵn thứ tự ngược hoàn hảo, chạy Bubble sort là lãng phí, đảo list nhanh hơn rất nhiều.

## 6. Chi phí đo trước

`count_out_of_order` tốn đúng **n − 1** phép so sánh (O(n)). Insertion sort trên list gần xếp xong tốn cỡ n phép so sánh, nên đo trước làm chi phí tăng khoảng gấp đôi nhưng vẫn tuyến tính. Việc đo trước đáng làm vì nó tránh được các trường hợp xấu: list đã xếp thì bỏ qua hẳn việc xếp; list xếp ngược thì tránh O(n²); list xáo trộn thì chuyển sang `sorted()` O(n log n). Với n = 1.000, chi phí đo chỉ khoảng 999 phép so sánh, so với hàng trăm nghìn nếu chọn sai thuật toán.

## 7. Một cặp lệch mà vẫn tốn nhiều

List `[2, 3, 4, 5, 6, 1]` (n = 6) chỉ có đúng 1 cặp lệch (6, 1), nhưng phần tử nhỏ nhất đứng cuối phải dịch qua cả 5 phần tử. Insertion sort (điều kiện `a[j] > key`) tốn:

- 4 lần chèn đầu (3, 4, 5, 6): mỗi lần 1 phép so sánh, tổng 4;
- lần chèn số 1: so với 6, 5, 4, 3, 2, tổng 5.

Tổng **9** phép so sánh (đã kiểm tra bằng chương trình), trong khi list đã xếp `[1, 2, 3, 4, 5, 6]` chỉ tốn 5 (n − 1). Số cặp lệch ít chưa chắc cho chi phí thấp, vì còn phụ thuộc khoảng cách mỗi phần tử phải dịch.

## 8. Bộ dữ liệu thử

Kết quả thật lấy từ việc chạy chương trình sau khi sửa:

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| `[7]` | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| `[5, 5]` | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| `[9, 4]` | 1, Xếp ngược: đảo list | 1, Xếp ngược: đảo list |
| `[75, 99, 99, 129, 149]` | 0, Đã xếp: không cần xếp | 0, Đã xếp: không cần xếp |
| `[259, 99, 389, 149, 459, 129]` | 3, Xáo trộn: sorted() | 3, Xáo trộn: sorted() |

Lưu ý `[9, 4]` có 1 cặp lệch nên thỏa cả "đảo list" (n − 1 = 1) lẫn "1 hoặc 2 cặp lệch"; vì vậy "đảo list" phải được xét trước "Insertion sort".
