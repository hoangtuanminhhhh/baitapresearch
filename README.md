# Nghiên cứu: Khảo sát ảnh hưởng của số lượng Client đồng thời đến hiệu năng TCP Server

Dự án thực nghiệm đo lường hiệu năng của **TCP Echo Server** (mô hình Blocking Socket + Fixed Thread Pool) khi tăng dần số lượng kết nối Client đồng thời (`1`, `10`, `50` clients). Các chỉ số đánh giá gồm: **Throughput (req/s)**, **Average Latency (ms)**, **p95 Latency (ms)**, **Error Rate (%)** và **Server CPU (%)**.

---

## 1. Cấu trúc thư mục dự án

```text
baitapresearch/
├── README.md                              # Tài liệu hướng dẫn chạy và tái tạo thí nghiệm
├── pom.xml                                # Cấu hình Maven
├── docs/
│   └── protocol.md                        # Đặc tả giao thức nhị phân Length-Prefixed Framing
├── src/
│   ├── main/java/com/research/
│   │   ├── common/Protocol.java           # Cấu trúc frame dùng chung (4B length + 8B requestId + payload)
│   │   └── server/
│   │       ├── TCPEchoServer.java         # TCP Server đa luồng (FixedThreadPool)
│   │       ├── ClientHandler.java         # Worker xử lý từng kết nối Client
│   │       └── CpuMonitor.java            # Theo dõi % CPU tiến trình Server qua OperatingSystemMXBean
│   └── load-generator/
│       ├── LoadGeneratorApp.java          # Chương trình tạo tải (chạy ở process riêng)
│       ├── BenchmarkWorker.java           # Luồng Client gửi/nhận và kiểm tra requestId/payload
│       └── MetricsCollector.java          # Thu thập RTT, tính Avg/p95 Latency, Throughput và xuất CSV/JSON
└── experiments/
    ├── configs/benchmark_config.json      # Tham số mặc định của bộ thí nghiệm
    ├── scripts/
    │   ├── run_benchmarks.ps1             # Script tự động biên dịch và chạy toàn bộ ma trận thực nghiệm
    │   └── run_validation_tests.ps1       # Script chạy bộ kiểm thử chức năng & chịu lỗi (TC1-TC4)
    ├── raw-data/                          # Dữ liệu thô (.csv, .json) thu được từ các lần chạy
    ├── analysis/analyze_data.py           # Script Python tổng hợp Mean/StdDev và vẽ biểu đồ
    ├── figures/                           # Biểu đồ kết quả (.png)
    └── summary_metrics.csv                # Bảng thống kê tổng hợp
```

---

## 2. Yêu cầu môi trường

- **Hệ điều hành**: Windows (PowerShell 5.1+ hoặc PowerShell 7).
- **Java JDK**: Phiên bản phù hợp với cấu hình trong `pom.xml` (cùng `javac` và `java` trong `PATH` hoặc `JAVA_HOME`).
- **Python 3** (tùy chọn, dùng để chạy lại script phân tích và vẽ biểu đồ): cần các thư viện `pandas`, `matplotlib` (hoặc thư viện chuẩn tùy cấu hình trong `analyze_data.py`).

---

## 3. Hướng dẫn chạy và tái tạo thí nghiệm (Reproducibility)

Bạn có thể tái tạo thí nghiệm theo **2 cách**: chạy tự động bằng script PowerShell (khuyên dùng) hoặc chạy thủ công bằng 2 tiến trình (Terminal) riêng biệt.

### Cách 1: Tái tạo nhanh một thí nghiệm bằng Script tự động (Khuyên dùng)

Mở PowerShell tại thư mục gốc `C:\baitapresearch` và chạy lệnh sau để tái tạo **1 thí nghiệm đơn lẻ** (ví dụ: `10` clients đồng thời, `1` lần chạy, `5s` warm-up, `20s` đo chính thức, payload `1024` bytes):

```powershell
.\experiments\scripts\run_benchmarks.ps1 -Clients 10 -Runs 1 -WarmupSec 5 -DurationSec 20 -PayloadBytes 1024 -SkipValidation
```

Nếu muốn chạy lại **toàn bộ ma trận thực nghiệm (1, 10, 50 clients × 3 lần lặp)** kèm bộ kiểm thử kiểm chứng (`TC1-TC4`):

```powershell
.\experiments\scripts\run_benchmarks.ps1
```

Script sẽ tự động:
1. Biên dịch các module Java (`Protocol`, `TCPEchoServer`, `LoadGeneratorApp`).
2. Khởi chạy `TCPEchoServer` ở tiến trình nền và ghi log CPU mỗi giây.
3. Chạy `LoadGeneratorApp` ở tiến trình riêng theo cấu hình.
4. Lưu kết quả thô dạng `.csv` và `.json` vào `experiments/raw-data/` và dừng Server sạch sẽ sau khi hoàn tất.

---

### Cách 2: Tái tạo 1 thí nghiệm thủ công trên 2 tiến trình riêng biệt

Cách này giúp quan sát trực tiếp quá trình giao tiếp giữa 2 tiến trình **Server** và **Load Generator**.

#### Bước 1: Biên dịch mã nguồn
Mở PowerShell tại `C:\baitapresearch` và chạy:

```powershell
New-Item -ItemType Directory -Force -Path target\manual-build | Out-Null
javac -encoding UTF-8 -d target\manual-build `
  src\main\java\com\research\common\Protocol.java `
  src\main\java\com\research\server\*.java `
  src\load-generator\*.java
```

#### Bước 2: Khởi động TCP Server (Terminal 1)
Tại cửa sổ PowerShell thứ nhất, chạy Server lắng nghe trên `127.0.0.1:8080` với Thread Pool 256 luồng:

```powershell
java -cp target\manual-build com.research.server.TCPEchoServer `
  --host 127.0.0.1 `
  --port 8080 `
  --pool 256 `
  --cpu-log experiments\raw-data\cpu\manual_cpu.csv `
  --verbose
```

#### Bước 3: Chạy Load Generator (Terminal 2)
Mở cửa sổ PowerShell thứ hai tại `C:\baitapresearch`, chạy kịch bản `10` clients đồng thời (warm-up `5s`, đo `20s`, payload `1024` bytes):

```powershell
java -cp target\manual-build LoadGeneratorApp `
  --host 127.0.0.1 `
  --port 8080 `
  --clients 10 `
  --warmup 5 `
  --duration 20 `
  --payload 1024 `
  --run-id 1 `
  --csv experiments\raw-data\manual_result.csv `
  --json experiments\raw-data\manual_run.json
```

#### Bước 4: Kiểm tra kết quả thu được
- Sau `25 giây` (`5s` warm-up + `20s` đo), Terminal 2 tự động kết thúc và xuất kết quả ra:
  - `experiments\raw-data\manual_result.csv` (chứa Throughput, Avg Latency, p95 Latency, Error Rate).
  - `experiments\raw-data\manual_run.json` (chứa dữ liệu chi tiết của lần chạy).
- Quay lại Terminal 1, nhấn `Ctrl + C` để dừng Server; console sẽ in thống kê tổng kết và file `experiments\raw-data\cpu\manual_cpu.csv` sẽ lưu dữ liệu `% CPU` từng giây của tiến trình Server.

---

## 4. Chạy bộ kiểm thử và tái tạo biểu đồ phân tích

- **Chạy riêng bộ kiểm thử chức năng & xử lý lỗi (TC1-TC4)**:
  ```powershell
  .\experiments\scripts\run_validation_tests.ps1
  ```
- **Chạy script phân tích số liệu và vẽ lại biểu đồ**:
  ```powershell
  python experiments\analysis\analyze_data.py
  ```
  Kết quả sẽ cập nhật file thống kê `summary_metrics.csv` và 3 biểu đồ trong `experiments/figures/`:
  - `throughput_vs_clients.png`
  - `latency_vs_clients.png`
  - `cpu_vs_clients.png`
