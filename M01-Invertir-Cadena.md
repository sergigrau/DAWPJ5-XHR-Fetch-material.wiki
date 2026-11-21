# M01 - Invertir una cadena

## Objectiu

Enviar una cadena al servidor i mostrar-la invertida al navegador.

## Fitxers

- `M01_indexInverirCadena.js`
- `M01_servidorInvertirCadena.js`
- `M01_invertirCadena.html`

## Funcionament

L’exemple separa la pàgina o el client del servidor quan cal. El client inicia la petició o l’operació asíncrona i actualitza la interfície amb el resultat. El servidor rep les dades, les processa i retorna una resposta HTTP quan l’exercici ho requereix.

## Conceptes clau

- `XMLHttpRequest`
- `servidor HTTP amb Node.js`
- `paràmetres de consulta`

## Execució

Per als exercicis amb servidor, executa el fitxer d’inici del mòdul amb Node.js:

```bash
node M01_indexInverirCadena.js
```

Obre després la pàgina HTML corresponent al navegador. Els exercicis M20 i M21 necessiten el proxy d’iTunes, que es pot iniciar amb `npm run start:itunes-proxy`.
