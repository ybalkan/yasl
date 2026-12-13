*This project has been created as part of the 42 curriculum by ybalkan.*

# YASL

Bu README'yi projeyi geliştirirken eş zamanlı olarak yazacağım.
Projeye başlarken neleri araştırdığımı, hangi konuları öğrendiğimi,
hangi yöntemleri neden tercih ettiğimi ve karşılaştığım problemleri
nasıl çözdüğümü adım adım burada paylaşacağım.

Böylelikle siz de benimle birlikte projenin gelişim sürecini
en başından sonuna kadar takip edebileceksiniz.

## YASL Nedir?

Projeye başlamadan önce YASL'ın ne olduğunu anlayarak başlamak istiyorum.

YASL (Yet Another Stack Language), birden fazla ters çevrilmiş yığın
(Stack) kullanarak çalışan basit bir programlama dilidir. Daha önce
Push_swap projesinde karşılaştığımız Stack veri yapısı, bu kez bir
programlama dilinin çalışma mantığının temelini oluşturuyor.

Proje dokümanının daha ilk sayfasında karşımıza çıkan
"multiple-reversed-stacked language" ifadesini tam olarak anlayabilmek
için öncelikle bu ifadeyi oluşturan kavramları tek tek ele alalım.

## Öğrenmemiz Gereken Kavramlar

YASL'ın çalışma mantığını anlayabilmek için öncelikle aşağıdaki
kavramların ne olduğunu ve nasıl çalıştığını öğrenmemiz gerekiyor.

- Stack (Yığın)
- LIFO (Last In, First Out)
- Push ve Pop İşlemleri
- Multiple Stacks (Çoklu Yığınlar)
- Reversed Stacks (Ters Çevrilmiş Yığınlar)
- Stack-Based Programming Languages (Yığın Tabanlı Programlama Dilleri)

Bu kavramları sırasıyla inceleyerek YASL'ın çalışma mantığını
anlamak için gerekli temeli oluşturalım.

### 1. Stack (Yığın) Nedir?

Daha önce Push_swap projesinde de karşılaştığımız Stack, verilerin
üst üste yerleştirildiği ve ekleme, çıkarma işlemlerinin aynı uçtan
gerçekleştirildiği doğrusal bir veri yapısıdır (Linear Data Structure).

Stack mantığını daha iyi anlamak için üst üste dizilmiş tabakları
düşünebiliriz. Yeni bir tabak eklemek istediğimizde en üste koyarız,
bir tabak almak istediğimizde ise en üsttekini alırız.

Örneğin sırasıyla 10, 20 ve 30 değerlerini bir Stack içerisine
eklediğimizi düşünelim.

```text
       ┌──────┐
Top -> │  30  │
       ├──────┤
       │  20  │
       ├──────┤
       │  10  │ <- Bottom
       └──────┘
```

- **Top:** Yığının en üstündeki elemanı ifade eder.
- **Bottom:** Yığının en altındaki elemanı ifade eder.

Bu yapıda bir elemana erişmek için öncelikle onun üzerinde bulunan
elemanları çıkarmamız gerekir. Örneğin 10 değerini çıkarmak için
sırasıyla 30 ve 20 değerlerini çıkarmalıyız.

### 2. LIFO (Last In, First Out) Nedir?

Stack veri yapısının ne olduğunu öğrendiğimize göre şimdi bu yapının
hangi prensiple çalıştığına bakalım.

Daha öncede Codexion projeseinde (LIFO kavramı ile karşılaşmıştık) -> LIFO (Last In, First Out), Türkçe karşılığıyla "Son Giren İlk Çıkar",
Stack veri yapısının temel çalışma prensibidir.

Bir önceki örnekte olduğu gibi Stack içerisine sırasıyla 10, 20 ve 30
değerlerini eklediğimizi düşünelim.

| İşlem | Stack (Bottom → Top) | Çıkan Değer |
|-------|----------------------|-------------|
| 10 ekle | 10 | - |
| 20 ekle | 10, 20 | - |
| 30 ekle | 10, 20, 30 | - |
| Eleman çıkar | 10, 20 | 30 |
| Eleman çıkar | 10 | 20 |
| Eleman çıkar | Boş | 10 |

- **Giriş sırası:** 10 → 20 → 30
- **Çıkış sırası:** 30 → 20 → 10

Gördüğümüz üzere Stack içerisine en son eklediğimiz eleman,
çıkarma işlemi gerçekleştirdiğimizde ilk çıkan eleman oluyor.

İşte bu çalışma prensibine LIFO diyoruz.

### 3. Push ve Pop İşlemleri

Stack'in ne olduğunu ve LIFO prensibiyle çalıştığını öğrendik.
Peki Stack içerisine nasıl eleman ekliyor ve içerisinden nasıl
eleman çıkarıyoruz?

Bunun için iki temel işlemimiz bulunuyor.

#### Push (Ekleme)

Stack'in en üstüne (Top) yeni bir eleman ekleme işlemidir.
Eklenen eleman Stack'in yeni Top elemanı olur.

| İşlem | Stack (Bottom → Top) | Top |
|-------|----------------------|-----|
| Başlangıç | Boş | - |
| Push(10) | 10 | 10 |
| Push(20) | 10, 20 | 20 |
| Push(30) | 10, 20, 30 | 30 |

#### Pop (Çıkarma)

Stack'in en üstünde (Top) bulunan elemanı çıkarma işlemidir.
Çıkarılan elemanın altında bulunan eleman yeni Top elemanı olur.
Stack tamamen boşaldığında ise Top elemanı kalmaz.

| İşlem | Stack (Bottom → Top) | Çıkan Değer | Top |
|-------|----------------------|-------------|-----|
| Başlangıç | 10, 20, 30 | - | 30 |
| Pop() | 10, 20 | 30 | 20 |
| Pop() | 10 | 20 | 10 |
| Pop() | Boş | 10 | - |

Aslında daha önce Push_swap projesinde bu işlemleri kullanmıştık.

- **pa:** Stack B'den Pop, Stack A'ya Push işlemi gerçekleştirir.
- **pb:** Stack A'dan Pop, Stack B'ye Push işlemi gerçekleştirir.

Yani bir Stack'ten başka bir Stack'e eleman aktarırken hem Pop
hem de Push işlemini gerçekleştirmiş oluyoruz.

### 4. Multiple Stacks (Çoklu Yığınlar)

Şimdiye kadar Stack veri yapısını tek bir yığın üzerinden inceledik.
Peki birden fazla Stack kullanırsak ne olur?

Multiple Stacks, birden fazla Stack veri yapısının aynı sistem
içerisinde kullanılmasıdır.

Her Stack kendi içerisinde bağımsız bir yapıya sahiptir.

- Kendi elemanlarını tutar.
- Kendi Top ve Bottom noktalarına sahiptir.
- Üzerinde bağımsız olarak Push ve Pop işlemleri gerçekleştirilebilir.

Aslında bu yapıya Push_swap projesinden oldukça aşinayız.
Hatırlarsak Stack A ve Stack B olmak üzere iki farklı yığın
kullanıyorduk.

Bunu küçük bir örnek üzerinden inceleyelim.

| İşlem | Stack A (Bottom → Top) | Stack B (Bottom → Top) |
|-------|------------------------|------------------------|
| Başlangıç | 10, 20, 30 | Boş |
| pb | 10, 20 | 30 |
| pb | 10 | 30, 20 |
| pb | Boş | 30, 20, 10 |

Burada Stack A içerisindeki tüm elemanları sırasıyla Stack B'ye
aktardık. Her aktarımda Stack A üzerinde Pop, Stack B üzerinde
ise Push işlemi gerçekleştirdik.

Dikkat edersek aktarım sonucunda elemanların sıralaması da
tersine dönmüş oldu.

- **Aktarım öncesi Stack A:** 10 → 20 → 30
- **Aktarım sonrası Stack B:** 30 → 20 → 10

Birden fazla Stack kullanmak, verileri farklı yığınlarda tutmamıza,
birbirinden bağımsız olarak işlememize ve yığınlar arasında veri
aktarımı gerçekleştirmemize olanak sağlar.

YASL da çalışma mantığında birden fazla Stack kullanan bir
programlama dilidir.

### 5. Reversed Stacks (Ters Çevrilmiş Yığınlar)

Bir önceki bölümde Stack A içerisindeki elemanları Stack B'ye
aktarırken elemanların sıralamasının tersine döndüğünü görmüştük.

Peki bir Stack'in ters çevrilmesi ne anlama geliyor?

Bir Stack'in içerisindeki elemanların sıralamasını tersine
çevirdiğimizde Top noktasında bulunan eleman Bottom noktasına,
Bottom noktasında bulunan eleman ise Top noktasına geçer.

| Konum | Normal Stack | Ters Çevrilmiş Stack |
|-------|--------------|----------------------|
| Top | 30 | 10 |
| | 20 | 20 |
| Bottom | 10 | 30 |

Burada dikkat etmemiz gereken bir nokta var. Bir Stack'in
içerisindeki elemanların sıralamasını tersine çevirmek,
Stack'in LIFO prensibini değiştirmez.

Peki YASL'da bahsedilen Reversed Stacks kavramı da tam olarak
bu şekilde mi çalışıyor?

Proje dokümanında bu kavramın detaylarının YASL yorumlayıcısıyla
birlikte verilen man (manual) kılavuzunda açıklandığı belirtiliyor.

Bu nedenle YASL'a özgü çalışma mantığını ilerleyen bölümlerde
ilgili kılavuzu inceleyerek ele alacağım.

### 6. Stack-Based Programming Languages (Yığın Tabanlı Programlama Dilleri)

Şimdiye kadar Stack veri yapısının ne olduğunu ve nasıl çalıştığını
inceledik. Peki bir programlama dili nasıl Stack üzerinden çalışabilir?

Stack-Based Programming Languages, işlemlerin gerçekleştirilmesinde
temel olarak Stack veri yapısını kullanan programlama dilleridir.

Bunu daha iyi anlayabilmek için Python üzerinden basit bir örnek
inceleyelim.

```python
result = 5 + 3
```

Yığın tabanlı bir programlama dilinde aynı işlemi aşağıdaki gibi
ifade edebiliriz.

```text
5 3 +   (cpp09'dan ex01 -> hatırlayabiliriz)
```

İlk bakışta biraz garip görünebilir. Ancak daha önce öğrendiğimiz
Push ve Pop işlemlerini kullanarak adım adım ilerleyelim.

1. `5` değeri Stack içerisine eklenir (Push).
2. `3` değeri Stack içerisine eklenir (Push).
3. `+` operatörü Stack içerisinden iki eleman çıkarır (Pop).
4. Çıkarılan iki eleman toplanır.
5. Elde edilen sonuç Stack içerisine geri eklenir (Push).

| Komut | Stack (Bottom → Top) |
|-------|----------------------|
| 5 | 5 |
| 3 | 5, 3 |
| + | 8 |

Şimdi biraz daha karmaşık bir matematiksel ifade ele alalım.

```text
(5 + 3) * 2
```

Aynı ifadeyi operatörleri sayılardan sonra yazarak gösterelim.

```text
5 3 + 2 *
```

| Komut | Gerçekleştirilen İşlem | Stack (Bottom → Top) |
|-------|------------------------|----------------------|
| 5 | Push(5) | 5 |
| 3 | Push(3) | 5, 3 |
| + | 5 + 3 | 8 |
| 2 | Push(2) | 8, 2 |
| * | 8 * 2 | 16 |

Dikkat edersek herhangi bir değişken tanımlamadan ve parantez
kullanmadan işlemi gerçekleştirebildik. Ara sonuçlarımızı ise
Stack içerisinde sakladık.

Operatörlerin işleme girecek değerlerden sonra yazıldığı bu
gösterime Reverse Polish Notation (RPN) veya Postfix Notation
adı veriliyor.

Buradaki örnekleri yığın tabanlı programlama dillerinin genel
çalışma mantığını anlayabilmek için kullandım. YASL'ın kendine
özgü komutlarını ve söz dizimini ilerleyen bölümlerde inceleyeceğiz.

## Chapter I - Forewords (Önsöz)

Proje dokümanının önsözünde şöyle bir ifadeyle karşılaşıyoruz.

> Eğer çok çok uzun zaman önce bir HP 48GX hesap makinesi
> kullanmışsanız, kendinizi kesinlikle tanıdık bir ortamda
> bulacaksınız.

Açıkçası burada neden özellikle bir hesap makinesinden
bahsedildiğini merak ettim ve biraz araştırmaya karar verdim.

### HP 48GX Nedir?

HP 48GX, Hewlett-Packard tarafından geliştirilen, programlanabilir
bilimsel bir grafik hesap makinesidir.

Peki bu hesap makinesinin bizim projemizle ne ilgisi var?

HP 48GX'in çalışma mantığını incelediğimizde daha önce ele
aldığımız iki kavramla karşılaşıyoruz.

- Stack (Yığın)
- Reverse Polish Notation (RPN)

Basit bir toplama işlemi üzerinden inceleyelim.

| Geleneksel Hesap Makinesi | HP 48GX |
|---------------------------|---------|
| 5 + 3 = | 5 ENTER 3 + |

HP 48GX üzerinde önce işleme girecek değerleri giriyoruz,
ardından gerçekleştirmek istediğimiz işlemi belirtiyoruz.
İşlem sonucunu ise tekrar Stack içerisinde tutuyoruz.

Bu mantık size de tanıdık geldi mi?

Bir önceki bölümde Stack-Based Programming Languages başlığı
altında incelediğimiz çalışma mantığının gerçek hayattaki bir
örneğini görmüş olduk.

Sanırım proje dokümanının önsözünde neden özellikle bu hesap
makinesinden bahsedildiğini artık daha iyi anlayabiliyoruz.

## Chapter II - Appetizers (Başlangıçlar)

### 1. Projenin Amacı

Şimdiye kadar YASL'ın ne olduğunu ve çalışma mantığını anlayabilmek
için gerekli olan temel kavramları inceledik.

Peki 42 bu projeyle bize ne kazandırmayı hedefliyor?

Proje dokümanında dört temel amaçtan bahsediliyor.

- Bu Rush projesinden sonra belki de bir daha karşılaşmayacağımız,
  alışılmışın dışında bir programlama dili kullanmak.
- Eğlenceli bir problemi çözmek.
- Adaptasyon yeteneğimize olan güvenimizi artırmak.
- Şimdiye kadar alıştığımız programlama biçimlerinden farklı bir
  şekilde düşünmek ve kod yazmak.

Benim burada en çok dikkatimi çeken nokta adaptasyon yeteneği oldu.

Şimdiye kadar farklı programlama dilleri öğrenirken belirli
alışkanlıklar edindik. Peki bu alışkanlıklarımızın dışına çıkmamız
gerektiğinde bir problemi ne kadar başarılı çözebiliriz?

Sanırım bu Rush projesi boyunca bunun cevabını birlikte göreceğiz.

### 2. Verileri Saklama ve İşleme Mantığı

Proje dokümanını okumaya devam ederken özellikle şu cümle
dikkatimi çekti.

> You will need to rethink your way of storing and manipulating data.

Yani verileri saklama ve işleme biçimimizi yeniden düşünmemiz
gerekecek.

Burada karşımıza iki temel kavram çıkıyor.

- **Data Storage (Veri Saklama)**

  Verilerimizi nerede, hangi yapıda ve hangi sırayla saklayacağımızı
  ifade eder.

- **Data Manipulation (Veri İşleme)**

  Sakladığımız veriler üzerinde gerçekleştirdiğimiz değiştirme,
  taşıma ve hesaplama gibi işlemleri ifade eder.

Daha önce incelediğimiz Postfix Notation üzerinden küçük bir
örnek verelim.

| Postfix İfade | Matematiksel Karşılığı | Sonuç |
|---------------|------------------------|-------|
| 10 20 - | 10 - 20 | -10 |
| 20 10 - | 20 - 10 | 10 |

Her iki işlemde de aynı sayıları ve aynı operatörü kullandık.
Ancak verilerin Stack içerisine eklenme sırasını değiştirdiğimizde
farklı sonuçlar elde ettik.

Üstelik YASL içerisinde birden fazla ters çevrilmiş Stack
bulunduğunu düşünürsek verilerimizi hangi Stack içerisinde,
hangi sırayla tutacağımızı ve nasıl işleyeceğimizi iyi planlamamız
gerekecek.

### 3. Projenin Aşamaları

Projemizin amacını öğrendiğimize göre artık bizi nasıl bir sürecin
beklediğine bakalım.

42, bu projeyi oldukça eğlenceli bir şekilde yemek menüsüne
benzeterek üç farklı aşamaya ayırmış.

#### Starters (Başlangıçlar)

İlk aşamada YASL programlama diline alışabilmemiz için küçük
akademik alıştırmalar gerçekleştireceğiz.

Bu alıştırmalar final notumuzun küçük bir kısmını oluştursa da
sonraki aşamaları başarıyla tamamlayabilmemiz için oldukça
önemli bir yere sahip.

#### Main Course (Ana Yemek)

Gelelim projemizin asıl problemine.

Bizden YASL programlama dilini kullanarak Base64 ile kodlanmış
bir görüntüyü terminal üzerinde görüntülememiz isteniyor.

Burada ise karşımıza yeni bir kavram çıkıyor.

- Base64 Encoding (Base64 Kodlama)

İlerleyen bölümlerde Base64'ün ne olduğunu, nasıl çalıştığını ve
bir görüntünün terminal üzerinde nasıl görüntülenebileceğini
detaylı olarak inceleyeceğim.

#### Dessert (Tatlı)

Son olarak projenin sonunda bizi ek bir görev bekliyor.

Bakalım ana yemeği bitirdikten sonra tatlıya yerimiz kalacak mı?

## Chapter III - Starters (Başlangıçlar)

Artık teorik olarak öğrendiğimiz bilgileri uygulamaya geçirme
vakti geldi.

Projemizin bu bölümünde YASL programlama diline alışabilmemiz
için toplam 7 farklı alıştırma bulunuyor.

Ancak alıştırmalara başlamadan önce dikkat etmemiz gereken
bazı kurallar var.

### Genel Kurallar

- Olası hata durumlarını önceden kontrol etmeliyiz.
- Hata yönetimini YASL yorumlayıcısına bırakmamalıyız.
- Script isimlerini proje dokümanında belirtilen şekilde kullanmalıyız.
- Alıştırmalara özgü istisnaları dikkate almalıyız.

YASL yorumlayıcısı bir hatayla karşılaştığında programın
çalışmasını doğrudan durduruyor. Bu nedenle hata yönetimini
kendimiz gerçekleştirmemiz gerekiyor.

### Alıştırmalar

| Exercise | Script | Amaç |
|----------|--------|------|
| 00 | yasl_hw | Ekrana mesaj yazdırma |
| 01 | yasl_aff_param | Komut satırı parametrelerini işleme |
| 02 | yasl_do | Aritmetik ve karşılaştırma işlemleri |
| 03 | yasl_repeat | Tekrarlama işlemleri |
| 04 | yasl_fact | Faktöriyel hesaplama |
| 05 | yasl_split | String parçalama |
| 06 | yasl_interactive | Etkileşimli komut çalıştırma |

### Exercise 00 - yasl_hw

Her programlama dilini öğrenmeye başlarken olduğu gibi YASL'a da
klasik bir Hello World uygulamasıyla başlıyoruz.

Bu alıştırmada bizden terminal ekranına `Hello world` mesajını
yazdırmamız isteniyor.

#### Beklenen Çıktı

```bash
$> ./yasl_hw
Hello world
$>
```

Proje dokümanında man sayfasında bulunan örneğin iyi bir
başlangıç olabileceği belirtiliyor.

#### Öğrenmemiz Gereken Kavramlar

- YASL Syntax (Söz Dizimi)
- Script Execution (Betik Çalıştırma)
- String (Karakter Dizisi)
- Standard Output (Standart Çıktı)
- Print (Ekrana Yazdırma)

### Exercise 01 - yasl_aff_param

Bu alıştırmada daha önce C Piscine sürecinde karşılaştığımız
ft_aff_params alıştırmasına oldukça benzer bir görevimiz var.

Bizden komut satırından aldığımız parametreleri, verilen sırayı
koruyarak her biri ayrı bir satırda olacak şekilde yazdırmamız
isteniyor.

#### Beklenen Çıktı

```bash
$> ./yasl_aff_param Hello World 42 "Be Cool"
Hello
World
42
Be Cool
$>
```

Dikkat edersek "Be Cool" ifadesi içerisinde boşluk bulunmasına
rağmen çift tırnak içerisinde verildiği için tek bir parametre
olarak değerlendiriliyor.

Peki herhangi bir parametre göndermezsek ne olacak?

```bash
$> ./yasl_aff_param
$>
```

Bu durumda programımız herhangi bir çıktı üretmeden sonlanmalı.

#### Öğrenmemiz Gereken Kavramlar

- Command Line Arguments (Komut Satırı Argümanları)
- Argument Count (Argüman Sayısı)
- Argument Order (Argüman Sıralaması)
- Loops (Döngüler)
- Stack Manipulation (Yığın Üzerinde İşlem Yapma)

### Exercise 02 - yasl_do

Bu alıştırmada küçük bir hesap makinesi oluşturacağımızı
söyleyebiliriz.

Bizden komut satırından aldığımız iki değer arasında yine
komut satırından aldığımız operatöre göre aritmetik işlem
veya karşılaştırma gerçekleştirmemiz isteniyor.

#### Kullanım Şekli

```bash
./yasl_do <value1> <operator> <value2>
```

#### Desteklenmesi Gereken Operatörler

| Operatör | İngilizce | Türkçe |
|----------|-----------|--------|
| + | Addition | Toplama |
| - | Subtraction | Çıkarma |
| * | Multiplication | Çarpma |
| / | Division | Bölme |
| % | Modulo | Mod Alma |
| < | Less Than | Küçüktür |
| > | Greater Than | Büyüktür |
| <= | Less Than or Equal | Küçük Eşittir |
| >= | Greater Than or Equal | Büyük Eşittir |
| == | Equal To | Eşittir |
| != | Not Equal To | Eşit Değildir |

#### Beklenen Çıktılar

```bash
$> ./yasl_do 21 + 42
63
$>
```

```bash
$> ./yasl_do 84 ">" 24
1
$>
```

İkinci örnekte 84 sayısı 24 sayısından büyük olduğu için
karşılaştırma sonucunda 1 çıktısını elde ediyoruz.

Burada dikkatimi çeken bir diğer nokta ise ">" operatörünün
çift tırnak içerisinde verilmesi oldu.

Bunun sebebi Shell'in bu karakteri bir çıktı yönlendirme
operatörü olarak yorumlamasını engellemek.

#### Hata Yönetimi

Proje dokümanında bu alıştırmaya özel olarak hata yönetimi
yapmamıza gerek olmadığı belirtiliyor. Gerçekleştirilecek tüm
testlerde geçerli parametreler sağlanacak.

#### Öğrenmemiz Gereken Kavramlar

- Arithmetic Operators (Aritmetik Operatörler)
- Comparison Operators (Karşılaştırma Operatörleri)
- Boolean Values (Mantıksal Değerler)
- Operand (İşlenen Değer)
- Operator (Operatör)
- Shell Special Characters (Shell Özel Karakterleri)

### Exercise 03 - yasl_repeat

Bu alıştırmada bizden komut satırından aldığımız her bir
parametreyi belirli bir sayıda tekrar ederek yazdırmamız
isteniyor.

Tekrar sayımız ilk parametre olarak verilen start_num değeriyle
başlayacak ve sonraki her parametre için bir artacak.

#### Kullanım Şekli

```bash
./yasl_repeat <start_num> <value1> [<value2> [...]]
```

#### Beklenen Çıktılar

```bash
$> ./yasl_repeat 4 Bonjour "how are you ?"
BonjourBonjourBonjourBonjour
how are you ?how are you ?how are you ?how are you ?how are you ?
$>
```

Yukarıdaki örnekte başlangıç değerimiz 4 olduğu için Bonjour
ifadesini 4 kez, sonraki parametre olan "how are you ?" ifadesini
ise 5 kez yazdırıyoruz.

Şimdi proje dokümanında bulunan ikinci örneği inceleyelim.

```bash
$> ./yasl_repeat 1 "************" "******" "****" "---"
************
************
************
------------
$>
```

İlk bakışta bütün satırların aynı uzunlukta olması biraz
kafa karıştırıcı gelebilir.

| Parametre | Karakter Sayısı | Tekrar Sayısı | Toplam |
|-----------|-----------------|---------------|--------|
| `************` | 12 | 1 | 12 |
| `******` | 6 | 2 | 12 |
| `****` | 4 | 3 | 12 |
| `---` | 3 | 4 | 12 |

Gördüğümüz üzere her parametrede tekrar sayımız bir artıyor
ve her parametrenin tekrar işlemi tamamlandığında yeni bir
satıra geçiyoruz.

#### Hata Yönetimi

- Başlangıç değeri kesinlikle pozitif olmalı.
- Eksik parametreler kontrol edilmeli.
- Geçersiz başlangıç değerleri kontrol edilmeli.
- Hatalı parametreler durumunda hata mesajı yazdırılmalı.

#### Öğrenmemiz Gereken Kavramlar

- Loops (Döngüler)
- Nested Loops (İç İçe Döngüler)
- Counter (Sayaç)
- Increment (Artırma)
- Input Validation (Girdi Doğrulama)
- Error Handling (Hata Yönetimi)

### Exercise 04 - yasl_fact

Bu alıştırmada bizden komut satırından aldığımız bir sayının
faktöriyelini hesaplamamız isteniyor.

Daha önce C Piscine sürecinde karşılaştığımız iterative_factorial
ve recursive_factorial alıştırmalarını hatırlayabiliriz.

#### Kullanım Şekli

```bash
./yasl_fact <num>
```

#### Beklenen Çıktı

```bash
$> ./yasl_fact 10
3628800
$>
```

Faktöriyel işlemini küçük bir örnekle hatırlayalım.

5! = 5 × 4 × 3 × 2 × 1 = 120

| Sayı | Faktöriyel |
|------|------------|
| 0! | 1 |
| 1! | 1 |
| 2! | 2 |
| 3! | 6 |
| 4! | 24 |
| 5! | 120 |
| 10! | 3628800 |

Proje dokümanında özellikle iki kavram üzerinde duruluyor.

- **Recursion (Özyineleme)**

  Bir fonksiyonun kendi kendisini çağırarak daha küçük
  alt problemler üzerinden sonuca ulaşmasıdır.

- **Overflow (Taşma)**

  Bir işlem sonucunda elde edilen değerin kullanılan veri
  tipinin temsil edebileceği değer aralığını aşmasıdır.

Faktöriyel işleminin oldukça hızlı büyüyen sonuçlar üretmesi
sebebiyle taşma durumunu da kontrol etmemiz gerekiyor.

#### Hata Yönetimi

- Negatif sayılar kontrol edilmeli.
- Sayısal olmayan parametreler kontrol edilmeli.
- Geçersiz parametre sayısı kontrol edilmeli.
- Overflow durumu kontrol edilmeli.
- 0! değerinin 1 olduğu unutulmamalı.

#### Öğrenmemiz Gereken Kavramlar

- Factorial (Faktöriyel)
- Recursion (Özyineleme)
- Base Case (Temel Durum)
- Recursive Case (Özyinelemeli Durum)
- Integer Overflow (Tam Sayı Taşması)
- Input Validation (Girdi Doğrulama)

### Exercise 05 - yasl_split

Sanırım bu alıştırma hepimize oldukça tanıdık gelecek.

Daha önce Libft projesinde yazdığımız ft_split fonksiyonuna
benzer bir işlemi bu kez YASL kullanarak gerçekleştireceğiz.

Bizden verilen bir karakter dizisini belirli bir ayırıcı
karaktere göre parçalamamız ve elde ettiğimiz her parçayı
ayrı bir satırda yazdırmamız isteniyor.

#### Kullanım Şekli

```bash
./yasl_split <separator> <string>
```

#### Beklenen Çıktılar

```bash
$> ./yasl_split a ljksdpoiapoipoialljlaiuoiu
ljksdpoi
poipoi
lljl
iuoiu
$>
```

Bu örnekte ayırıcı karakterimiz 'a'.

Karakter dizisi içerisinde her 'a' karakteriyle karşılaştığımızda
bir parçanın sonuna ulaşmış oluyoruz.

Bir diğer örneği inceleyelim.

```bash
$> ./yasl_split " " " Lorem ipsum dolor sit amet, consectetur adipiscing elit. "
Lorem
ipsum
dolor
sit
amet,
consectetur
adipiscing
elit.
$>
```

Burada ise ayırıcı karakterimiz boşluk.

Dikkat edersek karakter dizisinin başında ve sonunda boşluk
bulunmasına rağmen çıktımızda fazladan boş satır oluşmuyor.

#### Hata Yönetimi

Ayırıcı olarak verilen parametrenin yalnızca bir karakterden
oluşması gerekiyor.

| Separator | Durum |
|-----------|-------|
| "a" | Geçerli |
| " " | Geçerli |
| "," | Geçerli |
| "ab" | Geçersiz |
| "" | Geçersiz |

Proje dokümanında ayrıca oldukça ilgi çekici bir ifadeyle
karşılaşıyoruz.

> If you can find the two ways of solving this exercise,
> you are reaching yasl mastery.

Yani bu alıştırmayı çözmenin iki farklı yolunu bulabilirsek
YASL konusunda ustalaşmaya başladığımızı söylüyor.

Bakalım biz de iki farklı çözüm yolu bulabilecek miyiz?

#### Öğrenmemiz Gereken Kavramlar

- String Manipulation (Karakter Dizisi İşlemleri)
- Character Processing (Karakter İşleme)
- Delimiter (Ayırıcı)
- String Traversal (Karakter Dizisi Üzerinde Gezinme)
- Stack Manipulation (Yığın Üzerinde İşlem Yapma)

### Exercise 06 - yasl_interactive

Başlangıç alıştırmalarımızın sonuna geldik.

Bu alıştırmada bizden standart girdiden (stdin) aldığımız YASL
komutlarını çalıştırabilen etkileşimli bir script oluşturmamız
isteniyor.

İşin ilginç tarafı ise YASL yorumlayıcısının bu özelliği zaten
sağlıyor olması. Ancak bu kez bu davranışı kendi yazacağımız
script ile gerçekleştirmemiz gerekiyor.

#### Beklenen Çıktı

```text
$> ./yasl_interactive
42
21
+ "\n" +
print
63
^D
$>
```

Yukarıdaki örneği adım adım inceleyelim.

| Girdi | Gerçekleştirilen İşlem |
|-------|------------------------|
| `42` | Stack içerisine 42 eklenir. |
| `21` | Stack içerisine 21 eklenir. |
| `+` | İki değer toplanır. |
| `"\n"` | Yeni satır karakteri içeren string eklenir. |
| `+` | Sonuç ile yeni satır birleştirilir. |
| `print` | Sonuç ekrana yazdırılır. |
| `^D` | Standart girdinin sonuna ulaşılır. |

Burada dikkat etmemiz gereken önemli bir nokta bulunuyor.

Kullanıcıdan aldığımız her yeni komut sonrasında önceki
komutların oluşturduğu Stack durumunu korumamız gerekiyor.

`./starters/yasl_interactive`, `read` ve `eval` döngüsünü içeren
YASL dosyasını tek bir yorumlayıcı sürecinde çalıştırır. Yorumlayıcı
bir komut hatasıyla durursa başlatıcı `Error` yazıp 1 durum koduyla çıkar.

Bu çalışma mantığı bizi REPL kavramına götürüyor.

#### REPL Nedir?

REPL (Read-Eval-Print Loop), kullanıcıdan komut alarak
bu komutları değerlendiren ve sonuçlarını kullanıcıya
sunabilen etkileşimli bir çalışma modelidir.

- **Read:** Kullanıcıdan komut al.
- **Eval:** Alınan komutu değerlendir ve çalıştır.
- **Print:** Üretilen çıktıyı kullanıcıya göster.
- **Loop:** Yeni bir komut almak için tekrar başa dön.

#### Öğrenmemiz Gereken Kavramlar

- Standard Input (Standart Girdi)
- Standard Output (Standart Çıktı)
- EOF (End of File)
- Interactive Programming (Etkileşimli Programlama)
- Dynamic Code Execution (Dinamik Kod Çalıştırma)
- REPL (Read-Eval-Print Loop)

## Chapter IV - Main Course (Ana Yemek)

Başlangıç alıştırmalarımızın ardından artık projemizin asıl
problemine geldik.

Hatırlarsanız Chapter II bölümünde bizden Base64 ile kodlanmış
bir görüntüyü terminal üzerinde görüntülememiz istendiğinden
bahsetmiştim.

Şimdi bu problemi biraz daha yakından inceleyelim.

### display_b64

Bizden standart girdiden (stdin) Base64 ile kodlanmış,
24-bit RGB formatında kare bir görüntüyü temsil eden karakter
dizisini okuyan ve bu görüntüyü terminal üzerinde görüntüleyen
bir YASL scripti oluşturmamız isteniyor.

Ancak burada dikkat etmemiz gereken önemli bir detay bulunuyor.

Görüntümüz 24-bit RGB formatında olmasına rağmen terminal
üzerinde görüntüleme işlemini standart 256 renk paletini
kullanarak gerçekleştirmemiz gerekiyor.

### Proje Gereksinimleri

| Özellik | Değer |
|---------|-------|
| Script Name | display_b64 |
| Programming Language | YASL |
| Input | Standard Input (stdin) |
| Encoding | Base64 |
| Color Model | RGB |
| Color Depth | 24-bit |
| Image Shape | Square |
| Terminal Colors | 256 |

### Beklenen Çıktılar

Proje dokümanında bizlere iki farklı örnek sunuluyor.

#### Example 01 - 42

```bash
sh-3.2$ cat img1.rgb.b64 | ./display_b64
Image received, nb pixels : 1024
Found square : 32
```

![42 Terminal Output](assets/img1.jpg)

#### Example 02 - Nyan Cat

```bash
sh-3.2$ cat img2.rgb.b64 | ./display_b64
Image received, nb pixels : 4096
Found square : 64
```

![Nyan Cat Terminal Output](assets/img2.jpg)

İlk örneğimizde toplam 1024 pikselden oluşan 32 × 32 boyutunda
bir görüntü, ikinci örneğimizde ise toplam 4096 pikselden oluşan
64 × 64 boyutunda bir görüntü bulunuyor.

Peki elimizde yalnızca Base64 ile kodlanmış bir karakter dizisi
varken bu görüntüleri nasıl elde edeceğiz?

Bunu anlayabilmek için öncelikle karşımıza çıkan yeni kavramları
incelememiz gerekiyor.

### Öğrenmemiz Gereken Kavramlar

Projenin başlangıcında YASL'ın çalışma mantığını anlayabilmek
için Stack veri yapısını ve ilgili kavramları incelemiştik.

Şimdi ise bir görüntünün bilgisayar ortamında nasıl temsil
edildiğini, nasıl kodlandığını ve terminal üzerinde nasıl
görüntülenebileceğini anlamamız gerekiyor.

Bu nedenle uygulama aşamasına geçmeden önce aşağıdaki
kavramları sırasıyla inceleyeceğim.

#### 1. Veri Temelleri

- Binary Data (İkili Veri)
- Bit ve Byte
- ASCII
- Encoding ve Decoding

#### 2. Base64

- Base64 Encoding
- Base64 Character Set
- Base64 Padding
- Base64 Decoding

#### 3. Dijital Görüntü Temelleri

- Pixel (Piksel)
- Resolution (Çözünürlük)
- RGB Color Model
- Color Depth (Renk Derinliği)
- 24-bit RGB
- Raw RGB Data
- Image Dimensions (Görüntü Boyutları)

#### 4. Terminal Üzerinde Görüntüleme

- Standard Input (stdin)
- Pipe (|)
- ANSI Escape Sequences
- ANSI 256 Color Palette
- RGB to ANSI 256 Conversion
- Terminal Rendering

Bu kavramları öğrendikten sonra Base64 formatında aldığımız
bir verinin terminal üzerinde nasıl bir görüntüye dönüştüğünü
adım adım inceleyebileceğiz.

## Chapter V - Dessert (Bonuslar)

Hatırlarsanız projenin başında 42'nin bu projeyi bir yemek
menüsüne benzettiğinden bahsetmiştim.

Başlangıçları ve ana yemeği geride bıraktığımıza göre artık
tatlıya geçebiliriz.

### mandel

Projemizin bonus bölümünde bizden Mandelbrot kümesini terminal
üzerinde görüntüleyen bir YASL scripti oluşturmamız isteniyor.

Peki Mandelbrot kümesi nedir?

Mandelbrot kümesi, karmaşık sayılar düzleminde belirli bir
matematiksel işlemin tekrarlanmasıyla tanımlanan ve oldukça
karmaşık görsel desenler oluşturan bir fraktaldır.

Bir önceki bölümde hazır bir görüntüyü Base64 formatından
çözümleyerek terminal üzerinde görüntülememiz isteniyordu.

Bu bölümde ise görüntüyü matematiksel hesaplamalar sonucunda
kendimiz oluşturacağız.

### Proje Gereksinimleri

| Özellik | Değer |
|---------|-------|
| Script Name | mandel |
| Programming Language | YASL |
| Fractal | Mandelbrot Set |
| Output | Terminal |

### Ek Puan Kazandıran Özellikler

- Görüntünün boyutlarının komut satırı parametreleriyle
  belirlenebilmesi.
- Oluşturulan fraktalın renklendirilmesi.

### Beklenen Çıktı

```bash
sh-3.2$ ./mandel 250 70
```

![Mandelbrot Set](assets/mandel.jpg)

### Öğrenmemiz Gereken Kavramlar

- Fractals (Fraktallar)
- Mandelbrot Set (Mandelbrot Kümesi)
- Complex Numbers (Karmaşık Sayılar)
- Complex Plane (Karmaşık Sayılar Düzlemi)
- Iteration (Yineleme)
- Escape Time Algorithm (Kaçış Zamanı Algoritması)
- Coordinate Mapping (Koordinat Eşleme)
- Fractal Coloring (Fraktal Renklendirme)

Bakalım yalnızca matematiksel işlemler gerçekleştirerek terminal
üzerinde nasıl böyle bir görüntü elde edebileceğiz?

## Table of Contents

- [Project Progress](#project-progress)
- [Project Structure](#project-structure)
- [YASL Nedir?](#yasl-nedir)
- [Öğrenmemiz Gereken Kavramlar](#öğrenmemiz-gereken-kavramlar)
  - [Stack (Yığın)](#1-stack-yığın-nedir)
  - [LIFO (Last In, First Out)](#2-lifo-last-in-first-out-nedir)
  - [Push ve Pop İşlemleri](#3-push-ve-pop-i̇şlemleri)
  - [Multiple Stacks](#4-multiple-stacks-çoklu-yığınlar)
  - [Reversed Stacks](#5-reversed-stacks-ters-çevrilmiş-yığınlar)
  - [Stack-Based Programming Languages](#6-stack-based-programming-languages-yığın-tabanlı-programlama-dilleri)
- [Chapter I - Forewords](#chapter-i---forewords-önsöz)
  - [HP 48GX Nedir?](#hp-48gx-nedir)
- [Chapter II - Appetizers](#chapter-ii---appetizers-başlangıçlar)
  - [Projenin Amacı](#1-projenin-amacı)
  - [Verileri Saklama ve İşleme Mantığı](#2-verileri-saklama-ve-i̇şleme-mantığı)
  - [Projenin Aşamaları](#3-projenin-aşamaları)
- [Chapter III - Starters](#chapter-iii---starters-başlangıçlar)
  - [Genel Kurallar](#genel-kurallar)
  - [Exercise 00 - yasl_hw](#exercise-00---yasl_hw)
  - [Exercise 01 - yasl_aff_param](#exercise-01---yasl_aff_param)
  - [Exercise 02 - yasl_do](#exercise-02---yasl_do)
  - [Exercise 03 - yasl_repeat](#exercise-03---yasl_repeat)
  - [Exercise 04 - yasl_fact](#exercise-04---yasl_fact)
  - [Exercise 05 - yasl_split](#exercise-05---yasl_split)
  - [Exercise 06 - yasl_interactive](#exercise-06---yasl_interactive)
- [Chapter IV - Main Course](#chapter-iv---main-course-ana-yemek)
  - [display_b64](#display_b64)
  - [Proje Gereksinimleri](#proje-gereksinimleri)
  - [Beklenen Çıktılar](#beklenen-çıktılar-3)
- [Chapter V - Dessert](#chapter-v---dessert-bonuslar)
  - [mandel](#mandel)
  - [Proje Gereksinimleri](#proje-gereksinimleri-1)
  - [Ek Puan Kazandıran Özellikler](#ek-puan-kazandıran-özellikler)
  - [Beklenen Çıktı](#beklenen-çıktı-4)
  - [Provided Resources](#provided-resources-sağlanan-kaynaklar)
- [YASL Interpreter](#yasl-interpreter-yorumlayıcı)
- [Static Linking vs Dynamic Linking](#static-linking-vs-dynamic-linking)
- [YASL Manual](#yasl-manual-kullanım-kılavuzu)
- [YASL History](#yasl-history-yaslın-tarihçesi)
- [Multiple Reversed Stack Concept](#multiple-reversed-stack-concept)
- [Stack Selector](#stack-selector-yığın-seçici)
- [Operation Modifiers](#operation-modifiers-i̇şlem-değiştiricileri)
- [Push Operations & Data Types](#push-operations--data-types)
- [Operators](#operators)
- [Subsets, Functions & Control Structures](#subsets-functions--control-structures)
- [Standard Library](#standard-library)
- [Installation & Setup](#installation--setup)
- [Usage & Execution](#usage--execution)
- [Development Journey](#development-journey)

## Project Progress

Proje boyunca tamamladığım aşamaları ve üzerinde çalıştığım
görevleri bu bölümden takip edebilirsiniz.

### Research & Documentation

-  Proje dokümanının incelenmesi
-  Temel Stack kavramlarının araştırılması
-  Proje gereksinimlerinin belirlenmesi
-  Proje mimarisinin belirlenmesi
-  YASL kılavuzunun incelenmesi
-  YASL çalışma ortamının hazırlanması

### Chapter III - Starters

-  Exercise 00 - `yasl_hw`
-  Exercise 01 - `yasl_aff_param`
-  Exercise 02 - `yasl_do`
-  Exercise 03 - `yasl_repeat`
-  Exercise 04 - `yasl_fact`
-  Exercise 05 - `yasl_split`
-  Exercise 06 - `yasl_interactive`

### Chapter IV - Main Course

-  `display_b64`
  -  Base64 Decoding
  -  RGB Data Processing
  -  Image Dimension Calculation
  -  ANSI 256 Color Conversion
  -  Terminal Rendering

### Chapter V - Dessert (Bonus)

-  `mandel`
  -  Mandelbrot Set
  -  Custom Image Dimensions
  -  Fractal Coloring

## Project Structure

Projeyi geliştirirken klasör yapısını proje dokümanında yer alan
bölümlere göre oluşturmaya karar verdim.

```text
workspace/
├── YASL/                     # Git Repository
│   ├── README.md
│   ├── .gitignore
│   ├── starters/
│   ├── main_course/
│   └── dessert/
│
└── yasl_resources/           # 42 tarafından verilen dosyalar
    ├── interpreter/
    │   ├── yasl_linux_x64
    │   ├── yasl_linux_static
    │   └── yasl_macos_x86_64
    │
    ├── manual/
    │   └── yasl.0
    │
    └── samples/
        ├── img1.rgb.b64
        ├── img2.rgb.b64
        ├── img3.rgb.b64
        ├── img4.rgb.b64
        ├── img5.rgb.b64
        ├── faulty1.rgb.b64
        └── faulty2.rgb.b64
```

| Directory | Description |
|-----------|-------------|
| `starters/` | YASL diline alışmak için başlangıç alıştırmaları |
| `main_course/` | Base64 ile kodlanmış görüntünün terminalde gösterilmesi |
| `dessert/` | Mandelbrot kümesinin terminalde görüntülenmesi (Bonus) |

## Provided Resources (Sağlanan Kaynaklar)

Proje dokümanını inceleyerek bizden nelerin beklendiğini,
hangi konuları öğrenmemiz gerektiğini ve nasıl bir süreçten
geçeceğimizi genel hatlarıyla öğrendik.

Artık geliştirme sürecine başlamadan önce 42 tarafından
proje dokümanıyla birlikte bizlere sağlanan dosyaları
incelemek istiyorum.

Bu dosyaların isimlerine ilk baktığımda hangisinin ne işe
yaradığı ve projenin hangi aşamasında kullanılacağı konusunda
pek fazla bilgim yoktu.

Bu nedenle öncelikle dosyaları tek tek inceleyerek kullanım
amaçlarına göre gruplandırmaya karar verdim.

### File Overview

| File | Category | Description |
|------|----------|-------------|
| `yasl_linux_x64` | Interpreter | Linux için dinamik bağlantılı YASL yorumlayıcısı |
| `yasl_linux_static` | Interpreter | Linux için statik bağlantılı YASL yorumlayıcısı |
| `yasl_macos_x86_64` | Interpreter | Intel tabanlı macOS için YASL yorumlayıcısı |
| `yasl.0` | Documentation | YASL programlama dilinin kullanım kılavuzu |
| `img1.rgb.b64` | Sample | 32 × 32 RGB görüntü |
| `img2.rgb.b64` | Sample | 64 × 64 RGB görüntü |
| `img3.rgb.b64` | Sample | 245 × 245 RGB görüntü |
| `img4.rgb.b64` | Sample | 160 × 160 RGB görüntü |
| `img5.rgb.b64` | Sample | 180 × 180 RGB görüntü |
| `faulty1.rgb.b64` | Invalid Sample | Kare görüntü oluşturmayan piksel verisi |
| `faulty2.rgb.b64` | Invalid Sample | Geçersiz Base64 verisi |

Toplamda 11 farklı dosyamız bulunuyor.

- 3 adet YASL yorumlayıcısı
- 1 adet YASL kullanım kılavuzu
- 5 adet geçerli örnek görüntü
- 2 adet hatalı test verisi

Bu dosyaları kullanım amaçlarına göre gruplandırdığımıza göre
artık her birinin ne işe yaradığını ve projemizde nasıl
kullanacağımızı daha detaylı inceleyebiliriz.

## YASL Interpreter (Yorumlayıcı)

42 tarafından bizlere üç farklı YASL yorumlayıcısı sağlandığını
gördük. Peki Interpreter nedir ve neden bir yorumlayıcıya
ihtiyaç duyuyoruz?

Daha önce C programlama diliyle geliştirdiğimiz projeleri
hatırlayalım.

Yazdığımız bir C programını çalıştırabilmek için öncelikle
kaynak kodumuzu derlememiz gerekiyordu.

```bash
cc -Wall -Wextra -Werror main.c -o program
```

Ardından oluşturduğumuz çalıştırılabilir dosyayı kullanarak
programımızı çalıştırıyorduk.

```bash
./program
```

Bu işlemi gerçekleştirmek için Compiler (Derleyici) adı
verilen bir araç kullanıyorduk.

Peki YASL'da bu süreç nasıl gerçekleşiyor?

### Interpreter Nedir?

Interpreter, bir programlama dilinde yazılmış komutları okuyarak
bu komutların gerçekleştirilmesini sağlayan bir programdır.

YASL ise yorumlanan (Interpreted) bir programlama dilidir.

Aslında bu çalışma mantığına Python programlama dilinden
oldukça aşinayız.

Örneğin bir Python dosyasını çalıştırmak istediğimizde
aşağıdaki komutu kullanıyoruz.

```bash
python3 program.py
```

Burada python3 bizim yorumlayıcımız, program.py ise
çalıştırmak istediğimiz kaynak kodumuzdur.

YASL'da da benzer bir çalışma mantığı bulunuyor.

```bash
yasl yasl_hw
```

- `yasl` → YASL yorumlayıcısı
- `yasl_hw` → Çalıştırılacak YASL scripti

### Compiler vs Interpreter

| Özellik | Compiler | Interpreter |
|---------|----------|-------------|
| Türkçe | Derleyici | Yorumlayıcı |
| Örnek | GCC, Clang | Python, YASL |
| Çalışma Şekli | Kaynak kodu derler | Komutları yorumlayarak çalıştırır |

Bu projede kullanacağımız YASL yorumlayıcısı 42 tarafından
hazır olarak bizlere sağlanmış durumda.

### YASL Interpreters

| File | Operating System | Architecture | Linking |
|------|------------------|--------------|---------|
| `yasl_linux_x64` | Linux | x86_64 | Dynamic |
| `yasl_linux_static` | Linux | x86_64 | Static |
| `yasl_macos_x86_64` | macOS | x86_64 | Dynamic |

İşletim sistemimize ve işlemci mimarimize uygun olan
yorumlayıcıyı seçerek geliştirme sürecine başlayabiliriz.

Ancak burada dikkatimi çeken bir durum var.

macOS için tek bir yorumlayıcı sağlanmışken Linux için
iki farklı yorumlayıcı sağlanmış.

Peki Static ve Dynamic arasındaki fark nedir?

## Static Linking vs Dynamic Linking

Linux için bizlere iki farklı YASL yorumlayıcısı sağlandığını
görmüştük.

- `yasl_linux_x64`
- `yasl_linux_static`

Peki aynı işletim sistemi ve aynı işlemci mimarisi için neden
iki farklı yorumlayıcı bulunuyor?

Bunu anlayabilmek için öncelikle Linking kavramını inceleyelim.

### Linking (Bağlama) Nedir?

Daha önce Libft projesinde oluşturduğumuz libft.a kütüphanesini
hatırlayalım.

Bu kütüphane içerisinde yazdığımız fonksiyonları başka bir
projede kullanmak istediğimizde aşağıdaki gibi bir derleme
işlemi gerçekleştiriyorduk.

```bash
cc main.c libft.a -o program
```

Burada kaynak kodumuz ile kütüphanemiz arasındaki bağlantıyı
kuran araca Linker (Bağlayıcı), gerçekleştirilen işleme ise
Linking (Bağlama) adı veriliyor.

İki temel Linking yöntemi bulunuyor.

### Static Linking (Statik Bağlama)

Programın ihtiyaç duyduğu kütüphane kodlarının bağlama
aşamasında çalıştırılabilir dosyanın içerisine dahil
edilmesi işlemidir.

Daha önce Libft projesinde oluşturduğumuz `.a` uzantılı
kütüphaneler Static Library (Statik Kütüphane) olarak
adlandırılır.

#### Avantajları

- Harici kütüphanelere olan bağımlılığı azaltır.
- Kütüphane sürümlerinden kaynaklanan uyumluluk sorunlarını azaltır.
- Uyumlu sistemler arasında taşınabilirliği kolaylaştırabilir.

#### Dezavantajları

- Çalıştırılabilir dosya boyutu genellikle daha büyüktür.
- Kütüphane güncellemeleri için yeniden bağlama gerekir.

### Dynamic Linking (Dinamik Bağlama)

Programın ihtiyaç duyduğu paylaşımlı kütüphanelerin program
yüklenirken veya çalışırken kullanılmasına dayanan bağlama
yöntemidir.

Linux işletim sisteminde bulunan `.so` uzantılı kütüphaneler
Shared Library (Paylaşımlı Kütüphane) olarak adlandırılır.

#### Avantajları

- Çalıştırılabilir dosya boyutu genellikle daha küçüktür.
- Birden fazla program aynı kütüphaneyi paylaşabilir.
- Uyumlu kütüphane güncellemelerinden yeniden derleme
  gerektirmeden yararlanılabilir.

#### Dezavantajları

- Sistem kütüphanelerine bağımlıdır.
- Kütüphane eksikliği veya sürüm uyuşmazlığı yaşanabilir.

### Static vs Dynamic

| Özellik | Static | Dynamic |
|---------|--------|---------|
| Kütüphane Uzantısı (Linux) | .a | .so |
| Dosya Boyutu | Genellikle büyük | Genellikle küçük |
| Harici Kütüphane Bağımlılığı | Düşük | Yüksek |
| Kütüphane Paylaşımı | Sınırlı | Mevcut |
| YASL Interpreter | yasl_linux_static | yasl_linux_x64 |

### Dosyaların İncelenmesi

Peki elimizdeki dosyaların hangi bağlama yöntemiyle
oluşturulduğunu nasıl öğrenebiliriz?

Linux üzerinde bulunan file komutunu kullanarak dosyalar
hakkında bilgi edinebiliriz.

```bash
file yasl_linux_x64
file yasl_linux_static
```

Çıktılarda özellikle aşağıdaki ifadelere dikkat edelim.

- `dynamically linked` → Dinamik olarak bağlanmış.
- `statically linked` → Statik olarak bağlanmış.

### Hangi Yorumlayıcıyı Kullanacağım?

Geliştirme sürecinde Linux işletim sistemi kullanacağım için
iki farklı yorumlayıcı arasında seçim yapmam gerekiyor.

Harici kütüphane bağımlılıklarını azaltmak ve farklı Linux
bilgisayarlarında karşılaşabileceğim kütüphane uyumluluk
problemlerini en aza indirmek amacıyla `yasl_linux_static`
dosyasını kullanmaya karar verdim.

## YASL Manual (Kullanım Kılavuzu)

Proje dokümanını incelerken YASL'ın çalışma mantığıyla ilgili
detayların yorumlayıcıyla birlikte verilen man sayfasında
bulunduğundan bahsetmiştik.

42 tarafından bizlere sağlanan dosyaları incelediğimizde
`yasl.0` isimli bir dosyayla karşılaştık.

İşte aradığımız kullanım kılavuzu tam olarak bu dosya.

Peki man nedir ve neden bu dosyanın uzantısı .0?

### Man (Manual) Nedir?

Man, Unix ve Linux tabanlı işletim sistemlerinde komutlar,
programlar, sistem çağrıları ve kütüphane fonksiyonları
hakkında bilgi edinmemizi sağlayan dokümantasyon sistemidir.

Aslında bu sisteme daha önce gerçekleştirdiğimiz C projelerinden
oldukça aşinayız.

Örneğin malloc fonksiyonunun nasıl çalıştığını öğrenmek
istediğimizde aşağıdaki komutu kullanabiliyorduk.

```bash
man 3 malloc
```

Buradaki 3 sayısının ne anlama geldiğini hiç merak ettiniz mi?

### Manual Sections

Man sayfaları kullanım amaçlarına göre farklı kategorilere
ayrılmaktadır.

| Section | Description |
|---------|-------------|
| 1 | User Commands |
| 2 | System Calls |
| 3 | Library Functions |
| 4 | Special Files |
| 5 | File Formats |
| 6 | Games |
| 7 | Miscellaneous |
| 8 | System Administration |

### .0 Dosya Uzantısı Nedir?

Elimizde bulunan yasl.0 dosyası önceden biçimlendirilmiş
bir manual dosyasıdır.

Dosyanın ilk satırını incelediğimizde aşağıdaki ifadeyle
karşılaşıyoruz.

```text
yasl(1)          BSD General Commands Manual          yasl(1)
```

Buradaki (1) ifadesinden YASL'ın User Commands kategorisinde
yer aldığını anlayabiliyoruz.

### Manual Nasıl Okunur?

Terminal üzerinden aşağıdaki komutu kullanarak YASL kullanım
kılavuzunu inceleyebiliriz.

```bash
less yasl.0
```

### YASL Manual Contents

Kılavuzun içeriğini incelediğimde toplam 14 farklı başlıkla
karşılaştım.

| Section | Description |
|---------|-------------|
| NAME | Dilin adı ve kısa tanımı |
| SYNOPSIS | Kullanım şekli |
| DESCRIPTION | Genel açıklama |
| LANGUAGE STRUCTURE | Dilin yapısı |
| Multiple Reversed Stack CONCEPT | Çoklu ters yığın çalışma mantığı |
| STACK SELECTOR | Yığın seçimi |
| OPERATION MODIFIERS | İşlem değiştiricileri |
| PUSH OPERATION | Yığına veri ekleme |
| OPERATORS | Operatörler |
| SUBSET AND FUNCTION | Komut grupları ve fonksiyonlar |
| CONTROL STRUCTURE | Kontrol yapıları |
| STANDARD LIBRARY | Standart kütüphane |
| EXAMPLE | Örnek uygulama |
| HISTORY | Dilin tarihçesi |

Artık YASL programlama dilini öğrenmek için gerekli olan
temel kaynağa sahibiz.

Bu kılavuzu adım adım inceleyerek YASL'ın kendine özgü
çalışma mantığını, komutlarını ve söz dizimini öğrenmeye
başlayabiliriz.

## YASL History (YASL'ın Tarihçesi)

YASL programlama dilini öğrenmeye başlamadan önce bu dilin
kim tarafından, ne zaman ve hangi amaçla geliştirildiğini
merak ettim.

Bunun üzerine yasl.0 dosyasının HISTORY bölümünü incelemeye
karar verdim.

Ancak daha ilk cümlede oldukça ilginç bir detayla karşılaştım.

### YASL'ın Açılımı

Hatırlarsanız projenin başında YASL'ın açılımını proje
dokümanından öğrenmiştik.

Kullanım kılavuzunu incelediğimde ise farklı bir açılımla
karşılaştım.

| Source | Acronym |
|--------|---------|
| Subject | Yet Another Stack Language |
| Manual | Yasl is an Accounting Stack Language |

- **Yet Another Stack Language**

  Bir başka yığın tabanlı programlama dili.

- **Yasl is an Accounting Stack Language**

  YASL, yığın tabanlı bir muhasebe dilidir.

Burada dikkatimi çeken bir diğer detay ise ikinci açılımın
kendi içerisinde tekrar YASL ismini barındırması oldu.

Bu isimlendirme yöntemine Recursive Acronym (Özyinelemeli
Kısaltma) adı veriliyor.

Daha önce karşılaşmış olabileceğimiz birkaç örneği inceleyelim.

| Acronym | Meaning |
|---------|---------|
| GNU | GNU's Not Unix |
| PHP | PHP Hypertext Preprocessor |
| YASL | Yasl is an Accounting Stack Language |

### YASL'ın Geliştirilme Amacı

YASL kullanım kılavuzunda aktarılan tarihçeye göre bu dil,
Digital Equipment Corporation (DEC) tarafından Güney Afrika'da
OSF/1 işletim sistemini kullanan muhasebe yöneticileri için
geliştirilmiş.

Temel amacı, bilişim alanında uzman olmayan kullanıcıların
muhasebe ve finans işlemlerini gerçekleştirebilmesini
sağlamakmış.

Hatta yerel vergi ve oran hesaplamalarını gerçekleştirebilmek
için özel bir standart kütüphane de geliştirilmiş.

Kılavuzda bu kütüphanenin 1998 yılında Compaq'ın DEC'i satın
alması sırasında muhtemelen kaybolduğu belirtiliyor.

### General Information

| Property | Description |
|----------|-------------|
| Developer | Digital Equipment Corporation (DEC) |
| Original Purpose | Accounting and Financial Operations |
| Operating System | OSF/1 |
| Programming Paradigm | Multiple Reversed Stack |
| Execution Model | Interpreted |
| Manual Date | March 4, 2022 |

Muhasebe ve finans işlemleri için geliştirildiği anlatılan
bir programlama diliyle Base64 formatındaki görüntüleri
işleyecek ve Mandelbrot fraktalı oluşturacak olmamız
açıkçası oldukça ilgimi çekti.

Bakalım YASL bizlere ne gibi imkanlar sunuyor.

## Multiple Reversed Stack Concept

Hatırlarsanız projenin başında Reversed Stacks kavramını
incelemiş ancak YASL'a özgü çalışma mantığını kullanım
kılavuzunu inceledikten sonra ele alacağımızı belirtmiştim.

Artık bu sorunun cevabını öğrenebiliriz.

### Multiple Stacks

YASL kullanım kılavuzunda belirtilen bilgilere göre çalışma
ortamında varsayılan olarak 10 farklı Stack bulunuyor.

Daha önce Push_swap projesinde Stack A ve Stack B olmak üzere
iki farklı yığın kullanıyorduk.

YASL'da ise bu yığınlar sayısal olarak ifade ediliyor.

| Stack | Description |
|-------|-------------|
| Stack 0 | Default Input / Output Stack |
| Stack 1 | Available |
| Stack 2 | Available |
| Stack 3 | Available |
| Stack 4 | Available |
| Stack 5 | Available |
| Stack 6 | Available |
| Stack 7 | Available |
| Stack 8 | Available |
| Stack 9 | Available |

Program çalışmaya başladığında varsayılan giriş ve çıkış
yığını Stack 0 olarak belirleniyor.

### Reversed Stacks

Peki projenin başından beri karşımıza çıkan Reversed Stack
kavramı tam olarak ne anlama geliyor?

YASL'da Stack yapısı yukarı doğru büyüyor ve Push ile Pop
işlemleri Stack'in tabanından (Base) gerçekleştiriliyor.

Bunu daha iyi anlayabilmek için klasik Stack gösterimiyle
YASL'ın Stack gösterimini karşılaştıralım.

Her iki Stack içerisine de sırasıyla 10, 20 ve 30 değerlerini
eklediğimizi düşünelim.

| Position | Normal Stack | YASL Reversed Stack |
|----------|--------------|---------------------|
| Upper | 30 | 10 |
| Middle | 20 | 20 |
| Lower | 10 | 30 |

Klasik Stack gösteriminde işlemler üst taraftan gerçekleştirilirken
YASL'da bu işlemler tabandan gerçekleştiriliyor.

Peki bu durum LIFO prensibini değiştiriyor mu?

| Operation | Normal Stack | YASL Reversed Stack |
|-----------|--------------|---------------------|
| Push Order | 10, 20, 30 | 10, 20, 30 |
| First Pop | 30 | 30 |
| Second Pop | 20 | 20 |
| Third Pop | 10 | 10 |

Gördüğümüz üzere her iki durumda da en son eklenen eleman
ilk olarak çıkarılıyor.

Dolayısıyla Reversed Stack yapısında da LIFO prensibi
geçerliliğini koruyor.

### Push Operation Example

Şimdi YASL kullanım kılavuzunda verilen örneği inceleyelim.

| Before Push | After Push(11) |
|-------------|----------------|
| "Hello" | "Hello" |
| "World" | "World" |
| 17 | 17 |
| 1.0 | 1.0 |
| | 11 |

Stack içerisine 11 değerini eklediğimizde yeni elemanımız
Stack'in tabanına yerleşiyor.

Bir Pop işlemi gerçekleştirdiğimizde ise ilk olarak
11 değeri çıkarılacaktır.

Ancak bu örnekte dikkatimi çeken bir diğer konu ise aynı
Stack içerisinde farklı veri tiplerinin bulunması oldu.

### Supported Data Types

YASL içerisinde her Stack dört farklı veri tipini
desteklemektedir.

| Data Type | Description | Example |
|-----------|-------------|---------|
| Integer | Tam sayı | 42 |
| String | Karakter dizisi | "Hello" |
| Float | Ondalıklı sayı | 1.0 |
| List | Liste | Değerler topluluğu |

Daha önce Push_swap projesinde yalnızca Integer değerler
üzerinden işlemler gerçekleştiriyorduk.

YASL'da ise aynı Stack içerisinde farklı veri tiplerini
saklayabiliyor ve desteklenen durumlarda bu veri tipleri
arasında işlemler gerçekleştirebiliyoruz.

Ancak birbiriyle uyumsuz veri tipleri arasında işlem
gerçekleştirmeye çalıştığımızda YASL yorumlayıcısı hata
vererek programın çalışmasını durduruyor.

Peki elimizde 10 farklı Stack bulunuyorsa hangi Stack
üzerinde işlem gerçekleştireceğimizi nasıl belirleyeceğiz?

## Stack Selector (Yığın Seçici)

Bir önceki bölümde YASL'ın varsayılan olarak 10 farklı Stack
kullandığını öğrenmiştik.

Peki hangi Stack içerisinden veri alacağımızı ve işlem sonucunu
hangi Stack içerisine göndereceğimizi nasıl belirleyeceğiz?

İşte burada Stack Selector kavramı devreye giriyor.

### Syntax

YASL içerisinde bir işlemin giriş ve çıkış Stack'lerini
belirlemek için aşağıdaki söz dizimini kullanabiliyoruz.

```text
<input_stack>:<operation>:<output_stack>
```

| Parameter | Description |
|-----------|-------------|
| input_stack | Verilerin alınacağı Stack |
| operation | Gerçekleştirilecek işlem |
| output_stack | Sonucun gönderileceği Stack |

Örneğin aşağıdaki komutu inceleyelim.

```text
0:+:1
```

- Stack 0 içerisinden iki değer al.
- Toplama işlemini gerçekleştir.
- İşlem sonucunu Stack 1 içerisine gönder.

### Default Stack

Her işlemde giriş ve çıkış Stack'lerini belirtmek zorunda değiliz.

Program başladığında varsayılan giriş ve çıkış Stack'leri
Stack 0 olarak belirleniyor.

Bu nedenle başlangıç durumunda aşağıdaki iki komut aynı
işlemi gerçekleştiriyor.

```text
+
```

```text
0:+:0
```

Stack numarası belirtilmediğinde mevcut giriş ve çıkış
Stack'leri kullanılıyor.

### Example 01 - Stack Selection

Artık ilk YASL kodlarımızı incelemeye başlayabiliriz.

```text
10
20
0:+:1
1:print
```

| Operation | Stack 0 | Stack 1 | Output |
|-----------|---------|---------|--------|
| 10 | 10 | - | |
| 20 | 10, 20 | - | |
| 0:+:1 | - | 30 | |
| 1:print | - | - | 30 |

Burada Stack 0 içerisine eklediğimiz iki değeri topladık ve
sonucu Stack 1 içerisine gönderdik.

Ardından Stack 1 içerisindeki değeri terminale yazdırdık.

### Example 02 - Push to Another Stack

Bir değeri doğrudan istediğimiz Stack içerisine de
ekleyebiliriz.

```text
10:1
20:1
1:+:2
2:print
```

| Operation | Stack 1 | Stack 2 | Output |
|-----------|---------|---------|--------|
| 10:1 | 10 | - | |
| 20:1 | 10, 20 | - | |
| 1:+:2 | - | 30 | |
| 2:print | - | - | 30 |

Bu örnekte varsayılan Stack 0 üzerinde herhangi bir işlem
gerçekleştirmeden Stack 1 ve Stack 2 üzerinden işlemlerimizi
tamamladık.

### Dynamic Stack Selector ($)

Şimdiye kadar kullandığımız Stack numaralarını doğrudan
kendimiz belirledik.

Peki kullanacağımız Stack numarasını program çalışırken
belirlemek istersek ne yapacağız?

YASL bunun için alternatif bir söz dizimi sunuyor.

```text
$<input_from_stack>:<operation>:$<output_from_stack>
```

Burada $ karakteri, kullanılacak Stack numarasının belirtilen
Stack içerisinden Pop işlemiyle alınmasını sağlıyor.

| Selector | Description |
|----------|-------------|
| `1` | Doğrudan Stack 1'i kullan. |
| `$1` | Stack 1'den alınan değeri Stack numarası olarak kullan. |

### Example 03 - Dynamic Stack Selection

```text
10
20
1:2
0:+:$2
1:print
```

Yukarıdaki örneği adım adım inceleyelim.

1. Stack 0 içerisine 10 eklenir.
2. Stack 0 içerisine 20 eklenir.
3. Stack 2 içerisine 1 eklenir.
4. Stack 2 içerisinden hedef Stack numarası alınır.
5. Stack 0 içerisindeki iki değer toplanır.
6. Elde edilen sonuç Stack 1 içerisine gönderilir.
7. Stack 1 içerisindeki sonuç ekrana yazdırılır.

Output:

```text
30
```

Bu sayede kullanacağımız Stack numaralarını programın çalışma
anında dinamik olarak belirleyebiliyoruz.

### Additional Rules

- Doğrudan ve dinamik Stack Selector ifadeleri birlikte kullanılabilir.
- Bir işlem için anlam ifade etmeyen giriş veya çıkış seçicileri
  YASL tarafından göz ardı edilir.
- Hem giriş hem çıkış seçicisi dinamik olduğunda önce giriş,
  ardından çıkış Stack numarası alınır.
- Bir Subset veya Function için belirtilen Stack Selector,
  içerisindeki tüm işlemleri etkiler.

## Operation Modifiers (İşlem Değiştiricileri)

Bir önceki bölümde Stack Selector kullanarak işlemlerimizi
hangi Stack üzerinde gerçekleştireceğimizi öğrenmiştik.

Peki bir işlemin gerçekleştirilme şeklini değiştirmek
istersek ne yapacağız?

YASL bunun için Operation Modifiers adı verilen iki farklı
değiştirici sunuyor.

| Modifier | Description |
|----------|-------------|
| `#` | Bir işlemi belirtilen sayıda tekrarlar. |
| `%` | İşlem sırasında kullanılan parametreleri korur. |

### Syntax

Operation Modifier ifadeleri gerçekleştirilecek işlemin
hemen önüne eklenir.

```text
<modifier><operation>
```

### 1. Repeat Modifier (#)

Bir işlemi birden fazla kez gerçekleştirmek istediğimizde
# değiştiricisini kullanabiliyoruz.

Bu değiştirici giriş Stack'inden bir değer çıkarır ve ardından
gelen işlemi aldığı değer kadar tekrarlar.

Tekrar sayısının pozitif bir tam sayı olması gerekiyor.

Öncelikle aşağıdaki örneği inceleyelim.

```text
"A"
"B"
"C"
print
print
print
```

Output:

```text
CBA
```

Aynı işlemi # değiştiricisini kullanarak gerçekleştirelim.

```text
"A"
"B"
"C"
3
#print
```

Output:

```text
CBA
```

Her iki durumda da aynı çıktıyı elde ettik.

Burada dikkat etmemiz gereken nokta #print komutunun aynı
değeri üç kez yazdırmamasıdır. Bunun yerine print işlemini
üç kez gerçekleştiriyor.

Bir diğer örneği toplama işlemi üzerinden inceleyelim.

```text
10
20
30
2
#+
print
```

| Operation | Stack |
|-----------|-------|
| Initial State | 10, 20, 30, 2 |
| Pop Repeat Count | 10, 20, 30 |
| First Addition | 10, 50 |
| Second Addition | 60 |

Output:

```text
60
```

### 2. Keep Modifier (%)

Normal şartlarda YASL bir işlem gerçekleştirirken ihtiyaç
duyduğu parametreleri Stack içerisinden çıkarır.

Peki işlem sonucunu elde ederken kullandığımız parametreleri
de saklamak istersek ne yapacağız?

İşte burada % değiştiricisi devreye giriyor.

Öncelikle normal bir toplama işlemi gerçekleştirelim.

```text
10
20
+
```

| Operation | Stack |
|-----------|-------|
| 10 | 10 |
| 20 | 10, 20 |
| + | 30 |

İşlem sonucunda yalnızca 30 değerimiz kaldı.

Şimdi aynı işlemi % değiştiricisiyle gerçekleştirelim.

```text
10
20
%+
```

| Operation | Stack |
|-----------|-------|
| 10 | 10 |
| 20 | 10, 20 |
| %+ | 10, 20, 30 |

Gördüğümüz üzere hem işlem sonucumuzu elde ettik hem de
işlem sırasında kullandığımız değerleri korumuş olduk.

Bunu doğrulamak için öğrendiğimiz iki farklı Operation
Modifier ifadesini aynı örnek içerisinde kullanalım.

```text
10
20
%+
3
#print
```

Output:

```text
302010
```

Stack içerisinde bulunan 30, 20 ve 10 değerlerini sırasıyla
yazdırdık.

### Operation Modifiers Comparison

| Operation | Description |
|-----------|-------------|
| `+` | İki değeri toplar. |
| `%+` | İki değeri koruyarak toplar. |
| `#+` | Toplama işlemini belirtilen sayıda tekrarlar. |
| `print` | Bir değeri yazdırır ve Stack'ten çıkarır. |
| `%print` | Bir değeri Stack'ten çıkarmadan yazdırır. |
| `#print` | Yazdırma işlemini belirtilen sayıda tekrarlar. |

### Additional Rules

- Modifier ifadeleri operatörün önüne eklenir.
- # değiştiricisi pozitif bir tam sayı bekler.
- # değiştiricisi tekrar sayısını Stack içerisinden çıkarır.
- % değiştiricisi işlemin kullandığı parametreleri korur.
- % değiştiricisi, # ve dinamik Stack Selector ifadelerinin
  Stack içerisinden aldığı değerleri korumaz.

  ## Push Operations & Data Types

Şimdiye kadar Stack yapısını, Stack seçimini ve işlemlerimizin
davranışlarını nasıl değiştirebileceğimizi öğrendik.

Peki YASL içerisinde bir Stack'e nasıl veri ekliyoruz ve
hangi veri tiplerini kullanabiliyoruz?

YASL'da bir değeri tek başına yazmamız, o değerin mevcut
Stack içerisine eklenmesi için yeterlidir.

### Integer

Tam sayı değerlerini ifade eder.

```text
42
10
-5
```

Bu ifadeler sırasıyla mevcut Stack içerisine eklenir.

| Operation | Stack |
|-----------|-------|
| 42 | 42 |
| 10 | 42, 10 |
| -5 | 42, 10, -5 |

### Float

Ondalıklı sayıları ifade eder.

```text
3.14
42.5
1.0
```

### String

Karakter dizilerini ifade eder. String değerleri çift
tırnak içerisinde tanımlanır.

```text
"Hello"
"World"
"42 Kocaeli"
"Hello world\n"
```

Daha önce C programlama dilinde kullandığımız bazı özel
karakter gösterimlerini YASL içerisinde de kullanabiliyoruz.

| Character | Description |
|-----------|-------------|
| `\n` | New Line |
| `\t` | Horizontal Tab |
| `\"` | Double Quote |
| `\\` | Backslash |

### List

Birden fazla değeri tek bir yapı içerisinde saklamamızı sağlar.

Ancak burada dikkat etmemiz gereken bir nokta bulunuyor.

YASL kullanım kılavuzuna göre Integer, Float ve String
değerlerini doğrudan Stack içerisine ekleyebiliyoruz.
List oluşturmak için ise mevcut Stack elemanlarını
kullanmamız gerekiyor.

```text
10
20
30
3
[]
```

Burada 3 değeri listeye dahil edilecek eleman sayısını,
[] operatörü ise liste oluşturma işlemini ifade ediyor.

Oluşturduğumuz listenin eleman sayısını öğrenmek için
aşağıdaki işlemi gerçekleştirebiliriz.

```text
10 20 30 3 []
[#]
print
```

Output:

```text
3
```

### Data Types Overview

| Data Type | Example | Direct Push |
|-----------|---------|-------------|
| Integer | `42` | Yes |
| Float | `3.14` | Yes |
| String | `"Hello"` | Yes |
| List | `10 20 30 3 []` | No |

## Operators

Artık Stack içerisine nasıl veri ekleyeceğimizi öğrendiğimize
göre bu veriler üzerinde hangi işlemleri gerçekleştirebileceğimizi
inceleyebiliriz.

YASL içerisinde aritmetik işlemlerden Stack yönetimine kadar
birçok farklı operatör bulunuyor.

### Arithmetic Operators

Aritmetik işlemler gerçekleştirmek için kullanılır.

| Operator | Description | Example | Result |
|----------|-------------|---------|--------|
| `+` | Addition | `10 5 +` | 15 |
| `-` | Subtraction | `10 5 -` | 5 |
| `*` | Multiplication | `10 5 *` | 50 |
| `/` | Division | `10 5 /` | 2 |
| `%` | Modulo | `10 3 %` | 1 |

```text
10
20
+
print
```

Output:

```text
30
```

Burada özellikle çıkarma, bölme ve mod alma işlemlerinde
değerlerin Stack içerisine eklenme sırasına dikkat etmemiz
gerekiyor.

### Comparison Operators

İki değer arasında karşılaştırma gerçekleştirmek için kullanılır.

| Operator | Description |
|----------|-------------|
| `<` | Less Than |
| `>` | Greater Than |
| `<=` | Less Than or Equal |
| `>=` | Greater Than or Equal |
| `==` | Equal To |
| `!=` | Not Equal To |

```text
84
24
>
print
```

Output:

```text
1
```

### Stack Operators

Stack içerisindeki elemanları yönetmemizi sağlayan operatörlerdir.

| Operator | Name | Description |
|----------|------|-------------|
| `#` | Count | Stack içerisindeki eleman sayısını ekler. |
| `!` | Drop | İlk elemanı siler. |
| `=` | Duplicate | İlk elemanı kopyalar. |
| `^` | Roll | Belirtilen sayıdaki elemanı döndürür. |
| `!^` | Unroll | Elemanları ters yönde döndürür. |

#### Count (#)

Stack içerisinde kaç eleman bulunduğunu öğrenmemizi sağlar.

Başlangıçta boş bir Stack kullandığımızı düşünelim.

```text
10
20
30
#
print
```

Output:

```text
3
```

#### Drop (!)

Stack'in işlem yapılan ucundaki elemanı siler.

```text
10
20
!
print
```

Output:

```text
10
```

#### Duplicate (=)

Stack'in işlem yapılan ucundaki elemanı kopyalar.

```text
42
=
print
print
```

Output:

```text
4242
```

Bu operatör sayesinde bir değeri kaybetmeden farklı işlemlerde
kullanabiliriz.

#### Roll (^) and Unroll (!^)

Stack içerisindeki belirli sayıdaki elemanın konumunu
döngüsel olarak değiştirmemizi sağlar.

Buradaki mantığı daha önce Push_swap projesinde kullandığımız
rotate ve reverse rotate işlemlerine benzetebiliriz.

### Logical Operators

Mantıksal işlemler gerçekleştirmek için kullanılır.

| Operator | Description |
|----------|-------------|
| `&&` | Logical AND |
| `\|\|` | Logical OR |
| `~~` | Logical NOT |

### Bitwise Operators

Veriler üzerinde bit seviyesinde işlem gerçekleştirmemizi sağlar.

| Operator | Description |
|----------|-------------|
| `&` | Bitwise AND |
| `\|` | Bitwise OR |
| `~` | Bitwise NOT |
| `<<` | Left Shift |
| `>>` | Right Shift |

Özellikle Base64 Decoding işlemlerini gerçekleştirirken bit
seviyesindeki operatörlerden yararlanabiliriz.

### List Operators

Liste oluşturmak, parçalamak ve içerisindeki elemanlara
erişmek için kullanılır.

| Operator | Description |
|----------|-------------|
| `[]` | List oluşturur. |
| `][` | Listeyi Stack elemanlarına ayırır ve eleman sayısını ekler. |
| `[#]` | Listenin eleman sayısını verir. |
| `]#[` | Belirtilen indeksteki elemanı çıkarır. |

### Operator vs Modifier

Daha önce Operation Modifiers bölümünde karşılaştığımız bazı
karakterlerin birden fazla görevi olduğunu fark etmiş
olabilirsiniz.

| Syntax | Type | Description |
|--------|------|-------------|
| `#` | Operator | Count |
| `#print` | Modifier + Operation | Repeat Print |
| `%` | Operator | Modulo |
| `%+` | Modifier + Operation | Keep Parameters |
| `!` | Operator | Drop |
| `#!` | Modifier + Operation | Repeat Drop |

Dolayısıyla bir karakterin görevini belirlerken hangi bağlamda
kullanıldığına dikkat etmemiz gerekiyor.

## Subsets, Functions & Control Structures

Şimdiye kadar öğrendiğimiz operatörlerle birçok farklı işlem
gerçekleştirebiliyoruz.

Ancak programlarımız büyüdükçe işlemlerimizi gruplandırmaya,
tekrar kullanılabilir hale getirmeye ve programın çalışma
akışını kontrol etmeye ihtiyaç duyacağız.

### Subset

Birden fazla işlemi tek bir işlem gibi kullanmamızı sağlayan
yapıdır.

YASL içerisinde parantez kullanılarak oluşturulur.

#### Syntax

```text
( <operation> <operation> ... )
```

#### Example

```text
( 10 20 + print )
```

Output:

```text
30
```

Bu yapı özellikle koşul ifadelerinde ve döngülerde birden
fazla işlemi birlikte gerçekleştirmek istediğimizde oldukça
kullanışlı olacaktır.

### Functions

Daha önce C ve Python programlama dillerinde kullandığımız
fonksiyon mantığını YASL içerisinde de kullanabiliyoruz.

Fonksiyon oluşturmak için süslü parantezlerden yararlanıyoruz.
Fonksiyonun ismi ise kapatılan süslü parantezin ardından
belirtiliyor.

#### Syntax

```text
{ <operation> <operation> ... } <function_name>
```

#### Example

```text
{ = * } square

5
square
print
```

Output:

```text
25
```

Yukarıdaki örnekte bir sayının karesini hesaplayan square
isimli bir fonksiyon oluşturduk.

| Operation | Stack |
|-----------|-------|
| 5 | 5 |
| = | 5, 5 |
| * | 25 |
| print | - |

Fonksiyon içerisinde öncelikle sayıyı Duplicate operatörüyle
kopyaladık. Ardından iki değeri çarparak sayının karesini
elde ettik.

Tanımladığımız fonksiyonları aynı kapsam (scope) içerisinde
isimlerini kullanarak tekrar çağırabiliriz.

### Control Structures

Programın hangi işlemleri hangi koşullarda ve kaç defa
gerçekleştireceğini belirlememizi sağlar.

YASL içerisinde iki temel kontrol yapısı bulunuyor.

- Test Structure (Koşul Yapısı)
- Loop Structure (Döngü Yapısı)

### Conditional Statements (?)

Daha önce kullandığımız if ve else yapılarına benzer bir
çalışma mantığına sahiptir.

#### Syntax

```text
? <operation>
```

```text
? <operation> : <operation>
```

Stack içerisinden alınan koşul doğruysa ilk işlem,
yanlışsa varsa ikinci işlem gerçekleştirilir.

#### Example

```text
84 24 >
? ( "True\n" print )
: ( "False\n" print )
```

Output:

```text
True
```

Bu örnekte 84 sayısının 24 sayısından büyük olup olmadığını
kontrol ettik.

Karşılaştırma sonucumuz doğru olduğu için ilk Subset
içerisindeki işlemler gerçekleştirildi.

### Loops (@)

Belirli bir koşul sağlandığı sürece işlemleri tekrar
gerçekleştirmemizi sağlar.

#### Syntax

```text
@ <operation>
```

#### Example

```text
3
=
@ (
    = print
    1 -
    =
)
!
```

Output:

```text
321
```

Bu örnekte 3 sayısından başlayarak geriye doğru sayan
bir döngü oluşturduk.

| Iteration | Printed Value | Remaining Counter |
|-----------|---------------|-------------------|
| 1 | 3 | 2 |
| 2 | 2 | 1 |
| 3 | 1 | 0 |

Burada Duplicate operatörünü kullanmamızın sebebi döngünün
koşulu kontrol ederken ve print işlemi gerçekleştirilirken
sayaç değerimizi koruyabilmek.

Sayaç değeri 0 olduğunda döngümüz sonlanıyor. Son olarak
Drop operatörüyle kalan sayaç değerini temizliyoruz.

## Standard Library

Daha önce C programlama dilinde printf, malloc, strlen gibi
hazır fonksiyonları kullanıyorduk.

YASL içerisinde de bazı işlemleri gerçekleştirebilmemiz için
önceden tanımlanmış standart fonksiyonlar bulunuyor.

Kullanım kılavuzunda dört standart fonksiyon tanıtılıyor.

| Function | Description |
|----------|-------------|
| `print` | Standart çıktıya veri yazdırır. |
| `read` | Standart girdiden bir satır okur. |
| `eval` | String içerisindeki YASL komutlarını çalıştırır. |
| `exit` | Programın çalışmasını sonlandırır. |

### print

Stack içerisindeki ilk değeri alarak standart çıktıya yazdırır.

```text
"Hello world\n"
print
```

Output:

```text
Hello world
```

Print fonksiyonu otomatik olarak yeni satır eklemediği için
gerektiğinde \n karakterini kendimiz kullanmalıyız.

### read

Standart girdiden bir satır okumamızı sağlar.

```text
read
print
```

Bu fonksiyonu özellikle display_b64 ve yasl_interactive
alıştırmalarında kullanacağız.

Kullanım kılavuzunda read fonksiyonunun yorumlayıcının kendi
interactive modunda çalışmadığı belirtiliyor. Bu nedenle read
kullanan örnekleri script dosyası üzerinden çalıştırmalıyız.

### eval

String olarak verilen bir YASL ifadesini ayrıştırarak
çalıştırmamızı sağlar.

```text
"10 20 +"
eval
print
```

Output:

```text
30
```

Normal şartlarda bir karakter dizisi olan ifadeyi eval
fonksiyonu sayesinde çalıştırılabilir bir YASL komutuna
dönüştürebiliyoruz.

Bu fonksiyon özellikle yasl_interactive alıştırmasında
oldukça işimize yarayacaktır.

### exit

Stack içerisinden aldığı değeri programın çıkış kodu
olarak kullanarak programı sonlandırır.

```text
0 exit
```

| Exit Code | Description |
|-----------|-------------|
| 0 | Başarılı sonlanma |
| 1 | Genel hata için yaygın olarak kullanılan değer |

Hata yönetimi gerçekleştirdiğimiz durumlarda programımızın
kontrollü bir şekilde sonlandırılmasını sağlayabiliriz.

## Installation & Setup

Artık YASL programlama dilinin temel çalışma mantığını ve
komutlarını öğrendiğimize göre geliştirme ortamımızı
hazırlayabiliriz.

Geliştirme ortamı olarak Linux x86_64 kullanacağım.

Daha önce Static Linking ve Dynamic Linking bölümlerinde
incelediğimiz yorumlayıcılardan yasl_linux_static dosyasını
kullanmayı tercih ettim.

### 1. Checking System Architecture

Öncelikle işletim sistemimizin işlemci mimarisini kontrol edelim.

```bash
uname -m
```

Expected Output:

```text
x86_64
```

### 2. Checking Interpreter

42 tarafından sağlanan yorumlayıcı dosyasını inceleyelim.

```bash
file yasl_linux_static
```

Çıktı içerisinde aşağıdaki ifadeleri görmeyi bekliyoruz.

- ELF 64-bit
- x86-64
- Statically linked

### 3. Creating Local Binary Directory

42 bilgisayarlarında sudo yetkisine ihtiyaç duymadan
yorumlayıcımızı kullanabilmek için kullanıcı dizinimiz
içerisinde bir binary klasörü oluşturalım.

```bash
mkdir -p "$HOME/.local/bin"
```

### 4. Installing YASL Interpreter

Yorumlayıcının bulunduğu dizinde aşağıdaki komutu çalıştıralım.

```bash
install -m 755 yasl_linux_static "$HOME/.local/bin/yasl"
```

Bu komut yorumlayıcıyı yasl ismiyle ilgili dizine kopyalar
ve çalıştırma izinlerini tanımlar.

### 5. Configuring PATH

YASL yorumlayıcısını herhangi bir dizinden çalıştırabilmek
için ilgili klasörü PATH ortam değişkenine eklememiz gerekiyor.

Zsh kullanıyorsak:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
```

Bash kullanıyorsak:

```bash
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

Kullandığımız Shell'e uygun olan komutu bir kez çalıştırmamız
yeterlidir.

### 6. Verifying Installation

Kurulumun başarılı olup olmadığını kontrol edelim.

```bash
command -v yasl
```

Beklenen dosya yolu:

```text
$HOME/.local/bin/yasl
```

Terminal çıktısında $HOME yerine kullanıcı dizinimizin
gerçek yolu görünecektir.

## Usage & Execution

YASL yorumlayıcısını kullanarak programlarımızı farklı
şekillerde çalıştırabiliriz.

### 1. Interactive Mode

Terminal üzerinden aşağıdaki komutu kullanarak yorumlayıcıyı
etkileşimli modda başlatabiliriz.

```bash
yasl
```

Ardından YASL komutlarımızı doğrudan terminal üzerinden
yazabiliriz.

```text
10 20 + print
```

Output:

```text
30
```

### 2. Script Execution

Hazırladığımız bir YASL scriptini yorumlayıcıya parametre
olarak verebiliriz.

```bash
yasl starters/yasl_hw
```

Bu yöntemde yorumlayıcı belirttiğimiz dosyayı okuyarak
içerisindeki komutları çalıştırır.

### 3. Shebang (#!)

Proje dokümanındaki örnekleri incelediğimizde scriptlerin
doğrudan çalıştırıldığını görüyoruz.

```bash
./yasl_hw
```

Peki işletim sistemi bu dosyanın hangi yorumlayıcıyla
çalıştırılacağını nasıl bilecek?

İşte burada Shebang kavramı devreye giriyor.

Dosyamızın ilk satırına aşağıdaki ifadeyi ekleyebiliriz.

```text
#!/usr/bin/env yasl
```

| Expression | Description |
|------------|-------------|
| `#!` | Shebang başlangıcı |
| `/usr/bin/env` | PATH üzerinden programı bulur. |
| `yasl` | Kullanılacak yorumlayıcı |

Bu yöntem sayesinde yorumlayıcının mutlak dosya yolunu
script içerisine yazmamıza gerek kalmıyor.

### 4. Executable Permissions

Scriptlerimizi doğrudan çalıştırabilmek için çalıştırma
izinlerinin bulunması gerekiyor.

```bash
chmod +x starters/yasl_*
chmod +x main_course/display_b64
chmod +x dessert/mandel
```

### 5. Command Line Arguments

YASL bir script çalıştırıldığında komut satırı argümanlarını
Stack içerisine yerleştirir.

Bu nedenle bazı durumlarda işlemlerimize başlamadan önce
mevcut argümanları temizlememiz gerekebilir.

Kullanım kılavuzunda bunun için aşağıdaki ifade kullanılıyor.

```text
#!
```

Burada daha önce öğrendiğimiz iki farklı yapı birlikte
kullanılıyor.

- `#` → Repeat Modifier
- `!` → Drop Operator

Argüman sayısı kadar Drop işlemi gerçekleştirerek başlangıç
argümanlarını temizleyebiliyoruz.

Argümanları kullanacağımız alıştırmalarda ise doğrudan
temizlemek yerine ihtiyacımıza göre işlememiz gerekiyor.

### 6. Manual Example

YASL kullanım kılavuzunda verilen örneği Linux çalışma
ortamımıza uygun bir Shebang ile inceleyelim.

```text
#!/usr/bin/env yasl

#!  // drop arguments

"YASL\n"
"my name is "
"Hello, "
#
#print
```

Output:

```text
Hello, my name is YASL
```

Yukarıdaki örneği adım adım inceleyelim.

| Operation | Description |
|-----------|-------------|
| `#!/usr/bin/env yasl` | Yorumlayıcıyı belirler. |
| `#!` | Komut satırı argümanlarını temizler. |
| `"YASL\n"` | Stack içerisine String ekler. |
| `"my name is "` | Stack içerisine String ekler. |
| `"Hello, "` | Stack içerisine String ekler. |
| `#` | Stack içerisindeki eleman sayısını ekler. |
| `#print` | Eleman sayısı kadar print işlemi gerçekleştirir. |

Burada dikkat edersek mesajı oluşturan String ifadelerini
ekrana yazdırmak istediğimiz sıranın tersine ekledik.

Bunun sebebi projenin en başında öğrendiğimiz LIFO
prensibidir.

### 7. Execution Commands

Proje ana dizininden scriptlerimizi aşağıdaki komutlarla
çalıştırabileceğiz.

#### Starters

```bash
./starters/yasl_hw
./starters/yasl_aff_param Hello World 42
./starters/yasl_do 21 + 42
./starters/yasl_repeat 3 Hello
./starters/yasl_fact 5
./starters/yasl_split "," "Hello,World,42"
./starters/yasl_interactive
```

#### Main Course

```bash
./main_course/display_b64 < img1.rgb.b64
```

#### Dessert

```bash
./dessert/mandel 250 70
```

Bu komutlar ilgili scriptlerin geliştirilmesi tamamlandığında
kullanacağımız çalıştırma örnekleridir. Görüntü dosyasının
yolu bulunduğu dizine göre düzenlenmelidir.

## Development Journey

Buraya kadar proje dokümanını, bizlere sağlanan kaynakları,
YASL programlama dilinin çalışma mantığını, temel komutlarını
ve geliştirme ortamının nasıl hazırlanacağını inceledik.

Başlangıçta yalnızca bir Stack veri yapısı üzerinden yola
çıkmışken artık birden fazla Stack kullanarak nasıl işlem
gerçekleştirebileceğimizi, fonksiyonlar oluşturabileceğimizi
ve programın çalışma akışını nasıl kontrol edebileceğimizi
öğrendik.

Artık teorik olarak öğrendiğimiz bilgileri uygulamaya
geçirme zamanı geldi.

Bundan sonraki süreçte her alıştırmayı ayrı ayrı ele alarak
kullandığım algoritmaları, aldığım teknik kararları,
karşılaştığım problemleri ve geliştirdiğim çözümleri
bu README üzerinden paylaşmaya devam edeceğim.

İlk durağımız Exercise 00 - yasl_hw.