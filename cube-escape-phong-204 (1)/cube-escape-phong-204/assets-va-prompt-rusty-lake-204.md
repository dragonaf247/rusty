# 🎨 Hướng Dẫn Tạo Bộ Đồ Họa Rời Chuẩn Game *Rusty Lake* Cho Phòng 204

File `index.html` (đổi tên từ `cube-escape-phong-204.html`) đã được tích hợp sẵn bộ nạp **Hybrid Asset Loader**: game sẽ **tự động nhận diện cả đuôi `.png` lẫn `.webp`** trong thư mục `assets/`, và nếu thiếu file nào thì tự động dùng tranh vector vẽ tay dự phòng.

---

## 1. Cấu Trúc Thư Mục Chuẩn Trên GitHub Pages

```text
/ (Thư mục gốc repository)
├── index.html                    <-- File game chính
└── assets/
    ├── walls/                    <-- 12 bức tường (Tỷ lệ 8:5 — khuyến nghị 1600 × 1000 px)
    │   ├── ch1_west.png
    │   ├── ch1_north.png
    │   ├── ch1_east.png
    │   ├── ch1_south.png
    │   ├── ch2_west.png
    │   ├── ch2_north.png
    │   ├── ch2_east.png
    │   ├── ch2_south.png
    │   ├── ch3_west.png
    │   ├── ch3_north.png
    │   ├── ch3_east.png
    │   └── ch3_south.png
    ├── chars/                    <-- 6 nhân vật & sinh vật (Tỷ lệ 1:1 — 512 × 512 px, nền trong suốt)
    │   ├── goldy_angry.png
    │   ├── goldy_happy.png
    │   ├── goldy_mirror.png
    │   ├── goldy_santa.png
    │   ├── crow_santa.png
    │   └── shadow_204.png
    └── items/                    <-- 34 cổ vật & khối ký ức (Tỷ lệ 1:1 — 512 × 512 px, nền trong suốt)
        └── (Xem danh sách 34 tên file ở Mục 4)
```

---

## 2. Bộ 12 Prompt Bức Tường Phòng (`assets/walls/` — Tỷ lệ `8:5`)

### Chapter I — Căn Phòng Khóa Kín (`23:45`)
1. **`ch1_west.png`** *(Tường Tây: TV CRT + 3 Khẩu hiệu + Đồng hồ)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape art style, muted olive-grey striped vintage wallpaper upper half, dark oak wood paneling lower half, checkered brown-cream floor, Christmas pine garland hanging near ceiling, left side vintage wooden CRT television on stand, center three framed rectangular motivational posters in muted blue red green, right side antique round wall clock, bold dark ink outlines, moody oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render, photorealistic`
2. **`ch1_north.png`** *(Tường Bắc: Cửa sổ đêm tuyết + Két sắt)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape art style, muted olive-grey striped wallpaper and dark oak wainscot, Christmas garland at top, left side dark teal-framed window showing snowy midnight sky and glowing full moon, right side heavy vintage iron safe cabinet with brass wheel dial, bold dark ink outlines, moody oil painting and paper texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render, photorealistic`
3. **`ch1_east.png`** *(Tường Đông: Biển Phòng 204 + Cửa xanh rêu + Đàn Yamaha)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape art style, muted olive-grey striped wallpaper and dark oak wood paneling, center vintage teal wooden door with a Christmas pine wreath hanging on upper panel and small blue nameplate reading "Phòng 204" above door, right corner acoustic wooden guitar leaning against wall, bold dark ink outlines, moody oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`
4. **`ch1_south.png`** *(Tường Nam: Bàn họp 204 + Hộp gỗ + Nến & Thư)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape art style, muted olive-grey vintage room, foreground large oak conference table draped with a crimson and gold Christmas table runner, blue ceramic vase with dark red roses on left of table, locked antique wooden box on right, white wax candle and parchment envelope with red wax seal on far right, bold dark ink outlines, moody oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`

### Chapter II — Bóng Tối Sau Tấm Gương (`23:55`)
5. **`ch2_west.png`** *(Gương Tây: Bảng trắng + Buồng tối rửa ảnh)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape surreal mirror dimension style, deep twilight violet-indigo striped wallpaper and dark plum wood paneling, checkered dusk floor, left side framed vintage whiteboard, right side darkroom photography developing station with overhead safelight and chemical trays, bold dark ink outlines, eerie oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`
6. **`ch2_north.png`** *(Gương Bắc: Két sắt tím + Tủ thuốc + Ấm trà)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape surreal mirror dimension style, deep twilight violet-indigo wallpaper and dark wood paneling, left side ornate indigo iron safe with brass keypad, upper right wooden apothecary wall cabinet, lower right side table with vintage pewter teapot, bold dark ink outlines, eerie oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`
7. **`ch2_east.png`** *(Gương Đông: Cánh cửa phản chiếu)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape surreal mirror dimension style, deep twilight violet-indigo wallpaper and dark wood paneling, center surreal plum-purple wooden door with frosted mirror glass panel and silver winter wreath, bold dark ink outlines, eerie oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`
8. **`ch2_south.png`** *(Gương Nam: Bàn gương + Hộp nhạc + Cân tiểu ly)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape surreal mirror dimension style, deep twilight violet-indigo room, foreground dark plum wooden table, left side antique inlaid wooden music box, right side vintage brass balance scale, bold dark ink outlines, eerie oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`

### Chapter III — Đêm Tiệc Giáng Sinh `00:00` (`23:59`)
9. **`ch3_west.png`** *(Tiệc Tây: Tất Noel + Hộp quà Trùm Cuối)*
   > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape Christmas Eve midnight style, warm vintage green-grey wallpaper and oak wood paneling, upper left red knitted Christmas stocking hanging from brass hook, center wooden pedestal holding a large crimson gift box tied with gold ribbon and electronic brass lock, bold dark ink outlines, warm candlelight oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`
10. **`ch3_north.png`** *(Tiệc Bắc: Cửa sổ pháo hoa + Tủ khóa 4 màu)*
    > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape Christmas Eve style, vintage wallpaper and oak paneling, left side dark teal window looking out at starry winter night sky, right side wooden cabinet with four colored gem buttons in blue red yellow green, bold dark ink outlines, moody oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`
11. **`ch3_east.png`** *(Tiệc Đông: Tủ cầu dao + Cửa 23:59 + Cây thông Noel)*
    > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape Christmas Eve style, vintage wallpaper and oak paneling, left side industrial grey metal electrical breaker box, center teal door with Christmas wreath and small digital clock reading 23:59, right side tall dark green Christmas pine tree, bold dark ink outlines, oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`
12. **`ch3_south.png`** *(Tiệc Nam: Lò sưởi gạch đá + Bàn tiệc 4 đĩa)*
    > `2D hand-painted point-and-click adventure game room wall, Rusty Lake Cube Escape Christmas Eve style, vintage wallpaper, center rustic stone and brick fireplace hearth with pine wreath, foreground oak banquet table with crimson-gold runner, four white porcelain dinner plates lined up on the right side of table, bold dark ink outlines, warm oil painting texture, flat straight-on orthogonal view, 8:5 aspect ratio --no 3d render`

---

## 3. Bộ 6 Prompt Nhân Vật & Sinh Vật (`assets/chars/` — Tỷ lệ `1:1`, Nền Trong Suốt)

1. **`goldy_angry.png`**: `Single 2D game character sprite of a fluffy cream-white Pomeranian puppy looking grumpy and furrowed brows, wearing a tiny red Santa hat and brass collar tag, Rusty Lake Cube Escape hand-drawn ink and muted watercolor style, bold dark ink outline, isolated on pure white background, centered, front-facing --no 3d`
2. **`goldy_happy.png`**: `Single 2D game character sprite of a fluffy cream-white Pomeranian puppy smiling happily with tongue out, wearing a tiny red Santa hat and brass collar tag, Rusty Lake Cube Escape hand-drawn ink and muted watercolor style, bold dark ink outline, isolated on pure white background, centered, front-facing --no 3d`
3. **`goldy_mirror.png`**: `Single 2D game character sprite of a surreal ghostly lavender-tinted fluffy Pomeranian puppy sitting calmly with glowing pale eyes, Rusty Lake Cube Escape hand-drawn ink and muted watercolor style, bold dark ink outline, isolated on pure white background, centered, front-facing --no 3d`
4. **`goldy_santa.png`**: `Single 2D game character sprite of a cute fluffy cream Pomeranian puppy wearing a red Santa hat and a crimson knitted scarf embroidered with snowflakes and bells, Rusty Lake Cube Escape hand-drawn ink and watercolor style, bold dark ink outline, isolated on pure white background, centered --no 3d`
5. **`crow_santa.png`**: `Single 2D game sprite of an eerie black crow wearing a tiny red Santa hat, Rusty Lake Cube Escape hand-drawn ink and watercolor style, bold dark ink outline, isolated on pure white background, centered --no 3d`
6. **`shadow_204.png`**: `Single 2D game sprite of a tall mysterious dark shadow silhouette figure with two glowing white eyes, Rusty Lake Cube Escape corrupted soul ink art style, bold ink outline, isolated on pure white background, centered --no 3d`

---

## 4. Bộ 34 Prompt Cổ Vật & Khối Ký Ức (`assets/items/` — Tỷ lệ `1:1`, Nền Trong Suốt)

> **Mẫu câu chung:** `Single 2D game inventory item icon of [MÔ TẢ], Rusty Lake Cube Escape hand-drawn ink and muted watercolor style, bold dark ink outline, isolated on pure white background, centered, flat lighting --no 3d`

* **Chapter I:** `screwdriver.png`, `brass_key.png`, `hard_bone.png`, `warm_milk.png`, `soft_bone.png`, `clock_gear.png`, `matches.png`, `scissors.png`, `battery_9v.png`, `tv_cable.png`, `remote_empty.png`, `remote_full.png`, `cube_blue.png`, `cube_green.png`, `cube_red.png`, `door_handle.png`
* **Chapter II:** `winding_key.png`, `lighter.png`, `cloth.png`, `weight_7.png`, `weight_4.png`, `tea_leaves.png`, `red_filter.png`, `mirror_cube_dark.png`, `mirror_cube_gold.png`, `mirror_cube_white.png`, `film_roll.png`, `mirror_knob.png`
* **Chapter III:** `ch3_screwdriver.png`, `ch3_matches.png`, `fuse_20a.png`, `cake_knife.png`, `tree_star.png`, `santa_gold_key.png`
