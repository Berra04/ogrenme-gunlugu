# SQL'de INNER JOIN Kullanımı

## Nerede karşılaştım?
Bu konuyla ilk olarak Endüstri mühendisliği 2. sınıfta aldığım Veritabanı Yönetim Sistemleri dersinde karşılaştım.
## Ne öğrendim?
INNER JOIN kullanarak iki farklı tablodaki verileri ortak bir sütun üzerinde birleştirebiliyoruz. ON ifadesiyle hangi sütunları eşleştireceğimizi belirliyoruz. İşlem sonucunda sadece seçtiğimiz iki tabloda eşleşen veriler bize gösteriliyor.
Özellikle bir işletmede ürün, stok ve sipariş bilgilerinin farklı tablolarda tutulabileceğini düşündüğümüzde bu işlemin veri analizi yaparken oldukça kullanışlı olduğunu söyleyebiliriz.
## Örnek
Bir işletmenin ürün ve sipariş bilgilerinin iki ayrı tabloda tutulduğunu varsayalım. Ürünler tablosunda ürün ID'leri ve ürün isimleri, Sipariş tablosunda ise ürünlerin isimleri yerine ürün ID'leri, sipariş ID'leri ve sipariş miktarları bulunuyor. INNER JOIN kullanarak yeni bir tabloda hangi üründen kaç adet sipariş verildiğini ürün isimleriyle bir arada görebiliriz.

**Ürünler tablosu**

| urun_id | urun_adi |
|---|---|
| 1 | Bilgisayar |
| 2 | Klavye |
| 3 | Mouse |

**Siparişler tablosu**

| siparis_id | urun_id | miktar |
|---|---|---|
| 101 | 1 | 10 |
| 102 | 2 | 25 |
| 103 | 3 | 15 |

**SQL sorgusu**

```sql
SELECT urunler.urun_adi, siparisler.miktar
FROM urunler
INNER JOIN siparisler
ON urunler.urun_id = siparisler.urun_id;
```

**Beklenen sonuç tablosu**

| urun_adi | miktar |
|---|---|
| Bilgisayar | 10 |
| Klavye | 25 |
| Mouse | 15 |
 
Örneğimizde INNER JOIN kullanarak iki tabloyu urun_id sütunu üzerinden birleştirdik. Böylece hangi üründen kaç adet sipariş verildiğini tek bir tabloda görebiliyoruz.

## Kaynak
W 3 Schools https://www.w3schools.com/sql/sql_join_inner.asp
