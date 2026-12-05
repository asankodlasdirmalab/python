<style>
  body, .markdown-body {
    background-color: #0d1117 !important;
    color: #e6edf3 !important;
  }
  a {
    color: #58a6ff !important;
  }
  pre, code {
    background-color: #161b22 !important;
    color: #e6edf3 !important;
  }
  table, th, td {
    border-color: #30363d !important;
    background-color: #0d1117 !important;
  }
  blockquote {
    background-color: #161b22 !important;
    border-left: 4px solid #58a6ff !important;
    padding: 8px 12px !important;
  }
</style>

<a href="https://github.com/kiboflaglet" target="_blank">
  <img align="right" src="https://github.com/kiboflaglet.png" width="52" height="52" alt="GitHub Profil" style="border-radius: 50%;" />
</a>

# Material - Dəyişənlər, data tipləri, input() və operatorlar

> ### 📝 [👉 TAPŞIRIQLARA KEÇİD ET (tapsiriqlar.md) ➔](./tapsiriqlar.md)

---

### 📚 Mündəricat (Səhifə içi keçid)

* [**1. Dəyişən nədir?**](#1-dəyişən-nədir)
* [**2. Dəyişən adlandırma qaydaları**](#2-dəyişən-adlandırma-qaydaları)
* [**3. Data tipləri**](#3-data-tipləri)
* [**4. Type conversion (tipi çevirmək)**](#4-type-conversion-tipi-çevirmək)
* [**5. `input()`: istifadəçidən məlumat almaq**](#5-input-istifadəçidən-məlumat-almaq)
* [**6. Riyazi operatorlar**](#6-riyazi-operatorlar)
* [**7. Təyinat operatorları**](#7-təyinat-operatorları---)
* [**8. `round()` funksiyası**](#8-round-funksiyası)
* [**Ümumi Xülasə**](#ümumi)

---

## 1. Dəyişən nədir?

Məlumatları yadda saxlamaq və sonra istifadə etmək üçün **dəyişən (variable)** lazımdır.

**Dəyişən** dəyəri yaddaşda saxlayan və ada malik "qutudur".

```python
ad = "Elnur"
yas = 20
boy = 1.75

print(ad)
print(yas)
print(boy)
```

Nəticə:

```
Elnur
20
1.75
```

Yazılışı: `dəyişən_adı = dəyər`. Buradakı **bərabər** işarəsi təyinetmə operatorudur və sağdakı **dəyəri** soldakı dəyişənə mənimsətmək üçündür.

**Real həyatdan nümunə:** qutunun üstünə nəsə bir ad ya da etiket yapışdırırıq. Daha sonra həmin qutunu o etiketə görə tapırıq.

### Dəyişənin dəyərini dəyişmək

Dəyişən adından göründüyü kimi, içindəki dəyəri sonradan dəyişdirilə bilər:

```python
yas = 20
print(yas)    # 20

yas = 21
print(yas)    # 21

yas = yas + 1
print(yas)    # 22
```

`yas = yas + 1` — "`yas`-ın indiki qiymətinə 1 əlavə et və nəticəni yenidən `yas`-a təyin et".

### Bir neçə dəyişən bir sətirdə

```python
a, b, c = 10, 20, 30
print(a, b, c)      # 10 20 30

x = y = 0           # hamısına eyni dəyər
print(x, y)         # 0 0
```

`print()`-də vergüllə bir neçə dəyəri yan-yana göstərmək olar, aralarına avtomatik boşluq qoyulur:

```python
yas = 20
print("Yaşım:", yas)    # Yaşım: 20
```

## 2. Dəyişən adlandırma qaydaları

### Məcburi qaydalar (pozsaq xəta olur)

| Qayda                                       | ✅ Düzgün            | ❌ Yanlış            |
| :------------------------------------------ | :--------------------- | :--------------------- |
| Hərf və ya `_` ilə başlamalıdır     | `ad`, `_gizli`     | `2ad`                |
| Yalnız hərf, rəqəm və `_` ola bilər | `ad2`, `seher_adi` | `seher-adi`, `ad$` |
| Boşluq ola bilməz                         | `seher_adi`          | `seher adi`          |

```python
2ad = "Elnur"       # SyntaxError
seher adi = "Bakı"  # SyntaxError
class = 5           # SyntaxError (Çünki class sözü xüsusi sözdür (keyword))
```

### Keyword-lər (açar sözlər)

Python-da işlədilən bəzi kodlardır və onları dəyişən adı kimi işlətmək olmaz:

```
if  else  elif  for  while  break  continue
def  return  class  import  from
and  or  not  in  is
True  False  None
```

Bu sözləri sonrakı dərslərdə öyrənəcəyik.

### snake_case

Python-da dəyişən adları **kiçik hərflə** yazılır, sözlər `_` ilə ayrılır. Buna **snake_case** deyilir.

```python
telebe_adi = "Aysel"      # ✅ snake_case
orta_bal = 85.5           # ✅
telebeAdi = "Aysel"       # ⚠️ camelCase, Python-da qəbul olunmur
TelebeAdi = "Aysel"       # ⚠️ PascalCase, başqa məqsəd üçündür
```

### Yaxşı ad seçmək

```python
x = 20          # ❌ x nədir?
yas = 20        # ✅ aydındır
temperatur = 36.6
mehsul_qiymeti = 12.5
```

Qayda: ad dəyişənin içindəkini izah etməlidir. Çox qısa (`a`, `x`) adlar yalnız qısa riyazi nümunələrdə yaxşıdır.

**Azərbaycan hərfləri haqqında:** Python `şeher`, `yaş` kimi adlara icazə verir, amma bunlardan qaçmaq məsləhətdir (`seher`, `yas`). Çünki hər klaviaturada və hər komandada bu hərflər rahat yazılmır.

## 3. Data tipləri

Hər dəyərin **tipi** var. Tip dəyərin nə olduğunu və onunla nə edə biləcəyimizi müəyyən edir.

| Tip       | Nə saxlayır?       | Nümunə                        |
| :-------- | :------------------- | :------------------------------ |
| `int`   | tam ədəd           | `5`, `-12`, `0`, `1000` |
| `float` | kəsr ədəd (onluq) | `3.14`, `-0.5`, `2.0`     |
| `str`   | mətn (string)       | `"Salam"`, `'Python'`       |

> **QEYD:** String dəyərlər həmişə DIRNAQDA `""` yazılmalıdır. Ancaq dəyişən adları DIRNAQSIZ yazılmalıdır.

### `type()` funksiyası

Dəyərin tipini göstərir:

```python
print(type(5))          # <class 'int'>
print(type(3.14))       # <class 'float'>
print(type("Salam"))    # <class 'str'>

yas = 20
print(type(yas))        # <class 'int'>
```

### Qeydlər

- Kəsr ədədlərdə **nöqtə** yazılır, vergül yox: `3.14` (vergül `print`-də ayırıcıdır).
- `5` ilə `5.0` fərqlidir: birincisi `int`, ikincisi `float`.
- Mətn **dırnaq** içində yazılır, tək (`'...'`) və ya cüt (`"..."`) dırnaq olar, amma başlayan və bitən eyni olmalıdır.

### `25` ilə `"25"` fərqi

```python
a = 25        # int, ədəd
b = "25"      # str, mətn (2 və 5 simvolu)

print(type(a))    # <class 'int'>
print(type(b))    # <class 'str'>

print(a + 1)      # 26
print(b + 1)      # TypeError
```

Ekranda eyni görünür, amma birincisi ilə **hesablama** aparmaq olar, ikincisi isə sadəcə mətndir.

## 4. Type conversion (tipi çevirmək)

Bir tipdən digərinə çevirmək üçün funksiyalar var:

| Funksiya     | Nə edir?               |
| :----------- | :---------------------- |
| `int(x)`   | tam ədədə çevirir   |
| `float(x)` | kəsr ədədə çevirir |
| `str(x)`   | mətnə çevirir        |

```python
print(int("150"))       # 150
print(float("3.14"))    # 3.14
print(str(100))         # "100" (ekranda 100 görünür, amma artıq mətndir)

print(float(5))         # 5.0
print(int(7.0))         # 7
```

### `int()` kəsr hissəni silir ancaq tam hissəni saxlayır (yuvarlaqlaşdırmır!)

```python
print(int(45.99))    # 45
print(int(7.9))      # 7
print(int(-7.9))     # -7
```

`int(45.99)` `46` yox, `45` verir. `int()` yalnız kəsr hissəni **atır**.

### Mətn rəqəm kimi görünmürsə xəta olur

```python
print(int("abc"))           # ValueError
print(int("3.14"))          # ValueError (kəsr mətni birbaşa int olmur)
print(int(float("3.14")))   # 3 (əvvəl float, sonra int)
```

### Çevirmə dəyişəni dəyişmir

```python
a = "150"
int(a)
print(type(a))    # <class 'str'>   ← hələ də mətn

a = int(a)        # nəticəni yenidən yazmaq lazımdır
print(type(a))    # <class 'int'>
```

## 5. `input()`: istifadəçidən məlumat almaq

Biz kodumuz terminalda çalışdırdıqda normalda bütün kodlar işlədikdən sonra proqram dayanır və sönür, ancaq `input()` istifadə etdikdə terminal gözləyir və biz ora nəsə yazıb Enter basmayana qədər kodun davamı ÇALIŞMAYACAQ:

```python
ad = input("Adınız: ") # Terminal bizdən cavab gözləyir
print("Salam,", ad)   # Enteri basdıqdan sonra növbəti sətir çalışır
```

Nümunə:

```
Adınız: Elnur
Salam, Elnur
```

Mötərizədəki mətn istifadəçiyə göstərilən mesajdır və inputun cavabına təsir etmir.

### Qeyd: `input()` həmişə `str` qaytarır

İstifadəçi `20` yazsa belə, nəticə **mətndir**:

```python
yas = input("Yaş: ")
print(type(yas))     # <class 'str'>
```

Ədəd lazımdırsa, onu rəqəmə çevirmək lazımdır:

```python
yas = int(input("Yaş: "))
print(type(yas))         # <class 'int'>
print(yas + 5)           # 25 (20 yazılıbsa)

boy = float(input("Boy (m): "))
```

Burada iki funksiya iç-içədir: əvvəl `input()` işləyir, onun nəticəsi `int()`-ə verilir.

### Əgər input rəqəmə çevrilməsə onda riyazi hesablama mümkün olmur

```python
a = input("1-ci ədəd: ")    # 2
b = input("2-ci ədəd: ")    # 3

print(a + b)                # 23   ← cəm yox, mətnlərin birləşməsi!
print(int(a) + int(b))      # 5    ← düzgün
```

Ədəd kimi toplamaq üçün əvvəlcə `int()` və ya `float()` ilə çevirmək lazımdır.

## 6. Riyazi operatorlar

| Operator | Ad          | Nümunə    | Nəticə               |
| :------- | :---------- | :---------- | :--------------------- |
| `+`    | toplama     | `10 + 3`  | `13`                 |
| `-`    | çıxma     | `10 - 3`  | `7`                  |
| `*`    | vurma       | `10 * 3`  | `30`                 |
| `/`    | bölmə     | `10 / 3`  | `3.3333333333333335` |
| `//`   | tam bölmə | `10 // 3` | `3`                  |
| `%`    | qalıq      | `10 % 3`  | `1`                  |
| `**`   | qüvvət    | `10 ** 3` | `1000`               |

```python
a = 17
b = 5

print(a + b)     # 22
print(a - b)     # 12
print(a * b)     # 85
print(a / b)     # 3.4
print(a // b)    # 3
print(a % b)     # 2
print(a ** b)    # 1419857
```

### `/` həmişə `float` qaytarır

```python
print(10 / 2)         # 5.0   (5 yox!)
print(7 / 2)          # 3.5
print(type(10 / 2))   # <class 'float'>
```

### `/` ilə `//` fərqi

- `/` adi bölmədir, kəsr hissə ilə birlikdə nəticə verir.
- `//` **tam bölmədir**, yalnız tam hissəni qaytarır.

```python
print(17 / 5)     # 3.4
print(17 // 5)    # 3
print(17 % 5)     # 2
```

`%` faiz işarəsi iki ədədin qalığını tapmaq üçündür. Məsələn 17-ni 5-ə böləndə 3 olur ancaq 2 qalıq qalır və bizə həmin 2-ni qaytarır:

```python
print((17 // 5) * 5 + 17 % 5)    # 17
```

`%` (qalıq) nə üçün lazımdır?

```python
print(10 % 2)     # 0   → cüt ədəd
print(7 % 2)      # 1   → tək ədəd
print(47 % 10)    # 7   → ədədin son rəqəmi
print(47 // 10)   # 4   → ədədin onluq rəqəmi
print(3 % 10)     # 3   (kiçik ədəd böyüyə bölünəndə qalıq özüdür)
```

Saniyəni saat/dəqiqə/saniyəyə çevirmək:

```python
saniye = 3725
saat = saniye // 3600
qalan = saniye % 3600
deqiqe = qalan // 60
san = qalan % 60
print(saat, "saat", deqiqe, "dəqiqə", san, "saniyə")
# 1 saat 2 dəqiqə 5 saniyə
```

### `**` qüvvət

```python
print(2 ** 8)      # 256
print(5 ** 2)      # 25
print(9 ** 0.5)    # 3.0   (0.5 qüvvət = kvadrat kök)
```

### Sıfıra bölmə

```python
print(10 / 0)     # ZeroDivisionError
print(10 // 0)    # ZeroDivisionError
print(10 % 0)     # ZeroDivisionError
```

### `int` və `float` qarışanda

Əməliyyatda ən azı biri `float`-dursa, nəticə `float` olur:

```python
print(5 + 3)       # 8
print(5 + 3.0)     # 8.0
print(2 * 2.5)     # 5.0
```

## 7. Təyinat operatorları (`+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`)

Dəyişənin qiymətini özünə əsaslanaraq dəyişmək üçün qısa yazılışdır.

```python
x = 10
x = x + 5      # uzun yazılış
x += 5         # qısa yazılış, eynidir
```

| Qısa       | Uzun           | `x = 10` olsa, nəticə |
| :---------- | :------------- | :------------------------ |
| `x += 5`  | `x = x + 5`  | `15`                    |
| `x -= 5`  | `x = x - 5`  | `5`                     |
| `x *= 5`  | `x = x * 5`  | `50`                    |
| `x /= 5`  | `x = x / 5`  | `2.0`                   |
| `x //= 3` | `x = x // 3` | `3`                     |
| `x %= 3`  | `x = x % 3`  | `1`                     |
| `x **= 2` | `x = x ** 2` | `100`                   |

Nümunə:

```python
balans = 500
balans += 200     # pul əlavə olundu
print(balans)     # 700
balans -= 150     # pul çıxarıldı
print(balans)     # 550
```

```python
print(2 + 3 * 4)       # 14   (əvvəl 3 * 4, sonra + 2)
print((2 + 3) * 4)     # 20   (mötərizə əvvəl işləyir)
print(2 + 3 * 4 ** 2)  # 50   (4 ** 2 = 16, 3 * 16 = 48, 2 + 48 = 50)
```

### Addım-addım nümunə

```python
print((10 + 5) * 2 - 8 / 4)
```

1. Mötərizə: `(10 + 5)` → `15`
2. Vurma və bölmə (soldan sağa): `15 * 2` → `30`, `8 / 4` → `2.0`
3. Çıxma: `30 - 2.0` → `28.0`

Nəticə: `28.0`

### Eyni səviyyədə soldan sağa

```python
print(10 - 3 - 2)     # 5   ((10 - 3) - 2)
print(20 / 5 * 2)     # 8.0 ((20 / 5) * 2, 20 / 10 yox!)
```

### `**` ilə mənfi ədəd

```python
print(-2 ** 2)       # -4   (əvvəl 2 ** 2 = 4, sonra mənfi)
print((-2) ** 2)     # 4
```

## 8. `round()` funksiyası

Ədədi yuvarlaqlaşdırır.

```python
print(round(3.7))          # 4
print(round(3.2))          # 3
print(round(3.14159, 2))   # 3.14   (2 onluq işarəyə qədər)
print(round(3.14159, 3))   # 3.142
```

İkinci parametr neçə onluq işarə saxlanılacağını bildirir.

### `round(2.5)` və `round(3.5)`

```python
print(round(2.5))    # 2
print(round(3.5))    # 4
print(round(4.5))    # 4
print(round(5.5))    # 6
```

Qaydadan gözlədiyimiz kimi `2.5 → 3` olmur. Python tam yarıya düşən ədədləri **ən yaxın cüt ədədə** yuvarlaqlayır (banker's rounding):

- `2.5` → `2` (cütdür)
- `3.5` → `4` (cütdür)
- `4.5` → `4` (cütdür)

### `round()` ilə `int()` fərqi

```python
print(int(45.99))      # 45   (kəsr atılır)
print(round(45.99))    # 46   (yuvarlaqlanır)
```

## Ümumi

- **Dəyişən:** dəyəri saxlayan ad. `=` təyinat deməkdir, sağdakı dəyər soldakı ada yazılır.
- **Adlandırma:** hərf və ya `_` ilə başlayır, boşluq və xüsusi simvol olmur, böyük-kiçik hərf fərqlidir, keyword olmur. Python-da **snake_case** istifadə olunur.
- **Tiplər:** `int` (tam), `float` (kəsr), `str` (mətn). Tipi `type()` göstərir.
- **Tip çevirmə:** `int()`, `float()`, `str()`. `int()` kəsr hissəni atır, yuvarlaqlamır.
- **`input()`:** istifadəçidən mətn alır, **həmişə `str`** qaytarır. Ədəd üçün `int()` / `float()`.
- **Operatorlar:** `+ - * / // % **`. `/` həmişə `float`, `//` tam hissə, `%` qalıq, `**` qüvvət.
- **Təyinat operatorları:** `+= -= *= /= //= %= **=`.
- **Precedence:** `()` → `**` → `* / // %` → `+ -`. Əmin deyilsinizsə mötərizə qoyun.
- **`round()`:** `round(x)` tam ədədə, `round(x, n)` `n` onluq işarəyə yuvarlaqlayır. Yarıya düşən ədədlər ən yaxın cüt ədədə gedir (`round(2.5)` → `2`).

---
