# Session 14 - Bài 2: Vẽ biểu đồ sức khỏe VPS

## 1. Tạo Dashboard mới trên Grafana

1. Truy cập Grafana tại `http://localhost:3000`, chọn **Dashboards** -> **New** -> **New dashboard** trên thanh menu bên trái.
2. Chọn **Add visualization** và chọn Data Source là **Prometheus**.

## 2. Biểu đồ 1: Phần trăm CPU của máy chủ (Time series)

* **Loại biểu đồ:** `Time series`
* **Câu truy vấn PromQL:**
  ```promql
  100 - (avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
  ```
  *(Nếu metric không có nhãn `instance`, dùng: `100 - (avg(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)`)*
* **Cấu hình hiển thị:**
  * Ở panel bên phải, tìm mục **Unit** -> chọn **Misc** -> **Percent (0-100)**.
  * Nhấn **Apply** để lưu panel lên Dashboard.

## 3. Biểu đồ 2: Tổng lượng RAM còn trống tính bằng Megabytes (Stat)

* **Loại biểu đồ:** `Stat`
* **Câu truy vấn PromQL:**
  ```promql
  node_memory_MemFree_bytes
  ```
* **Cấu hình hiển thị:**
  * Trên Dashboard, nhấn **Add** -> **Visualization**, chọn loại biểu đồ `Stat` và Data Source **Prometheus**.
  * Nhập câu truy vấn trên vào ô query.
  * Ở thanh cấu hình bên phải, tìm mục **Standard options** -> **Unit** -> chọn **Data** -> **megabytes (MB)** (hoặc **gigabytes (GB)**).
  * Nhấn **Apply**, sau đó nhấn **Save dashboard** để lưu lại.

## 4. Giải thích câu hỏi bẫy: Hiển thị Bytes sang MB/GB không cần nhân chia thủ công trong PromQL

* **Cách thực hiện:** Giữ nguyên metric gốc `node_memory_MemFree_bytes` trong câu truy vấn (không thêm `/1024/1024` hay `/1000/1000`) và chỉnh phần **Unit** ở thanh cấu hình bên phải của panel (**Standard options** -> **Unit** -> **Data** -> **megabytes (MB)** hoặc **gigabytes (GB)**).
* **Giải thích:**
  * Node Exporter mặc định xuất các metric dung lượng dưới dạng giá trị thô tính theo Bytes.
  * Grafana tích hợp sẵn bộ quy đổi đơn vị ở tầng hiển thị. Khi khai báo đúng đơn vị đầu ra (`MB`, `GB`, `MiB`, `GiB`...), Grafana sẽ tự động tính toán lại từ giá trị Bytes gốc và gắn kèm hậu tố đơn vị tương ứng trên giao diện.
  * Cách này giữ cho câu lệnh PromQL gọn gàng, tránh sai lệch số học khi chia thủ công và cho phép đổi linh hoạt giữa các đơn vị (MB sang GB) trực tiếp trên UI mà không cần sửa lại query.