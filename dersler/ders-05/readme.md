
# **Material - Listlər**

## **1. List nədir?**

**İndiyə qədər hər məlumat üçün ayrıca dəyişən yaradırdıq:**

```py
seher1 = "Bakı"
seher2 = "Gəncə"
seher3 = "Sumqayıt"
```

**100 şəhər olsa, 100 dəyişən yazmaq lazım gələrdi. List bir neçə dəyəri bir dəyişəndə, ardıcıllıqla saxlayır.**

```py
seherler = ["Bakı", "Gəncə", "Sumqayıt"]
```

## **2. List yaratmaq**

**Kvadrat mötərizə `[]` içində, elementlər vergüllə ayrılır:**

```py
seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki", "Lənkəran"]
ededler = [10, 20, 30]
bos = []

print(seherler)         # ['Bakı', 'Gəncə', 'Sumqayıt', 'Şəki', 'Lənkəran']
print(type(seherler))   # <class 'list'>
print(len(seherler))    # 5
```

**Eyni listdə müxtəlif tipli elementlər ola bilər:**

```py
melumat = ["Elnur", 20, True, 1.75]
```

**Amma praktikada adətən eyni tipli elementlər saxlanılır (şəhərlər, ballar, adlar).**

**`list()` funksiyası da list yaradır:**

```py
print(list("salam"))    # ['s', 'a', 'l', 'a', 'm']
```

## **3. İndekslər**

**Hər elementin yeri (indeksi) var və indekslər 0-dan başlayır.**

```py
seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki", "Lənkəran"]

print(seherler[0])     # Bakı
print(seherler[2])     # Sumqayıt
print(seherler[-1])    # Lənkəran (sonuncu)
print(seherler[-2])    # Şəki (sondan ikinci)
```

**Mənfi indeks sondan sayır. Listin son elementini tapmaq üçün uzunluğu bilmək lazım deyil: `seherler[-1]` həmişə sonuncudur.**

### **⚠️ Mövcud olmayan indeks**

```py
print(seherler[5])
# IndexError: list index out of range
```

**5 element varsa, ən böyük indeks `4`-dür.**

### **Elementi dəyişmək**

**List mutable-dır (dəyişdirilə bilər):**

```py
seherler[0] = "Naxçıvan"
print(seherler)   
# ['Naxçıvan', 'Gəncə', 'Sumqayıt', 'Şəki', 'Lənkəran']
```

## **4. Əlavə etmək**

### **`.append()`: sona əlavə edir**

```py
ededler = [10, 20, 30]
ededler.append(40)
print(ededler)   # [10, 20, 30, 40]
```

### **`.insert(indeks, element)`: istənilən yerə əlavə edir**

```py
ededler.insert(0, 5)     # 0-cı indeksə
print(ededler)           # [5, 10, 20, 30, 40]

ededler.insert(2, 15)    # 2-ci indeksə, qalanlar sağa sürüşür
print(ededler)           # [5, 10, 15, 20, 30, 40]
```

### **`.extend()`: başqa listin elementlərini əlavə edir**

```py
a = [1, 2, 3]
b = [4, 5]
a.extend(b)
print(a)   # [1, 2, 3, 4, 5]
```

### **`.append()` ilə `.extend()` fərqi (çox vacib!)**

```py
a = [1, 2, 3]
a.append([4, 5])
print(a)        # [1, 2, 3, [4, 5]]   → list içində list
print(len(a))   # 4

a = [1, 2, 3]
a.extend([4, 5])
print(a)        # [1, 2, 3, 4, 5]
print(len(a))   # 5
```

## **5. Silmək**

### **`.remove(element)`: dəyərə görə silir**

```py
renkler = ["qırmızı", "mavi", "yaşıl", "mavi"]
renkler.remove("mavi")
print(renkler)   # ['qırmızı', 'yaşıl', 'mavi']
```

* **Yalnız ilk tapılanı silir.**
* **Element listdə yoxdursa `ValueError` verir. Əvvəlcə `in` ilə yoxlamaq olar.**

### **`.pop()`: indeksə görə silir və silinəni qaytarır**

```py
ededler = [10, 20, 30, 40]

son = ededler.pop()      # parametrsiz: sonuncunu silir
print(son)               # 40
print(ededler)           # [10, 20, 30]

ilk = ededler.pop(0)     # 0-cı indeksdəkini silir
print(ilk)               # 10
print(ededler)           # [20, 30]
```

### **`del`: indeksə görə silir (heç nə qaytarmır)**

```py
ededler = [10, 20, 30, 40, 50]
del ededler[0]
print(ededler)    # [20, 30, 40, 50]

del ededler[1:3]  # slicing ilə bir neçəsini silmək olar
print(ededler)    # [20, 50]
```

### **`.clear()`: hamısını silir**

```py
ededler.clear()
print(ededler)   # []  (list qalır, amma boşdur)
```

**`del ededler` yazsaq dəyişənin özü silinir, sonra `print(ededler)` `NameError` verir.**

## **6. Slicing və birləşdirmə**

### **Slicing: `[start:stop:step]`**

**Dərs 3-dəki string slicing ilə eynidir. `stop` daxil deyil.**

```py
ededler = [10, 20, 30, 40, 50, 60]

print(ededler[:3])      # [10, 20, 30]      ilk 3
print(ededler[3:])      # [40, 50, 60]      3-cü indeksdən sona
print(ededler[1:4])     # [20, 30, 40]
print(ededler[-2:])     # [50, 60]          son 2
print(ededler[::2])     # [10, 30, 50]      hər ikinci
print(ededler[::-1])    # [60, 50, 40, 30, 20, 10]   tərsinə
print(ededler[10:])     # []                xəta vermir, boş list
```

**Slicing yeni list qaytarır, orijinal dəyişmir.**

### **`+` ilə birləşdirmək**

```py
a = [1, 2, 3]
b = [4, 5]
c = a + b
print(c)        # [1, 2, 3, 4, 5]   yeni list
print(a)        # [1, 2, 3]         dəyişmədi
```

**Yalnız list + list işləyir:**

```py
print([1, 2] + [3])    # [1, 2, 3]
print([1, 2] + 3)      # TypeError
```

### **`*` ilə təkrarlamaq**

```py
print([0] * 5)         # [0, 0, 0, 0, 0]
print([1, 2] * 3)      # [1, 2, 1, 2, 1, 2]
```

## **7. Kopyalama və referans problemi**

**Bu mövzu ən çox səhv edilən yerdir.**

```py
a = [1, 2, 3]
b = a
b.append(4)

print(a)   # [1, 2, 3, 4]   ← a da dəyişdi!
print(b)   # [1, 2, 3, 4]
```

**`b = a` kopya yaratmır. Eyni listə ikinci ad verir. Bu, eyni evin iki açarı kimidir: biri içəri girib mebeli dəyişsə, o birisi də dəyişikliyi görür.**

### **Əsl kopya: `.copy()`**

```py
a = [1, 2, 3]
c = a.copy()
c.append(5)

print(a)   # [1, 2, 3]      ← dəyişmədi
print(c)   # [1, 2, 3, 5]
```

### **`is` ilə yoxlamaq**

**`is` iki dəyişənin eyni obyekt olub-olmadığını yoxlayır, `==` isə məzmunun eyni olub-olmadığını:**

```py
a = [1, 2, 3]
b = a
c = a.copy()

print(a is b)    # True    (eyni list)
print(a is c)    # False   (ayrı listlər)
print(a == c)    # True    (məzmun eynidir)
```

### **Kopyalamağın digər yolları**

```py
d = a[:]         # tam slicing
e = list(a)      # list() funksiyası
```

**Hamısı yeni list yaradır.**

**Qeyd (güclü tələbələr üçün): `.copy()` list içində list olduqda yalnız xarici qatı kopyalayır (shallow copy). İç listlər hələ də ortaqdır.**

## **8. Sıralama, tərsinə çevirmə, axtarış**

### **`.sort()` və `sorted()`**

```py
a = [5, 2, 8, 1]

print(sorted(a))   # [1, 2, 5, 8]   yeni list qaytarır
print(a)           # [5, 2, 8, 1]   orijinal dəyişmədi

a.sort()
print(a)           # [1, 2, 5, 8]   orijinalı dəyişdi

a.sort(reverse=True)
print(a)           # [8, 5, 2, 1]   böyükdən kiçiyə
```

```py
a = [3, 1, 2]
print(a.sort())    # None
```

**`.sort()` listi dəyişir, amma nəticə qaytarmır.**

**String-lər üçün sıralama simvol kodlarına görə gedir:**

```py
seherler = ["Şəki", "Bakı", "Lənkəran", "Gəncə", "Sumqayıt"]
seherler.sort()
print(seherler)   # ['Bakı', 'Gəncə', 'Lənkəran', 'Sumqayıt', 'Şəki']
```

**Qeyd: böyük hərflər kiçiklərdən əvvəl gəlir, `Ə`, `Ç` kimi Azərbaycan hərfləri isə əlifba sırasında yox, Unicode kodu ilə düzülür.**

### **`.reverse()` və `[::-1]`**

```py
a = [1, 2, 3]
a.reverse()
print(a)          # [3, 2, 1]   orijinalı dəyişdi

b = [1, 2, 3]
print(b[::-1])    # [3, 2, 1]   yeni list
print(b)          # [1, 2, 3]   orijinal dəyişmədi
```

### **`.index()` və `.count()`**

```py
ededler = [4, 7, 2, 7, 9]

print(ededler.index(7))    # 1   (ilk tapılanın indeksi)
print(ededler.index(9))    # 4
print(ededler.count(7))    # 2   (neçə dəfə var)
print(ededler.count(100))  # 0

print(ededler.index(100))
# ValueError: 100 is not in list
```

**Fərq: string-in `.find()` metodu tapmasa `-1` qaytarırdı, list-in `.index()` metodu isə xəta verir.**

## **9. `in` və `not in`**

**Elementin listdə olub-olmadığını yoxlayır və `True/False` qaytarır:**

```py
seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki"]

print("Bakı" in seherler)         # True
print("Quba" in seherler)         # False
print("Quba" not in seherler)     # True
```

**Dərs 4-dəki şərtlərlə birləşdirək:**

```py
sehir = input("Şəhər: ").strip().title()

if sehir in seherler:
    print(f"{sehir} siyahıda var")
else:
    print(f"{sehir} siyahıda yoxdur")
```

**Silməzdən əvvəl yoxlamaq xətadan qoruyur:**

```py
if "Quba" in seherler:
    seherler.remove("Quba")
else:
    print("Belə şəhər yoxdur")
```

## **10. `.split()`: sözləri listə çevirmək**

**String-i hissələrə bölüb list qaytarır.**

### **Parametrsiz: boşluqla bölür**

```py
cumle = "Mən Python öyrənirəm"
sozler = cumle.split()
print(sozler)           # ['Mən', 'Python', 'öyrənirəm']
print(len(sozler))      # 3 (söz sayı)
print(sozler[0])        # Mən
print(sozler[-1])       # öyrənirəm
```

**Artıq boşluqları da düzgün idarə edir:**

```py
print("a   b".split())      # ['a', 'b']
```

### **Ayırıcı ilə**

```py
tarix = "12-05-2024"
print(tarix.split("-"))  
# ['12', '05', '2024']

gun, ay, il = tarix.split("-")  
# bir sətirdə ayırmaq
print(f"İl: {il}, Ay: {ay}, Gün: {gun}")
```

## **11. `len()`, `min()`, `max()`, `sum()`**

```py
ballar = [85, 92, 70, 66, 100]

print(len(ballar))    # 5     element sayı
print(min(ballar))    # 66    ən kiçik
print(max(ballar))    # 100   ən böyük
print(sum(ballar))    # 413   cəm

orta = sum(ballar) / len(ballar)
print(f"Orta bal: {orta:.1f}")    # Orta bal: 82.6
```

* **`min()` və `max()` string-lərdə də işləyir (əlifba sırasına görə): `min(["b", "a", "c"])` → `"a"`.**
* **`sum()` yalnız ədədlərlə işləyir: `sum(["1", "2"])` `TypeError` verir.**
* **Boş listdə: `sum([])` → `0`, amma `min([])` və `max([])` `ValueError` verir.**

## **12. Mini nümunə: tələbə balları**

**Bütün dərsi bir yerdə istifadə edək:**

```py
adlar = ["Elnur", "Aysel", "Vüqar", "Leyla", "Orxan"]
ballar = [85, 92, 70, 66, 100]

en_yuksek = max(ballar)
sahibi = adlar[ballar.index(en_yuksek)]
orta = sum(ballar) / len(ballar)

print(f"Tələbə sayı: {len(adlar)}")
print(f"Ən yüksək bal: {sahibi} ({en_yuksek})")
print(f"Orta bal: {orta:.1f}")

# yeni tələbə əlavə edək
adlar.append("Nigar")
ballar.append(78)

# sıralanmış ballar (orijinal dəyişmir)
print(sorted(ballar, reverse=True))   # [100, 92, 85, 78, 70, 66]
```

**Burada `adlar` və `ballar` paralel listlərdir: eyni indeks eyni tələbəyə aiddir. `ballar.index(en_yuksek)` ilə tapdığımız yeri `adlar`-da istifadə etdik.**

## **Ümumi**

* **List: `[ ]` içində, sıralı, dəyişdirilə bilən elementlər toplusu.**
* **İndeks: `0`-dan başlayır, `-1` sonuncudur, mövcud olmayan indeks `IndexError`.**
* **Əlavə: `.append()` sona, `.insert()` istənilən yerə, `.extend()` başqa listin elementlərini.**
* **Silmə: `.remove()` dəyərə görə, `.pop()` indeksə görə (qaytarır), `del` indeksə/slicing-ə görə, `.clear()` hamısını.**
* **Slicing: `[start:stop:step]`, yeni list qaytarır. `+` birləşdirir, `*` təkrarlayır.**
* **Kopya: `b = a` yalnız ikinci addır. Əsl kopya üçün `.copy()`, `a[:]` və ya `list(a)`.**
* **Sıralama: `.sort()` orijinalı dəyişir (`None` qaytarır), `sorted()` yeni list qaytarır.**
* **Axtarış: `in` / `not in` var-yox yoxlayır, `.index()` yerini, `.count()` sayını tapır.**
* **`.split()`: string-i listə çevirir, elementlər string olur.**
* **`len()`, `min()`, `max()`, `sum()`: say, ən kiçik, ən böyük, cəm.**
