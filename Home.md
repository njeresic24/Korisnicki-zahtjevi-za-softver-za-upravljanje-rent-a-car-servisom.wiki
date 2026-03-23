# Specifikacija softverskih zahtjeva za Upravljanje rent-a-car servisom

**Kolegij:** Programsko inženjerstvo

**Akademska godina:** 2025./2026.

**Autor:** Nives Jerešić

**Datum:** ožujak 2026.



## 1. UVOD

### 1.1. Svrha

Ovaj dokument opisuje sve zahtjeve i kriterije potrebne za izgradnju desktop aplikacije za iznajmljivanje osobnih vozila, limuzina i putničkih i teretnih kombija namijenjenih posebnim prigodama. Svrha dokumenta je detaljan opis i evidencija korisničkih zahtjeva koji će se koristiti za dizajn i implementaciju aplikacije. Kriteriji i zahtjevi definirani su u skladu s potrebama zaposlenika i voditelja rent-a-car servisa.

Dokument je namijenjen projektnim menadžerima, koji će upravljati provođenjem projekta, kao i razvojnom timu koji će razviti aplikaciju. Također, koristit će ga dizajneri korisničkog sučelja kako bi osigurali pregledan i estetski ugodan izgled aplikacije.

Osim toga, dokument se može koristiti za potvrđivanje svih zahtjeva zaposlenika, čime se osigurava da su svi aspekti aplikacije usklađeni s njihovim očekivanjima i potrebama. Krajnji korisnici ove aplikacije bit će zaposlenici i voditelj servisa.

### 1.2. Opseg

Problemska domena obuhvaća upravljanje rent-a-car servisom, s posebnim naglaskom na organizaciju rezervacija vozila, planiranje servisa te praćenje korištenja i financijskih pokazatelja voznog parka. Trenutni način rada, koji se temelji na Excel tablicama, smanjuje preglednost podataka, uzrokuje koliziju termina te onemogućuje efikasnu analizu poslovanja.

Aplikacija će se koristiti na računalu poslovnice rent-a-car servisa, a namijenjena je zaposlenicima za svakodnevno upravljanje rezervacijama i evidenciju vozila, kao i voditelju servisa za praćenje financijskih izvještaja.

Predloženo ime aplikacije je "Rentbox" i ovo će biti jedina verzija aplikacije.

Radi se o novom softverskom rješenju koje zamjenjuje postojeći način vođenja servisa putem Excel tablica.

Aplikacija će omogućiti evidenciju voznog parka, upravljanje rezervacijama vozila (po satu ili danu), planiranje i evidenciju servisa, sprječavanje preklapanja termina, evidenciju klijenta koji rezervira vozilo, kontrolu stanja vozila prilikom povrata te obračun cijene najma. Također, omogućit će generiranje godišnjeg financijskog izvještaja pojedinog vozila i izvještaja o ukupnom korištenju vozila unutar određenog perioda.

Aplikacija neće obuhvaćati online rezervacije, povezivanje s vanjskim sustavima niti mobilnu ili internet verziju aplikacije.

Očekivane dobrobiti uključuju bolju organizaciju poslovanja, smanjenje pogrešaka pri rezervacijama, jasniji pregled podataka, efikasnije planiranje servisa i kvalitetnije praćenje financijskih rezultata.

### 1.3. Definicije, akronimi i skraćenice

* **Vozilo** - sredstvo za najam (osobni automobil, putnički ili teretni kombi, limuzina).
* **Rezervacija** - zapis o najmu vozila koji uključuje klijenta i vremenski period najma.
* **Servis vozila** - planirani tehnički pregled i održavanje vozila zbog sigurnosti i registracije.
* **Zaposlenik** - korisnik sustava s ovlastima unosa i pregleda podataka o vozilima, upravljanja rezervacijama i servisima te evidentiranja povrata vozila.
* **Voditelj servisa** - korisnik sustava koji, uz sve funkcije zaposlenika, ima pristup izvještajima i financijama.
* **Stanje kilometara** - ukupna prijeđena udaljenost vozila izražena u kilometrima.
* **Cijena najma** - iznos koji korisnik plaća za korištenje vozila, definiran po satu ili po danu.

### 1.4. Reference

1. “830-1998 - IEEE Recommended Practice for Software Requirements Specifications.” IEEE, 1998. [Online]. Available: http://ieeexplore.ieee.org/servlet/opac?punumber=5841

2. Dokument opisa problemske domene

3. Slike izrađene u alatu Figma: https://www.figma.com/

### 1.5. Struktura dokumenta

U **poglavlju 1** opisuju se tipovi vozila dostupni za najam, područje poslovanja i poteškoće u postojećem načinu vođenja servisa.

**Poglavlje 2** fokus stavlja na svrhu uvođenja aplikacije koja zaposlenicima pomaže u svakodnevnom radu.

U **poglavlju 3** definira se evidencija voznog parka zajedno sa svim potrebnim podacima o vozilu i njihova kategorizacija.

**Poglavlje 4** sadrži funkcionalnosti aplikacije vezane uz rezervaciju i servisiranje vozila.

**Poglavlje 5** opisuje proces rezervacije i povrata vozila, evidentiranje stanja vozila i oštećenja te automatski obračun cijena najma.

**Poglavlje 6** definira uloge zaposlenika i voditelja servisa, omogućava pregled izvještaja te cjelokupan nadzor vozila i financija.


## 2. OPĆENITI OPIS

### 2.1. Perspektiva proizvoda
Softverski sustav Rentbox predstavlja aplikaciju koja se koristi na računalu poslovnice rent-a-car servisa. Aplikacija pohranjuje sve podatke o vozilima (naziv, marka, datum posljednje registracije, početna kilometraža u tekućoj godini, godište, broj registracije, gorivo, prosječna potrošnja, kategorija), rezervacijama, servisima i financijama u lokalnu bazu podataka. Radi samostalno, bez stalne veze s vanjskim sustavima.

Aplikacija se sastoji od dva dijela: korisničkog sučelja koje koriste zaposlenici i administrativno sučelje koje koristi voditelj servisa. Korisničko sučelje za zaposlenike omogućuje zaposlenicima jednostavan unos i pregled rezervacija te upravljanje servisima. Administrativno sučelje za voditelja servisa omogućuje sve što i korisničko sučelje, uz dodatni pristup izvještajima o korištenju pojedinog vozila i financijama.

Rentbox zamjenjuje dosadašnje Excel tablice i ručno vođenje poslovanja.

Budući da se aplikacija koristi samo unutar poslovnog prostora, prikaz informacija je pregledan i navigacija kroz aplikaciju je jednostavna.

### 2.2. Funkcije proizvoda
Funkcionalnosti Rentbox aplikacije koje će biti implementirane su:
* Evidencija voznog parka i svih podataka o vozilima.
* Rezervacija vozila po satu ili danu.
* Praćenje i planiranje termina servisa.
* Evidentiranje stanja vozila nakon povratka iz servisa, uključujući kilometražu i oštećenja.
* Obračun cijene najma vozila.
* Različite korisničke uloge: zaposlenik i voditelj servisa.
* Pristup izvještajima o korištenju vozila i financijama.

### 2.3. Karakteristike korisnika
Korisnici aplikacije Rentbox dolaze iz dvije glavne skupine , pri čemu svaka skupina ima specifične potrebe i razinu tehnološke pismenosti. Aplikacija je jednostavno dizajnirana tako da zadovolji potrebe obje skupine.

* **Zaposlenici:**
Ova skupina obuhvaća osobe koje svakodnevno upravljaju rezervacijama vozila i planiranjem servisa. Zaposlenici imaju osnovnu ili srednju razinu tehnološke pismenosti i rutinu u korištenju uredskih programa. Njihova glavna potreba je da aplikacija omogućuje brzo i jednostavno unošenje i pregled rezervacija, termina servisa i stanja vozila. Zaposlenici nemaju pristup financijskim izvještajima i administrativnim funkcijama, ali moraju moći evidentirati vozila i njihove podatke (naziv, marka, datum posljednje registracije, početna kilometraža u tekućoj godini, godište, broj registracije, gorivo, prosječna potrošnja, kategorija), osobe koje iznajmljuju vozila (klijente), period na koji je vozilo rezervirano i eventualna oštećenja.

* **Voditelj servisa:**
To je osoba s višom stručnom spremom ili dugogodišnjim iskustvom. Voditelj servisa ima napredno računalno znanje i koristi aplikaciju za praćenje financija i analiziranje korištenja voznog parka. Njima je važno da aplikacija omogućuje pristup izvještajima o financijama, analizu dobiti po vozilu, unos prosječne cijene goriva te planiranje cijena najma. Voditelj servisa ima pristup svim funkcijama zaposlenika, ali uz dodatne administrativne i analitičke mogućnosti.

Svi korisnici moraju se prijaviti u aplikaciju vlastitim korisničkim podacima prije korištenja.

### 2.4. Ograničenja
Rentbox podrazumijeva rad s osobnim podacima klijenata i financijskim podacima servisa pa je pristup ograničen unosom vlastitih korisničkih podataka (prijavom zaposlenika i voditelja servisa).
S obzirom na problemsku domenu i karakteristike rješenja, nisu uočena dodatna značajna ograničenja: aplikacija se koristi unutar poslovnice na stolnom računalu pa hardverske specifikacije ne predstavljaju problem. Interakcija s drugim sustavima, poput povezivanja s postojećim Excel tablicama je moguće, ali ne utječe značajno na razvoj softvera.

Od izvođača se očekuje da Rentbox bude razvijen na profesionalan i pouzdan način. Naručitelj ne postavlja specifična ograničenja vezana uz metodologiju, alate ili tehnologije izrade.

### 2.5. Pretpostavke i ovisnosti
Pretpostavlja se da će zaposlenici i voditelj servisa imati osnovne vještine i znanje za korištenje aplikacije. Aplikacija ovisi o ispravnom unosu podataka o vozilima, rezervacijama, servisima i redovitom ažuriranju baze podataka. Također, smatra se da u vremenskom periodu izrade aplikacije neće biti promjena u zakonima i korištenim tehnologijama koje bi mogla izazvati promjene u softveru.

### 2.6. Ostalo
Nema potrebe za elaboracijom dodatnih aspekata.

## 3. FUNKCIONALNI ZAHTJEVI

| **Identifikator** | **FZ-1** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti pristup samo autentificiranim korisnicima. |
| **Obrazloženje** | Rentbox mora ograničiti pristup osobnim podacima klijenata koji rezerviraju vozilo tako da ih samo ovlaštene osobe smiju unositi i čitati. |
| **Način provjere** | Upis ispravnih korisničkih podataka treba rezultirati uspješnom autentifikacijom i omogućiti korisniku daljnji rad u sustavu. U slučaju neispravnih korisničkih podataka autentifikacija treba biti neuspješna i rad u sustavu će biti onemogućen. |
| **Prioritet [1-5]** | 1 |
| **Izvor** | Zaposlenici rent-a-car servisa |

**Skica: Početno sučelje za odabir korisničke uloge i Prijava korisnika u sustav.**
<img width="1366" height="768" alt="2 - Početno sučelje za odabir korisničke uloge" src="https://github.com/user-attachments/assets/7d2cf1a8-6463-4a11-84cf-be3acb69f043" />

  
<img width="1366" height="768" alt="Prijava u app" src="https://github.com/user-attachments/assets/c6c6d472-f696-49d3-8545-f202dc1eef15" />




---

| **Identifikator** | **FZ-2** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti unos novog vozila uz ključne podatke (naziv, marka, datum posljednje registracije, početna kilometraža u tekućoj godini, godište, broj registracije, gorivo, prosječna potrošnja, kategorija). |
| **Obrazloženje** | U Rentbox je potrebno unijeti sva vozila kako bi se vodila evidencija voznog parka. |
| **Način provjere** | Nakon provedenog unosa podataka, sva vozila trebaju biti trajno zapisana i vidljiva u Rentbox-u. |
| **Prioritet [1-5]** | 1 |
| **Izvor** | Zaposlenici rent-a-car servisa |

**Skica: Prikaz unosa novog vozila.**
<img width="1912" height="923" alt="4 – Prikaz unosa novog vozila (FZ-2)" src="https://github.com/user-attachments/assets/f47186d4-4287-42cc-a65e-1673bae561e1" />


---

| **Identifikator** | **FZ-3** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti prikaz svih vozila i njihovih podataka iz baze. |
| **Obrazloženje** | Zaposlenici moraju u svakom trenutku moći vidjeti vozila dostupna za rezervaciju, rezervirana vozila i vozila kojima je potrebno servisiranje. |
| **Način provjere** | Popis vozila i njihovih podataka treba biti trajno zapisan i vidljiv u sustavu. |
| **Prioritet [1-5]** | 1 |
| **Izvor** | Zaposlenici rent-a-car servisa |

**Skica: Prikaz voznog parka.**
<img width="1917" height="923" alt="3 - Prikaz voznog parka (FZ-3-)" src="https://github.com/user-attachments/assets/80599322-e8d6-4a53-babd-8b37de75fbf6" />


---

| **Identifikator** | **FZ-4** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti rezervaciju vozila po satu ili danu uz unos trajanja rezervacije i podataka o klijentu. |
| **Obrazloženje** | Unosom rezervacije i podataka o klijentu osigurava se točna evidencija i fleksibilno upravljanje rezervacijama. |
| **Način provjere** | Unesena rezervacija treba biti trajno zapisana i vidljiva u sustavu. |
| **Prioritet [1-5]** | 1 |
| **Izvor** | Zaposlenici rent-a-car servisa |

**Skica: Prikaz unosa nove rezervacije.**
<img width="1918" height="917" alt="Unos nove rezervacije" src="https://github.com/user-attachments/assets/b6ae7dc8-5a72-4ca4-9dc9-5f23d0c14dd7" />


---

| **Identifikator** | **FZ-5** |
| :--- | :--- |
| **Zahtjev** | Sustav će onemogućiti rezervaciju vozila ako je vozilo već rezervirano ili na servisu u istom terminu. |
| **Obrazloženje** | Sustav sprječava rezervaciju vozila koje je već rezervirano ili na servisu, čime se izbjegavaju dvostruki termini i kolizije. |
| **Način provjere** | Sustav ne smije dopustiti unos rezervacije ako već postoji rezervacija ili servis u istom terminu. |
| **Prioritet [1-5]** | 1 |
| **Izvor** | Zaposlenici rent-a-car servisa |

---

| **Identifikator** | **FZ-6** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti unos termina servisa za vozilo uz označavanje da se radi o servisu. |
| **Obrazloženje** | Evidencija servisa je potrebna kako bi se osiguralo redovito održavanje vozila. |
| **Način provjere** | Uneseni termin servisa treba biti trajno zapisan i vidljiv u sustavu. |
| **Prioritet [1-5]** | 1 |
| **Izvor** | Zaposlenici rent-a-car servisa |

**Skica: Prikaz unosa servisa.**
<img width="1916" height="922" alt="6 – Prikaz unosa servisa (FZ-6)" src="https://github.com/user-attachments/assets/4853d047-32fb-490c-8c12-4f55a6d2495f" />


---

| **Identifikator** | **FZ-7** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti unos podataka o stanju vozila nakon povratka, uključujući kilometražu i oštećenja. |
| **Obrazloženje** | Sustav evidentira stanje vozila nakon povratka kako bi zaposlenici pratili stanje voznog parka i održavali kvalitetu vozila. |
| **Način provjere** | Uneseni podaci o stanju vozila trebaju biti trajno zapisani i vidljivi u sustavu. |
| **Prioritet [1-5]** | 2 |
| **Izvor** | Zaposlenici rent-a-car servisa |

---

| **Identifikator** | **FZ-8** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti izradu izvještaja o korištenju vozila i financijskim rezultatima u zadanom razdoblju. |
| **Obrazloženje** | Izvještaji omogućuju praćenje poslovanja i donošenje poslovnih odluka. |
| **Način provjere** | Nakon generiranja izvještaja, podaci trebaju biti točno prikazani u skladu s unesenim podacima u sustavu. |
| **Prioritet [1-5]** | 2 |
| **Izvor** | Zaposlenici rent-a-car servisa |

---

| **Identifikator** | **FZ-9** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti prikaz statističkih podataka o korištenju vozila i dobiti po vozilu. |
| **Obrazloženje** | Statistički podaci omogućuju analizu korištenja vozila i financijske uspješnosti. |
| **Način provjere** | Sustav treba ispravno izračunati i prikazati statističke podatke na temelju postojećih podataka. |
| **Prioritet [1-5]** | 2 |
| **Izvor** | Zaposlenici rent-a-car servisa |

**Skica: Prikaz statističkih podataka o korištenju vozila i dobiti po vozilu.**
<img width="1918" height="922" alt="7 - Prikaz statističkih podataka o korištenju vozila i dobiti po vozilu (FZ-9)" src="https://github.com/user-attachments/assets/305b8815-8284-447b-ab85-bf379222a450" />


---

| **Identifikator** | **FZ-10** |
| :--- | :--- |
| **Zahtjev** | Sustav će omogućiti automatski obračun cijene najma na temelju trajanja i vrste rezervacije. |
| **Obrazloženje** | Sustav automatski obračunava cijenu najma prema trajanju i vrsti rezervacije, čime zaposlenici naplaćuju korištenje vozila. |
| **Način provjere** | U sustav se unese vrsta i trajanje rezervacije te se provjeri ispravnost izračunate cijene. |
| **Prioritet [1-5]** | 1 |
| **Izvor** | Zaposlenici rent-a-car servisa |

---

| **Identifikator** | **FZ-11** |
| :--- | :--- |
| **Zahtjev** | Sustav mora omogućiti prikaz vozila kojima ističe registracija za manje od mjesec dana. |
| **Obrazloženje** | Pravovremeno uočavanje vozila kojima ističe registracija omogućuje planiranje servisa i sprječava korištenje neregistriranih vozila. |
| **Način provjere** | Vozila kojima registracija ističe unutar 30 dana trebaju biti automatski prikazana u posebnom prikazu. |
| **Prioritet [1-5]** | 2 |
| **Izvor** | Zaposlenici rent-a-car servisa |

**Skica: Prikaz vozila kojima je potrebno servisiranje.**
<img width="1917" height="923" alt="5 – Prikaz vozila kojima ističe registracija za manje od 30 dana (FZ-11)" src="https://github.com/user-attachments/assets/0e08bf56-aac6-4f95-8f54-c6803424c9aa" />


---

### 3.1. Dinamika realizacije zahtjeva
U aplikaciji će biti realizirani svi zahtjevi:
* **FZ-1** - Sustav će omogućiti pristup samo autentificiranim korisnicima.
* **FZ-2** - Sustav će omogućiti unos novog vozila uz ključne podatke (naziv, marka, datum posljednje registracije, početna kilometraža u tekućoj godini, godište, broj registracije, gorivo, prosječna potrošnja, kategorija).
* **FZ-3** - Sustav će omogućiti prikaz svih vozila i njihovih podataka iz baze.
* **FZ-4** - Sustav će omogućiti rezervaciju vozila po satu ili danu uz unos trajanja rezervacije i podataka o klijentu.
* **FZ-5** - Sustav će onemogućiti rezervaciju vozila ako je vozilo već rezervirano ili na servisu u istom terminu.
* **FZ-6** - Sustav će omogućiti unos termina servisa za vozilo uz označavanje da se radi o servisu.
* **FZ-7** - Sustav će omogućiti unos podataka o stanju vozila nakon povratka, uključujući kilometražu i oštećenja.
* **FZ-8** - Sustav će omogućiti izradu izvještaja o korištenju vozila i financijskim rezultatima u zadanom razdoblju.
* **FZ-9** - Sustav će omogućiti prikaz statističkih podataka o korištenju vozila i dobiti po vozilu.
* **FZ-10** - Sustav će omogućiti automatski obračun cijene najma na temelju trajanja i vrste rezervacije.
* **FZ-11** - Sustav mora omogućiti prikaz vozila kojima ističe registracija za manje od mjesec dana.

## 4. NEFUNKCIONALNI ZAHTJEVI
### 4.1. Izgled softvera
**NFZ-1** - Sustav će koristiti konzistentne boje i ikone za status vozila.
**NFZ-2** - Sustav će imati pregledan prikaz komponenti s velikim interaktivnim gumbima.

### 4.2. Upotrebljivost softvera
**NFZ-3** - Administrativne funkcionalnosti bit će dostupne samo ovlaštenim korisnicima.
**NFZ-4** - Sustav će omogućiti jednostavno korištenje i navigaciju za korisnike bez tehnološkog predznanja.

### 4.3. Performanse softvera
**NFZ-5** - Sustav će osigurati točnost izračuna cijene najma, bez pogrešaka u financijskim izvještajima.

### 4.4. Izvođenje softvera i okruženje
**NFZ-6** - Sustav će omogućiti lokalno korištenje unutar poslovnice bez gubitka podataka ili kolizije rezervacija.

### 4.5. Sigurnost i privatnost
**NFZ-7** - Sustav će omogućiti pristup administrativnim funkcijama samo ovlaštenim zaposlenicima putem prijave.

### 4.6. Ostalo
Nema identificiranih dodatnih nefunkcionalnih zahtjeva.

## 5. SKICE ZASLONA

### **5.1. Slika početnog sučelja za odabir korisničke uloge.**
<img width="1366" height="768" alt="2 - Početno sučelje za odabir korisničke uloge" src="https://github.com/user-attachments/assets/3cb905fd-5805-42eb-9ef9-a3f3ded3711f" />

---
### **5.2. Slika prijave korisnika u sustav.**
<img width="1366" height="768" alt="Prijava u app" src="https://github.com/user-attachments/assets/6af1f100-1e59-4e11-9868-a7d192a2d715" />

---
### **5.3. Prikaz voznog parka.**
<img width="1917" height="923" alt="3 - Prikaz voznog parka (FZ-3-)" src="https://github.com/user-attachments/assets/fd23abe7-269a-4128-ba3c-226632c08001" />

---
### **5.4. Prikaz unosa novog vozila.**
<img width="1912" height="923" alt="4 – Prikaz unosa novog vozila (FZ-2)" src="https://github.com/user-attachments/assets/2d254d20-6d6b-4997-bd49-fac4df746554" />

---
### **5.5. Prikaz unosa nove rezervacije.**
<img width="1918" height="917" alt="Unos nove rezervacije" src="https://github.com/user-attachments/assets/5a92d2ce-f51c-4496-80cd-2c2900a52a51" />

---
### **5.6. Prikaz vozila kojima je potrebno servisiranje.**
<img width="1917" height="923" alt="5 – Prikaz vozila kojima ističe registracija za manje od 30 dana (FZ-11)" src="https://github.com/user-attachments/assets/281fe62a-9e40-4e12-8127-7dad14d2f575" />

---
### **5.7. Prikaz unosa servisa.**
<img width="1916" height="922" alt="6 – Prikaz unosa servisa (FZ-6)" src="https://github.com/user-attachments/assets/42267e03-5144-43ea-a309-1fb7ce778deb" />

---
### **5.8. Prikaz statističkih podataka o korištenju vozila i dobiti po vozilu.**
<img width="1918" height="922" alt="7 - Prikaz statističkih podataka o korištenju vozila i dobiti po vozilu (FZ-9)" src="https://github.com/user-attachments/assets/6a7bbcdd-0f58-4407-b6d4-d563fba22567" />


