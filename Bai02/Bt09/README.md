# BÀI 02 (BT09) — ỨNG DỤNG FLASHCARD HỌC TỪ VỰNG (`FlashCardApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`FlashCardApp`):** https://snack.expo.dev/@karaken510/flashcardapp

---

## 🧩 Cấu trúc Component & Hiệu ứng Animated

1. **`components/DeckCard.js`:** Thẻ chọn bộ từ vựng hiển thị tên chủ đề, mô tả và số lượng từ.
2. **`components/ProgressBar.js`:** Thanh tiến độ học trực quan theo dạng `1/5 thẻ (%)`.
3. **`components/Flashcard.js`:** Thẻ từ vựng sử dụng `Animated.spring` kết hợp `interpolate` (`scaleX`) để tạo hiệu ứng lật giữa từ tiếng Anh và nghĩa tiếng Việt:
   ```jsx
   const scaleX = anim.interpolate({
     inputRange: [0, 0.5, 1],
     outputRange: [1, 0.08, 1],
   });
   ```
4. **`components/StudyControls.js`:** Cụm nút điều hướng (**Quay lại**, **Tiếp theo**) và đánh dấu trạng thái học (**Đã nhớ**, **Cần ôn tập**).
5. **`components/ResultSummary.js`:** Màn hình tổng kết có hiệu ứng `Animated.parallel` (phóng to + mờ dần) khi hoàn thành bộ từ.

---

## 📸 Hình ảnh giao diện thực tế (`FlashCardApp`)

![Giao diện FlashCardApp](./preview.png)
