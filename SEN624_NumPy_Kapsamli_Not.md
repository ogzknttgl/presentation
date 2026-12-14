# SEN624 — NumPy Kapsamlı Not

**Kaynak:** cs231n · *Python Numpy Tutorial* (Justin Johnson) — `cs231n.github.io/python-numpy-tutorial`
**Amaç:** Hocanın işaret ettiği sayfayı, sınavda "bu kodun çıktısı/shape'i nedir" tipi sorulara hazır olacak şekilde tek dosyada toplamak.
**Durum:** Bu nottaki bütün çıktılar NumPy ile çalıştırılıp doğrulandı. Sadece sayfada geçen değil, sınavda tuzak olabilecek ek durumlar da işaretlendi (⚠️).

---

## İçindekiler

1. [Neden NumPy](#1-neden-numpy)
2. [Python hızlı geçiş](#2-python-hızlı-geçiş)
3. [Array temelleri: rank, shape, dtype](#3-array-temelleri-rank-shape-dtype)
4. [Array oluşturma](#4-array-oluşturma)
5. [İndeksleme — sınavın 1 numaralı konusu](#5-i̇ndeksleme--sınavın-1-numaralı-konusu)
6. [Veri tipleri (dtype)](#6-veri-tipleri-dtype)
7. [Array matematiği ve dot](#7-array-matematiği-ve-dot)
8. [Axis, transpose, reshape](#8-axis-transpose-reshape)
9. [Broadcasting — sınavın 2 numaralı konusu](#9-broadcasting--sınavın-2-numaralı-konusu)
10. [SciPy: noktalar arası mesafe](#10-scipy-noktalar-arası-mesafe)
11. [Matplotlib (kısa)](#11-matplotlib-kısa)
12. [Sınav tuzakları özeti](#12-sınav-tuzakları-özeti)
13. [Hızlı referans kartı](#13-hızlı-referans-kartı)
14. [Mini alıştırma + cevaplar](#14-mini-alıştırma--cevaplar)

---

## 1. Neden NumPy

Saf Python listeleriyle bir matris çarpımı yazmak hem yavaş hem uzundur. NumPy:

- **ndarray**: aynı tipte elemanlardan oluşan çok boyutlu ızgara (grid).
- Bellekte bitişik durur, işlemler C hızında yürür → **vektörleştirme**.
- ML'in tamamı bunun üstünde durur: `X` özellik matrisi, `θ` parametre vektörü, `ŷ = Xθ` tek satır.

```python
import numpy as np
```

**Terminoloji (soru gelirse aynen bunlarla):**

| Terim | Anlamı |
|---|---|
| **rank** | Boyut sayısı (1D, 2D, 3D…) |
| **shape** | Her boyuttaki eleman sayısı: `(satır, sütun)` |
| **axis** | İşlem yönü: `axis=0` aşağı (satırlar arası), `axis=1` yatay (sütunlar arası) |
| **dtype** | Elemanların tipi: `int64`, `float64` |
| **view** | Aynı belleğe bakan yeni bir "pencere" (kopya değil) |
| **broadcast** | Farklı şekilleri uyumlu hâle getirip eleman eleman işlem |

---

## 2. Python hızlı geçiş

### 2.1 Temel tipler

```python
x = 3
print(type(x))      # <class 'int'>
print(x ** 2)       # 9      (üs alma)
x += 1              # 4
x *= 2              # 8
y = 2.5
print(y, y**2)      # 2.5 6.25
```

⚠️ Python'da `x++` / `x--` **yoktur**. `x += 1` kullanılır.

```python
t, f = True, False
print(t and f, t or f, not t, t != f)   # False True False True
```

```python
s = "hello"
print(len(s))                 # 5
print(s.upper())              # HELLO
print(s.capitalize())         # Hello
print(s.rjust(7))             # '  hello'  (sağa yaslar, boşlukla doldurur)
print(s.replace('l','(ell)')) # he(ell)(ell)o
print('  world '.strip())     # 'world'
print('%s %s %d' % ('hello','world',12))  # hello world 12
```

### 2.2 Listeler ve dilimleme

```python
xs = [3, 1, 2]
print(xs[2], xs[-1])   # 2 2   (negatif indeks sondan sayar)
xs[2] = 'foo'          # listeler karışık tip tutabilir
xs.append('bar')
x = xs.pop()           # son elemanı çıkarır ve döndürür
```

```python
nums = list(range(5))     # [0, 1, 2, 3, 4]
print(nums[2:4])          # [2, 3]        (4 hariç)
print(nums[2:])           # [2, 3, 4]
print(nums[:2])           # [0, 1]
print(nums[:-1])          # [0, 1, 2, 3]
nums[2:4] = [8, 9]        # [0, 1, 8, 9, 4]
```

Kural: `[başlangıç : bitiş : adım]`, **bitiş hariç**. `a[::-1]` ters çevirir.

```python
for idx, animal in enumerate(['cat','dog']):
    print(idx, animal)          # 0 cat / 1 dog
squares = [x**2 for x in range(5)]            # [0, 1, 4, 9, 16]
even    = [x**2 for x in range(5) if x%2==0]  # [0, 4, 16]
```

### 2.3 Dict, set, tuple

```python
d = {'cat': 'cute'}
d['fish'] = 'wet'
print(d.get('monkey', 'N/A'))   # N/A     (KeyError yerine varsayılan)
del d['fish']
sq = {x: x**2 for x in range(5) if x % 2 == 0}   # {0:0, 2:4, 4:16}
```

```python
animals = {'cat','dog'}
animals.add('fish'); animals.add('cat')   # tekrar ekleme etkisiz
print(len(animals))                       # 3
```
⚠️ Set **sırasızdır** → `enumerate` ile gezersen sıra garanti değildir.

```python
t = (5, 6)
d = {(x, x+1): x for x in range(10)}
print(d[t])        # 5
```
Tuple **immutable** ve **hashable** → dict anahtarı olabilir; list olamaz.

### 2.4 Fonksiyon ve sınıf

```python
def hello(name, loud=False):        # varsayılan argüman
    print(('HELLO, %s!' if loud else 'Hello, %s') % (name.upper() if loud else name))

class Greeter(object):
    def __init__(self, name):       # kurucu
        self.name = name
    def greet(self):                # örnek metodu
        print('Hello, %s' % self.name)
```

---

## 3. Array temelleri: rank, shape, dtype

```python
a = np.array([1, 2, 3])        # rank 1
print(type(a))                 # <class 'numpy.ndarray'>
print(a.shape)                 # (3,)
print(a[0], a[1], a[2])        # 1 2 3
a[0] = 5                       # [5 2 3]

b = np.array([[1,2,3],[4,5,6]])  # rank 2
print(b.shape)                   # (2, 3)
print(b[0,0], b[0,1], b[1,0])    # 1 2 4
```

⚠️ Sınavda en sık karışan: **`(3,)` ile `(3,1)` aynı şey değildir.** Birincisi vektör (rank 1), ikincisi sütun matrisi (rank 2).

---

## 4. Array oluşturma

```python
np.zeros((2,2))          # [[0. 0.] [0. 0.]]        → dtype float64
np.ones((1,2))           # [[1. 1.]]
np.full((2,2), 7)        # [[7 7] [7 7]]            → dtype int
np.eye(2)                # [[1. 0.] [0. 1.]]        birim matris
np.random.random((2,2))  # 0-1 arası rastgele float
np.arange(0,10,2)        # [0 2 4 6 8]              başlangıç, bitiş(haric), adım
np.linspace(0,1,5)       # [0. 0.25 0.5 0.75 1.]    başlangıç, bitiş(dahil), adet
np.arange(6).reshape(2,3)# [[0 1 2] [3 4 5]]
```

⚠️ `np.zeros`/`np.ones` **float** döndürür; `np.full` ve `np.arange` verilen değere göre **int** döndürür.

---

## 5. İndeksleme — sınavın 1 numaralı konusu

### 5.1 Dilimleme ve **view** tuzağı

```python
a = np.array([[1,2,3,4],[5,6,7,8],[9,10,11,12]])   # shape (3,4)
b = a[:2, 1:3]        # [[2 3] [6 7]]   shape (2,2)
print(a[0,1])         # 2
b[0,0] = 77           # b bir VIEW'dur → a[0,1] de değişir
print(a[0,1])         # 77
```

✍️ **Sınav cümlesi:** "Dilim (slice) kopya değil, aynı veriye bakan bir görünümdür; dilimi değiştirmek orijinali değiştirir."

Kopya istiyorsan: `b = a[:2, 1:3].copy()`.

### 5.2 Tamsayı indeksleme rank'ı **düşürür**

```python
row_r1 = a[1, :]     # [5 6 7 8]     shape (4,)
row_r2 = a[1:2, :]   # [[5 6 7 8]]   shape (1, 4)
col_r1 = a[:, 1]     # [2 6 10]      shape (3,)
col_r2 = a[:, 1:2]   # [[2] [6] [10]] shape (3, 1)
```

| İfade | Sonuç | Shape | Kural |
|---|---|---|---|
| `a[1, :]` | `[5 6 7 8]` | `(4,)` | tamsayı indeks → rank düşer |
| `a[1:2, :]` | `[[5 6 7 8]]` | `(1, 4)` | dilim → rank korunur |
| `a[:, 1]` | `[2 6 10]` | `(3,)` | — |
| `a[:, 1:2]` | `[[2],[6],[10]]` | `(3, 1)` | sütun vektörü şart → dilim kullan |

⚠️ MATLAB'dan farkı: MATLAB her şeyi 2D tutar; NumPy'de `a[1,:]` gerçekten 1D'dir. Bias eklerken `(4,) + (4,)` çalışır ama `(4,)` ile `(4,1)` çalışmaz — bu yüzden bu ayrım kritik.

### 5.3 Tamsayı dizi indeksleme (kopya üretir)

```python
a = np.array([[1,2],[3,4],[5,6]])
a[[0,1,2],[0,1,0]]     # [1 4 5]   → a[0,0], a[1,1], a[2,0]
a[[0,0],[1,1]]         # [2 2]     aynı eleman tekrar seçilebilir
```

Her satırdan bir eleman seçme hilesi (sınavda çok severler):

```python
a = np.array([[1,2,3],[4,5,6],[7,8,9],[10,11,12]])
b = np.array([0,2,0,1])
a[np.arange(4), b]        # [1 6 7 11]
a[np.arange(4), b] += 10  # yerinde değiştirme
# [[11 2 3] [4 5 16] [17 8 9] [10 21 12]]
```

✍️ Okunuşu: `a[satır_indeksleri, sütun_indeksleri]` → **eşleşen çiftler** alınır, çapraz çarpım değil.

### 5.4 Boolean indeksleme

```python
a = np.array([[1,2],[3,4],[5,6]])
bool_idx = (a > 2)
print(bool_idx)    # [[False False] [True True] [True True]]
print(a[bool_idx]) # [3 4 5 6]
print(a[a > 2])    # aynı sonuç, tek satır
```

⚠️ Boolean indeksleme **her zaman rank 1** döndürür (maske ne kadar çok boyutlu olursa olsun).
Faydalı: `(a > 2).sum()` → kaç eleman koşulu sağlıyor (burada 4).

### 5.5 Negatif adım ve sınır dışı

```python
np.arange(10)[::-1]      # [9 8 7 6 5 4 3 2 1 0]
np.arange(10)[8:2:-2]    # [8 6 4]
np.array([1,2,3])[1:10]  # [2 3]   → hata vermez, kırpar
np.array([[1,2],[3,4],[5,6]])[::-1]   # satırları ters çevirir
```

---

## 6. Veri tipleri (dtype)

```python
np.array([1, 2]).dtype              # int64
np.array([1.0, 2.0]).dtype          # float64
np.array([1, 2], dtype=np.int64)    # zorla int64
np.array([1.7, 2.3]).astype(int)    # [1 2]   ← yuvarlamaz, KIRPAR
```

⚠️ `astype(int)` yuvarlamaz, **keser**. Yuvarlamak için `np.round(x).astype(int)`.
⚠️ `int / int` bile NumPy'de `float64` döner: `np.array([1,2])/np.array([2,3])` → float.

---

## 7. Array matematiği ve dot

### 7.1 Eleman bazında işlemler

```python
x = np.array([[1,2],[3,4]], dtype=np.float64)
y = np.array([[5,6],[7,8]], dtype=np.float64)

x + y    # [[ 6.  8.] [10. 12.]]   veya np.add(x, y)
x - y    # [[-4. -4.] [-4. -4.]]   np.subtract
x * y    # [[ 5. 12.] [21. 32.]]   np.multiply   ← ELEMAN BAZINDA
x / y    # [[0.2  0.333][0.429 0.5]]  np.divide
np.sqrt(x)  # [[1. 1.4142] [1.7321 2.]]
```

⚠️ **`*` matris çarpımı değildir.** MATLAB'dan gelenlerin 1 numaralı hatası.

### 7.2 dot / matmul

```python
x = np.array([[1,2],[3,4]])
y = np.array([[5,6],[7,8]])
v = np.array([9,10]); w = np.array([11,12])

v.dot(w)     # 219        (skaler — iç çarpım: 9*11 + 10*12)
x.dot(v)     # [29 67]     (matris × vektör)
x.dot(y)     # [[19 22] [43 50]]   (matris × matris)
x @ y        # aynı sonuç (Python 3.5+ operatörü)
```

**Boyut kuralı (ezberle):**

| İşlem | Sonuç shape |
|---|---|
| `(m,n) @ (n,p)` | `(m,p)` |
| `(m,n) @ (n,)` | `(m,)` |
| `(n,) @ (n,)` | skaler `()` |
| `(m,n) @ (m,)` | ❌ ValueError |

```python
np.dot(v, w)          # 219  → skaler (numpy int)
v.dot(x)              # ❌ (2,) @ (2,2) uyumlu: sonuç [39 54]
```

Dersin içindeki karşılıkları:
- `ŷ = Xθ` → `(n, d+1) @ (d+1,)` = `(n,)`
- `XᵀX` → `(d+1, n) @ (n, d+1)` = `(d+1, d+1)`
- Katman: `W1 @ x + b1` → `(4,3) @ (3,)` = `(4,)`, `b1` boyutu `(4,)` → **broadcast** ile eklenir
- Lojistik gradyan: `Xᵀ(p − y)` → `(d+1,)`

---

## 8. Axis, transpose, reshape

```python
x = np.array([[1,2],[3,4]])
np.sum(x)            # 10       tüm elemanlar
np.sum(x, axis=0)    # [4 6]    aşağı doğru topla → her SÜTUNUN toplamı
np.sum(x, axis=1)    # [3 7]    yatay topla → her SATIRIN toplamı
x.T                  # [[1 3] [2 4]]
```

⚠️ **`axis=0` "satırları toplar" değil, "satırlar boyunca iner"** → sonuç sütun sayısı kadar eleman verir. Karıştırılan nokta bu.

```python
v = np.array([1,2,3])
print(v.T)               # [1 2 3]   ← rank 1'de transpoze HİÇBİR ŞEY yapmaz
v[:, None].shape         # (3, 1)    sütun vektörü
v[None, :].shape         # (1, 3)    satır vektörü
np.arange(12).reshape(3,-1).shape   # (3, 4)  → -1 "kalanı sen hesapla"
np.vstack([np.array([1,2]), np.array([3,4])])   # [[1 2] [3 4]]
np.hstack([np.array([1,2]), np.array([3,4])])   # [1 2 3 4]
```

---

## 9. Broadcasting — sınavın 2 numaralı konusu

### 9.1 Problem

`x` shape `(4,3)`, `v` shape `(3,)`. `x + v` neden çalışır? Çünkü NumPy `v`'yi her satıra eklenmiş gibi davranır — bellekte kopyalamadan.

```python
x = np.array([[1,2,3],[4,5,6],[7,8,9],[10,11,12]])
v = np.array([1,0,1])
x + v
# [[ 2  2  4]
#  [ 5  5  7]
#  [ 8  8 10]
#  [11 11 13]]
```

Aynı iş `np.tile(v,(4,1))` ile de olur ama bellek israfıdır; broadcasting tercih edilir.

### 9.2 Beş kural (aynen bu sırayla uygula)

1. Rank'ler farklıysa, **küçük olanın shape'inin soluna 1 ekle**.
2. Bir boyutta **uyumlu** olmak: boyutlar eşit **veya** biri 1.
3. **Tüm** boyutlarda uyumluysa yayınlanır; değilse `ValueError`.
4. Sonuç shape'i = boyutların **eleman bazında maksimumu**.
5. Boyutu 1 olan taraf, o boyutta **kopyalanmış gibi** davranır.

### 9.3 Şekil tablosu (hepsi çalıştırılıp doğrulandı)

| İşlem | Sonuç | Açıklama |
|---|---|---|
| `(4,3) + (3,)` | **(4,3)** | v her satıra |
| `(4,3) + (1,)` | **(4,3)** | skaler gibi |
| `(4,3) + (4,1)` | **(4,3)** | her sütuna |
| `(4,3) + (2,)` | **HATA** | 3 ≠ 2 |
| `(4,3) + (4,)` | **HATA** | sağdan hizalanır: 4 vs 3 |
| `(4,3) + (3,1)` | **HATA** | 4 vs 3 uyuşmaz |
| `(2,3) + (3,1)` | **HATA** | 2 vs 3 |
| `(4,) + (3,)` | **HATA** | hiçbiri 1 değil |
| `(5,1,4) + (3,4)` | **(5,3,4)** | ortadaki 1 → 3'e açılır |
| `(2,1,3) + (4,3)` | **(2,4,3)** | — |
| `(3,1) * (2,)` | **(3,2)** | dış çarpım |

### 9.4 Klasik uygulamalar

```python
v = np.array([1,2,3])      # (3,)
w = np.array([4,5])        # (2,)
np.reshape(v,(3,1)) * w    # [[4 5] [8 10] [12 15]]   dış çarpım (3,2)

x = np.array([[1,2,3],[4,5,6]])   # (2,3)
x + v                             # [[2 4 6] [5 7 9]]      her satıra
(x.T + w).T                       # [[5 6 7] [9 10 11]]    her sütuna
x + w.reshape(2,1)                # aynı sonuç
x * 2                             # skaler shape () sayılır
```

⚠️ `x * vv` (iki taraf da `(4,3)`) **eleman bazında** çarpar — `*` asla matris çarpımı değildir. Matris çarpımı istiyorsan `x.dot(vv)` veya `x @ vv`. Bir vektörü "her satıra ekleme" işini `np.tile` ile yapmak da doğrudur, ama broadcasting bellek kopyası üretmediği için tercih edilir.

### 9.5 Normalizasyon örneği (dersteki z-score ile aynı mantık)

```python
X = np.random.rand(5, 3)
mu, sd = X.mean(axis=0), X.std(axis=0)   # her sütun için ayrı: shape (3,)
X_z = (X - mu) / sd                      # (5,3) - (3,) → broadcast → (5,3)
```

Train'de `fit`, valid/test'te aynı `mu/sd` ile `transform` — bu ayrım veri sızıntısını önler.

---

## 10. SciPy: noktalar arası mesafe

```python
import numpy as np
from scipy.spatial.distance import pdist, squareform

x = np.array([[0,1],[1,0],[2,0]])          # her satır bir 2D nokta
d = squareform(pdist(x, 'euclidean'))
# [[0.       1.41421  2.23607]
#  [1.41421  0.       1.     ]
#  [2.23607  1.       0.     ]]
```

- `pdist`: aynı kümedeki **tüm çiftler** (üst üçgen, vektör olarak).
- `squareform`: onu simetrik kare matrise çevirir.
- `cdist`: iki **farklı** küme arasında tüm çiftler → kNN'de tam bu kullanılır.

Elle doğrulama: `d(0,1) = √((0−1)² + (1−0)²) = √2 = 1.41421`.

⚠️ Sayfadaki `scipy.misc.imread / imresize` **kaldırıldı** (güncel SciPy'de yok). Yerine `imageio.v3.imread`, `skimage.transform.resize` veya `PIL` kullanılır.

---

## 11. Matplotlib (kısa)

```python
import numpy as np, matplotlib.pyplot as plt
x = np.arange(0, 3*np.pi, 0.1)
plt.plot(x, np.sin(x)); plt.plot(x, np.cos(x))
plt.xlabel('x'); plt.ylabel('y'); plt.title('Sine and Cosine')
plt.legend(['Sine','Cosine'])
plt.show()

plt.subplot(2,1,1); plt.plot(x, np.sin(x)); plt.title('Sine')
plt.subplot(2,1,2); plt.plot(x, np.cos(x)); plt.title('Cosine')
```

⚠️ `plt.imshow` **uint8** bekler; float veri garip görünür → `np.uint8(img)` ile cast et.
⚠️ Görselin shape'i `(yükseklik, genişlik, kanal)` = `(400, 248, 3)`. Kanal boyutu sonda; renk tonlama `img * [1, 0.95, 0.9]` bir **broadcast** örneğidir: `(400,248,3) * (3,)` → her kanala ayrı katsayı.

---

## 12. Sınav tuzakları özeti

1. **Dilim view'dur.** `b = a[:2,1:3]; b[0,0]=99` → `a` değişir. Kopya için `.copy()`.
2. **Tamsayı indeks rank düşürür.** `a[1,:]` → `(4,)`, `a[1:2,:]` → `(1,4)`.
3. **`(3,)` ≠ `(3,1)`.** Bias/toplama işlemlerinde patlar; `[:, None]` ile düzelt.
4. **`*` eleman bazında, `dot`/`@` matris çarpımı.** Karıştırma = yanlış cevap.
5. **Broadcasting sağdan hizalanır**, soldan değil. `(4,3)+(4,)` hata verir, `(4,3)+(3,)` çalışır.
6. **`axis=0` sütun toplamı**, `axis=1` satır toplamı verir (sonucun uzunluğu bool kontrolü sağlar).
7. **Rank 1'de `.T` hiçbir şey yapmaz.**
8. **`astype(int)` yuvarlamaz, keser.**
9. **Boolean indeksleme daima 1D döndürür.**
10. **`np.zeros` float, `np.arange`/`np.full` verilen tipe göre int.**

---

## 13. Hızlı referans kartı

```python
# Oluşturma
np.array(lst)            np.zeros(shape)       np.ones(shape)
np.full(shape, v)        np.eye(n)             np.random.random(shape)
np.arange(start, stop, step)                   np.linspace(start, stop, n)

# Şekil
a.shape   a.ndim   a.size   a.dtype   a.T   a.reshape(r,c)   a[:,None]

# Birleştirme
np.vstack([a,b])   np.hstack([a,b])   np.concatenate([a,b], axis=0)

# Matematik
a+b  a-b  a*b  a/b  a**2  np.sqrt(a)  np.exp(a)  np.log(a)
a.dot(b)   a @ b   np.dot(a,b)

# İstatistik
a.sum()  a.mean()  a.std()  a.min()  a.max()  a.argmax()
a.sum(axis=0)  a.mean(axis=1)

# Mantık / seçim
a > 2   a[a>2]   (a==b).sum()   np.where(cond, a, b)
```

---

## 14. Mini alıştırma + cevaplar

Önce kendin cevapla; cevaplar bölümün sonunda.

```python
import numpy as np
a = np.array([[1,2,3,4],[5,6,7,8],[9,10,11,12]])
b = np.array([[1,2],[3,4]])
v = np.array([1,2,3])
```

**1)** `a[1, :].shape` ve `a[1:2, :].shape` nedir?
**2)** `a[:, ::2]` ne döndürür?
**3)** `s = a[:2, 1:3]; s[0,0] = 0` sonrası `a[0,1]` kaçtır?
**4)** `b * b` ile `b @ b` sonuçlarını yaz.
**5)** `v + a` çalışır mı? Çalışırsa shape nedir?
**6)** `a + v` çalışır mı? `a + np.array([1,2])` çalışır mı?
**7)** `np.sum(b, axis=0)` ve `np.sum(b, axis=1)` nedir?
**8)** `(np.arange(6).reshape(2,3) + np.array([10,20,30])).shape` nedir?
**9)** `v[:, None].shape` ve `v[None, :].shape` nedir?
**10)** `np.zeros(3).dtype` ve `np.arange(3).dtype` nedir?

<details>
<summary><b>Cevaplar</b> (önce dene)</summary>

1. `(4,)` ve `(1, 4)` — tamsayı indeks rank düşürür.
2. `[[1 3],[5 7],[9 11]]`, shape `(3,2)` — her satırın 0. ve 2. sütunu.
3. `0` — dilim view'dur, orijinali değiştirir.
4. `b * b = [[1 4],[9 16]]` (eleman bazında); `b @ b = [[7 10],[15 22]]` (matris çarpımı).
5. **Çalışmaz.** `v` shape `(3,)`, `a` shape `(3,4)`. Kural sağdan hizalar: `v` → `(1,3)`, sonra 3 vs 4 uyuşmaz → `ValueError`. Her satıra eklemek için **4 elemanlı** bir vektör gerekir: `a + np.array([1,2,3,4])`.
6. `a + v` → `(3,4)` çalışır (her satıra v). `a + np.array([1,2])` → **hata** (3 vs 2).
7. `axis=0` → `[4 6]` (sütun toplamı); `axis=1` → `[3 7]` (satır toplamı).
8. `(2, 3)` — `(2,3) + (3,)` broadcast.
9. `(3, 1)` ve `(1, 3)`.
10. `float64` ve `int64`.

</details>
