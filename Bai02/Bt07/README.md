# BÀI 02 (BT07) — ỨNG DỤNG ĐẶT LỊCH DỊCH VỤ (`BookingApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`BookingApp`):** https://snack.expo.dev/@karaken510/bookingapp

---

## 🧩 Cấu trúc Màn hình & Component

1. **Màn hình (`screens/`):**
   * **`HomeScreen.js`:** Banner giới thiệu và danh sách dịch vụ bằng `FlatList`.
   * **`ServiceDetailScreen.js`:** Hiển thị hình ảnh, thời lượng, giá, mô tả chi tiết dịch vụ và nút **Đặt lịch dịch vụ này**.
   * **`BookingScreen.js`:** Chọn ngày (`DateSelector`), chọn giờ (`TimeSlot`), nhập tên khách hàng (`TextInput`) và xác nhận.
   * **`ConfirmationScreen.js`:** Hiển thị thông báo đặt lịch thành công kèm `BookingSummary`, hỗ trợ **Thay đổi lịch hẹn** hoặc **Về trang chủ**.
2. **Component (`components/`):** `ServiceCard.js`, `DateSelector.js`, `TimeSlot.js`, `BookingSummary.js`.
3. **`App.js`:** Điều hướng Stack giữa 4 màn hình (`Home` → `Detail` → `Booking` → `Confirmation`) và truyền tham số dịch vụ, thông tin đặt lịch:
   ```jsx
   {screen === 'Home' && <HomeScreen services={SERVICES} onSelectService={...} />}
   {screen === 'Detail' && <ServiceDetailScreen service={selectedService} ... />}
   {screen === 'Booking' && <BookingScreen service={selectedService} ... />}
   {screen === 'Confirmation' && <ConfirmationScreen booking={booking} ... />}
   ```

---

## 📸 Hình ảnh giao diện thực tế (`BookingApp`)

![Giao diện BookingApp](./preview.png)
