# Phân tích lỗi: bộ nhớ đệm báo giá Xanh SM

## 1. Chạy tay kịch bản (mã hiện tại)

Mã cũ dùng `key = int(distance_km)`. Cả bốn lần hỏi đầu đều sinh khóa `5`. Giá của lần đầu tiên được lưu vào khóa đó và tái sử dụng sai cho tất cả các yêu cầu sau.

| Lần hỏi | Khóa mã cũ | Gọi dịch vụ? | Giá trả về | `_cache` sau lần hỏi |
|---|---|---|---:|---|
| `quote(5.2, "Bike")` | `5` | Có, lần 1 | 35400 | `{5: 35400}` |
| `quote(5.2, "Car")` | `5` | Không | 35400 (sai) | `{5: 35400}` |
| `quote(5.8, "Bike")` | `5` | Không | 35400 (sai) | `{5: 35400}` |
| `quote(5.24, "Bike")` | `5` | Không | 35400 | `{5: 35400}` |

Sau 1.000 yêu cầu `Car` 5,2 km, mã cũ vẫn chỉ gọi dịch vụ một lần. `reset()` không thực sự chạy nên giá giờ thường còn nguyên trong cache ngay cả khi `surge` đã thành 1,5.

## 2. Khóa thiếu loại xe; vì sao không dùng list

Giá cước phụ thuộc vào **cả quãng đường và loại xe**. Vì mã cũ dùng `int(distance_km)` nên cả `Bike` và `Car` 5,2 km có cùng khóa `5`. Sau khi lưu giá Bike 35400 đồng, Car đọc lại chính giá này, thay vì 90700 đồng.

Khóa đúng là `key = (round(distance_km, 1), vehicle)`, ví dụ `(5.2, "Bike")` và `(5.2, "Car")` là hai khóa khác nhau. Tuple chứa số và chuỗi là hashable, dùng được làm khóa dict; list `[5.2, "Car"]` là mutable và unhashable, nên dùng nó làm khóa dict sẽ gây `TypeError: unhashable type: 'list'`.

## 3. `int` hay `round`

| Quãng đường (km) | `int(distance_km)` | `round(distance_km, 1)` (Python) |
|---:|---:|---:|
| 5.2 | 5 | 5.2 |
| 5.24 | 5 | 5.2 |
| 5.8 | 5 | 5.8 |
| 5.25 | 5 | 5.2 |

Với `int`, cả bốn quãng đường trùng khóa `5` (khi chưa xét loại xe). Với `round(..., 1)`, 5.2, 5.24 và 5.25 cùng được biểu diễn thành 5.2 trong Python; 5.8 tạo khóa riêng. `round` trong Python dùng quy tắc làm tròn về số chẵn ở trường hợp đúng giữa (ties-to-even); kết quả biên còn chịu ảnh hưởng biểu diễn số thực nhị phân. Vì vậy không nên mặc định 5.25 sẽ thành 5.3.

## 4. Gọi dịch vụ với quãng đường nào?

Phải gọi `price(rounded_distance, vehicle)` chứ không phải `price(distance_km, vehicle)`. Nếu dùng quãng đường gốc, giá lưu cho cùng một khóa phụ thuộc vào **yêu cầu nào đến trước**, dù về logic phải là một giá duy nhất.

Ví dụ dùng `Bike`, `surge = 1.0` và khóa `(5.2, "Bike")`:

- Thứ tự A: hỏi 5.24 km trước, rồi 5.20 km. Nếu gọi dịch vụ với quãng đường gốc, giá được lưu là `13000 + 4300 × 5.24 = 35532` đồng, làm tròn trăm thành **35500 đồng**. Cả hai yêu cầu nhận 35500.
- Thứ tự B: hỏi 5.20 km trước, rồi 5.24 km. Giá lưu là `13000 + 4300 × 5.20 = 35360` đồng, làm tròn trăm thành **35400 đồng**. Cả hai yêu cầu nhận 35400.

Hai thứ tự cho giá khác nhau **35500 và 35400** đối với cùng khóa, do cache ghi nhận giá từ yêu cầu đầu tiên. Cách đúng: luôn tính dịch vụ với **5.2 km đã làm tròn** nên cả hai thứ tự đều cho **35400 đồng**.

## 5. `clear` và `clear()`

`self._cache.clear` chỉ truy cập đối tượng phương thức và không gọi nó. Python không báo lỗi vì truy cập phương thức là biểu thức hợp lệ, dù giá trị trả về không được sử dụng. Phải viết `self._cache.clear()` để thực thi xóa mọi phần tử trong dict. Sau khi đổi `surge`, gọi `reset()` rồi mới báo giá tiếp; nếu quên reset thì dữ liệu giờ thường vẫn được dùng lại.

## 6. Số lần gọi dịch vụ, thời gian tiết kiệm

Trong kịch bản: trước `reset` có ba khóa khác nhau `(5.2, "Bike")`, `(5.2, "Car")`, `(5.8, "Bike")`, nên `service.calls = 3`, `cache.size() = 3`. 1.000 lần hỏi lại Car 5.2 km đều hit cache. Sau khi `surge = 1.5` và `reset()`, yêu cầu Car 5.2 km là một cache miss mới: tổng số lần gọi dịch vụ tính từ đầu = **4**, `cache.size() = 1`.

Không sử dụng cache: có 4 lần hỏi đầu + 1.000 lần trong vòng lặp + 1 lần ở giờ cao điểm = **1005 lần** gọi dịch vụ.

Nếu một lần gọi mất 300 ms:

- Có cache: `4 × 300 = 1200 ms = 1,2 giây` thời gian dành cho dịch vụ.
- Không cache: `1005 × 300 = 301500 ms = 301,5 giây`.
- Tiết kiệm: `(1005 - 4) × 300 = 300300 ms = 300,3 giây ≈ 5 phút 0,3 giây`, không kể thời gian tra cứu dict và overhead khác.

## 7. Kích thước bộ nhớ đệm

Dict tăng dần theo số khóa mới nếu không có giới hạn kích thước, chính sách hết hạn (TTL), hay `reset()`. Với quãng đường 0.1 đến 50.0 km, bước 0.1 km: `500` mức quãng đường × `2` loại xe = tối đa **1000 khóa** trong miền giả định. Ngoài miền đó hoặc khi thêm loại xe/thuộc tính khác, số khóa có thể lớn hơn.

Bộ nhớ đệm ít đáng dùng khi phần lớn yêu cầu có khóa khác nhau (hit rate thấp), dịch vụ tính giá rẻ hơn chi phí lưu/tra cứu/đồng bộ cache, bộ nhớ bị hạn chế, hoặc giá thay đổi thường xuyên đến mức dữ liệu cũ liên tục bị xóa. Hệ thống thực tế còn cần TTL/giới hạn dung lượng và cơ chế vô hiệu hóa cache khi thay đổi những yếu tố ảnh hưởng đến giá, không chỉ `surge`.

## 8. Năm bộ dữ liệu thử

Mỗi bộ dữ liệu dùng `PricingService` và `QuoteCache` mới (trừ các thay đổi `surge` hoặc `reset` được nêu trong chính bộ dữ liệu).

| Bộ dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| 1. `quote(5.2,"Bike")`, `quote(5.2,"Car")` | 35400 và 90700; 2 calls; size 2 | Đạt |
| 2. `quote(5.2,"Bike")`, `quote(5.24,"Bike")` | Cùng 35400; 1 call; size 1 | Đạt |
| 3. `quote(5.2,"Car")`; `surge=1.5`; `reset()`; hỏi lại 5.2 Car | 90700 rồi 136100; sau reset size 0, sau hỏi lại size 1; tổng 2 calls | Đạt |
| 4. `quote(5.2,"Car")`; `surge=1.5`; **không reset**; hỏi lại | Vẫn 90700 (giá cũ); 1 call; size 1. Đây là hành vi cache đúng theo API nhưng sai nghiệp vụ nếu người gọi quên reset. | Đạt (minh họa rủi ro) |
| 5. Gọi `quote(5.2,"Car")` 1.000 lần | Mọi lần đều 90700; 1 call; size 1 | Đạt |

**Kết luận:** sửa khóa ghép bằng tuple `(round(distance_km, 1), vehicle)`, truyền quãng đường đã làm tròn vào dịch vụ, và gọi `clear()` khi reset. Không cần sửa `PricingService` hay thay đổi API của `QuoteCache`.
