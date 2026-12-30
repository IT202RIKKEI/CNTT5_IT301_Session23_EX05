# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Với `amounts = [900, 350, 1250, 600, 350, 800]` và `transfer = 700`:

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | `-200` | Không |
| 1 | 350 | `[900, 350]` | `350` | Có (tại vị trí `1` → trả `(1, 1), 2`) |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** `seen.append(amounts[j])` nằm **trước** `if need in seen:` trong hàm `find_two_deposits`.
- **Trái với bước nào của giải thuật:** trái với **B4 và B5** (nguyên tắc *"tra trước, ghi sau"*): phải kiểm tra `need in seen` trước khi ghi `amounts[j]` vào `seen`, để `seen` tại thời điểm tra chỉ chứa các phần tử đứng trước `j`.
- **Vì sao 1500 và 1600 không lộ lỗi:** với `1500`, không có đơn nào bằng `750` (nửa của `1500`); với `1600`, đơn `800` nằm ở tận cuối sổ (vị trí `5`), trước đó cặp `(1, 2)` (`350 + 1250`) đã khớp xong ở `j = 2` nên hàm trả về đúng trước khi kịp chạm tới `800`.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Với `seen` là `list`, phép `need in seen` ở bên trong vòng lặp phải dò tuần tự từng phần tử của `seen` (chi phí $O(j)$ ở vòng `j`).
- Khi không có cặp nào khớp trên sổ `n = 60.000` đơn, tổng số phép so là:
  $$0 + 1 + 2 + \dots + (n - 1) = \frac{n(n - 1)}{2} = \frac{60.000 \times 59.999}{2} = 1.799.970.000 \text{ phép so (khoảng 1,8 tỷ phép so)}$$
  *(mã cũ còn `seen.append` trước khi tra nên thực tế thậm chí lên tới $\frac{n(n+1)}{2} = 1.800.030.000$ phép so).*
- Vì mỗi vòng của `for` lại ẩn thêm một thao tác tuyến tính $O(n)$ bên trong (`need in seen`, và `seen.index(need)` khi khớp), tổng độ phức tạp vẫn là $O(n^2)$.

## 4. Ghi gì vào từ điển

- Phải ghi `seen[amounts[j]] = j` (ánh xạ **số tiền → vị trí**) chứ không chỉ ghi số tiền, vì kế toán cần **chỉ số vị trí gốc** `(i, j)` trong sổ để đánh dấu đã thu cho đúng hai đơn hàng. Nếu chỉ dùng `set` lưu số tiền thì chỉ biết có tồn tại cặp hay không, không thể trả lại `i`.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Với `amounts = [900, 350, 1250, 600, 350, 800]` và `transfer = 700`:

| j | amounts[j] | seen lúc tra | need | Có trong seen? | Hành động |
|---|---|---|---|---|---|
| 0 | 900 | `{}` | `-200` | Không | Ghi `seen[900] = 0` |
| 1 | 350 | `{900: 0}` | `350` | Không | Ghi `seen[350] = 1` |
| 2 | 1250 | `{900: 0, 350: 1}` | `-550` | Không | Ghi `seen[1250] = 2` |
| 3 | 600 | `{900: 0, 350: 1, 1250: 2}` | `100` | Không | Ghi `seen[600] = 3` |
| 4 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | `350` | Có (`seen[350] == 1`) | Trả `((1, 4), 5)` |

Hàm dừng ở **`j = 4`** và trả về **`((1, 4), 5)`**.

## 6. Sổ có nhiều đơn cùng số tiền

- Với sổ có hai đơn `350` ở vị trí `1` và `4`: khi đến `j = 4`, `seen[350]` đang là **`1`** (vị trí của đơn `350` gặp đầu tiên).
- Nếu sổ có **ba đơn `350`** (ví dụ ở vị trí `1`, `4` và `7`): hàm vẫn trả về cặp **`(1, 4)`** vì ngay tại đơn thứ hai (`j = 4`), `need = 350` đã có trong `seen` nên hàm dừng và trả kết quả trước khi xét đến đơn thứ ba.

## 7. Độ phức tạp, so với hai con trỏ

- **Thời gian sau khi sửa:** trung bình $O(n)$ (duyệt một lượt, tra và ghi vào `dict` đều trung bình $O(1)$).
- **Bộ nhớ phụ sau khi sửa:** $O(n)$ (trong trường hợp xấu nhất lưu gần như toàn bộ `n` khoản vào `seen`).
- **Vì sao không xếp sổ rồi dùng hai con trỏ:** việc sắp xếp lại `amounts` làm **mất thứ tự ghi sổ gốc** (sai vị trí `i, j` kế toán cần dùng để đánh dấu đơn), đồng thời mất thêm $O(n \log n)$ thời gian sắp xếp.

## 8. Bộ dữ liệu thử

| Trường hợp | Dữ liệu (`amounts`, `transfer`) | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Sổ rỗng | `([], 1500)` | `(None, 0)` | `(None, 0)` |
| Một đơn | `([900], 1800)` | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền | `([900, 900], 1800)` | `((0, 1), 2)` | `((0, 1), 2)` |
| Khoản chuyển = 2× một đơn duy nhất | `([900, 350, 1250, 600, 350, 800], 1800)` | `(None, 6)` | `(None, 6)` |
| Không có cặp khớp | `([100, 200, 300], 999)` | `(None, 3)` | `(None, 3)` |