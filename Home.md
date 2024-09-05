# Tehnička Dokumentacija Projekta "Shareables"

"Shareables" je aplikacija za upravljanje dokumentima i direktorijumima, sa naglaskom na granularnu kontrolu dozvola i mogućnost deljenja sadržaja putem linkova. Korisnici mogu kreirati, ažurirati, brisati radne prostore, direktorijume i dokumente, kao i upravljati dozvolama drugih korisnika nad ovim resursima. Sistem takođe omogućava kreiranje deljivih linkova za dokumente koje korisnici poseduju, omogućavajući pregled dokumenta čak i za neautorizovane korisnike.

## **Napomene**
* Korisnici se ne auto-loginuju po registraciji! Da bi se korisnik ulogovao neophodno je da gadja login API koji ce mu vratiti token sa njegovim privilegijama ako unese validne kredencijale
* Za lako testiranje ruta najbolje je napraviti jednu globalnu promenljivu u Postmanu u kojoj cete cuvati JWT token i ubacivati ga u autorizacioni heder pri svakom requestu
* BITNO - Kada se kreira novi radni prostor bilo kog tipa, korisnik mora da se ponovo uloguje da bi dobio novi token sa priviegijama za taj radni prostor (token se trenutno ne auto-refresuje)
* Kada se nekom korisniku dodeljuju privilegije nad nekim radnim prostorom (ovo mogu da rade svi korisnici koji imaju UserWorkspaceUseCaseModification UseCase nad datim radnim prostorom), neophodno je da prethodno nad tim radnim prostorom, kao i nad svim njegovim "precima" u hijerarhiji, postoji WorkspaceRetrieval UseCase sa ID-jem 3. Ovo znaci da ako zelite nekom radnom prostoru da dodelite neki UseCase, dodelite mu prvo WorkspaceRetrieval, a sistem ce automatski dodeliti isti i njegovim precima

## Glavne Funkcionalnosti
1. Upravljanje Radnim Prostorima (Workspaces)
Korisnici mogu kreirati radne prostore (koji mogu biti direktorijumi ili dokumenti), brisati ih, ažurirati ili deliti sa drugim korisnicima. Radni prostori se dele u tri glavna tipa:

Workspace: generalni radni prostor koji sadrži direktorijume i dokumente.
Directory: radni prostor koji služi kao folder za druge radne prostore.
Document: radni prostor koji sadrži tekstualni ili drugi sadržaj, sa mogućnošću dodavanja medija.
2. Granularne Dozvole
Aplikacija "Shareables" koristi granularni sistem dozvola, omogućavajući korisnicima da definišu tačne ovlašćenja drugih korisnika nad radnim prostorima. Korisnici mogu dodeljivati sledeće dozvole:

WorkspaceRetrieval: dozvola za pregled određenog radnog prostora.
UserWorkspaceUseCaseModification: dozvola za dodeljivanje ili oduzimanje dozvola drugim korisnicima.
Create, Update, Delete: dozvole za kreiranje, ažuriranje ili brisanje radnih prostora.
Svaki korisnik ima svoj set dozvola definisan za svaki radni prostor u kojem učestvuje, i dozvole se nasleđuju kroz hijerarhiju radnih prostora.

3. Deljenje Dokumenata putem Linkova
Korisnici koji poseduju radne prostore mogu generisati privremene linkove za deljenje dokumenata. Ovi linkovi omogućavaju neautorizovanim korisnicima pristup dokumentima bez prijave na sistem:

Kreiranje linkova: Korisnik može kreirati link sa nasumično generisanim tokenom koji važi određeno vreme.
Pregled putem linkova: Svako ko poseduje link može otvoriti dokument u roku važenja linka.
4. Upravljanje Korisničkim Dozvolama
Vlasnici radnih prostora mogu dodeljivati ili oduzimati dozvole drugim korisnicima. Ako korisnik ima odgovarajuću dozvolu (npr. UserWorkspaceUseCaseModification), može upravljati dozvolama na radnim prostorima kojima upravlja. Prilikom dodele dozvola, vodi se računa o naslednim pravilima — ne može se dodeliti dozvola u potrebi ako ona nije prisutna na nadređenom radnom prostoru.

5. Rad sa Medijima
Korisnici mogu dodavati slike ili druge medije radnim prostorima, a mediji se prikazuju zajedno sa dokumentima kada se oni preuzimaju ili pregledaju putem linkova.

Test Slučajevi
1. Registracija Korisnika
Test: Prilikom registracije korisnik dobija inicijalni radni prostor sa svim neophodnim dozvolama.
Napomena: Nakon registracije, korisnik mora da se prijavi putem zasebnog endpoint-a kako bi dobio JWT token sa svojim dozvolama.
2. Kreiranje Dokumenta
Test: Kreiraj novi radni prostor tipa dokument. Proveri da li korisnik ima ispravne dozvole nakon ponovne prijave.
3. Kreiranje Direktorijuma
Test: Kreiraj novi radni prostor tipa direktorijum. Proveri hijerarhiju unutar radnih prostora.
4. Brisanje Dokumenta
Test: Pokušaj brisanja dokumenta sa odgovarajućim dozvolama.
5. Brisanje Direktorijuma
Test: Pokušaj brisanja direktorijuma. Proveri slučaj kada direktorijum sadrži podređene radne prostore.
6. Dohvatanje Dokumenta sa Slikama
Test: Pokušaj da dohvatiš dokument sa pripojenim medijima i proveri da li se slike pravilno prikazuju.
7. Ažuriranje Radnog Prostora
Test: Izmeni sadržaj ili ime postojećeg radnog prostora i proveri da li su izmene ispravno sačuvane.
8. Dodeljivanje Dozvola Korisnicima
Test: Dodaj korisniku dozvole nad radnim prostorom. Proveri nasleđivanje dozvola u nadređenim radnim prostorima.
9. Oduzimanje Dozvola Korisnicima
Test: Oduzmi korisniku dozvole nad radnim prostorom. Proveri slučaj kada korisnik nema prava na radni prostor.
10. Kreiranje Linka za Dokument
Test: Kreiraj privremeni link za deljenje dokumenta. Proveri ispravnost linka i njegovo vremensko ograničenje.
11. Pregled Dokumenta putem Linka
Test: Pokušaj pregleda dokumenta putem kreiranog linka bez prijave na sistem.
Zaključak
Aplikacija "Shareables" pruža bogat skup funkcionalnosti za upravljanje dokumentima i direktorijumima sa granularnim dozvolama, što omogućava visok nivo kontrole nad pristupom i deljenjem sadržaja. Sve funkcionalnosti su osmišljene tako da zadovolje različite potrebe korisnika, a test slučajevi osiguravaju ispravnost ključnih delova sistema.