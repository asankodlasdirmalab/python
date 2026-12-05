# Material - Şərtlər

> ### [TAPŞIRIQLAR ➔](./tapsiriqlar.md)

## Mövzular

* [1. Şərt nədir?](#1-%C5%9F%C9%99rt-n%C9%99dir)
* [2. if, else və elif](#2-if-else-v%C9%99-elif)
* [3. Indentation: 4 boşluq](#3-indentation-4-bo%C5%9Fluq)
* [4. Müqayisə operatorları](#4-m%C3%BCqayis%C9%99-operatorlar%C4%B1)
* [5. Məntiqi operatorlar](#5-m%C9%99ntiqi-operatorlar)
* [6. Truthy və falsy](#6-truthy-v%C9%99-falsy)
* [7. Ternary: bir sətirdə şərt](#8-ternary-bir-s%C9%99tird%C9%99-%C5%9F%C9%99rt)
* [8. match-case](#9-match-case)
* [9. Nested if və birgə istifadə](#10-nested-if-v%C9%99-birg%C9%99-istifad%C9%99)
* [Ümumi](#13-x%C3%BClas%C9%99)

---

## 1. Şərt nədir?

Proqramlaşdırmada **qərar** vermə, nəyin işləyib işləmədiyi bildirmək anlayışına şərtlər deyilir. Məsələn:

* Yaş 18-dən böyükdürsə, girişə icazə ver.
* Parol düzgündürsə, hesaba daxil ol.
* Balans kifayət deyilsə, əməliyyatı rədd et və s.

**Şərt (condition)** kodun yalnız müəyyən hal doğru olduqda işləməsini təmin edir.

### `if` - əgər

```python
yas = 20

if yas >= 18:
    print("Siz böyüksünüz")
```

Nəticə

```
Siz böyüksünüz
```

`yas = 15` olsaydı terminala heç bir nəticə çıxmayacaqdı çünki 15 18 dən böyük deyil.

Necə işləyir:

1. Python `yas >= 18` ifadəsini hesablayır. Nəticə həmişə `True` və ya `False` olur (boolean)
2. `True`-dursa, if-in içində kod icra olunur
3. `False`-dursa, kod icra olunmur

Yazılışı:

```python
if şərt:
    icra olunacaq kod
```

`if` sətrinin sonunda **iki nöqtə `:`** yazılmalıdır.

## 2. if, else və elif

### `else`: şərt false olanda (doğru olmayanda)

```python
eded = 7

if eded > 2:
    print("Doğru")
else:
    print("Yalnış")
```

`else` də şərt yazılmır, yalnız qoşa nöqtə qoyulur. Və həmişə yuxarıdakı şərtlər doğru olmayanda çalışır (False)

### `elif`: bir neçə hal

İkidən çox seçim olanda `elif` istifadə olunur:

```python
bal = 75

if bal >= 90:
    print("Əla")
elif bal >= 70:
    print("Yaxşı")
elif bal >= 50:
    print("Kafi")
else:
    print("Qeyri-kafi")
```

Nəticə: `Yaxşı`

Python şərtləri **yuxarıdan aşağı** yoxlayır. **İlk doğru olanı** icra edir, qalanlarına baxmır. `bal = 75` olduğu üçün  `75 >= 70` doğru olan çalışır və if hissəsi bitir

|          | Qayda                                                     |
| -------- | --------------------------------------------------------- |
| `if`   | məcburidir, birinci gəlir                               |
| `elif` | istənilən qədər ola bilər, əlavə şərtlər olanda |
| `else` | bir dənə, ən sonda, və yazılmaya bilər              |

### Ardıcıl `if` ilə `if-elif` fərqi

```python
x = 7

# if-elif: yalnız biri işləyir
if x > 5:
    print("A")
elif x > 3:
    print("B")
# Nəticə: A

# ayrı if-lər: hər biri ayrıca yoxlanılır
if x > 5:
    print("A")
if x > 3:
    print("B")
# Nəticə: A və B
```

Əgər halların **yalnız biri** doğru ola bilərsə, `elif` seçin.

### `input()` ilə birlikdə

`input()` string qaytarır. Ədədlə müqayisə üçün `int()` lazımdır:

```python
yas = int(input("Yaşınız: "))

if yas >= 18:
    print("Yetkindir")
else:
    print("Yetkin deyil")
```

## 3. Indentation: 4 boşluq

Python-da blokları mötərizə ilə yox, **sağa çəkilmiş boşluqlarla** göstəririk. Bu, digər dillərdən əsas fərqdir.

```python
if yas >= 18:
    print("Siz yetkinsiniz")   
    print("Giriş icazəlidir")  
print("Proqram bitdi")   
```

**Standart: hər səviyyə üçün 4 boşluq.** VS Code-da `Tab` düyməsi avtomatik 4 boşluq qoyur.

Texniki olaraq Python bir blokun içində eyni miqdarda boşluq olduqda razılaşır, amma 4 boşluq ənənəvidir

### Səhvlər

```python
if yas >= 18:
print("Salam")
# IndentationError: expected an indented block after 'if' statement on line 1
```

```python
if yas >= 18:
    print("A")
      print("B")
# IndentationError: unexpected indent
```

## 4. Müqayisə operatorları

| Operator | Mənası                    | Nümunə   | Nəticə  |
| -------- | --------------------------- | ---------- | --------- |
| `==`   | bərabərdir                | `5 == 5` | `True`  |
| `!=`   | bərabər deyil             | `5 != 3` | `True`  |
| `<`    | kiçikdir                   | `3 < 5`  | `True`  |
| `>`    | böyükdür                 | `3 > 5`  | `False` |
| `<=`   | kiçik və ya bərabərdir  | `5 <= 5` | `True`  |
| `>=`   | böyük və ya bərabərdir | `4 >= 5` | `False` |

```python
a = 10
b = 20

print(a == b)     # False
print(a != b)     # True
print(a < b)      # True
print(a >= b)     # False
```

Nəticə həmişə `bool` tipindədir: `True` və ya `False`.

### Qeyd: `=` ilə `==` fərqi

|        | Nə edir?                                                                    |
| :----: | ---------------------------------------------------------------------------- |
| `=` | **mənisətmə** : sağdakı dəyəri dəyişənə təyin edir        |
| `==` | **müqayisə** : iki dəyərin bərabər olub-olmadığını yoxlayır |

```python
x = 5            # x-ə 5 yazdıq
print(x == 5)    # True, yoxlama

if x = 5:        # SyntaxError, şərtdə müqayisə lazımdır
    pass
```

### Tip önəmlidir

```python
print(5 == 5.0)       # True   (dəyər eynidir)
print("5" == 5)       # False  (mətn ilə ədəd)
print("5" == "5")     # True
```

`input()` ilə alınan dəyər string-dir, ona görə:

```python
eded = input("Ədəd: ")     # "10"
print(eded == 10)          # False!
print(int(eded) == 10)     # True
```

### String müqayisəsi

String-lər simvol kodlarına görə müqayisə olunur, böyük-kiçik hərf fərqlidir:

```python
print("Python" == "python")    # False
print("a" < "b")               # True
print("Z" < "a")               # True   (böyük hərflər kiçiklərdən əvvəl gəlir)
print("10" < "9")              # True   (ədəd yox, simvol-simvol müqayisə: "1" < "9")
```

### Aralıq müqayisəsi

Python-da riyaziyyatdakı kimi yazmaq olar:

```python
x = 7
print(1 < x < 10)       # True  
```

## 5. Məntiqi operatorlar

Bir neçə şərti birləşdirmək üçün.

| Operator | Mənası         | Nə vaxt `True`?            |
| -------- | ---------------- | ----------------------------- |
| `and`  | **və**    | hər ikisi `True` olanda    |
| `or`   | **və ya** | ən azı biri `True` olanda |
| `not`  | **deyil**  | tərsinə çevirir           |

```python
yas = 25
bilet_var = True

if yas >= 18 and bilet_var:
    print("Daxil ola bilərsiniz")
else:
    print("Giriş qadağandır")
```

### Həqiqət cədvəli

|     A     |     B     | `A and B` | `A or B` |
| :-------: | :-------: | :---------: | :--------: |
| `True` | `True` |  `True`  |  `True`  |
| `True` | `False` |  `False`  |  `True`  |
| `False` | `True` |  `False`  |  `True`  |
| `False` | `False` |  `False`  | `False` |

| A         | `not A` |
| --------- | --------- |
| `True`  | `False` |
| `False` | `True`  |

### Nümunələr

```python
gun = "şənbə"

if gun == "şənbə" or gun == "bazar":
    print("İstirahət günüdür")
else:
    print("İş günüdür")
```

```python
yagis_var = False

if not yagis_var:
    print("Çətir lazım deyil")
```

## 6. Truthy və falsy

Python-da şərtdə `True/False` yazmasaq belə, **hər dəyər** doğru və ya yalnış sayıla bilər.

**Falsy dəyərlər:**

| Dəyər   | Nə deməkdir?              |
| --------- | --------------------------- |
| `False` | False                       |
| `0`     | False                       |
| `""`    | False                       |
| `None`  | False                       |
| `[]`    | False (növbəti dərsdə) |

**Bunların xaricində hər şey truthy-dir (Yəni doğrudur).**

`bool()` funksiyası ilə yoxlamaq olar:

```python
print(bool(0))          # False
print(bool(1))          # True
print(bool(-5))         # True
print(bool(""))         # False
print(bool("salam"))    # True
print(bool(None))       # False
```

### Qeyd: Bunlar çaşdıran məqamlardır

```python
print(bool("0"))        # True   (boş deyil, mətn var)
print(bool("False"))    # True   (boş deyil)
print(bool(" "))        # True   (boşluq da simvoldur)
```

### Praktik istifadə

```python
ad = input("Adınız: ")

if ad:                       # ad boş deyilsə
    print(f"Salam, {ad}!")
else:
    print("Heç nə yazmadınız")
```

`None`, `0`, `False`, `""` hamısı falsy-dir, amma  **eyni deyil** :

```python
print(None == False)    # False
print(None is None)     # True
print(0 == False)       # True   (0 və False dəyər baxımından bərabərdir)
print(bool(None))       # False
```

## 7. Ternary: bir sətirdə şərt

Sadə `if-else` bir sətirdə yazıla bilər:

```python
yas = 20

# bir setrde
status = "yetkin" if yas >= 18 else "uşaq"

print(status)  # yetkin
```

Yazılışı:

```python
dəyər1 if şərt else dəyər2
```

Başqa nümunələr:

```python
a = 10
b = 25

boyuk = a if a > b else b
print(f"Böyük ədəd: {boyuk}")        # Böyük ədəd: 25

print("Cüt" if a % 2 == 0 else "Tək")      # Cüt
```

**Qayda:** ternary yalnız sadə iki hal üçündür. Mürəkkəb hallarda adi `if-elif-else` yazın.

## 8. match-case

If-else üçün alternativdir ancaq operatorlar tətbiq etmək olmur.

Bir dəyişəni **bir neçə dəqiq dəyərlə** müqayisə edəndə `match-case` ilə yazıla bilər

```python
gun_nomresi = 3

match gun_nomresi:
    case 1:
        print("Bazar ertəsi")
    case 2:
        print("Çərşənbə axşamı")
    case 3:
        print("Çərşənbə")
    case _:
        print("Yanlış nömrə")
```

Nəticə: `Çərşənbə`

* `match dəyişən:` baxılacaq dəyəri göstərir.
* `case dəyər:` müqayisə olunan hallardır.
* **`case _:`** "digər bütün hallar" deməkdir, `else`-in qarşılığıdır. Ən sonda yazılır.
* İlk uyğun gələn `case` icra olunur, qalanlarına baxılmır. `break` yazmaq lazım deyil.

### Bir neçə dəyər: `|`

```python
ay = 12

match ay:
    case 12 | 1 | 2:
        print("Qış")
    case 3 | 4 | 5:
        print("Yaz")
    case 6 | 7 | 8:
        print("Yay")
    case 9 | 10 | 11:
        print("Payız")
    case _:
        print("Yanlış ay nömrəsi")
```

`|` "və ya" mənasındadır.

### String ilə

```python
emel = input("Əməliyyat (+, -, *, /): ")
a = 10
b = 4

match emel:
    case "+":
        print(a + b)
    case "-":
        print(a - b)
    case "*":
        print(a * b)
    case "/":
        print(a / b)
    case _:
        print("Yanlış əməliyyat")
```

### Nə vaxt hansı?

|                                                        | `if-else` | `match-case` |
| ------------------------------------------------------ | ----------- | -------------- |
| Aralıq (`>= 90`,`< 50`)                           | ✅          | ❌             |
| Mürəkkəb şərtlər (`and`,`or`)                | ✅          | ❌             |
| Bir dəyəri dəqiq dəyərlərlə müqayisə edəndə | ✅          | ✅             |

## 9. Nested if və birgə istifadə

### Nested (iç-içə) if

Bir şərtin içində başqa şərt yoxlanıla bilər:

```python
yas = int(input("Yaş: "))
bilet = input("Biletiniz var? (bəli/xeyr): ").strip().lower()

if yas >= 18:
    if bilet == "bəli":
        print("Daxil ola bilərsiniz")
    else:
        print("Bilet lazımdır")
else:
    print("18 yaşdan kiçiklər daxil ola bilməz")
```

Eyni məntiq `and` ilədə yazıla bilər:

```python
if yas >= 18 and bilet == "bəli":
    print("Daxil ola bilərsiniz")
elif yas >= 18:
    print("Bilet lazımdır")
else:
    print("18 yaşdan kiçiklər daxil ola bilməz")
```

### Nümunə: sadə e-poçt

```python
email = input("E-poçt: ").strip().lower()

if "@" not in email:
    print("@ simvolu yoxdur")
elif email.startswith("@"):
    print("@ ilk simvol ola bilməz")
elif email.endswith(".com") or email.endswith(".az"):
    print("E-poçt düzgündür")
else:
    print("Sonluq .com və ya .az olmalıdır")
```

## Ümumi

* **Şərt** : kodun yalnız müəyyən hal doğru olduqda işləməsi. Nəticə `bool` tipidir (`True` / `False`).
* **`if / elif / else`** : yuxarıdan aşağı yoxlanılır, **ilk doğru olan** icra olunur. `elif` çox ola bilər, `else` ən çox bir dənə və sonda.
* **Indentation** : blok **4 boşluq** sağa çəkilir. `if` sətri `:` ilə bitir.
* **Müqayisə** : `==`, `!=`, `<`, `>`, `<=`, `>=`. `=` təyinatdır, `==` müqayisədir. `1 < x < 10` yazmaq olar.
* **Məntiqi operatorlar** : `and`, `or`, `not`. Sıra: `not` → `and` → `or`. Əmin deyilsinizsə mötərizə qoyun.
* **Falsy** : `False`, `None`, `0`, `0.0`, `""`, `[]`. Qalan hər şey truthy-dir (`"0"` və `"False"` də).
* **`and` / `or`** dəyərin özünü qaytara bilər (`0 or "salam"` → `"salam"`).
* **`==` və `is`** : `==` dəyərə, `is` eyni obyektə baxır. `None` üçün `is None` yazılır.
* **Ternary** : `dəyər1 if şərt else dəyər2`. Yalnız sadə iki hal üçün.
* **`match-case`** : dəqiq dəyərlərlə müqayisə, `|` ilə bir neçə dəyər, `case _` "digər hallar". Python 3.10+.
* **Nested if** : 2-3 səviyyədən çox getməyin, `and` və `elif` ilə sadələşdirin.
