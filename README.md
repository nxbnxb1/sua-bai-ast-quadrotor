# Sửa bài AST: LQR + phần bù tuyến tính chưng cất từ NMPC cho quadrotor trong gió

Repo để sửa bản thảo `AESCTE-D-26-07447` (Aerospace Science and Technology, bản ngày 5/10/2026):
*Distilling a wind-aware scenario model predictive controller into a linear residual of a linear quadratic regulator for quadrotors with limited computation*.

**Tình trạng:** mới lập repo và soát xong lượt đầu bản cũ. Chưa sửa nội dung, chưa chạy lại mô phỏng nào.

| Đường dẫn | Nội dung |
|---|---|
| [docs/VAN_DE_BAI_CU.md](docs/VAN_DE_BAI_CU.md) | Các vấn đề của bản cũ, xếp theo mức nặng, kèm số trang và hướng sửa |
| [refs/README.md](refs/README.md) | 37 tài liệu của bản cũ và trạng thái đọc toàn văn |
| [ban_cu/](ban_cu) | Bản PDF đã nộp, giữ nguyên để đối chiếu |

Code của bản cũ: [nxb513/uav-sac-scenario-nmpc-matlab](https://github.com/nxb513/uav-sac-scenario-nmpc-matlab) (MIT), chưa chép sang đây.

## Quy tắc

**Chạy tính toán**
- Máy cá nhân chỉ chạy việc nhẹ (soạn thảo, thống kê nhỏ, vẽ hình từ số liệu có sẵn).
- Mô phỏng, huấn luyện, đánh giá đều chạy bằng GitHub Actions.

**Tài liệu tham khảo**
- Chỉ trích dẫn tài liệu đã đọc toàn văn, và chỉ cho đúng nội dung có trong đó.
- Đọc xong thấy không liên quan thì không dùng.
- Một mệnh đề có thể dẫn nhiều tài liệu.
- Tài liệu không tải được thì ghi `cần tải` kèm DOI trong [refs/README.md](refs/README.md) để tác giả tải.
- Không đưa PDF có bản quyền lên repo (`refs/pdf/` đã nằm trong `.gitignore`).
