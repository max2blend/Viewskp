# M2B Viewskp - Mobile 3D SketchUp (.skp) Reviewer PWA

Mở và review trực tiếp file **SketchUp (`.skp`, v3 - 2026+)** ngay trên điện thoại và máy tính, chạy **100% offline trên trình duyệt** bằng **OpenSKP + Web Worker + Three.js WebGL2**, không cần tải file lên server.

## Tính năng chính
- **Mở trực tiếp `.skp` offline:** Không cần convert qua `.glb`, giữ nguyên cây instancing (`InstancedMesh`), vật liệu/texture (tự hạ cỡ tối đa 1024px trên di động), **Chế độ nhẹ (Lite Mode)** tiết kiệm RAM.
- **Chuẩn workflow SketchUp:** Chuyển nhanh **Scene** đã lưu (hỗ trợ cả Perspective & Parallel Ortho) + 6 góc nhìn chuẩn (Iso, Bằng, Trước, Sau, Trái, Phải), bật/tắt **Tag (Layer)** và **Outliner (Group/Component)**.
- **Công cụ review thực chiến:**
  - **Mặt cắt 3D (Section Plane):** Cắt theo trục X / Y / Z, kéo thanh trượt mượt, đảo chiều cắt.
  - **Đo khoảng cách 3D (Tape Measure):** Chạm 2 điểm trên bề mặt 3D, hiển thị kích thước theo `mm / cm / m`.
  - **Chấm điểm Review (3D Pins):** Bấm lên mô hình gắn ghi chú số thứ tự `#1, #2...` lưu tự động vào kho máy và **Xuất ảnh chụp Review (PNG)** kèm bảng chú thích.
  - **Chống xoay nhầm trên di động:** Nút **Ghim màn hình** khóa điều khiển 3D, nút đổi nhanh 1 ngón **Xoay / Trượt**, khóa cử chỉ vuốt thoát của Safari iPhone.
- **Kho mô hình Offline (IndexedDB)** + Song ngữ **Việt / Anh**.

## Build & Test
```bash
npm install
npm run build
npm test
```
