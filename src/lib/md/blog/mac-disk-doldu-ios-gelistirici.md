# Mac'te disk doldu uyarısı: iOS geliştiricisinin yerini ne yiyor

Ekranda küçük bir pencere: **2,7 GB boş alan kaldı.** Temizlersiniz, birkaç gün sonra yine aynı pencere.

Benim en kötü anımda boş alan 1,3 GB'a indi. Temizlikten sonra 25 GB'a çıktı, sonra yeniden azaldı. Asıl mesele bir kez silmek değil, yeri **neyin sürekli doldurduğunu** bulmak.

## Yer nereye gidiyor?

| Kalem | Silinince ne olur? |
|---|---|
| iOS simülatörleri | İçlerindeki test verisi gider |
| Xcode DerivedData | İlk derleme yavaşlar |
| CocoaPods, npm, Homebrew önbellekleri | Gerektiğinde yeniden iner |
| `node_modules`, `Pods` | Yeniden kurulum gerekir |
| iOS DeviceSupport | Cihaz bağlanınca yeniden kopyalanır |

Silmemeniz gereken: **Xcode Archives.** Çökme raporlarını okumak için gereken dSYM dosyaları oradadır.

## Güvenli sıra

1. Ölçün: `df -h /System/Volumes/Data`
2. Çalışan derleme veya açık simülatör var mı bakın.
3. Araçların kendi temizleyicilerini kullanın:

```bash
npm cache clean --force
```

```bash
pod cache clean --all
```

```bash
brew cleanup --prune=all -s
```

```bash
xcrun simctl delete unavailable
```

4. Kalanı büyükten küçüğe, tek tek karar vererek silin.

## Kimsenin söylemediği üç şey

- **`du` yanıltabilir.** APFS kopyaları gerçekte yer kaplamayan yüzlerce gigabayt gösterebilir.
- **Açık kalan simülatör yazmaya devam eder.** Bende biri saatlerce işlemciyi meşgul etmişti.
- **Her ekran görüntüsü koşusu yeni simülatör yaratıyorsa** disk yine dolar. Aynı simülatörü yeniden kullanın.

## Bunu bir araca dönüştürdüm

[devdisk-doctor](https://github.com/ferhatatagun/devdisk-doctor) açık kaynak bir Claude Code eklentisi ve iki küçük Bash betiği. Önce yalnızca okur, `rm` çalıştırmaz, neyi kaybedeceğinizi söyler. macOS'ta denendi; Linux ve Windows için geri bildirime açık.

İşinize yaradıysa GitHub'da bir yıldız bırakın.
