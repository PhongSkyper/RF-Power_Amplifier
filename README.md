# Thiết kế mạch Khuếch đại Công suất (RF Power Amplifier)

Dự án mô phỏng mạch khuếch đại công suất (Power Amplifier - PA) sử dụng phần mềm Advanced Design System (ADS). Đây là bài tập nhóm (Nhóm 1 - L03) thuộc môn học Kỹ thuật Siêu cao tần.

## 1. Thông tin chung về dự án
* **Đề tài:** Thiết kế mạch khuếch đại công suất (Power Amplifier - PA), đánh giá và thực hiện phối hợp trở kháng.
* **Tần số hoạt động:** Mục tiêu thiết kế là dải tần 2.4 GHz. Đây là dải tần ISM phổ biến không cần giấy phép, được ứng dụng rộng rãi cho Wi-Fi, Bluetooth, ZigBee và IoT.
* **Linh kiện cốt lõi:** Transistor siêu cao tần BFP760 của hãng Infineon. Đây là linh kiện sử dụng công nghệ SiGe HBT, có khả năng hoạt động ổn định ở dải tần GHz, độ nhiễu thấp, độ lợi cao và được nhà sản xuất cung cấp đầy đủ thông số S-parameters (.s2p).
* **Công cụ thực hiện:** Phần mềm mô phỏng Advanced Design System (ADS) 2020 của Keysight Technologies.

## 2. Yêu cầu kỹ thuật đặt ra
Nhóm đã đề ra các tiêu chí kỹ thuật rõ ràng cho bộ khuếch đại tại tần số 2.4 GHz như sau:
* **Hệ số phản xạ cổng vào ($S_{11}$):** $< -10$ dB.
* **Độ lợi khuếch đại công suất ($S_{21}$):** $> 13$ dB.
* **Độ ổn định:** Ổn định vô điều kiện với hệ số Rollet $K \ge 1$ và tham số $|\Delta| \le 1$ tại dải tần $2.4 \pm 0.1$ GHz.
* **Tỉ số sóng đứng điện áp (VSWR):** $< 2$.
* **Hiệu suất cộng thêm công suất (PAE):** $\ge 30\%$.

## 3. Cơ sở lý thuyết được áp dụng
* **Đường truyền và ma trận tán xạ:** Phân tích hệ thống truyền dẫn qua mô hình RLCG, trở kháng đặc trưng $Z_0$, các thông số S-parameters và tính toán độ lợi ($G_T$).
* **Đánh giá độ ổn định:** Sử dụng kiểm tra $K-\Delta$ để đảm bảo mạch không tự dao động.
* **Phối hợp trở kháng (Matching):** Sử dụng Đồ thị Smith để biến đổi trở kháng về chuẩn 50 $\Omega$. Ưu tiên cấu hình mạng phần tử kháng (L-match) cho khuếch đại lớp A.

## 4. Quy trình thiết kế và kết quả mô phỏng trên ADS
* **Bước 1: Lựa chọn điều kiện phân cực DC:** Chọn điểm làm việc tĩnh (Q) tại $V_{CE} = 2V$, $I_C = 20mA$ để đảm bảo $|S_{21}|$ lớn và dễ thiết kế.
* **Bước 2: Kiểm tra độ ổn định:** Tại tần số 2.4 GHz, mạch đạt được hệ số $K = 1.141$ và $|\Delta| = 0.301$, đảm bảo ổn định vô điều kiện.
* **Bước 3: Tối đa hóa độ lợi (Gain):** Tinh chỉnh hệ số phản xạ ở nguồn và tải trên đồ thị Smith. Độ lợi lớn nhất (Max_Gain) đạt 37.697 dB tại 2.4 GHz.
* **Bước 4: Tối đa hóa công suất ngõ ra và hiệu suất:** Thiết lập mô hình One Tone Load Pull. Tại điểm tải tối ưu, công suất ngõ ra ($P_{del}$) đạt cực đại ở mức 17.914 dBm.

## 5. Cấu trúc và triển khai dự án
* Các file cấu trúc thiết kế ADS (`workspace.ads`, `.dds`, `.net`, `.prf`, ...).
* Trong tương lai, nội dung có thể bao gồm thiết kế layout PCB, đánh giá các ảnh hưởng ký sinh bằng Momentum và phân tích Harmonic Balance.
