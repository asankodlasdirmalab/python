# Material - Tuple, Set və Dictionary

> ### [TAPŞIRIQLAR ➔](./tapsiriqlar.md)

## Mövzular

* [1. Giriş: üç yeni tip](#1-giri%C5%9F-%C3%BC%C3%A7-yeni-tip)
* [2. Tuple](#2-tuple)
* [3. Unpacking](#3-unpacking)
* [4. Mutable və immutable](#4-mutable-v%C9%99-immutable)
* [5. Set](#5-set)
* [6. Set əməliyyatları](#6-set-%C9%99m%C9%99liyyatlar%C4%B1)
* [7. Dictionary](#8-dictionary)
* [8. get() ilə təhlükəsiz giriş](#9-get-il%C9%99-t%C9%99hl%C3%BCk%C9%99siz-giri%C5%9F)
* [9. keys(), values(), items() ilə dövr](#10-keys-values-items-il%C9%99-d%C3%B6vr)
* [10. JSON-a oxşarlıq](#12-json-a-ox%C5%9Farl%C4%B1q)
* [11. List, tuple, set və dictionary müqayisəsi](#7-list-tuple-set-v%C9%99-dictionary-m%C3%BCqayis%C9%99si)
* [Ümumi ](#15-x%C3%BClas%C9%99)

---

## 1. Giriş: üç yeni tip

Əvvəlki dərsdə list-i öyrəndik. Python daha 3-dənə əlavə məlumat qrupu tipi var və hamısı biri birindən fərqlənir:

| Tip        | Yazılışı        | Qısa xarakteristika                                                    |
| ---------- | ------------------- | ----------------------------------------------------------------------- |
| Tuple      | `(1, 2, 3)`       | list kimidir, amma dəyişdirilə bilməz                               |
| Set        | `{1, 2, 3}`       | unikal elementlər üçün istifadə olunur                             |
| Dictionary | `{"ad": "Elnur"}` | açar → dəyər (key: value), rəqəm indekslər sözlə əvəz olunur |

---

## 2. Tuple

**Tuple** list-ə oxşayır, amma yaradıldıqdan sonra  **dəyişdirilə bilmir** (immutable).

### Yaradılması

Adi mötərizə `()` ilə yazılır:

```python
koordinat = (40.4093, 49.8671)

seherler = ("Bakı", "Gəncə", "Sumqayıt")

bos = ()

print(koordinat)    # (40.4093, 49.8671)
print(len(seherler))      # 3
print(seherler[0])      # Bakı
```

İndekslər ilə elementləri tək tək baxmaq olur

```python
print(seherler[0])           # Bakı
print(seherler[-1])          # Sumqayıt
print(seherler[0:2])         # ('Bakı', 'Gəncə')
```

Qeyd: Tuple dəyişilməz olduğundan `.append()`, `.remove()`, `.sort()` kimi metodları yoxdur.

### Tək elementli tuple

```python
a = (5)      # bu ədəddir (int)
b = (5,)     # bu tuple-dır

print(type(a))    # <class 'int'>
print(type(b))    # <class 'tuple'>
```

Tuple-ı yaradan mötərizə yox,  **vergüldür**. Mötərizəsiz də yazmaq olar: `t = 1, 2, 3`. Bu yenə tuple sayılır

### Dəyişdirilə bilməməsi (immutable)

```python
seherler = ("Bakı", "Gəncə", "Sumqayıt")
seherler[0] = "Şəki"
# TypeError: 'tuple' object does not support item assignment
```

Dəyişmək lazımdırsa, dolayı yolla edə bilərik, **yeni tuple** yaradırıq:

```python
l = list(seherler)       # tuple → list
l[0] = "Şəki"
seherler = tuple(l)      # list → tuple
print(seherler)          # ('Şəki', 'Gəncə', 'Sumqayıt')
```

Burda birinci tuple listə çevirdik daha sonra yenidən tuple-a çevirdik

### Tuple nə üçün lazımdır?

* Dəyişməməli olan məlumat üçün (koordinat, rəng, obyektlər, 3D figurlar, oyunlarda və s.).
* Funksiyadan bir neçə dəyər qaytararkən, Sürətli və performansına listdən daha yaxşıdır
* Dictionary açarı və set elementi kimi
* Dəyişməyəcəyini bilmək kodu daha təhlükəsiz edir.

---

## 3. Unpacking

Tuple-ın elementlərini **bir sətirdə ayrı dəyişənlərə** açmaq olur. Belə olanda indeksə ehtiyac olmur:

```python
seher_melumati = ("Bakı", 2300000, "Azərbaycan")

ad, ehali, olke = seher_melumati

print(ad)       # Bakı
print(ehali)    # 2300000
print(olke)     # Azərbaycan

print(f"{ad} ({olke}) şəhərinin əhalisi {ehali}-dir")
```

Dəyişənlərin sayı elementlərin sayına bərabər olmalıdır:

```python
a, b = (1, 2, 3)
# ValueError: too many values to unpack (expected 2)

a, b, c = (1, 2)
# ValueError: not enough values to unpack (expected 3, got 2)
```

Qeyd: Unpacking list-lərdə də işləyir

---

## 4. Mutable və immutable

* **Mutable:** obyekt yaradıldıqdan sonra  **yerində dəyişdirilə bilər** .
* **Immutable:** obyekt dəyişdirilə bilməz, "dəyişmək" yeni obyekt yaratmaq deməkdir.

| Mutable  | Immutable                  |
| -------- | -------------------------- |
| `list` | `int`,`float`,`bool` |
| `set`  | `str`                    |
| `dict` | `tuple`                  |

```python
# List mutable-dır
l = [1, 2, 3]
l[0] = 100
print(l)             # [100, 2, 3]

# String immutable-dır
ad = "Python"
ad[0] = "J"          # TypeError
```

---

## 5. Set

**Set** unikal elementlər toplusudur, yəni eyni dəyərdən ancaq birdənə ola bilər.  Fiqurlu mötərizə `{}` ilə yazılır.

```python
seherler = {"Bakı", "Gəncə", "Şəki", "Bakı", "Gəncə"}
print(seherler)    # {'Bakı', 'Gəncə', 'Şəki'}
```

Set-in üç əsas qaydası:

1. **Unikaldır:** təkrar elementlər avtomatik silinir.
2. **Sırasızdır:** elementlərin sırası yoxdur, nəticədə hər dəfə fərqli sırada görünə bilər.
3. **İndeksi yoxdur:** `s[0]` xəta verir.

```python
s = {10, 20, 30}
print(s[0])
# TypeError: 'set' object is not subscriptable
```

### Boş set qurmaq

```python
a = {}
b = set()

print(type(a))    # <class 'dict'>   ← dictionary!
print(type(b))    # <class 'set'>
```

Boş `{}` dictionary yaradır. Boş set üçün yalnız `set()` yazılır.

### `set()` funksiyası: təkrarları silmək

```python
seherler = ["Bakı", "Gəncə", "Bakı", "Şəki", "Gəncə", "Lənkəran", "Bakı"]

unikal = set(seherler)
print(unikal)           # {'Bakı', 'Gəncə', 'Şəki', 'Lənkəran'}
print(len(unikal))      # 4
print(list(unikal))     # yenidən listə çevirmək
```

String-i set-ə çevirmək:

```python
print(set("salam"))    # {'s', 'a', 'l', 'm'}
```

### Əlavə etmək və silmək

```python
gezilen = {"Bakı", "Gəncə"}

gezilen.add("Şəki")          # əlavə edir
gezilen.add("Bakı")          # artıq var, heç nə dəyişmir

gezilen.remove("Gəncə")      # silir; yoxdursa KeyError verir

gezilen.discard("Quba")      # silir; yoxdursa xəta VERMİR

print("Bakı" in gezilen)     # True
print(gezilen)               # {'Bakı', 'Şəki'}
```

| Metod           | Nə edir?                                          |
| --------------- | -------------------------------------------------- |
| `.add(x)`     | element əlavə edir                               |
| `.remove(x)`  | silir, yoxdursa `KeyError`                       |
| `.discard(x)` | silir, yoxdursa xəta vermir                       |
| `.pop()`      | **təsadüfi** bir elementi silib qaytarır |
| `.clear()`    | hamısını silir                                  |

---

## 6. Set əməliyyatları

İki set arasında riyaziyyatdakı çoxluq əməliyyatları var:

```python
a = {1, 2, 3, 4}
b = {3, 4, 5, 6}

print(a | b)    # {1, 2, 3, 4, 5, 6}   birləşmə (union)
print(a & b)    # {3, 4}               kəsişmə (intersection)
print(a - b)    # {1, 2}               fərq (a-da var, b-də yox)
print(b - a)    # {5, 6}
print(a ^ b)    # {1, 2, 5, 6}         simmetrik fərq (yalnız birində olanlar)
```

| Operator  | Ad              | Mənası                                     |
| --------- | --------------- | -------------------------------------------- |
| `a \| b` | birləşmə     | ikisində olan hamısı                      |
| `a & b` | kəsişmə      | hər ikisində olanlar                       |
| `a - b` | fərq           | yalnız `a`-da olanlar                     |
| `a ^ b` | simmetrik fərq | yalnız birində olanlar (ortaqlar çıxır) |

Venn diaqramı ilə düşünün: `|` hər iki dairə, `&` ortaq hissə, `-` bir dairənin ortaqdan kənar hissəsi, `^` ortaq hissədən başqa hər şey.

![Alt text description](https://www.conceptdraw.com/How-To-Guide/picture/3-circles-venn-diagram.png)

### Qeyd: Set-lərdə `+` işləmir

```python
print(a + b)
# TypeError: unsupported operand type(s) for +: 'set' and 'set'
```

Set-in "toplama" anlayışı yoxdur, birləşmə üçün `|` istifadə olunur

---


## 7. Dictionary

List-də elementə indekslərlə baxırdıqsa, dictionary-də açar (key) ilə müraciət edirik.

### Yaratmaq üçün

```python
telebe = {"ad": "Elnur", "yas": 20, "seher": "Bakı"}

print(telebe)               # {'ad': 'Elnur', 'yas': 20, 'seher': 'Bakı'}
print(type(telebe))         # <class 'dict'>
print(len(telebe))          # 3
```

Hər açar unikal olmalıdır. Dəyər isə istənilən tipdə ola bilər.

```python
print(telebe["ad"])       # Elnur
print(telebe["seher"])    # Bakı
```

### Əlavə etmək və dəyişmək (eyni sintaksis!)

```python
telebe["telefon"] = "050-123-45-67"    # yeni açar: əlavə edir

telebe["yas"] = 21                     # mövcud açar: dəyişir

print(telebe)
# {'ad': 'Elnur', 'yas': 21, 'seher': 'Bakı', 'telefon': '050-123-45-67'}
```

Açar varsa dəyər dəyişir, yoxdursa yeni cüt yaranır. Eyni açarı iki dəfə yazsaq, sonuncu qalır:

```python
d = {"a": 1, "a": 2}
print(d)    # {'a': 2}
```

### Silmək

```python
del telebe["seher"]                # açarı silir

telefon = telebe.pop("telefon")    # silir və dəyəri qaytarır

print(telefon)                     # 050-123-45-67
print(telebe)                      # {'ad': 'Elnur', 'yas': 21}
```

### Boş dictionary və `dict()`

```python
d = {}   # boş dict yaratdı

d2 = dict(ad="Elnur", yas=20)  
```

---

## 8. get() ilə dəyər götürmək

```python
print(telebe.get("ad"))                         # Aysel

print(telebe.get("telefon"))                    # None   (xəta yoxdur)

print(telebe.get("telefon", "Qeyd olunmayıb"))  # Qeyd olunmayıb
```

İkinci parametr  **standart dəyərdir** : açar tapılmasa, o qaytarılır.

|                | key var            | key yoxdur   |
| -------------- | ------------------ | ------------ |
| `d["a"]`     | dəyəri qaytarır | `KeyError` |
| `d.get("a")` | dəyəri qaytarır | `None`     |

Nümunə

```python
ehali = {"Bakı": 2300000, "Gəncə": 335000, "Şəki": 63000}

seher = input("Şəhər yazın: ")
say = ehali.get(seher)

if say is None:
    print("Bu şəhər yaddaşda yoxdur")
else:
    print(f"{seher} tapıldı, əhalisi: {say}")
```

Alternativ olaraq `if sehir in eheli:` ilə də yoxlamaq olar.

---

## 9. keys(), values(), items() ilə dövr

```python
eheli = {"Bakı": 2300000, "Gəncə": 335000, "Sumqayıt": 345000}

print(eheli.keys())   # açarlar sıyahısı
print(eheli.values())   # dəyərlərin siyahısı
print(eheli.items())    # həm açar həmdə dəyərlərin siyahısı
```

| Metod         | Nə qaytarır?                  |
| ------------- | ------------------------------- |
| `.keys()`   | bütün açarlar                |
| `.values()` | bütün dəyərlər             |
| `.items()`  | `(açar, dəyər)`tuple-ları |

### Dövr

```python
for seher in ehali:                  # yalnız açarlar (default)
    print(seher)

for say in ehali.values():           # yalnız dəyərlər
    print(say)

for seher, say in ehali.items():     # həm açar, həm dəyər
    print(f"{seher} -> {say}")
```

Nəticə (sonuncu dövr):

```
Bakı -> 2300000
Gəncə -> 335000
Sumqayıt -> 345000
```

Qeyd:  `.items()` hər addımda `("Bakı", 2300000)` kimi **tuple** verir və `seher, say` onu **unpacking** ilə açırıq

---

## 10. JSON-a oxşarlıq

**JSON** internetdə ən çox istifadə olunan data formasıdır. Veb-saytlar, mobil tətbiqlər və API-lər məlumatı bu formatda göndərir və qəbul edir (Standart).

Python dictionary-si JSON-a çox oxşayır:

Python Dictionary

```python
telebe = {
    "ad": "Elnur",
    "yas": 20,
    "aktivdir": True,
    "telefon": None,
    "fenler": ["Riyaziyyat", "Fizika", "Tarix"],
    "unvan": {"seher": "Bakı", "kuce": "Nizami"}
}
```

JSON

```json
{
  "ad": "Elnur",
  "yas": 20,
  "aktivdir": true,
  "telefon": null,
  "fenler": ["Riyaziyyat", "Fizika", "Tarix"],
  "unvan": {"seher": "Bakı", "kuce": "Nizami"}
}
```

### Fərqlər

|                  | Python dictionary  | JSON               |
| ---------------- | ------------------ | ------------------ |
| Dırnaq          | `'`və ya `"`  | yalnız `"`      |
| Məntiqi dəyər | `True`,`False` | `true`,`false` |
| Boş dəyər     | `None`           | `null`           |
| Format           | Obyekt             | Mətn (String)     |

---


## 11. List, tuple, set və dictionary müqayisəsi

| Xüsusiyyət          | List               | Tuple          | Set                                      | Dictionary                                |
| --------------------- | ------------------ | -------------- | ---------------------------------------- | ----------------------------------------- |
| Yazılışı          | `[1, 2]`         | `(1, 2)`     | `{1, 2}`                               | `{"a": 1, "b": 2}`                      |
| Sıra var?            | ✅                 | ✅             | ❌                                       | ✅ (əlavə olunma sırası saxlanılır) |
| İndekslə müraciət | ✅`a[0]`         | ✅`a[0]`     | ❌                                       | ❌ (açarla:`d["a"]`)                   |
| Dəyişdirilə bilir? | ✅                 | ❌             | ✅                                       | ✅                                        |
| Təkrar qəbul edir?  | ✅                 | ✅             | ❌                                       | açar ❌, dəyər ✅                      |
| Element nədir?       | tək dəyər       | tək dəyər   | tək dəyər                             | `açar: dəyər`cütü                  |
| Boş yaradılması    | `[]`             | `()`         | `set()`                                | `{}`                                    |
| Nə vaxt?             | dəyişən siyahı | sabit məlumat | unikal elementlər, "var/yox" yoxlaması | ada görə məlumat tapmaq                |

```python
print([1, 2, 2, 3])            # [1, 2, 2, 3]
print((1, 2, 2, 3))            # (1, 2, 2, 3)
print({1, 2, 2, 3})            # {1, 2, 3}
print({"a": 1, "a": 2})        # {'a': 2}   (təkrar açar: sonuncu qalır)
```

**Praktik qayda:**

* Sıra vacibdirsə və məlumat dəyişirsə: **list**
* Məlumat dəyişməməlidirsə: **tuple**
* Təkrarsız elementlər lazımdırsa: **set**
* Hər dəyərin adı (açarı) varsa: **dictionary**

## Ümumi

* **Tuple** : `(a, b)`, sıralı,  **dəyişməz** . Tək elementli üçün vergül: `(5,)`.
* **Unpacking** : `a, b, c = tuple`. Swap bunun nümunəsidir: `a, b = b, a`.
* **Mutable** : `list`, `set`, `dict`.  **Immutable** : `int`, `float`, `bool`, `str`, `tuple`.
* **Set** : `{a, b}`,  **unikal** , sırasız, indeksi yoxdur. Boş set üçün `set()`. `set(list)` təkrarları silir.
* **Set əməliyyatları** : `|` birləşmə, `&` kəsişmə, `-` fərq, `^` simmetrik fərq. `+` işləmir.
* **Dictionary** : `{açar: dəyər}`, ada görə müraciət. Əlavə və dəyişmə eyni sintaksislədir: `d["a"] = 1`. Silmək üçün `del` və `.pop()`.
* **`.get(açar, standart)`** : açar yoxdursa `KeyError` yox, `None` və ya standart dəyər qaytarır.
* **Dövr** : `for k in d`, `.values()`, `for k, v in d.items()`.
* **JSON** : dictionary-yə çox oxşayan mətn formatı (`true`/`false`/`null`, yalnız `"` dırnaq).
