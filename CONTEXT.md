# PingPunch Project Context & Technical Architecture (Godot 4 C#)

Tài liệu này quy định ngữ cảnh dự án, kiến trúc kỹ thuật và quy chuẩn phát triển C# cho game đối kháng 2D di động **Ping! Punch!** trên nền tảng **Godot Engine 4.x (.NET)** và **Visual Studio Code**.

---

## 1. Official Naming & Identifier Standards (Quy chuẩn Định danh)

- **Product Display Name**: `Ping! Punch!`
  - Hiển thị trên Giao diện Game (UI Header), Tên ứng dụng Android (App Title), Icon, và Cửa hàng ứng dụng (App Store / Google Play).
  - Cấu hình Godot: `project.godot` -> `config/name="Ping! Punch!"`.
- **C# Codebase & Namespace**: `PingPunch`
  - Tên dự án C# Godot .NET (`PingPunch.csproj`).
  - Namespace chính cho toàn bộ mã nguồn C#:
    - `namespace PingPunch.Networking`
    - `namespace PingPunch.Combat`
    - `namespace PingPunch.UI`
- **Git Repository Name**: `ping-punch`
  - Tên thư mục gốc dự án và đường dẫn Repository trên GitHub.

---

## 2. Networking Architecture (Mạng LAN & Hybrid Connection)

### 2.1. Dynamic LAN Discovery (UDP Broadcast via `PacketPeerUDP`)
- **Nguyên lý**: Máy Host lắng nghe và broadcast gói tin JSON/Byte định kỳ (mỗi `1.0s`) qua cổng UDP Broadcast (ví dụ: `47777`).
- **Nội dung gói tin Broadcast**: `RoomName`, `HostIP`, `Port`, `PlayerCount`, `MaxPlayers` (2), `IsOnlinePublic`.
- **Máy Client**: Lắng nghe gói tin trên cổng `47777`, tự động cập nhật danh sách phòng trong UI mà không cần nhập IP thủ công.

### 2.2. ENet High-Level Multiplayer (`ENetMultiplayerPeer`)
- Godot 4 tích hợp sẵn `ENetMultiplayerPeer` dựa trên giao thức UDP đáng tin cậy.
- **Host**: Khởi tạo `ENetMultiplayerPeer.CreateServer(port, maxClients: 2)`.
- **Client**: Khởi tạo `ENetMultiplayerPeer.CreateClient(hostIp, port)`.
- **Đồng bộ trạng thái**: Sử dụng thuộc tính `[Rpc]` (Remote Procedure Call) và `MultiplayerSynchronizer` để truyền dữ liệu đòn đánh và máu giữa Host và Client.

### 2.3. Smart Transport Routing (Định tuyến thông minh)
1. **Local Direct LAN (Ưu tiên số 1)**: Truyền dữ liệu trực tiếp giữa 2 IP nội bộ (độ trễ ~1–5ms).
2. **AP Isolation Fallback (Dự phòng)**: Nếu Wi-Fi công cộng bật AP Isolation (ngăn 2 máy thấy nhau), game tự động chuyển hướng qua Kênh Relay Server có kết nối Internet mà không làm đứt gãy trận đấu.
3. **Online Public Rooms (Tùy chọn)**: Khi người chơi tích chọn `Phòng Online Public`, thông tin phòng ngoài broadcast LAN sẽ được đăng ký lên Master Server trên Cloud (xử lý ở Phase 2).

---

## 3. Core Physics & Combat Mechanics (Cơ chế Combat 2D C#)

### 3.1. Character Physics (`CharacterBody2D`)
- Nhân vật sử dụng Node `CharacterBody2D` kết hợp hàm `MoveAndSlide()`.
- **Di chuyển ngang**: `Velocity = new Vector2(direction * moveSpeed, Velocity.Y)`.
- **Trọng lực & Nhảy**: Tự động áp dụng trọng lực khi `!IsOnFloor()`, thực hiện nhảy bằng cách gán `Velocity.Y = jumpForce`.

### 3.2. Hitbox & Hurtbox Collision System (`Area2D`)
- **Hurtbox (`Hurtbox2D`)**: Gắn trực tiếp trên thân nhân vật, kết nối với `FighterHealth.cs`. Lắng nghe tín hiệu va chạm `AreaEntered`.
- **Hitbox (`Hitbox2D`)**: Thuộc tính `Monitoring = false` mặc định. Khi tung chiêu (Light/Heavy Attack), Hitbox kích hoạt (`Monitoring = true`) trong khoảng thời gian active frames (`0.10s`), sau đó tự động tắt.
- **Host-Authoritative Damage**: Tín hiệu va chạm được gửi lên Host qua `[Rpc]`. Máy Host kiểm tra điều kiện (Guard/Hitstun) rồi cập nhật máu `FighterHealth` và gửi kết quả đồng bộ về cho các Client.

### 3.3. Input Buffer & State Machine
- **Input Buffer Window (`0.15s`)**: Khi người chơi bấm nút tấn công/nhảy trong lúc nhân vật đang hồi đòn hoặc bị choáng, lệnh sẽ lưu vào hàng chờ. Ngay khi thoát trạng thái cũ, chiêu thức trong buffer sẽ lập tức được thi triển.
- **Hitstun & Knockback**:
  - Khi dính đòn (không đỡ): Nhân vật bị khóa hành động trong `hitstunRemaining` (`0.24s`), Sprite đổi màu đỏ tạm thời và chịu lực đẩy lùi `Knockback` (`5.5f`).
  - Khi đỡ đòn (`Guard`): Giảm 70% sát thương nhận vào, thời gian hitstun giảm còn `0.08s` và lực đẩy lùi giảm còn `2.0f`.

---

## 4. Godot Scene & Node Tree Specifications

### 4.1. `FighterPlayer.tscn` (Node Tree Blueprint)
```text
FighterPlayer (CharacterBody2D) [Script: FighterMotor2D.cs, FighterHealth.cs]
├── AnimatedSprite2D           (Sprite hiển thị & Animation Player)
├── CollisionShape2D           (Vật lý môi trường với sàn đấu)
├── MultiPlayerSynchronizer     (Đồng bộ vị trí & animation qua ENet)
├── Hurtbox (Area2D)           [Script: Hurtbox2D.cs]
│   └── CollisionShape2D       (Khung nhận đòn thân nhân vật)
├── GroundCheck (RayCast2D)    (Kiểm tra va chạm mặt đất)
└── HitboxPivot (Node2D)       (Xoay hướng đòn đánh theo Sprite)
    ├── LightHitbox (Area2D)   [Script: Hitbox2D.cs]
    │   └── CollisionShape2D   (Vùng chém nhanh / đấm nhẹ)
    └── HeavyHitbox (Area2D)   [Script: Hitbox2D.cs]
        └── CollisionShape2D   (Vùng chém mạnh / đấm nặng)
```

### 4.2. `LobbyScene.tscn` (Matchmaking UI)
- Container chứa danh sách phòng (`VBoxContainer`).
- Nút `Tạo phòng LAN`, `Làm mới danh sách`, Checkbox `[ ] Phòng Online Public`.
- Integrated `FightingNetworkDiscovery.cs` và `LanLobbyUI.cs`.

### 4.3. `ArenaScene.tscn` (Battle Arena)
- `StaticBody2D` làm sàn và tường 2 bên màn hình.
- `SpawnPoint_Host` (Vị trí P1) và `SpawnPoint_Client` (Vị trí P2).
- `CanvasLayer` chứa `TouchControlsRig.cs` (Cụm nút di chuyển D-Pad, Nhảy, Đỡ, Đấm Nhẹ, Đấm Mạnh) gán riêng cho `IsMultiplayerAuthority()`.
