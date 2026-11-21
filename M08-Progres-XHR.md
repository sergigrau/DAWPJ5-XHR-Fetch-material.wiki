# M08 - Progrés d’una transferència amb XHR

## Objectiu

Enviar dades d’un formulari i informar del progrés de la transferència.

## Fitxers

- `M08_indexServidorProgres.js`
- `M08_servidorProgres.js`
- `M08_formulariProgresXHR.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `XMLHttpRequest`
- `FormData`
- `esdeveniment de progrés`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M08_indexServidorProgres.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
