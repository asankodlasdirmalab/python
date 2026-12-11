
# Material - Xəta idarəetməsi və debugging

> ### [TAPŞIRIQLAR ➔](./tapsiriqlar.md)

## Mövzular

* [1. Xəta nədir?](#1-xəta-nədir)
* [2. Xəta növləri](#2-xəta-növləri)
* [3. Traceback-i oxumaq](#3-traceback-i-oxumaq)
* [4. `try` və `except`](#4-try-və-except)
* [5. `else` və `finally`](#5-else-və-finally)
* [6. `raise`: xətanı özümüz yaradırıq](#6-raise-xətanı-özümüz-yaradırıq)
* [7. Custom Exception](#7-custom-exception)
* [8. Debugging: `print` ilə izləmək](#8-debugging-print-ilə-izləmək)
* [9. VS Code Debugger](#9-vs-code-debugger)
* [9. `assert`](#10-assert)
* [Ümumi](#ümumi)

## **1. Xəta nədir?**

**Tutaq ki, istifadəçidən yaşını soruşuruq:**

```py
yas = int(input("Yaş: "))
print(f"Gələn il {yas + 1} yaşınız olacaq")
print("Proqram bitdi")
```

**İstifadəçi `20` yazsa, hər şey qaydasındadır. Bəs 20-ni string kimi yazsa?**

```
ValueError: invalid literal for int() with base 10: 'iyirmi'
```

**Proqram həmin sətirdə dayanır və sonrakı sətirlər işləmir. İstifadəçi səhv yazdı deyə bütün proqram bağlanmamalıdır.**

**Bu dərsdə iki şey öyrənirik:**

1. **Xəta idarəetməsi: xəta baş verəndə proqramın nə edəcəyini yazmaq**
2. **Debugging: koddakı səhvi tapıb düzəltmək**

## **2. Xəta növləri**

### **SyntaxError: yazılış səhvi**

**Kod Python qaydalarına uyğun yazılmayıb. Bu halda proqram ümumiyyətlə işə düşmür.**

```py
print("Salam"
# SyntaxError: '(' was never closed
```

```py
yas = 20
if yas > 18
    print("Böyük")
# SyntaxError: expected ':'
```

### **Runtime exception**

**Kod düzgün yazılıb, proqram işə düşür, amma hansısa sətirdə problem yaranır.**

**`ValueError`: tip uyğundur, amma verilən dəyər uyğun deyil**

```py
int("abc")
# ValueError: invalid literal for int() with base 10: 'abc'
```

**`TypeError`: əməliyyat bu tiplə mümkün deyil**

```py
"Yaş: " + 20
# TypeError: can only concatenate str (not "int") to str
```

**`KeyError`: dictionary-də belə açar yoxdur**

```py
telebe = {"ad": "Elnur"}
print(telebe["soyad"])
# KeyError: 'soyad'
```

**`IndexError`: belə indeks yoxdur**

```py
meyveler = ["alma", "armud"]
print(meyveler[2])
# IndexError: list index out of range
```

**`ZeroDivisionError`: sıfıra bölmə**

```py
print(10 / 0)
# ZeroDivisionError: division by zero
```

### **Məntiqi səhv**

**Heç bir xəta mesajı çıxmır, amma mötərizə yaddan çıxıb:**

```py
def orta(a, b):
    return a + b / 2      # düzgünü: (a + b) / 2

print(orta(10, 20))       # 20.0 (gözlədiyimiz 15.0)
```

**Belə səhvləri debugging ilə tapırıq**

## **3. Traceback**

**Traceback xəta baş verəndə Python-un göstərdiyi error nəticəsidir. Propblem haradadır və ya niyə yaranıb və s.**

```py
def bol(a, b):
    return a / b

def hesabla():
    print(bol(10, 0))

hesabla()
```

**Nəticə:**

```
Traceback (most recent call last):
  File "main.py", line 7, in <module>
    hesabla()
  File "main.py", line 5, in hesabla
    print(bol(10, 0))
  File "main.py", line 2, in bol
    return a / b
ZeroDivisionError: division by zero
```

**Aşağıdan yuxarı oxuyun:**

1. **Ən son sətir: xətanın növü və səbəbi (`ZeroDivisionError: division by zero`)**
2. **Ondan yuxarı: xətanın baş verdiyi sətir (`line 2`, `bol` funksiyası)**
3. **Daha yuxarı: həmin funksiyanı nəyin çağırdığı (`hesabla`, `line 5`)**

## **4. `try` və `except`**

**Xəta verə biləcək kodu `try` blokuna, xəta olanda nə ediləcəyini `except` blokuna yazırıq:**

```py
try:
    yas = int(input("Yaş: "))
    print(f"Gələn il {yas + 1} yaşınız olacaq")
except ValueError:
    print("Zəhmət olmasa rəqəm daxil edin")

print("Proqram davam edir")
```

**`iyirmi` string kimi yazsaq:**

```
Zəhmət olmasa rəqəm daxil edin
Proqram davam edir
```

### **Bir neçə `except`**

**Hər xətaya ayrıca cavab vermək olar:**

```py
try:
    a = int(input("Birinci ədəd: "))
    b = int(input("İkinci ədəd: "))
    print(a / b)
except ValueError:
    print("Yalnız tam ədəd daxil edin")
except ZeroDivisionError:
    print("Sıfıra bölmək olmaz")
```

**Cavab eynidirsə, xətaları mötərizədə birlikdə yazırıq:**

```py
ededler = [10, 20, 30]

try:
    indeks = int(input("İndeks: "))
    print(ededler[indeks])
except (ValueError, IndexError):
    print("0 ilə 2 arasında rəqəm daxil edin")
```

### **`as e`: xəta mesajını götürmək**

```py
try:
    int("abc")
except ValueError as e:
    print(f"Xəta: {e}")

# Xəta: invalid literal for int() with base 10: 'abc'
```

### **Və yaxud ümumi error yazmaq**

```py
try:
    a = int(input("Ədəd: "))
except Exception as e:
    print(f"Xəta baş verdi: {e}")
```

### **Boş `except` yazmayın**

```py
mebleg = "100"

try:
    netice = meblg * 2        # adda səhv var
except:
    print("Rəqəm daxil edin")  # əsl səbəb gizləndi
```

**Burada problem rəqəmdə deyil, `NameError`-dur. Boş `except` bütün xətaları tutur və səhvi tapmağı çətinləşdirir. Həmişə konkret xətanın adını yazın.**

### **Düzgün dəyər daxil edilənə qədər soruşmaq**

```py
def eded_al(mesaj):
    while True:
        try:
            return int(input(mesaj))
        except ValueError:
            print("Rəqəm daxil edin, yenidən cəhd edin")

yas = eded_al("Yaş: ")
print(f"Yaşınız: {yas}")
```

**`int()` uğurlu olsa, `return` funksiyanı bitirir. Xəta olsa, dövr yenidən başlayır.**

## **5. `else` və `finally`**

* **`else`: `try` içində xəta olmayanda işləyir**
* **`finally`: xəta olsa da, olmasa da həmişə işləyir**

```py
try:
    eded = int(input("Ədəd: "))
except ValueError:
    print("Bu, ədəd deyil")
else:
    print(f"Kvadratı: {eded ** 2}")
finally:
    print("Yoxlama bitdi")
```

**`5` yazsaq:**

```
Kvadratı: 25
Yoxlama bitdi
```

**`beş` yazsaq:**

```
Bu, ədəd deyil
Yoxlama bitdi
```

### **`finally` nə üçün lazımdır?**

**Tutaq ki, serverə və ya verilənlər bazasına qoşulmuşuq. Xəta baş versə belə, bağlantı bağlanmalıdır:**

```py
def melumat_gonder(mebleg):
    print("Bağlantı açıldı")
    try:
        print(f"Göndərildi: {100 / mebleg}")
    except ZeroDivisionError:
        print("Xəta baş verdi")
    finally:
        print("Bağlantı bağlandı")

melumat_gonder(5)
melumat_gonder(0)
```

**Nəticə:**

```
Bağlantı açıldı
Göndərildi: 20.0
Bağlantı bağlandı
Bağlantı açıldı
Xəta baş verdi
Bağlantı bağlandı
```

## **6. `raise`: xətanı özümüz yaradırıq**

**Məsələn, yaş mənfi ola bilməz:**

```py
def yas_teyin_et(yas):
    if yas < 0:
        raise ValueError("Yaş mənfi ola bilməz")
    return yas

yas_teyin_et(-5)
# ValueError: Yaş mənfi ola bilməz
```

**`raise` xətanı yaradır və funksiyanı dərhal dayandırır. Bu xətanı da `try / except` ilə tuta bilərik:**

```py
try:
    yas_teyin_et(-5)
except ValueError as e:
    print(e)       # Yaş mənfi ola bilməz
```

**Fikir verin: funksiya problemi bildirir (`raise`), çağıran tərəf isə nə edəcəyinə qərar verir (`except`).**

## **7. Custom Exception**

**Python da özümüzdən xəta sistemi yaradırıq.**

```py
class BalansXetasi(Exception):
    pass
```

**`class` mövzusunu 13-cü dərsdə ətraflı keçəcəyik. Hələlik bunu bilmək kifayətdir:**

* **`BalansXetasi`: xətamızın adı (adətən `Error` və ya `Xetasi` ilə bitir)**
* **`(Exception)`: Python-a bunun bir xəta növü olduğunu bildirir**
* **`pass`: əlavə heç nə yazmırıq**

**İstifadəsi:**

```py
class BalansXetasi(Exception):
    pass

def pul_cixar(balans, mebleg):
    if mebleg > balans:
        raise BalansXetasi(f"Balansda kifayət qədər pul yoxdur: {balans} AZN")
    return balans - mebleg

try:
    qaliq = pul_cixar(100, 150)
except BalansXetasi as e:
    print(e)
else:
    print(f"Qalıq: {qaliq} AZN")
```

**Nəticə:**

```
Balansda kifayət qədər pul yoxdur: 100 AZN
```

**Üstünlüyü: `except BalansXetasi` oxuyanda problemin nə olduğu dərhal bəlli olur.**

## **8. Debugging: `print` ilə izləmək**

**Debugging koddakı səhvi (bug) tapıb düzəltməkdir. Ən sadə üsul: dəyişənlərin dəyərini `print` ilə yoxlamaq.**

**Bu funksiya orta balı səhv hesablayır:**

```py
def orta_bal(ballar):
    cem = 0
    for bal in ballar:
        cem = bal
    return cem / len(ballar)

print(orta_bal([80, 90, 100]))    # 33.333... (gözlədiyimiz 90.0)
```

**Dövrün içinə `print` əlavə edirik:**

```py
def orta_bal(ballar):
    cem = 0
    for bal in ballar:
        cem = bal
        print(f"{bal=}, {cem=}")
    return cem / len(ballar)

orta_bal([80, 90, 100])
```

**Nəticə:**

```
bal=80, cem=80
bal=90, cem=90
bal=100, cem=100
```

**`cem` toplanmır, hər dəfə yenidən yazılır. Düzəlişi: `cem += bal`.**

## **9. `assert`**

**`assert` "bu şərt mütləq doğru olmalıdır" deməkdir. Şərt `True`-dursa heç nə baş vermir, `False`-dursa `AssertionError` yaranır.**

```py
assert 2 + 2 == 4                       # heç nə görünmür
assert 2 + 2 == 5, "Hesablama səhvdir"
# AssertionError: Hesablama səhvdir
```

### **Funksiyanı yoxlamaq (testlərə ilk addım)**

```py
def topla(a, b):
    return a + b

assert topla(2, 3) == 5
assert topla(-1, 1) == 0
assert topla(0, 0) == 0

print("Bütün yoxlamalar keçdi")
```

**Funksiyanı sonradan dəyişib səhv etsək, `assert` bunu dərhal göstərəcək. 16-cı dərsdə testləri daha ətraflı keçəcəyik.**

### **`assert` və `raise` fərqi**

* **`assert`: proqramçının öz kodunu yoxlaması üçündür**
* **`raise`: istifadəçidən və ya kənardan gələn yanlış məlumat üçündür**

**Vacib: proqram `python -O main.py` ilə işlədiləndə bütün `assert`-lər söndürülür. Ona görə istifadəçi məlumatını `assert` ilə yoxlamayın.**

## **Ümumi**

* **SyntaxError: yazılış səhvi, proqram işə düşmür. Runtime exception: icra zamanı yaranır.**
* **Əsas xətalar: `ValueError`, `TypeError`, `KeyError`, `IndexError`, `ZeroDivisionError`.**
* **Traceback aşağıdan yuxarı oxunur: əvvəl xətanın növü, sonra sətri.**
* **`try / except`: xətanı tutur. Konkret xətanın adını yazın, boş `except` işlətməyin.**
* **`else`: xəta olmayanda işləyir. `finally`: həmişə işləyir.**
* **`raise`: xətanı özümüz yaradırıq.**
* **Custom Exception: `class MenimXetam(Exception): pass`.**
* **Debugging: `print` ilə izləmək**
* **`assert`: kodu yoxlamaq üçündür, istifadəçi məlumatını yoxlamaq üçün deyil.**
