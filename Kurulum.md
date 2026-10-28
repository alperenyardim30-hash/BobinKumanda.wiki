# Kurulum

## Sistem gereksinimleri

- Windows 10 ya da Windows 11 (64 bit)
- 4 GB RAM yeterlidir; internet bağlantısı gerekmez
- Yaklaşık 150 MB disk alanı

## Hazır sürüm

Kurulum dosyası (setup.exe) hazırlanıyor; yayınlandığında [Releases](https://github.com/alperenyardim30-hash/BobinKumanda/releases) sayfasında olacak.

O zamana kadar her kod gönderiminde otomatik derlenen tek dosyalık sürümü indirebilirsiniz:

1. [Actions](https://github.com/alperenyardim30-hash/BobinKumanda/actions) sayfasında en üstteki başarılı (yeşil) çalışmayı açın.
2. **Artifacts** bölümünden `BobinKumanda-win-x64` dosyasını (yaklaşık 63 MB) indirin, zip'i açın. İndirmek için GitHub hesabıyla oturum açmış olmak gerekir.
3. `BobinKumanda.exe`'yi çalıştırın. .NET kurmanız gerekmez.

> Program imzasız olduğu için Windows ilk açılışta "Windows bilgisayarınızı korudu" uyarısı verebilir. **Ek bilgi → Yine de çalıştır** ile açabilirsiniz. Okul bilgisayarlarında bu ayarı bilgi işlem sorumlusu yönetiyor olabilir.

## Kaynaktan derleme

1. [.NET 10 SDK](https://dotnet.microsoft.com/download)'yı kurun.
2. Komut isteminde:

```powershell
git clone https://github.com/alperenyardim30-hash/BobinKumanda.git
cd BobinKumanda
dotnet run --project src/BobinKumanda.App -c Release
```

Tek dosyalık sürüm üretmek için:

```powershell
dotnet publish src/BobinKumanda.App -c Release -r win-x64 --self-contained -p:PublishSingleFile=true -p:EnableCompressionInSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o dist
```

## Ayarlar ve yedekler nerede?

- Ayarlar: `%LOCALAPPDATA%\BobinKumanda\settings.json`
- Otomatik yedekler (her 2 dakikada): `%LOCALAPPDATA%\BobinKumanda\autosave`
- Hata kayıtları: `%LOCALAPPDATA%\BobinKumanda\logs`
