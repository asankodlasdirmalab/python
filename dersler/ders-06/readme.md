# Material - Dövrlər

> ### [TAPŞIRIQLAR ➔](./tapsiriqlar.md)

## Mövzular

* [1. Dövr nədir?](#1-d%C3%B6vr-n%C9%99dir)
* [2. for dövrü](#2-for-d%C3%B6vr%C3%BC)
* [3. range()](#3-range)
* [4. enumerate()](#4-enumerate)
* [5. break və continue](#5-break-v%C9%99-continue)
* [6. while dövrü](#6-while-d%C3%B6vr%C3%BC)
* [7. input() ilə yoxlama dövrü](#7-input-il%C9%99-yoxlama-d%C3%B6vr%C3%BC)
* [8. import random](#8-import-random)
* [9. while else](#9-while-else)
* [Xülasə](#12-x%C3%BClas%C9%99)

---

## 1. Dövr nədir?

Tutaq ki, ekrana 5 dəfə `"Salam"` yazmaq lazımdır. Bunu belə yaza bilərik:

```python
print("Salam")
print("Salam")
print("Salam")
print("Salam")
print("Salam")
```

Bəs 1000 dəfə lazım olsa? Hər dəfə kodu kopyalamaq doğru yol deyil. Buna görə proqramlaşdırmada **Dövr (loop)** anlayışı və kodumuzu dəfələrlə təkrar çalışdırır

Python-da iki əsas dövr var:

| Dövr     | Nə vaxt işlədilir?                                                       |
| --------- | --------------------------------------------------------------------------- |
| `for`   | saylı şəkildə dövr edir (list, string, say-lara əsasən)             |
| `while` | nə qədər təkrar olacağı bəlli deyil, şərt doğru olduqca işləyir |

---

## 2. for dövrü

### List üzərində

```python
seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki", "Lənkəran"]

for s in seherler:
    print(s)
```

Nəticə:

```
Bakı
Gəncə
Sumqayıt
Şəki
Lənkəran
```

Burada `seherler`-in hər elementini  `s` dəyişəninə mənimsət və daha sonra biz onu istədiyimiz kimi istifadə edə bilirik

Dövr hər dəfə növbəti elementi götürüb `s` dəyişəninə təyin edin:

| Addım | `seher`       |
| ------ | --------------- |
| 1-ci   | `"Bakı"`     |
| 2-ci   | `"Gəncə"`   |
| 3-cü  | `"Sumqayıt"` |
| və s. |                 |

`for ...:` sətrindən sonra qoşa nöqtə (`:`) qoyulur və dövrün içindəki kod **4 boşluqla sağa çəkilir (tab)**

```python
for seher in seherler:
    print(seher)          # dövrün içində, dövr təkrarlandıqca işləyir
print("Bitdi")            # dövrün xaricində, bir dəfə işləyir
```

### Dəyişən adı

Dövrdə ki dəyişən adı istənilən ad ola bilər və çox vaxt siyahının baş hərfinə yada tək sözünə əsaslanır

```python
for ad in adlar:

for ball in ballar:

for e in ededler:
```

### String üzərində

String də hərflərdən ibarət ardıcıllıqdır (indeksləri var), ona görə `for` tətbiq oluna bilir

```python
for herf in "Python":
    print(herf)
```

Nəticə:

```
P
y
t
h
o
n
```

### Sayğac və cəm yığmaq

Dövrün ən çox istifadə olunan işi ümumi nəticələr çıxartmaqdır:

```python
ballar = [85, 92, 70, 66, 100]

cem = 0
for ball in ballar:
    cem += ball

print(cem)                       # 413
print(cem / len(ballar))         # 82.6
```

Burada `cem = 0` dövrdən **əvvəl** yazılır. Dövrün içində yazsaq hər dəfə sıfırlanar.

Say tapmaq:

```python
soz = "savalan"
say = 0
for herf in soz:
    if herf == "a":
        say += 1
print(say)    # 3
```

---

## 3. range()

Siyahımız yoxdursa, və sadəcə müəyyən sayda dövr etmək istəyiriksə `range()` dən istifadə etmək olar.

### `range(stop)`

```python
for i in range(5):
    print(i)
```

Nəticə: `0 1 2 3 4`

Qeyd:  burada verdiyimiz 5 rəqəmi dayanma nöqtəsidir yəni 5 heç vaxt dövrə daxil olmayacaq ancaq 4 görünəcək

### `range(start, stop)`

```python
for i in range(1, 6):
    print(i)
```

Nəticə: `1 2 3 4 5`

`1`-dən `10`-a qədər (10 daxil) yazmaq üçün `range(1, 11)` yazılır.

### `range(start, stop, step)`

`step` ədədlərin arasındakı addımdır.

```python
for i in range(2, 11, 2):
    print(i)
```

Nəticə: `2 4 6 8 10`

### Geri sayım

Mənfi `step` verilsə ədədlər azalır. Bu halda `start` `stop`-dan böyük olmalıdır.

```python
for i in range(10, 0, -1):
    print(i)
print("Geri sayım bitdi!")
```

Nəticə: `10 9 8 7 6 5 4 3 2 1`, sonra mesaj. Burada da `0` daxil deyil.

### Cədvəl

| Yazılış           | Nəticə       |
| -------------------- | -------------- |
| `range(5)`         | 0, 1, 2, 3, 4  |
| `range(1, 6)`      | 1, 2, 3, 4, 5  |
| `range(0, 10, 2)`  | 0, 2, 4, 6, 8  |
| `range(10, 0, -2)` | 10, 8, 6, 4, 2 |

### Vurma cədvəli nümunəsi

```python
eded = 5
for i in range(1, 11):
    print(f"{eded} x {i} = {eded * i}")
```

Nəticə:

```
5 x 1 = 5
5 x 2 = 10
5 x 3 = 15
və s.
```

### range(len(...)): indekslə dövr

```python
seherler = ["Bakı", "Gəncə", "Şəki"]
for i in range(len(seherler)):
    print(i, seherler[i])
```

Nəticə:

```
0 Bakı
1 Gəncə
2 Şəki
```

Bu işləyir, amma Python-da bunun üçün daha rahat yol var: `enumerate()`.

---

## 4. enumerate()

Həm  **indeksi**, həm **dəyəri** eyni vaxtda verir. Çünki normalda adi dövr bizə elementin indeksini qaytarmır

```python
filmler = ["Inception", "Matrix", "Gladiator"]

for i, film in enumerate(filmler):
    print(i, film)
```

Nəticə:

```
0 Inception
1 Matrix
2 Gladiator
```

siyahını `0`-dan yox, `1`-dən də nömrləyə bilərik. Bunun üçün `start=1` yazılır:

```python
for nomre, film in enumerate(filmler, start=1):
    print(f"{nomre}. {film}")
```

Nəticə:

```
1. Inception
2. Matrix
3. Gladiator
```

### Nə vaxt hansını seçək?

| Vəziyyət                            | Seçim                        |
| ------------------------------------- | ----------------------------- |
| Yalnız elementlər lazımdır        | `for x in a:`               |
| Element və indeks lazımdır         | `for i, x in enumerate(a):` |
| Sadəcə müəyyən sayda dövr etsin | `for i in range(10):`       |

---

## 5. break və continue

Bəzən dövrü bitmədən dayandırmaq yaxud üstündən keçmək lazım olur.

### break: dövrü tamamilə dayandırır

```python
temperaturlar = [12, 18, 7, -3, 15, 20]

for t in temperaturlar:
    if t < 0:
        print("Mənfi temperatur tapıldı:", t)
        break
    print(t)
```

Nəticə:

```
12
18
7
Mənfi temperatur tapıldı: -3
```

`-3`-ə çatanda dövr dayandı, `15` və `20` heç yoxlanmadı.

### continue: bu addımı keç, növbəti ilə davam et

```python
ededler = [3, 8, 15, 22, 7, 10]

for e in ededler:
    if e % 2 != 0:
        continue
    print(e)
```

Nəticə: `8 22 10`

Tək ədəd gələndə `continue` işləyir, `print` çalışmır və dövr növbəti elementə keçir.

### Fərq

|              | Nə edir?                                                               |
| ------------ | ----------------------------------------------------------------------- |
| `break`    | dövrü bitirir, dövrdən çıxır                                     |
| `continue` | yalnız cari addımın üstündən keçir, amma ümumi dövr davam edir |

---

## 6. while dövrü

`while` şərt sonsuz dövr yaratmaq yaxud prosesin nə vaxt bitəcəyini bilməyəndə lazım olur

```python
i = 1
while i <= 5:
    print(i)
    i += 1
```

Nəticə: `1 2 3 4 5`

Dövr belə işləyir:

1. Şərtə bax (`i <= 5`).
2. `True`-dursa, blokun içini icra et.
3. Yenidən 1-ci addıma qayıt.
4. `False` olanda dövr bitir.

### Sayğac

`i` burada  **sayğacdır**: hər addımda dəyişir və dövrün nə vaxt bitəcəyini müəyyən edir:

```python
i = 1              # 1) başlanğıc
while i <= 5:      # 2) şərt
    print(i)
    i += 1         # 3) dəyişiklik
```

`i += 1` yazılışı `i = i + 1` ilə eynidir. Azaltmaq üçün `i -= 1`

```python
i = 20
while i >= 0:
    print(i)
    i -= 5
```

Nəticə: `20 15 10 5 0`

### Sonsuz dövr

Sayğacı dəyişməyi unutsaq şərt heç vaxt `False` olmur və dövr sonsuza qədər işləyir:

```python
i = 1
while i <= 5:
    print(i)
    # 1 1 1 1 1 ... sonsuz
```

Belə olsa terminalda `Ctrl + C` basıb dayandırın.

**Sonsuz dövr olmaması üçün:**

1. Sayğacın artıb artmatığına baxın
2. Şərtə fikir verin. Məsələn `i <= 5` şərtində `i -= 1` yazsaq, `i` heç vaxt 5-i keçməz ona görə həmişə `True` olur

### while True və break

Bəzən dövrü "sonsuz" yazıb içindən `break` ilə çıxırıq. Bu, nə qədər təkrar olacağını əvvəlcədən bilmədiyimiz hallarda istifadə olunur:

```python
while True:
    cavab = input("Çıxmaq üçün 'cix' yazın: ")
    if cavab == "cix":
        break
    print("Davam edirik...")
```

---

## 7. input() ilə yoxlama dövrü

while içərisində terminalda input() ilə dəyər alıb onu düzgün cavab alana qədər çalışdıra bilərik

### Parol yoxlaması

```python
parol = input("Parol: ")

while parol != "python123":
    print("Yenidən cəhd edin!")
    parol = input("Parol: ")

print("Giriş uğurludur")
```

Eyni şeyi `while True` ilə də yaza bilərik:

```python
while True:
    parol = input("Parol: ")
    if parol == "python123":
        print("Giriş uğurludur")
        break
    print("Yenidən cəhd edin!")
```

## 8. import random

**`import`** proqramımıza yeni kitabxana əlavə etmək üçün istifadə olunur və həmişə səhifənin baş tərəfində yazılır

`random` kitabxanası təsadüfi ədəd və seçim üçün istifadə olunur

```python
import random

print(random.randint(1, 6))   # 1 ilə 6 arasında (hər ikisi daxil) təsadüfi tam ədəd
```



Listdən təsadüfi element seçmək üçün `random.choice()`:

```python
import random

seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki", "Lənkəran"]

secilen = random.choice(seherler)

print(f" {secilen} şəhəri")
```

**Qeyd:** `import random` kodun yuxarısında, bir dəfə yazılır

---

## 9. while else

Python-da dövrün `else` hissəsi də ola bilər. `else` bloku dövr şərti `False` olanda işləyir. Dövr `break` ilə dayandırılıbsa `else`  **işləmir** .

```python
i = 1
while i <= 3:
    print(i)
    i += 1
else:
    print("Dövr normal bitdi")
```

Nəticə: `1 2 3`, sonra `Dövr normal bitdi`.

`break` ilə:

```python
i = 1
while i <= 5:
    if i == 3:
        print("Dayandırıldı")
        break
    print(i)
    i += 1
else:
    print("Dövr normal bitdi")   # işləmir
```

Nəticə: `1 2 Dayandırıldı`

## Ümumi

* **`for`** : ardıcıllığın (list, string, range) hər elementi üçün işləyir.
* **`range(start, stop, step)`** : `start` daxil, `stop` daxil deyil, `step` addımdır.
* **`enumerate(a, start=1)`** : indeks və dəyəri birlikdə verir.
* **`break`** : dövrü bitirir.  **`continue`** : cari addımı keçir.
* **`while`** : şərt `True` olduqca işləyir. Sayğacı dəyişməyi unutmayın.
* **Yoxlama dövrü** : düzgün dəyər girilənə qədər `while` ilə təkrar soruşulur.
* **`import random`** : `randint()` təsadüfi ədəd, `choice()` təsadüfi element.
* **`while else`** : `else` yalnız `break` olmadan bitəndə işləyir.
