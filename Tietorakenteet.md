# Tietorakenteet

## Vapaat ajat
Sisältää vapaan ajan tunnisteluvun, aloitusajan, samanaikaisesten vuorojen maksimimäärän sekä viitteen lentokenttään jota vapaa aika koskee.

```SQL
CREATE TABLE  (
	id INTEGER NOT NULL, 
        startTime DATETIME NOT NULL,
        maxAmount INTEGER NOT NULL,
        airfield_id INTEGER NOT NULL,
	PRIMARY KEY (id), 
	FOREIGN KEY(airfield_id) REFERENCES airfields (id),

);
```
### Huomioita
Vapaalle ajalle on määritetty vain alkamisaika, ei loppumisaikaa. Vapaalla ajalla on aina sama kesto, oletusarvoisesti 10min (tätä ei ole toistaiseksi määritelty missään). Vapaan ajan kesto on määriteltävä niin, että varaus on aina vapaan ajan monikerta. 

## Ajanvaraukset
Sisältää varatun ajan tunnisteluvun, alku- sekä loppuajan, viitteen varaajaan ja lentokenttään sekä varauksen mukana mahdollisesti syötetyt lisätiedot. Sisältää myös luomispäivän sekä viimeisimmän muokkauspäivän.

```SQL
CREATE TABLE reservations (
	id INTEGER NOT NULL, 
	date_created DATETIME, 
	date_modified DATETIME, 
        startTime DATETIME NOT NULL,
        endTime DATETIME NOT NULL,
        info TEXT NOT NULL,
        user_id INTEGER NOT NULL,
        airfield_id INTEGER NOT NULL,
	PRIMARY KEY (id), 
	FOREIGN KEY(user_id) REFERENCES users (id), 
	FOREIGN KEY(airfield_id) REFERENCES airfields (id),
);
```

## Varatut ajat
Liitostaulu, sisältää tunnisteluvun, sekä viitteen vapaaseen aikaan sekä ajanvaraukseen.

```SQL
CREATE TABLE reservedTimeslots (
	id INTEGER NOT NULL, 
	reservation_id INTEGER NOT NULL, 
	timeslot_id INTEGER NOT NULL, 
	PRIMARY KEY (id), 
	FOREIGN KEY(reservation_id) REFERENCES reservations (id), 
	FOREIGN KEY(timeslot_id) REFERENCES timeslots (id),
);
```

## Käyttäjät
Sisältää käyttäjän tunnisteluvun, käyttäjänimen, nimen, rooli (Lentäjä, Lennonjohtaja tai Ylläpitäjä), sähköpostiosoitteen sekä puhelinnumeron. Sisältää myös luomispäivän sekä viimeisimmän muokkauspäivän.
```SQL
CREATE TABLE  (
	id INTEGER NOT NULL, 
	date_created DATETIME, 
	date_modified DATETIME, 
	username STRING NOT NULL, 
	name STRING NOT NULL, 
	role STRING NOT NULL, 
	password STRING NOT NULL, 
	email STRING NOT NULL, 
	phone STRING NOT NULL, 
	PRIMARY KEY (id), 
);
```

## Lentokentät
Sisältää lentokentän tunnisteluvun sekä nimen.
```SQL
CREATE TABLE airfields (
	id INTEGER NOT NULL, 
	name STRING NOT NULL, 
	PRIMARY KEY (id), 
);
```

## Tietokantakaavio
```mermaid
classDiagram
    Airfield "1" -- "*" Reservation
    Airfield "1" -- "*" Timeslot
    Reservation "*" -- "1" User
    ReservedTimeslot "*" -- "1" Timeslot
    ReservedTimeslot "*" -- "1" Reservation

    class Airfield{
        id: integer
        name: string
    }
    class Reservation{
        id: integer
        startTime: datetime
        endTime: datetime
        info: text
        date_created: datetime
        date_modified: datetime
        (fk) user_id: integer
        (fk) airfield_id: integer
    }
    class Timeslot{
        id: integer
        startTime: datetime
        maxAmount: datetime
        (fk) airfield_id: integer
    }
    class User{
        id: integer
        username: string
        password: string
        name: string
        role: string
        date_created: datetime
        date_modified: datetime
        email: string
        phone: string
    }
    class ReservedTimeslot{
        id
        (fk) timeslot_id: integer
        (fk) reservation_id: integer

    }
```
