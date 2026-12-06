# Tapşırıqlar - Tuple, Set və Dictionary

> ### 📖[ MATERIAL](./readme.md)

#### Tapşırıqlar

1. iki rəqəm elementi olan tuple yaradın

   * tuple-ı terminalda göstərin
2. `seher_melumati = ("Bakı", 2300000, "Azərbaycan")` verilib.

   * unpacking ilə `ad`, `eheli`, `olke` dəyişənləri yaradın
   * f-string ilə yuxarıdakı dəyişənlərdən `Azərbaycan əhalisi 2300000-dir` yaradın
3. `seherler = ("Bakı", "Gəncə", "Sumqayıt")` tuple-ı verilib.

   * `seherler[0] = "Şəki"` dəyişdirməyə çalışan, çıxan errora baxın
   * Bu problemi həll etmək üçün tuple-ı listə çevirin a = list(seherler)
4. `Şəhərlərdən ibarət set yaradın "Bakı", "Gəncə", "Bakı", "Şəki", "Gəncə", "Lənkəran", "Bakı"]`

   * Şəhərlər listini terminalda göstərin
   * neçə unikal şəhər olduğunu göstərin
5. `a = {"Bakı", "Gəncə", "Şəki"}` və `b = {"Şəki", "Lənkəran", "Gəncə", "Naxçıvan"}` set-ləri verilib.

   * a və b-ni birləşdirin, kəsişdirin və fərqinin nəticələrini ayrı-ayrı terminalda göstərin | &  - > ^
6. `gezdiyim_seherler = {"Bakı", "Gəncə"}` set-i verilib.

   * `.add()` ilə `"Şəki"` əlavə edin
   * `"Bakı"`-nı yenidən əlavə edin və nəticəyə baxın
   * `.remove()` ilə `"Gəncə"`-ni silin
7. `telebe = {"ad": "Elnur", "yas": 20, "seher": "Bakı"}` dictionary-si verilib.

   * `ad` və `seher` dəyərlərini ayrıca terminalda göstərin
   * adı sonradan dəyişdirib başqa ad yazın
8. Yuxarıda telebe dict-inə aşağıdakıları tətbiq edin:

   * `"telefon"` açarını əlavə edin
   * `"yas"` dəyərini `21` edin
   * `"seher"` açarını `del` ilə silin
   * `.pop("telefon")` ilə silib silinən dəyəri göstərin
9. `telebe = {"ad": "Aysel", "yas": 19}` verilib.

   * `telebe["telefon"]` və `telebe.get("telefon")` yoxlayın hansında error gəlir
   * `telebe.get("telefon", "Qeyd olunmayıb")` funksiyasını çağırın və cavaba baxın
10. `eheli = {"Bakı": 2300000, "Gəncə": 335000, "Sumqayıt": 345000, "Şəki": 63000}` verilib.

    * `for` ilə `.values()` istifadə edib bütün şəhərləri əhali sayını göstərin
    * ümumi əhalini tapın
    * ən çox əhalisi olan sayı tapın
11. `ballar = {"Elnur": 85, "Aysel": 92, "Vüqar": 48, "Leyla": 70}` verilib.

    * `for` və `.items()` ilə hər tələbənin adını və balını göstərin
    * orta balı tapın
    * bal `50`-dən azdırsa adın yanına `"kəsildi"` yazın
