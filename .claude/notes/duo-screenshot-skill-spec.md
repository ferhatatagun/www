# Spec: `duo-store-screenshots` skill

Durum: **yalnızca spec** (2026-11-30). `SKILL.md` ve script'ler henüz yazılmadı. Yaklaşım Uber'in "spec önce, SKILL.md derlenir" yönteminden alındı (bkz. uber.com/us/en/blog/optimizing-ubers-agent-skills). Kaynak gist (Zafer Ayan, secret) yalnızca referans; kodu birebir kopyalama, kendi sürümünü yaz. Duo bilgileri ikincil kaynaklardan; Apple HIG ve App Store Connect ile teyit et.

## Amaç
Bir Expo/React Native uygulaması için, Duo'nun iç ve dış ekranlarında App Store'a yüklenebilir pazarlama görsellerini (dil x tema x ekran) tekrarlanabilir şekilde üret. Aynı komutla güncellemelerde yeniden üretilebilsin.

## Girdiler
- `appDir`: uygulama klasörü. `device`: simulator UDID (Duo).
- `screens[]`: `{name, route}` (örn. 5 ekran). `langs[]`, `themes[]` (örn. en/tr, light/dark).
- `headlines.json`: dil başına başlıklar (iPhone ve Duo ortak kullanır; `copyFrom`).
- `template`: HTML şablonu + görsel config (kart kırpma koordinatları app'e özel).
- `displays`: `inner` (LCD-1), `outer` (LCD).

## Çıktılar
- `store/raw-duo-{inner|outer}-<lang>-<theme>/<screen>.png` (ham ekran görüntüleri).
- `store/out/<lang>/<theme>/duo-{inner|outer}/NN.png`: alfa kanalsız, tam boyutlu.
- `store/out/report.json`: her dosya için boyut, alfa var/yok, kaynak ham dosya, hata listesi.

Hedef boyutlar: iç 2007x2853 (yatay 2853x2007), dış 1398x2034. Ham görsel tam bu boyutta olmalı; yeniden ölçekleme yok.

## Kod yapar, LLM yapmaz (script'ler)
- `check-env`: macOS, Xcode (27.1+) ve DeviceHub, simulator, Node 18+, Chrome (`CHROME_PATH`), `magick`, `sips`. Eksik varsa net mesajla dur.
- `capture`: dil/tema/rota döngüsü, status bar 9:41 override (bitişte mutlaka `clear`, hata olsa bile), `screenshot --display=...`, Fast Refresh bekleme.
- `render`: şablon + config → headless Chrome → PNG, takılan Chrome'u boyut sabitlenince sonlandır.
- `flatten`: `magick <in> -background white -alpha remove -alpha off`.
- `validate`: boyut, alfa, dosya sayısı, boş/siyah görsel tespiti → `report.json`.

LLM'in işi: ortamı yorumlamak, config ve kırpma koordinatlarını ayarlamak, görsel kaliteyi kontrol etmek, hatayı teşhis etmek.

## Zorunlu adımlar
1. `check-env`, sonra `xcrun simctl io <udid> enumerate` ile display adlarını doğrula (LCD / LCD-1 varsayma).
2. İç ve dış ekranı ayrı ayrı yakala. **Katlama/açma komut satırından yapılamaz**: DeviceHub'da elle yapılması için kullanıcıdan dur ve onay iste. Kapalı ekran siyah çıkar, siyah ham görseli reddet.
3. Her çıktıyı `validate` ile doğrula; rapor yeşil değilse ilerleme.
4. Bitişte dev-only `shot-mode` kodunun kaldırıldığını `git grep` ile doğrula ve `git status` ile uygulama kodunda kalıntı olmadığını göster.

## Yasak
- Apple ürününün 3D render'ı; menteşe veya Dynamic Island konumunu tahmin ederek çizmek (`island: false` kalsın, doğrulanmadıkça).
- iPhone görselini büyütüp Duo boyutuna sığdırmak.
- Saydam PNG yüklemek.
- `shot-mode` kodunu commit'lemek; `LogBox.ignoreAllLogs` dahil.
- Ham ekran görüntülerinde kişisel veri/gerçek hesap verisi bırakmak (örnek veri kullan).
- Gist'ten kod kopyalamak.
- Ana kullanıcı onayı olmadan App Store Connect'e yükleme.

## Hedef ajan ve modeller
- Claude Code (ana oturum: güçlü model). Döngüsel render/validate kısmı için ucuz modelli worker alt ajan; yalnızca kısa özet döndürsün (Uber'de maliyeti belirgin düşürdü).
- Platform: macOS gerekli. Linux/cloud oturumunda skill sadece config ve şablon hazırlığı yapar, yakalamayı çalıştırmaz.

## Yükleme yapısı (token tasarrufu)
- `description` (~100 token): ne zaman tetiklenir, ne üretir.
- `SKILL.md` gövdesi < 500 satır: akış, kararlar, hata tablosu.
- `scripts/` ve `references/` (boyut tablosu, gist özeti, template alanları) ihtiyaç olunca yüklenir.

Taslak `description`: "iPhone Duo için App Store görsellerini (iç 2007x2853, dış 1398x2034) simulator ekran görüntüsünden otomatik üret. Dil ve tema kombinasyonları, HTML şablonu, alfa temizleme ve boyut doğrulaması dahil. Duo screenshot'ı, 'Made for iPhone Duo' rozeti veya App Store Connect görselleri istendiğinde kullan."

## Bilinen tuzaklar (gist'ten ve kendi notlarımızdan)
- `sed -i ''` BSD sözdizimi; Linux'ta çalışmaz.
- Rotalarda `( ) ?` için `set -f`.
- Headless Chrome kendiliğinden kapanmayabilir.
- Kart kırpma koordinatları uygulamaya özel; her yeni app için yeniden ölç.
- Eğik kartlar ekran satırlarıyla hizalı olmalı, metni kesmemeli.
- Her dil ayrı config (metin uzunlukları farklı).
- Sessiz yanlış çıktı riski: yanlış display (LCD vs LCD-1) ile alınan görsel geçerli boyutta çıkabilir; ekran içeriğini de kontrol et.

## Değerlendirme planı
- Golden (~%5): boyut, alfa ve dosya yapısı kontrolleri (kod ile).
- Gerçek çalıştırmalar (~%80): gerçek uygulamada uçtan uca, izleme (trajectory) ile: doğru adımlar doğru sırada mı, DeviceHub'da duruldu mu, status bar temizlendi mi.
- Yazar yargısı (~%15): görsel kalite.
- Ablation: aynı görevi skill'li ve skill'siz çalıştır; süre, hata ve tur sayısını karşılaştır.
- Eval'in %70-90 geçmesi sağlıklı sayılır; %100 geçiyorsa eval'i sorgula.
- Skill'den kelime/bölüm çıkarıp etkisini test et ("az çok olabilir").

## Açık sorular
- Outer display için gist'te config yok; sıfırdan tasarlanacak.
- Kamera/menteşe/Dynamic Island konumları doğrulanmadı.
- `simctl` display adları ve DeviceHub davranışı Xcode 27.1 sürümleri arasında kararlı mı?
- Web aracı (Aşama 0) ile ilişki: web aracı yalnızca ham PNG'leri alıp şablonlayan upload-only akış; bu skill uygulamaya entegre yakalama içindir. Ortak şablon/JSON formatını paylaşmalı.
- Expo mu, native mi (shot-mode için hangi katmandan yönlendirme)?

## Sonraki adım
Onay sonrası: `check-env` ve `validate` script'lerini yaz (en sade, en değerli parçalar), sonra `SKILL.md`.
