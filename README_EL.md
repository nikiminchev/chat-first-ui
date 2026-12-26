# Chat-first UI — v0.1.0

25 Δεκεμβρίου 2026 | Ιδρυτικό σύνολο εγγράφων | © Ευρωπαϊκή Ένωση (2026)

Το **Chat-first UI** είναι το έργο διεπαφής χρήστη του [AI-OS](https://github.com/nikiminchev/AI-OS) — ξεχωριστό έργο, αναπτυσσόμενο υπό την ίδια αρχιτεκτονική και κανόνες, αλλά ανεξάρτητο: ένα ανοιχτό προδιαγραφή, ανταγωνιστικές υλοποιήσεις (η αρχή ARM), συμπεριλαμβανομένων ανεξάρτητων υλοποιήσεων διεπαφής.

Η καθοδηγητική του αρχή είναι **«Chat-first, not UI-first»**: αν η ΤΝ μπορεί να το παραδώσει στη συνομιλία, καμία άλλη διεπαφή δεν χρειάζεται. Η πρωτεύουσα διεπαφή είναι η συνομιλία· γραφική διεπαφή χτίζεται μόνο για ό,τι η συνομιλία δεν μπορεί να διαχειριστεί.

Το πακέτο αυτό είναι υποψήφιο δημοσίευσης, όχι πιστοποιημένη υλοποίηση.

Γλώσσες: [English](README.md) · [Български](README_BG.md) · [Français](README_FR.md) · [Deutsch](README_DE.md) · [Español](README_ES.md) · [Italiano](README_IT.md) · [Português](README_PT.md) · [Polski](README_PL.md) · [Română](README_RO.md) · [čeština](README_CS.md) · [Slovenčina](README_SK.md) · [Slovenščina](README_SL.md) · [Hrvatski](README_HR.md) · [Magyar](README_HU.md) · [Ελληνικά](README_EL.md) · [eesti](README_ET.md) · [latviešu](README_LV.md) · [lietuvių](README_LT.md) · [suomi](README_FI.md) · [svenska](README_SV.md) · [dansk](README_DA.md) · [Nederlands](README_NL.md) · [Gaeilge](README_GA.md) · [Malti](README_MT.md) · [العربية](README_AR.md) · [Türkçe](README_TR.md) · [Kurdî](README_KU.md) · [עברית](README_HE.md) · [Українська](README_UK.md) · [ქართული](README_KA.md) · [Հայերեն](README_HY.md) · [Македонски](README_MK.md) · [Shqip](README_SQ.md) · [Català](README_CA.md) · [Galego](README_GL.md) · [Euskara](README_EU.md) · [Lëtzebuergesch](README_LB.md) · [Cymraeg](README_CY.md) · [Gàidhlig](README_GD.md) · [Rumantsch](README_RM.md) · [Íslenska](README_IS.md) · [Norsk](README_NO.md) · [Føroyskt](README_FO.md) · [Русский](README_RU.md) · [Беларуская](README_BE.md) · [Српски](README_SR.md) · [Bosanski](README_BS.md) · [Црногорски](README_ME.md) · [Romani](README_ROM.md) · [ייִדיש](README_YI.md) · [Русински](README_RUE.md) · [Occitan](README_OC.md) · [Brezhoneg](README_BR.md) · [Corsu](README_CO.md) · [Sardu](README_SC.md) · [Sicilianu](README_SCN.md) · [Furlan](README_FUR.md) · [Ladin](README_LAD.md) · [Plattdüütsch](README_NDS.md) · [Hornjoserbšćina](README_HSB.md) · [Frysk](README_FY.md) · [Asturianu](README_AST.md) · [Mirandés](README_MWL.md) · [Elsässisch](README_ALS.md) · [Scots](README_SCO.md) · [Davvisámegiella](README_SE.md) · [Armãneashti](README_RUP.md) · [عربية تشادية](README_SHU.md) · [Taqbaylit](README_KAB.md) · [Tachawit](README_SHY.md) · [ⵜⴰⵎⴰⵣⵉⵖⵜ](README_TZM.md) · [Tumzabt](README_MZB.md) · [Ngambay](README_SBA.md) · [Kanembu](README_KBH.md)

## Αρχές

Βλ. [αρχές](PRINCIPLES.md). Συνοπτικά:

- **Chat-first, not UI-first.** Η συνομιλία είναι η πρωτεύουσα διεπαφή.
- **Μία οθόνη, μία εργασία.** Ανάγκη → αποτελέσματα → επιλογή, όχι κατάλογος των πάντων.
- **Προοδευτική αποκάλυψη.** Η απλούστερη διαδρομή είναι προεπιλεγμένη και ορατή· όλα τα άλλα ανοίγουν κατ' απαίτηση.
- **Στρώματα, όχι ομοιομορφία.** Στρώμα χρήστη, στρώμα ενσωματωτή, στρώμα υλοποιητή.
- **Γραφειοκρατία της προσθήκης.** Μια νέα λειτουργία πρέπει να ανακαλύπτεται χωρίς εκπαίδευση.
- **Το UX είναι υλοποίηση, όχι πρότυπο.** Η προδιαγραφή ορίζει τι πρέπει να μπορεί ο χρήστης· οι υλοποιήσεις ανταγωνίζονται στην εμφάνιση.
- **Καθολική προσβασιμότητα.** Μαζί με το [UII](https://github.com/nikiminchev/universal-interaction-interoperability) — ανεξαρτησία από λειτουργικό σύστημα, γραφικό περιβάλλον, συσκευές, αισθητηριακές ικανότητες, τοποθεσία και πρωτόκολλα.
- **Κλείδωμα εφαρμογών.** Οι εφαρμογές μπορούν να κλειδώσουν και να ξεκλειδώσουν· ο κανόνας είναι αυστηρά προσθετικός και δεν ακυρώνει κανέναν άλλο κανόνα. Προεπιλογμένα γίνεται στη συνομιλία και περνά από την πύλη επαλήθευσης του AI-OS όπως κάθε πρόταση.

## Σχετικά έργα

- [AI-OS](https://github.com/nikiminchev/AI-OS) — το λειτουργικό σύστημα ΤΝ για το οποίο το έργο παρέχει τη διεπαφή.
- [UII — Universal Interaction Interoperability](https://github.com/nikiminchev/universal-interaction-interoperability) — σχετικό ανεξάρτητο έργο για καθολική, προσβάσιμη, ασφαλή και ανθεκτική σε σφάλματα αλληλεπίδραση.

## Συγγραφικό δικαίωμα

Συγγραφέας και ιδρυτής του έργου: Nikolay Marinov Minchev.
Αναπτύχθηκε με τη βοήθεια του Vibe (Mistral AI, GLM). Βλ. [AUTHORS.md](AUTHORS.md).

## Άδειες και δικαιώματα

Τεκμηρίωση: CC BY-SA 4.0. Αφιερωμένο στην Ευρωπαϊκή Ένωση — © Ευρωπαϊκή Ένωση (2026), με υποχρεωτική αναφορά του συγγραφέα. Βλ. [LICENSE.md](LICENSE.md).

**Αν όχι εγώ, ποιος; Αν όχι σήμερα, πότε;**
