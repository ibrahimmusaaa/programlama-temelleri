# Araç Galerisi Kayıt Formu

Şifre zorluğunu belirleyen kodlar yazıldı ve GitHub’daki araç galerisi kod dosyasına eklendi.

Zayıf, orta ve güçlü şifre denemelerinin ekran görüntüleri aşağıdadır.

### Zayıf şifre

<img width="426" height="655" alt="image" src="https://github.com/user-attachments/assets/836325d1-f662-439f-9233-0a82e5fffdbd" />

### Orta şifre

<img width="651" height="728" alt="image" src="https://github.com/user-attachments/assets/508c608e-b043-48b5-9553-eb110b0cd0f0" />

### Güçlü şifre

<img width="522" height="693" alt="image" src="https://github.com/user-attachments/assets/c36df13e-2b64-4425-93b0-4e8f7119d41a" />

## Araç girişi ve hasar kaydı

Galeride ayrıca araç girişi ve hasar kaydı sistemi vardır.

<img width="438" height="562" alt="image" src="https://github.com/user-attachments/assets/829b36ae-6fc3-49cf-a1ad-c2734226a76f" />

# 11. hafta: Arama ve sıralama

Fiyat alanı: Araç ekleme formuna fiyat alanı eklendi. Yalnızca 1 ve üzeri tam sayı kabul edilir ve fiyat adıyla kaydedilir.
Vitrin: Eski “Galerideki araçlar” listesinin yerini aldı. Tüm araçları gösterir ve giriş yapmadan da görülür.
Arama: Araç adı veya markaya göre arama yapılır. Büyük/küçük harf fark etmez.
Sıralama: Fiyat (düşükten yükseğe), fiyat (yüksekten düşüğe) ve araç adı (A-Z).
Kendi sıralama fonksiyonu: Arabaları fiyata göre sıralayan kabarcik_sirala yazıldı.
Kullanıcı adı denetimi: Daha önce alınmış bir adla kayıt olunmak istenirse “Kullanıcı adı alınmış” uyarısı çıkar.
kabarcik_sirala ve usort karşılaştırması

kabarcik_sirala yan yana duran iki arabanın fiyatını karşılaştırır, soldaki pahalıysa yerlerini değiştirir. Bir turda hiç değişiklik olmazsa durur. En kötü durumda yaklaşık n² karşılaştırma yapar.

usort PHP’nin hazır sıralama fonksiyonudur ve büyük listelerde daha hızlıdır (yaklaşık n log n).

İki yöntemin sonucu karşılaştırılır ve vitrinin altına “aynı” veya “farklı” diye yazılır.

kodlar githubda kodlar kısmına eklendi

localhostumdaki ödevin örneği:

<img width="610" height="750" alt="image" src="https://github.com/user-attachments/assets/b10d3bd7-841d-48c8-910e-bcd485960a7c" />


# 12. hafta ödevi yapıldı sitecanlıya alındı canlıdan görülebilir
### canlı adresi: ibrahimmusacom.tr
