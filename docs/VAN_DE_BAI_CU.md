# Các vấn đề của bản cũ (AESCTE-D-26-07447)

Soát ngày 31/12/2026 từ toàn văn PDF, đối chiếu một phần với code công khai ở commit `844e504`. Số trang là số in ở chân trang bản thảo. Các con số "tính lại" lấy từ số trong bài; chưa chạy lại mô phỏng nào.

## A. Nặng: ảnh hưởng tới kết luận

### A1. Lực gió không phụ thuộc vận tốc máy bay
- **Bằng chứng:** tr. 5 viết lực gió "depends on the wind velocity only"; lực cản do máy bay tự chuyển động chỉ còn `D_v v`. Code khớp với bài: hàm lực gió trong `d1_final_eval.m` nhận trạng thái `x` nhưng không dùng.
- **Vì sao sai:** lực cản phụ thuộc vận tốc tương đối `w − v`. Trong bài, hệ số cho gió là `0,425 m ≈ 0,207 N·s/m`, cho vận tốc máy bay là `5,567e-4 N·s/m`, lệch khoảng 370 lần. Dùng cùng hệ số, bay 12 m/s chịu khoảng 2,5 N (52% trọng lượng) thay vì 0,007 N.
- **Hệ quả:** trái với câu mở đầu của chính bài (tr. 2), và mọi kết quả ở 8–16 m/s thiếu lực cản chính.
- **Sửa:** dùng `w − v` ở mô hình huấn luyện, thầy, bộ ước lượng lực và đánh giá; sau đó chạy lại toàn bộ.

### A2. Mốc so sánh yếu, chưa tách được phần cải thiện đến từ đâu
- **Bằng chứng:** P được dùng ước lượng lực `F̂` và lệnh truyền thẳng `ū` cùng phần xem trước (Eq. 6). LQR chỉ có `u_h` (tr. 6), MPC cũng phạt `u − u_h` và không có mô hình nhiễu (code `lmpc_setup`).
- **Hệ quả:** mức giảm 11% và 5% có thể chỉ do thêm truyền thẳng hoặc bù lực, không cần NMPC hay học.
- **Sửa:** thêm các mốc LQR + `u_ref`; LQR + `u_ref` + bù `F̂`; LQR có tích phân; MPC có `u_ref` và mô hình nhiễu. Thêm ablation bỏ từng nhóm đặc trưng. Nếu P không thắng LQR + `u_ref` + bù `F̂` thì phải đổi luận điểm.

### A3. Bộ điều khiển đề xuất thực ra không do DAgger tạo ra
- **Bằng chứng:** tr. 15: ở vòng 100, bản Bryson chọn ứng viên thứ nhất, khớp chỉ trên dữ liệu thầy bay; lặp lại trên 92 thầy thì 86 lần như vậy. Các ứng viên sau còn kém hơn (0,70–1,10 m).
- **Hệ quả:** đó là bắt chước thường (behaviour cloning), trong khi tóm tắt, highlights và kết luận đều ghi là chưng cất bằng DAgger.
- **Sửa:** viết đúng như kết quả, hoặc tìm nguyên nhân các vòng sau làm kém đi rồi mới giữ DAgger.

### A4. Bước SAC gần như không làm gì
- **Bằng chứng:** Bảng 2: sau 100 vòng, các hệ số nhân chỉ từ 0,983 đến 1,046.
- **Sửa:** bỏ SAC khỏi phương pháp, hoặc chứng minh nó có ích so với trọng số gốc.

### A5. Kết luận về trọng số của thầy dựa trên một lần rút ngẫu nhiên
- **Bằng chứng:** mỗi cấu hình chỉ huấn luyện một lần (tr. 13, 18); "random base" là một bộ trọng số duy nhất, và hai lần chạy còn khác kịch bản của thầy (tr. 11). Hình 5 cho thấy RMSE của trò dao động mạnh giữa các thầy; trò không tốt hơn LQR ở 7/92 thầy (Bryson) và 18/92 (random).
- **Sửa:** nhiều seed cho mỗi cấu hình, nhiều bộ trọng số, giữ nguyên kịch bản của thầy; báo cáo độ phân tán giữa các lần huấn luyện.

### A6. Động cơ về tính toán không khớp với tần số điều khiển
- **Bằng chứng:** `T_s = 0,05 s`, tức 20 Hz. Bài dẫn NMPC trên máy tính gắn trên máy bay mất khoảng 2,7 ms (tr. 2), chỉ bằng 5% chu kỳ. MPC tuyến tính mất khoảng 98 µs (Bảng 5, máy bàn); 22.080 phép nhân ở 20 Hz là khoảng 0,44 triệu phép nhân mỗi giây.
- **Hệ quả:** luận điểm "không giải kịp" không đứng ở 20 Hz. Điều khiển mô-men trực tiếp ở 20 Hz cũng cần được biện minh.
- **Sửa:** nêu vi xử lý cụ thể và đo trên đó; chạy vòng điều khiển ở tần số thực tế.

### A7. Thầy của cấu hình đề xuất không ổn định
- **Bằng chứng:** Bảng 3: thầy Bryson chỉ hoàn thành 126/150 và 53/100 chuyến, kém LQR (149 và 95). Biến thiên lệnh 0,476, gấp khoảng 80 lần LQR. Hàm mục tiêu (Eq. 3) không phạt `δu`.
- **Hệ quả:** gọi là "oracle" về độ chính xác không còn hợp lý.
- **Sửa:** sửa bài toán của thầy (phạt `δu`, xem lại `N_c` và chi phí cuối), kiểm tra hội tụ trước khi chưng cất.

## B. Vừa: phản biện chắc chắn sẽ hỏi

| # | Vấn đề | Bằng chứng | Hướng sửa |
|---|---|---|---|
| B1 | Bài hỏi "thu lại được bao nhiêu lợi ích của NMPC" nhưng không đưa ra con số | Tính lại từ trung vị Bảng 3: khoảng 16% (train) và 13% (OOD). Đây là ước lượng thô vì các trung vị tính trên tập chuyến khác nhau | Tính theo từng cặp chuyến, đưa vào tóm tắt |
| B2 | "Close to the cost of an LQR" nói quá | 5,3 lần phép nhân, thêm 46 phép chia và 33 hàm; thời gian 17 so với 0,7 µs, tức khoảng 24 lần | Viết đúng con số, kể cả thời gian |
| B3 | Cổng tin cậy chưa chứng minh được tác dụng | `c_LQR` đúng 0,55–0,59, tỉ lệ nền 0,47–0,48 (tr. 18). Không có ablation. Ở đỉnh sai số lớn nhất, α tụt còn 0,01 (tr. 14) | So với α cố định và α = 1; không hơn thì bỏ |
| B4 | Các chuyến bay không độc lập nhưng p-value tính như độc lập | 250 chuyến dùng chung 25 quỹ đạo, 10 máy bay, 22 chuỗi gió; bài có nhắc ở tr. 13 nhưng tóm tắt vẫn nêu p < 10⁻⁸ | Mô hình hỗn hợp hoặc bootstrap theo cụm; nhấn vào cỡ hiệu ứng |
| B5 | `F̂` tính từ trạng thái mô phỏng hoàn hảo | Eq. 7 nhân hiệu vận tốc với `m/T_s`. Nhiễu vận tốc 0,05 m/s cho khoảng 0,69 N, bằng 14% trọng lượng | Thêm nhiễu cảm biến, trễ và bộ lọc |
| B6 | Không có động học động cơ, phân bổ lực đẩy, trễ cơ cấu chấp hành | Giới hạn thrust và torque độc lập (Bảng 1) | Thêm mô hình động cơ và mixer |
| B7 | MPC kém LQR nhưng chưa giải thích thỏa đáng | 0,413 so với 0,328 m dù cùng mô hình, trọng số và chi phí cuối `P`. Khác biệt chính là MPC xem trước `x_ref` nhưng vẫn phạt `u − u_h` | Chạy MPC với `u_ref`, kiểm tra trường hợp quỹ đạo cố định phải trùng LQR khi không bão hòa |
| B8 | Quy đổi lực từ máy bay 2,53 kg sang 0,486 kg chỉ theo khối lượng | Tr. 5, `F = (m/2,53)(…)` | Biện minh, hoặc quy đổi theo diện tích và hệ số cản; khảo sát độ nhạy |
| B9 | Bảng 1 không ghi nguồn tham số; `D_v` và `D_ω` trùng số dù khác đơn vị | Bảng 1; code chỉ ghi "12-state quadrotor paper" | Tìm bài gốc, đọc và kiểm tra |

## C. Nhẹ

- **Mệnh đề 1** (tr. 11) thiếu điều kiện `e ≠ 0`: khi `e = 0` thì `m = 0`, chứng minh dùng `−m < 0` không còn đúng. α triển khai cũng không bị chặn bởi ᾱ, nên mệnh đề không bảo đảm gì cho bộ điều khiển thật.
- **"Hardest OOD flight"** (Hình 4) thực ra là chuyến định trước: mức 16 m/s, máy bay số 1, chuỗi gió đầu. Đổi tên hoặc chọn theo sai số thật.
- **Hình 3 và 4:** chú giải đè lên dữ liệu. Hình 3 dùng trục tung quá rộng nên không nhìn ra mức cải thiện 5–11%.
- **Tóm tắt** trộn hai mẫu số: số chuyến thắng tính trên tất cả chuyến, còn trung vị tính trên chuyến cả hai cùng hoàn thành.
- **Kiểm tra ổn định** chỉ ở điểm treo với α cố định, trong khi đánh giá bay tới 16 m/s.

## Thứ tự làm đề xuất

1. Sửa mô hình lực cản (A1) và chọn tần số điều khiển (A6): hai việc này làm đổi mọi số liệu.
2. Thêm các mốc so sánh ở A2 **trước khi** huấn luyện lại. Kết quả bước này quyết định bài còn giữ được luận điểm cũ hay không.
3. Sửa thầy (A7), quyết định giữ hay bỏ SAC, DAgger và cổng (A3, A4, B3).
4. Chạy nhiều seed và thống kê theo cụm (A5, B4).
5. Viết lại bài sau khi có số liệu mới.
