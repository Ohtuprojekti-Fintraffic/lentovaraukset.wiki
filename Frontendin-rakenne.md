# Frontend

## FullCalendar

Kalenterin perustoiminta koostuu kalenterikomponentista ja kalenterin toimintojen aktivoimista `handler`-funktioista.

```TSX
let events = [
  {
    id: 1,
    title: 'Varaaja',
    start: '2023-2-30T14:30:00',
    end: '2023-2-30T14:45:00',
    editable: true,
  }
]
```

Kalenterikomponentille annetaan varaukset tai vapaat varausikkunat listana, joka sisältää [Event Object](https://fullcalendar.io/docs/event-object)-dokumentaation mukaisia olioita. Ajat annetaan olioissa alku- ja loppuaikoina [ISO 8601](https://www.iso.org/iso-8601-date-and-time-format.html)-standardin mukaan.

```TSX
const handleEventClick = (clickEvent: EventClickArg) => {
  // e.g. Open event info modal
  // -> modify event
  // -> refetch events & refresh calendar
} 

return(
  <div>
    <FullCalendar
      ...
      eventClick={handleEventClick}
    />
  </div>
)
```

`handler`-funktiot saavat kalenterikomponentilta muutoksia tai uusia varauksia tehdessä event-olioita. Olio käyttää kuitenkin FullCalendarin [sisäistä tyyppiä](https://github.com/fullcalendar/fullcalendar/blob/main/packages/core/src/api/EventImpl.ts), joka sisältää pääosin saman tiedon kuin kalenterille alunperin annettu olio, mutta osa kentistä on nimetty uudelleen joista tärkeimpinä:
- start → startStr
- end → endStr

Handler-funktioissa on mahdollista avata esim. erillisiä modaaleja tai ponnahdusikkunoita ja näyttää tai kerätä näistä lisätietoja esim. palvelimelle lähetettävää kutsua varten.

Kalenterin eri tyyppisten eventtien ulkoasua ja käyttäytymistä on mahdollista hallita myös joukkona antamalla eventit kalenterille [Event Source Objectina](https://fullcalendar.io/docs/event-source-object). Näin voidaan eriyttää varauksien ja vapaiden aikaikkunoiden käyttäytyminen kalenterissa.

## React Query

Tiedon noutamiseen ja lähettämiseen palvelimelle käytetään muutamissa paikoissa [`useQuery`](https://react-query-v3.tanstack.com/reference/useQuery) ja [`useMutation`](https://react-query-v3.tanstack.com/reference/useMutation) -hookeja. Hookit antavat komponentteihin käytettäväksi useita kyselyn tilaa kuvaavia muuttujia, joita voidaan käyttää hyödyksi käyttöliittymän komponenttien kuten errorien ja latauskuvakkeiden näyttämiseen. Queryt pyrkivät automaattisesti pitämään tiedon ajan tasalla komponenttien uudelleenrenderöityessä ja esim. ikkunoiden kohdistuksen vaihtuessa.

## CSS (Tailwind)

[Tailwind CSS](https://tailwindcomponents.com/cheatsheet/) -luokat sijoitetaan komponenttien html-elementtien `className`-muuttujaan.

> Elementteihin on myös mahdollista tehdä omia tyylejä `style`-muuttujaan, mutta pyritään käyttämään tyyleihin vain yhtä järjestelmää