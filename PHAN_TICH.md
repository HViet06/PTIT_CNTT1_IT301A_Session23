# PHÂN TÍCH: KỲ NGHỈ RẺ NHẤT – iVIVU

## 1. Phân tích Input/Output

### 1.1. window_totals(nightly, k)

**Input:**
- `nightly`: list số nguyên, chứa giá từng đêm.
- `k`: số nguyên dương, số đêm khách muốn ở.

**Output:**
- List chứa tổng giá của từng kỳ nghỉ k đêm liên tiếp.
- Phần tử tại vị trí d là tổng giá khi nhận phòng ngày d.

Các trường hợp:
- Bình thường: trả về danh sách tổng giá.
- k = 1: trả về danh sách giá từng đêm.
- k = len(nightly): trả về một tổng duy nhất.
- k > len(nightly): trả về `[]`.
- nightly rỗng: trả về `[]` nếu k > 0.
- k <= 0: báo `ValueError("số đêm phải lớn hơn 0")`.

### 1.2. cheapest_stay(nightly, k)

**Input:**
- `nightly`: list số nguyên.
- `k`: số nguyên dương.

**Output:**
- Tuple `(ngày nhận phòng, tổng giá)` của kỳ nghỉ rẻ nhất.
- Nếu nhiều kỳ nghỉ bằng giá thấp nhất thì chọn ngày sớm nhất.
- Không có kỳ nghỉ phù hợp thì trả về `None`.
- k <= 0: báo ValueError.

### 1.3. stays_within(nightly, k, budget)

**Input:**
- `nightly`: list giá từng đêm.
- `k`: số đêm.
- `budget`: số nguyên, ngân sách tối đa.

**Output:**
- List các ngày nhận phòng có tổng giá <= budget.
- Các ngày được sắp xếp tăng dần.
- Không có ngày phù hợp hoặc không đủ số đêm thì trả về `[]`.
- k <= 0: báo ValueError.

### 1.4. stay_report(nightly, k, budget)

**Input:**
- `nightly`: list giá từng đêm.
- `k`: số đêm.
- `budget`: ngân sách tối đa.

**Output:**
- List chuỗi gồm hai dòng báo cáo.
- Nếu bảng giá không đủ k đêm thì chỉ trả về một dòng thông báo.
- Nếu k <= 0 thì báo ValueError.

## 2. Quy trình bốn bước của Lesson 01

### Bước 1: Lời giải tính lại từ đầu

Với mỗi ngày nhận phòng, cộng giá của k đêm liên tiếp.

Ví dụ:
- Ngày 0: cộng nightly[0], nightly[1], nightly[2].
- Ngày 1: cộng nightly[1], nightly[2], nightly[3].
- Ngày 2: cộng nightly[2], nightly[3], nightly[4].

### Bước 2: Xác định phần việc lặp thừa

Hai kỳ nghỉ liên tiếp có k - 1 đêm giống nhau.

Ví dụ:
- Cửa sổ ngày 0: 800 + 800 + 950.
- Cửa sổ ngày 1: 800 + 950 + 1200.

Hai cửa sổ cùng có đêm 800 và 950. Nếu tính lại từ đầu sẽ phải cộng lại những giá trị đã biết.

### Bước 3: Bỏ phần lặp

Dùng kỹ thuật cửa sổ trượt.

Khi cửa sổ dịch sang phải:
- Cộng giá đêm mới đi vào cửa sổ.
- Trừ giá đêm cũ rời khỏi cửa sổ.

Công thức:

`total_moi = total_cu + nightly[i] - nightly[i-k]`

Nhờ đó, mỗi lần trượt chỉ cần một phép cộng và một phép trừ.

### Bước 4: Đối chiếu

So sánh kết quả cửa sổ trượt với cách tính lại bằng `sum()` trên từng đoạn.

Kiểm tra các trường hợp:
- Bảng giá rỗng.
- k lớn hơn số đêm.
- k bằng 1.
- k bằng số đêm.
- Nhiều kỳ nghỉ có tổng giá bằng nhau.
- Ngân sách bằng đúng tổng giá.
- Dữ liệu lớn.

## 3. Giải thuật window_totals

### Các bước thực hiện

- B1: Kiểm tra k. Nếu k <= 0 thì báo ValueError.
- B2: Lấy số đêm n = len(nightly).
- B3: Nếu k > n thì trả về danh sách rỗng.
- B4: Tính tổng k đêm đầu tiên bằng sum(nightly[:k]).
- B5: Thêm tổng đầu tiên vào danh sách totals.
- B6: Duyệt i từ k đến n - 1.
- B7: Cộng nightly[i] và trừ nightly[i-k] khỏi tổng hiện tại.
- B8: Thêm tổng mới vào totals.
- B9: Trả về totals.

### Lưu đồ

```mermaid
flowchart TD
    A([Bắt đầu]) --> B{ k <= 0? }
    B -->|Có| C[Raise ValueError]
    B -->|Không| D[Lấy n = len nightly]
    D --> E{ k > n? }
    E -->|Có| F[Trả về danh sách rỗng]
    E -->|Không| G[Tính tổng k đêm đầu tiên]
    G --> H[Thêm tổng vào totals]
    H --> I[Duyệt i từ k đến n-1]
    I --> J[Cộng đêm mới, trừ đêm cũ]
    J --> K[Thêm tổng mới]
    K --> L{Còn đêm cần trượt?}
    L -->|Có| I
    L -->|Không| M[Trả về totals]
```

## 4. Bảng chạy tay với k = 3

Dữ liệu:

`[800, 800, 950, 1200, 1200, 800, 750, 750, 800, 950, 1300, 1300, 850, 700]`

Tổng cửa sổ đầu tiên:

`800 + 800 + 950 = 2550`

| Ngày nhận phòng | Đêm thêm | Đêm bớt | Tổng mới |
|---|---:|---:|---:|
| 0 | - | - | 2550 |
| 1 | 1200 | 800 | 2950 |
| 2 | 1200 | 800 | 3350 |
| 3 | 800 | 950 | 3200 |
| 4 | 750 | 1200 | 2750 |
| 5 | 750 | 1200 | 2300 |
| 6 | 800 | 800 | 2300 |
| 7 | 950 | 750 | 2500 |

Ví dụ tại ngày 5:

`3200 + 750 - 1200 = 2750`

Tiếp tục:

`2750 + 750 - 1200 = 2300`

Tổng giá các cửa sổ:

`[2550, 2950, 3350, 3200, 2750, 2300, 2300, 2500, 3050, 3550, 3450, 2850]`

Giá thấp nhất là 2300, xuất hiện ở ngày 5 và ngày 6. Vì bằng giá nên chọn ngày 5.

## 5. Bộ dữ liệu kiểm thử

| STT | Dữ liệu đầu vào | Kết quả mong đợi | Kết quả chạy |
|---|---|---|---|
| 1 | `window_totals([], 3)` | `[]` | `[]` |
| 2 | `cheapest_stay([500, 300, 300, 500, 300, 300], 2)` | `(1, 600)` | `(1, 600)` |
| 3 | `window_totals([700, 800, 900], 1)` | `[700, 800, 900]` | `[700, 800, 900]` |
| 4 | `cheapest_stay([700, 800, 900], 3)` | `(0, 2400)` | `(0, 2400)` |
| 5 | `cheapest_stay([700], 2)` | `None` | `None` |
| 6 | `stays_within([500, 600, 700], 2, 1100)` | `[0, 1]` | `[0, 1]` |
| 7 | `window_totals([500, 600], 0)` | ValueError | ValueError |

Bẫy bằng giá: hai cửa sổ có tổng 600 ở ngày 1 và ngày 4, phải chọn ngày 1.

Bẫy k lớn hơn số đêm: trả về danh sách rỗng hoặc None tùy hàm.

Bẫy k không hợp lệ: phải báo đúng nội dung ValueError.

Bẫy k = 1 và k = n: trả về đúng tổng giá tương ứng.

Bẫy dữ liệu lớn: kiểm tra 365.000 đêm và k = 90.000, thuật toán cửa sổ trượt phải hoàn thành trong 2 giây.

## 6. Độ phức tạp

Gọi:
- n là số đêm trong bảng giá.
- k là số đêm khách muốn ở.
- m = n - k + 1 là số cửa sổ.

### Cách tính lại từ đầu

Mỗi cửa sổ phải cộng k phần tử.

Số phép cộng:

`(n - k + 1) * (k - 1)`

Độ phức tạp thời gian: O(nk).

### Cách dùng cửa sổ trượt

- Tính cửa sổ đầu tiên: k - 1 phép cộng.
- Mỗi lần trượt: một phép cộng và một phép trừ.
- Có n - k lần trượt.

Độ phức tạp thời gian: O(n).

Bộ nhớ phụ của window_totals: O(n) để lưu danh sách tổng các cửa sổ.

### So sánh với dữ liệu lớn

n = 365.000

k = 90.000

Số cửa sổ:

`365.000 - 90.000 + 1 = 275.001`

Cách tính lại từ đầu:

`275.001 * 89.999 = 24.750.364.999` phép cộng.

Cửa sổ trượt:

- 89.999 phép cộng để tính cửa sổ đầu tiên.
- 275.000 phép cộng khi trượt.
- 275.000 phép trừ khi trượt.

Tổng cộng:
- 364.999 phép cộng.
- 275.000 phép trừ.

Như vậy, cửa sổ trượt giảm đáng kể số phép tính và phù hợp với bảng giá lớn.

## 7. Kết luận

Sử dụng kỹ thuật Sliding Window giúp tránh tính lại những đêm đã có trong cửa sổ trước.

Các hàm `cheapest_stay` và `stays_within` sử dụng lại `window_totals`, giúp chương trình dễ bảo trì và tránh trùng lặp giải thuật.

Khi tìm giá thấp nhất, chỉ cập nhật ngày nhận phòng nếu tổng mới nhỏ hơn tổng tốt nhất. Điều này đảm bảo nếu có nhiều kỳ nghỉ bằng giá thì ngày sớm nhất được chọn.