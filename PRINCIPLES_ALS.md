# Prinzipie — Chat-first UI

Sproche: [English](PRINCIPLES.md) · [Български](PRINCIPLES_BG.md) · [Français](PRINCIPLES_FR.md) · [Deutsch](PRINCIPLES_DE.md) · [Español](PRINCIPLES_ES.md) · [Italiano](PRINCIPLES_IT.md) · [Português](PRINCIPLES_PT.md) · [Polski](PRINCIPLES_PL.md) · [Română](PRINCIPLES_RO.md) · [čeština](PRINCIPLES_CS.md) · [Slovenčina](PRINCIPLES_SK.md) · [Slovenščina](PRINCIPLES_SL.md) · [Hrvatski](PRINCIPLES_HR.md) · [Magyar](PRINCIPLES_HU.md) · [Ελληνικά](PRINCIPLES_EL.md) · [eesti](PRINCIPLES_ET.md) · [latviešu](PRINCIPLES_LV.md) · [lietuvių](PRINCIPLES_LT.md) · [suomi](PRINCIPLES_FI.md) · [svenska](PRINCIPLES_SV.md) · [dansk](PRINCIPLES_DA.md) · [Nederlands](PRINCIPLES_NL.md) · [Gaeilge](PRINCIPLES_GA.md) · [Malti](PRINCIPLES_MT.md) · [العربية](PRINCIPLES_AR.md) · [Türkçe](PRINCIPLES_TR.md) · [Kurdî](PRINCIPLES_KU.md) · [עברית](PRINCIPLES_HE.md) · [Українська](PRINCIPLES_UK.md) · [ქართული](PRINCIPLES_KA.md) · [Հայերեն](PRINCIPLES_HY.md) · [Македонски](PRINCIPLES_MK.md) · [Shqip](PRINCIPLES_SQ.md) · [Català](PRINCIPLES_CA.md) · [Galego](PRINCIPLES_GL.md) · [Euskara](PRINCIPLES_EU.md) · [Lëtzebuergesch](PRINCIPLES_LB.md) · [Cymraeg](PRINCIPLES_CY.md) · [Gàidhlig](PRINCIPLES_GD.md) · [Rumantsch](PRINCIPLES_RM.md) · [Íslenska](PRINCIPLES_IS.md) · [Norsk](PRINCIPLES_NO.md) · [Føroyskt](PRINCIPLES_FO.md) · [Русский](PRINCIPLES_RU.md) · [Беларуская](PRINCIPLES_BE.md) · [Српски](PRINCIPLES_SR.md) · [Bosanski](PRINCIPLES_BS.md) · [Црногорски](PRINCIPLES_ME.md) · [Romani](PRINCIPLES_ROM.md) · [ייִדיש](PRINCIPLES_YI.md) · [Русински](PRINCIPLES_RUE.md) · [Occitan](PRINCIPLES_OC.md) · [Brezhoneg](PRINCIPLES_BR.md) · [Corsu](PRINCIPLES_CO.md) · [Sardu](PRINCIPLES_SC.md) · [Sicilianu](PRINCIPLES_SCN.md) · [Furlan](PRINCIPLES_FUR.md) · [Ladin](PRINCIPLES_LAD.md) · [Plattdüütsch](PRINCIPLES_NDS.md) · [Hornjoserbšćina](PRINCIPLES_HSB.md) · [Frysk](PRINCIPLES_FY.md) · [Asturianu](PRINCIPLES_AST.md) · [Mirandés](PRINCIPLES_MWL.md) · [Elsässisch](PRINCIPLES_ALS.md) · [Scots](PRINCIPLES_SCO.md) · [Davvisámegiella](PRINCIPLES_SE.md) · [Armãneashti](PRINCIPLES_RUP.md) · [عربية تشادية](PRINCIPLES_SHU.md) · [Taqbaylit](PRINCIPLES_KAB.md) · [Tachawit](PRINCIPLES_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](PRINCIPLES_TZM.md) · [Tumzabt](PRINCIPLES_MZB.md) · [Ngambay](PRINCIPLES_SBA.md) · [Kanembu](PRINCIPLES_KBH.md)

Version 0.2.0 — 25. Dezämber 2026. E Kandidat fir e Publikatioun; jedes Prinzip hie drënner trägt seng Hierschtamm an ass zom onofhängege Wëderlégunge ofengehal.

## 1. **Chat-zuerst, net UI-zuerst**

Wann d’KI et em Chat liefern kann, ass keng anner UI brauch. D’Haaptsschnittstell ass d’Konversatioun; e grafesch UI wird nëmme gebaut fir wat de Chat net kann hantléieren. Erfolgscheck: wann nach en Joer d’Haaptzugrëff mat enger natierlecher Sproochsätz beschriwwen kann, ass dës Prinzipi iwwerlieft.

## 2. Een Bildschirm, een Afloss

De Benotzer kënnt mat enger Bedarf un; d’UI antwuert duerch en Ablouf Bedarf → Resultat → Auswiel, net duerch en Katalog vu allem. Zeigt nëmme „just in case“-Optiounen.

## 3. Progressiv Ofdecke

De einfachste Wee ass standard an sichtbar; alles anert öffnet sech nëmme op Demande. Erweitert Funktionalitéit startt nëmme d’Rees.

## 4. Schichten, net Uniformitéit

- Benotzerschicht: einfacht Auswiel.
- Integratorschicht: API an Konfiguratioun.
- Implementierschicht: Spezifikatioun.

## 5. Bürokratie vum Hinzufüege

E nei Feature muss de Test „kënnt de Benotzer et entdecken ohn Training?“ bestehn. Features, déi Training brauche, kommen net op de Haaptscreen.

## 6. UX ass Implementatioun, net Standard

Gleech wéi ARM: d’Spezifikatioun definiert, wat de Benotzer kënnen muss; konkurrenzfäheg Implementatiounen entscheed, wéi et ausgëtt. Konkurrenz ass d’natierlech Auswiel fir gutt UX. Ausstéck ass ëmmer of.

## 7. Universell Zägeschlech (mat UII)

Zämme mat [UII](https://github.com/nikiminchev/universal-interaction-interoperability) getraege: Onofhängeg vu Betriibssystemer, grafesche Umgebungen, Geréider, sinnleche Fähikeeten, pheseschte Plazen an Kommunikatiounsprotokollen. Universalitéit vun Standard, net duerch explizite Forsee.

## 8. Applikatiouns-Sperr

Applikatiounen kënne gesperrt an entsperrt ginn. D’Regel ass strikt additiv: se cancellt keng aner Regel vum AI-OS oder Chat-first UI (Verifikatiounstor, Werte-Schicht-Duerchlass, Ausgankstor, Fail-closed-Semantik bleiwe an der Kraf; eng gesperrt Applikatioun ass keng befreit Applikatioun).

Semantik:

- Sperre/Entsperre geschitt standardmëssig em Chat (gemäss Prinzip 1); eng grafesch Kontroll wird nëmme gebaut, wann de Chat et net hantléieren kann.
- E Chat-Befehl fir ze sperre oder ze entsperre ass e Virschlag wéi all anere an besteet d’AI-OS-Verifikatiounstor.
- Zweideitigkéit = Aktioun verweigert (fail-closed), wéi ëmmer am AI-OS.

Offe Fraen: Bedengunge fir d’Entsperrung pro Applikatioun; Interaktioun vu de Sperr-Zouständen mat dem Verifikatiounstor an mat deem dégradéiertem Modus.

## 9. Aarbechtsplaz-Sperr

Wann d’UI Aarbechtsplätz (persistente Afloss-Kontexten) huet, kënne spezifesch Aarbechtsplätz gesperrt ginn — einzeln oder méiere zämmen. D’Regel ass strikt additiv: se cancellt keng aner Regel vum AI-OS oder Chat-first UI (Verifikatiounstor, Werte-Schicht-Duerchlass, Ausgankstor, Fail-closed-Semantik bleiwe an der Kraf; en gesperrten Aarbechtsplaz ass keng befreit Aarbechtsplaz).

Semantik:

- **Haaptzweck: Schutz vore Verännerung.** En gesperrten Aarbechtsplaz weigert sech, geännert ze ginn; säi Zoustand wird als Hash-Kette-Artifact am AI-OS gespeichert, also ass eng Sperr eng verifizéierbar Freeze, net e Verspriechen.
- **Zweeten Zweck: Exklusiven Zägang.** En gesperrten Aarbeitsplaz kann och bedeiten, dass nëmme een Operator zäit; beide Bedeitunge bleiwe bestehn, de Schutz vore Verännerung ass de Haaptzweck.
- **Vererwung géngt nëmme no unten:** Wann eng Applikatioun gesperrt ass, sinn all Aarbechtsplätz drënner och gesperrt; wann en Aarbechtsplaz gesperrt ass, ass d’Applikatioun net automatisch gesperrt (vorgeschlagene Standard, widerlegbar).
- Sperre/Entsperre geschitt standardmëssig em Chat (gemäss Prinzip 1); eng grafesch Kontroll wird nëmme gebaut, wann de Chat et net hantléieren kann.
- E Chat-Befehl fir ze sperre oder ze entsperre ass e Virschlag wéi all anere an besteet d’AI-OS-Verifikatiounstor.
- Zweideitigkéit = Aktioun verweigert (fail-closed), wéi ëmmer am AI-OS.
- Sperre bannen sech un Artifacten, net un Pixelen. E visuelle Element ass eng Darstellung, net eng Substanz: wat gesperrt kënnt ginn ass alles, wat eng Identitéit an Verifizéierbarkéit huet — en Artifact am Hash-Kette-Speicher. Wann en Benotzer em Chat säit „sperr des“, wird et vum UI iwwerseet zu dem Artifact, dat aktuell hanner der Darstellung steet; d’Bedarf ass duerch Aarbechtsplaz-/Artifact-Sperr gedeckt, an keng séparate Regel fir d’Sperrung vu visuelle Elementen wird hinzugeféit (gemäss der Bürokratie vum Hinzufüege). UI-Konfiguratioun, déi de Benotzer behalten will, wird och als Artifact gespeichert an géngt an de selweche Speicher. Interface-Chrome (Knöpfe, Panelen, Layout) ass Implementatioun, net Standard (Prinzip 6), an ass nëmme nie Ziel vu enger Sperr vun der Spezifikatioun.

Offe Fraen: Granularitéit vun der Sperrung ënnerhalb vum Aarbechtsplaz; Bedengunge fir d’Entsperrung pro Aarbeitsplaz; Interaktioun vu de Aarbeitsplaz-Sperr-Zouständen mat dem Verifikatiounstor an mat deem dégradéiertem Modus.

## Bezéiung zu AI-OS

Chat-first UI ass en separéiert Projekt, entwéckelt ënner der selwecher Architektur an de selweche Regele wéi [AI-OS](https://github.com/nikiminchev/AI-OS), awer onofhängeg: eng ofen Spezifikatioun, konkurrenzfäheg Implementatiounen, Ausstéck ëmmer of. Nët zeen am Dokument hei überschreift eng Regel vum AI-OS.