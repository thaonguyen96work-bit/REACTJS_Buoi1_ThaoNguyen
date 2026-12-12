# Hướng dẫn chạy

1. Tạo project: `npx create-react-app bai-tap-layout`
2. Copy folder `BaiTapLayoutComponent` vào `src/`
3. Thêm CDN Bootstrap 4 vào `public/index.html` (trong `<head>`):

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/css/bootstrap.min.css" />
```
và cuối `<body>` (cho nút menu responsive):
```html
<script src="https://cdn.jsdelivr.net/npm/jquery@3.5.1/dist/jquery.slim.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@4.6.2/dist/js/bootstrap.bundle.min.js"></script>
```
4. Sửa `src/App.js`:

```jsx
import BaiTapThucHanhLayout from "./BaiTapLayoutComponent/BaiTapThucHanhLayout";

function App() {
  return <BaiTapThucHanhLayout />;
}
export default App;
```
5. `npm start`
