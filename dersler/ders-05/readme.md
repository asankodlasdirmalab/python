# Material - Listlər

> ### [TAPŞIRIQLAR ➔](./tapsiriqlar.md)

## Mövzular

* [1. List nədir?](#1-list-n%C9%99dir)
* [2. List yaratmaq](#2-list-yaratmaq)
* [3. Elementlər və indekslər](#3-elementl%C9%99r-v%C9%99-indeksl%C9%99r)
* [4. Əlavə etmək](#4-%C9%99lav%C9%99-etm%C9%99k)
* [5. Silmək](#5-silm%C9%99k)
* [6. Slicing və birləşdirmə](#6-slicing-v%C9%99-birl%C9%99%C5%9Fdirm%C9%99)
* [7. Kopyalama və referans problemi](#7-kopyalama-v%C9%99-referans-problemi)
* [8. Sıralama, tərsinə çevirmə, axtarış](#8-s%C4%B1ralama-t%C9%99rsin%C9%99-%C3%A7evirm%C9%99-axtar%C4%B1%C5%9F)
* [9. in və not in](#9-in-v%C9%99-not-in)
* [10. split(): sözləri listə çevirmək](#10-split-s%C3%B6zl%C9%99ri-list%C9%99-%C3%A7evirm%C9%99k)
* [11. len(), min(), max(), sum()](#11-len-min-max-sum)
* [Ümumi](#14-x%C3%BClas%C9%99)

---

## 1. List nədir?

Normalda hər məlumat üçün ayrıca dəyişən yaradırdıq:

```python
seher1 = "Bakı"
seher2 = "Gəncə"
seher3 = "Sumqayıt"
```

100 şəhər olsa, 100 dəyişən yazmaq lazım gələrdi. Ancaq **List** istifadə edərək məlumatları qruplaşdırmaq olur artıq hər bir məlumat yeni dəyişən yaratmağa ehtiyac yoxdur

```python
seherler = ["Bakı", "Gəncə", "Sumqayıt"]
```

## 2. List yaratmaq

Kvadrat mötərizə `[]` içində, elementlər vergüllə ayrılır:

```python
seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki", "Lənkəran"]

ededler = [10, 20, 30]

bos = []

print(seherler)         # ['Bakı', 'Gəncə', 'Sumqayıt', 'Şəki', 'Lənkəran']
print(type(seherler))   # <class 'list'>
print(len(seherler))    # 5
```

Eyni listdə **müxtəlif tipli** elementlər ola bilər:

```python
melumat = ["Elnur", 20, True, 1.75]
```

Amma praktikada adətən eyni tipli elementlər saxlanılır

`list()` funksiyası da list yaradır:

```python
print(list("salam"))    # ['s', 'a', 'l', 'a', 'm']
```

## 3. Elementlər və indekslər

Hər elementin yeri (indeksi) var və  **indekslər 0-dan başlayır**

| Element | `"Bakı"` | `"Gəncə"` | `"Sumqayıt"` | `"Şəki"` | `"Lənkəran"` |
| ------- | ----------- | ------------- | --------------- | ------------ | ---------------- |
| İndeks | 0           | 1             | 2               | 3            | 4                |

```python
seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki", "Lənkəran"]

print(seherler[0])     # Bakı
print(seherler[2])     # Sumqayıt
print(seherler[-1])    # Lənkəran (sonuncu)
print(seherler[-2])    # Şəki (sondan ikinci)
```

### Mövcud olmayan indeks error qaytarır

```python
print(seherler[5])
# IndexError: list index out of range
```

5 element varsa, ən böyük indeks `4`-dür.

### Elementi dəyişmək

List  **mutable**-dır yəni dəyişdirilə bilər

```python
seherler[0] = "Naxçıvan"
print(seherler)   # ['Naxçıvan', 'Gəncə', 'Sumqayıt', 'Şəki', 'Lənkəran']
```

## 4. Əlavə etmək

### `.append()`: sona əlavə edir

```python
ededler = [10, 20, 30]
ededler.append(40)
print(ededler)   # [10, 20, 30, 40]
```

### `.insert(indeks, element)`: istənilən yerə əlavə edir

```python
ededler.insert(0, 5)     # 0-cı indeksə
print(ededler)           # [5, 10, 20, 30, 40]

ededler.insert(2, 15)    # 2-ci indeksə, qalanlar sağa sürüşür
print(ededler)           # [5, 10, 15, 20, 30, 40]
```

### `.extend()`: başqa listin elementlərini əlavə edir

```python
a = [1, 2, 3]
b = [4, 5]
a.extend(b)
print(a)   # [1, 2, 3, 4, 5]
```

| Metod             | Nə edir?                     |
| ----------------- | ----------------------------- |
| `.append(x)`    | sona əlavə edir             |
| `.insert(i, x`  | indeksin yerinə əlavə edir |
| `.extend(list)` | listlə birləşdirir         |

## 5. Silmək

### `.remove(element)`: dəyərə görə silir

```python
renkler = ["qırmızı", "mavi", "yaşıl", "mavi"]
renkler.remove("mavi")
print(renkler)   # ['qırmızı', 'yaşıl', 'mavi']
```

* Yalnız **ilk** tapılanı silir.
* Element listdə yoxdursa `ValueError` verir. Errorun qarşısın almaq üçün  `in` ilə yoxlamaq olar.

### `.pop()`: indeksə görə silir

```python
ededler = [10, 20, 30, 40]

ededler.pop(0)     # 0-cı indeksdəkini silir
print(ededler)      # [20, 30]
```

### `del`: indeksə görə silir

```python
ededler = [10, 20, 30, 40, 50]
del ededler[0]
print(ededler)    # [20, 30, 40, 50]

del ededler[1:3]  # slicing ilə bir neçəsini silmək olar
print(ededler)    # [20, 50]
```

### `.clear()`: hamısını silir

```python
ededler.clear()
print(ededler)   # []  (list qalır, amma boşdur)
```

`del ededler` yazsaq dəyişənin özü silinir, sonra `print(ededler)` `NameError` verir.

## 6. Slicing və birləşdirmə

### Slicing: Listin bir hissəsini götürmək

```python
ededler = [10, 20, 30, 40, 50, 60]

print(ededler[:3])      # [10, 20, 30]      ilk 3

print(ededler[3:])      # [40, 50, 60]      3-cü indeksdən sona

print(ededler[1:4])     # [20, 30, 40]

print(ededler[-2:])     # [50, 60]          son 2

print(ededler[::2])     # [10, 30, 50]      hər ikinci

print(ededler[::-1])    # [60, 50, 40, 30, 20, 10]   tərsinə

print(ededler[10:])     # []                xəta vermir, boş list
```

Slicing **yeni list** qaytarır, orijinal dəyişmir.

### `+` ilə birləşdirmək

```python
a = [1, 2, 3]
b = [4, 5]
c = a + b
print(c)        # [1, 2, 3, 4, 5]  
```

Yalnız **list + list** işləyir:

```python
print([1, 2] + [3])    # [1, 2, 3]
print([1, 2] + 3)      # TypeError
```

### `*` ilə təkrarlamaq

```python
print([0] * 5)         # [0, 0, 0, 0, 0]
print([1, 2] * 3)      # [1, 2, 1, 2, 1, 2]
```

## 7. Kopyalama və referans problemi

Bu mövzu bir dəyişəni digər dəyişənə kopyalamaq yerinə eyni pointer istifadə etməsinə görə yaranan problemlə əlaqədardır

```python
a = [1, 2, 3]
b = a
b.append(4)

print(a)   # [1, 2, 3, 4]   ← a da dəyişdi!
print(b)   # [1, 2, 3, 4]
```

`b = a`  **kopya yaratmır** . Sadəcə a listini başqa eyni şəkildə başqa adla yaradır. Bu, eyni evin iki açarı olması kimidir. Hər ikisidə eyni dəyər kimi  sayılır. b-yə nə dəyişiklik edilsə onu a-ya da tətbiq edəcək

### Əsl kopya: `.copy()`

```python
a = [1, 2, 3]
c = a.copy()
c.append(5)

print(a)   # [1, 2, 3]      ← dəyişmədi
print(c)   # [1, 2, 3, 5]
```

### `is` ilə yoxlamaq

`is` iki dəyişənin **eyni obyekt** olub-olmadığını yoxlayır

```python
a = [1, 2, 3]
b = a
c = a.copy()

print(a is b)    # True    (eyni list)
print(a is c)    # False   (ayrı listlər)
print(a == c)    # True    (məzmun eynidir)
```

### Kopyalamağın digər yolları

```python
d = a[:]         # slicing
e = list(a)      # list() funksiyası
```

Hamısı yeni list yaradır.

## 8. Sıralama, tərsinə çevirmə, axtarış

### `.sort()` və `sorted()`

```python
a = [5, 2, 8, 1]

print(sorted(a))   # [1, 2, 5, 8]   yeni list qaytarır
print(a)           # [5, 2, 8, 1]   orijinal dəyişmədi

a.sort()
print(a)           # [1, 2, 5, 8]   orijinalı dəyişdi

a.sort(reverse=True)
print(a)           # [8, 5, 2, 1]   böyükdən kiçiyə
```

|                       | `.sort()` | `sorted(a)`      |
| --------------------- | ----------- | ------------------ |
| Orijinalı dəyişir? | ✅          | ❌                 |
| Nə qaytarır?        | `None`    | yeni sıralı list |

String-lər üçün sıralama mövcuddur:

```python
seherler = ["Şəki", "Bakı", "Lənkəran", "Gəncə", "Sumqayıt"]
seherler.sort()
print(seherler)   # ['Bakı', 'Gəncə', 'Lənkəran', 'Sumqayıt', 'Şəki']
```

### `.reverse()` və `[::-1]`

```python
a = [1, 2, 3]
a.reverse()
print(a)          # [3, 2, 1]   orijinalı dəyişdi

b = [1, 2, 3]
print(b[::-1])    # [3, 2, 1]   yeni list
print(b)          # [1, 2, 3]   orijinal dəyişmədi
```

### `.index()` və `.count()`

```python
ededler = [4, 7, 2, 7, 9]

print(ededler.index(7))    # 1   (ilk tapılanın indeksi)
print(ededler.index(9))    # 4

print(ededler.count(7))    # 2   (neçə dəfə var)
print(ededler.count(100))  # 0

print(ededler.index(100))
# ValueError: 100 is not in list
```

## 9. in və not in

Elementin listdə olub-olmadığını yoxlayır və `True/False` qaytarır:

```python
seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki"]

print("Bakı" in seherler)         # True

print("Quba" in seherler)         # False

print("Quba" not in seherler)     # True
```

Silməzdən əvvəl yoxlamaq xətadan qoruyur:

```python
if "Quba" in seherler:
    seherler.remove("Quba")
else:
    print("Belə şəhər yoxdur")
```

Qeyd: in `string-lərdə də işləyir:`"a" in "salam"`→`True`.

## 10. split(): sözləri listə çevirmək

String-i hissələrə bölüb list qaytarır.

### Parametrsiz: boşluqla bölür

```python
cumle = "Mən Python öyrənirəm"
sozler = cumle.split()
print(sozler)           # ['Mən', 'Python', 'öyrənirəm']
print(len(sozler))      # 3 (söz sayı)

print(sozler[0])        # Mən
print(sozler[-1])       # öyrənirəm
```

Ayırıcı ilə

```python
tarix = "12-05-2024"
print(tarix.split("-"))    # ['12', '05', '2024']

gun, ay, il = tarix.split("-")    # bir sətirdə ayırmaq
print(f"İl: {il}, Ay: {ay}, Gün: {gun}")
```

Dəyişənlərin sayı elementlərin sayına bərabər olmalıdır, yoxsa `ValueError` olur.

## 11. len(), min(), max(), sum()

```python
ballar = [85, 92, 70, 66, 100]

print(len(ballar))    # 5     element sayı
print(min(ballar))    # 66    ən kiçik
print(max(ballar))    # 100   ən böyük
print(sum(ballar))    # 413   cəm

orta = sum(ballar) / len(ballar)
print(f"Orta bal: {orta:.1f}")    # Orta bal: 82.6
```

* `min()` və `max()` string-lərdə də işləyir (əlifba sırasına görə): `min(["b", "a", "c"])` → `"a"`.
* `sum()` yalnız ədədlərlə işləyir: `sum(["1", "2"])` `TypeError` verir.

## Ümumi

* **List** : `[ ]` içində, sıralı, **dəyişdirilə bilən** elementlər toplusu.
* **İndeks** : `0`-dan başlayır, `-1` sonuncudur, mövcud olmayan indeks `IndexError`.
* **Əlavə** : `.append()` sona, `.insert()` istənilən yerə, `.extend()` başqa listin elementlərini.
* **Silmə** : `.remove()` dəyərə görə, `.pop()` indeksə görə (qaytarır), `del` indeksə/slicing-ə görə, `.clear()` hamısını.
* **Slicing** : `[start:stop:step]`, yeni list qaytarır. `+` birləşdirir, `*` təkrarlayır.
* **Kopya** : `b = a` yalnız ikinci addır. Əsl kopya üçün `.copy()`, `a[:]` və ya `list(a)`.
* **Sıralama** : `.sort()` orijinalı dəyişir (`None` qaytarır), `sorted()` yeni list qaytarır.
* **Axtarış** : `in` / `not in` var-yox yoxlayır, `.index()` yerini, `.count()` sayını tapır.
* **`.split()`** : string-i listə çevirir, elementlər string olur.
* **`len()`, `min()`, `max()`, `sum()`** : say, ən kiçik, ən böyük, cəm.
