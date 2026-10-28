# Sık sorulan sorular

**Kontak neden bobinle birlikte çalışmıyor?**
Kontaklar bobinlerini etiketten tanır. Kontağı seçip sağ paneldeki "Bağlı olduğu bobin" kutusunda doğru etiketin (K1 gibi) yazdığından emin olun. Bobini olmayan kontak için Sorunlar sekmesinde uyarı çıkar.

**Bobin neden çekmiyor?**
Bobin anma geriliminin en az %85'ini görmelidir. Bobin gerilimini (230 V AC, 24 V AC, 24 V DC...) ve beslemesini kontrol edin; multimetreyle A1-A2 arasını ölçün. Bobin başka bir yükle seri bağlıysa gerilim bölünür.

**Simülasyon "Bir hata yüzünden durdu" diyor.**
Korumasız bir kısa devre ya da yanan bir eleman var. Sorunlar sekmesine bakın; kırmızı yanıp sönen yol kısa devre yoludur. Devrenin başına W otomatı koyarsanız simülasyon durmaz, otomat atar.

**Motor dönmüyor, uğulduyor.**
Bir faz eksik olabilir (kontaktörün ana kontaklarını ve kablolarını kontrol edin) ya da frenli motorun fren bobini beslenmiyor olabilir. Bir fazlı motorda yardımcı sargının bağlı olduğundan emin olun.

**Termik röle resetlenmiyor.**
Termik röle soğumadan resetlenmez. Sağ paneldeki "Soğuma süresi" kadar bekleyin, sonra Reset'e basın.

**Direnç ölçerken "Enerjili devrede direnç ölçülmez" diyor.**
Bu doğru bir uyarıdır: Ω ölçümü için simülasyonu durdurun (<kbd>F5</kbd>). Düzenleme sırasında devre enerjisiz kabul edilir.

**Eski EKTS dosyam açılıyor ama bazı kablolar uzamış görünüyor.**
Eski dosyada kablo ucu klemensin tam üstüne denk gelmemişse program bağlantıyı korumak için kabloyu klemense kadar uzatır ve bunu bir uyarıyla bildirir. Bağlantılar eskisiyle aynıdır.

**Kaydettiğim .esc dosyasında bazı elemanlar yok.**
Eski EKTS yeni elemanları (W otomatı, sensörler, yeni motorlar...) tanımaz ve tek sayfalıdır. Program kaydederken nelerin dışarıda kaldığını listeler. Tam kayıt için .bobin kullanın.

**Ses gelmiyor / ses rahatsız ediyor.**
Görünüm sekmesindeki **Ses** kutusuyla açılıp kapatılır.

**Windows programı açmama izin vermiyor.**
Program henüz dijital imzalı değildir. "Windows bilgisayarınızı korudu" uyarısında **Ek bilgi → Yine de çalıştır**'a basın. Okul bilgisayarlarında bu ayarı bilgi işlem sorumlusu yönetiyor olabilir.

Sorunuzun cevabı burada yoksa [Issues](https://github.com/alperenyardim30-hash/BobinKumanda/issues) sayfasından sorabilirsiniz.
