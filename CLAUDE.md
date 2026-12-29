# PESOfinanzas — guía para Claude

## Para qué sirve
Sistema de finanzas interno (tablero) de PE$O. Muestra y organiza egresos, ingresos, bancos, RRHH, costos,
presupuesto, plan de cuentas, tipo de cambio, comprobantes de pago, tareas, calendario, archivos y boletas.
Incluye un widget para iPhone (app Scriptable) con un resumen.

## Para qué empresa
- Cliente: **PE$O** (fintech).
- Desarrollado por **NUMMEROS by CONTAX** (marca de sistemas de CONTAX).

## Cómo está armado (archivos principales)
- `index.html` — TODO el sistema en un solo archivo muy grande (~850 KB, HTML + CSS + JS). Usar `grep`/`sed`
  para buscar; no leerlo entero.
  - La versión está en la constante `APP_VERSION` (ej. `"V198"`); se sube en cada cambio.
  - `window.PESO_API_URL`: URL del Web App de Apps Script (el "servidor de datos").
  - `FIREBASE_CONFIG`: configuración web del proyecto Firebase `nummeros-peso`.
- `firestore.rules` — reglas de seguridad de Firestore (no se aplican solas, ver "Cómo se publica").
- `mudanza.html` — aviso "Nos mudamos" para quien entra por el enlace viejo de Apps Script.
- `widget/cargador.js` — lo que se pega en Scriptable del iPhone; descarga `widget/peso.js` del sitio.
- `widget/peso.js` — el widget; pide correo + clave del sistema y lee `config/widget` de Firestore.
- `marca/` — logos, íconos, fuentes, colores (`nummeros-tokens.css`, `nummeros-marca.js`) y fotos "clásicos".
- `CNAME` — dominio propio.

## Dónde se guardan los datos
- **Google Sheets vía Apps Script** (código NO está en este repo): el sistema llama funciones del servidor
  (`getData`, `getDataParte`, etc.) enviando un PIN. Hojas: Egresos, Ingresos, RRHH, Inversiones, Préstamos,
  Devoluciones, etc. La IA (Gemini), Slack y Google Drive (comprobantes) también se manejan desde Apps Script.
- **Firebase Firestore** (proyecto `nummeros-peso`), colecciones:
  `config/h_bitgo*` (V247: extracto BitGo por partes; `config/bitgoFB` = migrado y columnas; la hoja «Extracto BitGo»
  quedó de respaldo y ya NO se escribe; se importa y se clasifica en Bancos → BitGo, solo administradores),
  `egresos` (V216: un documento por gasto, antes hoja HistorialEgresos; `config/egresosFB` = migrado; la hoja
  quedó de respaldo y ya NO se escribe; caché en localStorage `nm_eg_cache_v1`, solo baja lo cambiado por `_act`),
  `usuarios` (correo = ID, con clave y rol), `sesiones`, `claves` (formato antiguo), `config/*`
  (apps = PIN del servidor, widget, presupuesto, plan de cuentas, tipo de cambio, históricos `config/h_*`…),
  `tareas`, `asignacionManual`, `config/distribuir` (V263: pagos de BitGo y Mercury repartidos en varios meses).
- Ingreso: Firebase anónimo + correo y clave validados por las reglas.

## Cómo se publica
- GitHub Pages desde la rama `main`, con dominio **nummeros.peso.contaxbolivia.com** (archivo `CNAME`).
- Pasos aparte, manuales:
  1. Si cambia `firestore.rules`, hay que pegarlo en la consola de Firebase (Firestore → Reglas → Publicar).
  2. Si cambia algo del servidor, se actualiza el proyecto de Apps Script y se publica una nueva
     implementación del Web App (si cambia la URL, actualizar `PESO_API_URL`).
- Convención de commits: `VNNN: descripción en español` (ej. `V198: ...`), igual a `APP_VERSION`.

## Cuidados importantes
- El repositorio es **PÚBLICO**: nunca subir claves, PIN, tokens de Slack, llaves de IA, IDs de hojas ni
  datos reales de la empresa (nombres, montos, sueldos).
- La configuración web de Firebase (apiKey) es pública por diseño; la seguridad depende de `firestore.rules`.
- Las claves de usuario se guardan como texto en `usuarios`; el administrador puede verlas.
- El historial de git contiene datos reales antiguos de egresos (commits de julio 2026, `index_1.html`).
- Al cambiar `index.html`, subir `APP_VERSION` y mantener el respaldo a `getData` si el servidor es antiguo.
- No borrar `mudanza.html` ni `widget/` (los usan enlaces y iPhones ya configurados).

## V314 · Estética del Portal / Panel (16/12/2026)
- Bloque CSS «V314» al final del `<style>` de `index.html`: botones píldora (los normales en verde claro #DAF1DE con borde #8EB69B; `primary` en Akshar; `ghost` sigue transparente), listas desplegables con foco verde y lista abierta con la paleta (`appearance: base-select`), pestañas `.seg` como riel verde claro, menú lateral con el ícono en una perilla redonda, recuadros `.kpi` con línea de color arriba, fila resaltada al pasar el mouse y ventanas (`.overlay`) con fondo verde desenfocado y entrada suave.
- `#temaBtn` ahora es un interruptor (`role="switch"`, perilla con el ícono). El clic sigue igual: automático → claro → oscuro.
- `nmAviso(texto, tipo)`: avisos en la esquina (✓ verde, ! rojo si empieza con «No se…», «Error», «Falta»…), barrita de tiempo, se pausan con el mouse y ✕. Reemplaza a `window.alert`; `confirm()` no cambió.
- `emptyState()`: un clásico de `marca/clasicos/` en un círculo, «Aquí todavía no hay nada» o, si habla de filtros, «No encontramos coincidencias» + «Prueba con otro filtro o búsqueda».
- El logo de la franja de arriba del menú es siempre el verde (la franja es clara también en modo oscuro).
- Prueba local sin entrar: vista previa «peso» (puerto 8770) y, en la consola, `aplicarDatos({egresos:[…]})` + ocultar `#loginOverlay` + `render()`.

## V315 · Empresas, Lead Bank y presupuesto (16/12/2026)
- Empresa de cada gasto: si el campo `empresa` está vacío, `empAuto(tipo)` la decide: CIDRE → SRL · «Lead Bank» → PESO Corporation (Caimán) · todo lo demás → LLC (`o._empAuto=true`). La puesta a mano (campo «Empresa» de Registrar gasto; `EMP_TXT`) gana siempre.
- Bancos → «Lead Bank (Peso Corp)»: gastos con Pagado desde = «Lead Bank - Peso Corporation» (cuenta de la empresa, no de un socio).
- Lazo: 40 gastos con empresa puesta según las facturas (Cayman → Caimán, LLC/Delaware/EIN → LLC; regla `empLazo`: 420 USD → Caimán, 100 USD → LLC, para los cobros nuevos). H00170 (factura 26395, poder apostillado de la LLC para constituir la SRL) y H00202 (27559, apostillas y envío de Operating Agreement y Confirmation Letter) → LLC, confirmado por Jhonny. Sin decidir: H00258 (31672, Certificate of Good Standing).
- Presupuesto ▸ Armar: «Duplicar el presupuesto de…» copia un presupuesto guardado a `ajustes` del mes (con `ajMeta` = grupo y cuenta principal); «↻ Todo automático» los borra.

## V321 · Pagos del mes (16/12/2026)
- Cuentas por Pagar ▸ «Pagos del mes» (pestaña por defecto): lista fija en `config/pagosFijos` {items, meses:{"AAAA-MM":{id:{monto,mon,fecha,por}}}}; si no existe se usa `PF_BASE` (alquiler, expensas, AXS, CRE, limpieza, materiales, BISA 1 y 2, Tesabiz, Manteca, agencia; bonos el 15 y sueldos el último día hábil, montos desde RRHH).
- Un pago cuenta como pagado si se marcó a mano («✓ Pagado») o si en Egresos hay un gasto con fecha de pago en ese mes cuyo proveedor/concepto coincide con «Palabras» (`re`, expresión regular). Los que comparten palabras (BISA) no usan el mismo gasto y se elige el de monto más cercano.
- QR en `config/pagosQR` {fijo:{id:[jpg base64]}, mes:{"AAAA-MM":{id:[…]}}}, comprimidos a 560 px; los «del mes» se borran al marcar pagado. Límite ~950 KB por documento.
- «+ Gasto» abre Registrar gasto copiando el último gasto igual (mismas cuentas) con fecha de hoy y el monto pagado.

## V332–V333 · Carga rápida (29/12/2026)
- `nmDocsGrandes(ids)` / `NMDG`: los documentos grandes `config/h_*` se leen por REST y se guardan en IndexedDB `nm_cache`. En cada carga se compara el `updateTime` del servidor: solo se baja la parte que cambió. Si falla, usa `cfgGet` (librería). `cerrarSesion()` borra la copia.
- Resumen del widget y del chat (`nmWidgetPublicar` → `nmWidgetPasos`): espera a que se cierre la pantalla de ingreso, junta pedidos seguidos y calcula por pasos. Mientras `STATE._pnlMemo` existe, `pnlRows()` y `egresosUnificados()` reutilizan resultados (los cálculos reales son `pnlRowsCalc` y `egresosUnificadosCalc`). No modificar las filas que devuelven.
