# Đào tạo Lái xe Thanh Hoá — Partner SDK Demo

Repo HTML tĩnh gọn nhẹ để nhúng SDK mô phỏng sa hình 3D và deploy nhanh lên Vercel.

## Cấu hình hiện tại

Trong `index.html`:
- `src`: `https://car-exam-603989591127.asia-southeast1.run.app/partner-sdk.js`
- `data-partner`: `trungtam_local_1`
- `data-container`: `#sahinh-app`

## Deploy lên Vercel

Không cần build command hay cài `node_modules`.

- **Cách 1 (CLI):**
  ```bash
  npx vercel --prod
  ```
- **Cách 2 (Git):** Push repo lên GitHub rồi import vào Vercel (Framework Preset: **Other**).

> Sau khi có domain Vercel (vd `https://xxx.vercel.app`), nhớ thêm domain đó vào `allowedDomains` của partner `trungtam_local_1` trong `car-exam/utils/server/partnerConfigCore.ts` và deploy lại `car-exam`.
