# SEN624 — Slayt Haritası ve Klasik (Yazılı) Soru Adayları

7 deste incelendi (28+28+24+23+21+42+23 ≈ 189 slayt). 5–7 görsel ağırlıklı olduğu için OCR ile okundu; sayısal örnekler elle doğrulandı (aşağıdaki tüm değerler slaytlarla birebir tuttu).

## Deste özeti

| # | Deste | İçerik | Matematik yoğunluğu |
|---|-------|--------|--------------------|
| 1 | Introduction to AI | AI tanımı, 4 perspektif, ajan/PEAS, ortam özellikleri, AI–ML–DL, öğrenme paradigmaları, yaşam döngüsü, overfitting, veri kalitesi, NIST güven çerçevesi | Düşük (kavram) |
| 2 | ML Foundations | Örnek/özellik/hedef, X ve y, sınıflandırma–regresyon, kayıp (MSE hesabı), gradyan inişi, parametre–hiperparametre, one-hot, ölçekleme, train/val/test, veri sızıntısı | Orta |
| 3 | ML Foundations (devam) | Özellik mühendisliği (z-score, sin/cos döngüsel, etkileşim terimi), koşullu olasılık tablosu, ampirik risk, öğrenme oranı, batch/epoch, bias–variance, early stopping tablosu, ridge α seçimi, CV, zaman/grup bazlı ayrım, pipeline | **Yüksek** |
| 4 | Supervised Learning | Ev fiyatı örneği, MSE, OLS skaler kapalı form, matris normal denklemler, ridge kapalı form, polinom regresyon, lojistik regresyon (sigmoid, loss, gradyan adımı), softmax, kNN (Öklid, oylama, ağırlıklı) | **Çok yüksek** |
| 5 | Supervised (devam) — Naive Bayes | Bayes teoremi, bağımsızlık varsayımı, Weather veri kümesi tam çözümü, Laplace smoothing, metin sınıflandırma (Çince/Japonca örneği), log-olasılık hilesi, TF-IDF | **Yüksek** |
| 6 | Neural Networks | Doğrusal diskriminant fonksiyonu (geometri, w0/‖w‖), çok sınıflı karar fonksiyonu, doğrusal sınıflandırma (3072 boyut), perceptron (algoritma + güncelleme), XOR, MLP, evrensel yaklaşımlayıcı, aktivasyon fonksiyonları, forward pass kodu | **Yüksek** |
| 7 | Backprop + Metrikler | Geri yayılım: 13 slaytlık tek bir sayısal örnek (ileri geçiş → hata → zincir kuralı → ağırlık güncelleme), sınıflandırma metrikleri (confusion, precision, recall, F1), ROC/AUC, regresyon metrikleri (MAE, MSE, RMSE, R²) | **Çok yüksek** |

---

## Klasik (yazılı) soru adayları — olasılık sırasına göre

### 1. Geri yayılım: tek bir örnek üzerinde ileri + geri geçiş ★★★★★
Destede 13 slayt ayrılmış, tek örnek var (Matt Mazur örneği). Bu, "matematiksel sorulacak" şeyin en güçlü adayı.

Verilen: i1=0.05, i2=0.10, hedefler t1=0.01, t2=0.99, η=0.5
w1=0.15, w2=0.20, w3=0.25, w4=0.30, w5=0.40, w6=0.45, w7=0.50, w8=0.55, b1=0.35, b2=0.60

Doğrulanmış ara sonuçlar:
- net_h1 = 0.15·0.05 + 0.20·0.10 + 0.35 = **0.3775** → out_h1 = σ = **0.593269992**
- net_h2 = 0.25·0.05 + 0.30·0.10 + 0.35 = 0.39250 → out_h2 = **0.596884378**
- net_o1 = 0.40·0.59327 + 0.45·0.59688 + 0.60 = **1.105905967** → out_o1 = **0.75136507**
- net_o2 = 0.50·0.59327 + 0.55·0.59688 + 0.60 = 1.2249214 → out_o2 = **0.772928465**
- E_o1 = ½(0.01−0.75137)² = **0.274811083**; E_o2 = **0.023560026**; E_toplam = **0.298371109**
- ∂E/∂w5 = 0.74136507 · 0.186815602 · 0.593269992 = **0.082167041** → w5_yeni = 0.40 − 0.5·0.082167 = **0.35891648**

Tam güncelleme tablosu (η=0.5):
| Ağırlık | ∂E/∂w | Yeni değer |
|---|---|---|
| w1 | 0.000438569 | 0.1497807 |
| w2 | 0.000877135 | 0.1995614 |
| w3 | 0.000497713 | 0.2497511 |
| w4 | 0.000995425 | 0.2995023 |
| w5 | 0.082167041 | 0.3589165 |
| w6 | 0.082667628 | 0.4086662 |
| w7 | −0.022602540 | 0.5113013 |
| w8 | −0.022740242 | 0.5613701 |

Beklenen soru tipleri: (a) yalnız ileri geçiş + hata, (b) tek ağırlık için zincir kuralı, (c) sigmoid türevi out(1−out) kullanımını gerekçelendirme, (d) gizli katman ağırlığı (w1) güncellemesi — iki çıkışın katkısı toplanır, en zor kısım burası.

### 2. Naive Bayes + Laplace smoothing ★★★★★
Weather veri kümesi deste 5'te baştan sona çözülmüş; metin sınıflandırmada da +1 düzeltmesi sayı olarak gösterilmiş. Sınavda **yeni bir küçük tablo** verip aynısını istemeleri çok olası.

Weather sonucu (doğrulandı): X = (Sunny, Hot, Normal, False)
- P(Yes)·Π = 9/14 · 2/9 · 2/9 · 6/9 · 6/9 = **0.014109** → Yes
- P(No)·Π = 5/14 · 3/5 · 2/5 · 1/5 · 2/5 = **0.006857**

Metin örneği (4 doküman, c/j sınıfları, |V|=6):
- P(c)=3/4, P(j)=1/4; P(Chinese|c)=(5+1)/(8+6)=3/7, P(Tokyo|c)=P(Japan|c)=1/14
- Test "Chinese Chinese Chinese Tokyo Japan": P(c|d)≈**0.000301**, P(j|d)≈**0.000135** → c
- Log hilesi: log P(c|d) ∝ log P(c) + Σ log P(w|c) — sıfıra çökme/underflow gerekçesi

Sık istenen ekler: neden normalizasyon (P(X)) gerekmediği, neden "naive", smoothing olmasa ne olurdu (sıfır olasılık tüm çarpımı sıfırlar).

### 3. OLS: elle eğim + kesişim, sonra MSE ★★★★☆
Üç noktalı ev fiyatı örneği destede tam sayılarla çözülmüş.
Alan 50/100/150, fiyat 155/245/355 → x̄=100, ȳ=251.667
- Sxy = (−50)(−96.667) + 0 + (50)(103.333) = 10000; Sxx = 5000 → **w = 2**
- b = 251.667 − 2·100 = **51.667** (slayttaki "50" sadece anlatım amaçlıydı, gerçek fit 51.67)
- ŷ(100) = 251.67; MSE = (25+25+25)/3 = **25**

Ek soru: "hangi noktada tahmin gerçekle aynı?" (x=x̄), "kesişim 0 alan evde anlamlı mı?" (hayır), "Sxx=0 olursa?" (eğim tanımsız).

### 4. Lojistik regresyon: skor → olasılık → kayıp → tek gradyan adımı ★★★★☆
- z = b + Σw·x; spam e-postası B: z = −3 + 1·3 + 0.5·4 = **2** → p = σ(2) = **0.8808**
- Kayıp: gerçek spam ise −ln(0.8) = **0.2231**; gerçek spam değilse −ln(0.2) = **1.609**
- Gradyan: ∇ = Xᵀ(p − y), güncelleme θ ← θ − η·∇
- Eşik etkisi: 0.50 vs 0.80 tablosu (Q spam kaçar, R yanlış alarmdan kurtulur)
- Softmax: (0.7, 0.2, 0.1), doğru sınıf setosa → kayıp −ln 0.7 = **0.3567**

### 5. Ridge / normal denklemler (küçük matris) ★★★☆☆
θ = (XᵀX + λD)⁻¹Xᵀy, D'de ilk köşegen 0 (kesişim cezalanmaz). 2×2 XᵀX ile λ'nın çözümü nasıl kaydırdığı sorulabilir. Ayrıca: X tam sütun ranklı değilse ters yok → Moore–Penrose; pratikte QR/SVD.

### 6. kNN: elle mesafe + oy ★★★☆☆
Yeni çiçek (2.0, 1.0): A(2.0,0.5) d=0.5 Setosa; B(1.0,1.0) d=1.0 Setosa; C(3.0,1.0) d=1.0 Versicolor → k=3'te **Setosa 2–1**.
Regresyon varyantı: 200, 220, 240 → **220**. Ağırlıklı: 1/d ağırlıkları. "Ölçekleme neden şart" (cm vs mm) ve "k küçük/büyük olursa" yorumu.

### 7. Perceptron izleme (trace) ★★★☆☆
θ=0'dan başlayıp 2–3 örnek için hata düzeltmesi yaptırma: hata varsa θ ← θ + y·x. Doğrusal ayrılabilirlik, XOR'da neden durduğu (yakınsamaz), w'nun eğitim örneklerinin doğrusal kombinasyonu olması.

### 8. Metrikler: karışıklık matrisinden hesap ★★★★☆
TP/FP/FN/TN verilip accuracy, precision, recall, F1 istenir. Regresyonda MAE/MSE/RMSE/R²; R²=1−SS_res/SS_tot. ROC/AUC yorumu (0.5 rastgele, <0.5 ters model). Destede formüller açıkça yazılı olduğu için "formülü uygula" tipi klasik soru bedava puan.

### 9. Doğrusal diskriminant geometrisi ★★☆☆☆
y(x)=wᵀx+w0; karar yüzeyi w'ye dik; orijinden uzaklık |w0|/‖w‖; bir noktanın işaretli dik uzaklığı y(x)/‖w‖; iki sınıf sınırı (wk−wj)ᵀx+(wk0−wj0)=0. Kısa ispat/türetme sorulabilir.

### 10. Küçük MLP ileri geçişi ★★★☆☆
Destedeki 3-4-4-1 ağ: h1=f(W1x+b1), h2=f(W2h1+b2), out=W3h2+b3. Sayı verilip tek nöron çıktısı istenir. Tek katmanlı sigmoid ağın lojistik regresyon olduğu gözlemi klasik kısa cevap.

### 11. Tablo okuma / küçük hesap soruları (kolay puan) ★★★★☆
Bunlar destelerde tablo hâlinde duruyor, klasikte "hesaplayın/yorumlayın" diye gelme olasılığı yüksek:
- z-score: μ=20, σ=5, x=30 → z=**2**; scaler sadece train'de fit edilir
- Döngüsel özellik: h=0,6,12,18 → (sin,cos) = (0,1),(1,0),(0,−1),(−1,0); neden iki koordinat
- Etkileşim: ŷ=b+w1T+w2O+w3TO → boşken eğim w1, doluyken w1+w3
- Batch/epoch: 1200 örnek / 100 batch = **12 güncelleme**/epoch
- Early stopping: val MSE 0.90, 0.60, **0.55**, 0.65 → epoch **30**'da dur
- Ridge α: 0.01→0.70, 0.1→0.52, 1→**0.40**, 10→0.56 → α=1
- Koşullu olasılık: P(defect)=22/200=**0.11**, P(defect|B)=16/80=**0.20**, P(defect|A)=**0.05**; korelasyon ≠ nedensellik

### 12. Kavramsal klasikler (matematiksiz, ama yazılıya uygun) ★★★★☆
- PEAS ile bir görev tanımlama (robot denetim örneği gibi yeni bir senaryo)
- Ortam özellikleri: tam/kısmi gözlemlenebilir, deterministik/stokastik
- Overfitting / underfitting: eğri verilip teşhis + çözüm (daha çok veri, regularization, early stopping, sadeleştirme)
- Veri sızıntısı: 3 tip (gelecek bilgisi, ön işleme, grup) + çözüm (önce böl, pipeline)
- Train/validation/test ayrımının gerekçesi; CV; zaman serisinde rastgele bölmenin neden yanlış olduğu
- Distribution shift ve izleme
- AI ≠ ML ≠ DL; arama tabanlı AI öğrenmesiz olabilir
- Bias–variance ayrımı, model kapasitesi ve inductive bias

---

### 13. NumPy: indeksleme, broadcasting, dot — HOCA NOTU ★★★★★
Hoca cs231n Python/NumPy tutorial'ını (`python-numpy-tutorial/#array-indexing`) işaret etmiş ve "indexing, broadcasting, matris/dot hesabı gelebilir" demiş. Yani sınavda **"aşağıdaki kodun çıktısı/shape'i nedir"** tipi soru var. Aşağıdaki tüm çıktılar numpy ile bizzat çalıştırılıp doğrulandı.

#### a) İndeksleme — tuzaklar
```python
a = np.array([[1,2,3,4],[5,6,7,8],[9,10,11,12]])   # shape (3,4)
b = a[:2, 1:3]        # [[2,3],[6,7]]  shape (2,2)
b[0,0] = 77           # DİKKAT: dilim görünümdür (view) → a[0,1] de 77 olur
```
| İfade | Sonuç | Shape |
|---|---|---|
| `a[1, :]` | `[5 6 7 8]` | **(4,)** — rank düşer |
| `a[1:2, :]` | `[[5 6 7 8]]` | **(1, 4)** — rank korunur |
| `a[:, 1]` | `[2 6 10]` | **(3,)** |
| `a[:, 1:2]` | `[[2],[6],[10]]` | **(3, 1)** |

Tamsayı dizi indeksleme (kopya üretir, view değil):
```python
c = np.array([[1,2],[3,4],[5,6]])
c[[0,1,2],[0,1,0]]      # [1 4 5]  → (c[0,0], c[1,1], c[2,0])
c[[0,0],[1,1]]          # [2 2]    aynı eleman tekrar seçilebilir
d = np.array([[1,2,3],[4,5,6],[7,8,9],[10,11,12]]); idx = np.array([0,2,0,1])
d[np.arange(4), idx]    # [1 6 7 11]  her satırdan bir eleman
d[np.arange(4), idx] += 10   # yerinde değiştirme
c[c > 2]                # [3 4 5 6]   boolean maske, rank 1 döner
```

#### b) Broadcasting kuralları (5 madde — aynen ezberle)
1. Rank'ler eşit değilse, küçük olanın şeklinin **soluna 1 eklenir**.
2. Bir boyutta uyumlu sayılmak için: ya boyutlar eşit, ya biri **1**.
3. Tüm boyutlarda uyumluysa yayınlanır, değilse `ValueError`.
4. Sonuç şekli = boyutların **eleman bazında maksimumu**.
5. Boyutu 1 olan taraf, o boyutta **kopyalanmış gibi** davranır (bellekte kopya yok).

Doğrulanmış şekil tablosu:
| İşlem | Sonuç |
|---|---|
| `(4,3) + (3,)` | **(4, 3)** — v her satıra eklenir |
| `(4,3) + (1,)` | **(4, 3)** — skaler gibi |
| `(4,3) + (4,1)` | **(4, 3)** — her sütuna |
| `(4,3) + (2,)` | **HATA** |
| `(4,3) + (4,)` | **HATA** (sağdan hizalanır: 3≠4) |
| `(4,3) + (3,1)` | **HATA** |
| `(4,) + (3,)` | **HATA** |
| `(2,3) + (3,1)` | **HATA** |
| `(5,1,4) + (3,4)` | **(5, 3, 4)** |
| `(2,1,3) + (4,3)` | **(2, 4, 3)** |
| `reshape(v,(3,1)) * w`, v:(3,), w:(2,) | **(3, 2)** dış çarpım |

Klasik örnekler (cs231n):
```python
x = np.array([[1,2,3],[4,5,6]]); v = np.array([1,0,1]); w = np.array([4,5])
x + v              # [[2,2,4],[5,5,7]]         her satıra v
(x.T + w).T        # [[5,6,7],[9,10,11]]       her sütuna w
x + w.reshape(2,1) # aynı sonuç
x * 2              # [[2,4,6],[8,10,12]]       skaler → shape () sayılır
```

#### c) dot / matmul — boyut kuralı
`(m, n) @ (n, p) → (m, p)`; vektör-vektör → **skaler** (iç çarpım); `(m,n) @ (n,)` → `(m,)`.
```python
x = np.array([[1,2],[3,4]]); y = np.array([[5,6],[7,8]])
v = np.array([9,10]);        w = np.array([11,12])
v.dot(w)        # 219            = 9·11 + 10·12
x.dot(v)        # [29 67]        = [1·9+2·10, 3·9+4·10]
x.dot(y)        # [[19,22],[43,50]]
x * y           # eleman bazında! [[5,12],[21,32]]  ← MATLAB'dan farkı
```
Ayrıca: `np.sum(x)=10`, `np.sum(x, axis=0)=[4 6]` (sütun toplamı), `np.sum(x, axis=1)=[3 7]` (satır toplamı), `v.T` rank-1'de hiçbir şey yapmaz.

#### d) Bu neden dersin içinde önemli
- Regresyonun matris hali: `ŷ = Xθ` → `(n, d+1) @ (d+1,) = (n,)`
- Normal denklem: `XᵀX` → `(d+1, n) @ (n, d+1) = (d+1, d+1)`
- Bir katmanın ileri geçişi: `W1 @ x + b1` → `(4,3) @ (3,) = (4,)`; bias `(4,)` doğrudan broadcast olur
- Lojistik regresyon gradyanı: `Xᵀ(p − y)` → `(d+1, n) @ (n,) = (d+1,)`
- kNN'de `pdist/squareform` ile tüm ikili Öklid uzaklıkları

Yani "dot hesabı" sorusu büyük olasılıkla şu iki kılıkta gelir: (i) 2×2 veya 2×3 matrislerin elle çarpımı, (ii) `(4,3) @ (3,)` gibi bir ifadenin **çıktı şeklinin** sorulması.

## Zayıf/az işlenmiş (klasik soru olarak düşük olasılık)
- TF-IDF formülü (sadece link verilmiş)
- Evrensel yaklaşımlayıcı teoreminin ispatı (sadece atıf var)
- PCA'nın cebiri (yalnız "yüksek varyans yönleri" cümlesi)
- Düzenlileştirme gradyanının tam türetmesi (sadece "penaltının gradyanı eklenir" denmiş)
- Hiperparametre arama yöntemleri (grid/random/bayes) — hiç yok

## Sınav stratejisi notu
Test kısmı büyük olasılıkla tanım/ayırt etme (AI-ML-DL, parametre-hiperparametre, precision-recall, overfitting, leakage) üzerinden; klasik kısım ise **hesaplamalı 3-4 soru** (geri yayılım, Naive Bayes, OLS/MSE veya lojistik, metrik tablosu) + **1 NumPy kod/şekil sorusu** + 1-2 yorum sorusu şeklinde dağılır. Sayısal sorularda ara adımları yazmak kısmi puan getirir; slaytların hepsi ara değerleri (net, out, türev) ayrı ayrı gösteriyor — aynı formatı kullan.

NumPy sorusunda en hızlı puan: (1) sağdan hizalama kuralıyla shape bulma, (2) `a[1,:]` vs `a[1:2,:]` rank farkı, (3) dilimin **view** olduğu, (4) `*` eleman bazında / `dot` matris çarpımı ayrımı.

---

# BÖLÜM 2 — Hocanın işaret ettiği iki kesin konu (tam çözümlü prova)

Hoca açıkça "backprop çıkabilir, ekrandaki gibi" ve "iki vektörden accuracy / diğer formüller" dedi. Aşağıdaki tüm sayılar Python'da hesaplanıp doğrulandı.

## A. Geri yayılım — sınav şablonu ve tam çözüm

### Şablon (ekran görüntüsündeki zincir sırası)
1. **İleri geçiş**: `net = w·girdiler + b`, sonra `out = σ(net)`. Gizli katman → çıktı katmanı.
2. **Hata**: `E_toplam = ½(t₁−out₁)² + ½(t₂−out₂)²`
3. **Çıktı deltası**: `∂E/∂out = −(t − out)` → `∂out/∂net = out(1−out)` → `δ_çıkış = ∂E/∂net = (out − t)·out·(1−out)`
   (ekranda `−(t−out)·out(1−out)` yazılmış; `out − t` ile aynı şey)
4. **Ağırlık gradyanı**: `∂E/∂w = δ_çıkış · (o ağırlığın bağlandığı gizli nöronun çıktısı)`
5. **Güncelleme**: `w_yeni = w − η·∂E/∂w`
6. **Gizli katmana yay** (en zor adım, iki çıkışın katkısı **toplanır**):
   `δ_gizli = (δ_o1·w5 + δ_o2·w7) · out_gizli(1−out_gizli)` → `∂E/∂w1 = δ_gizli · i1`
7. **Bias**: `∂E/∂b = δ` (o katmanın deltalarının toplamı).

### A1. Destedeki örnek — tam çözüm (slaytın bitirmediği kısımlar dahil)
Girdi `i1=0.05, i2=0.10`, hedef `t1=0.01, t2=0.99`, η=0.5
`w1..w8 = 0.15, 0.20, 0.25, 0.30, 0.40, 0.45, 0.50, 0.55`, `b1=0.35, b2=0.60`

İleri geçiş:
| Adım | Hesap | Sonuç |
|---|---|---|
| net_h1 | 0.15·0.05 + 0.20·0.10 + 0.35 | 0.377500 |
| out_h1 | σ(0.3775) | 0.593269992 |
| net_h2 | 0.25·0.05 + 0.30·0.10 + 0.35 | 0.392500 |
| out_h2 | σ(0.3925) | 0.596884378 |
| net_o1 | 0.40·0.59327 + 0.45·0.59688 + 0.60 | 1.105905967 |
| out_o1 | σ(1.1059) | **0.751365070** |
| net_o2 | 0.50·0.59327 + 0.55·0.59688 + 0.60 | 1.224921404 |
| out_o2 | σ(1.2249) | **0.772928465** |

Hata: E_o1 = ½(0.01−0.751365)² = **0.274811083**; E_o2 = ½(0.99−0.772928)² = **0.023560026** → **E_toplam = 0.298371109**

Deltalar: δ_o1 = (0.751365−0.01)·0.751365·0.248635 = **0.138498562**; δ_o2 = −**0.038098237**

Tam güncelleme tablosu (η=0.5) — **sınavda bu tablo istenebilir**:
| Ağırlık | ∂E/∂w | yeni |
|---|---|---|
| w1 | +0.000438568 | 0.14978072 |
| w2 | +0.000877135 | 0.19956143 |
| w3 | +0.000497713 | 0.24975114 |
| w4 | +0.000995425 | 0.29950229 |
| w5 | +0.082167041 | 0.35891648 |
| w6 | +0.082667628 | 0.40866619 |
| w7 | −0.022602540 | 0.51130127 |
| w8 | −0.022740242 | 0.56137012 |
| b1 | +0.018725609 (δ_h1+δ_h2) | 0.34063720 |
| b2 | +0.100400325 (δ_o1+δ_o2) | 0.54979984 |

Gizli katman ara değerleri (ekranda görünmeyen, sorulması en olası kısım):
`δ_h1 = (0.138498562·0.40 + (−0.038098237)·0.50) · 0.59327·0.40673 = 0.008771355`
`∂E/∂w1 = δ_h1·i1 = 0.008771355·0.05 = 0.000438568`
`δ_h2 = (0.138498562·0.45 + (−0.038098237)·0.55) · 0.59688·0.40312 = 0.009954255`

### A2. Yeni varyant (ezberi kırmak için — aynı mimari, farklı sayılar)
`i1=0.10, i2=0.20, t1=0.30, t2=0.70, η=0.5`
`w1..w8 = 0.10, 0.25, 0.35, 0.15, 0.20, 0.30, 0.45, 0.40`, `b1=0.20, b2=0.10`

| Adım | Sonuç |
|---|---|
| net_h1, out_h1 | 0.260000 → 0.564636292 |
| net_h2, out_h2 | 0.265000 → 0.565865003 |
| net_o1, out_o1 | 0.382687 → 0.594520953 |
| net_o2, out_o2 | 0.580432 → 0.641166880 |
| E_o1, E_o2, E_toplam | 0.043371296 / 0.001730668 / **0.045101964** |
| δ_o1, δ_o2 | 0.070998926 / −0.013535848 |
| δ_h1, δ_h2 | 0.001993287 / 0.003902421 |

| Ağırlık | ∂E/∂w | yeni |
|---|---|---|
| w1 | +0.000199329 | 0.09990034 |
| w2 | +0.000398657 | 0.24980067 |
| w3 | +0.000390242 | 0.34980488 |
| w4 | +0.000780484 | 0.14960976 |
| w5 | +0.040088570 | 0.17995571 |
| w6 | +0.040175807 | 0.27991210 |
| w7 | −0.007642831 | 0.45382142 |
| w8 | −0.007659463 | 0.40382973 |
| b1 | +0.005895707 | 0.19705215 |
| b2 | +0.057463078 | 0.07126846 |

### A3. Bu soruda puan kaybettiren 5 hata
1. `out(1−out)` yerine `net(1−net)` yazmak. Türev **çıktının** fonksiyonudur.
2. Gizli katmanda iki çıkışın katkısını toplamayı unutmak (`δ_o1·w5 + δ_o2·w7`).
3. `∂E/∂w5`'i hesaplarken bağlı olduğu gizli nöronun çıktısıyla (out_h1) çarpmayı atlamak — girdi i1 ile çarpmak klasik hata.
4. İşaret: `δ = out − t` (artı) ya da `−(t − out)`; ikisi de aynı. Kayıp türevini `−(t−out)` yazıp sonra `−` işaretini düşürmek en sık hata.
5. `w7`, `w8` gradyanları **negatif** çıkar (t2=0.99 > out_o2 olduğu için ağırlıklar **artar**). İşaret sürprizi değil, kontrol noktası.

---

## B. Metrikler — iki vektörden hesaplama

### Şablon: verilen iki vektörden karışıklık matrisi
`y_true` ve `y_pred` aynı uzunlukta iki vektör. Önce **hangisinin "pozitif" sınıf olduğunu** belirle (genellikle 1; hastalık/hata varsa "var").
|  | Tahmin = pozitif | Tahmin = negatif |
|---|---|---|
| **Gerçek = pozitif** | TP | FN |
| **Gerçek = negatif** | FP | TN |

Sonra: `Accuracy = (TP+TN)/N`, `Precision = TP/(TP+FP)`, `Recall = TP/(TP+FN)`, `F1 = 2PR/(P+R)`.

### B1. Klasik iki vektör sorusu
```
y_true = [1, 1, 1, 1, 0, 0, 0, 0, 0, 0]
y_pred = [1, 1, 0, 1, 1, 0, 0, 0, 1, 0]
```
- TP = 3 (1→1), FN = 1 (1→0), FP = 2 (0→1), TN = 4 (0→0). N = 10
- **Accuracy = 7/10 = 0.700**
- **Precision = 3/5 = 0.600**, **Recall = 3/4 = 0.750**
- **F1 = 2·0.6·0.75/(0.6+0.75) = 0.6667**

Yorum cümlesi (sınavda genelde 1-2 satır istenir): precision < recall olduğu için model yanlış alarm üretmeye meyilli; eşiği yükseltmek precision'ı artırır, recall'ı düşürür.

### B2. Olasılık vektörü + eşik (slayt 4'teki eşik tablosunun devamı)
```
y_true = [1, 1, 0, 0, 1, 0, 0, 1]
p      = [0.90, 0.65, 0.60, 0.20, 0.85, 0.45, 0.30, 0.75]
```
| Eşik | TP | FP | FN | TN | Acc | Prec | Recall | F1 |
|---|---|---|---|---|---|---|---|---|
| 0.50 | 4 | 1 | 0 | 3 | 0.875 | 0.800 | 1.000 | 0.8889 |
| 0.80 | 2 | 0 | 2 | 4 | 0.750 | 1.000 | 0.500 | 0.6667 |

Eşiği 0.5 → 0.8 yapınca **FP sıfırlandı, precision 1.0 oldu; ama iki gerçek pozitif kaçtı, recall yarıya indi**. Bu tablo "eşik seçimi bir tercihtir, bedava iyileşme yok" cevabının kanıtı.

### B3. Çok sınıflı vektör (one-vs-rest)
```
y_true = [0,1,2,2,1,0,2,1,0,2]
y_pred = [0,1,2,1,1,0,2,2,0,2]
```
- **Accuracy = 8/10 = 0.800**
- Sınıf 0: TP=3, FP=0, FN=0 → P=1.00, R=1.00, F1=1.00
- Sınıf 1: TP=2, FP=1, FN=1 → P=0.667, R=0.667, F1=0.667
- Sınıf 2: TP=3, FP=1, FN=1 → P=0.750, R=0.750, F1=0.750
- **Macro-F1 = (1.00+0.667+0.750)/3 = 0.806**

### B4. Regresyon vektörleri
```
y  = [3, 5, 7, 9]
ŷ  = [2.5, 5.5, 7, 9]
```
- MAE = (0.5+0.5+0+0)/4 = **0.250**
- MSE = (0.25+0.25+0+0)/4 = **0.125** → RMSE = **0.3536**
- ȳ = 6 → SS_tot = 9+1+1+9 = 20; SS_res = 0.5 → **R² = 1 − 0.5/20 = 0.975**
- Referans: sabit `ŷ = 10` modeli için SS_res = 49+25+9+1 = 84 → **R² = 1 − 84/20 = −3.2** (R² negatif olabilir; "model ortalamadan bile kötü" demek)

### B5. Metrik tuzakları
- **Sıfıra bölme**: TP+FP = 0 ise precision tanımsız; sınavda "0 kabul et" ya da "tanımsız" yaz, gerekçesini belirt.
- **Pozitif sınıfı ters seçmek** tüm tabloyu değiştirir (aynı tahminler için prec 0.800 → 1.000 olabilir). Varsayımı yaz.
- **Accuracy dengesiz veride yalan söyler**: 100 örnekte 95 negatif varsa "hep negatif" diyen model %95 accuracy alır, recall = 0.
- **F1 harmonik ortalamadır**, aritmetik değil: P=1.0, R=0.5 → F1 = 0.667 (0.75 değil).
- **Precision/Recall'ı karıştırma**: precision "pozitif dediklerimin kaçı doğru", recall "gerçek pozitiflerin kaçını yakaladım".
- ROC/AUC yorumu: 1.0 mükemmel, 0.5 rastgele, <0.5 model ters. Eşikten bağımsızdır.

---

# BÖLÜM 3 — Slayt slayt sınav haritası

Gösterim: **T** = test sorusuna uygun, **K** = klasik/yazılı soruya uygun, **(i)** = işlemli (sayı/matematik), **(s)** = sözel kısa cevap/tablo doldurma.
★ = yüksek olasılık, ○ = mümkün, – = düşük.

## Deste 1 — Introduction to AI (28 slayt)

Genel yargı: bu deste **kavram destesi**. İşlemli (sayısal) klasik soru bu desteden neredeyse çıkmaz; klasik tarafı en fazla "PEAS tablosu doldur" veya "3-4 satır tanımla/karşılaştır" tipinde olur. Asıl yük test tarafında.

| # | Slayt | Test | Klasik | Not |
|---|---|---|---|---|
| 1 | Başlık | – | – | — |
| 2 | Bu haftanın odağı | ○ | – | Sadece yol haritası |
| 3 | AI neyi inceler (görev/ortam/performans) | ★ | ○(s) | "AI sistemini tanımlayan üç şey" kısa cevap olabilir |
| 4 | 4 perspektif (thinking/acting × humanly/rational) | ★ | ○(s) | Eşleştirme; "hangisi Turing'e ait" tuzağı |
| 5 | Temel yetenekler (algı, akıl-plan, öğrenme, dil) | ★ | – | — |
| 6 | 1950 Turing / 1956 Dartmouth | ★ | ○(s) | Tarih-isim eşleştirme kesin aday |
| 7 | 1997 Deep Blue / 2016 AlphaGo / 2020 AlphaFold2 | ★ | ○(s) | "Deep Blue'da merkezi olan yöntem neydi → arama" |
| 8 | Göreve özgü yetenek vs genel zekâ | ★ | ★(s) | Klasik yorum sorusu: "AlphaGo genel zekâ mıdır?" |
| 9 | Akıllı ajan (gözlem→karar→eylem) | ★ | ○(s) | Rasyonel ajan tanımı |
| 10 | **PEAS** — robot denetim örneği | ★ | **★★(s)** | Bu destenin **en yüksek klasik adayı**: yeni senaryo verilip PEAS tablosu doldurtulur |
| 11 | Ortam özellikleri (tam/kısmi gözlem, deterministik/stokastik) | ★ | **★★(s)** | Senaryo verilip "hangi ortam tipi" + gerekçe; tablo doldurma |
| 12 | Kural tabanlı vs öğrenmeye dayalı | ★ | ○(s) | "Hangisi hangi durumda" karşılaştırma |
| 13 | AI / ML / DL ayrımı | **★★** | ★(s) | Testte kesin; klasikte "3 tanım + birer örnek" |
| 14 | 3 öğrenme paradigması | **★★** | ★(s) | Klasik: yeni bir senaryoyu 3 paradigmanın hangisine sokarsın |
| 15 | Denetimli öğrenme (sınıflandırma/regresyon/değerlendirme) | ★ | ○(s) | Sınıflandırma-regresyon ayrımı testte kesin |
| 16 | Denetimsiz öğrenme / kümeleme | ★ | ○(s) | "Küme ≠ gerçek sınıf" yorumu |
| 17 | RL: state, action, reward, policy | ★ | ○(s) | Reward design tuzağı |
| 18 | Sinir ağları, ağırlık, katman, loss | ★ | – | Deste 6-7'de işlenecek; burada tanım düzeyi |
| 19 | Üretken AI / LLM / halüsinasyon | ★ | ○(s) | "Plausible answer can invent claims" |
| 20 | AI geliştirme yaşam döngüsü (4 adım) | ★ | ○(s) | Sıralama sorusu klasik adayı |
| 21 | Genelleme, overfitting/underfitting | **★★** | ★(s) | Eğri/grafik verilip teşhis + iki çözüm istenir |
| 22 | Veri kalitesi, **veri sızıntısı**, distribution shift | **★★** | ★(s) | Klasik: 3 sızıntı tipini örnekle yaz / nasıl engellenir |
| 23 | Mars: AEGIS ile hedef seçimi | ★ | – | "Bu genel zekâ mı, göreve özgü mü" bağlantısı |
| 24 | AlphaFold 2 / CASP14 | ★ | ○(s) | Belirsizlik vurgusu |
| 25 | AI bir sistem bileşeni (gecikme, kaynak, insan denetimi) | ○ | ○(s) | — |
| 26 | Güvenilir AI (NIST 5 başlık) | ★ | ○(s) | Başlıkları say/eşleştir |
| 27 | Hatırlanacak ana fikirler | ★ | – | Slayt özeti = hazır test maddesi |
| 28 | Kaynaklar | – | – | — |

### Deste 1'den kesin çıkacak 6 madde (örnek soru kalıplarıyla)
1. **AI/ML/DL ayrımı** — "Aşağıdakilerden hangisi makine öğrenmesidir ama derin öğrenme değildir?" → *karar ağacı / lineer regresyon* (sinir ağı değil).
2. **Arama tabanlı AI öğrenmesiz olabilir** — "Deep Blue satrançta hangi yaklaşımla kazandı?" → *arama (search)*.
3. **PEAS** — "Bir depo rafındaki hasarlı ürünleri bulan otonom drone için PEAS yazın" → performans (kaçırılan/yanlış alarm/süre), ortam (depo, değişken ışık), aktüatör (hareket, etiketleme), sensör (kamera, mesafe).
4. **Ortam sınıflandırma** — "Aynı drone için ortam: kısmi gözlemlenebilir mi, stokastik mi?" + gerekçe cümlesi.
5. **Overfitting teşhisi** — "Eğitim hatası 0.02, doğrulama hatası 0.45. Teşhis ve iki çözüm?" → *aşırı öğrenme; daha çok/çeşitli veri, regularization, early stopping, model sadeleştirme*.
6. **Veri sızıntısı** — "Ölçekleme istatistikleri tüm veri kümesinden hesaplanırsa ne olur?" → *held-out bilgisi sızar, sonuç iyimser çıkar; önce böl, scaler'ı sadece train'de fit et*.
