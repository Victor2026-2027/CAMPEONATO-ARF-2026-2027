# Campeonato ARF San Clemente 2026-2027

App web (PWA) de un solo archivo, `index.html`, con tablas, fixture, sanciones y canchas.
La persona que la administra no programa: respóndele en español, breve y sin tecnicismos.
Normalmente envía una **foto de resultados escritos a mano** y espera que hagas el resto.

El repositorio es público: no subas las fotos ni datos personales (RUT, teléfonos, direcciones).

## Cargar resultados desde una foto

1. Trabaja sobre la última versión de `main`, en una rama nueva.
2. Lee la foto y ubica la fecha y los partidos en el fixture (`FX`).
3. **Antes de modificar nada**, muestra una tabla por serie con lo leído (local, goles, visita).
   Marca con ⚠️ lo dudoso (1/7, 0/6, 3/8, 4/9, tachados) y lo que falte. Nunca inventes ni completes un marcador.
4. Espera la confirmación o las correcciones.
5. Agrega los partidos a `D.m`. Si uno ya existe con otro marcador, pregunta antes de reemplazarlo.
6. Ejecuta el recálculo de más abajo. Si avisa de un error, corrígelo antes de seguir.
7. Abre la app en tamaño celular (390 px) y revisa Series, General, Fixture y Sanciones.
8. Haz commit (por ejemplo "Actualiza resultados hasta la Fecha 14"), sube la rama y resume los cambios:
   partidos cargados, líderes por serie y lo que quedó pendiente.
9. **No subas ni fusiones a `main` sin que la persona lo apruebe.** `main` es la versión que se publica.

## Datos

Todo está en la línea de `index.html` que empieza con `let D=` (JSON en una sola línea). Edítala con un
script, no a mano. No toques las imágenes base64.

| Campo | Contenido |
|---|---|
| `D.m` | Partidos: `[fecha, serie, local, goles local, goles visita, visita]`. **La visita va al final.** |
| `D.x` | Sanciones: `[fecha, serie, club, nombre, nota, sanción, estado]` |
| `D.e` | Goles y tarjetas: `[fecha, serie, club, jugador, tipo]`. Hoy está vacío |
| `D.f`, `D.s`, `D.g` | Última fecha, tablas por serie y tabla general. **Se calculan, no se escriben a mano** |

`FX` tiene las 22 fechas del fixture: `[día, [[local, visita], ...]]`.
En `D.e`, el tipo debe ser exactamente `Gol`, `Amarilla`, `Doble amarilla` o `Roja directa`.

### Nombres exactos

- Series: `Segunda`, `Primera`, `Senior de 50`, `Senior de 45`, `Crack`, `Infantiles`, `Honor`.
- Clubes: `Union Norte`, `Estrella Roja`, `El Colorado`, `San Diego N`, `Q. D. Agua`, `Esmeralda U`,
  `Los Montes`, `El Alba`, `San Jorge N`, `Los Nogales`, `N Horizonte`, `Las Lomas`.

Son claves del código: un nombre distinto, incluso con tilde (`Unión Norte`), deja el partido fuera de las tablas.

### Reglas

- Victoria 3 puntos, empate 1. Orden: puntos, diferencia de goles, goles a favor.
- La tabla General suma todas las series **menos Infantiles**.
- Hay muchos 3-0, que podrían ser por no presentación. Cárgalos solo si la foto lo indica.
- Partidos sin registro: en Senior de 50 nunca hay partido entre El Colorado, El Alba, Las Lomas y Esmeralda U.
  En Infantiles también faltan cruces. Si falta uno en la foto, pregunta; no pongas 0-0.

## Sanciones

- La sanción empieza en la fecha siguiente a la registrada. Una fecha cuenta como cumplida cuando es menor o
  igual a `D.f`, es decir, cuando sus resultados están cargados.
- El código interpreta el texto, así que respeta estos formatos:
  - `2 fechas o $10.000`: puede pagar para volver antes.
  - `2 fechas y $10.000`: cumple y además paga.
  - `7 fechas o $20.000 (3 fechas obligatorias)`: puede pagar después de las obligatorias.
- Estado: `Vigente`, `En evaluación`, o `Pagada`, `Levantada` o `Anulada` para cerrarla.
  No hace falta cambiar `Vigente` cuando se cumple: la app lo calcula.
- Deja la serie en `""`, como en las actuales. Si una sola la trae, aparecen los filtros por serie.
- **Si se suspende una fecha**, corre los días en `FX` desde esa fecha y actualiza la nota del Fixture.
  Así el regreso de los sancionados muestra el día correcto. Confirma antes los días nuevos.

## Recálculo y verificación

Guarda este script fuera del repositorio y ejecútalo desde la raíz con `node <ruta>/recalcular.js`.
Sin opciones solo verifica; con `--guardar` actualiza `D.f`, `D.s` y `D.g`, siempre que no haya errores.

```js
const fs = require('fs'), A = 'index.html', L = fs.readFileSync(A, 'utf8').split('\n');
const n = L.findIndex(l => l.startsWith('let D=')), fin = L[n].lastIndexOf('}') + 1;
const D = JSON.parse(L[n].slice(6, fin)), S = Object.keys(D.s), clubes = D.g.map(r => r[0]);
const FX = JSON.parse(L.find(l => l.startsWith('const FX=')).slice(9).replace(/;\s*$/, ''));
const err = [], vistos = new Set(), cero = () => [0, 0, 0, 0, 0, 0], T = {};
S.forEach(s => { T[s] = {}; clubes.forEach(c => T[s][c] = cero()); });
D.m.forEach(r => {
  const [f, s, l, a, b, v] = r, k = [f, s, l, v].join('|');
  if (!T[s] || !T[s][l] || !T[s][v]) return err.push('Serie o club desconocido: ' + r);
  if (![a, b].every(x => Number.isInteger(x) && x >= 0)) return err.push('Marcador inválido: ' + r);
  if (!FX[f - 1] || !FX[f - 1][1].some(p => p[0] == l && p[1] == v)) err.push('No coincide con el fixture: ' + r);
  if (vistos.has(k)) err.push('Repetido: ' + r);
  vistos.add(k);
  [[l, a, b], [v, b, a]].forEach(([c, x, y]) => {
    const o = T[s][c]; o[0]++; o[x > y ? 1 : x == y ? 2 : 3]++; o[4] += x; o[5] += y;
  });
});
D.x.forEach(r => { if (!clubes.includes(r[2])) err.push('Club desconocido en sanción: ' + r); });
const fila = (c, o) => [c, ...o, o[4] - o[5], o[1] * 3 + o[2]];
const orden = t => t.sort((p, q) => q[8] - p[8] || q[7] - p[7] || q[5] - p[5]);
const f = Math.max(...D.m.map(r => r[0])), s = {};
// En empate total se mantiene el orden que ya tenía la tabla
S.forEach(x => s[x] = orden(D.s[x].map(r => fila(r[0], T[x][r[0]]))));
const g = orden(clubes.map(c => fila(c, S.filter(x => x != 'Infantiles')
  .reduce((o, x) => o.map((y, i) => y + T[x][c][i]), cero()))));
for (let i = 1; i <= f; i++) S.filter(x => x != 'Infantiles').forEach(x => FX[i - 1][1].forEach(([l, v]) => {
  if (!vistos.has([i, x, l, v].join('|'))) console.log(`Sin resultado: F${i} ${x}, ${l} - ${v}`);
}));
const igual = JSON.stringify([f, s, g]) == JSON.stringify([D.f, D.s, D.g]);
console.log(`${D.m.length} partidos hasta la F${f}. Tablas ${igual ? 'al día' : 'desactualizadas'}.`);
if (err.length) { console.error('ERRORES:\n' + err.join('\n')); process.exit(1); }
if (process.argv.includes('--guardar') && !igual) {
  Object.assign(D, { f, s, g });
  L[n] = 'let D=' + JSON.stringify(D) + L[n].slice(fin);
  fs.writeFileSync(A, L.join('\n')); console.log('Guardado.');
}
```
