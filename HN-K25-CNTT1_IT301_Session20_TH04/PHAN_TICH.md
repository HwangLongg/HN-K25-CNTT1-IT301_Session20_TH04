# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

Chương trình lưu quãng đường bằng số nguyên theo đơn vị 0,1 km. Ví dụ 12.5 km được lưu là 125. Ngưỡng bậc là LIMITS = [10, 100, 300], đơn giá lấy từ RATES theo loại xe.

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Không nhập thêm | In 4 bậc và đơn giá của loại xe đang chọn, ví dụ Bậc 1 (đến 1.0 km): 12.000đ/km | Khi đổi loại xe, bảng cước phải thay đổi theo loại xe mới. |
| 2. Chọn loại xe | Chuỗi "4" hoặc "7" | Đang tính cho xe 7 chỗ (ví dụ chọn 7) | Lỗi: Loại xe phải là 4 hoặc 7. Nếu sai thì giữ nguyên loại xe đang chọn. |
| 3. Tính cước một chuyến | Quãng đường (chuỗi) | Ví dụ: 12.5 km \| bậc 3 \| 188.200đ (xe 4 chỗ) | Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân. Đúng ngưỡng vẫn thuộc bậc dưới. |
| 4. Tính cước nhiều chuyến | Các quãng đường cách nhau bằng dấu chấm phẩy | In từng chuyến và tổng tiền, ví dụ: Tổng 3 chuyến: 635.000đ (xe 4 chỗ, nhập 12.5; 0.8; 31) | Bỏ phần rỗng. Nếu có chuyến sai, chỉ báo lỗi Chuyến thứ k: ... và không in kết quả chuyến nào hoặc tổng. Nếu không có dữ liệu thì báo Lỗi: Chưa nhập chuyến nào. |
| 5. Thoát | Lựa chọn 5 | Tạm biệt! | Không có. |

Nếu nhập sai lựa chọn menu chính, in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5." rồi quay lại menu.

### Các trường hợp biên

- Quãng đường 1 km, 10 km, 30 km vẫn thuộc bậc 1, 2, 3 tương ứng. Chỉ từ 1.1 km, 10.1 km, 30.1 km mới sang bậc tiếp theo.
- Các chuỗi 0, 1000, 12.55, 1,5, 5., .5, số âm, chữ, chuỗi rỗng đều không hợp lệ. Chuỗi 0.1 và 999.9 hợp lệ.
- Chuyến 12.5 km phải tính theo 3 đơn giá khác nhau, không lấy 12.5 nhân đơn giá bậc 3.
- Nhập "3; 0; 5" phải báo "Lỗi: Chuyến thứ 2: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân". Không in cước chuyến 3 km đã tính trước đó.
- Nhập "12.5; 0.8 ;; 31" có 3 chuyến vì bỏ phần rỗng. Nhập " ; " thì báo "Lỗi: Chưa nhập chuyến nào". Số thứ tự chuyến sai tính trong danh sách sau khi bỏ phần rỗng.
- Với 100.000 chuyến, tính bằng số nguyên và tra bậc bằng bisect_left, không dùng if, for, while trong tier_of.

## 2. Luồng chương trình và menu phụ

1. Khởi tạo car = "4".
2. In menu chính kèm loại xe hiện tại rồi đọc lựa chọn.
3. Xử lý theo chức năng:
   - 1: gọi show_table(car) để in bảng cước.
   - 2: in menu phụ xe 4 chỗ, xe 7 chỗ. Đọc lựa chọn, kiểm tra bằng check_car. Hợp lệ mới gán car và in loại xe đang tính.
   - 3: đọc quãng đường, gọi parse_km để đổi sang số phần mười km; gọi tier_of để tìm bậc, fare để tính cước; in kết quả.
   - 4: đọc chuỗi nhiều chuyến, gọi many_trips. Hàm tách chuỗi thành các chuyến, kiểm tra và tính từng chuyến, lưu vào list kết quả. Nếu mọi chuyến hợp lệ thì mới in từng chuyến và cộng tổng. Nếu có lỗi, hàm phát sinh ValueError trước khi main.py in bất kỳ kết quả nào.
   - 5: in lời chào và thoát.
   - Lựa chọn khác: báo menu không hợp lệ.
4. Nếu có ValueError, main.py in "Lỗi: " kèm nội dung lỗi.
5. Quay lại bước 2 cho đến khi thoát.

Các hàm nghiệp vụ trong cuoc_taxi.py chỉ nhận tham số, trả kết quả hoặc phát sinh ValueError; phần nhập và in thuộc main.py.

## 3. bisect_left hay bisect_right: bảng bậc

bisect_left(LIMITS, tenths) tìm vị trí đầu tiên có ngưỡng lớn hơn hoặc bằng quãng đường. bisect_right tìm vị trí đầu tiên có ngưỡng lớn hơn hẳn.

Cả hai hàm trả chỉ số từ 0. tier_of cũng trả chỉ số từ 0 đến 3. Khi in cho người dùng, cộng 1 để hiện bậc từ 1 đến 4.

Bảng so sánh với LIMITS = [10, 100, 300]:

| Quãng đường km | Số phần mười km | bisect_left (chỉ số) | Bậc theo left | bisect_right (chỉ số) | Bậc theo right |
|---:|---:|---:|---:|---:|---:|
| 1.0 | 10 | 0 | 1 | 1 | 2 |
| 1.1 | 11 | 1 | 2 | 1 | 2 |
| 10.0 | 100 | 1 | 2 | 2 | 3 |
| 10.1 | 101 | 2 | 3 | 2 | 3 |
| 30.0 | 300 | 2 | 3 | 3 | 4 |
| 30.1 | 301 | 3 | 4 | 3 | 4 |

Em chọn bisect_left vì quy tắc "đến 10 km" bao gồm 10 km. Nếu dùng bisect_right, quãng đường đúng bằng ngưỡng sẽ bị xếp sang bậc tiếp theo, sai quy định.

Hàm tier_of chỉ cần một dòng:

```python
return bisect_left(LIMITS, tenths)
```

Ví dụ 10 km là 100 đơn vị, chỉ số 1 tương ứng bậc 2. Với xe 4 chỗ, cước là 154.200đ. Khi tăng lên 10.1 km, chỉ số 2 tương ứng bậc 3, cộng thêm 0.1 × 13.600 = 1.360 đồng, thành 155.560đ.

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

### Giải thuật fare(car, tenths)

- B1: lấy danh sách đơn giá rates = RATES[car] và bậc cuối tier = tier_of(tenths).
- B2: đặt total = 0, low = 0 (ngưỡng dưới của bậc đang tính).
- B3: duyệt các bậc i từ 0 đến tier - 1. Các bậc này đã đi hết, số phần mười km của bậc là LIMITS[i] - low. Cộng (LIMITS[i] - low) × rates[i] // 10 vào total.
- B4: cập nhật low = LIMITS[i], rồi tiếp tục bậc kế tiếp.
- B5: tính phần còn lại ở bậc cuối: tenths - low. Cộng (tenths - low) × rates[tier] // 10 vào total.
- B6: trả total (đồng).

Mỗi bậc chỉ tính quãng đường thuộc bậc đó. Nếu quãng đường chưa vượt bậc 1 thì vòng lặp không chạy, chỉ tính phần bậc 1.

### Chạy tay chuyến 12.5 km, xe 4 chỗ

Dữ liệu: tenths = 125, rates = [12000, 15800, 13600, 11000].

tier_of(125) = 2, tức bậc 3. Bậc 1 và bậc 2 đi hết, bậc 3 chỉ đi phần còn lại.

| Bậc | Phần quãng đường (0,1 km) | Quãng đường (km) | Đơn giá đồng/km | Tiền bậc (đồng) | Tổng tích lũy |
|---|---:|---:|---:|---:|---:|
| 1 | 10 - 0 = 10 | 1.0 | 12000 | 12000 | 12000 |
| 2 | 100 - 10 = 90 | 9.0 | 15800 | 142200 | 154200 |
| 3 | 125 - 100 = 25 | 2.5 | 13600 | 34000 | 188200 |
| 4 | 0 | 0.0 | 11000 | 0 | 188200 |

Kết quả: 12.5 km | bậc 3 | 188.200đ.

Nếu nhân toàn chuyến với đơn giá bậc 3 thì 12.5 × 13600 = 170000 đồng, sai với quy tắc lũy tiến.

### Vì sao dùng đơn vị 0,1 km

Số thực float có thể biểu diễn các số như 0.1 không chính xác tuyệt đối trong hệ nhị phân. Cộng hoặc nhân nhiều lần có thể gây sai số, ảnh hưởng việc so sánh ngưỡng và tính tiền.

Dùng số nguyên theo đơn vị 0,1 km giúp so sánh ngưỡng chính xác: 10 km là 100, 10.1 km là 101. parse_km tách phần nguyên và phần thập phân ngay từ chuỗi, ví dụ "12.5" thành 12 × 10 + 5 = 125. Công thức tính tiền dùng phép nhân số nguyên rồi chia nguyên cho 10. Các đơn giá trong bài đều chia hết cho 10 nên cước từng phần luôn là số nguyên đồng, không bị mất phần lẻ.

## 5. Thêm bậc mới; Big-O

Nếu cần thêm một bậc mới:

- Thêm ngưỡng vào LIMITS theo thứ tự tăng dần.
- Thêm hoặc điều chỉnh đơn giá tương ứng trong RATES của cả hai loại xe. Số đơn giá của mỗi loại xe luôn bằng số ngưỡng cộng 1.
- Không cần sửa tier_of, fare hoặc show_table vì các hàm này hoạt động theo số ngưỡng và đơn giá trong bảng. Nếu thay đổi đơn giá thành số không chia hết cho 10, cần xác định thêm quy tắc làm tròn tiền.
- So với cách viết if ... elif cố định, không phải thêm nhánh điều kiện, sửa thứ tự các nhánh hay kiểm tra lại dấu < và <= ở từng bậc.

Gọi m là số ngưỡng (m + 1 bậc):

- tier_of dùng tìm kiếm nhị phân, thời gian O(log(m + 1)), bộ nhớ phụ O(1). Với chuỗi if ... elif duyệt các ngưỡng, trường hợp xấu nhất phải so O(m) lần.
- fare tra bậc và tính qua các bậc đã đi, thời gian xấu nhất O(m + 1), bộ nhớ phụ O(1).
- Với q chuyến, phần tính cước tối đa O(q × (m + 1)), chưa kể chi phí đọc và tách chuỗi đầu vào. Với 4 bậc cố định và độ dài mỗi quãng đường có giới hạn, thời gian tăng tuyến tính theo số chuyến. Bộ nhớ O(q) để chứa các dòng kết quả trước khi in.

Đã chạy python kiem_tra.py với bộ kiểm tra gốc: đạt cả 4/4 mục. Thử riêng 100.000 chuyến xe 7 chỗ mất khoảng 0,119 giây trên môi trường chạy bài (thời gian tùy máy), dưới giới hạn 2 giây. Đã thử thêm trường hợp danh sách có chuyến sai, xác nhận không in kết quả từng chuyến và tổng.
