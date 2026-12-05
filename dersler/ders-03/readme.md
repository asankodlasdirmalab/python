# Material - String-lərlə işləmək

> ### [TAPŞIRIQLAR ➔](./tapsiriqlar.md)

### Mövzular

* [**1. String nədir?**](#1-string-nədir)
* [**2. Birləşdirmə (concatenation) `+`**](#2-birləşdirmə-concatenation-)
* [**3. Formatlama**](#3-formatlama)
* [**4. `str()` ilə çevirmə**](#4-str-ilə-çevirmə)
* [**5. Escape simvolları**](#5-escape-simvolları)
* [**6. Çoxsətirli yazı**](#6-çoxsətirli-yazı)
* [**7. String metodları**](#7-string-metodları)
* [**8. İndekslər, slicing və `len()`**](#8-i̇ndekslər-slicing-və-len)
* [**Ümumi Xülasə**](#ümumi)

### 1. String nədir?

**String (`str`)** mətn tipidir. Dırnaq içində yazılır, tək (`'...'`) və ya cüt (`"..."`) dırnaq ola bilir:

```python
ad = "Elnur"
seher = 'Bakı'
bos = ""

print(ad)                 # Elnur
print(type(seher))        # <class 'str'>
```

Başlayan və bitən dırnaq eyni olmalıdır. Mətnin içində dırnaq lazımdırsa, əks növ dırnaqla əhatə edə bilərik:

```python
print("Mən 'Python' öyrənirəm")      # Mən 'Python' öyrənirəm
print('O dedi: "Salam"')             # O dedi: "Salam"
```

Qeyd: `input()` həmişə string qaytarır. Əgər lazımdırsa biz onu digər tiplərə çeviririk

## 2. Birləşdirmə (concatenation) +

`+` operatoru string-ləri  **birləşdirir** :

```python
ad = "Elnur"
soyad = "Əliyev"

print(ad + soyad)                 # ElnurƏliyev
print(ad + " " + soyad)           # Elnur Əliyev
```

Boşluq avtomatik qoyulmur, onu özümüz əlavə etməliyik (`" "`).

`*` operatoru string-i  **təkrarlayır** :

```python
print("ha" * 3)        # hahaha
print("-" * 20)        # --------------------
```

### ⚠️ String + ədəd = xəta

```python
yas = 20
print("Yaşım: " + yas)
# TypeError: can only concatenate str (not "int") to str
```

`+` yazanda qarışıq tiplərdə Python nə edəcəyini bilmir. Ona görə error verir. Həlli: `str()` ya da f-string

```python
print("5" + "3")      # 53   (birləşmə)
print(5 + 3)          # 8    (toplama)
print("5" * 3)        # 555
print("5" + 3)        # TypeError
```

### `print()` ilə vergül fərqi

```python
print("Yaşım:", 20)       # Yaşım: 20   (vergül: boşluq avtomatik, tip fərqi yoxdur)
print("Yaşım: " + "20")   # Yaşım: 20   (+ yalnız string-lərlə)
```

### `+=` string-də

```python
mesaj = "Salam"
mesaj += " dünya"
mesaj += "!"
print(mesaj)              # Salam dünya!
```

## 3. Formatlama

Mətnin içinə dəyişən yerləşdirməyin ən rahat yolu  **f-string** -dir. `+` ilə birləşdirmədən daha oxunaqlıdır, bəzi problemləri avtomatik həll edir.

### f-string

Dırnağın qarşısına `f` yazılır, dəyişənlər `{ }` içinə qoyulur:

```python
ad = "Aysel"
yas = 20

print(f"Mənim adım {ad}, yaşım {yas}-dir")
# Mənim adım Aysel, yaşım 20-dir
```

Müqayisə:

```python
# + ilə (çətin və səhvə meyilli)
print("Mənim adım " + ad + ", yaşım " + str(yas) + "-dir")

# f-string ilə (rahat)
print(f"Mənim adım {ad}, yaşım {yas}-dir")
```

`{ }` içində **ifadələr** də yazmaq olar:

```python
a = 10
b = 3

print(f"{a} + {b} = {a + b}")           # 10 + 3 = 13
print(f"Böyük ad: {ad.upper()}")        # Böyük ad: AYSEL
print(f"Uzunluq: {len(ad)}")            # Uzunluq: 5
```

Fiqurlu mötərizənin özünü yazmaq üçün iki dəfə yazılır:

```python
print(f"{{salam}}")     # {salam}
```

### Rəqəm formatı: `{x:.2f}`

`:` işarəsindən sonra format qaydası yazılır:

```python
x = 3.14159

print(f"{x:.2f}")     # 3.14      2 onluq işarə
print(f"{x:.0f}")     # 3         onluq işarəsiz
print(f"{x:.4f}")     # 3.1416
```

`.2f` oxunuşu: "float, nöqtədən sonra 2 rəqəm".

| Format       | Nümunə (`x`) | Nəticə                                |
| ------------ | ---------------- | --------------------------------------- |
| `{x:.2f}`  | `3.14159`      | `3.14`                                |
| `{x:.2f}`  | `2.5`          | `2.50`(sondakı sıfır saxlanılır) |
| `{x:,}`    | `1234567`      | `1,234,567`(minlik ayırıcı)        |
| `{x:,.2f}` | `1234567.891`  | `1,234,567.89`                        |
| `{x:05d}`  | `42`           | `00042`(5 simvol, sıfırla doldurur) |
| `{x:.1%}`  | `0.256`        | `25.6%`(faiz)                         |

 `round()` ilə fərqi: `round(2.5, 2)` `2.5` qaytarır, `f"{2.5:.2f}"` isə `2.50` göstərir. Pul, qiymət kimi hallarda `.2f` daha uyğundur.

### `.format()` metodu

f-string-dən əvvəl istifadə olunan köhnə üsuldur. Kod oxuyanda rast gələcəksiniz:

```python
print("Mənim adım {}, yaşım {}".format("Aysel", 20))

print("{0} {1} {0}".format("a", "b"))                # a b a

print("{ad} {yas}".format(ad="Elnur", yas=20))       # Elnur 20
```

`{}` yerlərinə `.format()`-un içindəki dəyərlər sıra ilə yazılır.

## 4. `str()` ilə çevirmə

`str()` də hər şeyi mətnə çevirir:

```python
print(str(100))         # "100"
print(str(3.14))        # "3.14"
print(str(True))        # "True"

yas = 20
print("Yaşım: " + str(yas))      # Yaşım: 20
```

Çevirmədən sonra ədəd ilə riyazi əməliyyat aparmaq olmur:

```python
a = str(25)
print(a + a)            # 2525   (toplama yox, birləşmə)
print(a * 2)            # 2525
print(type(a))          # <class 'str'>
```

## 5. Escape simvolları

String-də bəzi simvolların xüsusi anlamı var:

| Kod    | Nə edir?           |
| ------ | ------------------- |
| `\n` | yeni sətir         |
| `\t` | tab (boşluq)       |
| `\\` | tərs xəttin özü |
| `\"` | cüt dırnaq        |
| `\'` | tək dırnaq        |

```python
print("Salam\nDünya")
```

```
Salam
Dünya
```

```python
print("Ad:\tElnur")
print("Yaş:\t20")
```

```
Ad:     Elnur
Yaş:    20
```

```python
print("Fayl: C:\\Users\\Elnur")      # Fayl: C:\Users\Elnur
print("O dedi: \"Salam\"")           # O dedi: "Salam"
print('Bu \'Python\' dərsidir')      # Bu 'Python' dərsidir
```

### Raw string

Dırnağın qarşısına `r` yazsaq, `\` xüsusi məna daşımır, olduğu kimi qalır:

```python
print("C:\new\test")
# C:
# ew      (\n yeni sətir oldu)
# est     (\t tab oldu) ← qarışıqlıq

print(r"C:\new\test")
# C:\new\test    ✅
```

## 6. Çoxsətirli yazı

Üç dırnaqla (`"""..."""` və ya `'''...'''`) yazılan mətn **bir neçə sətirdən** ibarət ola bilər:

```python
mesaj = """Salam!
Mən Python öyrənirəm.
Bu çox maraqlıdır."""

print(mesaj)
```

```
Salam!
Mən Python öyrənirəm.
Bu çox maraqlıdır.
```

`'''...'''` də eyni işi görür:

```python
sher = '''Bir sətir
İki sətir'''
```

f-string ilə də işləmək olur:

```python
ad = "Elnur"
print(f"""Salam, {ad}!
Xoş gəldiniz.""")
```

## 7. String metodları

### `.upper()` və `.lower()`

```python
print("python".upper())     # PYTHON
print("PYTHON".lower())     # python
```

### Qeyd: string-lər dəyişməzdir (immutable)

Metodlar orijinal string-i dəyişmir,  **yeni string qaytarır** :

```python
s = "salam"
s.upper()
print(s)             # salam   ← dəyişmədi

s = s.upper()        # nəticəni yenidən yazmaq lazımdır
print(s)             # SALAM
```

### `.title()` və `.capitalize()`

```python
print("salam dünya".title())         # Salam Dünya     hər sözün ilk hərfi böyük

print("salam dünya".capitalize())    # Salam dünya     yalnız cümlənin ilk hərfi

print("pYTHON sevirəm".capitalize()) # Python sevirəm  (qalanı kiçik olur)
```

### Azərbaycan hərfləri: `i` / `İ` və `ı` / `I`

Python `i`-ni böyüdəndə `I`, `I`-ni kiçildəndə `i` edir (ingilis qaydası). Azərbaycan dilində isə `i ↔ İ`, `ı ↔ I`:

```python
print("istanbul".upper())     # ISTANBUL   (İSTANBUL olmalı idi)
```

`ə`, `ö`, `ü`, `ş`, `ç`, `ğ` düzgün işləyir. Yalnız `i/ı` problemi var. Bunu bilmək kifayətdir.

### `.strip()`: kənar boşluqları silir

```python
s = "   salam   "
print(s.strip())          # "salam"
print(s.lstrip())         # "salam   "   yalnız soldan
print(s.rstrip())         # "   salam"   yalnız sağdan
```

Yalnız **kənarlardakı** boşluqları silir, ortadakıları yox: `"a  b".strip()` → `"a  b"`.

İçərisinə simvol versək, onlarıda silə bilir: `"___salam___".strip("_")` → `"salam"`.

### `.replace()`

```python
cumle = "Mən Java öyrənirəm"
print(cumle.replace("Java", "Python"))     # Mən Python öyrənirəm
print("a-b-c".replace("-", " "))           # a b c
print("a b c".replace(" ", ""))            # abc   (boşluqları silmək)
```

Hamısını əvəz edir. Üçüncü parametr neçə dəfə əvəz ediləcəyini məhdudlaşdırır:

```python
print("a a a a".replace("a", "b", 2))      # b b a a
```

Zəncirləmək:

```python
s = "Men Bakida yasayiram"
print(s.replace("Men", "Mən").replace("Bakida", "Bakıda"))
```

### `.count()`

Alt-sətirin neçə dəfə keçdiyini verir:

```python
print("banana".count("a"))         # 3

print("banana".count("an"))        # 2

print("banana".count("x"))         # 0

print("a b a b a".count(" "))      # 4   
```

### `.startswith()` və `.endswith()`

`True` / `False` qaytarır:

```python
fayl = "hesabat.pdf"

print(fayl.startswith("hes"))     # True
print(fayl.endswith(".pdf"))      # True
print(fayl.endswith(".docx"))     # False
```

Bir neçə variantı yoxlamaq üçün tuple verilir:

```python
email = "user@mail.az"
print(email.endswith((".com", ".az")))    # True
```

### Metodları zəncirləmək

Hər metod yeni string qaytardığı üçün ardıcıl yazmaq olur, soldan sağa icra olunur:

```python
s = "  eLNUR   əLİYEV  "
print(s.strip().title())      # Elnur   Əliyev
```

## 8. İndekslər, slicing və `len()`

### İndekslər

String-də hər simvolun yeri var,  **indekslər `0`-dan başlayır** . Boşluq da simvoldur.

| Simvol  | `P` | `y` | `t` | `h` | `o` | `n` |
| ------- | ----- | ----- | ----- | ----- | ----- | ----- |
| İndeks | 0     | 1     | 2     | 3     | 4     | 5     |

```python
s = "Python"

print(s[0])      # P   (ilk)

print(s[2])      # t

print(s[-1])     # n   (son)

print(s[-2])     # o   (sondan ikinci)
```

Mövcud olmayan indeks xəta verir:

```python
print(s[10])
# IndexError: string index out of range
```

### `len()`: uzunluq

```python
print(len("Python"))       # 6

print(len("Salam dünya"))  # 11   (boşluq da sayılır)

print(len(""))             # 0
```

### `.find()`

Alt-sətirin **ilk** tapıldığı indeksi qaytarır. Tapmasa `-1` qaytarır:

```python
s = "Azərbaycan"

print(s.find("r"))        # 3

print(s.find("bay"))      # 4

print(s.find("x"))        # -1   (tapılmadı)
```

### Slicing: Stringləri parçalamaq üçün istifadə olunur

```python
s = "Programming"

print(s[0:4])      # Prog  

print(s[:4])       # Prog  

print(s[4:])       # ramming  
 
print(s[3:7])      # gram

print(s[-3:])      # ing   

print(s[:-3])      # Programm  

print(s[::2])      # Pormig  

print(s[::-1])     # gnimmargorP 
```

### Nümunə

```python
email = "user@example.com"

a = email.find("@")
istifadeci = email[:a]
domen = email[a + 1:]

print(istifadeci)   # user
print(domen)        # example.com
```

## Nümunə

```python
mehsul = "noutbuk"
qiymet = 1250.5
say = 3
cemi = qiymet * say

print(f"""
===== QƏBZ =====
Məhsul : {mehsul.upper()}
Qiymət : {qiymet:,.2f} AZN
Say    : {say}
Cəmi   : {cemi:,.2f} AZN
================""")
```

Nəticə:

```

===== QƏBZ =====
Məhsul : NOUTBUK
Qiymət : 1,250.50 AZN
Say    : 3
Cəmi   : 3,751.50 AZN
================
```

## Ümumi

* **String** : dırnaq içində mətn. `+` birləşdirir, `*` təkrarlayır. String + ədəd `TypeError` verir.
* **f-string** : `f"Ad: {ad}"`. `{ }` içində dəyişən və ifadə yazmaq olar. Ən rahat üsuldur.
* **Rəqəm formatı** : `{x:.2f}` 2 onluq, `{x:,}` minlik ayırıcı, `{x:>8}` hizalama.
* **`.format()`** : köhnə üsul, `"{} {}".format(a, b)`. Tanımaq lazımdır, f-string seçin.
* **`str()`** : hər şeyi mətnə çevirir.
* **Escape** : `\n` yeni sətir, `\t` tab, `\\` tərs xətt, `\"` dırnaq. `r"..."` raw string.
* **Çoxsətirli** : `"""..."""` və ya `'''...'''`. Sətir keçidləri mətnin bir hissəsidir.
* **Metodlar** : `.upper()`, `.lower()`, `.title()`, `.capitalize()`, `.strip()`, `.replace()`, `.find()`, `.count()`, `.startswith()`, `.endswith()`. Hamısı **yeni string** qaytarır, orijinal dəyişmir.
* **İndeks** : `0`-dan başlayır, `-1` sonuncudur, mövcud olmayan indeks `IndexError`.
* **Slicing** : `[start:stop:step]`, `stop` daxil deyil, sərhəddən çıxsa xəta vermir.
* **`len()`** : simvol sayı (boşluq və `\n` da sayılır).
