# Chat-first UI — v0.1.0

25 Aralık 2026 | Kurucu belge seti | © Avrupa Birliği (2026)

**Chat-first UI**, [AI-OS](https://github.com/nikiminchev/AI-OS)'un kullanıcı arayüzü projesidir — aynı mimari ve kurallar altında geliştirilen, ama bağımsız ayrı bir proje: tek açık şartname, rekabet eden uygulamalar (ARM ilkesi), bağımsız kullanıcı arayüzü uygulamaları dahil.

Yol gösteren ilkesi **önce sohbet, önce arayüz değil**'dir: yapay zeka bunu sohbette sunabiliyorsa başka bir arayüze gerek yoktur. Birincil arayüz sohbettir; grafiksel arayüz yalnızca sohbetin baş edemediği şeyler için kurulur.

Diller: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

Bu paket bir yayın adayıdır, sertifikalı bir uygulama değildir.

## İlkeler

Bkz. [ilkeler](PRINCIPLES_TR.md). Kısaca:

- **Önce sohbet, önce arayüz değil.** Sohbet birincil arayüzdür.
- **Tek ekran, tek görev.** İhtiyaç → sonuçlar → seçim, her şeyin kataloğu değil.
- **Kademeli açılım.** En basit yol varsayılan ve görünürdür; başka her şey istek üzerine açılır.
- **Katmanlar, tek biçimlilik değil.** Kullanıcı katmanı, entegratör katmanı, uygulayıcı katmanı.
- **Eklemeli bürokrasi.** Yeni bir özellik eğitimsiz keşfedilebilir olmalıdır.
- **UX uygulama, standart değil.** Şartname kullanıcının ne yapabilmesi gerektiğini tanımlar; uygulamalar görünüşe göre yarışır.
- **Evrensel erişilebilirlik.** [UII](https://github.com/nikiminchev/universal-interaction-interoperability) ile birlikte taşınır — işletim sisteminden, grafik ortamdan, cihazlardan, duyusal yetilerden, konumdan ve protokollerden bağımsızlık.
- **Uygulama kilitleme.** Uygulamalar kilitlenebilir ve açılabilir; kural kesinlikle eklemelidir ve başka hiçbir kuralı iptal etmez. Bu varsayılan olarak sohbette olur ve her başka öneri gibi AI-OS doğrulama kapısından geçer.

## İlgili projeler

- [AI-OS](https://github.com/nikiminchev/AI-OS) — bu projenin arayüzünü sağladığı yapay zeka işletim sistemi.
- [UII — Evrensel Etkileşim Birlikte Çalışabilirliği](https://github.com/nikiminchev/universal-interaction-interoperability) — evrensel, erişilebilir, güvenli, hataya dayanıklı etkileşim üzerine ilgili, bağımsız proje.

## Yazarlık

Yazar ve proje başlatıcısı: Nikolay Marinov Minchev.
Vibe (Mistral AI, GLM) yardımıyla geliştirilmiştir. Bkz. [AUTHORS.md](AUTHORS.md).

## Lisans ve haklar

Dokümantasyon: CC BY-SA 4.0. Avrupa Birliği'ne adanmıştır — © Avrupa Birliği (2026), atıf zorunludur. Bkz. [LICENSE.md](LICENSE.md).

Değişiklik geçmişi: [CHANGELOG.md](CHANGELOG.md).

Kilit (kesinlikle eklemeli): uygulamalar; çalışma alanları — birincil amaç değişiklikten koruma (hash zincirinde doğrulanabilir dondurma); kilitler piksellere değil yapaytlara bağlanır. Bkz. ilkeler: [PRINCIPLES_TR.md](PRINCIPLES_TR.md).

**Ben değilsem kim? Bugün değilse ne zaman?**
