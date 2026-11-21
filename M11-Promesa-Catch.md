# M11 - Gestió d’errors amb catch

## Objectiu

Mostrar com gestionar l’èxit i el rebuig d’una promesa amb un controlador d’errors.

## Fitxers

- `M11_promesa_catch.js`
- `M11_promises_catch.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `Promise`
- `reject`
- `catch`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M11_promesa_catch.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
