# İlkeler — Chat-first UI

Diller: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Sürüm 0.2.0 — 25 Aralık 2026. Yayın adayı; aşağıdaki her ilke özgün kaynağını taşır ve bağımsız çürütülmeye açıktır.

## 1. Önce sohbet, önce arayüz değil

Yapay zeka bunu sohbette sunabiliyorsa, başka bir arayüze gerek yoktur. Birincil arayüz sohbettir; grafiksel arayüz yalnızca sohbetin baş edemediği şeyler için yapılır. Sağkalım testi: bir yıl sonra ana giriş doğal dille tek bir cümleyle tanımlanabiliyorsa, ilke sağkalır.

## 2. Tek ekran, tek görev

Kullanıcı bir ihtiyaçla gelir; UI bir ihtiyaç → sonuçlar → seçim akışıyla yanıt verir, her şeyin kataloğuyla değil. „Gerekirse" seçenekleri asla gösterilmez.

## 3. Kademeli açılım

En basit yol varsayılan ve görünürdür; gerisi yalnızca talep üzerine açılır. İleri işlevsellik yolculuğu hiçbir zaman başlatmaz.

## 4. Katmanlar, tekdüzelik değil

- Kullanıcı katmanı: basit seçim.
- Entegratör katmanı: API ve yapılandırma.
- Uygulayıcı katmanı: şartname.

## 5. Eklemeli bürokrasi

Yeni bir özellik „kullanıcı bunu eğitimsiz keşfediyor mu?" testinden geçmelidir. Eğitim gerektiren özellikler ana ekrana girmez.

## 6. UX uygulama, standart değil

ARM gibi: şartname kullanıcının ne yapabilmesi gerektiğini tanımlar; rekabet eden uygulamalar nasıl göründüğüne karar verir. Rekabet iyi UX için doğal seçilimdir. Çıkış her zaman açıktır.

## 7. Evrensel erişilebilirlik (UII ile)

[UII](https://github.com/nikiminchev/universal-interaction-interoperability) ile birlikte taşınır: işletim sistemlerinden, grafik ortamlardan, aygıtlardan, duyusal yetilerden, fiziksel konumdan ve iletişim protokollerinden bağımsızlık. Evrensellik ayrı bir hükümle değil, varsayılan olarak.

## 8. Uygulama kilitleme

Uygulamalar kilitlenebilir ve açılabilir. Kural kesinlikle eklemelidir: AI-OS veya Chat-first UI kuralından hiçbirini iptal etmez (doğrulama kapısı, değer katmanı geçişi, çıkış kapısı ve fail-closed semantiği yürürlükte kalır; kilitli bir uygulama muaf bir uygulama değildir).

Semantik:

- Kilitleme/açma varsayılan olarak sohbette olur (ilke 1); grafiksel bir denetim yalnızca sohbet bunu başaramıyorsa yapılır.
- Sohbette kilit veya açma komutu herhangi bir öneri gibidir ve AI-OS doğrulama kapısından geçer.
- Belirsizlik = eylem reddedilir (fail-closed), AI-OS'ta her yerde olduğu gibi.

Açık sorular: uygulama başına açma koşulları; kilit durumlarının doğrulama kapısı ve bozuk kip ile etkileşimi.

## 9. Çalışma alanlarının kilitlenmesi

UI'nin çalışma alanları varsa (kalıcı görev bağlamları), belirli çalışma alanları kilitlenebilir — tek tek veya birkaçı birden. Kural kesinlikle eklemelidir: AI-OS veya Chat-first UI kuralından hiçbirini iptal etmez (doğrulama kapısı, değer katmanı geçişi, çıkış kapısı ve fail-closed semantiği yürürlükte kalır; kilitli bir çalışma alanı muaf bir alan değildir).

Semantik:

- **Birincil amaç: değişikliğe karşı koruma.** Kilitli çalışma alanı değişikliği reddeder; durumu AI-OS'un hash zincirli artefakt deposuna anlık görüntü olarak alınır, böylece kilit doğrulanabilir bir dondurmadır, bir vaat değil.
- **İkincil amaç: özel erişim.** Kilitli çalışma alanı aynı zamanda bir seferde tek operatör anlamına da gelebilir; iki anlam da geçerlidir, değişikliğe koruma birincil olandır.
- **Kalıtım yalnızca aşağı akar:** bir uygulamayı kilitlemek tüm çalışma alanlarını kilitler; bir çalışma alanını kilitlemek uygulamayı kilitlemez (önerilen varsayılan semantik, çürütülebilir).
- Kilitleme/açma varsayılan olarak sohbette olur (ilke 1); grafiksel denetim yalnızca sohbet başaramıyorsa yapılır.
- Sohbetteki bir komut herhangi bir öneri gibidir ve AI-OS doğrulama kapısından geçer.
- Belirsizlik = eylem reddedilir (fail-closed), AI-OS'ta her yerde olduğu gibi.
- Kilitler piksellere değil artefaktlara bağlanır. Görsel bir öğe bir işleme, bir öz değildir: kilitlenebilecek şey yalnızca kimliği ve doğrulanabilirliği olandır — hash zincirli depoda bir artefakt. Sohbetteki „bunu kilitle" ifadesi UI tarafından arkasındaki o anki artefakta çevrilir; ihtiyaç çalışma alanı/artefakt kilitlemesiyle karşılanır ve görsel öğeler için ayrı bir kural eklenmez (eklemeli bürokrasi gereği). Kullanıcının saklamak istediği UI yapılandırması da artefakt olarak anlık görüntüye alınır ve aynı depoya girer. Arayüz kabuğu (düğmeler, paneller, düzen) uygulamadır, standart değildir (ilke 6) ve hiçbir zaman şartnamenin kilit hedefi değildir.

Açık sorular: çalışma alanının altında kilit ayrıntı düzeyi; çalışma alanı başına açma koşulları; kilit durumlarının doğrulama kapısı ve bozuk kip ile etkileşimi.

## AI-OS ile ilişki

Chat-first UI, [AI-OS](https://github.com/nikiminchev/AI-OS) ile aynı mimari ve kurallar altında geliştirilen ama bağımsız ayrı bir projedir: tek açık şartname, rekabet eden uygulamalar, çıkış her zaman açık. Bu belgede hiçbir şey AI-OS kuralını geçersiz kılmaz.
