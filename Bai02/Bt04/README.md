# BÀI 02 (BT04) — XÂY DỰNG ỨNG DỤNG NHIỀU MÀN HÌNH (`MultiScreenApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`MultiScreenApp`):** https://snack.expo.dev/@karaken510/multiscreenapp

---

## 🧩 Cấu trúc Màn hình & Điều hướng (Stack + Tab Navigation)

1. **`screens/HomeScreen.js`:** Màn hình trang chủ giới thiệu ứng dụng và nút điều hướng sang `ListScreen`.
2. **`screens/ListScreen.js`:** Hiển thị danh sách các khóa học; khi chạm vào từng mục sẽ truyền đối tượng `item` sang `DetailScreen`.
3. **`screens/DetailScreen.js`:** Hiển thị chi tiết mã môn, số tín chỉ, mức độ, mô tả và nút **← Quay lại danh sách** để quay về `ListScreen`.
4. **`screens/ProfileScreen.js`:** Màn hình hồ sơ cá nhân trong thanh Tab phía dưới (`Trang chủ`, `Danh sách`, `Cá nhân`).
5. **`App.js`:** Quản lý trạng thái điều hướng Stack (`selectedItem`) kết hợp Bottom Tab (`Home`, `List`, `Profile`):
   ```jsx
   {selectedItem ? (
     <DetailScreen item={selectedItem} onBack={() => setSelectedItem(null)} />
   ) : tab === 'Home' ? (
     <HomeScreen onGoList={() => switchTab('List')} />
   ) : tab === 'List' ? (
     <ListScreen items={COURSES} onSelect={openDetail} />
   ) : (
     <ProfileScreen />
   )}
   ```

---

## 📸 Hình ảnh giao diện thực tế (`MultiScreenApp`)

![Giao diện MultiScreenApp](./preview.png)
