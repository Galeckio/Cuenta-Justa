# CuentaJusta

Aplicación web para **repartir la cuenta de una comida o cena** entre muchas personas, pensada para usarse desde el móvil. Funciona en un único archivo HTML, sin instalación ni compilación.

**Versión:** v2.4 · **Fecha:** 22/12/2026 · **Autor base:** Fran Sixto
**Archivo principal:** `Cuenta_justa-v2.4.html`

## Uso rápido

1. **Ticket:** haz una foto o elige una de la galería. Se lee con Gemini (IA) o con **OCR sin IA**. Revisa el resultado en la pantalla de revisión y añádelo.
2. **Repartir:** toca un producto y luego a las personas (o al revés). Hay botones para dividir a partes iguales, repartir lo que falta entre todos, **↶ deshacer** y **🧾 ver la foto** del ticket.
3. **Resumen:** propina, redondeo, Bizum, cobros y cambio. Copia el texto para WhatsApp o correo, completo o individual por persona.
4. **Grupos/Eventos:** grupos habituales, eventos con fecha, hora, lugar, cuotas fijas y asistentes. La lista del evento se copia numerada (`01. ♀️Noemi`).

## Publicar en GitHub Pages

1. Sube el archivo al repositorio y renómbralo a `index.html`.
2. En **Settings → Pages** elige la rama `main` y la carpeta `/ (root)`.
3. Abre la dirección `https://USUARIO.github.io/REPOSITORIO/` en el móvil y usa **Añadir a la pantalla de inicio**.

Al estar en una web (`https`) el guardado es fiable también en iPhone y la app se puede instalar. Los datos quedan ligados a esa dirección: si cambias de dirección, usa antes **Compartir o guardar copia → Todo**.

## Funciones

### Lectura del ticket
* **Gemini:** necesita una clave de Google AI Studio. En **Configuración → ¿Cómo consigo una clave?** hay una guía con el enlace directo (`aistudio.google.com/apikey`). Al guardar la clave se detectan los modelos automáticamente.
* **OCR sin IA (Tesseract.js):** se usa si no hay clave o Gemini falla. Necesita internet la primera vez para descargar el motor y el idioma.
  * Preprocesado con umbral adaptativo y dos pasadas (columna y bloque), eligiendo la que cuadra con el total.
  * `parseReceipt()` entiende `cantidad nombre importe`, líneas de detalle `2 x 18,00 36,00`, decimales con espacios (`6, 35`) y confusiones típicas (`O`→`0`). Ignora IVA, tarjeta, fechas, etc. y se detiene en el total.
  * Corrige nombres con un pequeño diccionario y avisa de líneas dudosas con ⚠️.
* **Pantalla de revisión (OCR y Gemini):** muestra cantidad, producto e importe editables y la suma frente al total del ticket. Cantidad 0 quita la línea.

### Reparto y cobros
* Reparto bidireccional, cuotas fijas y división a partes iguales por producto o de lo pendiente.
* Deshacer hasta 50 pasos (solo productos del ticket, no cuotas fijas).
* Los céntimos se reparten para que la suma por persona sea exactamente el total.
* **Cobros:** campo *Entrega* por persona, botón *Pagó justo*, aviso de **devolver** o **faltan**, y cuadro con lo que hay en mano. El texto de WhatsApp añade `(devolver X €)` solo a quien corresponde.

### Guardado y compartir
* **💾 Guardar** siempre visible en la cabecera (el guardado también es automático).
* Datos en IndexedDB con copia espejo en `localStorage`; se usa la más reciente. Se solicita almacenamiento persistente.
* **Compartir o guardar copia:** genera un `.json` de un grupo, un evento o todo, para enviar por WhatsApp. **Cargar archivo** lo importa: grupos y eventos se añaden (preguntando si ya existen); una copia completa sustituye todo, con aviso. Los cobros y la foto no se comparten.

### Accesibilidad
* Tamaño de letra: Normal 100 %, Grande 115 % (por defecto), Muy grande 130 %, Extra 145 %.
* Temas: claro estándar, sepia, alto contraste y oscuro suave.
* **Eliminar todos los datos** con doble confirmación.

### Importación por lotes en Grupos
`parseBatchPeopleLines()` ignora días, fechas, horas, líneas de metadatos (`Hora:`, `Lugar:`, `Precio:`…), URLs, recuentos tipo «Somos 3» y emojis; deduce ♀️/♂️ de iconos como 🟣 y 🎱 y elimina duplicados.

## Almacenamiento (IndexedDB `cuentajusta_db`, almacén `kv`)

| Clave | Contenido |
|---|---|
| `appState` | Grupos, eventos, ticket suelto, evento activo, ajustes y `savedAt` |
| `ticketImg:<id evento>` | Foto del ticket (solo en este dispositivo) |
| `geminiApiKey` | Clave de Gemini |
| `geminiModels` / `selectedModel` | Modelos detectados y elegido |

## Modelo de datos

```json
{
  "groups": [{ "id": "grp_1", "name": "Amigos", "members": [{ "name": "Noemi", "symbol": "♀️" }] }],
  "events": [{
    "id": "ev_1", "name": "Cena Freshpizza", "date": "2026-12-23", "time": "20:30",
    "location": "Freshpizza", "notes": "",
    "fixedRates": [{ "id": "rate_1", "label": "Menú", "price": 15.0 }],
    "attendees": [{ "id": "att_1", "name": "Noemi", "symbol": "♀️", "note": "" }],
    "ticketLines": [{ "id": "line_1", "nombre": "Pizza", "cantidad": 1, "precio_unitario": 10.5, "allocations": [["att_1"]] }],
    "fixedAssignments": {},
    "paid": { "att_1": { "given": 50, "back": 0 } }
  }],
  "activeEventId": "ev_1",
  "standaloneTicket": [],
  "savedAt": 1766400000000,
  "settings": { "tipType": "none", "tipValue": 0, "roundMode": "none", "bizumPhone": "", "summaryFormat": "whatsapp", "fontSize": "large", "theme": "default" }
}
```

### Archivo para compartir
```json
{ "app": "CuentaJusta", "type": "group | event | backup", "data": { } }
```

## Historial de versiones

* **v2.1:** cuatro pestañas, escaneo con Gemini, reparto bidireccional, `localStorage`.
* **v2.2:** copia individual para WhatsApp, filtro anti-hora, selector de emojis.
* **v2.3:** IndexedDB, configuración (letra, temas, clave, borrado), OCR sin IA, importación por lotes, corrección de *Nuevo evento*.
* **v2.4:**
  * OCR mejorado y pantalla de revisión; foto desde galería.
  * Guardado robusto, botón Guardar visible y compartir/cargar archivos `.json`.
  * Cobros y cambio; céntimos exactos; repartir lo pendiente; deshacer; ver foto del ticket; duplicar evento.
  * Lista de evento numerada para WhatsApp.
  * Correcciones: el ticket ya no se pierde al crear un evento; el tamaño de letra ya cambia; el botón «Detectar modelo» pasa a ser una guía de la clave.

## Limitaciones conocidas

* El OCR sin IA puede equivocarse en céntimos o nombres: la pantalla de revisión avisa si la suma no cuadra.
* Deshacer no revierte las cuotas fijas.
* Sin servidor, cada persona usa sus propios datos; el intercambio es mediante archivos.
