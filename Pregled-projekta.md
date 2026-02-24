# Preliminarna specifikacija projekta

## Softversko inženjerstvo - Projekat

### Sistem za prodaju kafe (Coffee Shop Backend)

---

# 1. Opšti opis projekta

Cilj projekta je razvoj distribuiranog backend sistema za digitalnu kafe prodavnicu. Sistem omogućava korisnicima pregled jelovnika, poručivanje proizvoda i prilagođavanje napitaka, dok menadžeri upravljaju artiklima, sezonskom ponudom i narudžbinama.

Projekat se realizuje timski, u dvonedeljnim sprintovima, kroz iterativni razvoj i kontinuiranu integraciju.

Fokus projekta:

* arhitektura mikroservisa
* kvalitet koda i testiranje
* DevOps prakse (CI/CD, Docker, Ansible)
* dokumentacija i timska saradnja

Ukupna vrednost projekta: **70 bodova**.

---

# 2. Organizacija rada

* Rad u grupama od 3 do 5 studenata.
* Razvoj kroz dvonedeljne sprintove.
* Review napretka svake druge nedelje.
* Dve formalne odbrane:

  * nakon 6. nedelje
  * nakon 12. nedelje

Timovi samostalno odlučuju kako će organizovati rad. Studenti mogu:

* podeliti rad po servisima
* svi raditi zajedno na svim delovima
* imati **dedikovanog frontend developera** ukoliko žele

Organizacija rada unutar tima je odgovornost samog tima.

---

# 3. Arhitektura sistema

Sistem se sastoji od backend servisa i obavezne frontend aplikacije.

## 3.1 Backend servisi

Backend se sastoji od tri servisa i opcionog API Gateway-a.

### Korisnički servis (Auth & Profile)

Odgovornosti:

* registracija i login
* JWT autentikacija
* upravljanje profilima
* loyalty poeni
* zabrana pristupa

Tipovi korisnika:

* admin
* manager
* customer

Funkcionalnosti:

* registracija customer i manager korisnika
* aktivacioni email preko message brokera
* login i izdavanje JWT tokena
* uređivanje profila
* sinhronizacija loyaltyPoints sa servisom narudžbina

---

### Katalog i naručivanje (Menu & Orders)

Glavni entiteti:

* MenuItem
* Ingredient
* Order
* OrderItem

Funkcionalnosti:

Katalog:

* GET /menu
* GET /menu/{id}
* filtriranje po sezoni i tipu
* CRUD operacije za manager-a

Naručivanje:

* kreiranje porudžbine
* prilagođavanje sastojaka
* dinamičko formiranje cene
* loyalty popusti
* otkazivanje porudžbine

Manager funkcije:

* promena statusa porudžbine
* poništavanje porudžbine

Notifikacije:

* asinhrono slanje događaja Notifikacionom servisu

---

### Servis za notifikacije

Odgovornosti:

* šabloni notifikacija
* slanje email poruka
* arhiva notifikacija

Svi zahtevi dolaze asinhrono preko message brokera.

---

### API Gateway (opciono)

* centralizovan ulaz
* routing
* logovanje i tracing

---

## 3.2 Frontend aplikacija (Obavezno)

Svaki tim mora implementirati frontend aplikaciju koja komunicira sa backend servisima.

Zahtevi:

* Studenti mogu koristiti **bilo koji programski jezik ili framework**.
* Ne postoji obavezna frontend tehnologija.
* Timovi sami odlučuju da li:

  * svi rade frontend
  * ili postoji dedikovani frontend developer.

Frontend mora sadržati sve funkcionalnosti koje backend pruža, uključujući:

* autentikaciju i login
* pregled jelovnika
* kreiranje i prilagođavanje porudžbina
* upravljanje porudžbinama prema ulozi
* menadžerske funkcionalnosti

Ukoliko tim ima dedikovanog frontend developera, očekuje se da ta osoba:

* implementira funkcionalan korisnički interfejs
* vodi računa o izgledu i upotrebljivosti aplikacije
* obezbedi pravilnu integraciju sa backend API-jima

Frontend koristi **Swagger/OpenAPI dokumentaciju** koju backend generiše.

Važne napomene:

* Na predmetu se **ne obrađuje nijedan konkretan frontend jezik ili framework**.
* Asistent će davati primere za:

  * Docker integraciju
  * code quality pristupe
  * testiranje

Frontend testovi su obavezni. Studenti treba da implementiraju:

* funkcionalne testove
* API integracione testove
* ili UI testove, u zavisnosti od tehnologije.

---

# 4. Nefunkcionalni zahtevi

Obavezno:

* Spring Boot backend
* Baza podatakla
* JWT sigurnost
* Role-based access control
* Swagger/OpenAPI dokumentacija github wiki
* Unit testovi, minimum 80% pokrivenost servisnog sloja (procenat po dogovoru 80 je placeholder)

DevOps zahtevi:

* GitHub Actions CI pipeline
* Dockerfile za backend i frontend
* docker-compose okruženje
* Ansible deploy playbook
* Jinja2 konfiguracioni šabloni

Frontend zahtevi:

* mora raditi lokalno i kroz Docker
* mora koristiti backend API-je
* mora pratiti osnovne code quality principe

---

# 5. Plan rada po sprintovima i vežbama

Sprintovi traju dve nedelje i prate plan vežbi.

## Sprint 1 (Nedelje 1-2)

* Inicijalizacija + GitHub
* Upravljanje zahtevima + UML

Ishodi:

* inicijalni repozitorijum
* user stories
* UML model sistema

---

## Sprint 2 (Nedelje 3-4)

* REST API + testovi
* API testiranje

Ishodi:

* prvi endpointi
* servisni testovi
* Postman ili Bruno kolekcija
* Newman test u CI

---

## Sprint 3 (Nedelje 5-6)

* Swagger/OpenAPI
* Kvalitet koda

Ishodi:

* kompletna OpenAPI dokumentacija
* statička analiza i refaktorisanje

Nakon ovog sprinta sledi prva odbrana.

---

## Sprint 4 (Nedelje 7)

* CI/CD

Ishodi:

* GitHub Actions workflow

---

## Sprint 5 (Nedelje 8-9)

* Docker
* Docker Compose + PostgreSQL

Ishodi:

* orkestracija servisa
* automatizovani deploy
* Dockerized servisi i frontend
---

## Sprint 6 (Nedelje 10-12)

* Ansible + Jinja2
* Profilisanje + debug
* Završna prezentacija

Ishodi:

* analiza performansi
* finalni demo sa frontend aplikacijom

---

# 6. Tehnički zahtevi repozitorijuma

Repo mora sadržati:

* README
* arhitekturalni dijagram
* OpenAPI JSON
* Dockerfile za backend i frontend
* docker-compose.yml
* GitHub Actions workflow
* Ansible playbook
* Wiki dokumentaciju
