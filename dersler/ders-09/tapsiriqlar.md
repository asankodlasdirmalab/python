
# Tapşırıqlar - Xəta idarəetməsi və debugging

> ### [MATERIAL](./readme.md)

#### Tapşırıqlar

1. 5 fərqli runtime xətalaradan birin yaradın: `ValueError`, `TypeError`, `KeyError`, `IndexError`, `ZeroDivisionError`

   * kodu çalışdırın və traceback-də kod sətrini, nə baş verdiyinə baxın
   * Həmin xətanı düzəldin
2. Aşağıdakı kodu çalışdırın

   * xətanı düzəldin

   ```py
   def qiymet_al(mehsullar, ad):
       return mehsullar[ad]

   def cem_hesabla(mehsullar, secilmis):
       cem = 0
       for ad in secilmis:
           cem += qiymet_al(mehsullar, ad)
       return cem

   mehsullar = {"çörək": 1, "süd": 2, "pendir": 5}
   print(cem_hesabla(mehsullar, ["çörək", "süd", "yağ"]))
   ```
3. Aşağıdakı ifadələrdən hansı xəta verəcək? Əvvəlcə özünüz tapın, sonra çalışdıra bilərsiz (kodun qabağına kommentlə xətanı yaza bilərsiz)

   * `int("3.5")`
   * `"5" + 5`
   * `[10, 20, 30][3]`
   * `{"ad": "Elnur"}["Ad"]`
   * `10 // 0`
   * `"5" * 3`
   * `int("  42  ")`
   * `[10, 20, 30][-4]`
4. `eded_al(mesaj)` funksiyası yaradın, istifadəçi ədəd yazana qədər soruşsun.

   * hətta rəqəm string olsa belə xəta verməsin və desin yenidən cəhd edin
5. ZeroDivisionError üçün nümunə hazırlayın və error qarşısın alın
6. `telebeler = {"Elnur": 85, "Aysel": 92, "Leyla": 78}` verilib.

   * `telebeBaliGoster(ad)` funksiyası yaradın
   * Tələbənin adını və nə qədər bal yığdığını, yüksək (100-90), orta (89-70), aşağı (69-51) və ya kəsildiyini desin
   * əgər olmayan tələbə adı varsa ona belə tələbə yoxdur deyə cavab versin
7. Bankomat proqramı yazın (`balans = 200`).

   * input ilə çıxarmaq istənilən məbləği götürün
   * məbləğ balansdan böyükdürsə və ya ədəd deyilsə, uyğun mesaj göstərin
   * Bütün kodu try except də yazın, əgər uğurlu əməliyyatdırs `pulunuz götürün` yazılsın
   * və bütün hallarda `Kart geri qaytarıldı` yazılsın
8. Aşağıdakı kodların hər birində syntax xətası var. Hər birini ayrıca işlədin, xətanı tapın və düzəldin. (tapılan xətaları kommentdə yazın müəllimə göstərin)

   ```py
   ad = input("Adınız: ")
   if ad == "Elnur"
       print("Salam, Elnur!")
   ```
   ```py
   meyveler = ["alma", "armud", "gilas"
   print(meyveler)
   ```
   ```py
   def cem(a, b):
   return a + b

   print(cem(2, 3))
   ```
   ```py
   print("Qiymət: " 25)
   ```
   ```py
   yas = 20
   if yas = 20:
       print("Yaş 20-dir")
   ```
9. Aşağıdakı proqramda 5 runtime xətası var. Hamısını tapın və düzəldin (tapılan xətaları kommentdə yazın müəllimə göstərin)

   * balı olmayan tələbə proqramı dayandırmasın

   ```py
   telebeler = [
       {"ad": "Elnur", "ballar": [80, 90, 100]},
       {"ad": "Aysel", "ballar": [95, 85]},
       {"ad": "Leyla", "ballar": []},
   ]

   def orta_bal(ballar):
       return sum(ballar) / len(ballar)

   for telebe in telebeler:
       orta = orta_bal(telebe["ballar"])
       print("Tələbə: " + telebe["ad"] + ", orta bal: " + orta)

   yas = int("21 yaş")
   print("Elnurun sonuncu balı:", telebeler[0]["ballar"][3])
   print("Aysel:", telebeler[1]["soyad"])
   ```
10. Aşağıdakı funksiyalar xəta vermir, amma nəticə yanlışdır. Səhvi tapın və düzəldin. (tapılan xətaları kommentdə yazın müəllimə göstərin)

    ```py
    def orta(a, b, c):
        return a + b + c / 3

    print(orta(60, 90, 90))     # gözlənilən: 80.0
    ```
    ```py
    def cut_say(ededler):
        say = 0
        for eded in ededler:
            if eded % 2 == 0:
                say = 1
        return say

    print(cut_say([2, 4, 5, 6, 8]))     # gözlənilən: 4
    ```
    ```py
    def en_kicik(ededler):
        kicik = 0
        for eded in ededler:
            if eded < kicik:
                kicik = eded
        return kicik

    print(en_kicik([7, 3, 9, 5]))     # gözlənilən: 3
    ```
    ```py
    def endirimli_qiymet(qiymet, endirim):
        return qiymet - qiymet * endirim

    print(endirimli_qiymet(200, 20))     # gözlənilən: 160.0 (endirim faizlə verilir)
    ```
