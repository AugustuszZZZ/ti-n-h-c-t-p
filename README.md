# Theo Dõi Tiến Trình Làm Bài (Offline & Riêng Tư)

Ứng dụng web đơn tệp (`index.html`) giúp theo dõi tiến độ làm bài tập, ôn thi hoặc dự án cá nhân với các chỉ số đo phần trăm chi tiết, hoạt động **100% offline**, không cần server hay kết nối Internet.

---

## 1. Cách sử dụng offline

- Mở trực tiếp tệp `index.html` bằng bất kỳ trình duyệt nào (Chrome, Edge, Safari, Firefox) trên Windows, macOS hoặc điện thoại.
- Không cần cài đặt Node.js, cơ sở dữ liệu hay công cụ phụ trợ.
- Toàn bộ dữ liệu được lưu cục bộ trong `localStorage` của trình duyệt trên thiết bị hiện tại (`study_progress_tracker_v1`).

---

## 2. Các chế độ đo phần trăm (`%`)

Mỗi bài làm hỗ trợ 1 trong 3 cách tính phần trăm:

1. **Danh sách đầu việc (`Checklist`)**:
   - Chia bài làm thành từng đầu việc nhỏ.
   - Phần trăm tự động tính theo công thức: `số đầu việc đã xong / tổng số đầu việc × 100%`.
   - Có thể thêm nhanh đầu việc mới hoặc xóa trực tiếp trên thẻ bài làm.
2. **Đếm câu / trang (`Counter`)**:
   - Đặt mục tiêu (ví dụ `40 câu`, `25 trang`, `12 bài`).
   - Nhấn `+1`, `+5`, `-1` hoặc nhập trực tiếp số lượng đã làm; hệ thống tự quy đổi sang `%`.
3. **Thanh kéo thủ công (`Slider`)**:
   - Kéo thanh trượt từ `0%` đến `100%` hoặc chọn nhanh các mốc `0%`, `25%`, `50%`, `75%`, `100%`.

Ngoài phần trăm từng bài, bảng tổng quan còn tính:
- **Tiến độ chung (`%`)**: Trung bình phần trăm của toàn bộ các bài làm.
- **Tỷ lệ bài hoàn thành (`100%`)**, số bài đang làm, số bài chưa làm và bài sắp/quá hạn (trong 3 ngày tới).
- **Tiến độ theo từng môn học**: Nhấn trực tiếp vào từng môn để lọc danh sách bài làm.

---

## 3. Sao lưu và chuyển dữ liệu giữa các thiết bị

Vì dữ liệu lưu riêng trên từng trình duyệt, bạn nên sao lưu định kỳ:

- **Xuất JSON**: Nhấn **Xuất JSON** ở góc trên để tải về tệp `tien-trinh-lam-bai-YYYY-MM-DD.json`.
- **Nhập JSON**: Nhấn **Nhập JSON** và chọn tệp sao lưu; bạn có thể chọn **Gộp thêm** (giữ bài cũ và thêm bài mới) hoặc **Thay thế toàn bộ**.
- **Sao chép báo cáo**: Nhấn **Sao chép báo cáo** để copy nhanh bảng tổng kết phần trăm dạng văn bản thuần.

---

## 4. Chia sẻ cho nhiều người & Duy trì lâu dài trên GitHub Private

### Chia sẻ không cần hệ thống online
- Bạn chỉ cần gửi **duy nhất tệp `index.html`** qua USB, thư mục chia sẻ mạng LAN, LocalSend/PairDrop hoặc tin nhắn nội bộ.
- Người nhận lưu về máy và mở bằng trình duyệt là dùng được ngay; dữ liệu của mỗi người được lưu riêng trên máy của họ.

### Duy trì lâu dài với GitHub Private
- Lưu thư mục dự án (`index.html` và `README.md`) lên một repository **Private** trên GitHub để quản lý phiên bản (`git commit`, `git tag`).
- Khi muốn nâng cấp tính năng hoặc giao diện, chỉ cần chỉnh sửa trực tiếp trong `index.html`, test trên trình duyệt và phát hành bản cập nhật mới — dữ liệu JSON đã xuất trước đó luôn tương thích để nhập lại.
