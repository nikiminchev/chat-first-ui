# Principii — Chat-first UI

Limbi: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versiune 0.2.0 — 25 Decemvriu 2026. Un candidat de publicare; ficare principiu de mai jos poartă originea sa și-i este deschisă refutarea independentă.

## 1. **Chat-first, nu UI-first**

Dacă AI-ul poate livra lucrul acesta în chat, niciun alt UI nu-i trebuie. Interfața primară este convorbirea; un UI grafic se clădește numai pentru ce chatul nu poate gestiona. Verificare de succes: dacă într-un an intrarea principală poate fi descrisă într-o singură propoziție în limbaj natural, principiul a supraviețuit.

## 2. Unu ecran, ună lucrare

Utilizatorul vine cu o nevoie; UI-ul răspunde printr-un flux nevoie → rezultate → alegere, nu printr-un catalog de „doar în caz că”.

## 3. Dezvăluire progresivă

Calea cea mai simplă este implicită și vizibilă; tot cealaltă se deschide numai la cerere. Funcționalitatea avansată nu începe niciodată drumul.

## 4. Straturi, nu uniformitate

- Stratul utilizatorului: alegere simplă.
- Stratul integratorului: API și configurare.
- Stratul implementatorului: specificație.

## 5. Birocrație a adăugării

O nouă funcționalitate trebuie să treacă testul „utilizatorul o descoperă fără antrenament?”. Funcționalitățile care cer antrenament nu intră pe ecranul principal.

## 6. UX este implementare, nu standard

Ca și ARM: specificația definește ce trebuie să poată face utilizatorul; implementările concurente hotărăsc cum arată. Concurența este selecția naturală pentru UX bun. Ieșirea este mereu deschisă.

## 7. Accesibilitate universală (cu UII)

Purtată împreună cu [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independență față de sistemele de operare, medii grafice, dispozitive, abilități senzoriale, locație fizică și protocoale de comunicare. Universalitatea este implicită, nu explicită.

## 8. Blocare aplicație

Aplicațiile pot fi blocate și deblocate. Regula este strict adițională: nu anulează niciuna din regulile AI-OS sau Chat-first UI (poartă de verificare, trecere prin stratul valorilor, poartă de ieșire, semantică fail-closed rămân în vigoare; o aplicație blocată nu este una exceptată).

Semantici:

- Blocarea/deblocarea se face în chat în mod implicit (conform principiului 1); un control grafic se construiește numai dacă chatul nu poate gestiona acțiunea.
- O comandă în chat pentru blocare sau deblocare este o propunere ca oricare alta și trece poarta de verificare a AI-OS.
- Ambiguu = acțiune refuzată (fail-closed), ca peste tot în AI-OS.

Întrebări deschise: condiții de deblocare per aplicație; interacțiunea stărilor de blocare cu poarta de verificare și cu modul degradat.

## 9. Blocare loc de muncă

Dacă UI-ul are locuri de muncă (contexte de sarcină persistente), locuri de muncă specifice pot fi blocate — individual sau mai multe odată. Regula este strict adițională: nu anulează niciuna din regulile AI-OS sau Chat-first UI (poartă de verificare, trecere prin stratul valorilor, poartă de ieșire, semantică fail-closed rămân în vigoare; un loc de muncă blocat nu este unul exceptat).

Semantici:

- **Scop primar: protecție împotriva schimbării.** Un loc de muncă blocat refuză modificarea; starea sa este capturată într-un artifact al AI-OS stocat în lanț de hash-uri, astfel încât blocarea este o înghețare verificabilă, nu o promisiune.
- **Scop secundar: acces exclusiv.** Un loc de muncă blocat poate însemna și un singur operator la un moment dat; ambele sensuri sunt valabile, protecția împotriva schimbării fiind scopul primar.
- **Moștenirea curge doar în jos:** blocarea unei aplicații blochează toate locurile de muncă din ea; blocarea unui loc de muncă nu blochează aplicația (implicit propus, refutabil).
- Blocarea/deblocarea se face în chat în mod implicit (conform principiului 1); un control grafic se construiește numai dacă chatul nu poate gestiona acțiunea.
- O comandă în chat pentru blocare sau deblocare este o propunere ca oricare alta și trece poarta de verificare a AI-OS.
- Ambiguu = acțiune refuzată (fail-closed), ca peste tot în AI-OS.
- Blocările se leagă de artifacte, nu de pixeli. Un element vizual este o redare, nu o substanță: ce poate fi blocat este orice are identitate și verificabilitate — un artifact în depozitul cu lanț de hash-uri. Când un utilizator spune „blochează asta” în chat, UI-ul translatează la artifactul redat în spatele comenzii; nevoia este acoperită de blocarea locului de muncă/artifactului, iar niciun regulament separat de blocare a elementelor vizuale nu se adaugă (conform birocrației adăugării). Configurația UI pe care utilizatorul o vrea păstrată este de asemenea capturată ca artifact și intră în același depozit. Cromul interfeței (butoane, panouri, layout) este implementare, nu standard (principiul 6), și nu este niciodată țintă de blocare a specificației.

Întrebări deschise: granularitatea blocării sub nivelul locului de muncă; condiții de deblocare per loc de muncă; interacțiunea stărilor de blocare ale locului de muncă cu poarta de verificare și cu modul degradat.

## Legătură cu AI-OS

Chat-first UI este un proiect separat, dezvoltat sub aceeași arhitectură și reguli ca [AI-OS](https://github.com/nikiminchev/AI-OS), dar independent: o specificație deschisă, implementări concurente, ieșirea este mereu deschisă. Nimic în acest document nu anulează vreo regulă a AI-OS.