# Projektin rakenne

## Frontend

### FullCalendar

Kalenterin perustoiminta koostuu kalenterikomponentista, kalenterin toimintojen aktivoimista `handler`-funktioista sekä `query`/`mutation` -hookeista, joita handler-funktiot kutsuvat datan hakemiseksi tai viemiseksi palvelimelle.

Kalenterikomponentille annetaan varaukset tai vapaat varausikkunat listana, joka sisältää [Event Object](https://fullcalendar.io/docs/event-object)-dokumentaation mukaisia olioita. Ajat annetaan olioissa alku- ja loppuaikoina [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)-standardin mukaan.

`handler`-funktiot saavat kalenterikomponentilta muutoksia tai uusia varauksia tehdessä event-olioita. Olio käyttää kuitenkin FullCalendarin [sisäistä tyyppiä](https://github.com/fullcalendar/fullcalendar/blob/main/packages/core/src/api/EventImpl.ts), joka sisältää pääosin saman tiedon kuin kalenterille alunperin annettu olio, mutta osa kentistä on nimetty uudelleen joista tärkeimpinä:
- start → startStr
- end → endStr

Handler-funktioissa on mahdollista avata esim. erillisiä modaaleja tai ponnahdusikkunoita ja näyttää tai kerätä näistä lisätietoja esim. palvelimelle lähetettävää kutsua varten. Funktioiden lopuksi kalenterin tila on päivitettävä kutsumalla käytetyn query-hookin refresh-funktiota, joka aiheuttaa kalenterin päivityksen.

Kalenterin eri tyyppisten eventtien ulkoasua ja käyttäytymistä on mahdollista hallita myös joukkona antamalla eventit kalenterille [Event Source Objectina](https://fullcalendar.io/docs/event-source-object). Näin voidaan eriyttää varauksien ja vapaiden aikaikkunoiden käyttäytyminen kalenterissa.

### React Query

Tiedon noutamiseen ja lähettämiseen palvelimelle käytetään [`useQuery`](https://react-query-v3.tanstack.com/reference/useQuery) ja [`useMutation`](https://react-query-v3.tanstack.com/reference/useMutation)

### React Router

### CSS (Tailwind)

## Backend

### Express

## Tietokanta

### PostgreSQL