# HomeLab OS

> **Bản sao dự phòng**: Kho này là bản sao độc lập đầy đủ của [`imetn/homelab-os`](https://github.com/imetn/homelab-os) (giữ nguyên tác giả và giấy phép MIT; đã đổi liên kết kho trong tài liệu/cài đặt về bản sao này). Vẫn dùng được đầy đủ ngay cả khi kho gốc bị xóa. Các thảo luận gốc được lưu trong Issues.

<a href="https://trendshift.io/repositories/431583" target="_blank" rel="noopener noreferrer">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://trendshift.io/api/badge/trendshift/repositories/431583/daily?language=Go&amp;theme=dark" />
    <img src="https://trendshift.io/api/badge/trendshift/repositories/431583/daily?language=Go" alt="HomeLab OS (upstream imetn/homelab-os) | Trendshift" width="250" height="55" />
  </picture>
</a>

Bảng điều khiển tự vận hành cho gateway gia đình chạy OpenWrt. Xem mọi thiết bị đang làm gì, kiểm soát chúng và thay đổi mạng mà không tự khóa mình ở ngoài. Một chương trình Go và một trang web, không cơ sở dữ liệu ngoài, không tài khoản đám mây.

[中文](README.md) | [English](README.en.md) | Tiếng Việt

**[Demo trực tiếp](https://homelab-os.yizhe.me)**: mọi dữ liệu đều là giả. Bấm thoải mái, tải lại trang là đặt lại.

![Trang tổng quan trên laptop và điện thoại, dữ liệu giả](docs/images/overview-en.png)

## Tính năng

- **Mạng**: tốc độ trực tiếp theo cổng và thiết bị, độ trễ, Wi-Fi, topology, sơ đồ mặt bằng và dòng thời gian để xem lại những gì đã xảy ra
- **Kiểm soát thiết bị**: tạm dừng, giới hạn tốc độ, lịch theo tuần và hạn mức theo ngày, do nftables trên gateway thực thi
- **Proxy**: nhóm Mihomo, kiểm tra node, lưu lượng theo thiết bị và quốc gia, tùy chọn tự động chuyển đường ra
- **Đo tốc độ**: internet, LAN và proxy, có lịch sử
- **Lưu trữ và container**: sức khỏe ổ đĩa, file, Samba, Docker
- **Dịch vụ máy chủ và truy cập AI**: đăng ký dịch vụ LAN gắn với mỗi thiết bị hoặc gateway, với token API giới hạn phạm vi, endpoint MCP stateless bật theo tùy chọn (`/mcp`) và Agent Skills chuẩn (xem [`docs/AI_ADAPTATION.md`](docs/AI_ADAPTATION.md))
- **Thay đổi an toàn**: mọi thay đổi mạng đều được sao lưu trước. Một tiến trình bảo vệ riêng sẽ rollback nếu bạn không xác nhận, và `:4443` luôn mở làm trang cứu hộ

Dùng được trên điện thoại và máy tính, bằng tiếng Việt, tiếng Trung và tiếng Anh, giao diện sáng và tối.

## Trước khi cài

**Không hứa chạy hoàn hảo trong môi trường của bạn.** Nó được viết quanh các thiết bị trong nhà tôi và chỉ được kiểm chứng đầy đủ trên chúng. Phần cứng hoặc mạng khác nhiều khả năng sẽ cần chỉnh sửa. Khi có lỗi, hãy để trợ lý AI của bạn đọc code, tìm nguyên nhân và thích ứng. Đó là cách dùng được khuyến nghị cho dự án này.

### Phần cứng tôi dùng

| Vai trò | Thiết bị | Làm gì |
| --- | --- | --- |
| Gateway | BKHD H31XF-N150, x86-64, sáu cổng, OpenWrt | PPPoE, định tuyến, DHCP, DNS, proxy. Bảng điều khiển cũng chạy ở đây |
| AP không dây | Xiaomi BE6500 Pro (RD08), firmware gốc, đã mở khóa SSH | Chế độ AP có dây, chỉ Wi-Fi |

```text
Modem quang ── Gateway ══ cáp ══ AP không dây ── điện thoại, máy tính, nhà thông minh
               └── SSH chỉ đọc ──┘
```

### Gateway lấy dữ liệu Wi-Fi thế nào

Tốc độ, lưu lượng, giới hạn và proxy đều diễn ra trên gateway, không liên quan đến AP. Nhưng chỉ AP mới biết thiết bị dùng băng tần nào và tín hiệu mạnh ra sao. Vì vậy gateway đăng nhập AP bằng khóa SSH và chạy các lệnh chỉ đọc như `trafficd`, `iwinfo` và `iw`. Nó không bao giờ thay đổi cài đặt AP.

- **Router Xiaomi xuất xưởng với SSH bị tắt. Bạn phải tự mở khóa trước.** Cách làm tùy model và phiên bản firmware. Mở khóa có thể làm brick router hoặc mất bảo hành, và cập nhật firmware có thể làm mất hiệu lực.
- Với nhiều AP dạng mesh, chỉ AP chính cần mở khóa.
- Cài `openssh-client` trên gateway, SSH client tích hợp của OpenWrt không dùng được. Sau đó thêm địa chỉ AP và đường dẫn khóa vào `apNodes` trong `site.json`.
- Không có SSH, mọi thứ còn lại vẫn chạy. Bạn chỉ thiếu dữ liệu Wi-Fi như tín hiệu, băng tần và roaming.
- TP-Link Deco không cần SSH. Đặt `source` của AP chính thành `deco` trong `site.json` và chỉ định file chứa mật khẩu chủ sở hữu, xem [tài liệu tham chiếu](agent/SITE_CONFIG.md#tp-link-deco). Deco không báo cường độ tín hiệu theo từng thiết bị.
- Với hãng khác, hãy thích ứng [`agent/collect_wireless.go`](agent/collect_wireless.go), file này phân tích đầu ra của firmware Xiaomi.

### Yêu cầu

| | |
| --- | --- |
| Kiến trúc | x86-64, hoặc arm64 như Raspberry Pi 4B (chỉ mới cài trong môi trường giả lập, [đọc phần này trước](docs/INSTALL.vi.md#gateway-arm64)). Hình khung máy trong giao diện là gateway ở trên |
| Hệ thống | OpenWrt với fw4 (nftables) và cgroup v2, đã cài `curl` |
| Mạng | Dữ liệu WAN lấy qua interface `wan` của netifd (PPPoE, DHCP hoặc IPv4 tĩnh), LAN là `br-lan` |
| Múi giờ | Tổng theo ngày và lịch dùng UTC+8 |
| HTTPS | Cấu hình Caddy đi kèm cần một tên miền trên Cloudflare |
| Tùy chọn | Docker, Mihomo (Nikki), Home Assistant, AP Xiaomi đã mở khóa SSH hoặc TP-Link Deco |

Trang của phần tùy chọn chưa cài sẽ trống. Phần còn lại hoạt động như thường.

## Để AI cài giúp

Dán đoạn này vào một coding agent có thể chạy lệnh trên máy tính của bạn, như Claude Code hoặc Codex:

```text
Cài HomeLab OS lên router của tôi: https://github.com/tools-lfre/homelab-os

1. Tải dự án và đọc README.vi.md, docs/INSTALL.vi.md, SECURITY.md và agent/SITE_CONFIG.md.
2. Hỏi tôi địa chỉ router và kết nối qua SSH. Chỉ xem, chưa thay đổi gì: tìm model, kiến trúc CPU, phiên bản hệ thống, cổng mạng, WAN và LAN, ổ đĩa, Docker, proxy và các AP không dây. Nếu AP của tôi là router Xiaomi, hỏi SSH đã mở khóa chưa. Nếu chưa, giải thích cách làm và rủi ro, để tôi quyết. Nếu tôi không muốn, bỏ qua dữ liệu Wi-Fi.
3. So sánh với cấu hình đã kiểm chứng trong README. Cho tôi biết phần nào dùng được ngay, phần nào cần thích ứng, phần nào không dùng được, và bạn định thay đổi gì. Nếu router của tôi không phù hợp, cứ nói thẳng. Chờ tôi phê duyệt.
4. Sao lưu cấu hình router về máy tính của tôi trước. Sau đó viết site.json khớp mạng thật của tôi và triển khai bằng script của chính dự án. Đừng format ổ đĩa nào, đừng chạm vào cài đặt WAN, tường lửa hay proxy hiện có của tôi.
5. Khi cần mật khẩu hoặc token, hướng dẫn tôi nhập trong terminal của chính tôi. Đừng bảo tôi dán vào chat.
6. Sau khi cài, kiểm tra mọi module: mạng, kiểm soát thiết bị, proxy, đo tốc độ, lưu trữ, container và trang cứu hộ. So sánh những gì trang hiển thị với trạng thái thật của router. Khi có gì sai, đọc code, tìm nguyên nhân, sửa cho chạy và kiểm tra lại. Dự án không hứa khớp môi trường của tôi, thích ứng là việc của bạn. Hỏi tôi trước mọi phép thử có thể cắt kết nối hoặc ảnh hưởng thiết bị khác.
7. Kết thúc bằng bảng cho thấy mỗi module hoạt động được, thiếu phần cứng hoặc dịch vụ, hay chưa được kiểm chứng. Đừng gọi thứ gì là hoạt động nếu bạn chưa kiểm tra. Sau đó hướng dẫn tôi mở bảng điều khiển, cập nhật và gỡ cài đặt.
```

Muốn tự làm, xem [các bước cài đặt](docs/INSTALL.vi.md). Agent Skills dùng lại được cho cài đặt, đồng bộ dịch vụ máy chủ và xử lý sự cố chỉ đọc nằm trong [`skills/`](skills/), được ghi trong [Tích hợp AI & thích ứng phần cứng](docs/AI_ADAPTATION.md).

Bảng điều khiển chạy với quyền root. Chỉ giữ trong LAN hoặc VPN đáng tin cậy, tuyệt đối không đưa ra internet công cộng. Xem [SECURITY.md](SECURITY.md).

## Đóng góp

`pnpm install && pnpm dev` khởi động trang web, `pnpm test` chạy kiểm thử. [CONTRIBUTING.md](CONTRIBUTING.md) giải thích cấu trúc và quy tắc.

## Giấy phép

[MIT License](LICENSE). Bản quyền (c) 2026 các cộng tác viên HomeLab OS.

Bao gồm [Liquid Glass UI](vendor/liquid-glass) (MIT) và dữ liệu bản đồ từ Natural Earth (miền công cộng — public domain). Tên sản phẩm và logo thuộc về chủ sở hữu của chúng và chỉ dùng để nhận diện. Dự án này không liên kết với bất kỳ bên nào trong số đó.
