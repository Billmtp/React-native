# BÀI 02 (BT02) — THIẾT KẾ TRANG CHỦ ỨNG DỤNG HỌC TẬP (`LearningApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`LearningApp`):** https://snack.expo.dev/@karaken510/learningapp

---

## 🧩 Kiến trúc 4 Component tách riêng

1. **`components/Header.js`:** Lời chào sinh viên và thông tin cá nhân (`name`, `mssv`, `className`) trên nền xanh đậm `#1e3a8a`.
2. **`components/StatCard.js`:** Thẻ thống kê tái sử dụng nhận props `label`, `value`, `color`, hiển thị hàng ngang (`flexDirection: 'row'`) cho số khóa học, tỷ lệ hoàn thành và điểm TB.
   ```jsx
   <View style={[styles.card, { borderTopColor: color }]}>
     <Text style={[styles.value, { color }]}>{value}</Text>
     <Text style={styles.label}>{label}</Text>
   </View>
   ```
3. **`components/CourseCard.js`:** Thẻ môn học hiển thị tên môn, giảng viên, phần trăm và thanh tiến độ động theo màu từng môn.
4. **`components/BottomMenu.js`:** Thanh điều hướng giả lập ở cuối màn hình gồm 4 mục (`Trang chủ`, `Môn học`, `Lịch học`, `Cá nhân`) với trạng thái `active` khi chọn.

---

## 📸 Hình ảnh giao diện thực tế (`LearningApp`)

![Giao diện LearningApp](./preview.png)
