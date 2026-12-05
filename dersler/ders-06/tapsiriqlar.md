# Tapşırıqlar -Dövrlər

> ### 📖[ MATERIAL](./readme.md)

### Tapşırıqlar

1. `seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki", "Lənkəran"]` listi verilib.

   * `for` ilə hər şəhəri ayrı sətirdə göstərin.
   * Həmin listi `enumerate()` ilə nömrələnmiş şəkildə göstərin: Məs. `1. Bakı`, `2. Gəncə` ... (nömrələmə 1-dən başlasın)
2. `temperaturlar = [12, 18, 7, -3, 15, 20]` verilib

   * for ilə ilk mənfi ədədi tapın və dövrü dayandırın (break)
3. `ededler = [3, 8, 15, 22, 7, 10, 41, 6]` listi verilib

   * yalnız **cüt** ədədləri göstərin (`continue`).
4. `range` istifadə edərək `0`-dan `4`-ə qədər ədədləri göstərin.
5. `range` ilə `1`-dən `10`-a qədər (10 daxil) ədədləri göstərin.
6. `5` in vurma cədvəlini for ilə hazırlayın (`1`-dən `10`-a qədər). məs.

   * `5 x 1 = 5`.
   * `5 x 2 = 10`. və s.
7. `mesafeler = [360, 30, 320, 280, 120]` listi verilib.

   * For ilə ümumi cəmi tapın
8. `while` ilə `1`-dən `5`-ə qədər ədədləri göstərin.
9. yas dəyişəni yaradın . Yaş `1` və `100` aralığında olmayana qədər `"Yanlış yaş, yenidən daxil edin"` yazıb təkrar soruşun.
10. `import random` və `random.randint(1, 9)` istifadə edərək random rəqəm yaradın.
11. `seherler = ["Bakı", "Gəncə", "Sumqayıt", "Şəki", "Lənkəran"]` listindən `random.choice()` ilə təsadüfi bir şəhər seçin və məsələn terminalda `"Mən Bakı ya gedəcəm"` yazılsın
12. **Doğru Şifrə tapmaq**

    * `sifre`  dəyişəni yaradın və ilkin olaraq boş string verin
    * düzgün şifrə dəyişəni yaradın və ona  `"python123"` təyin edin
    * while True dövrünü yaradın
    * Şifrəni tapana qədər sifrə dəyişəninə input() ilə şifrələri yoxlayın
    * Düzgün olanda `"Giriş uğurludur"` göstərin əks halda `"Yenidən cəhd edin!"` yazılsın
13. **Ədəd tapma oyunu:**

    * 1-10 arası random rəqəm yaradın (randint)
    * 5 şansınız var və həmin müddətdə rəqəm tapılmalıdır
    * Əgər yazdığımız rəqəm böyükdürsə, `rəqəm kiçikdir` kiçikdirsə `rəqəm böyükdür` yazılsın
    * While true və break-dən istifadə edin
14. `text = "4 8 15 16 23"` verilib

    * bu listi `.split()` ilə listə çevirin.
    * `for` ilə hər elementi `int()`-ə çevirin
    * bu listdəki ən böyük və ən kiçik ədədləri tapın

### Suallar

* Dövr (loop) nədir və proqramlaşdırmada nə üçün lazımdır?
* `for` dövrü list və string üzərində necə işləyir?
* `for x in "salam"` yazsaq `x` hər addımda nə olur?
* `range(5)` hansı ədədləri verir? `5` daxildirmi?
* `range(1, 10)` ilə `range(1, 11)` arasında fərq nədir?
* `range(start, stop, step)`-də hər parametr nə edir?
* `range(10, 0, -2)` hansı ədədləri verir?
* `enumerate()` nə üçün istifadə olunur? Onu `start=1` ilə necə yazırıq?
* `for i in range(len(a))` ilə `for x in a` arasında fərq nədir? Hansı hallarda indeks lazım olur?
* `break` nə edir? `continue` nə edir? Fərqi nədir?
* `for` ilə `while` arasında fərq nədir? Hansını nə vaxt seçərdiniz?
* Sayğac (counter) nədir? `i += 1` nə deməkdir?
* Sonsuz dövr (infinite loop) nədir? Onun qarşısını necə almaq olar?
* `while` dövründə sayğacı artırmağı unutsaq nə baş verər?
* `while True` nə vaxt istifadə olunur və ondan necə çıxırıq?
* `input()` ilə yoxlama dövrü nə üçündür? Niyə `while` istifadə edirik?
* `import` nə edir? `import random` yazdıqdan sonra `random.randint(1, 6)` nə qaytarır?
* Modul nədir? (Bir cümlə ilə izah edin.)
* `random.randint(1, 6)` ilə `random.choice(["a", "b"])` arasında fərq nədir?
