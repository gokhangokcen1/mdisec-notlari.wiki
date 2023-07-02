# SQL Injection zafiyetinin tanımı
Saldırganların yazdığınız web yazılımını kullanarak veritabanında kendi SQL sorgularını çalıştırabilme işidir. 

# SQL'i anlamak
```sql
SELECT 1; 

/* 
+---+
| 1 |  id
+---+
| 1 | kolon
+---+
 */

SELECT 2-1;

/* 
+-----+
| 2-1 |  
+-----+
|  1  | 
+-----+
 */

SELECT 2+1;

/* 
+-----+
| 2+1 |  
+-----+
|  3  | 
+-----+
 */

SELECT '2-1';

/* 
+-----+
| 2-1 |  
+-----+
| 2-1 | 
+-----+
 */

SELECT '2'-'1'; 

/* 
+---------+
| '2'-'1' |  
+---------+
|    1    | 
+---------+
stringi int'e cast ediyor
 */

SELECT '2'+'1';  

/* 
+---------+
| '2'+'1' |  
+---------+
|    3    | 
+---------+
string concatenation değil yine inte cast ediyor
 */

SELECT '2'+'a'; 
/* 
+---------+
| '2'+'a' |  
+---------+
|    2    | 
+---------+
string'i int'e cast etti ama a'yı inte çeviremediği için 0 aldı
 */

SELECT 'b'+'a';

/*
+---------+
| 'b'+'a' |  
+---------+
|    0    | 
+---------+
 */

SELECT '2' '1';

/*
+---------+
|    2    |  
+---------+
|    21   | 
+---------+
boslugu string concatenation olarak algılıyor.
 */

SELECT concat('2','1');

/*
+---------------------+
|  concat('2','1')    |  
+---------------------+
|         21          | 
+---------------------+
yukarıdaki sorgu ile tamamen aynı sonuç döner
 */

SELECT '2' '1' 'a';

/*
+---------+
|    2    |  
+---------+
|   21a   | 
+---------+
 */

SELECT '2' '1' 'a'-1;

/*
+---------------------+
|    '2' '1' 'a'-1    |  
+---------------------+
|        20           | 
+---------------------+
 */

SELECT 2^1;

/*
+-------+
|  2^1  |  
+-------+
|   3   | 
+-------+
 */

SELECT 2^2;

/*
+-------+
|  2^2  |  
+-------+
|   0   | 
+-------+

^, XOR operandı
 */

SELECT !1;

/*
+-------+
|  !1   |  
+-------+
|   0   | 
+-------+
 */

SELECT ~1;

/*
+--------------------------+
|           ~1             |  
+--------------------------+
|   18446744073709551614   | 
+--------------------------+
max integer input
 */

```

Farklı veritabanı yönetim dillerinde bu operandlar da farklı sonuçlar doğurur. 

```sql
create database test; //test veritabanı oluşturduk. 

use test;

CREATE TABLE users ( //internetten tablo bulup oluşturduk
id INT(6) UNSIGNED AUTO_INCREMENT PRIMARY KEY,
firstname VARCHAR(30) NOT NULL,
lastname VARCHAR(30) NOT NULL
);

INSERT INTO users (firstname, lastname) VALUEs ('mehmet','ince'); //mehmet ince kullanıcısını ekledik

select * from users; //users tablosundaki her şeyi getir.
/*

+----+------------+----------+
| id | firstname  | lastname |
+----+------------+----------+
| 1  | mehmet     |   ince   |
+----+------------+----------+

*/ 

INSERT INTO users (firstname, lastname) VALUEs ('mehmet ','ince'); //mehmet isminin sonuna bir boşluk koyduk
INSERT INTO users (firstname, lastname) VALUEs ('mehmet  ','ince'); // bir bışluk daha koyduk

/*

+----+------------+----------+
| id | firstname  | lastname |
+----+------------+----------+
| 1  | mehmet     |   ince   |
+----+------------+----------+
| 2  | mehmet     |   ince   |
+----+------------+----------+
| 3  | mehmet     |   ince   |
+----+------------+----------+
| 4  | mehmet     |   ince   |
+----+------------+----------+

*/ 

select * from users WHERE firstname = 'mehmet';

/*

+----+------------+----------+
| id | firstname  | lastname |
+----+------------+----------+
| 1  | mehmet     |   ince   |
+----+------------+----------+
| 2  | mehmet     |   ince   |
+----+------------+----------+
| 3  | mehmet     |   ince   |
+----+------------+----------+
| 4  | mehmet     |   ince   |
+----+------------+----------+
sonuna space eklememize rağmen hepsini getiriyor.

SELECT'te veritabanı varsayılan olarak döndüğü verinin üzerinde 
boşluğu gözardı etmezken burada gözardı ediyor. 
*/ 

```

Bu durum siber güvenlikte önemlidir çünkü ‘mehmet’ adına sahip bir yönetici olduğu senaryoyu düşünelim. Biz gidip ‘mehmet ‘ ismini oluşturarak sisteme kaydımızı yapalım. Parolamı unuttum dediğinde sistem bizi ismimize (firstname) göre işlem yaparsa bu durum manipüle edilebilir çünkü INSERT’te ‘mehmet’ ile ‘mehmet ‘ isimlerinin aynı şekilde ele alındığını gördük. 

Bu bizim websitemizin adresi:
> `www.x.com/?id=1`

Websiteye giden istek sonucu tetiklenen backend yapısı:
```python

id = request.get('id') #kullanıcıdan id parametresini aldık

query = "SELECT * FROM haberler WHERE id ="+id

result = db.execute(query)

if result.size() > 0: #demek ki veritabanından bir veri döndü
	for i in result: #result'ın her birinde dön
		print(i.title) #her dönen verinin title'ını (başlığını) döndür
else:
	print("haber yok") #veritabanından veri dönmüyorsa da "haber yok" yazdır.

```

> Penetration testinde (Sızma testinde) kod kısmını görmeyiz, göreceğimiz şey internet sitesinden dönen cevaptır (response).


***

`www.x.com/?id=1`  şeklinde siteye gittiğimizde arkada çalışan sorgu:
```sql
SELECT * FROM haberler WHERE id = 1;
```

Bu sorgu çalışır, bir önceki users tablomuzda deneyecek olursak da:
```sql
SELECT * FROM users WHERE id = 1;

/*

+----+------------+----------+
| id | firstname  | lastname |
+----+------------+----------+
| 1  | mehmet     |   ince   |
+----+------------+----------+

*/
```

`www.x.com/?id=1` sitesine yaptığımız sorgunun response’unun basitçe şöyle olduğunu düşünelim.
```html
<html>
MDISEC
</html>
```

sonrasında `www.x.com/?id=2` sitesine gidelim. Bu sefer arkada çalışan sorgu:
```sql
SELECT * FROM haberler WHERE id = 2;
```
ve response:
```html
<html>
LUNIZZ
</html>
```

Şimdi de `www.x.com/?id=2-1` yazalım
```sql
SELECT * FROM haberler WHERE id = 2-1; 
//bu sorgunun 1 sonucunu getirdigini SQL'i anlamak kısmında ogrendik
```
response olarak yine aşağıdaki gözükecek.
```html
<html>
MDISEC
</html>
```

Genel güvenlik zafiyetleri için 2 tane hikaye vardır.

1. Zafiyetin tespiti
2. Zafiyetin sömürülmesi

Tespit, elinde kaynak kod olsa onu okuyarak tespit edilebilir fakat hacker’ın elinde kod olmadığı için sistemin çalışma şeklini anlayarak zafiyetin tespitini yapmalı. 

Sorguların 1 ve 2 olarak yapılması geliştirici için beklenen bir davranıştır (expected behaviour) fakat 1 için yapılacak sorguyu 2-1 şeklinde yazmak beklenmeyen ve standart olmayan bir davranıştır ve bu yolla zafiyetin tespiti yapılabilir.

SQL Injection bulurken her zaman kendinize bir referans noktası seçilir, bizim bu örneğimizde ise referans noktamız hemen aşağıdadır, bu beklenen davranıştır (expected behaviour):

```
www.x.com/?id=1

SELECT * FROM haberler WHERE id = 1;

<html>
MDISEC
</html>
```

Sen veritabanına bir işlem yaptırtıp yine aynı referans noktana dönebiliyorsan ******************************************************planladığın işlem veritabanında çalıştı demektir.****************************************************** Yani sen çalışan sorgunun sonuna ne yazarsan yaz çalışacak demektir.
```
www.x.com/?id=1

SELECT * FROM haberler WHERE id = 1asdasdasd;

<html>
MDISEC
</html>
```

Veritabanına direkt erişimin var gibi ama senden önce yazılanlardan kurtulamıyorsun. Her SQLi vakasında limitasyonları anlamak gerekmektedir. sondaki 1 değiştirilebilir fakat önceki kısımlar sizin elinizde değildir geliştiricinin varsayılan olarak ayarladığı kısımlardır. Burada yapılması gereken kendi sorgunu buna ekleyebilmektir.

Veritabanında peşpeşe sorgu yazmaya imkan sağlayan bir operand vardır: UNION
## UNION SQL Injection
# UNION SQL Injection




