# NT531 — Thực hành Đánh giá hiệu năng Mạng máy tính

Kho lưu trữ báo cáo, mã nguồn mô phỏng, số liệu đo, file Excel và minh chứng cho học phần thực hành **NT531 — Đánh giá hiệu năng Mạng máy tính** (*Performance Evaluation of Computer Networks*) tại **Trường Đại học Công nghệ Thông tin (UIT) — ĐHQG TP.HCM**.

## Thông tin chung

| Hạng mục | Thông tin |
| --- | --- |
| **Môn học** | NT531 — Đánh giá hiệu năng Mạng máy tính |
| **Học kỳ** | Học kỳ 1, Năm học 2026–2027 |
| **Lớp / Nhóm** | NT531.R11.2 — Nhóm 15 |
| **Sinh viên thực hiện** | Hà Nguyễn Hiếu An — MSSV `24520043` (`24520043@gm.uit.edu.vn`) |
| **Giảng viên hướng dẫn** | Nguyễn Khánh Thuật (Lab 1–2) · ThS. Đặng Lê Bảo Chương (Lab 3–6, Thi thực hành) |

## Tổng quan các bài thực hành

| Bài | Chủ đề | Công cụ / Nền tảng | Sản phẩm chính |
| --- | --- | --- | --- |
| **Lab 1** | Arrival Process (Quá trình đến Poisson) | Microsoft Excel | Báo cáo, `lab1_Students_24520043.xlsx`, ảnh chụp công thức Excel |
| **Lab 2** | Queuing (Mô hình hàng đợi `M/M/n/K/N`) | Microsoft Excel | Báo cáo, `Lab2_Queuing_FixedFinal.xlsx`, ảnh chụp công thức Excel |
| **Lab 3** | Mô phỏng và đánh giá hiệu năng mạng với NS-3 | NS-3 (Python bindings), FlowMonitor, NetAnim, Python/matplotlib | Báo cáo, `lab3-scripts.zip`, 6 biểu đồ `scenario_img/`, trace/pcap trong `share-ubuntu/` |
| **Lab 4** | Hiệu năng mạng (Phần 2) — Hàng đợi & Biến thể TCP | NS-3 (Python bindings), FlowMonitor, Python/matplotlib | Báo cáo, `lab4-scripts.zip`, 24 biểu đồ `4abcd-chart_img/`, trace/pcap trong `share-ubuntu/` |
| **Lab 5** | Iperf Tool — Đo băng thông, độ trễ, mất gói qua WiFi | `iperf3 3.22.1`, `ping`, Mobile Hotspot (2.4 GHz), Excel | Báo cáo, `Lab5_KetQuaDo.xlsx`, 82 file log gốc (`logs/`), 87 ảnh (`images/`) |
| **Lab 6** | OLSR Routing Performance Evaluation (chuỗi 2 chặng) | `olsrd 0.5.6`, `iperf3 3.22.1`, Wireshark, Mobile Hotspot, Excel | Báo cáo hoàn chỉnh, `Lab6_KetQuaDo.xlsx`, 55 log (`logs/`), 78 ảnh (`images/`), tài liệu & mẫu ôn thi |
| **Thi TH** | Thi thực hành cuối kỳ (Đề 1 & Bài làm Đề 2) | Tổng hợp 6 bài Lab (20 câu / 90 phút) | `DeThiTH_NT531_De1.docx`, `ThiTH_NT531_De2_24520043.docx` |

## Cấu trúc thư mục

```text
TH/
├── README.md
├── .gitignore
├── DeThiTH_NT531_De1.docx                       # Đề thi thực hành cuối kỳ (Đề 1)
├── ThiTH_NT531_De2_24520043.docx                # Bài làm thi thực hành cuối kỳ (Đề 2)
├── LAB1/
│   ├── HaNguyenHieuAn_24520043_Lab1_Report.docx
│   ├── lab1-instruction.pdf
│   └── lab1_Students_24520043.xlsx
├── LAB2/
│   ├── HaNguyenHieuAn_24520043_Lab2_Report.docx
│   ├── lab2_instruction.pdf
│   └── Lab2_Queuing_FixedFinal.xlsx
├── LAB3/
│   ├── HaNguyenHieuAn_24520043_Lab3_Report.docx
│   ├── lab3_instruction.pdf
│   ├── lab3-scripts.zip                         # scenario1.py, analyze_trace.py, requirements.txt
│   └── scenario_img/                            # Biểu đồ throughput, time-series, delay CDF
├── LAB4/
│   ├── HaNguyenHieuAn_24520043_Lab4_Report.docx
│   ├── lab4_instruction.pdf
│   ├── lab4-scripts.zip                         # scenario4a.py, analyze_trace.py, requirements.txt
│   └── 4abcd-chart_img/                         # 24 biểu đồ cho 4 kịch bản 4a–4d
├── LAB5/
│   ├── HaNguyenHieuAn_24520043_Lab5_Report.docx
│   ├── Lab5_Iperf-Tool-2.pdf
│   ├── Lab5_KetQuaDo.xlsx
│   ├── images/                                  # 87 ảnh chụp cấu hình, Excel, biểu đồ
│   └── logs/                                    # 82 file output iperf3/ping & _runs.json
├── LAB6/
│   ├── HaNguyenHieuAn_24520043_Lab6_Report_Completed.docx
│   ├── Lab6_KetQuaDo.xlsx
│   ├── MauOnThi/                                # Tài liệu mẫu ôn thi Lab 6
│   ├── Tài liệu hướng dẫn Lab 6-20261207/       # Đề bài PDF & bộ cài/gói olsrd
│   ├── olsrd-0.5.6-setup.exe
│   ├── images/                                  # 78 ảnh chụp OLSR, Wireshark, iperf3, biểu đồ
│   └── logs/                                    # 55 file output iperf3/ping & _runs.json
├── screenshots/
│   ├── lab1/                                    # 20 ảnh chụp công thức & bảng tính Excel Lab 1
│   └── lab2/                                    # 8 ảnh chụp công thức & bảng tính Excel Lab 2
└── share-ubuntu/                                # Workspace NS-3 trên Ubuntu (mã nguồn + trace/pcap Lab 3 & 4)
    ├── scratch/                                 # scenario1.py, scenario2.py, scenario4a..4d.py
    ├── analyze_trace.py
    └── scenario*.{tr,pcap,xml,png}
```

## Chi tiết từng bài thực hành

### Lab 1 — Arrival Process (`LAB1/`)
- Mô phỏng tổng đài nhận `N = 200` cuộc gọi trong `K = 40` time slots với tốc độ đến `λ = 2.0` cuộc gọi/phút (`Ts = 2.5` phút/slot).
- Cài đặt đầy đủ công thức Excel cho 15 yêu cầu: inter-arrival time `t(i) = -LN(1 - RAND()) / λ`, arrival time, bảng phân phối thực nghiệm so với phân phối Poisson lý thuyết `P(X = x)`, kiểm định thống kê và vẽ biểu đồ.
- **Lưu ý khi mở `lab1_Students_24520043.xlsx`:** File có sử dụng hàm `RAND()` sống, nên Excel sẽ tính lại bộ số ngẫu nhiên mới khi mở nếu bật tính toán tự động.

### Lab 2 — Queuing (`LAB2/`)
- Xây dựng và kiểm chứng mô hình hàng đợi **`M/M/n/K/N`** (birth-death process, nguồn hữu hạn/vô hạn) trên Excel.
- File `Lab2_Queuing_FixedFinal.xlsx` đã bổ sung đầy đủ công thức động cho `x = 0..100` (101 trạng thái với điều kiện `IF(x > K, 0, ...)`) và các chỉ số hiệu năng: `P{im ser.}`, `P{del.}`, `P{loss}`, `E{q}`, `E{x}`, `t{w}` và `t{w|delayed}` theo định luật Little.

### Lab 3 — Mô phỏng hiệu năng mạng với NS-3 (`LAB3/`)
- Dùng **NS-3 (Python bindings)** trên Ubuntu 24.04 kết hợp **FlowMonitor** và **NetAnim** mô phỏng topology 4 nút (`n0, n1 -> n2 -> n3`) với luồng TCP (FTP/BulkSend) và UDP (CBR 1 Mbps) cùng chia sẻ liên kết cổ chai `DropTail`.
- So sánh 2 kịch bản (`scenario1.py` và `scenario2.py`) khi thay đổi băng thông và độ trễ liên kết; xuất biểu đồ thông lượng, chuỗi thời gian (time-series) và CDF độ trễ bằng `analyze_trace.py`.

### Lab 4 — Hàng đợi và Biến thể TCP (`LAB4/`)
- Mở rộng trên topology 6 nút hội tụ (`n0..n3 -> n4 -> n5`) qua liên kết cổ chai `n4 <-> n5` với 4 kịch bản:
  - **4a (Baseline):** Bottleneck `5 Mbps / 20 ms`, `TcpNewReno`, hàng đợi mặc định.
  - **4b (Bottleneck mới):** Nâng lên `50 Mbps / 10 ms`.
  - **4c (Quản lý hàng đợi):** So sánh 4 cơ chế `DropTail`, `FQ` (`FqCoDel`), `SFQ` xấp xỉ (`FqPie`), và `RED`.
  - **4d (Biến thể TCP):** So sánh hành vi kiểm soát tắc nghẽn và phục hồi mất gói giữa `TcpLinuxReno` (Reno) và `TcpNewReno`.

### Lab 5 — Đo hiệu năng WiFi với Iperf Tool (`LAB5/`)
- Thiết lập kết nối WiFi 2.4 GHz (Mobile Hotspot 802.11n) giữa 2 máy Windows (`Node1` chạy `iperf3` server, `Node2` chạy `iperf3` client & `ping`).
- Đo 3 lần lặp ở mỗi mốc khoảng cách trong nhà (Indoor: `3 m, 6 m, 12 m, 15 m`) và ngoài trời (Outdoor) cho TCP, UDP, ICMP ping; tổng hợp vào `Lab5_KetQuaDo.xlsx` kèm toàn bộ log gốc trong `LAB5/logs/`.

### Lab 6 — Đánh giá hiệu năng định tuyến OLSR (`LAB6/`)
- Dựng mạng không dây 3 nút theo chuỗi 2 chặng (`Node1 – Node2 – Node3`) chạy `olsrd 0.5.6` (cấu hình Mobile Hotspot trên `Node2`, đổi cổng plugin `httpinfo` sang `1978` để tránh xung đột cổng `8080`).
- Bắt gói tin bản tin OLSR bằng Wireshark trên `Node2`; đo TCP/UDP/ICMP giữa `Node1` và `Node3` ở các mốc khoảng cách Indoor (`10 m, 20 m, 30 m`) và Outdoor, đối chiếu với kết quả 1 chặng ở Lab 5.

### Thi thực hành cuối kỳ & Ảnh minh chứng
- `DeThiTH_NT531_De1.docx`: Đề thi thực hành cuối kỳ (Đề 1, 20 câu / 90 phút).
- `ThiTH_NT531_De2_24520043.docx`: Bài làm thi thực hành cuối kỳ (Đề 2) tổng hợp kết quả và minh chứng từ Lab 1 đến Lab 6.
- `screenshots/`: Bộ 28 ảnh chụp trực tiếp giao diện Excel (thanh công thức, Name Box, vùng dữ liệu) cho Lab 1 và Lab 2.

## Ghi chú chạy lại mô phỏng NS-3 (Lab 3 & Lab 4)

Toàn bộ script và dữ liệu đầu ra nằm sẵn trong `share-ubuntu/scratch/` và `LAB3/lab3-scripts.zip`, `LAB4/lab4-scripts.zip`:

```bash
# Chạy kịch bản trong môi trường NS-3
./ns3 run "scratch/scenario1"
./ns3 run "scratch/scenario4a"

# Phân tích FlowMonitor / trace và vẽ biểu đồ
python3 analyze_trace.py --flowmon scenario1-flowmon.xml --plot scenario1-throughput.png
python3 analyze_trace.py --timeseries scenario1.tr --timeseries-out scenario1-timeseries.png
python3 analyze_trace.py --delay-cdf scenario1-flowmon.xml --delay-cdf-out scenario1-delay-cdf.png
```

## Ghi chú về `.gitignore`

Một số tệp/thư mục cục bộ được loại khỏi repo để tuân thủ giới hạn dung lượng của GitHub và tránh trùng lặp:
- `LAB6/olsr_lab6.pcapng` (153 MB — vượt giới hạn 100 MB/file của GitHub).
- `LAB6/HaNguyenHieuAn_24520043_Lab6_Report.docx` (bản nháp, đã thay thế bằng `HaNguyenHieuAn_24520043_Lab6_Report_Completed.docx`).
- `NT531.TH/` và `RepoTH/` (bản sao làm việc cục bộ có `.git` lồng bên trong).
