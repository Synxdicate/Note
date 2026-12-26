---
updated: 2024-10-28
tags:
  - mathematics
---
2024-08-13

การดิฟ ความชัน tangent line ของเส้นโค้ง ณ จุดใดจุดหนึ่ง
นิยาม 
$$\frac{\Delta{y}}{\Delta{x}}$$

$$f'(x)=\lim\limits_{h\to 0}\frac{f(x+h)-f(x)}{h}$$
จะหาค่า limit ได้จะเรียกว่า อนุพันธ์ของฟังก์ชัน f ที่ x เขียนแทนด้วย $f'(x)$

สัญลักษณ์เขียนแทนดิฟ f ที่ x ก็จะมี $\frac{dy}{dx}$ หรือ $\frac{d}{dx}f(x)$

$u,v$ เป็น [[Function]]
$n,c$ เป็นค่าคงที่
1. $$\frac{dc}{dx}=0$$
2. $$\frac{dx}{dx}=1$$
3. $$\frac{d}{dx}(cu)=c\frac{du}{dx}$$
4. $$\frac{d}{dx}(u\pm v)=\frac{du}{dx}\pm\frac{dv}{dx}$$
5. ดิฟผลคูณ$$\frac{d}{dx}(uv)=u\frac{dv}{dx}+v\frac{du}{dx}$$
6. ดิฟผลหาร$$\frac{d}{dx}(\frac{u}{v})=\frac{v\frac{du}{dx}-u\frac{dv}{dx}}{v^2}$$
7. ติดดิฟไส้: chain rule$$\frac{d}{dx}u^n=nu^{n-1}\frac{du}{dx}$$
8. $$\frac{d}{dx}\sqrt{u}=\frac{1}{2\sqrt{u}}\frac{du}{dx}$$
9. $$\frac{d}{dx}e^u=e^u\frac{du}{dx}$$

$$\frac{dy}{dx}=\frac{d}{dx}y$$
$$\frac{d}{dx}a^x=ln(a)*a^x$$
**natural logarithm** เป็นฟังก์ชัน log ธรรมชาติที่มีฐานเป็นจำนวนหรือ Euler's Number โดย `e = 2.71828` 
นิยาม:
ถ้า $$y=ln(x)$$ จะได้ว่า $$e^y=x$$
ดิฟของฟังก์ชัน $ln(x)$ คือ $$\frac{d}{dx}ln(x)=\frac{1}{x}$$
## Power rule
$$\frac{d}{dx}x^n=nx^{n-1}$$
โดย:
$n = \mathbb{R}$
