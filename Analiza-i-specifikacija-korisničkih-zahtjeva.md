

# Specifikacija softverskih zahtjeva za Sustav upravljanja gradskim prijevozom
 ## Uvod

 ### Svrha
Ovaj dokument predstavlja specifikaciju softverskih zahtjeva za sustav za upravljanje gradskim prijevozom. Njegova svrha je specificirati zahtjeve kako bi softverski tim mogao unaprijediti već postojeći sustav za upravljanje gradskim prijevozom putnika. Razlog tomu je što se postojeći sustav vodi „na papiru“ te je bitno unaprijediti poslovne procese naše firme kako bi podigli razinu kvalitete usluge zato što se mnogi broj putnika oslanja na naš gradski prijevoz kako bi na vrijeme stigli obaviti različite obaveze u gradu. Dokument je namijenjen softverskom timu kako bi lakše predočili kakav sustav mi želimo. 
 ### Opseg
Gradski autobusi Varaždin svakodnevno i redovito voze kroz grad i okolicu te će se novo osmišljeni sustav baviti moderniziranjem, odnosno digitaliziranjem trenutnog sustava. Sustav bi morao olakšati evidenciju putnika i autobusa te bi morao prikazivati u svakom trenu gdje se nalaze pojedini autobusi kako bi naši putnici mogli pratiti kada će doći njihov autobus i u koje vrijeme. 
 Željeli bi da sustav prikuplja podatke o linijama, voznom redu, kašnjenju, stanicama i slično kako bi mogli na sastancima pomoću strukturiranog ispisa navedenih podataka raspravljati te unaprijediti dodatno naš sustav te po potrebi izmijeniti vozne linije i slično. Također želimo uvesti online kupovinu karata kako bi smanjili gužvu na stanicama te bi uveli čitač karata na ulaz u autobus kako sam vozač ne bih morao to činiti kako bi povećali efikasnost, odnosno ubrzali sam proces.  U samoj aplikaciji bi željeli da se korisnik može prijaviti svojim korisničkim računom te ukoliko je zaposlenik ili putnik, aplikacija mu dozvoljava pojedine funkcije. Uz sve navedeno znatno bi povećali učinkovitost našeg poslovanja te bi učinili gradski prijevoz pristupačnijim i jednostavnijim.

 ### Definicije, akronimi i skraćenice
Neke od skraćenice koje se koriste u sustavu su GPS i AP Varaždin. Neke definicije koje se koriste kod gradskih prijevoza, odnosno koje koristimo u sustavu su autobusni kolodvor, vozni red, pokazna karta, prtljaga i kartomat. „WS Pay“ , sustav koji se koristi pri online transakcijama označava Web Secure Payment Gateway. API koji također koristimo u našem sustavu je aplikacijsko programsko sučelje. Ono je skup određenih pravila i specifikacija koje programeri slijede tako da se mogu služiti uslugama ili resursima operacijskog sustava ili nekog drugog složenog programa, u ovom slučaju Google Maps Platform-a
 ### Reference

Popis linija koje koristi naš sustav gradskog prijevoza može se pregledati na sljedećem linku: https://varazdin.hr/upload/2023/08/kopija_finalno_linije_za_print_od_1-12-2021_64ed87414114d.pdf
<br/>
Osim popisa linija/stanica referenciramo se na članak 4. stavak 1. točka 26. Zakona o prijevozu u cestovnom prometu, temeljem Uredbe broj 181/2022 o pravima putnika u autobusnom prijevozu  i izmjeni Uredbe br. 2006/2004 (NN  127/13).  <br/> 
Sustav mora biti usklađen s gradskim propisima i regulativama za javni prijevoz. Korišteni sustav "WS Pay" za online transakcije možete pronaći na slijedećem linku: https://www.wspay.info/cd/96/o-nama te se slijedeći link odnosi na Google Maps Platform API: https://developers.google.com/maps/apis-by-platform 

### Struktura dokumenta
Ostatak dokumenta sadrži općeniti opis koji sadržava glavne funkcije proizvoda, karakteristike korisnika, ograničenja. Osim toga sadrži funkcionalne i nefunkcionalne zahtjeve te uz to skice zaslona. Funkcionalni zahtjevi su fokusirani na funkcije i ograničenja sustava te se svakom zahtjevu dodjeljuje jedinstveni identifikator. Nefunkcionalni zahtjevi se za razliku od funkcionalnih odnose na izgled softvera, upotrebljivost, performanse, izvođenje softvera i okruženja te sigurnost i privatnost. Skice zaslona koje se nalaze na dnu dokumenta sadrži vizualni prikaz značajka između korisnika i softverskog rješenja. Navedene skice napravljene su u alatu wireframe-a. Njihova svrha je predočimo vizualan prikaz kako bi htjeli da naš sustav izgleda te da opišemo kako bi htjeli da naša aplikacija radi.
## Općeniti opis
### Perspektiva proizvoda
Naš sustav zvan „Bus+“ bi znatno olakšao rad korisnika. Korisnicima, u ovom slučaju putnicima bi putem jednostavnog sučelja omogućio pregled nadolazećih autobusa te bi prikazao njihovu trenutnu lokaciju u gradu Varaždinu uz integraciju gradskog prometnog sustava te GPS-a. Od API-jeva koristio bi sustav API od Google Maps Platforma kako bi integrirali lociranje vozila, prikazivanje stajališta i integraciju karata.  Spomenuto jednostavno sučelje olakšati će putnicima da uoče kada i od kuda polazi njihov autobus. Također bi sam sustav prikazao obližnje autobusa. Prilikom kupnje karata naš sustav bi ovisio o sustavu „WS Pay“ preko kojega bi obavljali online transakcije. Korisnici će registriranjem na naš sustav moći pretplatiti se na neke autobusne linije te će dobivati obavijesti ovisno o pretplaćenim linijama. Također će korisnik ovisno o statusu (student, umirovljenik…) dobivati popuste na kupovinu karata. Sam sustav će našim zaposlenicima omogućiti strukturiran ispis svih podataka za pojedine linije, autobuse i sl. u .xlsx formatu. Prilikom ulaska u autobus, korisnici će skenirati karte na skeneru koji koriste također integrirani sustav Dynamsoft. Taj sustav skenira QR kod koji je dobiven prilikom online kupovine.
### Funkcije proizvoda
Glavne funkcije sustava „Bus+“ koje bi htjeli integrirati su sljedeće:
1.	Upravljanje korisničkim računom – htjeli bi da korisnik može kreirati svoj račun. Postojali bi računi za zaposlenike i računi za putnike i svaki bi imao različite funkcije.
2.	Pregled/definiranje voznih linija, stanica – htjeli bi da zaposlenik može mijenjati stajališta, definirati nova stajališta te istu stvar za vozne linije i slične stvari.
3.	Strukturiran ispis – htjeli bi da zaposlenici imaju pravo na strukturiran ispis svih prikupljenih podataka za pojedina stajališta, vozne linije i slično.
4.	Pregled rasporeda – htjeli bi da putnici mogu pogledati raspored kada autobusi polaze za određenu stanicu.
5.	Raspored obližnjih linija – htjeli bi ukoliko putnici imaju uključeni GPS da im pokaže obližnje vozne linije 
6.	Pretplaćivanje na vozne linije – putnici će se moći pretplatiti na neke vozne linije te će primati obavijesti za pretplaćene linije te će dobivati obavijesti ukoliko bus kasni ili je popust na karte ili slično.
7.	Kupnja karata – htjeli bi da putnici imaju mogućnost kupnje karata online preko našeg sustava
8.	Skeniranje karata – htjeli bi da zaposlenici imaju mogućnost skeniranja QR koda s karata putnika te pregled kupljenih karata i njihovih QR kodova
9.	Evidencije koliko je putnika u busu – htjeli bi da svakim skeniranjem karata pri ulasku se ažurira broj trenutnih putnika te da zaposlenik može pregledati informacije o putnicima koji su bili o odabranom autobusu
10.	Lokacija autobusa – htjeli bi radi sigurnosti da znamo u svakom trenutku gdje se koji autobus nalazi (koja je zadnja stanica koju je autobus posjetio/koje je kašnjenje)
11.	Prošlost vožnji - korisnik će moći pregledati sve svoje prijašnje vožnje, također će zaposlenik moći pregledati prošle vožnje određenog putnika
### Karakteristike korisnika
Sustav „bus+“ koristit će dva tipa korisnika. Ovisno o tipu računa s kojim se registriraju na sustav imati će različite mogućnosti. Zaposlenici moći će definirati vozne linije i redove i mijenjati raspored autobusa odnosno voznih linija. Također će imati opciju pregleda statistike voznih linija, redova, stanica i sl. te će također moći napraviti strukturirani ispis tih podataka. S druge strane, kada se prijave korisnici na sustav imati će opciju pregledati raspored autobusa, pretplatiti se na vozne linije kojima putuju kako bi dobili obavijesti o njihovom uskorom polasku. Također će moći pregledati obližnje autobusa i kupiti online kartu. Ovisno o statusu korisnika (umirovljenik, student…) dobiti će popust na kupnju karata. Svi korisnici moći će upravljati svojim korisničkim računom (staviti profilnu sliku, promijeniti ime…). Korisnici će morati imati minimalnu razinu tehničke pismenosti te se moraju prijaviti svojim računom kako bi dobili pravo na gore spomenute funkcije.
### Ograničenja
Zahtjev pouzdanosti - Softversko rješenje mora biti stabilno i mora izdržat velik broj korisnika u vremenu.
Mobilna podrška – sustav mora sadržavati mobilnu podršku kako naši korisnici mogu „na putu“ provjeriti raspored autobusnih linija.
Sigurnost podataka – pošto se kupnja karata odvija online (bar dio), sustav mora bit siguran kako ne bi došlo do krađe bankovnih podataka ili identiteta
Prilagodljivost promjenama u infrastrukturi / prometu – ukoliko dođe do promjene u stajalištima ili rasporedu, mora bit sposoban brzim promjenama bez velikih poteškoća, mora bit prilagodljiv.
Mora se uzeti u obzir kako ovaj sustav mogu koristiti osobe s slabom tehnološkom pismenošću ili umirovljenici ili djeca te mora bit jednostavan.

### Pretpostavke i ovisnosti
Kao što je navedeno pod ograničenja, moramo pretpostaviti da će se u budućnosti mijenjati autobusne linije, stanice i rasporedi te sustav mora biti prilagodljiv te se brzo ažurirati ukoliko dođe to takvih promjena. Također može doći do ažuriranja podataka ukoliko dođe do kvara autobusa ili nemogućnost vozača.  Ukratko naš softver ovisi o API-ju te ćemo morati ažurirati sustav ukoliko dođe do promjene API-ja.
### Ostalo
Naš sustav bi trebao voditi evidenciju trenutnih putnika u autobusu. Svaki puta kada putnika skenira svoju kartu povećava se broj putnika no nije osmišljeno kako bi se evidentiralo ako je putnik izašao iz autobusa.  

## Funkcionalni zahtjevi

Identifikator|FZ-1
-------------|----
Zahtjev|Kreiranje korisničkog računa
Obrazloženje|Omogućujemo korisnicima kreiranje svoga računa te biranje svog statusa (umirovljenik, student). Ovisno je li korisnički račun od putnika ili zaposlenika, korisnik će imati različite funkcije. Zaposleniku je pridružen njegov identifikacijski broj.
Način provjere|Zaposlenici će imati drugačije sučelje sa drugačijim funkcijama od putnika i njihovih računa
Prioritet[1-5]|1
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"

![FZ-1 - Kreiranje računa](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/bf26305b-0ead-4f52-be3a-f0107a45cb7c)

***

Identifikator|FZ-2
-------------|----
Zahtjev|Pregled/definiranje voznih linija, stanica 
Obrazloženje|Zaposlenici će moći definirati/ažurirati vozne linije i stanice (odrediti vrijeme polaska, stanice s koje polazi...), a Putnici će jedino imati opciju pregledati vozne linije, stanice i linije te ih sortirati po stanici ili vremenu.
Način provjere|Zaposlenik će imati opciju edit dok će putnik imati opciju sort i filter
Prioritet[1-5]|1
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"

![FZ-2 - Pregled/definiranje voznih linija, stanica - Zaposlenik](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/f265f624-7c8a-4cc0-877d-ca61dec80e74)
![FZ-2 - Pregled/definiranje voznih linija, stanica - Putnik](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/6e550749-735e-4cc4-b67d-8eed7f03bbc4)

***


Identifikator|FZ-3
-------------|----
Zahtjev|Pregled/definiranje rasporeda
Obrazloženje|Zaposlenici mogu dodavati rasporede autobusa (polazak, dolazak, stajanja...) dok će putnici samo pregledavati te rasporede. Zaposlenik može pridruživati boje elementima u rasporedu radi asocijacije i lakšeg raspoznavanja.
Način provjere|Zaposlenici će imati opciju edit, dok će putnik imati opciju sort i filter
Prioritet[1-5]|1
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"

![FZ-3 - Pregled/definiranje rasporeda](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/63b30bf4-e8e7-4cf1-b533-2f90655ce089)

***
Identifikator|FZ-4
-------------|----
Zahtjev|Strukturiran ispis
Obrazloženje|Zaposlenici imaju opciju ispisati sve prikupljene podatke za pojedina stajališta, linije i sl. Putnicima neće biti omogućeni strukturirani ispis.
Način provjere|Zaposlenik će birati opciju ispis te će odabrati podatke koje žele da se ispišu uključujući vremenski period
Prioritet[1-5]|2
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"

![FZ-4 - Strukturiran ispis](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/0afb85b8-55f8-46a6-b805-7ceddd14cee3)

***
Identifikator|FZ-5
-------------|----
Zahtjev|Raspored obližnjih autobusa
Obrazloženje|Ukoliko putnici imaju uključeni GPS mogu vidjeti autobuse i ujedno stanice u blizini
Način provjere|Korisnik će na mapi vidjeti označene stanice te raspored autobusa u uskoro vrijeme
Prioritet[1-5]|4
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"

![FZ-5 - Raspored obližnjih autobuseva](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/274f544b-5736-4213-b2f7-d4722fb92c99)

***
Identifikator|FZ-6
-------------|----
Zahtjev|Lokacija autobusa
Obrazloženje|Zaposlenici će moći radi sigurnosti pregledati u svakom trenutku gdje se koji autobus nalazi
Način provjere|Zaposlenici će moći vidjeti za sve autobuse koji trenutno voze zadnju stanicu koju su posjetili
Prioritet[1-5]|2
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"

![FZ-6- Lokacija autobusa](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/49087e6a-b824-4022-a3ec-1f380da5ff25)

***
Identifikator|FZ-7
-------------|----
Zahtjev|Kupnja karata online
Obrazloženje|Korisnici će moći obaviti sigurnu online kupnju karata te će dobiti QR kod karte koju će moći pregledati kod izbornika _moje karte_
Način provjere|Kupci će putem sustava _WS Pay_ Obaviti online transakciju. Ukoliko je došlo do transakcije korisnici dobivaju  QR kod karte.
Prioritet[1-5]|1
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"

![FZ-7 - Kupnja karata online](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/09e44a5c-30b5-4053-ae35-36786785a5f2)


***
Identifikator|FZ-8
-------------|----
Zahtjev|Pregled karata
Obrazloženje|Putnici će moći vidjeti svoje kupljene karte zajedno sa QR kodom karte, Zaposlenik će moći vidjeti sve karte koje je putnika X kupio
Način provjere|Ukoliko korisnik ima, moći će vidjeti listu kupljenih karata, Zaposlenik će pretraživanjem putnika vidjeti sve njegove kupljene karte
Prioritet[1-5]|3
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"


***

Identifikator|FZ-9
-------------|----
Zahtjev|Evidencija putnika
Obrazloženje|Svaki put prilikom skeniranja karte ažurirat će se broj putnika u autobusu te će zaposlenici moći pregledati evidenciju putnika za pojedini autobus
Način provjere|Zaposlenici će prilikom gledanja informacija o autobusu vidjeti broj putnika te informacija za pojedinog putnika
Prioritet[1-5]|1
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"

![FZ-9 - Evidencija putnika](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/7e8d30b3-7b0e-423e-bbd8-a569ae9b2dc4)

***

Identifikator|FZ-10
-------------|----
Zahtjev|Pretplaćivanja na vozne linije
Obrazloženje|Korisnici će se moći pretplatiti na autobusne linije kojima često putuju kako bi dobivali obavijesti
Način provjere|Korisnik može putem gumba pretplati pretplatiti se na liniju te ukoliko je pretplaćen dobit će obavijesti o uskorom polasku i sl.
Prioritet[1-5]|4
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"
***
Identifikator|FZ-11
-------------|----
Zahtjev|Pregledavanje prošlih vožnji
Obrazloženje|Korisnici će moći pregledati prijašnje vožnje (skenirane QR kodove), ujedno će zaposlenik moći pregledati putovanja određenog putnika
Način provjere|Ukoliko je korisnik putovao imati će listu sa prijašnjim vožnjama i informacijama
Prioritet[1-5]|5
Izvor/porijeklo|Dokument "Korisnički zahtjevi - Gradski prijevoz"
***
### Dinamika realizacije zahtjeva 
Ne očekujemo da će svi zahtjevi biti realizirani u inicijalnoj verziji softvera. Prije svega htjeli bi da budu realizirani zahtjevi sa najvećim prioritetom (označen brojem "1" i "2"). To se odnosi na zahtjeve koji su nužni da bi sustav radio. To se odnosno na kreiranje računa, na dodavanje stanica i linija te ujedno i dodavanje rasporeda te pregled kreiranih linija i rasporeda te mogućnost kupnji karata online. Zatim evidencija putnika te strukturiran ispis. Ti zahtjevi su nama nužni jer smatramo da osmišljen sustav ne može bez njih funkcionirati te bi htjeli njih u prvobitnoj verziji kako bi vidjeli isplati li se uopće ulagati u sustav koji doprinosi zajednici te da dobimo _ feedback _korisnika kako bi mogli unaprijediti naš sustav.
<br/>
Zatim kako bi olakšali korištenje sustava, dodali bi mogućnost pregledavanja prijašnjih vožnji, pretplaćivanje na neke vozne linije i ostale značajke koje su naši korisnici nama putem _feedbacka_ predložili.




## Nefunkcionalni zahtjevi
### Izgled softvera

NZ-1 - Željeli bismo da sustav ima jednostavno sučelje, pošto je sustav osmišljen za građane Varaždina, da svaka osoba se može njime koristiti, bilo ona visoko ili nisko tehnološki pismena. Htjeli bi da sustav koristi formalan stil te da koristi palete boja koje se nalaze na grbu Grada Varaždina.
<br/>
NZ-2 - Željeli bismo da kod kreiranja voznih linija da zaposlenik može uz liniju pridružiti neku boju kako bi putnici kod pregleda rasporeda lakše prepoznali linije i možda asocirali liniju s nekom bojom.

### Upotrebljivost softvera
NZ-3 - Sustav ima opciju povećavanja fonta kako bi olakšali korištenje sustava korisnicima s lošim vidom.
<br/>
NZ-4 - Sustav ima opciju za daltoniste, pošto sustav koristi ujedno i boje za razlikovanje linija kako bi im olakšali korištenje sustava.
### Perfomanse softvera
NZ-5 - Sustav je brz i responzivan kako bi naši korisnici mogli na vrijeme ili u žurbi pregledati raspored i kupiti kartu.
<br/>
NZ-6 - Sustav mora biti dostupan korisnicima cijeli dan  te može izdržati velik broj korisnika u isto vrijeme bez rušenja.
<br/>
### Sigurnost i privatnost
NZ-7 - Sustav mora redovno raditi _backup_ prikupljenih podataka ukoliko bi došlo do eventualnog pada sistema.
<br/>
NZ-8 - Prikupljenim informacijama o linijama i korisnicima imaju pristup samo ovlašteni korisnici.
<br/>
NZ-9 - Sustav mora osigurati zaštitu podataka pošto dolazi do online transakcija i korištenje privatnih podataka.
### Ostalo
Nema dodatnih nefunkcionalnih zahtjeva.
## Skice zaslona
U ovom poglavlju nalaze se skice zaslona koje sam prethodno koristio kod funkcionalnih zahtjeva.

### FZ-1 - Kreiranje računa
<br/>

![FZ-1 - Kreiranje računa](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/87bd8417-4dda-4e3f-ae1f-e9d8543588ec)

***
### FZ-2 - Pregled, definiranje voznih linija/stanica
<br/>

![FZ-2 - Pregled/definiranje voznih linija/stanica - Zaposlenik](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/089e59d5-b865-4ed5-8bd8-4d539ff11922)
![FZ-2 - Pregled/definiranje voznih linija/stanica - Putnik](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/bf03ac95-1689-4a4b-a443-014a77a13ad7)
***

### FZ-3 - Pregled/definiranje rasporeda
<br/>

![FZ-3 - Pregled/definiranje rasporeda](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/5ff6e08c-02c4-47ae-b538-57e55e859221)

***

### FZ-4 - Strukturiran ispis
<br/>

![FZ-4 - Strukturiran ispis](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/b89f4057-9825-44c7-8a22-9c4c36dcaeee)

***

### FZ-5 - Raspored obližnjih autobusa
<br/>

![FZ-5 - Raspored obližnjih autobusa](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/3e995707-0f11-44e0-9c56-1e3f33a47974)

***

### FZ-6 - Lokacija autobusa
<br/>

![FZ-6 - Lokacija autobusa](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/4788cfd4-4412-4983-b9ca-d812fc5a9175)

***

### FZ-7 - Kupnja karata online
<br/>

![FZ-7 - Kupnja karata online](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/13d03ce8-2af6-4a10-92df-1ba7e76e4064)

***

### FZ-9 - Evidencija putnika
<br/>

![FZ-9 - Evidencija putnika](https://github.com/foivz/pi2024-zadace-nivancic22/assets/162139109/c7b9114f-e60b-49cf-b490-7829568ae4d3)
