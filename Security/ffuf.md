---
updated: 2024-10-27
tags:
  - security
---
2024-08-18

`-w` wordlist
`-u` URL
`-fr` filter regex
`-d` POST data
`-X` HTTP request methods
`-b` cookie data
`-t` threads
`-rate` rate of requests/sec อย่าง `-rate 1000`
`-mc` match HTTP status code
`-recursion` fuzz ซ้ำใน Dir
`-recursion-depth` กัน overload
`-mode sniper`
`-mode clusterbomb`

**Directory fuzzing**
```
ffuf -w [wordlist] -u http://target:port/FUZZ
```
**subdomain DNS mode**
```
ffuf -w [path_to_wordlist] -u https://FUZZ.target.com -H "Host: FUZZ.target.com"
```
**APIs and Websocket**
```
ffuf -w [wordlist] -X POST -d '{"param":"FUZZ"}' -H 'Content-Type: application/json' -u https://api.target.com/endpoint
```

clusterbomb mode:\
```
ffuf -w wordlist1.txt:W1 -w wordlist2.txt:W2 -u https://target.com/?param1=W1&param2=W2 -mode clusterbomb
```

---
**Reference**
https://readmedium.com/en/https:/medium.com/h7w/ultimate-ffuf-cheatsheet-advanced-fuzzing-tactics-for-pro-bug-hunters-492598750150
