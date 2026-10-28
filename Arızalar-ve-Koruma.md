# Arızalar ve koruma

Bobin Kumanda devreyi gerçek bir elektrik devresi gibi hesapladığı için birçok arıza ayrıca programlanmadan kendiliğinden ortaya çıkar. Sorun olduğunda **Sorunlar** sekmesi ne olduğunu, nedenini ve nasıl düzeltileceğini yazar; sorunun üstüne tıklamak ilgili elemanı gösterir.

## Kısa devre

- Bir faz, başka bir faza, nötre ya da toprağa yük üzerinden geçmeden bağlanırsa akım yükselir.
- **Koruma yoksa** simülasyon durur, kısa devre yolu kırmızı yanıp söner.
- **W otomatı ya da sigorta varsa** koruma elemanı atar, simülasyon sürer; kısa devre yolu yine gösterilir. Sorunu giderip W otomatının koluna tıklayın ya da sigortayı değiştirin.
- Sık nedenler: ileri-geri veya yıldız-üçgen devresinde kilitleme kontağının unutulması, kablonun yanlış klemense bağlanması.

## Aşırı yük ve termik röle

- Motorun mil yükü arttıkça (motoru seçip "Mil yükü" kaydırıcısı) akımı artar.
- Termik röle akım × zaman ısınmasıyla atar: anma akımının 1,5 katında birkaç dakika, 7 katında birkaç saniye.
- Atınca 95-96 kontağı kontaktörü bıraktırır, 97-98 arıza lambasını yakar. Röle **soğumadan resetlenemez**.
- Termik röle yoksa motor ısınır ve sonunda yanar.

## Faz eksikliği

Üç fazdan biri gelmezse duran motor kalkamaz, uğuldar ve fazla akım çeker. Faz koruma rölesi bu durumda motorun çalışmasını engeller; faz sırası ters olduğunda da çıkışını bırakır.

## Kaçak akım ve gövde kaçağı

- Motoru seçip **Gövde kaçağı oluştur / kaldır** düğmesine basın: sargıdan gövdeye bir yalıtım hatası oluşur.
- Gövde PE'ye bağlıysa kaçak akım toprağa akar ve **30 mA kaçak akım rölesi** hemen açar.
- Gövde PE'ye bağlı değilse gövdede tehlikeli **dokunma gerilimi** oluşur; program bunu kırmızı uyarıyla gösterir. Topraklamanın neden gerekli olduğunu göstermenin iyi bir yolu.
- Kaçak akım rölesinin **Test** düğmesi röleyi açar; gerçek panolarda ayda bir yapılması gereken denetimdir.

## Bobin ve yük arızaları

- 230 V'luk bir bobini iki faz arasına (400 V) bağlamak bobini yakar.
- AC bobine DC gerilim vermek, düşük DC direnci yüzünden bobini yakar.
- 24 V bobin 230 V'ta yanar; 230 V bobin 24 V'ta çekmez ("bobin gerilimi yetmiyor" uyarısı).
- Yaklaşım sensörü 230 V'a bağlanırsa yanar; 10-30 V DC ile çalışır.
- Kumanda trafosunun sekonderi korumasız kısa devre edilirse trafo yanar.
