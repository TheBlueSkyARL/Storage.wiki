# Chào mừng đến với Wiki của Storage!

**Storage** là một hệ thống lưu trữ ảo toàn diện cho các máy chủ Minecraft. Nó thay đổi hoàn toàn cách người chơi quản lý tài nguyên, cung cấp các cơ chế tự động lưu trữ khối khi đào, vật phẩm rơi từ MythicMobs và nông sản.

Wiki này cung cấp các hướng dẫn chi tiết về mọi tính năng, từ các lệnh cơ bản đến Developer API.

## Các Tính Năng Chính

### 1. Kho Khoáng Sản (OreStorage)
Tự động lưu trữ các khoáng sản được đào vào một kho ảo thay vì làm đầy túi đồ thực tế của bạn.
- **Tự động nhặt (Auto-pickup)**: Khối được đào sẽ đi thẳng vào kho ảo.
- **Tự động bán (Auto-sell)**: Hỗ trợ bán vật phẩm trực tiếp từ kho.
- **Hệ thống chuyển vật phẩm**: Dễ dàng gửi khoáng sản cho người chơi khác.
- **Lưu trữ từ mặt đất (Ground-store)**: Tính năng để nhặt tự động các vật phẩm rơi trên mặt đất vào kho.

### 2. Kho MythicMobs (MythicStorage)
Một hệ thống lưu trữ chuyên dụng tự động lưu trữ các vật phẩm tùy chỉnh rơi ra từ quái vật MythicMobs khi người chơi tiêu diệt chúng.
- **Tự động thu thập**: Giữ an toàn cho các vật phẩm hiếm mà không lo bị mất do túi đồ bị đầy.
- **Hệ thống chuyển vật phẩm**: Dễ dàng gửi vật phẩm MythicMobs cho người chơi khác.
- **Tích hợp tốt**: Tương thích hoàn hảo với tất cả các phiên bản MythicMobs hiện đại (4.x, 5.x+).

### 3. Kho Nông Sản (CropStorage)
Được tạo riêng cho những người đam mê làm nông. Tự động thu thập nông sản khi thu hoạch vào một kho lưu trữ ảo riêng biệt.
- Dễ dàng quản lý các trang trại quy mô lớn.
- Tách biệt hoàn toàn với kho chính để giữ túi đồ người chơi luôn sạch sẽ và gọn gàng.
- **Bao gồm thêm các tính năng khác của Storage**

### 4. Hệ Thống Chuyển Đổi Khoáng Sản (Convert)
Cho phép người chơi nén hoặc giải nén các khoáng sản đã lưu trữ một cách dễ dàng.
- **Phôi ↔ Khối (Ingots ↔ Blocks)**: Nhanh chóng chuyển đổi các phôi (e.g. Sắt, Vàng) thành Khối và ngược lại.
- Tiết kiệm không gian và đơn giản hóa các thao tác thực hiện số lượng lớn.

### 5. Hệ Thống Chế Tạo (Crafting)
Một tính năng chế tạo tùy chỉnh chuyên dụng sử dụng trực tiếp các vật phẩm từ kho ảo của bạn.
- Chế tạo các công thức mạnh mẽ trực tiếp qua giao diện GUI.
- Kết hợp nguyên liệu thô từ Kho thường (Storage) và Kho Mythic (MythicStorage).
- Đầu ra hoàn toàn có thể tùy chỉnh (Lore, Enchants, NBT flags, Custom Model Data).

### 6. Hệ Thống Sự Kiện (Events)
Tổ chức các sự kiện tự động trên toàn máy chủ ngay từ plugin.
- **Thi Đào Mỏ (Mining Contests)**: Thi đua đào nhiều khối nhất trong khoảng thời gian giới hạn.
- **Nhân Đôi Tài Nguyên (Double Drop Events)**: Nhân số lượng khoáng sản nhận được trên toàn máy chủ.
- **Sự Kiện Cộng Đồng (Community Events)**: Làm việc cùng nhau hướng tới một mục tiêu chung.

### 7. Hệ Thống Bạn Bè (Friends System)
Một tính năng cho phép bạn và bạn bè của bạn có thể tương tác kho ảo lẫn nhau mà không cần thông qua cơ chế
`Transfer`. Với tính năng này bạn có thể
- Tương tác rút/gửi vật phẩm vào kho ảo bạn bè của bạn và ngược lại 
- Quản lí quyền hạn cho phép rút/gửi
- Hỗ trợ cả 3 kho ảo Storage/MythicStorage/CropStorage

### 8. Hệ thống chuyển giao tài nguyên (Transfer)
Tính năng cho phép bạn có thể chuyển tài nguyên của mình cho người khác
- Hỗ trợ 2 chế độ: Chuyển 1 tài nguyên và Chuyển nhiều tài nguyên cùng lúc
- Lịch sử chuyển giao tài nguyên


## Yêu Cầu
- **Phiên Bản Minecraft**: 1.8.x - 26.1.2
- **Hỗ Trợ Folia**
- **Soft Dependencies**: PlaceholderAPI, WorldGuard, MythicMobs, LuckPerms, MMOItems, MythicLib, PlayerPoints, Vault.

## Links Nhanh
- **[Hướng Dẫn Cấu Hình (Configuration)](/Storage.wiki/vi-VN-Configuration.md)**
- **[Tổng Quan Cơ Chế (Mechanics)](/Storage.wiki/vi-VN-Mechanics.md)**
- **[Lệnh & Quyền Hạn (Commands & Permissions)](/Storage.wiki/vi-VN-Commands-and-Permissions.md)**
- **[Tùy Chỉnh Giao Diện (GUI Customization)](/Storage.wiki/vi-VN-GUI-Customization.md)**
- **[Hệ Thống Chế Tạo (Crafting)](/Storage.wiki/vi-VN-Crafting.md)**
- **[Phù Phép Đặc Biệt (Custom Enchants)](/Storage.wiki/vi-VN-Custom-Enchants.md)**
- **[Vật Liệu Đặc Biệt (Special Materials)](/Storage.wiki/vi-VN-Special-Materials.md)**
- **[PlaceholderAPI Integration](/Storage.wiki/vi-VN-Placeholders.md)**
- **[Developer API](/Storage.wiki/vi-VN-Developer-API.md)**

---
> *Được phát triển bởi VoChiDanh và đươc viết lại + phân phối bởi TheBlueSkyARL*  
> Giấy phép: MIT
