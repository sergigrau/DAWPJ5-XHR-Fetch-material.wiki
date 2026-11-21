# M05 - Recuperar una imatge

## Objectiu

Recuperar una imatge des del servidor mitjançant XHR i mostrar-la a la pàgina.

## Fitxers

- `M05_indexRecuperaImatge.js`
- `M05_servidorRecuperaImatge.js`
- `M05_recuperaImatge.html`
- `M05_ajax.png`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `XMLHttpRequest`
- `resposta binària`
- `capçaleres HTTP`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M05_indexRecuperaImatge.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
