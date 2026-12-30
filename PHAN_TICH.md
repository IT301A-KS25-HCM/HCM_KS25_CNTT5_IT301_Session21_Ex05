# Phân tích lỗi: đối soát hai khoản đặt cọc

Sổ dùng để chạy tay: `[900, 350, 1250, 600, 350, 800]`.

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | [900] | -200 | Không |
| 1 | 350 | [900, 350] | 350 | Có, là chính đơn 1 |

Hàm trả `((1, 1), 2)`: ghép đơn 1 với chính nó sau 2 khoản.

## 2. Lỗi ghép một đơn với chính nó

**Dòng gây lỗi:** `seen.append(amounts[j])` đứng **trước** `if need in seen`.

**Trái với đặc tả:** thứ tự đúng là tra (B4) rồi mới ghi (B5). Mã cũ ghi trước khi tra, nên lúc tra `seen` đã chứa đơn đang xét. Khi `amounts[j]` bằng đúng nửa khoản chuyển, `need == amounts[j]` và đơn đó khớp với chính nó.

**Vì sao 1500 và 1600 không lộ lỗi:**

- 1500: nửa khoản chuyển là 750, sổ không có đơn 750.
- 1600: nửa khoản chuyển là 800, sổ có ở vị trí 5, nhưng hàm đã tìm được cặp (1, 2) và dừng ở j = 2, chưa tới đơn đó.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

`need in seen` với list là một vòng lặp ẩn: Python dò từng phần tử. Khi không có cặp nào, lần tra ở vòng j phải dò hết j + 1 phần tử (do mã cũ ghi trước khi tra). Với n = 60.000:

1 + 2 + ... + 60.000 = 60.000 × 60.001 / 2 = **1.800.030.000 phép so** (khoảng 1,8 tỷ).

Tổng này bằng n(n + 1)/2, tức O(n²). Một vòng `for` chạy n lần, nhưng mỗi lần tốn O(n) chứ không phải O(1).

Đo thử trên máy chạy kiểm tra: mã cũ mất khoảng 10 giây, vượt giới hạn 2 giây.

## 4. Ghi gì vào từ điển

Ghi `seen[amounts[j]] = j`:

- **Khóa là số tiền**, để `need in seen` tra trung bình O(1).
- **Giá trị là vị trí**, vì kế toán cần vị trí đơn trong sổ để đánh dấu đã thu.

Nếu chỉ ghi số tiền (dùng `set`) thì biết có đơn khớp nhưng không biết đơn ở đâu, phải dò lại sổ thêm một lần.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? | Ghi sau khi tra |
|---|---|---|---|---|---|
| 0 | 900 | {} | -200 | Không | seen[900] = 0 |
| 1 | 350 | {900: 0} | 350 | Không | seen[350] = 1 |
| 2 | 1250 | {900: 0, 350: 1} | -550 | Không | seen[1250] = 2 |
| 3 | 600 | {900: 0, 350: 1, 1250: 2} | 100 | Không | seen[600] = 3 |
| 4 | 350 | {900: 0, 350: 1, 1250: 2, 600: 3} | 350 | Có | (trả về luôn) |

Hàm dừng ở **j = 4**, trả về `((1, 4), 5)`.

## 6. Sổ có nhiều đơn cùng số tiền

- Khi j = 4, lúc tra, `seen[350]` đang là **1**. Với khoản chuyển 700, hàm trả về ngay nên giá trị này không bị ghi đè.
- Nếu sổ có ba đơn 350 (và chuyển 700), hàm trả **hai đơn 350 đầu tiên theo thứ tự ghi sổ**, ngay khi gặp đơn thứ hai. Đơn thứ ba không được xét. Điều này đúng khi chưa có cặp nào khác khớp sớm hơn.
- Với khoản chuyển khác, không dùng đến 350 làm `need`, `seen[350]` sẽ bị ghi đè thành vị trí mới hơn. Kết quả vẫn đúng vì vị trí nào trong số đó cũng là một đơn 350 đứng trước.

## 7. Độ phức tạp, so với hai con trỏ

| Cách làm | Thời gian | Bộ nhớ phụ | Vị trí gốc |
|---|---|---|---|
| Từ điển (đã sửa) | O(n) trung bình | O(n) | Giữ được |
| Xếp sổ rồi dùng hai con trỏ | O(n log n) | O(n) nếu xếp bản sao kèm vị trí | Mất, nếu xếp thẳng trên sổ |

O(n) là chi phí trung bình của bảng băm; trường hợp xấu nhất về lý thuyết (va chạm băm liên tục) vẫn là O(n²).

Không xếp sổ vì kế toán cần đúng vị trí gốc. Muốn dùng hai con trỏ thì phải tạo danh sách các cặp (số tiền, vị trí) rồi xếp: tốn thêm bộ nhớ, chậm hơn và mã dài hơn.

## 8. Bộ dữ liệu thử

| Dữ liệu (sổ; khoản chuyển) | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng: `[]`; 1500 | `(None, 0)` | `(None, 0)` |
| Một đơn: `[900]`; 1500 | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền: `[350, 350]`; 700 | `((0, 1), 2)` | `((0, 1), 2)` |
| Bằng hai lần một đơn duy nhất: `[900]`; 1800 | `(None, 1)` | `(None, 1)` |
| Không có cặp: `[900, 350, 1250]`; 5000 | `(None, 3)` | `(None, 3)` |

Kiểm tra thêm: `python doi_soat_dat_coc.py` in đúng 5 dòng yêu cầu, `pytest -q` qua 5/5 test, sổ 60.000 đơn không có cặp chạy dưới 0,1 giây.
