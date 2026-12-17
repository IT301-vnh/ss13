# PHÂN TÍCH VÀ THIẾT KẾ: SỔ TÀI XẾ XANH SM

## 1. Phân tích Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `normalize(code)` (có sẵn) | `code: str` | `str`: cắt khoảng trắng 2 đầu, viết hoa, ví dụ `" tx1002 " → "TX1002"` | Chuỗi rỗng thành `""`; không tự kết luận hợp lệ |
| `is_valid_code(code)` | `code: str` | `bool`: `True` nếu chuẩn hóa có `TX` + 4 hoặc 5 chữ số ASCII | `False` cho `""`, `"TX"`, `"TX123"`, `"TX123456"`, `"TX12a4"`, `"AB1234"` |
| `DriverRegistry.__init__()` | Không có tham số nghiệp vụ | Tạo `HashTable` rỗng, `_available_count = 0` | Không áp dụng |
| `register(code, name)` | `code: str`, `name: str` | `str`: `Đã đăng ký TX1001: Nguyễn Văn An`, trạng thái ban đầu `Nghỉ` | `Mã đã tồn tại: TX1001` kể cả viết khác kiểu; hoặc `Mã không hợp lệ: TX12A4`; không sửa tài xế cũ |
| `set_status(code, status)` | `code: str`, `status: str` | `str`: `TX1001: Sẵn sàng`, cập nhật trạng thái tại chỗ | Ưu tiên báo `Trạng thái không hợp lệ: Bay`; nếu status hợp lệ mà không tìm thấy thì `Không có tài xế TX9999`. Lỗi không làm đổi bộ đếm; đặt lại cùng trạng thái không cộng/trừ |
| `lookup(code)` | `code: str` | `str`: `TX1002 \| Trần Thị Bình \| Đang chở khách` | `Không có tài xế TX7777`; mã có chữ thường/khoảng trắng vẫn tra chung |
| `count_available()` | Không có | `int`: tổng người đang `Sẵn sàng` | Trả đúng số cũ ngay cả sau lệnh bị từ chối, O(1) |

**Thứ tự xử lý:** `register` chuẩn hóa → kiểm tra hợp lệ → kiểm tra trùng → thêm; `set_status` chuẩn hóa mã → **kiểm tra trạng thái trước** → tra mã → cập nhật bộ đếm và trạng thái; `lookup` chuẩn hóa → tra cứu.

## 2. Chạy tay sáu lệnh `set_status` trong kịch bản

Ban đầu sau hai lệnh đăng ký: `TX1001 = Nghỉ`, `TX1002 = Nghỉ`, bộ đếm = 0.

| Lệnh | Trạng thái TX1001 | Trạng thái TX1002 | Bộ đếm | Thông báo |
|---|---|---|---:|---|
| `set_status("TX1001", "Sẵn sàng")` | Sẵn sàng | Nghỉ | 1 | `TX1001: Sẵn sàng` |
| `set_status("tx1002", "Sẵn sàng")` | Sẵn sàng | Sẵn sàng | 2 | `TX1002: Sẵn sàng` |
| `set_status("TX1002", "Đang chở khách")` | Sẵn sàng | Đang chở khách | 1 | `TX1002: Đang chở khách` |
| `set_status("TX1001", "Sẵn sàng")` | Sẵn sàng | Đang chở khách | 1 | `TX1001: Sẵn sàng` (không cộng thêm) |
| `set_status("TX9999", "Nghỉ")` | Sẵn sàng | Đang chở khách | 1 | `Không có tài xế TX9999` |
| `set_status("TX1001", "Bay")` | Sẵn sàng | Đang chở khách | 1 | `Trạng thái không hợp lệ: Bay` |

## 3. Giá trị lưu trong `HashTable`

Mỗi phần tử sử dụng **khóa `str` là mã chuẩn hóa**, **giá trị `list` có thể thay đổi**: `[tên, trạng thái]`. Ví dụ: `"TX1001" → ["Nguyễn Văn An", "Nghỉ"]` và `"TX1002" → ["Trần Thị Bình", "Nghỉ"]`.

Sơ đồ hai cặp khóa–giá trị sau khi đăng ký (biểu diễn **logic**, không khẳng định hai khóa nằm cùng bucket):

```text
HashTable (chaining)
  bucket[_index("TX1001")]
    └── ["TX1001", ["Nguyễn Văn An", "Nghỉ"]]
  bucket[_index("TX1002")]
    └── ["TX1002", ["Trần Thị Bình", "Nghỉ"]]

                một ô/bucket chứa các cặp [key, value]
                 ┌───────────────────────────────────────┐
                 │ key: "TX1001"                         │
                 │ value: ["Nguyễn Văn An", "Nghỉ"]       │
                 └───────────────────────────────────────┘
```

Khi gọi `driver = self._table.get(code)`, `driver` tham chiếu **chính list giá trị** ở bảng, nên `driver[1] = status` thay đổi trạng thái trực tiếp, không gọi `put` lại. Cách này không đụng đến cấu trúc `HashTable` có sẵn.

## 4. Vì sao `count_available()` phải là O(1)

Màn hình gọi hàm mỗi giây. Nếu mỗi lần lại duyệt n tài xế để đếm, độ phức tạp mỗi lần là O(n). Với 100.000 tài xế và 100.000 lần gọi: **100.000 × 100.000 = 10.000.000.000 phép kiểm tra trạng thái** (10 tỷ), chưa tính chi phí duyệt bucket.

Giải pháp: lưu thuộc tính `_available_count: int`. Khi chuyển **khác sẵn sàng → sẵn sàng**, cộng 1; khi chuyển **sẵn sàng → trạng thái khác**, trừ 1; các trường hợp còn lại giữ nguyên. `count_available()` chỉ `return self._available_count` nên **O(1)**. Lệnh báo lỗi không thay đổi gì.

## 5. Kiểm tra mã đã tồn tại

`register` gọi `normalize(code)` trước, sau đó kiểm tra `is_valid_code(code)`, rồi `self._table.get(code) is not None`. `HashTable.get` dùng hàm băm `_index` chọn bucket và tìm khóa trong bucket nên chi phí **trung bình O(1)** khi phân bố băm tốt và hệ số tải được kiểm soát dưới/ngang 0,75 nhờ mở rộng. Trường hợp xấu nhất khi va chạm nhiều là O(n).

Nếu bỏ chuẩn hóa, `" tx1002 "`, `"Tx1002"`, `"TX1002"` trở thành khóa khác nhau, có thể đăng ký trùng tài xế, làm sai sổ và tính lương. Khi đăng ký trùng, tuyệt đối không `put` để ghi đè tên cũ.

## 6. Bộ dữ liệu thử (dự kiến trước khi chạy, và kết quả chạy thật)

Mỗi dòng là một kịch bản nhỏ, trừ khi nói rõ nối tiếp; kiểm thử tự động dùng cùng mã nguồn giải pháp.

| Bẫy | Đầu vào | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|---|
| 1 – Chuẩn hóa | `register(" tx1002 ", "Bình")`; `lookup("Tx1002")` | `Đã đăng ký TX1002: Bình`; `TX1002 \| Bình \| Nghỉ` | Đúng như mong đợi |
| 2 – Trùng mã | `register("TX1001", "An")`; `register("tx1001", "Cường")`; `lookup("TX1001")` | `Đã đăng ký TX1001: An`; `Mã đã tồn tại: TX1001`; `TX1001 \| An \| Nghỉ` | Đúng như mong đợi |
| 3 – Mã sai dạng | `register("TX12a4", "X")` | `Mã không hợp lệ: TX12A4` | Đúng như mong đợi |
| 3 – Ranh giới độ dài | Đăng ký lần lượt `""`, `"TX"`, `"TX123"`, `"TX123456"`, `"AB1234"` | Mỗi lần: `Mã không hợp lệ: ` + mã chuẩn hóa | Đúng như mong đợi |
| 4 – Đặt trạng thái lặp | Đăng ký TX1001; đặt `Sẵn sàng` hai lần | Cả hai lệnh báo `TX1001: Sẵn sàng`; `count_available() == 1` | Đúng như mong đợi |
| 4 – Rời trạng thái sẵn sàng | TX1001 đang `Sẵn sàng`; đặt `Đang chở khách` | `TX1001: Đang chở khách`; `count_available() == 0` | Đúng như mong đợi |
| 4 – Từ chối cập nhật | TX1001 đang `Sẵn sàng`; `set_status("TX9999", "Nghỉ")`; `set_status("TX1001", "Bay")` | `Không có tài xế TX9999`; `Trạng thái không hợp lệ: Bay`; số đếm vẫn 1 | Đúng như mong đợi |
| 4 – Ưu tiên lỗi trạng thái | `set_status("TX9999", "Bay")` | `Trạng thái không hợp lệ: Bay` | Đúng như mong đợi |
| 5 – Hiệu năng | Đăng ký `TX00000`..`TX99999`, đặt sẵn sàng cho chỉ số lẻ; gọi đếm 100.000 lần | Số sẵn sàng 50.000, tổng các lượt đếm 5.000.000.000, xử lý dưới 3 giây | Đúng như mong đợi; pytest 6/6 đạt, tổng phiên chạy 1,22 giây trên môi trường kiểm thử |

Lưu ý: `TX00000`..`TX99999` đều có 5 chữ số, hợp lệ. Bảng kiểm thử trên được đối chiếu bằng 6 bài test gốc và thử bổ sung trong chương trình.

## 7. Độ phức tạp

Gọi `n` là số tài xế đã đăng ký, `k` là số ký tự mã (ở đây k ≤ 7), `m` là số ký tự tên/trạng thái cần tạo chuỗi. Ký hiệu bên dưới xét hash phân bố tốt; thao tác cấp phát danh sách hoặc tạo thông báo là dữ liệu nhỏ.

| Hàm / phương thức | Thời gian (trung bình) | Bộ nhớ phụ (mỗi lời gọi) | Lý do |
|---|---|---|---|
| `normalize` | O(k) | O(k) | Cắt và tạo chuỗi viết hoa |
| `is_valid_code` | O(k) | O(k) | Chuẩn hóa, cắt phần chữ số, kiểm tra từng ký tự |
| `HashTable._index` (có sẵn) | O(k) | O(1) | Tính băm từng ký tự |
| `HashTable.get` (có sẵn) | O(k + 1) ≈ O(1) với k giới hạn | O(1) | Băm và tìm trong bucket, kỳ vọng ít va chạm |
| `HashTable.put` (có sẵn) | O(1) trung bình amortized với k giới hạn | O(1) ngoài bộ nhớ lưu dữ liệu; **O(n)** tạm thời khi resize | Thêm cặp, thỉnh thoảng cấp phát và phân phối lại bucket |
| `register` | O(1) trung bình amortized theo n (k giới hạn) | O(k + m) mỗi tài xế; O(n) tạm thời lúc resize | Kiểm tra hợp lệ, băm một lần tra, thêm bản ghi |
| `set_status` | O(1) trung bình theo n (k giới hạn) | O(k) | Một phép tra cứu, so sánh status và cộng/trừ bộ đếm |
| `lookup` | O(1) trung bình theo n (k giới hạn) | O(k + m) | Băm một lần tra, tạo dòng thông báo |
| `count_available` | **O(1)** | **O(1)** | Chỉ đọc biến đếm |

Trong trường hợp tất cả khóa rơi vào cùng bucket, `get`, `put`, `register`, `set_status`, `lookup` có thể chậm tới **O(n)**. Tổng bộ nhớ lưu trữ sổ cho n tài xế là **O(n)** (bảng bucket và các bản ghi), chưa tính bản sao tên. `HashTable._resize` là **O(nk)** tại lần mở rộng nhưng chi phí phân bổ trung bình cho thao tác thêm vẫn O(1) theo n khi k bị chặn.

**Kết luận:** sử dụng đúng `HashTable` mở rộng có sẵn, lưu giá trị mutable, chuẩn hóa mã và duy trì bộ đếm riêng giúp dữ liệu đúng, đăng ký/tra cứu trung bình O(1) và đếm ngay O(1) bất kể số lượng tài xế.
