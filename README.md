# Ping! Punch! - 2D Local Multiplayer Fighting Game (Godot 4 C#)

**Ping! Punch!** (Repo: `ping-punch`, C# Namespace: `PingPunch`) là game đối kháng 2D tốc độ cao chơi mặt-đối-mặt (Face-to-Face) dành cho thiết bị di động Android. Game vận hành theo cơ chế **Local-First**, kết nối trực tiếp qua mạng LAN Wi-Fi hoặc Wi-Fi Hotspot (Phát Wi-Fi từ điện thoại) mà không cần truy cập Internet. 

Dự án được xây dựng trên **Godot Engine 4.x (.NET C#)** kết hợp **Visual Studio Code**, mang lại hiệu năng tối ưu, kích thước bộ cài siêu nhẹ và tốc độ build nhanh chóng.

---

## Key Features (Tính năng cốt lõi)

- **Zero-Setup LAN Matchmaking**: Tự động phát hiện phòng đấu trong cùng mạng LAN/Hotspot bằng gói tin UDP Broadcast (`PacketPeerUDP`), không cần nhập mã IP thủ công.
- **Godot High-Level Multiplayer**: Tận dụng `ENetMultiplayerPeer` và thuộc tính `[Rpc]` trong Godot C# để đồng bộ trạng thái nhân vật và đòn đánh mượt mà.
- **Host-Authoritative Combat System**: Máy Host xử lý toàn bộ logic tính toán va chạm sát thương (`Area2D`), máu (`FighterHealth`), thời gian choáng (`Hitstun`) và lực đẩy lùi (`Knockback`) để đảm bảo tính công bằng và chống lệch hình.
- **Input Buffer System**: Bộ đệm lưu trữ lệnh bấm (`0.15s`) giúp nhân vật tự động tung chiêu ngay khi vừa thoát trạng thái hồi đòn (Recovery/Hitstun).
- **Custom Touch UI Controls**: Giao diện điều khiển cảm ứng được thiết kế tối ưu cho màn hình ngang Android, tự động gán điều khiển cho nhân vật của máy cục bộ.
- **Online-Ready Architecture**: Thiết kế sẵn khung kết nối mở rộng cho tính năng phòng Online Public (Phase 2).

---

## Project Directory Structure (Cấu trúc thư mục)

```text
ping-punch/
├── .godot/                     # Cache nội bộ của Godot Engine
├── .vscode/                    # Cấu hình launch.json & tasks.json cho VS Code (C# Debug)
├── Assets/                     # Tài nguyên đồ họa, âm thanh, font chữ
│   ├── Audio/
│   ├── Fonts/
│   └── Sprites/
├── Scenes/                     # Các Scene chính của game (.tscn)
│   ├── LobbyScene.tscn         # Sảnh chờ, tạo phòng & danh sách phòng LAN
│   └── ArenaScene.tscn         # Sàn đấu 2D trực tiếp
├── Prefabs/                    # Node mẫu tái sử dụng (.tscn)
│   └── FighterPlayer.tscn      # Prefab nhân vật chính (CharacterBody2D + Hitbox/Hurtbox)
├── Scripts/                    # Mã nguồn C# lõi (.cs)
│   ├── Networking/
│   │   ├── FightingNetworkManager.cs   # Quản lý ENet MultiPeer & chuyển Scene
│   │   └── FightingNetworkDiscovery.cs # UDP Broadcast gửi/nhận thông tin phòng LAN
│   ├── Combat/
│   │   ├── FighterMotor2D.cs           # Xử lý di chuyển 2D, nhảy, Input Buffer & Guard
│   │   ├── FighterHealth.cs            # Máu, nhận sát thương, Hitstun & Knockback
│   │   ├── Hitbox2D.cs                 # Xử lý đòn đánh gây sát thương (Area2D)
│   │   └── Hurtbox2D.cs                # Xử lý vùng nhận đòn (Area2D)
│   └── UI/
│       ├── LanLobbyUI.cs               # Giao diện sảnh chờ & danh sách phòng
│       └── TouchControlsRig.cs         # Nút điều khiển cảm ứng trên Android
├── PingPunch.csproj            # File dự án C# Godot .NET
├── PingPunch.sln               # Solution Visual Studio / VS Code
├── project.godot               # File cấu hình chính của Godot Engine 4.x
├── README.md                   # Trang thông tin tổng quan dự án
├── CONTEXT.md                  # Tài liệu bối cảnh & kiến trúc kỹ thuật
└── SUMMARY.md                  # Tóm tắt thông số kỹ thuật & lộ trình
```

---

## Prerequisites & Setup (Yêu cầu & Thiết lập)

### 1. Phần mềm cần thiết
- **Godot Engine 4.x (.NET Edition)** (Bắt buộc bản hỗ trợ C#).
- **.NET SDK 8.0** trở lên.
- **Visual Studio Code** đi kèm các Extension:
  - *C# Dev Kit* (Microsoft)
  - *Godot Tools*

### 2. Khởi chạy Dự án trong VS Code & Godot
1. Mở Godot Engine 4.x (.NET), chọn **Import** và trỏ tới thư mục `ping-punch/project.godot`.
2. Mở thư mục dự án bằng **VS Code**.
3. Chạy lệnh build C# trong VS Code Terminal để restore NuGet / C# project:
   ```bash
   dotnet build PingPunch.csproj
   ```
4. Trong Godot Editor, chọn Editor Settings -> `dotnet` -> `editor` -> `external_editor` chọn **Visual Studio Code**.

---

## Build & Test trên Android (Hotspot Testing)

1. **Cấu hình Export Preset**:
   - Chọn `Project` -> `Export` -> Thêm `Android`.
   - Cấu hình Orientation: **Landscape**.
   - Cấp quyền Manifest: `INTERNET`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`, `ACCESS_NETWORK_STATE`.
2. **Kịch bản kiểm thử 2 máy (Offline Hotspot)**:
   - **Máy A (Host)**: Bật *Điểm truy cập Wi-Fi di động (Mobile Hotspot)* (Không cần bật dữ liệu 4G/5G).
   - **Máy B (Client)**: Bật Wi-Fi và kết nối vào Hotspot của Máy A.
   - Cả 2 máy mở game **Ping! Punch!**. Máy A bấm `Tạo phòng LAN`, Máy B lập tức thấy tên phòng Máy A xuất hiện trong danh sách và bấm `Tham gia` để vào trận.

---

## License & Contribution

Dự án phát triển nội bộ cho game đối kháng 2D cục bộ **Ping! Punch!**. All rights reserved.
