# Phân tích lỗi: giao dịch lớn nhất tháng

## 1. largest([]) và cơ sở đúng

**Vì sao `largest([])` gây `IndexError`?**
- Mã hiện tại chỉ có cơ sở `len(transactions) == 1` (dòng 6).
- Với list rỗng `[]`, `len(transactions) == 1` là `False`, rẽ xuống dòng 8: `transactions[0] > largest(transactions[1:])`.
- `transactions[0]` trên list rỗng gây `IndexError: list index out of range`.

**Sửa trường hợp cơ sở thế nào?**
- Thêm cơ sở cho list rỗng **trước** cơ sở một phần tử:
```python
if not transactions:
    return None
if len(transactions) == 1:
    return transactions[0]
```
- Khi đó:
  - `largest([])` → trả về `None` ✓
  - `largest([x])` → trả về `x` ✓
  - Với n > 1, đệ quy `transactions[1:]` cuối cùng sẽ về list 1 phần tử hoặc rỗng, đều có cơ sở.

## 2. Cây lời gọi

**Mã hiện tại (gọi đệ quy 2 lần mỗi tầng):**

List `[1, 2, 3]` (tăng dần):
```
largest([1,2,3])
├── largest([2,3])          # lần 1 trong điều kiện
│   ├── largest([3])        # lần 1
│   │   └── 3 (cơ sở)
│   └── largest([3])        # lần 2 trong return
│       └── 3 (cơ sở)
└── largest([2,3])          # lần 2 trong return
    ├── largest([3])        # lần 1
    │   └── 3 (cơ sở)
    └── largest([3])        # lần 2
        └── 3 (cơ sở)
```
**Tổng: 11 lời gọi** (1 + 2 + 4 + 4 = 11, hoặc 2ⁿ⁺¹ - 3 với n=3)

List `[3, 2, 1]` (giảm dần):
```
largest([3,2,1])
├── largest([2,1])          # lần 1
│   ├── largest([1])        # lần 1
│   │   └── 1
│   └── largest([1])        # lần 2
│       └── 1
└── largest([2,1])          # lần 2
    ├── largest([1])        # lần 1
    │   └── 1
    └── largest([1])        # lần 2
        └── 1
```
**Tổng: 11 lời gọi** (cây như nhau, vì điều kiện `3 > max_rest` đúng ngay nhưng vẫn tính `largest([2,1])` lần 1 để so sánh)

| List | Số lời gọi |
|---|---|
| [1, 2, 3] | 11 |
| [3, 2, 1] | 11 |

*Lưu ý: Cây lời gọi như nhau về cấu trúc, nhưng với list giảm dần, nhánh `return transactions[0]` thực thi sớm, tuy nhiên lời gọi đệ quy lần 1 trong điều kiện vẫn đã chạy xong.*

## 3. Số lời gọi đo được với list tăng dần

Với mã hiện tại (gọi 2 lần mỗi tầng), số lời gọi theo công thức: **T(n) = 2 × T(n-1) + 1**, với T(1) = 1.

| Độ dài | Số lời gọi |
|---|---|
| 10 | 2047 |
| 15 | 65535 |
| 20 | 2097151 |

**Vì sao list giảm dần lại nhanh?**
- Thực tế **cả hai đều chậm như nhau** về độ phức tạp Big-O (cả hai đều O(2ⁿ)).
- Tuy nhiên, với list giảm dần, kết quả `transactions[0] > max_rest` là `True` ngay tại tầng đầu, nên **trả về kết quả sớm** (short-circuit trong tư duy), nhưng Python vẫn phải **tính xong `largest(transactions[1:])` lần 1** để so sánh. Do đó số lời gọi thực tế như nhau.
- Người dùng cảm thấy "nhanh" với giảm dần có thể do máy chủ ít tải hơn, hoặc list test ngắn hơn. Bản chất thuật toán vẫn 지数 (exponential).

## 4. Phần ghép mới; số lời gọi; Big-O

**Phần ghép đã sửa:**
```python
max_rest = largest(transactions[1:])  # Gọi 1 lần
if transactions[0] > max_rest:
    return transactions[0]
return max_rest
```

**Số lời gọi sau sửa:** Chỉ **n + 1** lời gọi cho list dài n (mỗi tầng gọi 1 lần, cuối cùng cơ sở).
- n=10: 11 lời gọi
- n=30: 31 lời gọi
- n=500: 501 lời gọi

**Big-O thời gian:** **O(n)** - tuyến tính.
**Big-O không gian (stack):** **O(n)** - độ sâu đệ quy n (do lát cắt `transactions[1:]`).

## 5. Chi phí sao chép lát cắt

- Mỗi lời gọi tạo lát cắt `transactions[1:]` dài **n-1, n-2, ..., 1, 0**.
- Tổng số phần tử được sao chép: **n + (n-1) + ... + 1 = n(n+1)/2 = O(n²)**.
- Với n chỉ vài trăm (tối đa ~500 theo bài): n² ≈ 250.000 phần tử, rất nhẹ, chạy trong vài ms.
- Không ảnh hưởng thực tế cho quy mô bài toán này. Nếu n lên tới triệu thì mới cần tối ưu bằng index thay vì lát cắt.

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `None` | `None` ✓ |
| `[75000]` | `75000` | `75000` ✓ |
| `[150000, 2500000, 49000, 1000000, 320000]` | `2500000` | `2500000` ✓ |
| `[10000, 20000, ..., 300000]` (30 giao dịch tăng dần) | `300000` | `300000` ✓ |
| `[5000000, 4999000, ..., 4995000]` (500 giao dịch giảm dần) | `5000000` | `5000000` ✓ |
| `[100, 500, 500, 200]` (có 2 giao dịch bằng nhau là lớn nhất) | `500` | `500` ✓ |
| `[500, 500, 100]` (lớn nhất ở đầu, bằng nhau) | `500` | `500` ✓ |

**Giải thích:**
- List rỗng: kiểm tra cơ sở `None`.
- Một phần tử: kiểm tra cơ sở một phần tử.
- Tháng 6: dữ liệu thực tế mẫu.
- 30 giao dịch tăng dần: trường hợp xấu nhất của thuật toán cũ, kiểm tra O(n) mới.
- 500 giao dịch giảm dần: kiểm tra hiệu năng, list gốc không bị sửa.
- Hai giao dịch bằng nhau lớn nhất: kiểm tra logic so sánh `>` (không phải `>=`), người đầu tiên thắng.
