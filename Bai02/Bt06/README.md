# BÀI 02 (BT06) — ỨNG DỤNG QUẢN LÝ THỜI KHÓA BIỂU CÁ NHÂN (`ScheduleApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`ScheduleApp`):** https://snack.expo.dev/@karaken510/scheduleapp

---

## 🧩 Cấu trúc Component

1. **`components/Header.js`:** Hiển thị tên ứng dụng (`ScheduleApp - Thời khóa biểu`) cùng họ tên, MSSV và lớp của sinh viên.
2. **`components/DaySelector.js`:** Thanh chọn 7 ngày trong tuần (`T2` → `CN`) xếp hàng ngang, đổi màu nền khi chọn ngày.
3. **`components/ScheduleCard.js`:** Thẻ môn học hiển thị tên môn, giờ học, phòng học, giảng viên và viền màu phân biệt từng môn:
   ```jsx
   <View style={[styles.card, { borderLeftColor: item.color }]}>
     <Text style={styles.subject}>{item.subject}</Text>
     <Text style={styles.info}>Phòng học: {item.room}</Text>
     <Text style={styles.info}>Giảng viên: {item.lecturer}</Text>
   </View>
   ```
4. **`App.js`:** Quản lý state `selectedDay`, lọc danh sách lịch học theo ngày đã chọn và hiển thị thông báo khi ngày không có lịch học (ví dụ `CN`).

---

## 📸 Hình ảnh giao diện thực tế (`ScheduleApp`)

![Giao diện ScheduleApp](./preview.png)
