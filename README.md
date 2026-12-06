# Web de Autoescuela Trofeo (propuesta de ImpactWere)

Web de una autoescuela de Marchamalo con **todas las tarifas**, una **calculadora del carnet**, el **asistente de WhatsApp
funcionando dentro de la página** y el **panel de la oficina** en `panel/`. Todo funciona sin servidor: el bot real se
empaqueta para el navegador y guarda los datos en `localStorage`, así que lo que se hace en el chat aparece en el panel y
lo que la oficina contesta desde el panel llega al chat (mismo patrón que `ofz-gym` y `dental-web`).

## Qué hay
| Ruta | Qué es |
|---|---|
| `index.html`, `css/sitio.css`, `js/sitio.js` | La página. Tarifas, bonos, calculadora, horarios, flota, permisos profesionales y preguntas salen de `js/datos-autoescuela.js` |
| `js/chat.js`, `css/chat.css` | El chat de WhatsApp (visitante o «Probar como alumna»: Sara, con prácticas y examen de ejemplo) |
| `panel/` | El panel de la oficina, generado a partir de `Bot/public/index.html` con los colores de Trofeo y la entrada «¿Quién entra?» |
| `js/bot.js`, `js/datos-autoescuela.js` | **Generados** por `npm run construir` desde `../../Bot` (no se editan a mano) |
| `fuente/` | `construir.mjs` (empaquetado con esbuild), `entrada.js` (rutas `/api/...` en el navegador), adaptadores de `fs`, `crypto`… y `prueba-navegador.mjs` |
| `assets/` | Icono (trofeo), fuentes Barlow y fotos provisionales de Wikimedia Commons (créditos en el pie) |

## Comandos
```bash
npm run construir   # si cambia el bot o su ficha (Bot/negocio.json): rehace js/bot.js, js/datos-autoescuela.js y panel/
npm run probar      # Chrome sin ventana: tarifas, calculadora, matrícula por chat, reserva como alumna, panel, consola sin errores
npm run ver         # servidor local en http://localhost:8080
```

## Antes de enseñarla o publicarla
- **Datos por confirmar** con la autoescuela (lista en `Bot/negocio.json` → `_porConfirmar`): precios, teléfono, Bizum,
  horario de oficina y del aula, profesores y vehículos. En la web los precios se marcan como orientativos.
- **Fotos**: son provisionales (stock con licencia); sustituir por fotos de la autoescuela, sus coches y su aula.
- Publicar = repositorio público en la organización `impactwere` con GitHub Pages (como `ofz-gym`). **No está publicado.**
