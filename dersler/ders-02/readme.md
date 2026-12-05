[
  ![GitHub Profil](https://github.com/asankodlasdirmalab.png)
](https://github.com/asankodlasdirmalab)

# Material - Dəyişənlər, data tipləri, input() və operatorlar

> ### [DƏRSİN TAPŞIRIQLARI  ➔](https://markdownpreviewlive.com/tapsiriqlar.md)

### Mövzular

* [**1. Dəyişən nədir?**](https://markdownpreviewlive.com/#1-d%C9%99yi%C5%9F%C9%99n-n%C9%99dir)
* [**2. Dəyişən adlandırma qaydaları**](https://markdownpreviewlive.com/#2-d%C9%99yi%C5%9F%C9%99n-adland%C4%B1rma-qaydalar%C4%B1)
* [**3. Data tipləri**](https://markdownpreviewlive.com/#3-data-tipl%C9%99ri)
* [**4. Type conversion (tipi çevirmək)**](https://markdownpreviewlive.com/#4-type-conversion-tipi-%C3%A7evirm%C9%99k)
* [**5. `input()`: istifadəçidən məlumat almaq**](https://markdownpreviewlive.com/#5-input-istifad%C9%99%C3%A7id%C9%99n-m%C9%99lumat-almaq)
* [**6. Riyazi operatorlar**](https://markdownpreviewlive.com/#6-riyazi-operatorlar)
* [**7. Təyinat operatorları**](https://markdownpreviewlive.com/#7-t%C9%99yinat-operatorlar%C4%B1---)
* [**8. `round()` funksiyası**](https://markdownpreviewlive.com/#8-round-funksiyas%C4%B1)
* [**Ümumi** ](https://markdownpreviewlive.com/#%C3%BCmumi)

## 1. Dəyişən nədir?

Məlumatları yadda saxlamaq və sonra istifadə etmək üçün **dəyişən (variable)** lazımdır.

**Dəyişən** dəyəri yaddaşda saxlayan və ada malik "qutudur".

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>ad </span><span class="token">=</span><span></span><span class="token">"Elnur"</span><span>
</span><span>yas </span><span class="token">=</span><span></span><span class="token">20</span><span>
</span><span>boy </span><span class="token">=</span><span></span><span class="token">1.75</span><span>
</span>
<span></span><span class="token">print</span><span class="token">(</span><span>ad</span><span class="token">)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>yas</span><span class="token">)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>boy</span><span class="token">)</span></code></div></div></pre>

Nəticə:

```
Elnur
20
1.75
```

Yazılışı: `dəyişən_adı = dəyər`. Buradakı **bərabər** işarəsi deməkdir təyinetmə operatorudur və sağdakı **dəyəri** soldakı dəyişənə mənismət üçündür.

**Real həyatdan nümunə:** qutunun üstünə nəsə bir ad yada etiket yapışdırırıq. Daha sonra həmin qutunu o etiketə görə tapırıq.

### Dəyişənin dəyərini dəyişmək

Dəyişən adından göründüyü kimi, içindəki dəyəri sonradan dəyişdirilə bilər:

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>yas </span><span class="token">=</span><span></span><span class="token">20</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>yas</span><span class="token">)</span><span></span><span class="token"># 20</span><span>
</span>
<span>yas </span><span class="token">=</span><span></span><span class="token">21</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>yas</span><span class="token">)</span><span></span><span class="token"># 21</span><span>
</span>
<span>yas </span><span class="token">=</span><span> yas </span><span class="token">+</span><span></span><span class="token">1</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>yas</span><span class="token">)</span><span></span><span class="token"># 22</span></code></div></div></pre>

`yas = yas + 1` "`yas`-ın indiki qiymətinə 1 əlavə et və nəticəni yenidən `yas`-a təyin et".

### Bir neçə dəyişən bir sətirdə

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>a</span><span class="token">,</span><span> b</span><span class="token">,</span><span> c </span><span class="token">=</span><span></span><span class="token">10</span><span class="token">,</span><span></span><span class="token">20</span><span class="token">,</span><span></span><span class="token">30</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>a</span><span class="token">,</span><span> b</span><span class="token">,</span><span> c</span><span class="token">)</span><span></span><span class="token"># 10 20 30</span><span>
</span>
<span>x </span><span class="token">=</span><span> y </span><span class="token">=</span><span></span><span class="token">0</span><span></span><span class="token"># hamısına eyni dəyər</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>x</span><span class="token">,</span><span> y</span><span class="token">)</span><span></span><span class="token"># 0 0</span></code></div></div></pre>

`print()`-də vergüllə bir neçə dəyəri yan-yana göstərmək olar, aralarına avtomatik boşluq qoyulur:

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>yas </span><span class="token">=</span><span></span><span class="token">20</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">"Yaşım:"</span><span class="token">,</span><span> yas</span><span class="token">)</span><span></span><span class="token"># Yaşım: 20</span></code></div></div></pre>

## 2. Dəyişən adlandırma qaydaları

### Məcburi qaydalar (pozsaq xəta olur)

| Qayda                                      | ✅ Düzgün           | ❌ Yanlış           |
| ------------------------------------------ | --------------------- | --------------------- |
| Hərf və ya `_`ilə başlamalıdır     | `ad`,`_gizli`     | `2ad`               |
| Yalnız hərf, rəqəm və `_`ola bilər | `ad2`,`seher_adi` | `seher-adi`,`ad$` |
| Boşluq ola bilməz                        | `seher_adi`         | `seher adi`         |

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>2ad </span><span class="token">=</span><span></span><span class="token">"Elnur"</span><span></span><span class="token"># SyntaxError</span><span>
</span><span>seher adi </span><span class="token">=</span><span></span><span class="token">"Bakı"</span><span></span><span class="token"># SyntaxError</span><span>
</span><span></span><span class="token">class</span><span></span><span class="token">=</span><span></span><span class="token">5</span><span></span><span class="token"># SyntaxError (Çünki class sözü xüsusi sözdür (keyword))</span></code></div></div></pre>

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

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>telebe_adi </span><span class="token">=</span><span></span><span class="token">"Aysel"</span><span></span><span class="token"># ✅ snake_case</span><span>
</span><span>orta_bal </span><span class="token">=</span><span></span><span class="token">85.5</span><span></span><span class="token"># ✅</span><span>
</span><span>telebeAdi </span><span class="token">=</span><span></span><span class="token">"Aysel"</span><span></span><span class="token"># ⚠️ camelCase, Python-da qəbul olunmur</span><span>
</span><span>TelebeAdi </span><span class="token">=</span><span></span><span class="token">"Aysel"</span><span></span><span class="token"># ⚠️ PascalCase, başqa məqsəd üçündür</span></code></div></div></pre>

### Yaxşı ad seçmək

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>x </span><span class="token">=</span><span></span><span class="token">20</span><span></span><span class="token"># ❌ x nədir?</span><span>
</span><span>yas </span><span class="token">=</span><span></span><span class="token">20</span><span></span><span class="token"># ✅ aydındır</span><span>
</span><span>temperatur </span><span class="token">=</span><span></span><span class="token">36.6</span><span>
</span><span>mehsul_qiymeti </span><span class="token">=</span><span></span><span class="token">12.5</span></code></div></div></pre>

Qayda: ad dəyişənin içindəkini izah etməlidir. Çox qısa (`a`, `x`) adlar yalnız qısa riyazi nümunələrdə yaxşıdır.

**Azərbaycan hərfləri haqqında:** Python `şeher`, `yaş` kimi adlara icazə verir, amma bunlardan qaçmaq məsləhətdir (`seher`, `yas`). Çünki hər klaviaturada və hər komandada bu hərflər rahat yazılmır.

## 3. Data tipləri

Hər dəyərin **tipi** var. Tip dəyərin nə olduğunu və onunla nə edə biləcəyimizi müəyyən edir.

| Tip       | Nə saxlayır?       | Nümunə                     |
| --------- | -------------------- | ---------------------------- |
| `int`   | tam ədəd           | `5`,`-12`,`0`,`1000` |
| `float` | kəsr ədəd (onluq) | `3.14`,`-0.5`,`2.0`    |
| `str`   | mətn (string)       | `"Salam"`,`'Python'`     |

QEYD: String dəyərlər həmişə DIRNAQDA `""` yazılmalıdır. Ancaq dəyişən adları DIRNAQSIZ yazılmalıdır

### `type()` funksiyası

Dəyərin tipini göstərir:

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span class="token">5</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'int'></span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span class="token">3.14</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'float'></span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span class="token">"Salam"</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'str'></span><span>
</span>
<span>yas </span><span class="token">=</span><span></span><span class="token">20</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span>yas</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'int'></span></code></div></div></pre>

### Qeydlər

* Kəsr ədədlərdə **nöqtə** yazılır, vergül yox: `3.14` (vergül `print`-də ayırıcıdır).
* `5` ilə `5.0` fərqlidir: birincisi `int`, ikincisi `float`.
* Mətn **dırnaq** içində yazılır, tək (`'...'`) və ya cüt (`"..."`) dırnaq olar, amma başlayan və bitən eyni olmalıdır.

### `25` ilə `"25"` fərqi

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>a </span><span class="token">=</span><span></span><span class="token">25</span><span></span><span class="token"># int, ədəd</span><span>
</span><span>b </span><span class="token">=</span><span></span><span class="token">"25"</span><span></span><span class="token"># str, mətn (2 və 5 simvolu)</span><span>
</span>
<span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span>a</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'int'></span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span>b</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'str'></span><span>
</span>
<span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">+</span><span></span><span class="token">1</span><span class="token">)</span><span></span><span class="token"># 26</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>b </span><span class="token">+</span><span></span><span class="token">1</span><span class="token">)</span><span></span><span class="token"># TypeError</span></code></div></div></pre>

Ekranda eyni görünür, amma birincisi ilə **hesablama** aparmaq olar, ikincisi isə sadəcə mətndir.

## 4. Type conversion (tipi çevirmək)

Bir tipdən digərinə çevirmək üçün funksiyalar var:

| Funksiya     | Nə edir?               |
| ------------ | ----------------------- |
| `int(x)`   | tam ədədə çevirir   |
| `float(x)` | kəsr ədədə çevirir |
| `str(x)`   | mətnə çevirir        |

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">"150"</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 150</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">float</span><span class="token">(</span><span class="token">"3.14"</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 3.14</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">str</span><span class="token">(</span><span class="token">100</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># "100" (ekranda 100 görünür, amma artıq mətndir)</span><span>
</span>
<span></span><span class="token">print</span><span class="token">(</span><span class="token">float</span><span class="token">(</span><span class="token">5</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 5.0</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">7.0</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 7</span></code></div></div></pre>

### `int()` kəsr hissəni silir ancaq tam hissəni saxlayır (yuvarlaqlaşdırmır!)

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">45.99</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 45</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">7.9</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 7</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">-</span><span class="token">7.9</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># -7</span></code></div></div></pre>

`int(45.99)` `46` yox, `45` verir. `int()` yalnız kəsr hissəni  **atır** .

### Mətn rəqəm kimi görünmürsə xəta olur

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">"abc"</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># ValueError</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">"3.14"</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># ValueError (kəsr mətni birbaşa int olmur)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">float</span><span class="token">(</span><span class="token">"3.14"</span><span class="token">)</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 3 (əvvəl float, sonra int)</span></code></div></div></pre>

### Çevirmə dəyişəni dəyişmir

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>a </span><span class="token">=</span><span></span><span class="token">"150"</span><span>
</span><span></span><span class="token">int</span><span class="token">(</span><span>a</span><span class="token">)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span>a</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'str'>   ← hələ də mətn</span><span>
</span>
<span>a </span><span class="token">=</span><span></span><span class="token">int</span><span class="token">(</span><span>a</span><span class="token">)</span><span></span><span class="token"># nəticəni yenidən yazmaq lazımdır</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span>a</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'int'></span></code></div></div></pre>

## 5. `input()`: istifadəçidən məlumat almaq

Biz kodumuz terminalda çalışdırdıqda normalda bütün kodlar işlədikdən sonra proqram dayanır və sönür ancaq `input()`  istifadə etdikdə terminal gözləyir və biz ora nəsə yazıb Enter basamayana qədər kodun davamı ÇALIŞMAYACAQ

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>ad </span><span class="token">=</span><span></span><span class="token">input</span><span class="token">(</span><span class="token">"Adınız: "</span><span class="token">)</span><span></span><span class="token"># Terminal bizdən cavab gözləyir</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">"Salam,"</span><span class="token">,</span><span> ad</span><span class="token">)</span><span></span><span class="token"># Enteri basdıqdan sonra növbəti sətir çalışır</span></code></div></div></pre>

Nümunə:

```
Adınız: Elnur
Salam, Elnur
```

Mötərizədəki mətn istifadəçiyə göstərilən mesajdır və inputun cavabına təsir etmir.

### Qeyd: `input()` həmişə `str` qaytarır

İstifadəçi `20` yazsa belə, nəticə  **mətndir** :

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>yas </span><span class="token">=</span><span></span><span class="token">input</span><span class="token">(</span><span class="token">"Yaş: "</span><span class="token">)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span>yas</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'str'></span></code></div></div></pre>

Ədəd lazımdırsa, onu rəqəmə çevirmək lazımdır:

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>yas </span><span class="token">=</span><span></span><span class="token">int</span><span class="token">(</span><span class="token">input</span><span class="token">(</span><span class="token">"Yaş: "</span><span class="token">)</span><span class="token">)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span>yas</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'int'></span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>yas </span><span class="token">+</span><span></span><span class="token">5</span><span class="token">)</span><span></span><span class="token"># 25 (20 yazılıbsa)</span><span>
</span>
<span>boy </span><span class="token">=</span><span></span><span class="token">float</span><span class="token">(</span><span class="token">input</span><span class="token">(</span><span class="token">"Boy (m): "</span><span class="token">)</span><span class="token">)</span></code></div></div></pre>

Burada iki funksiya iç-içədir: əvvəl `input()` işləyir, onun nəticəsi `int()`-ə verilir.

### Əgər input rəqəmə çevrilməsə onda riyazi hesablama mümkün olmur

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>a </span><span class="token">=</span><span></span><span class="token">input</span><span class="token">(</span><span class="token">"1-ci ədəd: "</span><span class="token">)</span><span></span><span class="token"># 2</span><span>
</span><span>b </span><span class="token">=</span><span></span><span class="token">input</span><span class="token">(</span><span class="token">"2-ci ədəd: "</span><span class="token">)</span><span></span><span class="token"># 3</span><span>
</span>
<span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">+</span><span> b</span><span class="token">)</span><span></span><span class="token"># 23   ← cəm yox, mətnlərin birləşməsi!</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span>a</span><span class="token">)</span><span></span><span class="token">+</span><span></span><span class="token">int</span><span class="token">(</span><span>b</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 5    ← düzgün</span></code></div></div></pre>

Ədəd kimi toplamaq üçün əvvəlcə `int()` və ya `float()` ilə çevirmək lazımdır.

## 6. Riyazi operatorlar

| Operator | Ad          | Nümunə    | Nəticə               |
| -------- | ----------- | ----------- | ---------------------- |
| `+`    | toplama     | `10 + 3`  | `13`                 |
| `-`    | çıxma     | `10 - 3`  | `7`                  |
| `*`    | vurma       | `10 * 3`  | `30`                 |
| `/`    | bölmə     | `10 / 3`  | `3.3333333333333335` |
| `//`   | tam bölmə | `10 // 3` | `3`                  |
| `%`    | qalıq      | `10 % 3`  | `1`                  |
| `**`   | qüvvət    | `10 ** 3` | `1000`               |

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>a </span><span class="token">=</span><span></span><span class="token">17</span><span>
</span><span>b </span><span class="token">=</span><span></span><span class="token">5</span><span>
</span>
<span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">+</span><span> b</span><span class="token">)</span><span></span><span class="token"># 22</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">-</span><span> b</span><span class="token">)</span><span></span><span class="token"># 12</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">*</span><span> b</span><span class="token">)</span><span></span><span class="token"># 85</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">/</span><span> b</span><span class="token">)</span><span></span><span class="token"># 3.4</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">//</span><span> b</span><span class="token">)</span><span></span><span class="token"># 3</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">%</span><span> b</span><span class="token">)</span><span></span><span class="token"># 2</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>a </span><span class="token">**</span><span> b</span><span class="token">)</span><span></span><span class="token"># 1419857</span></code></div></div></pre>

### `/` həmişə `float` qaytarır

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">10</span><span></span><span class="token">/</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 5.0   (5 yox!)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">7</span><span></span><span class="token">/</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 3.5</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">type</span><span class="token">(</span><span class="token">10</span><span></span><span class="token">/</span><span></span><span class="token">2</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># <class 'float'></span></code></div></div></pre>

### `/` ilə `//` fərqi

* `/` adi bölmədir, kəsr hissə ilə birlikdə nəticə verir.
* `//`  **tam bölmədir** , yalnız tam hissəni qaytarır

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">17</span><span></span><span class="token">/</span><span></span><span class="token">5</span><span class="token">)</span><span></span><span class="token"># 3.4</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">17</span><span></span><span class="token">//</span><span></span><span class="token">5</span><span class="token">)</span><span></span><span class="token"># 3</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">17</span><span></span><span class="token">%</span><span></span><span class="token">5</span><span class="token">)</span><span></span><span class="token"># 2</span></code></div></div></pre>

`%` faiz işarəsi iki ədədin qalığını tapmaq üçündür. Məsələn 17-ni 5-ə böləndə 3 olur ancaq 2 qalıq qalır və bizə həmin 2-ni qaytarır

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">(</span><span class="token">17</span><span></span><span class="token">//</span><span></span><span class="token">5</span><span class="token">)</span><span></span><span class="token">*</span><span></span><span class="token">5</span><span></span><span class="token">+</span><span></span><span class="token">17</span><span></span><span class="token">%</span><span></span><span class="token">5</span><span class="token">)</span><span></span><span class="token"># 17</span></code></div></div></pre>

`%` (qalıq) nə üçün lazımdır?

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">10</span><span></span><span class="token">%</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 0   → cüt ədəd</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">7</span><span></span><span class="token">%</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 1   → tək ədəd</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">47</span><span></span><span class="token">%</span><span></span><span class="token">10</span><span class="token">)</span><span></span><span class="token"># 7   → ədədin son rəqəmi</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">47</span><span></span><span class="token">//</span><span></span><span class="token">10</span><span class="token">)</span><span></span><span class="token"># 4   → ədədin onluq rəqəmi</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">3</span><span></span><span class="token">%</span><span></span><span class="token">10</span><span class="token">)</span><span></span><span class="token"># 3   (kiçik ədəd böyüyə bölünəndə qalıq özüdür)</span></code></div></div></pre>

Saniyəni saat/dəqiqə/saniyəyə çevirmək:

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>saniye </span><span class="token">=</span><span></span><span class="token">3725</span><span>
</span><span>saat </span><span class="token">=</span><span> saniye </span><span class="token">//</span><span></span><span class="token">3600</span><span>
</span><span>qalan </span><span class="token">=</span><span> saniye </span><span class="token">%</span><span></span><span class="token">3600</span><span>
</span><span>deqiqe </span><span class="token">=</span><span> qalan </span><span class="token">//</span><span></span><span class="token">60</span><span>
</span><span>san </span><span class="token">=</span><span> qalan </span><span class="token">%</span><span></span><span class="token">60</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>saat</span><span class="token">,</span><span></span><span class="token">"saat"</span><span class="token">,</span><span> deqiqe</span><span class="token">,</span><span></span><span class="token">"dəqiqə"</span><span class="token">,</span><span> san</span><span class="token">,</span><span></span><span class="token">"saniyə"</span><span class="token">)</span><span>
</span><span></span><span class="token"># 1 saat 2 dəqiqə 5 saniyə</span></code></div></div></pre>

### `**` qüvvət

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">2</span><span></span><span class="token">**</span><span></span><span class="token">8</span><span class="token">)</span><span></span><span class="token"># 256</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">5</span><span></span><span class="token">**</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 25</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">9</span><span></span><span class="token">**</span><span></span><span class="token">0.5</span><span class="token">)</span><span></span><span class="token"># 3.0   (0.5 qüvvət = kvadrat kök)</span></code></div></div></pre>

### Sıfıra bölmə

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">10</span><span></span><span class="token">/</span><span></span><span class="token">0</span><span class="token">)</span><span></span><span class="token"># ZeroDivisionError</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">10</span><span></span><span class="token">//</span><span></span><span class="token">0</span><span class="token">)</span><span></span><span class="token"># ZeroDivisionError</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">10</span><span></span><span class="token">%</span><span></span><span class="token">0</span><span class="token">)</span><span></span><span class="token"># ZeroDivisionError</span></code></div></div></pre>

### `int` və `float` qarışanda

Əməliyyatda ən azı biri `float`-dursa, nəticə `float` olur:

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">5</span><span></span><span class="token">+</span><span></span><span class="token">3</span><span class="token">)</span><span></span><span class="token"># 8</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">5</span><span></span><span class="token">+</span><span></span><span class="token">3.0</span><span class="token">)</span><span></span><span class="token"># 8.0</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">2</span><span></span><span class="token">*</span><span></span><span class="token">2.5</span><span class="token">)</span><span></span><span class="token"># 5.0</span></code></div></div></pre>

## 7. Təyinat operatorları (`+=`, `-=`, `*=`, `/=`, `//=`, `%=`, `**=`)

Dəyişənin qiymətini özünə əsaslanaraq dəyişmək üçün qısa yazılışdır.

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>x </span><span class="token">=</span><span></span><span class="token">10</span><span>
</span><span>x </span><span class="token">=</span><span> x </span><span class="token">+</span><span></span><span class="token">5</span><span></span><span class="token"># uzun yazılış</span><span>
</span><span>x </span><span class="token">+=</span><span></span><span class="token">5</span><span></span><span class="token"># qısa yazılış, eynidir</span></code></div></div></pre>

| Qısa       | Uzun           | `x = 10`olsa, nəticə |
| ----------- | -------------- | ------------------------ |
| `x += 5`  | `x = x + 5`  | `15`                   |
| `x -= 5`  | `x = x - 5`  | `5`                    |
| `x *= 5`  | `x = x * 5`  | `50`                   |
| `x /= 5`  | `x = x / 5`  | `2.0`                  |
| `x //= 3` | `x = x // 3` | `3`                    |
| `x %= 3`  | `x = x % 3`  | `1`                    |
| `x **= 2` | `x = x ** 2` | `100`                  |

Nümunə:

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span>balans </span><span class="token">=</span><span></span><span class="token">500</span><span>
</span><span>balans </span><span class="token">+=</span><span></span><span class="token">200</span><span></span><span class="token"># pul əlavə olundu</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>balans</span><span class="token">)</span><span></span><span class="token"># 700</span><span>
</span><span>balans </span><span class="token">-=</span><span></span><span class="token">150</span><span></span><span class="token"># pul çıxarıldı</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span>balans</span><span class="token">)</span><span></span><span class="token"># 550</span></code></div></div></pre>

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">2</span><span></span><span class="token">+</span><span></span><span class="token">3</span><span></span><span class="token">*</span><span></span><span class="token">4</span><span class="token">)</span><span></span><span class="token"># 14   (əvvəl 3 * 4, sonra + 2)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">(</span><span class="token">2</span><span></span><span class="token">+</span><span></span><span class="token">3</span><span class="token">)</span><span></span><span class="token">*</span><span></span><span class="token">4</span><span class="token">)</span><span></span><span class="token"># 20   (mötərizə əvvəl işləyir)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">2</span><span></span><span class="token">+</span><span></span><span class="token">3</span><span></span><span class="token">*</span><span></span><span class="token">4</span><span></span><span class="token">**</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 50   (4 ** 2 = 16, 3 * 16 = 48, 2 + 48 = 50)</span></code></div></div></pre>

### Addım-addım nümunə

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">(</span><span class="token">10</span><span></span><span class="token">+</span><span></span><span class="token">5</span><span class="token">)</span><span></span><span class="token">*</span><span></span><span class="token">2</span><span></span><span class="token">-</span><span></span><span class="token">8</span><span></span><span class="token">/</span><span></span><span class="token">4</span><span class="token">)</span></code></div></div></pre>

1. Mötərizə: `(10 + 5)` → `15`
2. Vurma və bölmə (soldan sağa): `15 * 2` → `30`, `8 / 4` → `2.0`
3. Çıxma: `30 - 2.0` → `28.0`

Nəticə: `28.0`

### Eyni səviyyədə soldan sağa

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">10</span><span></span><span class="token">-</span><span></span><span class="token">3</span><span></span><span class="token">-</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 5   ((10 - 3) - 2)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">20</span><span></span><span class="token">/</span><span></span><span class="token">5</span><span></span><span class="token">*</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 8.0 ((20 / 5) * 2, 20 / 10 yox!)</span></code></div></div></pre>

### `**` ilə mənfi ədəd

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">-</span><span class="token">2</span><span></span><span class="token">**</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># -4   (əvvəl 2 ** 2 = 4, sonra mənfi)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">(</span><span class="token">-</span><span class="token">2</span><span class="token">)</span><span></span><span class="token">**</span><span></span><span class="token">2</span><span class="token">)</span><span></span><span class="token"># 4</span></code></div></div></pre>

## 8. `round()` funksiyası

Ədədi yuvarlaqlaşdırır.

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">3.7</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 4</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">3.2</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 3</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">3.14159</span><span class="token">,</span><span></span><span class="token">2</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 3.14   (2 onluq işarəyə qədər)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">3.14159</span><span class="token">,</span><span></span><span class="token">3</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 3.142</span></code></div></div></pre>

İkinci parametr neçə onluq işarə saxlanılacağını bildirir.

### `round(2.5)` və `round(3.5)`

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">2.5</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 2</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">3.5</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 4</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">4.5</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 4</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">5.5</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 6</span></code></div></div></pre>

Qaydadan gözlədiyimiz kimi `2.5 → 3` olmur. Python tam yarıya düşən ədədləri **ən yaxın cüt ədədə** yuvarlaqlayır (banker's rounding):

* `2.5` → `2` (cütdür)
* `3.5` → `4` (cütdür)
* `4.5` → `4` (cütdür)

### `round()` ilə `int()` fərqi

<pre><div class="relative group my-4"><div class="flex items-center justify-between bg-gray-200 dark:bg-gray-700 px-4 py-1.5 rounded-t text-xs text-gray-600 dark:text-gray-300 font-mono"><span>python</span><button class="flex items-center gap-1 hover:text-gray-900 dark:hover:text-white transition-colors" title="Copy code"><svg xmlns="http://www.w3.org/2000/svg" width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="lucide lucide-copy" aria-hidden="true"></svg>Copy</button></div><div><code class="language-python"><span class="token">print</span><span class="token">(</span><span class="token">int</span><span class="token">(</span><span class="token">45.99</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 45   (kəsr atılır)</span><span>
</span><span></span><span class="token">print</span><span class="token">(</span><span class="token">round</span><span class="token">(</span><span class="token">45.99</span><span class="token">)</span><span class="token">)</span><span></span><span class="token"># 46   (yuvarlaqlanır)</span></code></div></div></pre>

## Ümumi

* **Dəyişən** : dəyəri saxlayan ad. `=` təyinat deməkdir, sağdakı dəyər soldakı ada yazılır.
* **Adlandırma** : hərf və ya `_` ilə başlayır, boşluq və xüsusi simvol olmur, böyük-kiçik hərf fərqlidir, keyword olmur. Python-da **snake_case** istifadə olunur.
* **Tiplər** : `int` (tam), `float` (kəsr), `str` (mətn). Tipi `type()` göstərir.
* **Tip çevirmə** : `int()`, `float()`, `str()`. `int()` kəsr hissəni atır, yuvarlaqlamır.
* **`input()`** : istifadəçidən mətn alır, **həmişə `str`** qaytarır. Ədəd üçün `int()` / `float()`.
* **Operatorlar** : `+ - * / // % **`. `/` həmişə `float`, `//` tam hissə, `%` qalıq, `**` qüvvət.
* **Təyinat operatorları** : `+= -= *= /= //= %= **=`.
* **Precedence** : `()` → `**` → `* / // %` → `+ -`. Əmin deyilsinizsə mötərizə qoyun.
* **`round()`** : `round(x)` tam ədədə, `round(x, n)` `n` onluq işarəyə yuvarlaqlayır. Yarıya düşən ədədlər ən yaxın cüt ədədə gedir (`round(2.5)` → `2`).
