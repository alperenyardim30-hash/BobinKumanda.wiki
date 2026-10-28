# Kurulum

## Sistem gereksinimleri

- Windows 10 (1607 ve üstü) ya da Windows 11; 64 bit ya da 32 bit
- 4 GB RAM yeterlidir; internet bağlantısı gerekmez
- Yaklaşık 200 MB disk alanı

## Hangi dosyayı indirmeliyim?

[Releases](https://github.com/alperenyardim30-hash/BobinKumanda/releases/latest) sayfasındaki **Assets** bölümünden:

| Dosya | Ne zaman |
|---|---|
| `BobinKumanda-…-setup-x64.exe` | **Çoğu bilgisayar için bu.** |
| `BobinKumanda-…-setup-x86.exe` | Eski 32 bit Windows 10 bilgisayarlar için. |
| `BobinKumanda-…-portable-x64.zip` | Kurulum yapılamayan bilgisayarlar için; flaş bellekten de çalışır. |
| `BobinKumanda-…-portable-x86.zip` | Taşınabilir, 32 bit. |

Bilgisayarınızın 32 mi 64 bit mi olduğunu **Ayarlar → Sistem → Hakkında → Sistem türü** satırından görebilirsiniz. Emin değilseniz x86 sürümü her ikisinde de çalışır.

## İnternetsiz (çevrimdışı) kurulum

Bütün dosyalar .NET çalışma ortamını içinde taşır. Hedef bilgisayara .NET, SDK ya da başka bir şey kurmanız, internete bağlamanız gerekmez. Dosyayı bir kez indirip flaş belleğe atın, laboratuvardaki her bilgisayarda çalıştırın.

## Kurulum dosyasıyla

1. `setup-x64.exe`'yi çalıştırın.
2. Yönetici hesabınız varsa **Tüm kullanıcılar için kur**'u, yoksa **Yalnızca benim için kur**'u seçin.
3. İsterseniz masaüstü kısayolunu ve `.bobin` dosya ilişkilendirmesini işaretleyin. Eski EKTS `.esc` dosyalarını da Bobin Kumanda ile açmak isterseniz o kutuyu da işaretleyin; EKTS de kuruluysa işaretsiz bırakın.
4. Program Başlat menüsünde **Bobin Kumanda** adıyla görünür. Kaldırmak için **Ayarlar → Uygulamalar**.

Laboratuvardaki birçok bilgisayara sessizce kurmak için yönetici komut isteminde:

```powershell
BobinKumanda-0.1.0-setup-x64.exe /VERYSILENT /ALLUSERS /TASKS="desktopicon,assocbobin"
```

## Taşınabilir sürümle

Zip'i bir klasöre açın ve `BobinKumanda.exe`'yi çalıştırın. Hiçbir şey kurulmaz; ayarlar `%LOCALAPPDATA%\BobinKumanda` içinde tutulur.

> Program imzasız olduğu için Windows ilk açılışta "Windows bilgisayarınızı korudu" uyarısı verebilir. **Ek bilgi → Yine de çalıştır** ile açabilirsiniz. Okul bilgisayarlarında bu ayarı bilgi işlem sorumlusu yönetiyor olabilir.

## Kaynaktan derleme

1. [.NET 10 SDK](https://dotnet.microsoft.com/download)'yı kurun.
2. Komut isteminde:

```powershell
git clone https://github.com/alperenyardim30-hash/BobinKumanda.git
cd BobinKumanda
dotnet run --project src/BobinKumanda.App -c Release
```

Kurulum dosyasını ve zip'leri kendiniz üretmek için [Inno Setup 6](https://jrsoftware.org/isdl.php)'yı kurup `./installer/package.ps1` çalıştırın; ayrıntılar [geliştirici rehberinde](https://github.com/alperenyardim30-hash/BobinKumanda/blob/main/docs/gelistirici.md#yayın-paketleri).

## Ayarlar ve yedekler nerede?

- Ayarlar: `%LOCALAPPDATA%\BobinKumanda\settings.json`
- Otomatik yedekler (her 2 dakikada): `%LOCALAPPDATA%\BobinKumanda\autosave`
- Hata kayıtları: `%LOCALAPPDATA%\BobinKumanda\logs`
