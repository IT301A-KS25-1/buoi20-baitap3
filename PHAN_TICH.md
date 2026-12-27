# Phân tích và thiết kế: lịch giao đơn Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Xem lịch giao hàng | Không cần nhập | Hiển thị danh sách đơn của hai kho A và B | Không có đơn giao hàng nếu danh sách rỗng |
| Kiểm tra mã đơn | `code` (str) | Trả về mã đơn đã chuẩn hóa thành chữ hoa | Mã đơn phải có dạng LC và 4 chữ số |
| Thêm đơn | Kho (list), mã đơn (str), giờ giao (str) | Thêm đơn vào cuối kho và trả về mã đơn | Mã đơn không hợp lệ; mã đơn đã tồn tại; giờ giao không được sớm hơn đơn cuối của kho |
| Trộn hai kho | Hai danh sách đơn (list) | Trả về danh sách mới theo giờ giao tăng dần và số phép so sánh | Không sửa hai danh sách kho ban đầu |
| Xem k đơn sớm nhất | Số lượng `k` (str) | Hiển thị k đơn có giờ giao sớm nhất | Số đơn phải từ 1 đến tổng số đơn |
| Thoát | Lựa chọn menu (str) | In thông báo tạm biệt và kết thúc chương trình | Lựa chọn không hợp lệ nếu không thuộc các lựa chọn menu |

## 2. Luồng chương trình

Chương trình sử dụng vòng lặp menu để người dùng có thể thực hiện nhiều chức năng liên tiếp.

Các bước hoạt động:

1. Gọi `make_sources()` để tạo dữ liệu đơn hàng mẫu cho kho A và kho B.
2. Hiển thị menu chức năng.
3. Nhận lựa chọn của người dùng.
4. Xử lý theo lựa chọn:
   - Xem lịch: hiển thị đơn hàng của hai kho.
   - Thêm đơn: kiểm tra mã đơn, kiểm tra giờ giao và kiểm tra mã trùng trước khi thêm.
   - Trộn hai kho: gọi `merge_orders()` để tạo danh sách giao hàng chung.
   - Xem k đơn sớm nhất: gọi `earliest()` để lấy k đơn đầu tiên sau khi trộn.
   - Thoát: in thông báo và kết thúc vòng lặp.
5. Nếu dữ liệu nhập không hợp lệ, chương trình in thông báo lỗi và quay lại menu.
6. Nếu người dùng chọn thoát, chương trình kết thúc.

## 3. Phép trộn: giải thuật, lưu đồ, chạy tay

### 3.1. Giải thuật Merge

Sử dụng hai chỉ số `i` và `j` để duyệt hai kho đã được sắp xếp theo giờ giao.

- `i` đại diện cho vị trí hiện tại trong kho A.
- `j` đại diện cho vị trí hiện tại trong kho B.
- `result` lưu danh sách sau khi trộn.
- `comparisons` đếm số lần so sánh giờ giao giữa hai kho.

Các bước thực hiện:

1. Khởi tạo `i = 0`, `j = 0`, `comparisons = 0`.
2. Khi cả hai kho vẫn còn phần tử:
   - Tăng `comparisons` lên 1.
   - So sánh giờ giao của hai đơn hiện tại.
   - Nếu giờ kho A nhỏ hơn hoặc bằng giờ kho B, đưa đơn kho A vào kết quả và tăng `i`.
   - Ngược lại, đưa đơn kho B vào kết quả và tăng `j`.
3. Khi một kho đã hết đơn, đưa toàn bộ đơn còn lại của kho kia vào kết quả.
4. Trả về danh sách kết quả và số phép so sánh.

### 3.2. Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[Khởi tạo i = 0, j = 0]
    B --> C[Khởi tạo result và comparisons = 0]
    C --> D{i < len(A) và j < len(B)?}
    D -- Có --> E[Tăng comparisons]
    E --> F{Giờ A[i] <= giờ B[j]?}
    F -- Có --> G[Thêm A[i] vào result, tăng i]
    F -- Không --> H[Thêm B[j] vào result, tăng j]
    G --> D
    H --> D
    D -- Không --> I[Thêm các đơn còn lại của A]
    I --> J[Thêm các đơn còn lại của B]
    J --> K[Trả về result và comparisons]
    K --> L([Kết thúc])
```

### 3.3. Chạy tay thuật toán

Ví dụ:

Kho A:

| Vị trí | Giờ giao | Mã đơn |
|---|---|---|
| 0 | 08:00 | LC0001 |
| 1 | 10:00 | LC0002 |
| 2 | 14:00 | LC0003 |

Kho B:

| Vị trí | Giờ giao | Mã đơn |
|---|---|---|
| 0 | 09:00 | LC0004 |
| 1 | 10:00 | LC0005 |
| 2 | 13:00 | LC0006 |

Bảng chạy tay:

| Lần | i | j | So sánh | Đơn được thêm | result |
|---|---:|---:|---|---|---|
| 1 | 0 | 0 | 08:00 <= 09:00 | LC0001 (A) | LC0001 |
| 2 | 1 | 0 | 10:00 <= 09:00 | LC0004 (B) | LC0001, LC0004 |
| 3 | 1 | 1 | 10:00 <= 10:00 | LC0002 (A) | LC0001, LC0004, LC0002 |
| 4 | 2 | 1 | 14:00 <= 10:00 | LC0005 (B) | LC0001, LC0004, LC0002, LC0005 |
| 5 | 2 | 2 | 14:00 <= 13:00 | LC0006 (B) | LC0001, LC0004, LC0002, LC0005, LC0006 |

Sau lần so sánh thứ 5, kho B đã hết đơn. Đơn LC0003 còn lại trong kho A được thêm vào kết quả mà không cần so sánh thêm.

Kết quả cuối cùng:

| Thứ tự | Giờ giao | Mã đơn |
|---|---|---|
| 1 | 08:00 | LC0001 |
| 2 | 09:00 | LC0004 |
| 3 | 10:00 | LC0002 |
| 4 | 10:00 | LC0005 |
| 5 | 13:00 | LC0006 |
| 6 | 14:00 | LC0003 |

Tổng số phép so sánh: **5 lần**.

## 4. Số phép so sánh và Big-O

Gọi:

- `n`: số đơn hàng trong kho A.
- `m`: số đơn hàng trong kho B.

### 4.1. Số phép so sánh

Trong thuật toán Merge, mỗi lần so sánh sẽ đưa một đơn hàng vào danh sách kết quả và dịch chuyển một trong hai chỉ số.

Khi một kho hết đơn, các đơn còn lại của kho kia được thêm trực tiếp mà không cần so sánh.

Vì vậy:

- Số phép so sánh tối thiểu là `min(n, m)`.
- Số phép so sánh tối đa là `n + m - 1` khi cả hai kho đều có đơn.
- Nếu một kho rỗng thì số phép so sánh bằng 0.

### 4.2. Độ phức tạp

| Hoạt động | Độ phức tạp | Giải thích |
|---|---|---|
| Kiểm tra mã đơn | O(1) | Kiểm tra độ dài và định dạng mã |
| Tìm mã trùng khi thêm đơn | O(n + m) | Duyệt các đơn trong hai kho |
| Thêm đơn vào cuối list | O(1) trung bình | Thêm phần tử vào cuối danh sách |
| Trộn hai kho | O(n + m) | Mỗi đơn được đưa vào kết quả một lần |
| Lấy k đơn sớm nhất | O(n + m) | Trộn hai kho trước, sau đó lấy k phần tử đầu |
| Bộ nhớ phụ khi trộn | O(n + m) | Tạo danh sách kết quả mới |

## 5. Vì sao dùng <=

Trong hàm `merge_orders()`, điều kiện so sánh là:

```python
if store_a[i][0] <= store_b[j][0]:
```

Dấu `<=` được sử dụng để đảm bảo rằng khi hai đơn có cùng giờ giao, đơn thuộc kho A sẽ được đưa vào kết quả trước đơn thuộc kho B.

Ví dụ:

Kho A có đơn:

```python
("09:00", "LC0001")
```

Kho B có đơn:

```python
("09:00", "LC0002")
```

Khi so sánh:

```python
"09:00" <= "09:00"
```

Kết quả là `True`, vì vậy đơn của kho A được thêm trước.

Nếu sử dụng `<` thay vì `<=`, khi hai giờ bằng nhau, chương trình sẽ chọn đơn kho B trước. Điều này không đúng yêu cầu đề bài.

