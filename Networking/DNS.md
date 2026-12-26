---
updated: 2025-01-12
tags:
  - networking
---
2024-07-01

**Domain name system** ระบบที่ใช้แปลงจาก domain name ไปเป็น IP address
ประโยชน์ของ DNS คือ ช่วยให้เราสามารถจำจดได้ เช่น แทนที่เราจะจำ 8.8.8.8 เราจะจำ dns.google แทน ซึ่งง่ายต่อการค้นหา 
**port: 53**

## structure
1. Root level - store top-level domains(TLDs)
2. Top-level Domains(TLDs) - มีจุดก่อนหน้า `com` `th` `org`
3. Second-Level Domains - ชื่อโดเมน
4. Subdomains - อย่าง `www.google.com` `www` จะเป็น subdomain
**DNS Records**
- A record - domain name map กับ IPv4
- AAAA record - domain name  map กับ IPv6
- CNAME record - domain name map กับ domain name อีกตัว
- MX record - mail server for a domain
- TXT record - text information for verification and email security
```
example.com.   3600  IN  A     93.184.216.34
example.com.   3600  IN  AAAA  2606:2800:220:1:248:1893:25c8:1946
www.example.com. 3600  IN  CNAME  example.com.
example.com.   3600  IN  MX    10 mail.example.com.
example.com.   3600  IN  TXT   "v=spf1 include:_spf.example.com ~all"
```
DNS Zone Transfer:
- Full Zone transfer (AXFR) - copy zone file ทั้งหมด
- Partial Zone transfer (IXFR) - check ว่ามีการเปลี่ยนแปลงรึเปล่า
## Query
> query ในศัพท์ network คือ คำขอโครงสร้างข้อมูล (structured request for information) ถ้าในชีวิตมันก็คือคำถามนั่นแหละ อย่าง 'พรุ่งนี้คือวันอะไร" ก็เป็น query

ใช้ `nslookup` ไม่ก็ `dig`
`nslookup` ใช้เช็คดูว่า DNS server อะไร
```
dig google.com
```
## ETC 
DNS over HTTPS (DoH) : https://kusumotolab.com/change-dns-server-is-realy-secure-change-to-dns-over-https-now/

## Enumeration
```bash
dig version.bind CHAOS TXT @<ip>
```
