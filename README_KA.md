# Chat-first UI — v0.1.0

25 დეკემბერი, 2026 | დამაარსებელი დოკუმენტების ნაკრები | © ევროპის კავშირი (2026)

**Chat-first UI** არის [AI-OS](https://github.com/nikiminchev/AI-OS)-ის მომხმარებლის ინტერფეისის პროექტი — ცალკე პროექტი, განვითარებული იმავე არქიტექტურითა და წესებით, მაგრამ დამოუკიდებელი: ერთი ღია სპეციფიკაცია, კონკურენტული განხორციელებები (პრინციპი ARM), მათ შორის დამოუკიდებელი ინტერფეისის განხორციელებები.

მისი მიმართვის პრინციპია **ჯერ ჩატი, არა ჯერ ინტერფეისი**: თუ AI შეუძლია ამის მიწოდება ჩატში, სხვა ინტერფეისი არ სჭირდება. ძირითადი ინტერფეისი საუბარია; გრაფიკული ინტერფეისი იქმნება მხოლოდ იმისთვის, რასაც ჩატი ვერ გააკეთებს.

ენები: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

ეს პაკეტი პუბლიკაციის კანდიდატია, არა სერთიფიცირებული განხორციელება.

## პრინციპები

იხილეთ [პრინციპები](PRINCIPLES_KA.md). მოკლედ:

- **ჯერ ჩატი, არა ჯერ ინტერფეისი.** საუბარი ძირითადი ინტერფეისია.
- **ერთი ეკრანი, ერთი ამოცანა.** საჭიროება → შედეგები → არჩევანი, არა ყველაფრის კატალოგი.
- **პროგრესული გახსნა.** ყველაზე მარტივი გზა ნაგულისხმევი და ხილვადია; დანარჩენი იხსნება მოთხოვნით.
- **ფენები, არა ერთგვაროვნება.** მომხმარებლის ფენა, ინტეგრატორის ფენა, განმახორციელებლის ფენა.
- **დამატების ბიუროკრატია.** ახალი ფუნქცია უნდა იყოს აღმოჩენადი გაწვრთნის გარეშე.
- **UX განხორციელებაა, არა სტანდარტი.** სპეციფიკაცია განსაზღვრავს, რა უნდა შეეძლოს მომხმარებელს; განხორციელებები კონკურენციას უწევენ გარეგნობაზე.
- **უნივერსალური ხელმისაწვდომობა.** ტარებულია ერთად [UII](https://github.com/nikiminchev/universal-interaction-interoperability)-სთან — დამოუკიდებლობა ოს-ისგან, გრაფიკული გარემოსგან, მოწყობილობებისგან,  გრძნობითი უნარებისგან, მდებარეობისგან და პროტოკოლებისგან.
- **აპლიკაციების ჩაკეტვა.** აპლიკაციების ჩაკეტვა და გახსნა შესაძლებელია; წესი მკაცრად დამატებითია და არ აუქრებს არცერთ სხვა წესს. ნაგულისხმევად ეს ხდება ჩატში და გადის AI-OS-ის გადამოწმების კარს, როგორც ნებისმიერი სხვა შეთავაზება.

## დაკავშირებული პროექტები

- [AI-OS](https://github.com/nikiminchev/AI-OS) — AI ოპერაციული სისტემა, რომლისთვისაც ეს პროექტი ინტერფეისს უზრუნყოფს.
- [UII — უნივერსალური ურთიერთქმედების ინტეროპერაბელობა](https://github.com/nikiminchev/universal-interaction-interoperability) — დაკავშირებული, დამოუკიდებელი პროექტი უნივერსალურ, ხელმისაწვდომ, უსაფრთხო, შეცდომებისადმი მდგრად ურთიერთქმედებაზე.

## ავტორობა

ავტორი და პროექტის ინიციატორი: ნიკოლაი მარინოვ მინჩევი.
განვითარებულია Vibe-ის (Mistral AI, GLM) დახმარებით. იხილეთ [AUTHORS.md](AUTHORS.md).

## ლიცენზირება და უფლებები

დოკუმენტაცია: CC BY-SA 4.0. მიეძღვნება ევროპის კავშირს — © ევროპის კავშირი (2026), ავტორობის მითითება სავალდებულოა. იხილეთ [LICENSE.md](LICENSE.md).

ცვლილებების ისტორია: [CHANGELOG.md](CHANGELOG.md).

ჩაკეტვა (მკაცრად დამატებითი): აპლიკაციები; სამუშაო სივრცეები — ძირითადი მიზანი ცვლილებებისგან დაცვა (გადამოწმებადი გაყინვა hash-ჯაჭვში); საკეტები არტეფაქტებზე იკრიბება, არა პიქსელებზე. იხილეთ პრინციპები: [PRINCIPLES_KA.md](PRINCIPLES_KA.md).

**თუ არა მე, ვინ? თუ არა დღეს, როდის?**
