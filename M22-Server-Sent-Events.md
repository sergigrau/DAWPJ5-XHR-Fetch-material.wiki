# M22 - Server-Sent Events

## Objectiu

Rebre al navegador esdeveniments enviats pel servidor mitjançant una connexió SSE persistent.

## Fitxers

- `M22_servidorSEE.js`
- `M22_SSE.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `Server-Sent Events`
- `EventSource`
- `connexió persistent`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M22_servidorSEE.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
