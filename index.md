---
layout: default
title: Padomeme – Privacy Policy / Πολιτική απορρήτου
---

# Padomeme — Privacy policy

**Effective date: 21 December 2026**

Padomeme is operated by Stamatios Asvestas, Third Eye Studio. For questions about privacy or requests concerning your personal data, email [thirdeyestudio.support@gmail.com](mailto:thirdeyestudio.support@gmail.com). [App support](./support.html) is available at the same address.

## Data stored on your device

You can play without creating an account or connecting to the internet. Your settings, team names and selected team photos, saved matches, scores and word progress are stored on your device. Team names and photos are used for gameplay and are not intentionally sent to our servers. You can remove locally stored data by deleting the app (rather than offloading it) or clearing the relevant web browser's site data. Local device backups are subject to your device and account settings.

## Optional gameplay statistics

Gameplay statistics are optional. In updates with gameplay collection enabled, choosing “Συμφωνώ” allows statistics from newly started games to be sent to Supabase to improve the word collection and gameplay. Choosing “Όχι, ευχαριστώ” keeps gameplay statistics on your device and does not limit play. Previously saved choices are respected. Change or withdraw your choice at any time in Settings → Περισσότερα → Απόρρητο και δεδομένα. Withdrawal stops future uploads and prevents pending records from the previously eligible games being uploaded later if you agree again; it does not automatically delete records already received by the server. You can contact us about deletion.

With your consent, we collect word IDs and outcomes (correct, passed, timed out or unresolved), match and turn IDs, active time and remaining time, first or repeated exposure on the device, selected categories and difficulty, round and team counts, app version, platform and optional word-feedback reasons. Team names, photos, sound recordings and the word-suggestion installation identifier are not included. Gameplay IDs distinguish games and turns; they are not account IDs. Network addresses are processed by the service and a keyed network hash is used for abuse prevention and rate limiting. These data are not used for advertising or cross-app tracking. Internal data-quality checks may exclude unusual answer patterns from aggregate reports without changing local scores.

Earlier releases, including 0.1.7 and the initial App Store release 0.2.79, have gameplay uploads disabled even when an agreement is saved. The earlier TEST collection remains closed; enabling a new collection does not relabel or upload old TEST matches. Gameplay, saved matches and personal word progress continue to work locally and offline. Gameplay consent and advertising choices remain separate.

## Optional word suggestions

If you choose to send a suggested word or short phrase, the app transmits the text and a submission ID to our private review inbox. It also sends a random installation identifier. Network information is used to prevent abuse. The backend derives separate keyed hashes from the installation identifier and network address for rate limits. The service uses these values to enforce submission limits and identify retries. Suggestions are checked against the word collection and earlier suggestions, and may be considered for future updates. They do not automatically become playable words.

Submitting suggestions is voluntary. Please do not include personal data in suggested words. We use submissions to consider improvements to the game and use rate-limit data to protect the service from spam and misuse. Our legitimate interests are maintaining and improving the service and protecting its availability. The app does not require suggestions to play.

## Service providers

Supabase provides the database and Edge Functions for the suggestion service and optional gameplay collection. The primary database is hosted in AWS's EU West (Ireland) region. Operational logs, support, Edge Function processing and other service provider operations may involve processing in other countries. See Supabase's [data residency and international transfer information](https://supabase.com/legal/privacy-resources/data-residency-and-transfers-faq) and [data processing terms](https://supabase.com/legal/customer-resources/data-processing-addendum). Our privacy and support pages are hosted by GitHub Pages. When visiting these pages or contacting us by email, those service providers may process connection or email information to deliver their services.

## Retention and deletion

We plan to review and export suggestions and detailed records at least once each calendar month, verify the exports, and remove exported detailed records from the hosted inbox and collection. Local exports and their copies are intended to be deleted within a month of download. We retain per-word statistical totals to inform the word collection. Rate-limit records are designed to be removed during subsequent submissions after their short quota windows expire. Provider backups and operational logs can have separate retention periods. We retain support correspondence as needed to address your request and applicable obligations. We can review individual deletion requests using the contact address above.

## Advertising and tracking

**Current status — 19 December 2026:** paid advertising is not enabled. The submitted first App Store build has no advertising SDK; standard preparation builds contain inactive Google Mobile Ads (AdMob) and Google's User Messaging Platform (UMP). Explicit private consent-test builds may contact Google to display the published consent form and Google demo ads using the data and choices described below. They do not use our paid ad units. On Android this test app is installed separately from the Google Play app, with separate local storage. Creating an AdMob account, registering ad units or publishing a consent message does not by itself switch on advertising in the app. The following covers these private tests and the advertising feature being prepared, not an assertion that paid ads are already serving in the standard app.

### Advertising provider and information

When enabled, AdMob would provide full-screen advertisements at selected breaks between rounds. The game can continue if an ad is unavailable. We do not supply team names, selected photos, suggested-word text or the game's per-word attempt records to AdMob as part of this integration.

Google's SDKs and the advertising partners identified in the consent message may process IP addresses, approximate location derived from IP, device or advertising identifiers, ad impressions and interactions, and technical diagnostics. These support ad delivery, measurement, security and fraud prevention; personalization depends on the applicable choices and permissions. We do not request precise-location permission for advertising. See Google's [Android SDK data disclosure](https://developers.google.com/admob/android/privacy/play-data-disclosure) and [iOS SDK data disclosure](https://developers.google.com/admob/ios/privacy/data-disclosure).

### Advertising choices are separate

Where advertising consent is required, UMP will display a message explaining the purposes and partners before ad requests are allowed. The European message being configured provides consent, manage-options and do-not-consent choices. Advertising choices are stored separately from your optional gameplay-statistics choice. Declining advertising consent does not prevent local gameplay; it does not necessarily mean that all advertisements or all technical processing stop. Limited or non-personalized ads may be available depending on your choices, the provider's rules and local requirements.

Where UMP requires a privacy-options entry point, Settings → Περισσότερα → Απόρρητο διαφημίσεων lets you revisit the provider's form and change or withdraw your choice. This row becomes available when the advertising feature and its required privacy options are active. Withdrawal affects future processing; it does not automatically erase earlier provider records. You can also use your device's advertising privacy controls and [Google's ad controls](https://myadcenter.google.com/).

On iOS, advertising-identifier access or tracking that requires Apple's permission must also respect App Tracking Transparency. Current builds do not request that permission. A Google consent choice does not replace Apple's system permission.

Google explains its data use in [How Google uses information from partner apps](https://policies.google.com/technologies/partner-sites) and its [Privacy Policy](https://policies.google.com/privacy). Google and disclosed partners may process information outside your country, including outside the EEA; see Google's [transfer frameworks](https://policies.google.com/privacy/frameworks). Their retention periods differ from our suggestion-service records; see [Google's retention policy](https://policies.google.com/technologies/retention). Deleting Padomeme does not automatically delete data already held by an advertising provider. You can contact us for help with a request or use the provider's own privacy controls.

The game is for a general audience. Audience and age-related advertising settings, required disclosures and native consent/ad tests must be reviewed before live serving is enabled. Please contact us if you believe a child has submitted personal information so that we can review the request.

## Your rights

Subject to applicable data protection law, you may request access to, correction or deletion of personal data, restriction of processing, portability, or object to processing. Where processing is based on consent, you may withdraw that consent. You may also lodge a complaint with your local data protection authority. In Greece, the authority is the [Hellenic Data Protection Authority](https://www.dpa.gr/).

We do not require a user account, so we may need information sufficient to locate a particular submission or other record. We will request only information reasonably needed to verify and respond to your request. Please contact [thirdeyestudio.support@gmail.com](mailto:thirdeyestudio.support@gmail.com).

---

# Πολιτική απορρήτου Padomeme

**Ημερομηνία έναρξης ισχύος: 19 Δεκεμβρίου 2026**

Υπεύθυνος επεξεργασίας είναι ο Σταμάτιος Ασβεστάς, Third Eye Studio. Για θέματα απορρήτου ή αιτήματα σχετικά με τα δεδομένα σου, επικοινώνησε στο [thirdeyestudio.support@gmail.com](mailto:thirdeyestudio.support@gmail.com). [Υποστήριξη εφαρμογής](./support.html).

## Δεδομένα στη συσκευή

Μπορείς να παίξεις χωρίς λογαριασμό και χωρίς σύνδεση στο διαδίκτυο. Οι ρυθμίσεις, τα ονόματα και οι φωτογραφίες ομάδων, τα αποθηκευμένα παιχνίδια, οι βαθμολογίες και η πρόοδος λέξεων αποθηκεύονται στη συσκευή σου. Τα ονόματα και οι φωτογραφίες χρησιμοποιούνται στο παιχνίδι και δεν αποστέλλονται σκόπιμα στους διακομιστές μας. Μπορείς να αφαιρέσεις τα τοπικά δεδομένα διαγράφοντας την εφαρμογή (όχι μόνο αποφορτώνοντάς την) ή καθαρίζοντας τα δεδομένα ιστοτόπου στον φυλλομετρητή σου. Τα αντίγραφα ασφαλείας της συσκευής εξαρτώνται από τις ρυθμίσεις της συσκευής και του λογαριασμού σου.

## Προαιρετικά στατιστικά παιχνιδιού

Τα στατιστικά παιχνιδιού είναι προαιρετικά. Σε ενημερώσεις με ενεργή συλλογή, η επιλογή «Συμφωνώ» επιτρέπει την αποστολή στατιστικών από νέα παιχνίδια στο Supabase για τη βελτίωση της συλλογής λέξεων και του παιχνιδιού. Η επιλογή «Όχι, ευχαριστώ» κρατά τα στατιστικά στη συσκευή και δεν περιορίζει το παιχνίδι. Σεβόμαστε τις ήδη αποθηκευμένες επιλογές. Μπορείς να αλλάξεις ή να ανακαλέσεις τη συγκατάθεση από Ρυθμίσεις → Περισσότερα → Απόρρητο και δεδομένα. Η ανάκληση σταματά τις μελλοντικές αποστολές και εμποδίζει τη μεταγενέστερη αποστολή εκκρεμών εγγραφών από τα προηγουμένως επιλέξιμα παιχνίδια, ακόμη κι αν συμφωνήσεις ξανά. Δεν διαγράφει αυτόματα εγγραφές που έλαβε ήδη ο διακομιστής. Μπορείς να επικοινωνήσεις μαζί μας για διαγραφή.

Με τη συγκατάθεσή σου συλλέγουμε αναγνωριστικά λέξεων και αποτελέσματα (σωστή απάντηση, πάσο, λήξη χρόνου ή μη ολοκληρωμένη εμφάνιση), αναγνωριστικά παιχνιδιού και σειράς, ενεργό χρόνο και υπόλοιπο χρόνου, πρώτη ή επαναλαμβανόμενη εμφάνιση στη συσκευή, επιλεγμένες κατηγορίες και δυσκολία, αριθμό γύρων και ομάδων, έκδοση, πλατφόρμα και προαιρετικούς λόγους δυσκολίας λέξεων. Δεν περιλαμβάνονται ονόματα ομάδων, φωτογραφίες, ηχογραφήσεις ή το αναγνωριστικό εγκατάστασης των προτάσεων λέξεων. Τα αναγνωριστικά παιχνιδιού και σειράς δεν είναι αναγνωριστικά λογαριασμού. Η υπηρεσία επεξεργάζεται διευθύνσεις δικτύου και χρησιμοποιεί κλειδωμένο κατακερματισμό δικτύου για αποτροπή κατάχρησης και περιορισμό αιτημάτων. Δεν χρησιμοποιούμε αυτά τα δεδομένα για διαφημίσεις ή παρακολούθηση μεταξύ εφαρμογών. Εσωτερικοί έλεγχοι ποιότητας μπορεί να εξαιρούν ασυνήθιστα μοτίβα απαντήσεων από συγκεντρωτικές αναφορές χωρίς αλλαγή των τοπικών σκορ.

Προηγούμενες εκδόσεις, όπως η 0.1.7 και η πρώτη έκδοση App Store 0.2.79, έχουν απενεργοποιημένες αποστολές ακόμη κι αν έχει αποθηκευτεί συμφωνία. Η παλαιότερη TEST συλλογή παραμένει κλειστή· η νέα συλλογή δεν επαναταξινομεί ούτε ανεβάζει παλιά TEST παιχνίδια. Το παιχνίδι, οι αποθηκεύσεις και η προσωπική πρόοδος λειτουργούν τοπικά και εκτός σύνδεσης. Η συγκατάθεση στατιστικών και οι επιλογές διαφημίσεων παραμένουν ξεχωριστές.

## Προτάσεις λέξεων

Όταν επιλέγεις να στείλεις μια λέξη ή σύντομη φράση, η εφαρμογή στέλνει το κείμενο και ένα αναγνωριστικό υποβολής στο ιδιωτικό μας σύστημα αξιολόγησης. Στέλνει επίσης ένα τυχαίο αναγνωριστικό εγκατάστασης. Πληροφορίες δικτύου χρησιμοποιούνται για την αποτροπή κατάχρησης. Ο διακομιστής δημιουργεί ξεχωριστά κρυπτογραφικά αποτυπώματα του αναγνωριστικού εγκατάστασης και της διεύθυνσης δικτύου για την επιβολή ορίων. Οι προτάσεις ελέγχονται σε σχέση με τη συλλογή και τις προηγούμενες προτάσεις και ενδέχεται να χρησιμοποιηθούν σε μελλοντικές ενημερώσεις.

Η υποβολή είναι προαιρετική. Μην γράφεις προσωπικά στοιχεία στις προτάσεις σου. Χρησιμοποιούμε τις προτάσεις για τη βελτίωση του παιχνιδιού και τα στοιχεία περιορισμού για την προστασία της υπηρεσίας από ανεπιθύμητες υποβολές. Έννομο συμφέρον μας είναι η συντήρηση, η βελτίωση και η προστασία της υπηρεσίας. Δεν χρειάζεται να στείλεις πρόταση για να παίξεις.

## Πάροχοι υπηρεσιών

Χρησιμοποιούμε τη Supabase για τη βάση δεδομένων και τις λειτουργίες του διακομιστή για τις προτάσεις και την προαιρετική συλλογή στατιστικών παιχνιδιού. Η κύρια βάση βρίσκεται στην περιοχή AWS EU West (Ιρλανδία). Η υποστήριξη, τα λειτουργικά αρχεία καταγραφής και άλλες υπηρεσίες ενδέχεται να περιλαμβάνουν επεξεργασία σε άλλες χώρες. Περισσότερες πληροφορίες παρέχει η [Supabase](https://supabase.com/legal/privacy-resources/data-residency-and-transfers-faq) και οι [όροι επεξεργασίας της](https://supabase.com/legal/customer-resources/data-processing-addendum). Οι σελίδες απορρήτου και υποστήριξης φιλοξενούνται στο GitHub Pages. Κατά την πρόσβαση στις σελίδες ή την επικοινωνία με email, οι αντίστοιχοι πάροχοι ενδέχεται να επεξεργαστούν στοιχεία σύνδεσης ή email για την παροχή της υπηρεσίας.

## Διατήρηση και διαγραφή

Σχεδιάζουμε να ελέγχουμε και να εξάγουμε προτάσεις και αναλυτικά στοιχεία τουλάχιστον μία φορά κάθε ημερολογιακό μήνα, να επαληθεύουμε τις εξαγωγές και να αφαιρούμε τα εξαγόμενα αναλυτικά στοιχεία από τη φιλοξενούμενη συλλογή. Στόχος είναι η διαγραφή των τοπικών εξαγωγών και αντιγράφων τους εντός ενός μήνα από τη λήψη τους. Διατηρούμε συγκεντρωτικά στατιστικά ανά λέξη για τη βελτίωση της συλλογής. Τα δεδομένα ορίων υποβολής έχουν σχεδιαστεί να διαγράφονται σε επόμενες υποβολές μετά τη λήξη των σύντομων περιόδων τους. Τα αντίγραφα ασφαλείας και αρχεία καταγραφής των παρόχων ενδέχεται να έχουν διαφορετικό χρόνο διατήρησης. Διατηρούμε την αλληλογραφία υποστήριξης όσο χρειάζεται για το αίτημά σου και τις εφαρμοστέες υποχρεώσεις. Για ατομικό αίτημα διαγραφής μπορείς να επικοινωνήσεις μαζί μας.

## Διαφημίσεις και παρακολούθηση

**Τρέχουσα κατάσταση — 19 Δεκεμβρίου 2026:** η κανονική προβολή διαφημίσεων επί πληρωμή δεν είναι ενεργοποιημένη. Η πρώτη έκδοση που υποβλήθηκε στο App Store δεν περιλαμβάνει διαφημιστικό SDK· οι κανονικές εκδόσεις προετοιμασίας περιλαμβάνουν ανενεργά Google Mobile Ads (AdMob) και User Messaging Platform (UMP). Ρητά επιλεγμένες ιδιωτικές εκδόσεις δοκιμής συναίνεσης μπορούν να επικοινωνούν με την Google για να εμφανίσουν το δημοσιευμένο μήνυμα συναίνεσης και δοκιμαστικές διαφημίσεις της Google, με τα δεδομένα και τις επιλογές που περιγράφονται παρακάτω. Δεν χρησιμοποιούν τις δικές μας ενότητες διαφημίσεων επί πληρωμή. Στο Android η δοκιμαστική εφαρμογή εγκαθίσταται χωριστά από την εφαρμογή Google Play και έχει δική της τοπική αποθήκευση. Η δημιουργία λογαριασμού AdMob, ενοτήτων διαφημίσεων ή η δημοσίευση μηνύματος συναίνεσης δεν ενεργοποιεί από μόνη της τις διαφημίσεις στην εφαρμογή. Τα παρακάτω καλύπτουν αυτές τις ιδιωτικές δοκιμές και τη λειτουργία που προετοιμάζεται, όχι ήδη ενεργή προβολή διαφημίσεων επί πληρωμή στην κανονική εφαρμογή.

### Πάροχος διαφημίσεων και πληροφορίες

Όταν ενεργοποιηθεί, το AdMob θα παρέχει διαφημίσεις πλήρους οθόνης σε επιλεγμένα διαλείμματα μεταξύ γύρων. Αν δεν υπάρχει διαθέσιμη διαφήμιση, το παιχνίδι μπορεί να συνεχιστεί. Στο πλαίσιο αυτής της ενσωμάτωσης δεν δίνουμε στο AdMob ονόματα ομάδων, επιλεγμένες φωτογραφίες, κείμενα προτάσεων λέξεων ή τα αναλυτικά αποτελέσματα προσπαθειών ανά λέξη.

Τα SDK της Google και οι διαφημιστικοί συνεργάτες που αναφέρονται στο μήνυμα συναίνεσης ενδέχεται να επεξεργάζονται διεύθυνση IP, κατά προσέγγιση τοποθεσία από την IP, αναγνωριστικά συσκευής ή διαφήμισης, εμφανίσεις και αλληλεπιδράσεις διαφημίσεων, καθώς και τεχνικά διαγνωστικά. Χρησιμοποιούνται για προβολή, μέτρηση, ασφάλεια και αποτροπή απάτης· η εξατομίκευση εξαρτάται από τις επιλογές και τις άδειες. Δεν ζητάμε άδεια ακριβούς τοποθεσίας για διαφημίσεις. Βλ. τις πληροφορίες SDK για [Android](https://developers.google.com/admob/android/privacy/play-data-disclosure) και [iOS](https://developers.google.com/admob/ios/privacy/data-disclosure).

### Ξεχωριστές επιλογές διαφημίσεων

Όπου απαιτείται διαφημιστική συγκατάθεση, το UMP θα εμφανίζει μήνυμα με τους σκοπούς και τους συνεργάτες πριν επιτραπούν αιτήματα διαφημίσεων. Το ευρωπαϊκό μήνυμα που ρυθμίζεται προσφέρει συναίνεση, διαχείριση επιλογών και άρνηση. Οι επιλογές διαφημίσεων αποθηκεύονται χωριστά από τη συγκατάθεση για προαιρετικά στατιστικά παιχνιδιού. Η άρνηση δεν εμποδίζει το τοπικό παιχνίδι και δεν σημαίνει αναγκαστικά διακοπή κάθε διαφήμισης ή κάθε τεχνικής επεξεργασίας. Μπορεί να είναι διαθέσιμες περιορισμένες ή μη εξατομικευμένες διαφημίσεις, ανάλογα με τις επιλογές, τους κανόνες του παρόχου και τις τοπικές απαιτήσεις.

Όπου το UMP απαιτεί πρόσβαση στις επιλογές απορρήτου, από Ρυθμίσεις → Περισσότερα → Απόρρητο διαφημίσεων μπορείς να ανοίξεις ξανά τη φόρμα και να αλλάξεις ή να ανακαλέσεις την επιλογή. Η γραμμή εμφανίζεται όταν ενεργοποιηθούν η διαφημιστική λειτουργία και οι αντίστοιχες απαιτούμενες επιλογές. Η ανάκληση αφορά μελλοντική επεξεργασία και δεν διαγράφει αυτόματα παλαιότερα αρχεία του παρόχου. Μπορείς επίσης να χρησιμοποιήσεις τις ρυθμίσεις διαφημιστικού απορρήτου της συσκευής και τα [εργαλεία της Google](https://myadcenter.google.com/).

Στο iOS, η πρόσβαση σε διαφημιστικό αναγνωριστικό ή παρακολούθηση που απαιτεί άδεια της Apple πρέπει να σέβεται και το App Tracking Transparency. Οι τρέχουσες εκδόσεις δεν ζητούν αυτή την άδεια. Η επιλογή στη φόρμα της Google δεν αντικαθιστά την άδεια του λειτουργικού συστήματος.

Η Google εξηγεί τη χρήση δεδομένων στις σελίδες [Πληροφορίες από συνεργαζόμενες εφαρμογές](https://policies.google.com/technologies/partner-sites?hl=el) και [Πολιτική απορρήτου](https://policies.google.com/privacy?hl=el). Η ίδια και οι αναφερόμενοι συνεργάτες ενδέχεται να επεξεργάζονται πληροφορίες εκτός της χώρας σου, συμπεριλαμβανομένων χωρών εκτός ΕΟΧ· βλ. τα [πλαίσια διαβίβασης](https://policies.google.com/privacy/frameworks?hl=el). Οι χρόνοι διατήρησής τους διαφέρουν από τα αρχεία της δικής μας υπηρεσίας προτάσεων· βλ. την [πολιτική διατήρησης της Google](https://policies.google.com/technologies/retention?hl=el). Η διαγραφή του Padomeme δεν διαγράφει αυτόματα δεδομένα που έχουν ήδη αποσταλεί σε διαφημιστικό πάροχο. Για βοήθεια με αίτημα μπορείς να επικοινωνήσεις μαζί μας ή να χρησιμοποιήσεις τα εργαλεία απορρήτου του παρόχου.

Το παιχνίδι απευθύνεται σε γενικό κοινό. Οι ρυθμίσεις κοινού και ηλικιακής μεταχείρισης, οι απαιτούμενες γνωστοποιήσεις και οι δοκιμές συναίνεσης/διαφημίσεων στις συσκευές πρέπει να ελεγχθούν πριν ενεργοποιηθεί κανονική προβολή. Αν πιστεύεις ότι παιδί έχει υποβάλει προσωπικές πληροφορίες, επικοινώνησε μαζί μας για να εξετάσουμε το αίτημα.

## Τα δικαιώματά σου

Σύμφωνα με την εφαρμοστέα νομοθεσία, μπορείς να ζητήσεις πρόσβαση, διόρθωση, διαγραφή, περιορισμό επεξεργασίας, φορητότητα ή να εναντιωθείς στην επεξεργασία. Όπου η επεξεργασία βασίζεται σε συγκατάθεση, μπορείς να την ανακαλέσεις. Μπορείς επίσης να υποβάλεις καταγγελία στην αρμόδια αρχή, όπως στην [Αρχή Προστασίας Δεδομένων Προσωπικού Χαρακτήρα](https://www.dpa.gr/) στην Ελλάδα.

Δεν απαιτείται λογαριασμός χρήστη, επομένως ενδέχεται να χρειαστούμε επαρκή στοιχεία για να εντοπίσουμε μια συγκεκριμένη υποβολή ή εγγραφή. Θα ζητήσουμε μόνο τα στοιχεία που είναι εύλογα απαραίτητα για να ελέγξουμε και να απαντήσουμε στο αίτημά σου. Επικοινωνία: [thirdeyestudio.support@gmail.com](mailto:thirdeyestudio.support@gmail.com).

[Όροι χρήσης / Terms of Service](./terms.html)
