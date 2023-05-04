# Repositoriokäytännöt

## Branching

Kehityksessä käytetään feature-branchejä, jotkä mergetään main:iin. Main deployataan automaattisesti staging-palvelimelle

## Pull Requestit

- Draft-PR luodaan heti ensimmäisen muutoksen jälkeen
- PR:n mergeämiseen vaaditaan vähintään yksi hyväksytty code review
- Mergeämiseen vaaditaan myös läpi menevät testit ja lint
- PR-templaten mukaan PR:ään kirjataan
  - Tehdyt muutokset
    - Muutokset frontendiin
    - Muutokset backendiin
   - Sovelluksen odotettu toiminta 
