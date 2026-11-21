# M06 - Recuperar una imatge com a Blob

## Objectiu

Obtenir una imatge com a Blob, crear una URL d’objecte i mostrar-la al navegador.

## Fitxers

- `M06_indexRecuperaImatgeBlob.js`
- `M06_servidorRecuperaImatgeBlob.js`
- `M06_recuperaImatgeBlob.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `XMLHttpRequest`
- `Blob`
- `URL.createObjectURL`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M06_indexRecuperaImatgeBlob.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
