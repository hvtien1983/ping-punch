# PingPunch Project Summary & Technical Roadmap (Godot 4 C#)

Tài liệu này tóm tắt thông số kỹ thuật cốt lõi và định hướng phát triển cho dự án game đối kháng 2D **Ping! Punch!** trên công cụ **Godot Engine 4.x (C#)**.

---

## 1. Product Core Vision (Tầm nhìn Sản phẩm)

- **Thể loại**: Game đối kháng 2D cục bộ (Face-to-Face 2D Fighting Game).
- **Trải nghiệm đích**: Trận đấu diễn ra trực tiếp giữa 2 người chơi ngồi cạnh nhau (quán cafe, trường học, TTM), mở app là thách đấu ngay trong vài giây mà không cần Internet.
- **Thời lượng 1 trận**: 30 – 90 giây (Format 3 hiệp thắng 2 - Best of 3).
- **Nền tảng công nghệ**: Godot Engine 4.x (.NET C#) + Android Touch UI + ENet / UDP Broadcast Networking.

---

## 2. Core Gameplay Technical Parameters (Ma trận Thông số Kỹ thuật C#)

Dưới đây là bộ thông số cốt lõi đã được cân chỉnh cho chuẩn tọa độ và khung thời gian của **Godot Engine 4.x**:

| Thông số (Parameter) | Giá trị (Value) | Đơn vị (Unit) | Mô tả chi tiết (Description) |
| :--- | :--- | :--- | :--- |
| `moveSpeed` | `350.0f` | pixels/sec | Tốc độ di chuyển ngang của `CharacterBody2D` |
| `jumpForce` | `-550.0f` | pixels/sec | Lực nhảy hướng lên (Godot trục Y hướng xuống) |
| `gravity` | `1200.0f` | pixels/sec² | Trọng lực kéo nhân vật rơi xuống |
| `maxHealth` | `100.0f` | HP | Máu tối đa của mỗi Võ sĩ |
| `inputBufferWindow` | `0.15f` | giây (s) | Cửa sổ lưu tạm nút bấm khi nhân vật bận |
| `hitstunDuration` | `0.24f` | giây (s) | Thời gian choáng khóa hành động khi bị trúng đòn |
| `guardHitstunDuration`| `0.08f` | giây (s) | Thời gian khựng khi đỡ đòn thành công (`Guard`) |
| `guardDamageReduce` | `70.0%` | phần trăm | Tỷ lệ giảm sát thương khi đang ở trạng thái Guard |
| `lightAttackDamage` | `10.0f` | HP | Sát thương đòn đánh nhanh / Đấm nhẹ |
| `heavyAttackDamage` | `25.0f` | HP | Sát thương đòn đánh mạnh / Đấm nặng |
| `knockbackForce` | `320.0f` | pixels/sec | Vận tốc đẩy lùi khi bị trúng đòn |

---

## 3. Development Roadmap (Lộ trình 3 Giai đoạn)

### 📌 Phase 1: MVP Local LAN (Giai đoạn Hiện tại)
- [x] Chuyển đổi toàn bộ tài liệu & kiến trúc sang Godot Engine 4.x (.NET C#).
- [ ] Dựng `LobbyScene.tscn`: Giao diện sảnh chờ, bộ tìm phòng UDP Broadcast `PacketPeerUDP`.
- [ ] Dựng `ArenaScene.tscn` & `FighterPlayer.tscn`: Nhân vật `CharacterBody2D`, Hitbox/Hurtbox `Area2D`.
- [ ] Lập trình `FighterMotor2D.cs` & `FighterHealth.cs`: Đồng bộ ENet RPC, Input Buffer, Hitstun & Guard.
- [ ] Tích hợp `TouchControlsRig.cs`: Cụm nút bấm cảm ứng di động cho Android.

### 📌 Phase 2: Hybrid Online Expansion (Mở rộng Kết nối Hybrid)
- [ ] Tích hợp tính năng tự động chuyển sang Kênh Relay Internet khi gặp mạng Wi-Fi bị bật *AP Isolation*.
- [ ] Bổ sung tùy chọn Checkbox `[ ] Phòng Online Public` trong giao diện tạo phòng.
- [ ] Xây dựng Master Lobby Server tối giản trên Cloud để đăng ký và hiển thị danh sách phòng Online.

### 📌 Phase 3: Engagement & Social Features (Tối ưu Trải nghiệm & Cộng đồng)
- [ ] Tính năng quét mã QR để vào phòng LAN cực nhanh mà không cần đợi danh sách quét.
- [ ] Thẻ kết quả trận đấu (Match Victory Card) dễ dàng chụp ảnh / chia sẻ lên MXH.
- [ ] Chế độ Giải đấu Cục bộ (Local Tournament Mode) cho 4–8 người chơi truyền tay nhau 1-2 thiết bị.

---

## 4. Summary of Project Files (Tóm tắt File Dự án)

- **`README-v2.md`**: Hướng dẫn cài đặt, cấu hình môi trường VS Code + Godot 4 C# và quy trình test Android Hotspot.
- **`CONTEXT-v2.md`**: Quy chuẩn định danh C#, phân tích chi tiết kiến trúc mạng ENet/UDP và cây Node `FighterPlayer.tscn`.
- **`SUMMARY-v2.md`**: Bảng thông số vật lý/combat Godot và lộ trình phát triển 3 giai đoạn.
