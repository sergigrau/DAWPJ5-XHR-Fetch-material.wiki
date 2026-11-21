# M10 - Promesa bàsica

## Objectiu

Crear una promesa, resoldre-la després d’una operació asíncrona i consumir-ne el resultat.

## Fitxers

- `M10_promesa_basic.js`
- `M10_promises.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `Promise`
- `resolve`
- `then`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M10_promesa_basic.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
