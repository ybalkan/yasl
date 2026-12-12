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