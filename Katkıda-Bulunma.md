# Katkıda bulunma

Bobin Kumanda özgür bir yazılımdır (GPL-3.0); katkılarınızı bekliyoruz.

## Hata bildirmek ve öneri

[Issues](https://github.com/alperenyardim30-hash/BobinKumanda/issues) sayfasından yeni bir kayıt açın. Hata bildirirken şunları yazmanız çok yardımcı olur:

- Ne yaptınız, ne bekliyordunuz, ne oldu?
- Devre dosyası (.bobin) varsa ekleyin.
- Program çöktüyse `%LOCALAPPDATA%\BobinKumanda\logs` klasöründeki son `hata-...txt` dosyası.

## Kod katkısı

1. Depoyu çatallayın (fork), bir dal açın.
2. [Geliştirici rehberi](https://github.com/alperenyardim30-hash/BobinKumanda/blob/main/docs/gelistirici.md)'ni okuyun: proje yapısı, simülasyon modeli, yeni eleman ekleme.
3. Değişikliğiniz için test yazın; `dotnet test --project tests/BobinKumanda.Core.Tests -c Release` geçmeli.
4. Metinleri `Strings.txt`'ye iki dilde (Türkçe | English) ekleyin.
5. Pull request açın.

**Önemli:** EKTS'nin decompile edilmiş kodundan parça kopyalamayın. Bobin Kumanda, EKTS'nin kodundan değil davranışından ve dosya biçiminden yola çıkılarak yazılmıştır; bu yüzden özgürce dağıtılabilir.

## Çeviri

Yeni bir dil eklemek için `src/BobinKumanda.Core/Localization/Strings.txt` dosyasına bir sütun daha eklemek ve `Loc.Languages` listesine dil kodunu yazmak yeterlidir.
