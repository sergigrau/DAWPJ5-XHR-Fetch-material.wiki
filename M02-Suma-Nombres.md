# M02 - Suma de nombres

## Objectiu

Enviar dos nombres al servidor i mostrar-ne la suma.

## Fitxers

- `M02_indexSumaNombres.js`
- `M02_servidorSumaNombres.js`
- `M02_sumaNombres.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `XMLHttpRequest`
- `conversió de valors numèrics`
- `resposta del servidor`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M02_indexSumaNombres.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
