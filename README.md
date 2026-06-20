# com.hungnt.thirdparty.findreference2

Wrapper free cho **Find Reference 2** (Vietlabs) — tool tra cứu reference giữa các asset trong project.
Asset gốc: https://assetstore.unity.com/packages/tools/utilities/find-reference-2-59092

## Cài đặt

Thêm vào `Packages/manifest.json`:

```json
"com.hungnt.thirdparty.findreference2": "https://github.com/HungNT-UPM/com.hungnt.thirdparty.findreference2.git#2.4.3"
```

Hoặc Package Manager → **Add package from git URL** → `https://github.com/HungNT-UPM/com.hungnt.thirdparty.findreference2.git` (thêm `#2.4.3` để pin version).

Mở tool: menu **Window → Find Reference 2**.

## Ghi chú

- Editor-only — toàn bộ code nằm trong assembly `vietlabs.fr2.Editor`, namespace `vietlabs.fr2` (giữ nguyên của asset gốc).
- Folder `FindReference2/` giữ nguyên cấu trúc gốc → có thể kéo thẳng vào `Assets/` để dùng trực tiếp nếu không muốn xài dạng package (nhớ xoá bản package để tránh trùng assembly).
