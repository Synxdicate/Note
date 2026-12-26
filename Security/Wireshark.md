---
updated: 2025-01-20
tags:
  - security
---
2024-09-04

สิ่งที่ต้องทำ
**_Statistics > Protocol Hierarchy_**

```wireshark
ftp.response.code == 230
```

```
ssh && tcp.srcport == 22
```

```
data
```

## DNS
```
dns.count.auth_rr == 1
```

## RTP
ถ้าเจอ protocols RTP 

**_edit > Preferences > Protocols > H.264_**
แก้ตามค่า payload อย่างเช่นในภาพคือ 96 
tool แนะนำ
https://github.com/volvet/h264extractor
