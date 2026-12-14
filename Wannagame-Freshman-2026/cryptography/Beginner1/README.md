## Beginner 1
**Đề bài**
> Đề bài trống đính kèm với một file chall.zip
>
> Author: R1muru

File được cho: `chall.zip`

## Đề bài
```python
import os

def XOR(a, b):
    return bytes([x ^ y for x, y in zip(a, b)])

FLAG = b"W1{????????????????????????}"

n = len(FLAG)
b = os.urandom(n)
d = os.urandom(n)
e = os.urandom(n)

a = XOR(FLAG, b)
c = XOR(d, e)
f = XOR(a, c)
g = XOR(b, d)

with open("output.txt", "w") as out:
    out.write(f"f = {f.hex()}\n")
    out.write(f"g = {g.hex()}\n")
    out.write(f"e = {e.hex()}\n")
```
File output.txt: 
```python
f = 30271c2f2321c0a06bfeb8f64df0ca072b048fe963e8fe6ebef261
g = e22d18f0944acef036f8554431459300fd24c2d9512c7a6908d3bc
e = 853b7fade802600f05369fed11866d69a57f1f5971afd668fa4da0
```
## Phân tích đề bài
- Nhận thấy rằng a = flag ^ b thì flag = a ^ b (XOR cả hai vế cho b thì b ^ b = 0)
- Phân tích a ^ b ta thấy a = f ^ c và c = d ^ e nên a ^ b = f ^ d ^ e ^ b mà d ^ b = g nên flag = f ^ g ^ e đã có sẵn hết
- Lưu ý: f, g, e được in ra ở dạng hex vì vậy khi viết script giải thì phải đổi lại f, g, e từ hex sang bytes lại (Dùng bytes.fromhex())
## Giải
```python3
def XOR(a, b):
    return bytes([x ^ y for x, y in zip(a, b)])

f = bytes.fromhex("30271c2f2321c0a06bfeb8f64df0ca072b048fe963e8fe6ebef261")
g = bytes.fromhex("e22d18f0944acef036f8554431459300fd24c2d9512c7a6908d3bc")
e = bytes.fromhex("853b7fade802600f05369fed11866d69a57f1f5971afd668fa4da0")
flag = XOR(XOR(f,g), e)
print(flag.decode())
```

## Flag
W1{r_in_X0r_m34ns_RiCkRoLl}
