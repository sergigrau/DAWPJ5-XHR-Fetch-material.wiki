# M16 - Encadenament amb async i await

## Objectiu

Executar operacions asíncrones consecutives amb async i await i reutilitzar-ne els resultats.

## Fitxers

- `M16_asincrones_encadenament.js`
- `M16_asincrones_encadenament.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `async`
- `await`
- `seqüència d’operacions`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M16_asincrones_encadenament.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
