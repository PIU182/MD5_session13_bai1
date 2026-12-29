# Bài 1 – Khắc phục lỗi scrape metrics

Trong mạng bridge mặc định, `localhost` trỏ về chính container Prometheus. Spring Boot chạy trên máy chủ nên không có tiến trình nhận kết nối tại cổng 8080 của container. Đó là nguyên nhân của `connection refused` trong tình huống này.

[File prometheus.yml](prometheus.yml) sửa hai vấn đề độc lập.

- `host.docker.internal:8080` trỏ tới máy chủ. Docker Desktop hỗ trợ tên này. Với Docker Engine trên Linux, thêm ánh xạ `host-gateway` như lệnh bên dưới.
- `metrics_path: /actuator/prometheus` thay đường dẫn mặc định `/metrics`. Sai đường dẫn thường gây HTTP 404 sau khi kết nối TCP đã thành công.

## Chạy thử trên Linux

Chạy ứng dụng Bài 2 trên host Docker. Cổng 8080 phải lắng nghe trên địa chỉ mà mạng Docker truy cập được. Nếu ứng dụng chỉ bind vào 127.0.0.1 trên Linux, cần cho phép kết nối qua địa chỉ bridge của host và giới hạn truy cập từ mạng Docker. Không cần mở cổng 8080 ra Internet.

Từ thư mục Bai1, chạy trong Bash khi cổng 9090 đang trống.

```bash
curl -fsS http://localhost:8080/actuator/prometheus | head
docker run -d --rm --name session13-prom-bai1 \
  --add-host=host.docker.internal:host-gateway \
  -p 127.0.0.1:9090:9090 \
  -v "$PWD/prometheus.yml:/etc/prometheus/prometheus.yml:ro" \
  prom/prometheus:v3.5.0
```

Sau khoảng 15–30 giây, mở [Targets](http://localhost:9090/targets). Job `backend` cần có trạng thái **UP**. Truy vấn `up{job="backend"}` trả về 1 khi lần thu thập gần nhất thành công.

Dừng bằng `docker stop session13-prom-bai1` trước khi chạy Bài 3 hoặc 4 vì các bài dùng chung cổng 9090.

[Docker host-gateway](https://docs.docker.com/reference/cli/docker/container/run/#add-host)
