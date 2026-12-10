# BÀI 02 (BT01) — THIẾT KẾ GIAO DIỆN (`MyApp_V2`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`MyApp_V2`):** https://snack.expo.dev/@karaken510/myapp_v2

---

## 🧩 Các thay đổi nâng cấp giao diện từ `MyApp_V1` sang `MyApp_V2`

1. **`components/Header.js`:** Nâng cấp sang nền tối (`#0f172a`), hiển thị nhãn phiên bản `MYAPP V2`, huy hiệu phần trăm hoàn thành và thanh tiến độ (`barBg`, `barFill`) co giãn động theo `progress`.
   ```jsx
   <View style={styles.barBg}>
     <View style={[styles.barFill, { width: progress + '%' }]} />
   </View>
   ```
2. **`components/ProfileCard.js`:** Bổ sung ảnh đại diện chữ cái (`LT`), bố cục Flexbox ngang (`flexDirection: 'row'`) và 3 thẻ thống kê màu phân biệt (`Tổng việc`, `Đã xong`, `Đang làm`).
3. **`components/FilterBar.js`:** Component mới tạo bộ lọc dạng tab (`Tất cả`, `Đang làm`, `Đã xong`) có trạng thái nổi bật khi chọn.
4. **`components/TaskItem.js`:** Bổ sung viền trái đổi màu theo trạng thái (`#1d4ed8` đang làm → `#16a34a` đã xong), nhãn phân loại `tag` và hiệu ứng gạch ngang khi hoàn thành.

---

## 📸 Hình ảnh giao diện thực tế (`MyApp_V2`)

![Giao diện MyApp_V2](./preview.png)
