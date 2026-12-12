# Sərbəst Tapşırıqlar - Funksiyalar

> ### 📖[ MATERIAL](./readme.md)

#### Tapşırıqlar

* **Tələbə hesabatı:** üç funksiya yazın.

  * `orta_bal(ballar)`: siyahının ortasını qaytarsın, siyahı boşdursa `0`
  * `qiymet(bal)`: `90` və yuxarı `"Əla"`, `70` və yuxarı `"Yaxşı"`, `50` və yuxarı `"Kafi"`, qalanı `"Qeyri-kafi"` qaytarsın
  * `hesabat(ad, *ballar, fen="Riyaziyyat")`: yuxarıdakı iki funksiyadan istifadə edib göstərsin: `Elnur | Riyaziyyat | Orta: 85.0 `
* **Palindrom:** `palindrom_mu(metn)` funksiyası yazın.

  * Sözün palindrom olub olmadığını yoxluyun
* Sözləri sayan funksiya yaradın**. `sozSay(metn)`**
* Hərfləri sayan funksiya yaradın. `herfSay(metn`
* **Kalkulyator:** `hesabla(a, b, emel)` funksiyası yazın.

  * `match-case` ilə `+`, `-`, `*`, `/` əməliyyatlarını idarə etsin
  * sıfıra bölmədə və yanlış əməliyyatda `None` qaytarsın
  * ayrıca `while True` menyusu yazın: istifadəçi ədədlər və əməliyyatı daxil edir, `None` gələndə `"Xəta"` göstərilsin, `"q"` yazılanda proqram bitsin
* **Parol yoxlayıcı:** `parol_yoxla(parol)` funksiyası yazın.

  * pozulan qaydaların siyahısını qaytarsın
  * qaydalar: uzunluq `8`-dən az olmamalıdır, boşluq olmamalıdır, ən azı bir böyük hərf olmalıdır, ən azı bir kiçik hərf olmalıdır
  * boş siyahı (`not siyahi`) parolun düzgün olduğunu göstərir
  * `input()` ilə parol alın, düzgün olana qədər pozulan qaydaları göstərərək təkrar soruşun
* **`*args` ilə statistika:**

  * `en_boyuk(*ededler)`: `max()` istifadə etmədən ən böyük ədədi qaytarsın, heç nə verilməyibsə `None`
  * `orta(*ededler)`: ədədlərin ortasını qaytarsın
  * `en_boyuk(4, 9, 2)`, `orta(85, 92, 78)` və boş çağırışları yoxlayın
* **Fibonaççi:** `fib(n)` rekursiv funksiyası yazın (`fib(0) = 0`, `fib(1) = 1`).

  * ilk 10 ədədi `for` ilə göstərin
  * eyni funksiyanı dövrlə (`fib_dovr(n)`) da yazın və nəticələri müqayisə edin
  * `fib(35)` ilə `fib_dovr(35)` çağırın, hansının yavaş olduğuna baxın və səbəbini şərh ilə yazın
* **Anbar proqramı:** `anbar = {"çörək": 20, "süd": 15, "pendir": 8}` verilib.

  * `goster(anbar)`: anbarı göstərsin
  * `elave_et(anbar, mehsul, say=1)`: məhsul varsa miqdarı artırsın, yoxdursa əlavə etsin (`.get()` ilə)
  * `sat(anbar, mehsul, say)`: kifayət qədər varsa azaltsın və `True`, yoxdursa və ya çatmırsa `False` qaytarsın; miqdar `0` olanda məhsul silinsin
  * `while True` menyusu ilə birləşdirin
  * qeyd: funksiyalar dictionary-ni `return` etmədən dəyişir, bunun səbəbini şərh ilə yazın (mutable)
* `tekrarMetn(soz, n)` funksiyası yazın.

  * sozu `n` sayı dəfə ekranda göstərin
  * `n == 0` olanda dayansın
  * `tekrarMetn("Salam", 3)` ilə çağırın
* `say(n)` funksiyası yazın. `1`-dən `n`-ə qədər ədədləri artan sırada göstərsin.

  * `say(5)` nəticəsi: `1 2 3 4 5`
* `cem(n)` funksiyası yaradın. `1 + 2 + ... + n` cəmini hesablayıb versin

  * `cem(5)` nəticəsi `15` olmalıdır
* `tersineSoz(soz)` funksiyası yazın. Sözü tərsinə çevirib qaytarsın .

  * `tersineSoz("Python")` nəticəsi `nohtyP` olmalıdır
