# Связи между протоколами

Диаграмма показывает основные технические связи между протоколами из каталога. 

## Легенда стрелок

- `A --> B` — протокол A использует протокол B или передаёт через него данные.
- `A -.-> B` — дополнительная или функциональная связь, не являющаяся основным транспортом.

## Диаграмма связей

```mermaid
flowchart TD

    subgraph CORE["Основные протоколы"]
        IP["IP"]
        IPv6["IPv6"]
        TCP["TCP"]
        UDP["UDP"]
        ICMP["ICMP"]
        IGMP["IGMP"]
        Ethernet["Ethernet"]
        WiFi["Wi-Fi"]
    end

    subgraph APP["Прикладные протоколы"]
        BGP["BGP"]
        QUIC["QUIC"]
        HTTP["HTTP"]
        WebSocket["WebSocket"]
        WebRTC["WebRTC"]
        SIP["SIP"]
        RTSP["RTSP"]
        RTMP["RTMP"]
        DNS["DNS"]
        DHCP["DHCP"]
        NTP["NTP"]
        Captive["Captive Portal"]
        SMTP["SMTP"]
        POP3["POP3"]
        IMAP["IMAP"]
        FTP["FTP"]
        SMB["SMB"]
        HTTPProxy["HTTP Proxy"]
        SOCKS5["SOCKS5"]
        ReverseProxy["Reverse Proxy"]
        Modbus["Modbus"]
    end

    subgraph SECURITY["Протоколы безопасности"]
        HTTPS["HTTPS"]
        DoH["DNS over HTTPS"]
        DNSSEC["DNSSEC"]
        WPA3["WPA3"]
        RADIUS["RADIUS"]
        SSH["SSH"]
        TLS["TLS/SSL"]
        WireGuard["WireGuard"]
        IPsec["IPsec"]
    end

    %% Сетевой уровень и транспорт
    TCP --> IP
    UDP --> IP
    ICMP --> IP
    IGMP --> IP
    IP -.->|"версия IP"| IPv6
    IPv6 -.->|"ICMPv6"| ICMP

    %% Канальный уровень
    WiFi -.->|"трафик точки доступа"| Ethernet

    %% Транспортные связи прикладных протоколов
    BGP --> TCP
    QUIC --> UDP
    DNS --> UDP
    DNS --> TCP
    DHCP --> UDP
    NTP --> UDP
    SIP --> UDP
    SIP --> TCP
    RTMP --> TCP
    SMB --> TCP
    Modbus --> TCP
    FTP --> TCP
    SMTP --> TCP
    POP3 --> TCP
    IMAP --> TCP
    SSH --> TCP
    WebSocket --> HTTP
    WebSocket --> TCP

    %% HTTP и защищённая передача
    HTTPS --> HTTP
    HTTPS --> TLS
    HTTPS --> TCP
    HTTPProxy --> HTTP
    ReverseProxy --> HTTP
    ReverseProxy --> HTTPS
    ReverseProxy --> TLS
    TLS --> TCP

    %% Связи прикладных протоколов
    HTTP -.-> DNS
    DHCP -.-> DNS
    Captive --> HTTP
    Captive --> DNS
    Captive --> DHCP
    SMTP -.-> DNS
    SMTP -.-> IMAP
    SMTP -.-> POP3

    %% Безопасность DNS и почты
    DoH --> HTTPS
    DoH --> DNS
    DNS -.-> DNSSEC
    IMAP --> TLS
    POP3 --> TLS
    RTMP --> TLS

    %% Защита беспроводной сети
    WPA3 -.-> WiFi

    %% VPN
    WireGuard --> UDP
```
