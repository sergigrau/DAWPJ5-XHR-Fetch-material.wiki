# M03 - Operacions aritmètiques

## Objectiu

Executar una operació aritmètica al servidor a partir de les dades introduïdes al formulari.

## Fitxers

- `M03_indexOperacions.js`
- `M03_servidorOperacions.js`
- `M03_operacions.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `XMLHttpRequest`
- `mètodes HTTP`
- `operacions aritmètiques`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M03_indexOperacions.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
