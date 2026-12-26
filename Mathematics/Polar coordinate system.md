---
updated: 2024-08-03
tags:
  - mathematics
---
2024-06-26

ระบบการบอกพิกัดชนิดนึงโดยใช้ระยะจากจุดกำเนิด $r$ และมุมที่วัดจากแกน $x$ บวกทวนเข็มนาฬิกา $\theta$ 
$$P=(r,\theta)$$
1. $P$ เป็นจุดพิกัดบนระบบพิกัดเชิงขั้ว
2. $r$ คือรัศมี ระยะเส้นจากจุดกำเนิดไปถึงจุด ๆ หนึ่ง
3. มุมที่ทำกับแกน `x` เรียกว่า $\theta$ (theta)
สามารถเขียนให้อยู่ในพิกัดฉากได้

โดยสามารถกำหนดสิ่งที่ใช้อ้างอิง:
1. กำหนดจุดตรึง 1 จุด เรียกว่า **ขั้ว(pole)**
2. ลากเส้นจากขั้วไปแนวระดับไปทางขวามือเรียกว่า **แกนเชิงขั้ว(polar axis)**

### วงกลม 1 หน่วย

## ความสมมาตร

1. **สมมาตรกับจุดขั้ว** $r=f(\theta)$
ก. $r\to-r$ $$F(-r,\theta)$$
ข. $\theta\to\pi+\theta$ $$F(r,\pi+\theta)$$
2. **สมมาตรกับแกนเชิงขั้ว**
ก. $\theta\to-\theta$ $$F(r,-\theta)$$
ข. $\theta\to\pi+\theta$
$$F(r,\pi+\theta)$$
3. **สมมาตรกับเส้นตรง** $\theta=\frac{\pi}{2}$
$$F(r,\pi+\theta)$$
ก. $\theta\to\pi-\theta$
$$F(r,\pi-\theta)$$
ข. $r\to-r;\theta\to-\theta$
$$F(-r,-\theta)$$

## Questions
เปลี่ยนพิกัดฉาก -> พิกัดเชิงขั้ว
1. $(2,0)$  เมื่อ $r > 0$ และ $0 \le \theta < 2\pi$
Ex. จาก $r^2=x^2+y^2$
	$r^2=2^2+0^2$
	$r^2=4;r=2,-2$
	$\tan\theta=\frac{y}{x}$
	$\tan\theta=\frac{0}{2}=0$
	$\theta=0,\pi,2\pi$

$$r=a\cos\theta$$
จะได้วงกลมขึ้นมา

>ทำไม $r=2,-2$
>$2\cdot2=4$
>$-2\cdot-2=4$
## Polar to Cartesian
ทำส่วนกลับไปเป็นแบบ cartesian coordinate system
$(r,\theta) \to (x,y)$
$$x=r\ cos\theta$$
$$y=r\ sin\theta$$
## Cartesian to Polar
$(x,y) \to (r,\theta)$
$$r=\sqrt{x^2+y^2}$$
$$\theta=tan^{-1}(y/x)$$
## แล้วมันเอาไปใช้อะไร?
ถ้าเป็นเส้นโค้งจะใช้ในการ intrigrate จะง่ายกว่าแบบ cartesian coordinate system 
ไมโครโฟน

- cardioid:$(2+2\sin(\theta);\theta),(0\le\theta\le 6.28)$
- bidirectional:$(\sqrt{4\sin(\theta)};\theta),(0\le\theta\le 6.28)$
- bidirectional2:$(\sqrt{2\sin(\theta)};\theta),(0\le\theta\le 6.28)$

## สมมาตร
1. สมมาตรกับจุดขั้ว
$$F(-r,\theta)=F(r,\theta)$$
$$F(r,\pi+\theta)=F(r,\theta)$$
อันใดอันนึงถูก

---
**Reference**
https://www.youtube.com/watch?v=YyMc-YCp3mk
https://www.youtube.com/watch?v=KecTlKRK0HQ
