# Nucleo

Le parti comuni delle suite di webapp (testata, sessioni, Resoconto, «Personalizza», «Come si usa», impostazioni, temi, caratteri).
Le suite le caricano da `https://prof-pedrelli.github.io/nucleo/v1/`: non ne tengono copie.

## Regole
- Le parti comuni si cambiano **solo qui**, mai nelle suite.
- Ciò che si carica su `main` arriva **subito in tutte le suite**: prima si prova in ognuna.
- Correzioni e aggiunte compatibili vanno in `v1/`; un cambiamento che può rompere qualcosa va in `v2/`.

## Identità di una suite
Ogni suite ha `shared/js/suite.js` (`LogicaLab.suite`: `nome`, `motto`, `chiave`, `chiaveFile`, `logo`, `esempio`), caricato prima di `settings.js`.
`chiave` separa i salvataggi delle suite e non va cambiata.

## Chi lo usa
Logica Lab e Labirinti. Circuiti non ancora. I test delle parti comuni stanno per ora in Logica Lab (`shared/js/*.test.js`),
che li esegue con questo repo clonato nella cartella accanto.
