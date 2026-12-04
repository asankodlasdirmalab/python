### Ev Tapşırıqlar - Python Dərs 6: Dövrlər (for və while)

#### Tapşırıqlar

1. `qiymetler = [12.5, 3.2, 45.0, 7.8, 19.9, 2.5]` alış-veriş səbətinin qiymətləri verilib.

   * `for` ilə ümumi məbləği tapın
   * `enumerate()` ilə ən bahalı məhsulun sıra nömrəsini tapıb göstərin: `Ən bahalı məhsul: 3-cü (45.0 AZN)`
2. İç-içə `for` ilə `1`-dən `5`-ə qədər bütün vurma cədvəlini göstərin. Məs. `3 x 4 = 12`. Hər vuruq qrupu bitəndə boş sətir buraxılsın.
3. `soz = "ata"`

   * bu sözün palindrom olub-olmadığını tapın
4. **Parol yoxlaması (3 cəhd):**

   * düzgün parol `"python123"`
   * `while` istifadə edin
   * hər səhv cəhddə `Səhvdir, 2 cəhdiniz qaldı` yazılsın
   * 3 cəhd bitibsə `"Hesab bloklandı"`, düzgün daxil edilibsə `"Giriş uğurludur"` göstərin
5. **Mini ATM:** `balans = 500` verilib.

   * `while True` ilə menyu göstərin: `1` Balans, `2` Pul çıxarma, `3` Pul əlavə etmə, `4` Çıxış
   * seçimi `match-case` ilə idarə edin
   * Pul çıxarda balansdan pul silinsin və yeni balansı göstərin. Əgər istənilən məbləğ balans çoxdursa, "kifayət qədər pul yoxdur" yazılsın
   * Pul əlavə edəndə balansa pul əlavə etsin və balansı göstərsin
   * Menyuya qayıtma xüsusiyyəti yaradın
   * hər əməliyyatdan sonra yeni balans göstərilsin
   * `4` seçiləndə dövr bitsin (`break`)
6. `emeliyyatlar = [150, -40, 200, -75, 300, -120]` verilib

   * `gelirler` və `xercler` adlı boş listlər yaradın
   * `for` ilə müsbət ədədlər `gelirler`, mənfi ədədləri isə `xercler` listinə əlavə edin (xərcləri müsbət edin `abs()`)
   * ümumi gəlir, ümumi xərc və xalis balansı göstərin
   * balans `500`-dən azdırsa `"Balans aşağıdır"` yazılsın
7. **Daş-Qayçı-Kağız (3 raund):**

   * `secimler = ["daş", "qayçı", "kağız"]` listi verilib
   * `for` ilə 3 round olsun, hər dəfə kompüterin seçimini `random.choice()` ilə edin
   * istifadəçi seçimi isə `input()` ilə daxil edin, yanlış cavabdırsa düzgün olana qədər təkrar soruşun (`while`)
   * hər raundun qalibini göstərin
   * sonda ümumi hesabı və qalibi göstərin
