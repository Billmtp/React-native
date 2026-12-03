# BÀI 01 — THIẾT KẾ ỨNG DỤNG CÁ NHÂN (`MyApp_V1`)

## 👨‍🎓 Thông tin sinh viên
* **Họ và tên:** Lê Trần Thạnh
* **Mã sinh viên (MSSV):** CD-CNTT18B27
* **Lớp:** CĐ-CNTT18B
* **Trường:** Trường Cao đẳng Kỹ thuật Công nghệ Nha Trang
* **Link ứng dụng Expo Snack (`MyApp_V1`):** https://snack.expo.dev/@karaken510/myapp_v1

---

## 💡 1. Ý tưởng ứng dụng — **MyStudyNote**
**MyStudyNote** là ứng dụng di động cá nhân hỗ trợ sinh viên quản lý học tập và ghi chú việc cần làm hàng ngày. Ứng dụng hiển thị thẻ thông tin sinh viên kèm tiến độ hoàn thành công việc trực quan, cho phép thêm nhanh nhiệm vụ học tập mới, đánh dấu hoàn thành và xóa các mục không cần thiết.

---

## ⚙️ 2. Danh sách chức năng chính
1. **Hiển thị thông tin cá nhân & thống kê tiến độ:** Hiển thị Họ tên, MSSV, Lớp, Trường cùng 3 chỉ số cập nhật tự động: **Tổng việc**, **Đã xong**, **Còn lại**.
2. **Thêm nhiệm vụ / ghi chú mới:** Nhập nội dung vào ô `TextInput` và nhấn nút **Thêm** để đưa vào đầu danh sách.
3. **Đánh dấu hoàn thành:** Chạm vào từng mục công việc để chuyển trạng thái giữa Chưa xong (`⬜`) và Đã xong (`✅`, chữ gạch ngang).
4. **Xóa công việc:** Nhấn nút **Xóa** trên từng dòng để loại bỏ mục tương ứng khỏi danh sách.

---

## 🧩 3. Thiết kế kiến trúc Component

```mermaid
flowchart TD
    App["App.js (Quản lý state tasks, text & hàm xử lý)"]
    App --> Header["Header.js (Thanh tiêu đề ứng dụng)"]
    App --> ProfileCard["ProfileCard.js (Thẻ sinh viên & thống kê)"]
    App --> TaskInput["TaskInput.js (Ô nhập & nút Thêm)"]
    App --> TaskList["TaskList.js (Danh sách công việc)"]
    App --> Footer["Footer.js (Chân trang & phiên bản)"]
```

### Bảng mô tả chức năng từng Component

| Component | Đường dẫn | Props nhận vào | Chức năng chính |
| :--- | :--- | :--- | :--- |
| **`App`** | `App.js` | *(Root component)* | Khởi tạo và quản lý state `text`, `tasks`; cung cấp các hàm `handleAdd`, `handleToggle`, `handleDelete` và lắp ghép 5 component con trong `SafeAreaView` + `ScrollView`. |
| **`Header`** | `components/Header.js` | *(Không)* | Hiển thị tên ứng dụng **MyStudyNote** và mô tả phiên bản `MyApp_V1` trên nền xanh nổi bật. |
| **`ProfileCard`** | `components/ProfileCard.js` | `total`, `completed` | Hiển thị thông tin sinh viên và 3 ô thống kê số lượng công việc (**Tổng việc**, **Đã xong**, **Còn lại**). |
| **`TaskInput`** | `components/TaskInput.js` | `value`, `onChangeText`, `onAdd` | Cung cấp ô nhập liệu `TextInput` và nút `TouchableOpacity` **Thêm** để tạo công việc mới. |
| **`TaskList`** | `components/TaskList.js` | `tasks`, `onToggle`, `onDelete` | Hiển thị danh sách công việc (hoặc thông báo trống), hỗ trợ chạm để đánh dấu hoàn thành và nút **Xóa** từng mục. |
| **`Footer`** | `components/Footer.js` | *(Không)* | Hiển thị thanh chân trang gồm tên phiên bản `MyApp_V1` và tác giả. |

---

## 📸 4. Giao diện ứng dụng chạy thực tế trên Expo Snack (`MyApp_V1`)

![Giao diện ứng dụng MyApp_V1 trên Expo Snack](./preview.png)
