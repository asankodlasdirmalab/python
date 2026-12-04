# **Material \- Funksiyalar**

## **1\. Funksiya nədir?**

## **Tutaq ki, proqramda üç yerdə iki ədədin cəmini hesablayıb nəticəni göstərmək lazımdır:**

```py
print(5 + 3)
print(10 + 20)
print(7 + 1)
```

## **Bu sadə hal üçün problem deyil. Amma hesablama 20 sətirdən ibarət olsaydı, onu hər yerdə kopyalamaq lazım gələrdi. Bir yerdə səhv tapsaq, hər kopyanı ayrıca düzəltməli olardıq.**

## **Funksiya kod blokudur. Bir dəfə yazırıq, istədiyimiz qədər çağırırıq.**

```py
def salam():
    print("Salam!")
```

## **Biz artıq funksiyalardan istifadə etmişik. Məsələn:**

```py
print("Salam")        # print() funksiyası
len([1, 2, 3])        # len() funksiyası
input("Ad: ")         # input() funksiyası
random.randint(1, 6)  # randint() funksiyası
```

## ---

## **2\. `def`: funksiya yaratmaq və çağırmaq**

```py
def salam():
    print("Salam!")
    print("Xoş gəldiniz!")

salam()
salam()
```

## **Nəticə:**

```
Salam!
Xoş gəldiniz!
Salam!
Xoş gəldiniz!
```

## **Yazılışı:**

1. ## **`def` yazırıq** 

2. ## **funksiyanın adı (`salam`)**

3. ## **mötərizə `()`**

4. ## **iki nöqtə `:`**

5. ## **funksiyanın içindəki kod sağa çəkilmiş (indentation) şəkildə**

## **Vacib: Funksiya çağırarkən def yazmağa ehtiyac yoxdur**

## **Funksiya çağırılmazdan əvvəl yazılmalıdır:**

```py
salam()   # Salam
```

## **Adlandırma: dəyişənlər kimi kiçik hərflə, sözlər `_` ilə ayrılır, ad funksiyanın nə etdiyini göstərməlidir: `orta_bal`, `yas_yoxla`, `cem_tap`.**

## ---

## **3\. Parameter və Argument**

## **Funksiyaya məlumat vermək üçün mötərizənin içinə parameter yazırıq:**

```py
def salam(ad):
    print(f"Salam, {ad}!")

salam("Elnur")
salam("Aysel")
```

## **Nəticə:**

```
Salam, Elnur!
Salam, Aysel!
```

## 

## **Bir neçə parametr ola bilər:**

```py
def topla(a, b):
    print(a + b)

topla(5, 3)     # 8
topla(10, 20)   # 30
```

## **Argumentlər parametrlərə sıra ilə uyğunlaşdırılır (`a = 5`, `b = 3`). Sayı düz gəlməsə xəta olur:**

```py
topla(5)
# TypeError: topla() missing 1 required positional argument: 'b'

topla(1, 2, 3)
# TypeError: topla() takes 2 positional arguments but 3 were given
```

## ---

## **4\. `return` və void**

### **`return`: nəticəni geri qaytarır**

## **Yuxarıdakı `topla` nəticəni yalnız göstərdi. Nəticəni sonradan istifadə etmək üçün onu qaytarmaq lazımdır:**

```py
def topla(a, b):
    return a + b

netice = topla(5, 3)
print(netice)              # 8
print(topla(2, 3) * 10)    # 50
```

## **`return` funksiyanın nəticəsini çağırılan yerə göndərir. İndi `topla(5, 3)` ifadəsi `8` dəyəri kimi işləyir və onu dəyişənə yaza, başqa hesablamada işlədə bilərik.**

### **`print` ilə `return` fərqi**

```py
def topla_print(a, b):
    print(a + b)

def topla_return(a, b):
    return a + b

x = topla_print(2, 3)  # 5 
print(x) # None 

y = topla_return(2, 3)    # heç nə görünmür
print(y)           # 5
```

## 

### **`return` funksiyanı dərhal bitirir**

```py
def isare(eded):
    if eded > 0:
        return "müsbət"
    elif eded < 0:
        return "mənfi"
    return "sıfır"

print(isare(5))    # müsbət
print(isare(-3))   # mənfi
print(isare(0))    # sıfır
```

## **`return`\-dən sonra yazılan kod işləmir. Dövrün içində də işləyir (dərs 6-dakı yoxlama dövrü ilə):**

```py
def yas_al():
    while True:
        yas = int(input("Yaş: "))
        if 1 <= yas <= 100:
            return yas
        print("Yanlış yaş, yenidən daxil edin")

yasim = yas_al()
```

### **Bir neçə dəyər qaytarmaq**

## **Vergüllə yazsaq, Python onları tuple kimi qaytarır (Dərs 7). Unpacking ilə də açırıq:**

```py
def min_max(ededler):
    return min(ededler), max(ededler)

print(min_max([4, 9, 1, 7]))     # (1, 9)

kicik, boyuk = min_max([4, 9, 1, 7])
print(kicik, boyuk)              # 1 9
```

### **void: nəticə qaytarmayan funksiya**

## **Bəzi dillərdə (C, Java) heç nə qaytarmayan funksiyaya `void` deyilir. Python-da belə keyword yoxdur. `return`\-u olmayan funksiya avtomatik olaraq `None` qaytarır.**

```py
def salam(ad):
    print(f"Salam, {ad}!")     # return yoxdur

netice = salam("Elnur")
print(netice)                  # None
```

## **None-a oxşar funksiyalardan:`.append()`, `.sort()` mövcuddur**

## **5\. Default parametrlər \- İlkin təyin olunan**

## **Parametrə standart dəyər verə bilərik. Argument verilməsə, o dəyər istifadə olunacaq:**

```py
def salamla(ad, mesaj="Salam"):
    print(f"{mesaj}, {ad}!")

salamla("Elnur")        # Salam, Elnur!
salamla("Aysel", "Sabahın xeyir")  # Sabahın xeyir, Aysel!
```

## **Daha bir nümunə:**

```py
def qiymet_hesabla(mebleg, endirim=0):
    return mebleg - mebleg * endirim / 100

print(qiymet_hesabla(200))        # 200.0
print(qiymet_hesabla(200, 10))    # 180.0
```

## **Qayda: default dəyəri olan parametrlər həmişə sonda yazılır:**

```py
def f(a=1, b):    # SyntaxError 
    pass
def f(b, a=1):    # Düzgündür  
    pass
```

## ---

## **6\. Keyword (adlı) argumentlər**

## **Argumentləri parametrin adı ilə də verə bilərik. Onda sıra önəmli olmur:**

```py
def tanit(ad, yas, seher="Bakı"):
    print(f"{ad}, {yas} yaş, {seher}")

tanit("Elnur", 20)                     # Elnur, 20 yaş, Bakı
tanit(yas=20, ad="Elnur")              # sıra fərqli, nəticə eyni
tanit("Aysel", 19, seher="Gəncə")      # qarışıq istifadə
```

## **Qayda: sıra ilə (positional) verilən argumentlər əvvəl, adlı (keyword) olanlar sonra gəlməlidir.**

```py
tanit(ad="Leyla", 22, "Şəki")
# SyntaxError: positional argument follows keyword argument
```

## ---

## **7\. `*args`: istənilən sayda argument**

## **Bəzən neçə argument veriləcəyi bəlli olmur (məsələn, bir neçə balın cəmi). `*args` bütün əlavə argumentləri tuple kimi toplayır:**

```py
def cem(*ededler):
    print(ededler)
    return sum(ededler)

print(cem(1, 2, 3))      # (1, 2, 3) çap olunur, sonra 6
print(cem(5))            # (5,) çap olunur, sonra 5
print(cem())             # () çap olunur, sonra 0
```

## ---

## **8\. `**kwargs`: istənilən sayda keyword argument**

## **`**kwargs` adla verilən əlavə argumentləri dictionary kimi toplayır (Dərs 7):**

```py
def profil(**melumat):
    print(melumat)
    for acar, deyer in melumat.items():
        print(f"{acar}: {deyer}")

profil(ad="Elnur", yas=20, seher="Bakı")
```

## **Nəticə:**

```
{'ad': 'Elnur', 'yas': 20, 'seher': 'Bakı'}
ad: Elnur
yas: 20
seher: Bakı
```

### 

## **Parametrlərin sırası belə olmalıdır: normal → default → `*args` → `**kwargs`.**

```py
def goster(ad, *args, **kwargs):
    print(ad, args, kwargs)

goster("Elnur", 1, 2, seher="Bakı", yas=20)
# Elnur (1, 2) {'seher': 'Bakı', 'yas': 20}
```

## **9\. Scope: local və global**

## **Scope dəyişənin "görünmə sahəsidir".**

## **Funksiyanın içində yaradılan dəyişən yalnız həmin funksiyanın içində görünür və funksiya bitəndə yox olur:**

```py
def f():
    x = 10
    print(x)     
f()
print(x)          # NameError: name 'x' is not defined
```

## **Parametrlər də local dəyişəndir.**

### **Global dəyişən**

## **Funksiyanın xaricində yaradılan dəyişən hər yerdən əlçatan ola bilir:**

```py
mektеb = "Məktəb 5"        

def goster():
    print(mektеb)          

goster()
```

### **Eyni adlı local və global**

```py
ad = "Global"

def f():
    ad = "Lokal"       
    print(ad)

f()          # Lokal
print(ad)    # Global   ← dəyişmədi
```

## 

## **Digər bir nümunə**

```py
say = 0
def artir():
    global say
    say += 1
artir()
artir()
print(say)    # 2
```

## 

## ---

## **10\. Type hints \- Funksiyanın və parametrlərin tipini təyin etmək**

## **Parametrin və nəticənin hansı tipdə olmalı olduğunu göstərmək üçün** 

## **`:` və `->` işlədilir:**

```py
def topla(a: int, b: int) -> int:
    return a + b

def salamla(ad: str, mesaj: str = "Salam") -> str:
    return f"{mesaj}, {ad}!"

def orta(ballar: list[int]) -> float:
    return sum(ballar) / len(ballar)

def goster(ad: str) -> None:       # void funksiya: None
    print(ad)
```

* ## **`a: int` parametrin tipidir.**

* ## **`-> int` funksiyanın qaytardığı tipdir.**

* ## **`-> None` heç nə qaytarmayan funksiya deməkdir.**

* ## **Default ilə birlikdə: `mesaj: str = "Salam"`.**

* ## **Dəyişən üçün də olur: `yas: int = 20`.**

## **Type hint yalnız görünün üçündür,  səhv tip yazanda error vermir:**

```py
def topla(a: int, b: int) -> int:
    return a + b

print(topla("Sa", "lam"))    # Salam   ← xəta vermir!
```

## **Type hints nə üçün lazımdır?**

* ## **Funksiyanın nə iş gördüyünü dəqiq təyin etmək üçün.**

* ## **VS Code səhv tipləri xəbərdarlıqla göstərə bilir**

* ## **`mypy` kimi alətlər kodu işə salmadan tipləri yoxlayır.**

## 

## 

## **11\. Recursion (rekursiya)**

## **Rekursiya funksiyanın özünü çağırmasıdır.**

## **Əgər rekursiv funksiyalar düzgün qurulmasa sonsuz kod yaranacaq**

## **Hər rekursiv funksiyada iki hissə olmalıdır:**

1. ## **Yenidən çağırmaq nöqtəsi \- recursive case**

2. ## **Bitirmə nöqtəsi \- base case**

### **Geri sayım**

```py
def say(n):
    if n == 0:                # bitirmək
        print("Bitdi!")
        return
    print(n)
    say(n - 1)                # yenidən çağırmaq

say(3)
```

## **Nəticə: `3`, `2`, `1`, `Bitdi!`**

## **Nümunə: faktorial rəqəmlər**

## **`5! = 5 × 4 × 3 × 2 × 1 = 120`.** 

```py
def faktorial(n):
    if n <= 1:                       # base case
        return 1
    return n * faktorial(n - 1)      # recursive case

print(faktorial(5))    # 120
```

## **Kompüter bunu belə icra edir:**

```
faktorial(4)
= 4 * faktorial(3)
= 4 * (3 * faktorial(2))
= 4 * (3 * (2 * faktorial(1)))
= 4 * (3 * (2 * 1))      
= 24
```

### **Fibonaççi**

## **Ardıcıllıq: `0, 1, 1, 2, 3, 5, 8, 13, ...` (hər ədəd əvvəlki ikisinin cəmidir).**

```py
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)

print(fib(6))    # 8
```

## 

## **Ümumi**

* ## **Funksiya: ada verilmiş, təkrar istifadə olunan kod bloku. `def ad(parametrlər):` ilə yaranır, `ad(argumentlər)` ilə çağırılır.**

* ## **Parameter: tərifdəki ad, argument: çağırışdakı real dəyər.**

* ## **`return`: nəticəni qaytarır və funksiyanı bitirir. `return` olmasa funksiya `None` qaytarır (void).**

* ## **Default: `def f(a, b=10)`, default-lar sonda gəlir. List kimi mutable default verməyin.**

* ## **Keyword argument: `f(b=5, a=2)`, sıra önəmli deyil.**

* ## **`*args`: əlavə positional argumentlər, funksiya içində tuple.**

* ## **`**kwargs`: əlavə adlı argumentlər, funksiya içində dictionary.**

* ## **Scope: funksiya içindəki dəyişən local-dır. Global-ı dəyişmək üçün `global` lazımdır, amma parametr və `return` daha təmiz yoldur.**

* ## **Type hints: `def f(a: int) -> str`, oxunaqlıq və redaktor üçündür, icra zamanı yoxlanmır.**

* ## **Rekursiya: funksiya özünü çağırır. Base case və recursive case lazımdır, yoxsa `RecursionError`.**

