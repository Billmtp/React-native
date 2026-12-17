# BÀI 02 (BT08) — ỨNG DỤNG KHÁM PHÁ ĐỊA ĐIỂM DU LỊCH (`TravellingApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`TravellingApp`):** https://snack.expo.dev/@karaken510/travellingapp

---

## 🧩 Cấu trúc Component & Điều hướng (Tab + Drawer + Stack)

1. **`components/TravelHeader.js`:** Thanh tiêu đề kèm nút mở Drawer Navigation (`☰`).
2. **`components/CategoryList.js`:** Bộ lọc danh mục du lịch ngang (`Tất cả`, `Biển đảo`, `Núi rừng`, `Di sản`).
3. **`components/DestinationCard.js`:** Thẻ địa điểm du lịch (6 địa danh nổi bật Việt Nam) hỗ trợ nhấn xem chi tiết và thả tim yêu thích (`♥/♡`).
4. **`components/FavoriteCard.js`:** Thẻ hiển thị địa điểm đã lưu trong tab **Yêu thích** kèm nút **Bỏ yêu thích**.
5. **`components/ProfileInfo.js`:** Hiển thị hồ sơ sinh viên và tổng số địa điểm yêu thích trong tab **Cá nhân**.
6. **`App.js`:** Kết hợp Bottom Tab (`Trang chủ`, `Yêu thích`, `Cá nhân`), Drawer Menu (`Giới thiệu`, `Cài đặt`, `Liên hệ`) và Stack chi tiết địa điểm.

---

## 📸 Hình ảnh giao diện thực tế (`TravellingApp`)

![Giao diện TravellingApp](./preview.png)
