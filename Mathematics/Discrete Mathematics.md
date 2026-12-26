---
updated: 2024-12-11
tags:
  - mathematics
---
2024-11-22

# Quick note
$T$ = true
$F$ = False
$\lor$ or
$\land$ and

ลำดับการคำนวณ
1. วงเล็บ
2. $\neg$
3. $\land$
4. $\lor$
5. $\to$
6. $\leftrightarrow$

# Discrete Mathematics
## Logic and proofs
### Propositions
ข้อความที่บอกได้ว่าจะเป็น **true** หรือ **false** ไม่สามารถเป็นได้สองอย่างพร้อมกัน
propositions คือความจริง propositions ต้องการแค่ declarative ดังนั้นมันไม่ใช่คำถาม ไม่ใช่ general statement ไม่ใช่ demands หรือสมมุติฐาน propositions ต้องไม่มีตัวแปรหลายตัว จำนวนนับหรือ parameters 
**truth value** ค่าที่ระบุว่า propositions เป็นจริงหรือเท็จ
statement ไม่สามารถเป็นทั้ง true และ false ได้
**type of Propositions**:
1. **Atomic Propositions** แยกย่อยต่อไม่ได้ (ใช้ตัวเล็ก) e.g. $p,q,r$ 
2. **Compound Propositions** การรวมกับ atomic propositions (ใช้ตัวใหญ่) e.g. $p\land q$
### Connectives
- Negation: $\neg$
- Conjunction: $\land$
- Disjunction: $\lor$
- Implication: $\to$
- Biconditional: $\leftrightarrow$
#### Negation
result จะเป็นตรงข้าม มันก็คือ "not" ในรูปแบบประโยค ถ้าเป็นประโยคก็จะเป็น "it's not that case that ..."

| $p$ | $\neg p$ |
| --- | -------- |
| F   | T        |
| T   | F        |
$q: 2+2=5$
$\neg q: 2+2\not =5$

#### Conjunction
"and" ต้องเป็น true ทั้งคู่ result จะเท่ากับ true ถ้านอกเหนือจากนี้จะเป็น false
> ใช้แทนคำว่า "but" ก็ได้

| $p$ | $q$ | $p \land q$ |
| --- | --- | ----------- |
| T   | T   | T           |
| T   | F   | F           |
| F   | T   | F           |
| F   | F   | F           |

#### Disjunction
"or" อย่างใดอย่างหนึ่งเป็น true result จะเป็น true

| $p$ | $q$ | $p \lor q$ |
| --- | --- | ---------- |
| T   | T   | T          |
| T   | F   | T          |
| F   | T   | T          |
| F   | F   | F          |
exclusive or 
ตัวใดตัวหนึ่งเป็นจริง จะเป็น true

#### implication (condition statement)
`if p then q`
$p$ จะถูกเรียกว่า *hypothesis* และ $q$ คือ *conclusion*
ex1:
p = วันนี้เป็นวันหยุด, q = ร้านค้าปิด 

| $p$ | $q$ | $p\to q$ |
| --- | --- | -------- |
| T   | T   | T        |
| T   | F   | F        |
| F   | T   | T        |
| F   | F   | T        |

**conditional statement**
$p\to q$
**converse**
$q\to p$
#### converse, inverse, contrapositive
- **converse**: $q\to p$ switch order
- **inverse**: $\neg p \to \neg q$ neg
- **contrapositive**: $\neg q\to \neg p$  switch and neg
#### Biconditional
`p if and only if q`

| p   | q   | $p\leftrightarrow q$ |
| --- | --- | -------------------- |
| T   | T   | T                    |
| T   | F   | F                    |
| F   | T   | F                    |
| F   | F   | T                    |
เขียนเป็น compound position ได้เป็น
$$(p\leftrightarrow q)\equiv (p\to q)\land(q\to p)$$
## Truth Tables of Compound Propositions
ตย. $p \lor q\to \neg r$
1. สร้าง atomic proposition

| p   | q   | r   |
| --- | --- | --- |
2. สร้างตัว compound proposition

| $p$ | $q$ | $r$ | $p \lor q$ | $\neg r$ |
| --- | --- | --- | ---------- | -------- |
3. สร้าง final compound proposition

| $p$ | $q$ | $r$ | $p \lor q$ | $\neg r$ | $p \lor q\to \neg r$ |
| --- | --- | --- | ---------- | -------- | -------------------- |

4. สร้างโอกาสทั้งหมดที่จะเกิด compound proposition ($2^3=8$)

| $p$ | $q$ | $r$ | $p \lor q$ | $\neg r$ | $p \lor q\to \neg r$ |
| --- | --- | --- | ---------- | -------- | -------------------- |
| T   | T   | T   | T          | F        | F                    |
| T   | T   | F   | T          | T        | T                    |
| T   | F   | T   | T          | F        | F                    |
| T   | F   | F   | T          | T        | T                    |
| F   | T   | T   | T          | F        | F                    |
| F   | T   | F   | T          | T        | T                    |
| F   | F   | T   | F          | F        | T                    |
| F   | F   | F   | F          | T        | T                    |

สมบัติการสมมูล
1. ไม่ของไม่คือใช่ $\neg(\neg p) = p$
ประมาณว่า "คุณไม่ใช่ไม่เก่งนะ" = "คุณเก่ง"
2. ก่อนหลังไม่สำคัญ Commutative Laws
$p\land q$ = $q\land p$ และ $p\lor q$ = $q\lor p$ 
อีกตัวหนึ่งคือ "ก็ต่อเมื่อ"
$p\leftrightarrow q$ = $q\leftrightarrow p$
3. เลือกเขาเลือกเรา ไม่ต่างกัน

# ระบบจำนวนจริง
ระบบจำนวนจริง

# Sets
*unordered* collect of element เราบอกได้ว่าให้ member ของ set เป็นอะไร e.g.
"ให้ A เป็นเซตของ natural number น้อยกว่า 10"

**Set Equality**
$$\forall x(x\in A \leftrightarrow x\in B)$$
notation: A=B
**Subsets**
ทุกตัวของ set A จะเป็นสมาชิก set b เหมือนกัน
$$\forall x(x\in A\to x\in B)$$
notation: $A\subseteq B$

set comprehension or builder notation

**binary operations**

# Number theory
modular 
ถ้า $\frac{a}{b}\not= 0$ 

## QnA
q: ทำไม natural number ไม่นับเริ่มที่ 0
a: [ans](https://www.quora.com/Why-is-0-a-whole-number-but-not-a-natural-number)

---
**Reference**
https://www.csd.uwo.ca/~abrandt5/teaching/DiscreteStructures/Chapter1/prop-logic.html#connectives
