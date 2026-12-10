# BÀI 02 (BT03) — THIẾT KẾ DANH SÁCH SẢN PHẨM CÓ THỂ TÁI SỬ DỤNG (`ProductApp`)

* **Sinh viên:** Lê Trần Thạnh · **MSSV:** CD-CNTT18B27 · **Lớp:** CĐ-CNTT18B
* **Link ứng dụng Expo Snack (`ProductApp`):** https://snack.expo.dev/@karaken510/productapp

---

## 🧩 Cấu trúc Component & Kết xuất danh sách

1. **`components/ProductCard.js`:** Component tái sử dụng nhận dữ liệu qua `props` (`name`, `category`, `price`, `description`, `image`), bố cục Flexbox ngang gồm ảnh sản phẩm bo góc bên trái và thông tin chi tiết bên phải:
   ```jsx
   export default function ProductCard({ name, price, image, description, category }) {
     return (
       <View style={styles.card}>
         <Image source={{ uri: image }} style={styles.img} />
         <View style={styles.body}>
           <Text style={styles.cat}>{category}</Text>
           <Text style={styles.name}>{name}</Text>
           <Text style={styles.desc} numberOfLines={2}>{description}</Text>
           <Text style={styles.price}>{price.toLocaleString('vi-VN')} ₫</Text>
         </View>
       </View>
     );
   }
   ```
2. **`App.js`:** Khởi tạo mảng 6 sản phẩm công nghệ (Laptop, Tai nghe, Bàn phím, Chuột, Màn hình) và kết xuất tối ưu bằng `FlatList`:
   ```jsx
   <FlatList
     data={PRODUCTS}
     keyExtractor={(item) => item.id}
     renderItem={({ item }) => <ProductCard {...item} />}
   />
   ```

---

## 📸 Hình ảnh giao diện thực tế (`ProductApp`)

![Giao diện ProductApp](./preview.png)
