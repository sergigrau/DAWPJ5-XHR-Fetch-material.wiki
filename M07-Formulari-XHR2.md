# M07 - Tractament d’un formulari amb XHR2

## Objectiu

Enviar les dades d’un formulari al servidor amb FormData i mostrar la resposta rebuda.

## Fitxers

- `M07_indexServidorTractamentFormularis.js`
- `M07_servidorTractamentFormularis.js`
- `M07_formulariXHR2.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `XHR2`
- `FormData`
- `tractament de formularis`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M07_indexServidorTractamentFormularis.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
