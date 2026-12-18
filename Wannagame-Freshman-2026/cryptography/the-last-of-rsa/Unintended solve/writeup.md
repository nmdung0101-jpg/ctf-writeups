# The Last of RSA
# Đề bài
> enjoy RSA while factoring is not yet in P :(
>
> Author: Duc

- File đính kèm: `output.txt` `chall.py`
- File chall.py:
```python
from sage.all import next_prime, randrange, Zmod, RealField
from Crypto.Cipher import ARC4

p = next_prime(randrange(2**512))
q = next_prime(randrange(2**512))
n = p * q

x = RealField(512)(1)
y = next_prime(abs(p-q))
for itr in range(10_000):
    x = (6*x**7 + y) / (7*x**6)

print(n)
print(x)
flag = open("flag.txt", "rb").read()
print(ARC4.new(p.to_bytes(64)).encrypt(flag).hex())
```
- File output.txt:
```python
13701435834231795662465011816302512507375460009212394487893132552855908695218242380349331092791208649459434721903521656294270246533185578402884756180357195948846347092343641204482062612083405467282702956213889058474420334836457312990806244899157892111717429824303708533277961906524155987616560552257437447377
8.07997843255457610458880462409804119140551462166991282836651457272361422044781271191269939047142788379409367336697638738053976511994725112778004981064504e21
a183de7832f50b618ef284300c7a66f8d0d8b3022ac03ca7a37751c5235c08d6b648d3dbaf3aaffa0abb23e69afdd823
```
# Phân tích đề bài
- Ta có thể thấy điểm nổi bật trong source code là dòng vòng lặp 10.000 lần thể hiện mối quan hệ giữa x và y
```python
for itr in range(10_000):
    x = (6*x**7 + y) / (7*x**6)
```
Nhận thấy:

```math
x = \frac{6x^{7} + y}{7x^{6}}
```
Tương đương:
```math
7x^{7} = 6x^{7} + y
```
Suy ra:
```math
x = y
```
- Vậy ta có thể thấy y và x là hai biến cùng tăng hay còn có nghĩa là hàm y(x) là một hàm đồng biến
- Ta thấy y = x mà x nằm trong file output.txt nên ta sẽ phân tích y bằng dữ kiện x
- Ta thấy  y được tạo nên từ (p-q) mà p và q được tạo nên từ số ngẫu nhiên tới 2^512
```math
0 < p - q < q < 2^{512}
```
- Trước tiên ta phải tạo hàm y(x) để tìm được y bởi vì đề bài và file output đã cho biến x ban đầu và biến x sau 10.000 vòng lặp

**Hàm function(y):** (x_y và x_bandau có sẵn)
```python
def function(y)
x_y = x_bandau
for _ in range(10_000):
    x_y = (6*x_y**7 + y) / (7*x_y**6)
return x_y
```
- Từ hàm function(x), ta có thể dùng phương pháp **Binary Search** trong khoảng từ 0 tới 2^512 cho tới khi nào mà y xấp xỉ x_y
```python
lo = 0
hi = 2**512
while lo <= hi:
     mid = (lo + hi) // 2
     x_mid = function(mid)
     if x_y = x_mid:
        y = mid
        break
     elif x_y < mid:
         hi = mid - 1
     elif x_y > mid:
         lo = mid + 1
```
- Ta tìm được y thì ta có thể phân tích y bằng cách lấy 2 khoảng biên trái phải của y là 2 số nguyên tố, ta đặt lowerbound = previous_prime(y) và upperbound = nextprime(y) trong module sage
- Mục đích là phải tìm được nghiệm p và q thì cách khả thi nhất là dùng Vi-ét nên ta phải tìm được (p+q) và từ (p+q) và pq ta có thể tìm được nghiệm cho p và q
```math
(p+q)^2 = p^2 + 2pq + q^2 = (p-q)^2 + 4pq
```
Suy ra:
```math
p+q = \sqrt{(p-q)^2 + 4pq}
```
- Do (p+q) phải là số nguyên do được tạo nên từ hai số nguyên tố nên căn bậc hai của (p-q)^2 + 4pq phải là số nguyên
- Nếu tìm được (p+q) thì ta sẽ tìm nghiệm p và q bằng phương trình x^2 - (p+q)*x + pq 
```python
for abs in range(lowerbound, upperbound):
    qplusp, exact = iroot(abs**2 + 4n, 2)
    if exact:
       F = PolynominalRing(ZZ, 'x')
       x = F.gen()
       eq = x^2 - (qplusp)*x + n
       p1, p2 = eq.roots()
```

- Hàm roots() trong sage trả về một list 2 giá trị [nghiệm, số lần xuất hiện], ta không biết là p1 hay p2 nên ta phải thử cả hai nghiệm p1[0] và p2[0]
## Script giải
```python
from sage.all import RealField, next_prime, previous_prime, PolynomialRing, ZZ
import re
from re import search
from Crypto.Cipher import ARC4 
from gmpy2 import iroot
n= 13701435834231795662465011816302512507375460009212394487893132552855908695218242380349331092791208649459434721903521656294270246533185578402884756180357195948846347092343641204482062612083405467282702956213889058474420334836457312990806244899157892111717429824303708533277961906524155987616560552257437447377
x_y = RealField(512)("8.07997843255457610458880462409804119140551462166991282836651457272361422044781271191269939047142788379409367336697638738053976511994725112778004981064504e21")
ct = bytes.fromhex("a183de7832f50b618ef284300c7a66f8d0d8b3022ac03ca7a37751c5235c08d6b648d3dbaf3aaffa0abb23e69afdd823")
x_seed = RealField(512)('1')
def f(y):
    x_y = x_seed
    for _ in range(10_000):
        x_y = (6*x_y**7 + y) / (7*x_y**6)
    return x_y
lo = 0 
hi = 2**512
while lo <= hi:
    mid = (hi+lo)//2
    x_mid = f(mid)
    if x_mid == x_y:
        y = mid
        break
    elif x_mid < x_y:
        lo = mid + 1
    elif x_mid > x_y:
        hi  = mid - 1
upperbound = next_prime(y)
lowerbound = previous_prime(y)
for abs in range(lowerbound, upperbound):
    qplusp, exact = iroot(abs**2 + 4*n, 2)
    if exact:
        F = PolynomialRing(ZZ, 'x')
        x = F.gen()
        pt = x**2 - (qplusp)*x + n 
        p1, p2 = pt.roots()
        pattern = re.compile(rb"W1\{[\x20-\x7e]+\}")
        for x in (p1[0],p2[0]):
            key = int(x).to_bytes(64)
            pt = ARC4.new(key).decrypt(ct)
            print(pt)
```
Output:
```python
b'W1{im_too_lazy_to_make_a_crypto_challenge_again}'
b'\x8c\xf3\x07\xff\x18\xce\xc0\x99g\xa7\x03\x85k2\x95\xf9s\xa0EU\xd9\xe9\x81\xcf+\x0b!\xafM\xcfv\x11\xb8\xcf\x83\xf2\x7f\x9a!E\xe7%\xdd\xcbF\x80\xc0\x9b'
```
# Flag
W1{im_too_lazy_to_make_a_crypto_challenge_again}
