# Thực hành CT482 trên GitHub Codespaces — không cài lại khi đổi phòng máy

> Hướng dẫn đầy đủ từng buổi (Buổi 0: đăng ký và tạo codespace, Buổi 1–7: bài thực hành) nằm trong thư mục [`huong-dan/`](huong-dan/).

## 1. Ý tưởng

Môi trường không nằm trên ổ cứng máy phòng thực hành (bị đóng băng/ghost lại), mà nằm trong **một codespace** — máy ảo Linux trên GitHub, mở bằng trình duyệt. Mỗi sinh viên có một codespace riêng. Trong đó cụm Hadoop/Spark chạy bằng đúng `docker-compose.yml` của bộ môi trường `bigdata-lab:2026.10` (Docker-in-Docker).

| | Cách cũ (Docker trên máy phòng lab) | Codespaces |
|---|---|---|
| Đổi phòng / đổi máy | Cài Docker, build/nạp image lại | Mở lại trình duyệt, cụm tự bật |
| Dữ liệu HDFS, Hive, Kafka | Mất khi máy được khôi phục | Giữ trong codespace giữa các buổi |
| Bài làm (`src/`) | Chép USB | `git commit` + `git push` |
| Yêu cầu máy phòng lab | ≥ 8 GB RAM, 15 GB đĩa, quyền admin | Chỉ cần trình duyệt + Internet |
| Làm ở nhà | Cài lại từ đầu | Cùng một codespace |

Cấu hình nằm trong thư mục `.devcontainer/`. Cùng cấu hình này cũng chạy được trên máy cá nhân bằng VS Code + tiện ích Dev Containers (mục 6).

## 2. Lần đầu (khoảng 5–15 phút, chỉ một lần)

1. Có tài khoản GitHub; nên xác minh **GitHub Student Developer Pack** bằng email trường để có quota lớn hơn (mục 4).
2. Mở repo (bản của mình: *Use this template*) → **Code → Codespaces → `...` → New with options** → Machine type **2-core** (mặc định; chọn 4-core nếu cần chạy nhanh hơn) → **Create codespace**.
3. Chờ log tạo xong (tải image, sinh dữ liệu mẫu, tự bật cụm lõi). Khi terminal hiện `Cụm đã sẵn sàng`, gõ:
   ```bash
   lab status     # 8 container healthy, Live datanodes (2), Total Nodes:2
   lab ui         # đường dẫn Web UI
   ```

## 3. Mỗi buổi thực hành (ở bất kỳ phòng nào, hoặc ở nhà)

1. Vào https://github.com/codespaces → bấm tên codespace của mình. Cụm lõi **tự khởi động** (30–90 giây).
2. Làm bài theo hướng dẫn từng buổi như cũ — các lệnh `docker exec -it namenode bash`, `docker exec -it spark-master spark-submit ...` giữ nguyên.
3. Đầu buổi gõ **`lab buoi N`** (N = số buổi, ví dụ `lab buoi 3`): bật đúng dịch vụ của buổi đó và tắt dịch vụ bổ sung không dùng. Buổi 0, 1, 2, 5, 7 chỉ cần cụm lõi; Buổi 3 thêm Hive, Buổi 4 thêm HBase + MongoDB, Buổi 6 thêm Kafka. Lệnh lẻ `lab hive`, `lab nosql`, `lab kafka`, `lab stop-extras` vẫn dùng được. Gõ `lab` để xem tất cả lệnh.
   Khi mở lại codespace, dịch vụ bổ sung còn bật từ lần trước được tự tắt (`KEEP_EXTRAS=0` trong `.devcontainer/cau-hinh.env`).
   Khi giảng viên thông báo có bản sửa, gõ `lab update` để nhận bản mới (repo tạo từ template không tự cập nhật).
4. Web UI: tab **PORTS** cạnh TERMINAL → biểu tượng quả địa cầu; hoặc bấm link từ `lab ui`.
5. Cuối buổi: `git add src && git commit -m "Lab N" && git push`, rồi **dừng codespace** (github.com/codespaces → `...` → *Stop codespace*) để không tốn core-hour. Codespace đã dừng vẫn tính dung lượng lưu trữ: nghỉ hơn 2 tuần hoặc xong học phần thì kiểm tra đã push đủ rồi xoá, xem [Buổi 0, Bước 17](huong-dan/buoi0-dang-ky-va-chuan-bi.md).

## 4. Quota và lựa chọn cấu hình máy

Codespaces tính theo **core-hour** (số nhân × số giờ chạy) và **dung lượng đĩa** (GB-tháng, tính cả khi codespace dừng).

| Tài khoản | Core-hour/tháng | Giờ chạy máy 4 nhân | Giờ chạy máy 2 nhân | Lưu trữ |
|---|---|---|---|---|
| GitHub Free | 120 | 30 giờ | 60 giờ | 15 GB |
| Sinh viên đã xác minh (Student Pack) | 180 | 45 giờ | 90 giờ | 20 GB |

Ví dụ buổi thực hành 3 giờ: máy 2 nhân tốn 6 core-hour, máy 4 nhân tốn 12 core-hour → sinh viên đã xác minh đủ khoảng 30 buổi/tháng (2 nhân) hoặc 15 buổi/tháng (4 nhân).
Mỗi sinh viên dùng quota của tài khoản cá nhân.

**Mặc định là máy 2 nhân / 8 GB** (`hostRequirements` trong `.devcontainer/devcontainer.json`): đủ cho cụm lõi cộng dịch vụ bổ sung của **một** bài (`lab hive`, `lab nosql` hoặc `lab kafka`; tắt bằng `lab stop-extras` khi xong). Không nên bật **tất cả** dịch vụ bổ sung cùng lúc trên máy này: đo trên Codespaces thật chỉ còn ~2 GB RAM trống, job Spark có thể lỗi ngẫu nhiên. Máy 4 nhân / 16 GB chạy nhanh hơn khoảng 1,6 lần nhưng tốn gấp đôi quota — nên dùng cho bài nặng (MLlib, dữ liệu 5 triệu dòng).

**Dung lượng đĩa** (đo thực tế, ước tính cho quota lưu trữ): cụm lõi ≈ 6,4 GB (image `bigdata-lab` 4,7 GB + nền dev container 1,7 GB); thêm toàn bộ image dịch vụ bổ sung ≈ 13,7 GB. Tài khoản Free (15 GB) nên tắt và xoá image dịch vụ không còn dùng (`docker image rm apache/hive:4.2.1` sau Lab 3...).

## 5. Lưu ý

- Codespace **tự dừng sau 30 phút không thao tác** (mặc định). Job dài: giữ tab mở và tương tác định kỳ, hoặc tăng *Default idle timeout* trong github.com/settings/codespaces.
- Codespace **không mở lại quá lâu sẽ bị tự xoá** (mặc định 30 ngày) → luôn `git push` bài làm. Dữ liệu HDFS chỉ là dữ liệu học, sinh lại được bằng `lab data`.
- Hết quota thì không mở được codespace đến kỳ sau; file vẫn còn, có thể *Export changes to a branch*.
- Liên kết bên trong Web UI dùng tên container (`http://nodemanager1:8042/...`) — đổi bằng link tương ứng từ `lab ui`, như README mục 7.
- Cần Internet ổn định trong phòng máy (chỉ truyền giao diện, không tải image).

## 6. Phương án dự phòng (cùng cấu hình)

- **Máy cá nhân có Docker**: VS Code + tiện ích *Dev Containers* → *Reopen in Container*. Dữ liệu nằm trong volume Docker của máy đó.
- **Không có Internet**: nạp image từ tệp (`docker load`), chạy `docker compose up -d` trực tiếp.
