# HTTP Hakkında

HTTP’nin temelde ortaya çıkış hikayesi, birkaç üniversite birbilerine döküman paylaşmak istiyor. Bunun için de POST, GET,DELETE requestleri (istekleri) ve karşılığında da response (cevap) olan bir yapı doğuyor. HTTP’de bir request var ise karşılığında da response alırsın ve böyle bir döngü vardır. 

**TCP’deki üçlü el sıkışma bize ne katıyor, neden böyle bir yapı tasarlanmış?**
![csrf1](https://github.com/gokhangokcen1/mdisec-notlari/blob/main/web-security-pics/0x2-csrf/csrf1.png?raw=true)
Çünkü üçlü el sıkışma tamamlandığı zaman aslında sen karşında konuşmak istediğin kişiyi doğrulamış oluyorsun. 

Fakat HTTP’de eksiklik olarak protokün kendisinde bir ***`authentication`*** yok. Bunun haricinde bir eksiklik olarak da stateless bir yapısı var. 

HTTP’de iki yapı vardır. Bir `header` ve bir `body`

```
HEADER KISMI:

POST /index.html HTTP/1.1
Host: mdisec.com
User-Agent:

BODY KISMI:
{'name':'mehmet'}
```

**Neden böyle iki yapı var?**

Header’da önemli bilgiler yer alıyor. Bunun haricindeki diğer bilgiler de body’de gidiyor. Bu yapı yalnızca request için değil response için de aynıdır. Browser’a önemli bir iş yaptırılacaksa bu her zaman Header kısmında yer alır. Daha fazla bilgi için araştırma konusu: `HTTP Security Headers`

## HTTP vs HTTPS

Protokol açısından HTTP ve HTTPS arasında herhangi bir fark yok. HTTPS’te arkada çalışan protokol yine HTTP’dir fakat yalnızca farklı olarak HTTPS, HTTP trafiğinin şifrelenmiş halidir: `Data Encapsulation` . 

## Günümüzde authentication nasıl sağlanıyor? -Cookie

Browser üreticileri, HTTP ile kendi arasında anlaşmış olsun. - Bu doğru bir tabir değildir fakat bu düşünce şekli üzerinden konu daha kolay anlaşılacaktır. - Bu sebeple protokolün kendisinde authentication olmadığı için farklı yöntemler kullanarak bunu sağlamamız gerekiyor. Bunu da  HTTP’de `Cookie` adında bir bölüm ile sağlıyoruz. 

Cookie: sunucu tarafında o userın kim olduğunu belirlememizde yardımcı olacak bir kimlik, bir anahtar

session: bu bilgilerin yazıldığı ve tutulduğu bilgi topluluğu. Sunucuda depolanır, client tarafından değiştirilebilecek bir şey değil. 

```
1. REQUEST (browser gönderdi)
---------------------------------
POST /login HTTP/1.1
Host: mdisec.com

username=mehmet&password=twitch

HTTP RESPONSE (browser aldı)
---------------------------------
HTTP 302 OK
Location: mdisec.com/dashboard
Set-Cookie: SESSION=asdfh98sdgy89adfyg8adfyg89adyfhad8 

```

Burada gönderdiğimiz request sonucunda sunucudan bir cookie aldık. Browser aldığımız bu cookie’yi yerel veritabanına kaydetti.

```
2. REQUEST (browser)
---------------------------------
POST /dashboard HTTP/1.1
Host: mdisec.com
Cookie: SESSION=asdfh98sdgy89adfyg8adfyg89adyfhad8

```

Ve sonrasında gönderdiğimiz her requestte bizim kim olduğumuzu gösteren bir işaret olarak kaydettiği cookie’yi kullandı. Böylelikle biz her request göndereceğimizde tekrardan kullanıcı adı parola yazma durumundan kurtulduk, bizim yerimize browser bunu cookiler yardımı ile yaptı. **Neden uygulama katmanında böyle bir şeye ihtiyacımız var?** Çünkü protokol request ve response döngüsü bittikten sonra önceki döngülerde neler olduğunu tutmuyor. Döngü tamamlandıktan sonra bitiyor ve unutuluyor. 

**Peki browser ilk response’ta aldığı cookie’yi ikinci requestte kullanıyor fakat bunu neye göre yapıyor, kural nedir?** 

Belki de biz bu iki request arasında bir diğer sekmede farklı bir işlem yaptık diyelim. Örneğin:

```
1,5. REQUEST
---------------------------------
GET /23nisankutluolsun HTTP/1.1
Host: hurriyet.com.tr
Cookie: SESSION=asdfh98sdgy89adfyg8adfyg89adyfhad8 ????
```

Browser ilk requestten aldığı cookie’yi burada da kullanacak mı? Daha genel bir soru ile, browser tüm çıkan requestlere bu cookie’yi ekleyecek mi? 

*Hayır* eklemeyecek, peki neye göre ekliyor? 

- **Sadece domain’e baktığı durumu düşünelim**. Kullanıcılarına birer sayfa veren bir internet sitesi düşünelim.
    
    [mehmet.com/lunizz/](http://mehmet.com/lunizz/)  burada [mehmet.com](http://mehmet.com/) genel sitenin adıdır fakat lunizz oradan hizmet alan bir kullancıı
    
    [mehmet.com/emir](http://mehmet.com/emir)  aynı şekilde emir de bu siteden hizmet alıyor. Eğer domain’e göre yani [mehmet.com](http://mehmet.com/)’a göre cookie’yi kullanıyor olsaydı lunizzin cookie’leri emir’e de gidiyor olurdu. Yani hayır domain’e göre bu işlemi yapmıyor. 
    
- path’e bakıyor olsa. Yani cookie’nin kapsamını response’da belirliyor olsa.
    
    ```
    HTTP 302 OK
    Location: mdisec.com/dashboard
    Set-Cookie: SESSION=asdfh98sdgy89adfyg8adfyg89adyfhad8; path=/asdasd 
    ```
    
    Yani biz yine [mdisec.com/dashboard’a](http://mdisec.com/dashboard%E2%80%99a) gidecek olsaydık (path=/dashboard) o zaman cookie ekleyecekti ama path:/asdasd olunca cookie kullanmayacak
    
    ```
    POST /dashboard HTTP/1.1
    Host: mdisec.com
    ```
    
    Bu yol da doğru değil, yukarıdaki örneğe bakacak olursak da [mehmet.com/dashboard](http://mehmet.com/dashboard) ifadesi de yeterli bir ifade değildir. Yani bu da değil. 
    

### Cookie kuralı neye göre belirlenir?

**Browser 3 yapıya bakar:** 

`http://mdisec.com:80/<path>`

1. **Protokol**: Yani burada http
2. **Domain**: [www.mdisec.com](http://www.mdisec.com/)
3. **Port**: Normalde gözükmeyen port numaramız burada 80

fakat domainin başına gelen www. gibi subdomainler çerezlerin düşmesine sebep olur. çünkü artık tamamiyle aynı domain kullanılmıyor. 

### Genel anlamda cookie’den ne anlamalıyız.

Elimizde kullanıcı adı ve parolamız var. Bu ikisini gidip uygulama sunucusuna veriyoruz. O da bize kimlik numarası (id) veriyor. Tekrar oraya geldiğimizde tekrar kayıt yaptırmamıza gerek kalmıyor eğer ki halen daha geçerli bir kimliğe sahip isek daha önceden verdiği kimlik numarasını göstererek işlemimizi yapabiliyoruz.

### Üretilen Cookie sunucu tarafında nerede saklanıyor?

1. DİSK: Klasik cookie’nin bakacağı yer: disk. Örneğin php’de bir cookie oluşturmak adına oturum (session) başlattığında  o session’a yazdığın bilgiler varsayılan olarak /tmp altında diske yazılır. 
    
    Eksisi nedir: kullanıcı sana her requestle geldiğinde sen buradan cookie’yi alacaksın. Diskteki hangi session’a ait klasör bununla alakalı, klasörü bulacaksın. İçeriden dosyayı okuyacaksın, session’a bir şey yazdığında dosyayı güncelleyeceksin. Bu sistemde I/O’a (input / output) sebep olur. Bu sebeple de senin request response döngün yavaşlar. Çünkü işletim sistemi arkada sürekli diske bir şey yazıp siliyor. Bunu yazmak çok önemli bir şey mi? Hayır, çünkü oturum sonlandığında zaten bunlar silinecek. 
    
- web uygulama sayısı 1’den 2’ye çıkarsa ve ön tarafa bu gelen requestleri dağıtmak üzere bir sorumlu (reverse proxy - RP) konulursa bu durumda senin buradaki session’ınını iki web uygulamasında da senkronize etmen gerekir. Çünkü 1. web uygulaması cevap veremediğinde RP, requesti 2. web uygulamasına gönderecek ve bu durumda user’ın kaybolmaması gerekiyor. Bu yapı günümüzde mantıklı ve doğru bir yapı değildir.
1. VERİTABANINDA: Cookie sana geldiğinde veritabanında SELECT sorgusu ile session tablosuna soruyorsun, tabloda varsa user’ın kontrolü yapılmış oluyor ve veritabanından session ile ilgili tüm verileri alınabiliyor.  Aynı zamanda üstteki senkronizasyon problemi de çözülüyor çünkü iki web uygulaması da direkt olarak aynı veritabanından hizmet alabiliyor. Buradaki problem ise veritabanına fazla yük binmesi ve performans kaybı. 
2. REDİS: Hiçbir diske dokunmayan sadece işletim sisteminin aracılığıyla memory’de key-value şeklinde veri tutulan bir servis. Yukarıdaki performans kaybını da burada görmüyoruz çünkü veriyi memory’de tuttuğu için çok hızlı çalışıyor. Redis bir şekilde patlar ve cookie’yi buradan alamaz hale gelirsek de kullanıcı response olarak *302 login* alır.

3. CLIENT’IN KENDİSİNDE: Normalde cookie veriyorduk fakat bu yöntemde cookie vermiyoruz. Onun yerine session’a yazılan her şeyi json şeklinde yazılıyor. 
    
    ```
    REQUEST
    ---------------------------------
    POST /login HTTP/1.1
    Host: mdisec.com
    
    username=mehmet&password=twitch
    
    RESPONSE
    SUNUCU TARAFINDA CONFIG DOSYASINDA BULUNAN SYMMETRIC ECNRYPTION SUPER SECRET KEY
    ------------------------------------------------------------------
    HTTP 302 OK
    Location: mdisec.com/dashboard
    Set-Cookie: SESSION= 
    
    {'IV':'RANDOM_DEGER', 'session_data':ENC}CHECKSUM
    
    ```
    
    Burada kimsenin bilmediği şifrelenmiş rastgele bir key’im var.  Onu kullanarak IV değeriyle de birlikte bir simetrik şifreleme yapıyorsun. Ardından IV kısmındaki verinin hiçbir şekilde değişmediğinden emin olmak için HMAC ile soldaki verinin kendisini alır sonuna key eklersin.
    
    ```
    {'IV':'RANDOM_DEGER', 'session_data':ENC}|HMAC( {'IV':'RANDOM_DEGER', 'session_data':ENC}| + KEY)
    ```
    
    ve böylelikle *******************integrity signature******************* oluşturursun.
    
    ```
    {'IV':'RANDOM_DEGER', 'session_data':ENC}|SIGN
    ```
    
    Oluşan sonucu da BASE64 ile şifrelersin. Elinde uzun şifrelenmiş bir cookie olur. User’a da bunu dönersin. 
    
    ```
    HTTP 302 OK
    Location: mdisec.com/dashboard
    Set-Cookie: SESSION=asdasdasdasdasdasdasdzxcasdxzcasdzxcasdasdafacvxvasdasdxcadbnasvdavbvzxbcvzbcvasbdvabdvasdvabsdvabsvdabd
    ```
    
    Böylelikle cookie client üzerinde tutulur.
    
    Ruby on rails uygulama güvenliği hakkında güzel bir rehber:
    [Securitng Rails Applications - Ruby on Rails Guides](https://guides.rubyonrails.org/security.html)](https://guides.rubyonrails.org/security.html)


***

# CSRF (Cross Site Request Forgery - Siteler Arası İstek Hırsızlığı)

İki farklı sekmede iki işlem yaptığımızı düşünelim. 

Birinci sekmede 18.132.45.78 sitesinde oturum açmış bir şekilde duruyoruz. 

Diğer sekmede ise [www.hacker.com](http://www.hacker.com/) sitesine girdik ve karşımıza “Bu siteye giren bir milyonuncu ziyaretçi oldunuz, tebrikler!” yazısı döndü. Fakat arka planda çalışan kod:

```html
<html>
	
	<img src="http://18.132.45.78/address/delete/17"></img>
	<h1>Bu siteye giren bir milyonuncu ziyaretçi oldunuz, tebrikler!</h1>

<html>
```

Bu siteye girmemiz sonucunda oluşan request:

```
GET /address/delete/17 HTTP/1.1
Host:18.132.45.78
Cookie: XSRF-TOKEN=eyJpdiI6Im5BaHZvZXFOS2d4ZEQXSH LEOTVybVE9PSIS
InZhbHVlIjoidnNMUkhOS2NWZWpYYjJuRXFWenRqMzRDbWtcL1dFbFwveUNiZ1F4QjBNaU1Z
RGNCUjhKXC9wZDRMUOxhQ2U5eng rRlJsdnBRZUdCS2RRS093N1grYULZGC9PSIsIm1hYyI
6IjM3NDAwNzBhMzJjZWU1NjcwNzk4Nj BiMjkzMDlmYTBkNTAzMjMxMzI1Y2NLMGYxZmQONDQ2
OGVjNzVhMzUwNmQifQ%3D%3D; session=eyJpdiI6Ik96YU5pMkdFcHNPdkltSHZ3dksrTHc9PSIsInZhbHVlIjoibldRRW
```

Şimdi, ne oldu? 

İkinci sekmede açtığımız site bizim bilgimiz dahilinde olmadan birinci sekmede açık olan sitede id’si 17 olan verinin silinmesi için request yolladı. Cookie’nin protokol, domain ve port numarasına baktığını söylemiştik, [www.hacker.com](http://www.hacker.com/)’un gönderdiği requestte de bunlar ve path tutuyor. Bu sebeple request gönderebilecek ve arada birinci sekmedeki site bir önlem almadıysa verimiz silinecek. İşte bu zafiyete CSRF (Cross Site Request Forgery - Siteler Arası İstek Hırsızlığı) deniyor. 

## CSRF’in engellenmesi

Bu zafiyetin oluşmaması için, uygulamanın bu requesti gerçekten user’ın kendisi isteyerek mi gönderdi yoksa farkında olmadan mı gönderdi anlaması gerekiyor. Bunu anlayabilmesi için de user’ın hassas operasyonlarda (delete gibi) requestte aynı zamanda csrf_token diye bir verinin de gitmesi gerekiyor. 

```
GET /address/delete/17?csrf_token=ASDASDASDASDASDASDASDASD HTTP/1.1
Host:18.132.45.78
Cookie: XSRF-TOKEN=eyJpdiI6Im5BaHZvZXFOS2d4ZEQXSH LEOTVybVE9PSIS
InZhbHVlIjoidnNMUkhOS2NWZWpYYjJuRXFWenRqMzRDbWtcL1dFbFwveUNiZ1F4QjBNaU1Z
RGNCUjhKXC9wZDRMUOxhQ2U5eng rRlJsdnBRZUdCS2RRS093N1grYULZGC9PSIsIm1hYyI
6IjM3NDAwNzBhMzJjZWU1NjcwNzk4Nj BiMjkzMDlmYTBkNTAzMjMxMzI1Y2NLMGYxZmQONDQ2
OGVjNzVhMzUwNmQifQ%3D%3D; session=eyJpdiI6Ik96YU5pMkdFcHNPdkltSHZ3dksrTHc9PSIsInZhbHVlIjoibldRRW
```

![csrf2](https://github.com/gokhangokcen1/mdisec-notlari/blob/main/web-security-pics/0x2-csrf/csrf2.png?raw=true)
asıl sitemizin kodlarında yukarıdaki delete kısmındaki linkin sonuna aşağıda seçili olan csrf_token’ı eklersek bunun isteyerek olup olmadığını anlayabiliriz. Olması gerekeni sitedeki kayıt kısmındaki requestten daha iyi bir şekilde görebiliriz.
![csrf3](https://github.com/gokhangokcen1/mdisec-notlari/blob/main/web-security-pics/0x2-csrf/csrf3.png?raw=true)

![csrf4](https://github.com/gokhangokcen1/mdisec-notlari/blob/main/web-security-pics/0x2-csrf/csrf4.png?raw=true)

asıl sitemizin kodlarında yukarıdaki delete kısmındaki linkin sonuna aşağıda seçili olan csrf_token’ı eklersek bunun isteyerek olup olmadığını anlayabiliriz. Olması gerekeni sitedeki kayıt kısmındaki requestten daha iyi bir şekilde görebiliriz.

![csrf5](https://github.com/gokhangokcen1/mdisec-notlari/blob/main/web-security-pics/0x2-csrf/csrf5.png?raw=true)

Web uygulaması burada gizlice bir token değeri üretip request formuna gizli değer (hidden value) olarak koydu. Bu hidden value user’ın session’ı ile ilgili. Yani bu value yalnızca bu user’a ait. Bunu koyduğu için dönen response’da yine aynısını görünce kullanıcının bunu isteyerek yapıp yapmadığını web uygulaması anlayabiliyor. [www.hacker.com](http://www.hacker.com/) bu hidden value’u bilmediği için siteden gönderdiği request web uygulaması tarafından tespit edilecek ve kullanıcının kendisinin göndermediğini görerek bu requestteki delete işlemini gerçekleştirmeyecek. 

Burp Suite’de sağ tıklayıp Engagement tools > Generate CSRF PoC diyip html’i alalım.

![csrf6](https://github.com/gokhangokcen1/mdisec-notlari/blob/main/web-security-pics/0x2-csrf/csrf6.png?raw=true)
![csrf7](https://github.com/gokhangokcen1/mdisec-notlari/blob/main/web-security-pics/0x2-csrf/csrf7.png?raw=true)
Aldığımız html’i www.hacker.com’a koyup kullanabilirdik fakat işaretli yerdeki csrf token’ı biz bilmediğimiz için yollayacağımız request başarılı olamayacaktı.

***
## CSRF Token’ı nerede tutuluyor?

CSRF Token, session boyunca yaşayan ve sabit olan bir değer. Bu sebeple session nerede tutuluyorsa o da aynı yerde tutulabilir. 

Her zaman session ile aynı yerde mi tutmamız gerekir? Hayır, user’ın kendi cookie’sinde de tutulabilir. Yukarıdaki örneğimizde olan da buydu. Peki, adam cookie’yi görebiliyor bu token’ı da onun yanına koyarsak bir zafiyet çıkmaz mı? Hayır, çünkü cookie ***kullanıcının*** siteye gönderdiği ilk requestin içinde görünür. hacker sitesindeki kişi kullanıcının site ile arasında olan request response döngüsünü göremiyor. CSRF’in cookie’de saklanması durumunda korunma yöntemi olarak da body’deki token ile cookie’deki token değerlerini karşılaştırarak CSRF’ten korunmuş olabiliriz.
![csrf8](https://github.com/gokhangokcen1/mdisec-notlari/blob/main/web-security-pics/0x2-csrf/csrf8.png?raw=true)


***
### REST API olduğunda nasıl olacak?

Burada artık cookie yok, onun yerine origin var. 

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/2f6ee01e-e9d6-45c1-aa9f-1e9a3212eae5/Untitled.png)

Bu yapıda CSRF var mı? Yok. Çünkü browser requesti buradaki [hacker.com](http://hacker.com/)’a gönderirken cookie’leri otomatik ekliyor. O yüzden sen header’daki alanlara erişemezsin çünkü POST request gönderirken Authorization header’ına (oturum anahtarının taşındığı yer) değer yazman gerekecek fakat buraya ne yazacağını bilemezsin. ***Bu sebeple de CSRF bu durumda yoktur.*** 

> [hacker.com](http://hacker.com/)’da bu requesti oluşturmak isteseydik nasıl oluşturacaktık? `script`tagleri arasında bir AJAX sorgusu çalıştırmak gerekiyor, ancak o AJAX da Same Origin Policy’e (SOP) takılacak. SOP, browser’ın bu HTTP get talebinin cevabını [hacker.com](http://hacker.com/) görebilir mi, göremez mi sorusuna cevap veriyor. SOP Bypass’ları daha sonra işlenecek.
> 
> 
> ```html
> <html>
> 
> <script>
> 
> AJAX
> 
> SOP
> 
> </script>
> 
> </html>
> ```
>


***
# **SameSite Cookie**

Browser, [facebook.com](http://facebook.com/)’a request gönderiyor. cookie set ediliyor fakat burada farklı olarak “SameSite (aynı site)” olarak set edilip kaydediliyor. Farklı bir siteye girdiğimizde de [facebook.com](http://facebook.com/)’a request giderse ve cookie otomatik eklenirse CSRF zafiyeti doğduğunu biliyoruz. SameSite bunun önüne geçmek için diyor ki: bu cookie yalnızca set edildiği sitede geçerli olsun. Böylelikle Farklı sitelerden gelen requestleri engelleyerek CSRF zafiyetinin önüne browser’da geçiliyor. 

# E-ticaret SameSite ilk çıktığında nasıl çökmüştü?

E-ticaretin kalbi ödemedir. Ödeme nasıl oluyor: sepete bir şey ekle, kontrol sayfasına gelip sepettekileri onayladın, ödeme kısmında kredi kartını seçtin ve kredi kartı bilgilerini girdin. Site burada seni bankanın 3D ödeme sistemine yönlendiriyor ve SMS kodunu doğru girdiğinde tekrar e-ticaret sitesine geri döneceksin. Bu sefer başka bir siteden geldiğinden dolayı samesite senin session cookie’lerini eklemiyor. Doğal olarak ödemeyi tamamlayıp geri e-ticaret sitesine geri geldiğinde “ödeme başarıyla tamamlandı” işlemini backend yapacak ama artık seni tanımıyor çünkü cookie’n yok. O yüzden hiçbir e-ticaret sitesi ödeme yapamıyor. Bunun çözümü de IFrame entegrasyonu ile bankacılık sistemini de bu işlem zincirine katmak.