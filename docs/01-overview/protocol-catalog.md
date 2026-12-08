# Каталог интернет-протоколов

В проекте собраны 39 протоколов, которые разделены на три категории:

| Категория | Количество |
|---|---:|
| Core — базовые протоколы | 11 |
| Application — прикладные протоколы | 19 |
| Security — протоколы безопасности | 9 |
| **Всего** | **39** |

## 1. Core — базовые протоколы

| № | Протокол | Полное название / описание |
|---:|---|---|
| 1 | [QUIC](../02-core/quic.md) | HTTP/3 over UDP |
| 2 | [TCP](../02-core/tcp.md) | Transmission Control Protocol |
| 3 | [UDP](../02-core/udp.md) | User Datagram Protocol |
| 4 | [IP](../02-core/ip.md) | Internet Protocol |
| 5 | [BGP](../02-core/bgp.md) | Routing between networks |
| 6 | [IPv6](../02-core/ipv6.md) | Address setup, neighbour discovery |
| 7 | [ICMP](../02-core/icmp.md) | Internet Control Message |
| 8 | [IGMP](../02-core/igmp.md) | Multicast and TV channels |
| 9 | [Ethernet](../02-core/ethernet.md) | Frames and switches |
| 10 | [PPPoE](../02-core/pppoe.md) | Broadband logins |
| 11 | [Wi-Fi](../02-core/wifi.md) | Joining a network (WPA2) |

## 2. Application — прикладные протоколы

| № | Протокол | Полное название / описание |
|---:|---|---|
| 1 | [HTTP](../03-application/http.md) | Hypertext Transfer Protocol |
| 2 | [WebSocket](../03-application/websocket.md) | Two-way web messaging |
| 3 | [WebRTC](../03-application/webrtc.md) | Browser video calls |
| 4 | [SIP](../03-application/sip.md) | Internet phone calls |
| 5 | [RTSP](../03-application/rtsp.md) | IP camera streams |
| 6 | [RTMP](../03-application/rtmp.md) | Live streaming upload |
| 7 | [DNS](../03-application/dns.md) | Domain Name System |
| 8 | [DHCP](../03-application/dhcp.md) | Dynamic Host Configuration |
| 9 | [NTP](../03-application/ntp.md) | Network Time Protocol |
| 10 | [Captive Portal](../03-application/captive-portal.md) | Hotel and café Wi-Fi logins |
| 11 | [SMTP](../03-application/smtp.md) | Simple Mail Transfer Protocol |
| 12 | [POP3](../03-application/pop3.md) | Post Office Protocol v3 |
| 13 | [IMAP](../03-application/imap.md) | Internet Message Access |
| 14 | [FTP](../03-application/ftp.md) | File Transfer Protocol |
| 15 | [SMB](../03-application/smb.md) | Windows file sharing |
| 16 | [HTTP Proxy](../03-application/http-proxy.md) | Forward proxy and CONNECT |
| 17 | [SOCKS5](../03-application/socks5.md) | Socket Secure proxy |
| 18 | [Reverse Proxy](../03-application/reverse-proxy.md) | TLS offloading |
| 19 | [Modbus](../03-application/modbus.md) | Industrial control (OT) |

## 3. Security — протоколы безопасности

Протоколы этой категории рассматриваются в разделе Security на Protocol Explorer.

| № | Протокол | Полное название / описание |
|---:|---|---|
| 1 | [HTTPS](../04-security/https.md) | HTTP Secure |
| 2 | [DNS over HTTPS](../04-security/dns-over-https.md) | Private DNS lookups |
| 3 | [DNSSEC](../04-security/dnssec.md) | Signed DNS answers |
| 4 | [WPA3](../04-security/wpa3.md) | Wi-Fi Protected Access 3 |
| 5 | [RADIUS](../04-security/radius.md) | 802.1X Enterprise Wi-Fi |
| 6 | [SSH](../04-security/ssh.md) | Secure Shell |
| 7 | [TLS/SSL](../04-security/tls-ssl.md) | Transport Layer Security |
| 8 | [WireGuard](../04-security/wireguard.md) | A modern VPN |
| 9 | [IPsec](../04-security/ipsec.md) | IKEv2 and ESP |

## 4. Структура каталога

Файлы с подробным описаниям распределены по категориям:

- `02-core/` — 11 протоколов.
- `03-application/` — 19 протоколов.
- `04-security/` — 9 протоколов.
