# Hızlı başlangıç: ilk devreniz

Bu sayfada bir mühürleme (start-stop) devresini adım adım çizip çalıştıracağız.

## 1. Beslemeyi yerleştirin

Soldaki paletin **Besleme** grubundan **L1 fazı**'nı sürükleyip sol üste, **Nötr (N)**'u sağ üste bırakın.

## 2. Butonlar ve bobin

- <kbd>D</kbd> tuşuna basın: stop butonu (S0) farenin ucunda gelir, tıklayıp yerleştirin.
- <kbd>B</kbd> ile start butonu (S1), <kbd>K</kbd> ile kontaktör bobini (K1) ekleyin. Hepsini aynı yükseklikte, soldan sağa dizin.
- <kbd>A</kbd> ile bir NO kontak ekleyin, S1'in altına koyun. Etiketi otomatik olarak **K1** olur: bu kontak K1 bobini çekince kapanacak.

## 3. Kabloları çekin

Bir klemense (elemanın ucundaki nokta) tıklayın, sonra bağlanacağı klemense tıklayın:

1. L1 → S0'ın sol ucu
2. S0'ın sağ ucu → S1'in sol ucu
3. S1'in sağ ucu → K1 bobininin A1 ucu
4. K1'in A2 ucu → N
5. K1 kontağının sol ucunu S1'in sol ucuna giden kabloya, sağ ucunu S1'in sağ ucuna giden kabloya bağlayın (kablonun ortasına tıklamak ek noktası oluşturur).

Kablolar dik açılı olarak kendiliğinden çizilir; L1'e bağlı kablolar kahverengi, N'ye bağlılar mavi olur.

## 4. Çalıştırın

- <kbd>F5</kbd>'e basın.
- S1'e kısa tıklayın: K1 çeker ve kendi kontağıyla kendini tutar (mühürlenir). Kablolarda akan turuncu noktalar akımın yolunu gösterir.
- S0'a tıklayın: K1 bırakır.
- Alttaki **Olay günlüğü** her şeyin sırasını yazar.

## 5. Kaydedin

<kbd>Ctrl</kbd>+<kbd>S</kbd> ile `.bobin` olarak kaydedin. **Dosya → Belge bilgileri**'ne adınızı yazıp **Resim olarak kaydet** ile antetli bir PNG alabilirsiniz.

## Sonra ne yapmalı?

- K1'in güç devresine bir motor bağlayın: **Ekle → Kontaklar → Ana kontaklar (3 kutup, NO)** ve **Motorlar → Üç fazlı motor**. Beslemeyi **Üç faz besleme**'den alın.
- [[Örnek Devreler]] sayfasındaki devreleri açıp inceleyin.
- Bilerek hata yapın: kilitlemesiz bir ileri-geri devresi kurun ve iki butona birden basın. Program kısa devreyi gösterip nedenini anlatır.
