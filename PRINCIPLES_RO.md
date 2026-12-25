# Principii — Chat-first UI

Limbi: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md)

Versiunea 0.2.0 — 25 decembrie 2026. Candidat la publicare; fiecare principiu de mai jos își poartă originea și este deschis la infirmare independentă.

## 1. Chat primul, nu UI primul

Dacă IA poate livra în conversație, nicio altă interfață nu este necesară. Interfața primară este conversația; o interfață grafică se construiește doar pentru ce nu poate gestiona chat-ul. Test de supraviețuire: dacă peste un an intrarea principală poate fi descrisă într-o propoziție în limbaj natural, principiul a supraviețuit.

## 2. Un ecran, o sarcină

Utilizatorul vine cu o nevoie; UI răspunde printr-un flux nevoie → rezultate → alegere, nu printr-un catalog cu toate. Nu arăta niciodată opțiuni „doar în caz".

## 3. Dezvăluire progresivă

Calea cea mai simplă este implicită și vizibilă; tot restul se deschide doar la cerere. Funcționalitatea avansată nu începe niciodată călătoria.

## 4. Straturi, nu uniformitate

- Strat utilizator: alegere simplă.
- Strat integrator: API și configurare.
- Strat implementator: specificație.

## 5. Birocrația adăugării

O funcție nouă trebuie să treacă testul „o descoperă utilizatorul fără instruire?" Funcțiile care cer instruire nu intră pe ecranul principal.

## 6. UX este implementare, nu standard

Ca în ARM: specificația definește ce trebuie să poată face utilizatorul; implementările concurente decid cum arată. Concurența este selecția naturală pentru un UX bun. Ieșirea este mereu deschisă.

## 7. Accesibilitate universală (cu UII)

Purtat împreună cu [UII](https://github.com/nikiminchev/universal-interaction-interoperability): independență de sisteme de operare, medii grafice, dispozitive, capacități senzoriale, locație fizică și protocoale de comunicație. Universalitate implicit, nu prin dispoziție expresă.

## 8. Blocarea aplicațiilor

Aplicațiile pot fi blocate și deblocate. Regula este strict aditivă: nu anulează nicio altă regulă a AI-OS sau Chat-first UI (poarta de verificare, trecerea stratului de valori, poarta de ieșire și semantica fail-closed rămân în vigoare; o aplicație blocată nu este o aplicație exceptată).

Semantică:

- Blocarea/deblocarea se face implicit în conversație (principiul 1); un control grafic se construiește doar dacă chat-ul nu îl poate gestiona.
- O comandă în conversație de blocare sau deblocare este o propunere ca oricare alta și trece poarta de verificare a AI-OS.
- Ambiguitate = acțiune refuzată (fail-closed), ca peste tot în AI-OS.

Întrebări deschise: condiții de deblocare per aplicație; interacțiunea stărilor de blocare cu poarta de verificare și cu modul degradat.

## 9. Blocarea locurilor de muncă

Dacă UI are locuri de muncă (contexte de sarcină persistente), locuri de muncă specifice pot fi blocate — individual sau mai multe deodată. Regula este strict aditivă: nu anulează nicio altă regulă a AI-OS sau Chat-first UI (poarta de verificare, trecerea stratului de valori, poarta de ieșire și semantica fail-closed rămân în vigoare; un loc blocat nu este un loc exceptat).

Semantică:

- **Scop principal: protecția împotriva schimbării.** Un loc de muncă blocat refuză modificările; starea lui este înghețată în depozitul de artefacte cu lanț hash al AI-OS, deci o blocare este o înghețare verificabilă, nu o promisiune.
- **Scop secundar: acces exclusiv.** Un loc blocat poate însemna și un singur operator pe dată; ambele sensuri valabile, protecția împotriva schimbării este principalul.
- **Moștenirea curge doar în jos:** blocarea unei aplicații blochează toate locurile ei de muncă; blocarea unui loc de muncă nu blochează aplicația (semantică propusă implicit, infirmabilă).
- Blocarea/deblocarea se face implicit în conversație (principiul 1); un control grafic se construiește doar dacă chat-ul nu îl poate gestiona.
- O comandă în conversație este o propunere ca oricare alta și trece poarta de verificare a AI-OS.
- Ambiguitate = acțiune refuzată (fail-closed), ca peste tot în AI-OS.
- Blocările se leagă de artefacte, nu de pixeli. Un element vizual este un randat, nu o substanță: poate fi blocat doar ce are identitate și verificabilitate — un artefact în depozitul cu lanț hash. „Blochează asta" în conversație este tradus de UI către artefactul randat în spatele lui; nevoia este acoperită de blocarea locului de muncă/artefactului și nu se adaugă o regulă separată pentru elemente vizuale (per birocrația adăugării). O configurație a UI pe care utilizatorul vrea să o păstreze este și ea înghețată ca artefact și intră în același depozit. Cromul interfeței (butoane, panouri, aranjament) este implementare, nu standard (principiul 6) și nu este niciodată țintă a blocării în specificație.

Întrebări deschise: granularitatea blocării sub locul de muncă; condiții de deblocare per loc; interacțiunea stărilor de blocare cu poarta de verificare și cu modul degradat.

## Relația cu AI-OS

Chat-first UI este un proiect separat, dezvoltat sub aceeași arhitectură și reguli ca [AI-OS](https://github.com/nikiminchev/AI-OS), dar independent: o specificație deschisă, implementări concurente, ieșirea mereu deschisă. Nimic în acest document nu anulează vreo regulă a AI-OS.
