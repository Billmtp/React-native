# BÀI 02 (BT05) — THIẾT KẾ GIAO DIỆN CÓ HIỆU ỨNG ĐỘNG (`AnimateApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`AnimateApp`):** https://snack.expo.dev/@karaken510/animateapp

---

## 🧩 Tách Component & Hiệu ứng Animated API

1. **`components/ProgressCard.js`:** Thẻ theo dõi mục tiêu học tập (`current / target` và thanh tiến độ `%`).
2. **`components/ActionButton.js`:** Nút hành động tái sử dụng cho phép cập nhật tiến độ (+1 bài) hoặc đặt lại tiến độ.
3. **`components/AnimatedMessage.js`:** Thông báo hoàn thành sử dụng `Animated.parallel` kết hợp 3 hiệu ứng đồng thời: hiện dần (`opacity`), phóng to nảy (`Animated.spring` trên `scale`) và trượt lên (`translateY`):
   ```jsx
   Animated.parallel([
     Animated.timing(opacity, { toValue: 1, duration: 350, useNativeDriver: false }),
     Animated.spring(scale, { toValue: 1, friction: 5, useNativeDriver: false }),
     Animated.timing(translateY, { toValue: 0, duration: 350, useNativeDriver: false }),
   ]).start();
   ```

---

## 📸 Hình ảnh giao diện thực tế (`AnimateApp`)

![Giao diện AnimateApp](./preview.png)
