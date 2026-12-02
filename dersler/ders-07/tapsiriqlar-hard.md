### Python Dərs 7: Tuple, Set və Dictionary

#### Tapşırıqlar

1. İki dərsə yazılan tələbələr verilib:

   python

   ```python
   python = {"Elnur", "Aysel", "Vüqar", "Leyla", "Orxan"}
   js = {"Aysel", "Leyla", "Nigar", "Tural"}
   hamisi = {"Elnur", "Aysel", "Vüqar", "Leyla", "Orxan", "Nigar", "Tural", "Kamran"}
   ```
   * hər iki dərsə yazılanları tapın
   * yalnız Python-a yazılanları tapın
   * ən azı bir dərsə yazılanların sayını göstərin
   * heç bir dərsə yazılmayanları tapın
   * yalnız birinə yazılanları (`^`) göstərin
2. `tercumeli_sozler = {"salam": "hello", "dünya": "world", "kitab": "book", "mən": "I", "oxuyuram": "read"}` verilib.

   * `cumle="Salam Mən Kitab Oxuyuram"` bunu kodunuza əlavə edin
   * `for` ilə cumle-ni tərcümə edin
3. jurnal dict verilib:

   python

   ```python
   jurnal = {
       "Elnur": {"riyaziyyat": 85, "fizika": 70, "tarix": 90},
       "Aysel": {"riyaziyyat": 95, "fizika": 88, "tarix": 75},
       "Vüqar": {"riyaziyyat": 60, "fizika": 45, "tarix": 55}
   }
   ```
   * hər tələbənin orta balını tapıb göstərin
   * ən yüksək orta bala sahib tələbəni göstərin
   * hər fənn üzrə sinfin orta balını tapın
   * `Vüqar`-ın `"fizika"` balını `65` edin və yeni orta balını yenidən göstərin
4. **Giriş sistemi:** `istifadeciler = {"elnur": "1234", "aysel": "abcd", "leyla": "pass99"}` verilib.

   * `while` ilə loop edin
   * input ilə username və password alın
   * uğurlu girişdə `Xoş gəldiniz, Elnur!`, `3` cəhd bitəndə `"Hesab bloklandı"` göstərin
5. **Paytaxt oyunu:** `paytaxtlar = {"Azərbaycan": "Bakı", "Türkiyə": "Ankara", "Gürcüstan": "Tbilisi", "Fransa": "Paris", "İtaliya": "Roma"}` verilib.

   * Oyun 5 round olacaq (`while a < 5`)
   * Hər dövrdə random bir ölkə seçilməlidir (`random.choice()`)
   * Və oyunçuya sual verilməlidir: bu ölkənin paytaxtı hansıdır?
   * Cavabı input ilə götürün və doğru olub olmadığına baxın
   * düzgündürsə xal artırın və tapdınız yazın, səhvdirsə sadəcə düzgün cavabı göstərin
   * sonda `Nəticə: 3/5` göstərin, `4`-dən çoxdursa `"Əla!"`, `2`-dən azdırsa `"Yenidən cəhd edin"` yazın
6. **Alış-veriş səbəti:**

   python

   ```python
   qiymetler = {"çörək": 0.8, "süd": 1.9, "pendir": 7.5, "yumurta": 3.2}
   sebet = [("çörək", 3), ("pendir", 1), ("süd", 2), ("şokolad", 4), ("yumurta", 1)]
   ```
   * səbətdəki məhsulların bir-bir qiymətlərini və daha sonra ümumi məbləği göstərin
