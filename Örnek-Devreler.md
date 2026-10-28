# Örnek devreler

Örnekler **Dosya → Örnekler** menüsünden ya da açılış ekranındaki **Örnekler** düğmesinden açılır. Her örnek yeni, adsız bir belge olarak açılır; istediğiniz gibi değiştirip kaydedebilirsiniz. Her devrenin altında ne deneneceği yazar.

| Örnek | Ne öğretir | Denemek için |
|---|---|---|
| Butonla lamba yakma | En basit kumanda, kesik çalışma | S1'i basılı tutun |
| Mühürleme (start-stop) | Kontaktörün kendini tutması | S1'e kısa basın, sonra S0 |
| Termik korumalı direkt yol verme | Kumanda + güç devresi, termik röle | Motorun mil yükünü %200'e çıkarın: termik atar, H2 arıza lambası yanar |
| Kesik ve sürekli çalışma | Jumelli butonla kesik çalışma | S1 sürekli, S2 basılı tuttukça |
| İleri-geri çalışma | Kontaktör kilitlemesi, faz değiştirme | S1 ileri, S2 geri; K1 çekiliyken S2 çalışmaz |
| Yıldız-üçgen yol verme | Kalkış akımını düşürme, zaman rölesi | Pens ampermetreyi motor kablosuna takıp MAX'a bakın |
| Sıralı çalışma | Bir motor diğerinden önce çalışmalı | S2, M1 çalışmadan M2'yi çalıştırmaz |
| Şamandıralı otomatik pompa | Seviye şalteri, otomatik kumanda | Şamandıranın seviyesini kaydırın |
| Kaçak akım rölesi ve gövde kaçağı | Hayat koruma, topraklama | Motorda "Gövde kaçağı oluştur" ile F1 atar; PE kablosunu silip tekrar deneyin |
| 24 V kumanda devresi | Kumanda trafosu, sekonder sigortası | Bobini 230 V seçin: çekmez |
| Termostatla ısıtıcı | Sıcaklık kontrolü, ayar farkı | Termostatın sıcaklığını kaydırın |
| Sayıcı ile adet sayma | Sayıcı, sıfırlama | S1'e beş kez basın, S2 sıfırlar |
| Flaşörlü ikaz | Flaşör rölesi, sesli ikaz | S1 alarmı başlatır, S0 susturur |
| Yaklaşım sensörü (PNP, 24 V DC) | 3 kablolu sensör, DC güç kaynağı | Sensöre tıklayın; 230 V'a bağlarsanız yanar |

Örnekler programın içinde kodla kurulur ve her sürümde otomatik testlerle denenir; bu yüzden her zaman çalışır durumdadır.

![Antetli sayfa](https://raw.githubusercontent.com/alperenyardim30-hash/BobinKumanda/main/docs/images/antetli-sayfa.png)
