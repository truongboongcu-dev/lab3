# Bài Tập Ôn Tập — Lab 3: Tiến Trình và Tiểu Trình

---

# Bài Tập 1 — Quan Hệ Cha-Con Giữa Các Tiến Trình

---

## Phần 1a — Vẽ cây quan hệ cha-con

Dựa vào bảng dữ liệu trong đề bài:

| UID | PID | PPID | COMMAND      |
|-----|-----|------|--------------|
| 88  | 86  | 1    | WindowServer |
| 501 | 281 | 86   | iTunes       |
| 501 | 282 | 86   | Terminal     |
| 0   | 287 | 282  | login        |
| 501 | 461 | 293  | firefox-bin  |
| 501 | 531 | 86   | Safari       |
| 501 | 726 | 86   | Mail         |
| 501 | 751 | 293  | Aquamacs     |
| 501 | 293 | 287  | -bash        |

Cách đọc: mỗi tiến trình có PPID là PID của tiến trình cha. Ví dụ tiến trình 282 (Terminal) có PPID = 86 → cha là WindowServer.

### Cây quan hệ parent-child

```
1 (init)
└── 86 WindowServer
    ├── 281 iTunes
    ├── 282 Terminal
    │   └── 287 login
    │       └── 293 -bash
    │           ├── 461 firefox-bin
    │           └── 751 Aquamacs
    ├── 531 Safari
    └── 726 Mail
```

---

## Phần 1b — Dùng lệnh ps tìm tiến trình cha

Lệnh `ps -f` liệt kê các tiến trình kèm thông tin đầy đủ, trong đó có cột **PPID** là PID của tiến trình cha.

### Xem tất cả tiến trình hiện tại

```bash
ps -f
```

### Tìm cha của một tiến trình cụ thể theo PID

```bash
ps -f -p <PID cần tìm>
```

### Ví dụ

```bash
ps -f -p 282
```

Kết quả:

```
UID   PID  PPID  CMD
501   282    86  Terminal
```

Nhìn vào cột **PPID = 86** → tiến trình cha của 282 là **WindowServer (86)**.

---

## Phần 1c — Cài đặt và dùng pstree

### Cài pstree

```bash
sudo apt-get install psmisc
```

Nhập mật khẩu, nhấn `Y` rồi Enter khi được hỏi.

### Xem toàn bộ cây tiến trình

```bash
pstree -p
```

### Tìm cha của một tiến trình theo PID

```bash
pstree -s -p <PID cần tìm>
```

### Ví dụ tìm cha của firefox-bin (PID 461)

```bash
pstree -s -p 461
```

Kết quả:

```
init(1)───WindowServer(86)───-bash(293)───firefox-bin(461)
```

Đọc từ trái sang phải — tiến trình cha trực tiếp của **461** là **-bash (293)**.

### Giải thích các option của pstree

| Option | Ý nghĩa |
|--------|---------|
| `-p` | Hiển thị kèm PID |
| `-s` | Hiển thị ngược lên tiến trình cha (show parents) |

---

## Tổng kết — Lệnh cần nhớ

| Lệnh | Tác dụng |
|------|---------|
| `ps -f` | Liệt kê tiến trình hiện tại kèm thông tin đầy đủ |
| `ps -f -p <PID>` | Xem thông tin tiến trình theo PID, nhìn cột PPID để biết cha |
| `pstree -p` | Xem toàn bộ cây tiến trình kèm PID |
| `pstree -s -p <PID>` | Tìm chuỗi cha của tiến trình theo PID |

---
