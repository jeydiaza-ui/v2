# Cambios

## v5.3.2 — 2026-12-23

- **Impresión de puesta a tierra con reglas fijas:** hoja 1 encabezado y descripción; hoja 2 todas las tablas completas; dictamen técnico solo en su hoja; fotos de prueba y adicionales agrupadas en una hoja o repartidas equilibradamente en dos.
- Los cuadros de tierra ya no se parten entre hojas.
- Etiqueta de versión visible actualizada a 5.3.2.
- Caché `transformadores-pwa-v5.3.2-2026-12-23`.

## v5.3.1 — 2026-12-21

- **Corrección:** faltaba el botón **Tierra** en la selección de pruebas del modo manual; por eso Puesta a tierra solo aparecía en el asistente automático. Ya está disponible en manual, en celular y escritorio.
- El service worker ahora fuerza la navegación sin caché HTTP y el registro comprueba actualizaciones con `updateViaCache: "none"`, para que las versiones nuevas se vean con mayor prontitud.
- Caché `transformadores-pwa-v5.3.1-2026-12-21` y versión visible 5.3.1.

## v5.3.0 — 2026-12-21

- **Nueva prueba: Sistema de puesta a tierras** (método de caída de potencial al 62 %, tres picas E/P/C), seleccionable en modo manual y automático.
- Configuración física: malla, una sola pica o varias picas (triángulo/cuadrado).
- Tipo de instalación: subestación AT/EAT, subestación MT, residencial unifamiliar, residencial multifamiliar, comercial/industrial, antenas/torres, protección contra rayos, equipos electrónicos/sensibles, estructuras/torrecillas u otro valor de diseño.
- **Tabla de referencia no editable** de resistencia de puesta a tierra: RETIE 2024 Tabla 3.12.3.a, con 1 Ω para subestación AT/EAT, 10 Ω para subestación MT, 20 Ω para estructuras con cable de guarda, 25 Ω para punto neutro de acometida BT, 10 Ω para rayos y equipos sensibles; antenas con ANSI/TIA-222-G (10 Ω). El criterio se asigna automáticamente; solo “Otro” permite valor de diseño.
- Observación por defecto según la configuración; incluye observación editable y **dictamen técnico largo**.
- Fotos adicionales anexas a las observaciones, aparte de las fotos de la prueba; se guardan en el informe y en el JSON.
- El asistente automático pide tres lecturas de R y permite configurar tipo de sistema, tipo de instalación, distancia y profundidad.
- **Informe:** la sección de puesta a tierra incluye el esquema, la tabla de referencia y el dictamen; una sola prueba conserva el encabezado completo en la primera hoja y las pruebas múltiples mantienen el encabezado con logo, informe y cliente en las hojas siguientes.
- **Impresión Nuvia:** se aplicó la paginación compacta de pruebas (TTR, aislamiento, devanados, aceite y fotos) para dejar el informe de 8 páginas; los ajustes de una sección no afectan a las demás.
- Caché `transformadores-pwa-v5.3.0-2026-12-21` y versión visible 5.3.0.

## v5.2.4 — 2026-12-16

- **Correo de la empresa en Datos de la empresa:** se agregó el campo “Correo para el pie de página”.
- El pie de todas las hojas usa ese correo. Si queda vacío, no imprime ningún correo; ya no sale `diazaingenieria@gmail.com` fijo.
- Al actualizar, si la empresa guardada es DIAZA y no tenía correo, se completa con `diazaingenieria@gmail.com`; para otra empresa queda vacío para que pongas el suyo.
- Caché `transformadores-pwa-v5.2.4-2026-12-16` y versión visible 5.2.4.

## v5.2.3 — 2026-11-07

- **Una sección por hoja:** hoja 1 índice/cliente/equipo; hoja 2 TTR con sus fotos; hoja 3 Devanados con sus fotos; hoja 4 AFQ/PCB; fotos adicionales solas al final.
- **Devanados completo:** si cabe, queda completo en su hoja; si hay más posiciones y no cabe, puede ocupar dos o más hojas de la misma sección.
- **Fotos de 6 reducidas** para que quepan completas en la hoja de Devanados.
- Caché `transformadores-pwa-v5.2.3-2026-11-07` y versión visible 5.2.3.

## v5.2.2 — 2026-11-06

- **La prueba de Resistencia de devanados no se parte entre hojas:** si no cabe completa en el espacio que queda, baja entera a la hoja siguiente (tablas AT y BT, fotos y descripción juntas). Se aplica siempre, no solo a un informe concreto.
- Caché `transformadores-pwa-v5.2.2-2026-11-06` y versión visible 5.2.2.

## v5.2.1 — 2026-11-06

- **Las tablas de las pruebas ya no saltan completas a la hoja siguiente:** usan el espacio disponible y continúan en la hoja siguiente, repitiendo el encabezado de columnas. Las filas no se cortan y las fotos siguen agrupadas sin partirse.
- Caché `transformadores-pwa-v5.2.1-2026-11-06` y versión visible 5.2.1.

## v5.2.0 — 2026-11-06

- **Encabezado y pie en el PDF:** logo en todas las hojas; desde la segunda, número de informe y cliente; pie con `diazaingenieria@gmail.com` y “Página X de Y”. En el diálogo de impresión hay que desactivar “Encabezados y pies de página”.
- **Fotos ordenadas:** 2 centradas, 3 en una fila, 4 en dos filas, 5 en 3+2 y 6 en 3+3. El grupo no se parte entre hojas.
- **Datos de AFQ/PCB más compactos:** la tabla de datos de la muestra usa dos pares dato/valor por fila.
- **Fotos adicionales al final:** en manual y automático, con descripción, guardadas en el informe y en el JSON.
- Los informes ya guardados siguen abriendo igual; las fotos adicionales son opcionales.
- Caché `transformadores-pwa-v5.2.0-2026-11-06` y versión visible 5.2.0.

## v5.1.7 — 2026-11-05

- **Trabajo nuevo carga el último cliente:** al confirmar Trabajo nuevo, el formulario aparece con los datos del último cliente usado y el selector lo muestra; también queda disponible para cambiarlo.
- **“Nuevo cliente” limpia los datos** del cliente anterior para empezar de cero.
- Caché `transformadores-pwa-v5.1.7-2026-11-05` y versión visible 5.1.7.

## v5.1.6 — 2026-11-05

- **Cliente guardado de inmediato:** al escribir el cliente se guarda solo, aunque no guardes el informe; al dar **Trabajo nuevo** el cliente sigue disponible en el selector.
- **Foto de la placa en la misma hoja del índice:** la foto se acomoda junto a los diagramas del índice horario, sin saltar a la hoja siguiente.
- Caché `transformadores-pwa-v5.1.6-2026-11-05` y versión visible 5.1.6.

## v5.1.5 — 2026-11-04

- **Color en los resultados de AFQ y PCB dentro del informe:** la columna de resultados se imprime en amarillo y las referencias quedan sin color, con la leyenda “Resultados en amarillo · referencias fijas”.
- Caché `transformadores-pwa-v5.1.5-2026-11-04` y versión visible 5.1.5.

## v5.1.4 — 2026-11-04

- **Descripciones fijas en el informe** antes de TTR, Aislamiento y Devanados, con el texto largo del informe de referencia; no son editables y no aparecen en la pantalla de llenado.
- **Descripción de fotos manuales:** debajo de cada foto montada hay un campo para escribir, por ejemplo, “Bobina A U–W, Tap 1”; se guarda y sale debajo de la foto en el informe.
- Caché `transformadores-pwa-v5.1.4-2026-11-04` y versión visible 5.1.4.

## v5.1.3 — 2026-11-04

- **Fotos más compactas en el informe:** 3 columnas y recuadros más pequeños, con el nombre debajo (TTR, aislamiento, devanados).
- **Etiquetas automáticas:** TTR con bobina, par de conexión y tap; devanados con AT/BT, fase y posición.
- **Aceite:** los resultados editables se ven en amarillo y las referencias quedan fijas; se quitó la tabla redundante “Documento” para evitar una hoja en blanco.
- Caché `transformadores-pwa-v5.1.3-2026-11-04` y versión visible 5.1.3.

## v5.1.2 — 2026-11-04

- **Botón Informe visible en cualquier ancho de PC:** la barra de pruebas se acomoda en varias filas, incluso con la ventana a media pantalla; ya no queda oculto el último botón.
- Caché `transformadores-pwa-v5.1.2-2026-11-04` y versión visible 5.1.2.

## v5.1.1 — 2026-11-04

- **Barra de pruebas en PC:** los botones se acomodan en varias filas y el botón **Informe** ya queda visible; el informe usa más ancho de pantalla.
- Caché `transformadores-pwa-v5.1.1-2026-11-04` y versión visible 5.1.1.

## v5.1.0 — 2026-11-04

- **Pruebas de aceite AFQ y PCB** con selector AFQ / PCB / ambos.
- **PDF de laboratorio:** se convierte a imágenes con PDF.js local y queda dentro del informe; se guarda y restaura con el informe.
- **Formato propio AFQ:** datos de la muestra prellenados desde el informe y editables; tabla fija con referencias nuevas / en servicio ≤69 kV / >230 kV; solo resultados y comentarios editables.
- **Formato propio PCB:** solo se editan los resultados de la tabla.
- **Cliente guardado** (v5.0.7): selector de clientes de informes anteriores; el equipo se llena aparte.
- **Fotos uniformes al imprimir** (v5.0.6): recuadros de tamaño fijo, sin cortes entre páginas.
- **Vista previa de fotos** y JSON con las fotos actuales (v5.0.4/v5.0.5).
- Caché `transformadores-pwa-v5.1.0-2026-11-04` y versión visible 5.1.0.

## v5.0.7 — 2026-11-04

- Selector **Cliente guardado** para reutilizar los datos de un cliente en un informe nuevo, sin tocar el equipo.
- Caché `transformadores-pwa-v5.0.7-2026-11-04`.

## v5.0.6 — 2026-11-04

- Fotos del informe en recuadros uniformes, sin cortes entre páginas.
- Caché `transformadores-pwa-v5.0.6-2026-11-04`.

## v5.0.5 — 2026-11-04

- Visor de fotos corregido para que se vea desde el formulario.
- Caché `transformadores-pwa-v5.0.5-2026-11-04`.

## v5.0.4 — 2026-11-04

- Vista previa de fotos.
- Exportar JSON con las fotos y lecturas actuales.
- Importar y abrir el informe.
- Límites ampliados de fotos y JSON.

## v5.0.3 — 2026-11-04

- Quitar y reemplazar fotos en el modo automático sin duplicarlas.

## v5.0.2 — 2026-11-04

- El informe ya no mezcla posiciones viejas al iniciar una captura.
- OCR del TTR con selección del valor y candidatos.
