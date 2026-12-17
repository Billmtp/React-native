# BÀI 02 (BT10) — ỨNG DỤNG GIỎ HÀNG MINI VỚI REDUX (`ShoppingApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`ShoppingApp`):** https://snack.expo.dev/@karaken510/shoppingapp

---

## 🧩 Cấu trúc Redux Store & Component

1. **Redux Store (`store/`):**
   * **`store/cartReducer.js`:** Quản lý các action `ADD_TO_CART`, `INCREMENT_QTY`, `DECREMENT_QTY`, `REMOVE_FROM_CART`, `CLEAR_CART`.
   * **`store/store.js`:** Khởi tạo Redux store và bọc ứng dụng bằng `<Provider store={store}>`.
2. **Component (`components/`):**
   * **`ProductCard.js`:** Hiển thị danh sách 8 sản phẩm kèm nút **+ Thêm**.
   * **`ProductDetail.js`:** Màn hình xem chi tiết sản phẩm và thêm vào giỏ hàng.
   * **`CartBadge.js`:** Biểu tượng giỏ hàng trên Header cập nhật tự động tổng số lượng từ Redux state.
   * **`CartItem.js`:** Tăng/giảm số lượng và xóa sản phẩm khỏi giỏ.
   * **`CartSummary.js`:** Tính tổng số lượng, tổng tiền tự động và chuyển sang màn hình thanh toán giả lập (**Đặt hàng thành công!**).

---

## 📸 Hình ảnh giao diện thực tế (`ShoppingApp`)

![Giao diện ShoppingApp](./preview.png)
