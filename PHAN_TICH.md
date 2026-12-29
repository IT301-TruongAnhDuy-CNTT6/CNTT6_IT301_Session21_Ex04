# Phân tích lỗi: báo giá kỳ lưu trú theo giá từng đêm

## 1. Mảng cộng dồn hiện tại và mảng đúng

Với dữ liệu tuần mẫu:

```python
nightly = [800, 800, 950, 1200, 1200, 800, 750]
```

`build_prefix` ở mã cũ khởi tạo `prefix = []`, sau đó mới cộng từng giá và thêm tổng vào list. Vì vậy mảng hiện tại là:

```text
[800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Mảng đúng phải bắt đầu bằng tổng của 0 đêm là `0`, nên có thêm một phần tử ở đầu:

```text
[0, 800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Hai mảng khác nhau ở chỗ mảng hiện tại thiếu `0` tại vị trí 0 và ngắn hơn một phần tử. Do đó, chỉ số `k` trong mảng hiện tại không còn biểu diễn tổng của đúng `k` đêm đầu; các mốc bị lệch một vị trí.

## 2. stay_total(prefix, 2, 5) đang cộng những đêm nào

Mảng cộng dồn cũ là `[800, 1600, 2550, 3750, 4950, 5750, 6500]`. Lệnh cũ thực hiện:

```text
prefix[5] - prefix[2] = 5750 - 2550 = 3200
```

Do mảng thiếu phần tử 0, `prefix[5]` đang là tổng 6 đêm đầu (đêm 0 đến đêm 5), còn `prefix[2]` đang là tổng 3 đêm đầu (đêm 0 đến đêm 2). Hiệu của chúng là giá đêm 3, 4 và 5: `1200 + 1200 + 800 = 3200`.

Kỳ lưu trú nhận ngày 2, trả ngày 5 chỉ phải tính các đêm 2, 3, 4: `950 + 1200 + 1200 = 3350`. Mã cũ đã bỏ sót đêm 2 và tính nhầm thêm đêm 5 do mảng cộng dồn bị lệch chỉ số.

## 3. IndexError khi đặt cả tuần; ví dụ đúng do may mắn

Với 7 đêm, mảng cộng dồn cũ chỉ dài 7 và có chỉ số từ 0 đến 6. Khi gọi `stay_total(prefix, 0, 7)`, chương trình truy cập `prefix[7]`, vượt chỉ số cuối nên phát sinh `IndexError`.

Trường hợp nhận 0 trả 1 không gây lỗi vì cả `prefix[0]` và `prefix[1]` đều tồn tại. Giá trị tính được là `prefix[1] - prefix[0] = 1600 - 800 = 800`. Kết quả đúng chỉ là may mắn vì hai đêm đầu đều có giá 800; với mảng cũ, hiệu đang lấy giá của đêm 1 thay vì đúng cách tính tổng đoạn từ đêm 0 đến trước đêm 1.

Nếu đổi giá đêm 1 thành 950, mảng cộng dồn cũ bắt đầu là `[800, 1750, ...]`. Khi đó hàm cũ trả `1750 - 800 = 950`, còn `report` cũ tính `1 - 0 + 1 = 2` đêm. Dòng được in sẽ là:

```text
Nhận 0, trả 1: 2 đêm, 950 nghìn đồng
```

## 4. Lỗi số đêm

Dòng làm số đêm thừa một là:

```python
nights = checkout - checkin + 1
```

Đêm trả phòng không tính. Các đêm được tính là `checkin`, `checkin + 1`, ..., `checkout - 1`, nên số đêm phải là `checkout - checkin`, không cộng thêm 1.

Khách nhận 2 trả 5 ở các đêm 2, 3, 4. Đêm 5 là ngày trả phòng nên không được tính.

## 5. Chạy tay sau khi sửa

Mảng cộng dồn đúng:

```text
prefix = [0, 800, 1600, 2550, 3750, 4950, 5750, 6500]
```

Với `stay_total(prefix, 5, 6)`:

```text
prefix[6] - prefix[5] = 5750 - 4950 = 800
```

Hai phần tử được trừ là `prefix[6] = 5750` (tổng 6 đêm đầu) và `prefix[5] = 4950` (tổng 5 đêm đầu). Hiệu là giá đêm 5.

Với `stay_total(prefix, 0, 7)`:

```text
prefix[7] - prefix[0] = 6500 - 0 = 6500
```

Hai phần tử được trừ là `prefix[7] = 6500` (tổng cả 7 đêm) và `prefix[0] = 0` (tổng 0 đêm). Hiệu là giá cả tuần.

## 6. 10.000 lượt báo giá trên 365 đêm

Nếu mỗi lượt đều cộng trực tiếp đoạn dài nhất 365 đêm, số phép cộng tối đa xấp xỉ:

```text
10.000 × 365 = 3.650.000 phép cộng
```

Với mảng cộng dồn, chỉ cần dựng mảng một lần với khoảng 365 phép cộng. Sau đó mỗi lượt báo giá chỉ đọc hai phần tử của `prefix` và thực hiện một phép trừ. Với 10.000 lượt, có khoảng 365 phép cộng khi dựng mảng và 10.000 phép trừ khi truy vấn, thay vì khoảng 3.650.000 phép cộng.

## 7. Độ phức tạp

Gọi `n` là số đêm trong danh sách:

- `build_prefix(nightly)`: duyệt qua `n` mức giá, mỗi lần cộng một giá và thêm một tổng vào list. Thời gian `O(n)`; bộ nhớ phụ `O(n)` cho mảng `prefix` dài `n + 1`.
- `stay_total(prefix, checkin, checkout)`: truy cập hai phần tử theo chỉ số và trừ chúng. Thời gian `O(1)`; bộ nhớ phụ `O(1)`.
- `report(nightly, checkin, checkout)`: theo giao diện đề bài, hàm nhận `nightly` nên tự dựng `prefix` để tạo một dòng báo giá; riêng lần gọi này có thời gian `O(n)`. Khi hệ thống cần báo giá nhiều cặp ngày, nên gọi `build_prefix` một lần rồi dùng trực tiếp `stay_total` cho từng cặp để mỗi truy vấn có thời gian `O(1)`.

## 8. Bộ dữ liệu thử

Năm trường hợp dưới đây được tính theo nguyên tắc chỉ lấy các đêm từ `checkin` đến trước `checkout`. Kết quả chạy thật sau khi sửa khớp với kết quả cộng tay.

| Nhận, trả | Các đêm được tính | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|---|
| 0, 1 | Đêm 0 | 1 đêm, `800` nghìn đồng | `Nhận 0, trả 1: 1 đêm, 800 nghìn đồng` |
| 3, 4 | Đêm 3 (đêm cuối tuần) | 1 đêm, `1200` nghìn đồng | `Nhận 3, trả 4: 1 đêm, 1200 nghìn đồng` |
| 0, 7 | Đêm 0 đến đêm 6 | 7 đêm, `800 + 800 + 950 + 1200 + 1200 + 800 + 750 = 6500` nghìn đồng | `Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng` |
| 6, 7 | Đêm 6 (đêm cuối cùng) | 1 đêm, `750` nghìn đồng | `Nhận 6, trả 7: 1 đêm, 750 nghìn đồng` |
| 1, 3 | Đêm 1 và đêm 2 | 2 đêm, `800 + 950 = 1750` nghìn đồng | `Nhận 1, trả 3: 2 đêm, 1750 nghìn đồng` |

Kết quả chạy kiểm thử bằng `pytest -q`: cả 5 test đều đạt. Kết quả chạy chương trình bằng `python tien_luu_tru.py`:

```text
Nhận 2, trả 5: 3 đêm, 3350 nghìn đồng
Nhận 5, trả 6: 1 đêm, 800 nghìn đồng
Nhận 0, trả 1: 1 đêm, 800 nghìn đồng
Nhận 0, trả 7: 7 đêm, 6500 nghìn đồng
```
