# M21 - Fetch amb async i await

## Objectiu

Utilitzar Fetch amb async i await per obtenir i validar una resposta del servidor.

## Fitxers

- `M21_fetch_asincrones.js`
- `M21_fetch_asincrones.html`
- `itunes-proxy.js`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `Fetch API`
- `async i await`
- `proxy HTTP`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M21_fetch_asincrones.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
