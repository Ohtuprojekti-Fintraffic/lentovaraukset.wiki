# Projektin rakenne

## Frontend

### FullCalendar

Kalenterin perustoiminta koostuu kalenterikomponentista, kalenterin toimintojen aktivoimista `handler`-funktioista sekä `query`/`mutation` -hookeista, joita handler-funktiot kutsuvat datan hakemiseksi tai viemiseksi palvelimelle.

Kalenterikomponentille annetaan varaukset tai vapaat varausikkunat listana, joka sisältää [Event Object](https://fullcalendar.io/docs/event-object)-dokumentaation mukaisia olioita. Ajat annetaan olioissa alku- ja loppuaikoina [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)-standardin mukaan.

`handler`-funktiot saavat kalenterikomponentilta muutoksia tai uusia varauksia tehdessä event-olioita. Olio käyttää FullCalendarin sisäistä tyyppiä, jossa on huomattava määrä ylimääräistä tietoa.

### React Router

### React Query

### CSS (Tailwind)

## Backend

### Express

## Tietokanta

### PostgreSQL