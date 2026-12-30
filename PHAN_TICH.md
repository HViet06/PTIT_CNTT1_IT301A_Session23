# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Sổ đặt cọc: `[900, 350, 1250, 600, 350, 800]`

Khoản chuyển: `700`.

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---:|---|---:|---|
| 0 | 900 | [900] | -200 | Không |
| 1 | 350 | [900, 350] | 350 | Có, vị trí 1 |
 
Tại j = 1, chương trình trả về `((1, 1), 2)`.

Nguyên nhân là chương trình đã thêm `350` vào `seen` trước khi kiểm tra. Vì vậy, khoản tiền đang xét đã xuất hiện trong danh sách và được ghép với chính nó.

## 2. Lỗi ghép một đơn với chính nó

Dòng gây lỗi:

```python
seen.append(amounts[j])
```

Dòng này được thực hiện trước khi kiểm tra:

```python
if need in seen:
```

Lỗi trái với bước B4 và B5 của giải thuật.

Đúng ra phải kiểm tra `need` trong các khoản đã gặp trước, sau đó mới lưu khoản hiện tại vào `seen`.

Khoản 1500 và 1600 không lộ lỗi vì khi xét đến khoản hiện tại, phần tử bù đã xuất hiện ở vị trí trước đó. Chương trình vẫn tìm được một cặp hợp lệ, mặc dù thứ tự thực hiện chưa đúng đặc tả.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

Mã hiện tại sử dụng:

```python
if need in seen:
```

Vì `seen` là list nên Python phải duyệt từng phần tử để tìm `need`.

Với 60.000 đơn và không có cặp nào khớp, số phép so sánh trong các lần tra cứu là:

```text
1 + 2 + 3 + ... + 60000
= 60000 * 60001 / 2
= 1.800.030.000 phép so sánh
```

Ngoài ra, `seen.index(need)` cũng phải tìm kiếm tuyến tính trong list khi tìm thấy phần tử.

Do đó, mặc dù chương trình chỉ có một vòng lặp `for`, mỗi lần lặp lại thực hiện thao tác tìm kiếm O(n).

Tổng độ phức tạp thời gian là O(n²), khiến chương trình chạy chậm khi dữ liệu lớn.

## 4. Ghi gì vào từ điển

Sau khi sửa, sử dụng từ điển:

```python
seen = {}
```

Lưu dữ liệu bằng:

```python
seen[amounts[j]] = j
```

Trong đó:
- Key là số tiền đặt cọc.
- Value là vị trí của đơn trong sổ.

Phải lưu cả vị trí vì kết quả yêu cầu trả về chỉ số hai đơn `(i, j)`, không chỉ trả về hai số tiền.

Nếu chỉ lưu số tiền thì không thể xác định chính xác vị trí đơn hàng cần đánh dấu đã thu.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Sổ đặt cọc: `[900, 350, 1250, 600, 350, 800]`.

Khoản chuyển: `700`.

| j | amounts[j] | seen lúc tra | need | Kết quả |
|---|---:|---|---:|---|
| 0 | 900 | {} | -200 | Không |
| 1 | 350 | {900: 0} | 350 | Không |
| 2 | 1250 | {900: 0, 350: 1} | -550 | Không |
| 3 | 600 | {900: 0, 350: 1, 1250: 2} | 100 | Không |
| 4 | 350 | {900: 0, 350: 1, 1250: 2, 600: 3} | 350 | Có, vị trí 1 |

Tại j = 4, chương trình dừng và trả về:

```python
((1, 4), 5)
```

Hai đơn ở vị trí 1 và 4 có số tiền 350 + 350 = 700.

## 6. Sổ có nhiều đơn cùng số tiền

Khi j = 4, `seen[350]` có giá trị `1`.

Lý do: khoản 350 đầu tiên được ghi vào từ điển tại vị trí 1. Khi xét vị trí 4, chương trình tìm thấy khoản bù trước khi ghi lại khoản hiện tại.

Nếu sổ có ba đơn 350, ví dụ:

```python
amounts = [350, 350, 350]
transfer = 700
```

Chương trình trả về:

```python
((0, 1), 2)
```

Vì tại vị trí 1, chương trình đã tìm thấy khoản 350 ở vị trí 0 và lập tức trả về cặp hợp lệ đầu tiên.

## 7. Độ phức tạp, so với hai con trỏ

Sau khi sửa:

- Thời gian: O(n) trung bình vì mỗi lần tra cứu và ghi từ điển có độ phức tạp trung bình O(1).
- Bộ nhớ phụ: O(n) trong trường hợp phải lưu tất cả các khoản tiền mà chưa tìm được cặp phù hợp.

Không sử dụng hai con trỏ vì phương pháp này yêu cầu sắp xếp sổ trước khi tìm kiếm.

Việc sắp xếp sẽ làm thay đổi thứ tự ban đầu hoặc cần lưu thêm vị trí gốc để khôi phục chỉ số đơn hàng.

Trong bài toán này, kế toán cần xác định chính xác vị trí của đơn trong sổ ban đầu nên sử dụng từ điển phù hợp hơn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]`, transfer = 1500 | `(None, 0)` | `(None, 0)` |
| `[900]`, transfer = 1800 | `(None, 1)` | `(None, 1)` |
| `[350, 350]`, transfer = 700 | `((0, 1), 2)` | `((0, 1), 2)` |
| `[900]`, transfer = 1800 | `(None, 1)` | `(None, 1)` |
| `[100, 200, 400]`, transfer = 1000 | `(None, 3)` | `(None, 3)` |

Kết luận:

Đã sửa hai lỗi trong hàm `find_two_deposits`: sử dụng từ điển thay cho list để tra cứu nhanh và thực hiện tra cứu trước khi ghi khoản tiền hiện tại.

Giải thuật mới bảo đảm hai đơn có vị trí khác nhau, giữ nguyên thứ tự sổ ban đầu và có độ phức tạp thời gian O(n) trung bình.
