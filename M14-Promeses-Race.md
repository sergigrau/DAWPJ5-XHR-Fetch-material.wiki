# M14 - Carrera de promeses

## Objectiu

Obtenir el resultat de la promesa que es resol primer amb Promise.race.

## Fitxers

- `M14_promeses_race.js`
- `M14_promises_race.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `Promise.race`
- `temporitzadors`
- `resolució asíncrona`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M14_promeses_race.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
