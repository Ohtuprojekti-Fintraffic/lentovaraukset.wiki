# Frontend

## FullCalendar

Kalenterin perustoiminta koostuu kalenterikomponentista, kalenterin toimintojen aktivoimista `handler`-funktioista sekä `query`/`mutation` -hookeista, joita handler-funktiot kutsuvat datan hakemiseksi tai viemiseksi palvelimelle.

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
  // -> mutation
  // -> refetch query & refresh calendar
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

Handler-funktioissa on mahdollista avata esim. erillisiä modaaleja tai ponnahdusikkunoita ja näyttää tai kerätä näistä lisätietoja esim. palvelimelle lähetettävää kutsua varten. Funktioiden lopuksi kalenterin tila on päivitettävä kutsumalla käytetyn query-hookin refresh-funktiota, joka aiheuttaa kalenterin päivityksen.

> Kalenteri lukee itse event-listat omaan muistiinsa omassa muodossaan, joten React Queryn `queryClient.invalidateQueries` ei toivotusti aiheuta kalenterin päivittymistä jolloin refresh-funktiota on kutsuttava manuaalisesti.

Kalenterin eri tyyppisten eventtien ulkoasua ja käyttäytymistä on mahdollista hallita myös joukkona antamalla eventit kalenterille [Event Source Objectina](https://fullcalendar.io/docs/event-source-object). Näin voidaan eriyttää varauksien ja vapaiden aikaikkunoiden käyttäytyminen kalenterissa.

## React Query

Tiedon noutamiseen ja lähettämiseen palvelimelle käytetään [`useQuery`](https://react-query-v3.tanstack.com/reference/useQuery) ja [`useMutation`](https://react-query-v3.tanstack.com/reference/useMutation) -hookeja. Hookit antavat komponentteihin käytettäväksi useita kyselyn tilaa kuvaavia muuttujia, joita voidaan käyttää hyödyksi käyttöliittymän komponenttien kuten errorien ja latauskuvakkeiden näyttämiseen. Queryt pyrkivät automaattisesti pitämään tiedon ajan tasalla komponenttien uudelleenrenderöityessä ja esim. ikkunoiden kohdistuksen vaihtuessa.

### useQuery

```TSX
const {
  data: renamedData, isLoading, isError, isSuccess, refetch
} = useQuery<QueryFuncParamType, ErrorType, DataType>(
 QueryKeys.exampleKey, queryFunction, {/*options e.g. onSuccess*/}
)
```

`useQuery`-hookit liittävät haetun datan sille annettuihin `QueryKey`-avaimiin eikä siten hae dataa toista kertaa uudestaan ellei sitä ole merkitty vanhentuneeksi. Avaimet ovat merkkijonoja ja ne sijoitetaan keskitetysti [QueryKeys](https://github.com/Ohtuprojekti-Fintraffic/lentovaraukset/blob/main/frontend/src/queries/queryKeys.ts)-enumiin. Avaimiksi annetaan myös hookin kutsumassa queryFunction:ssa tarvittavat muuttujariippuvuudet. 

Hookille annetaan avaimen lisäksi `queryFunction`, joka tekee palvelimelle kutsuja ja hakee tietoa sille annettujen avainten perusteella. Funktio voi myös esimerkiksi muuttaa dataa rajapinnan käyttämästä tyypistä käyttöliittymän käyttämään tyyppiin kuten esim. `event`:ien tapauksessa. Funktiot sijoitetaan [queries](https://github.com/Ohtuprojekti-Fintraffic/lentovaraukset/tree/main/frontend/src/queries)-kansioon omiin tiedostoihinsa queryiden käsittelemän tietorakenteen mukaan.

### useMutation

```TSX
const exampleMutation =
  useMutation<DataType, ErrorType, MutationFuncParamType>(
    mutationFunction, {/*options e.g. onSuccess*/})
  )

return(
  <div>
    <button onClick={
      () => exampleMutation.mutateAsync(params)
    }></button>
  </div>
)
```

`useMutation`-hook tarvitsee samaan tapaan `mutationFunctionin`, joka tekee palvelimelle kutsuja ja puolestaan vie tai muuttaa palvelimella olevaa dataa. Mutaatio suoritetaan kutsumalla useMutation-hookin antaman mutation-olion `.mutate()`-funktiota antamalla sille muuttujina tarvittavat tiedot. Mutation-funktiot voidaan sijoittaa samoihin tiedostoihin queryiden kanssa.

## React Router

## CSS (Tailwind)

[Tailwind CSS](https://tailwindcomponents.com/cheatsheet/) -luokat sijoitetaan komponenttien html-elementtien `className`-muuttujaan.

> Elementteihin on myös mahdollista tehdä omia tyylejä `style`-muuttujaan, mutta pyritään käyttämään tyyleihin vain yhtä järjestelmää