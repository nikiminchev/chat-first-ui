# Prinzipien — Chat-first UI

Sproochen: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Versioun 0.2.0 — 25. Dezember 2026. Eng Publikatiounskandidaat; all Prinzip hei drënnt säi Ursprong an ass fir onofhängeg Wëderlegung ofen.

## 1. **Chat-zuerst, net UI-zuerst**

Wann d’KI et am Chat kann erbréngen, ass keng aner UI néideg. D’primär Schnittstell ass d’Konversatioun; eng grafesch UI gëtt nëmme gebaut fir wat de Chat net kann huelen. Erfollegskontroll: Wann et an enger Joer méiglech ass, de Haaptzuang an engem natierlechen Saz ze beschreiwen, ass dës Prinzip bestoen.

## 2. Een Bildschierm, een Zil

De Benotzer kënnt mat enger Afferderung; d’UI äntwert duerch en Afferderung → Resultater → Auswiel Floss, an net duerch en Katalog vun allem. Zéit nëmme „just in case“ Optiounen u.

## 3. Progressiv Entfaltung

De einfachste Wee ass standard an sichtbar; alles anescht öffnet sech eréischt op Demande. Fortgeschrëtten Funktionalitéit startt nëmme de Rees.

## 4. Schichten, net Uniformitéit

- Benotzerschicht: einfach Auswiel.
- Integratorschicht: API an Konfig.
- Implementierschicht: Spezifikatioun.

## 5. Bürokratie vun der Zueléierung

Eng nei Funktionalitéit muss dës Test besteen: „kënnt de Benotzer et ophuelen ohn Training?“ Funktionalitéiten, déi Training brauchen, kommen net op de Haaptscreen.

## 6. UX ass Implementatioun, net Standard

Gliech wéi bei ARM: d’Spezifikatioun definiert, wat de Benotzer kënnen muss; konkurrenzfähend Implementatiounen entscheeden, wéi et ausseet. Konkurrenz ass d’natierlech Auswiel fir gutt UX. Ausstéi ass ëmmer ofgeschalt.

## 7. Universell Zäitgängegkeet (mat UII)

Gedeelt mat [UII](https://github.com/nikiminchev/universal-interaction-interoperability): Onofhängegkeet vu Betriibssystemer, grafesche Umgebungen, Geräter, Sensoriell Fähikeeten, phesesch Lokal an Kommunikatiounsprotokollen. Universalitéit vun Standard, net duerch explizit Ustellung.

## 8. Applikatiounsblockéierung

Applikatiounen kënnen blockéiert an unblockéiert ginn. D’Regel ass strikt additiv: si hebt keng aner Regel vun AI-OS oder Chat-first UI op (Verifikatiounspforte, Durchlass vun der Werte-Schicht, Ausgansspforte, Fail-closed Semantik bleiwen all gëltend; eng blockéiert Applikatioun ass keng ausgenommene).

Semantik:

- Blockéierung/Unblockéierung geschitt standardmësseg am Chat (gemäss Prinzip 1); eng grafesch Kontroll gëtt nëmme gebaut, wann de Chat et net huelen kann.
- Eng Chat-Befehl fir ze blockéieren oder unblockéieren ass eng Proposéier wéi all aner an besteet d’AI-OS Verifikatiounspforte.
- Zweifel = Aktioun verweigert (fail-closed), wéi allwéi an AI-OS.

Ofene Froen: Blockéierungsbedéngungen pro Applikatioun; Interaktioun vun Blockéierungszustänn mat der Verifikatiounspforte an dem Degradéiert-Modus.

## 9. Aarbechtsplaz-Blockéierung

Wann d’UI Aarbechtsplazen (persistente Task-Kontexten) huet, kënnen spezifesch Aarbechtsplazen blockéiert ginn — einzelen oder méiere zëmmen. D’Regel ass strikt additiv: si hebt keng aner Regel vun AI-OS oder Chat-first UI op (Verifikatiounspforte, Durchlass vun der Werte-Schicht, Ausgansspforte, Fail-closed Semantik bleiwen all gëltend; eng blockéiert Aarbechtsplaz ass keng ausgenommene).

Semantik:

- **Primären Zweck: Schutz virun Ännerungen.** Eng blockéiert Aarbechtsplaz weigert sech, ze wäerten; hir Zustand gëtt an de AI-OS Hash-geketteten Artifact-Speicher gesnapshott, sou dass eng Blockéierung eng verifizéierbar Fréierung ass, an net einfach en Versprechen.
- **Sekondären Zweck: Exklusiven Zäitraum.** Eng blockéiert Aarbechtsplaz kann och ee Benotzer zur Zee bedeuten; bede Bedeitungen bleiwen bestoen, de Schutz virun Ännerungen ass de primären Zweck.
- **Vererbung fléisst nëmme ofhal:** Wann eng Applikatioun blockéiert gëtt, sinn all Aarbechtsplazen drënner och blockéiert; wann eng Aarbechtsplaz blockéiert gëtt, blockéiert et net d’Applikatioun (vorgeschlagenen Standard, wéderlegbar).
- Blockéierung/Unblockéierung geschitt standardmësség am Chat (gemäss Prinzip 1); eng grafesch Kontroll gëtt nëmme gebaut, wann de Chat et net huelen kann.
- Eng Chat-Befehl fir ze blockéieren oder unblockéieren ass eng Proposéier wéi all aner an besteet d’AI-OS Verifikatiounspforte.
- Zweifel = Aktioun verweigert (fail-closed), wéi allwéi an AI-OS.
- Blockéierungen bannen sech un Artifacten, net un Pixelen. Eng visuell Element ass eng Duerstellung, keng Substanz: Wat blockéiert kann ginn ass alles, wat en Identitéit an Verifizéierbarkeet huet — en Artifact an de Hash-geketteten Speicher. Wann en Benotzer am Chat säit „blockéiert dës“, gëtt et vun der UI iwwersetzt zu dem Artifact, dat aktuell hanner dem Element gerendert ass; d’Afferderung ass gedeckt duerch Aarbechtsplaz-/Artifact-Blockéierung, an keng séparate Regel fir visuell Element-Blockéierung kënnt erof (gemäss der Bürokratie vun der Zueléierung). UI-Konfig, déi de Benotzer bewaacht wëllt, gëtt och als Artifact gesnapshott an an de selwechten Speicher ageféiert. Interface Chrome (Knäppchen, Panelen, Layout) ass Implementatioun, net Standard (Prinzip 6), an ass nëmme keng Blockéierungszill vun der Spezifikatioun.

Ofene Froen: Blockéierungsgranularitéit ënnerhalb vun der Aarbechtsplaz; Unblockéierungsbedéngungen pro Aarbechtsplaz; Interaktioun vun Blockéierungszustänn vun der Aarbechtsplaz mat der Verifikatiounspforte an dem Degradéiert-Modus.

## Bezéiung zu AI-OS

Chat-first UI ass en separaten Projekt, entwéckelt ënner der selwechter Architektur an den selwechten Regele wéi [AI-OS](https://github.com/nikiminchev/AI-OS), awer onofhängeg: eng ofen Spezifikatioun, konkurrenzfähend Implementatiounen, Ausstéi ass ëmmer ofgeschalt. Nichts an dësem Dokument hebt eng aner AI-OS Regel op.