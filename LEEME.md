# Apps Contables · Sitio de Buzón SOL y FactuCont

Sitio estático: portada con carrusel, página de producto de **Buzón SOL**,
página de producto de **FactuCont**, una página de **SIRE y CPE** en preparación,
un blog de novedades por aplicación, contacto y 404. Sin frameworks, sin
instalación y sin dependencias. Se abre con doble clic y se sube a cualquier
hosting.

Hoy hay **dos aplicaciones reales**: Buzón SOL y FactuCont. Solo **SIRE y CPE**
sigue como "En preparación" y marcada `noindex`. La antigua página
`facturacion-electronica.html` quedó como redirección a `factucont.html`.

---

## 1. Cómo verlo ahora

Abre `index.html` con doble clic. Todo funciona en local: menú, modo oscuro,
enlaces, formulario (abre WhatsApp) y anchors de la portada.

Para probarlo como si estuviera publicado, desde esta carpeta:

```powershell
# Opción rápida con Python instalado
python -m http.server 8080
# Luego abre http://localhost:8080
```

---

## 2. Personalizar en 5 minutos

### 2.1 Tu marca

La marca ya está configurada como **Apps Contables**, con el dominio
**appscontables.com** y el correo **appscontablesperu@gmail.com**. El logotipo
vive en `logo-apps-contables/` y su guía de uso está en
`logo-apps-contables/README.md`.

El header y el pie no usan la imagen completa: muestran el isotipo
(`icono-marca.svg`, 30 px) más el texto en HTML ("Apps Contables" y "Software
contable"). Así el logotipo se adapta solo al tema claro y oscuro, y el nombre
sigue siendo texto seleccionable para lectores de pantalla.

Si algún día cambias de nombre, usa buscar y reemplazar en todos los `.html`,
`.css`, `.js` y `.md`:

| Buscar | Reemplazar por |
|---|---|
| `Apps Contables` | Tu nuevo nombre |
| `Software contable` (bajada del logo) | Tu bajada, ej. "Software para contadores" |
| `appscontables.com` | Tu nuevo dominio |

Para cambiar el isotipo, reemplaza `logo-apps-contables/icono-marca.svg`
manteniendo el formato: cuadrado de 100×100 con esquinas redondeadas. Después
vuelve a exportar `favicon-32.png`, `icono-180.png`, `icono-512.png` y
`og-image.png` para que favicon, app móvil y vista previa sigan coincidiendo.

Los lockups (`logo-horizontal.svg`, `logo-oscuro.svg`,
`logo-horizontal-tagline.svg`) tienen el texto convertido a curvas. Para cambiar
las palabras hay que editarlos en un editor vectorial (Illustrator, Figma,
Inkscape) o volver a generarlos.

### 2.2 WhatsApp, correo y descarga (un solo lugar)

Abre `assets/js/sitio.js` y edita el bloque de arriba:

```js
const CONFIG = {
  whatsapp: "51977109374",                 // código de país + número, sin espacios
  correo: "appscontablesperu@gmail.com",
  descarga: "https://…/BuzonSOL.exe",      // enlace directo al instalador de Buzón SOL
  descargaFactuCont: "https://…/FactuCont.exe", // enlace directo al instalador de FactuCont
  formulario: "https://script.google.com/macros/s/AKfy…/exec",  // licencias, ver 2.4
  formularioFactuCont: "",  // opcional: Web App aparte solo para FactuCont
  formGoogle: "https://docs.google.com/forms/d/e/…/viewform", // respaldo
};
```

Todos los botones con `data-wa="..."`, `data-correo="..."` y `data-descarga`
toman esos datos automáticamente, en todas las páginas. Los botones de prueba
de 15 días son enlaces normales a `prueba.html` (Buzón SOL) y
`prueba-factucont.html` (FactuCont).

Los botones de descarga distinguen la aplicación con el valor del atributo:

```html
<a href="#" data-descarga>Descargar Buzón SOL</a>
<a href="#" data-descarga="factucont">Descargar FactuCont</a>
```

> **Instaladores publicados:** ambos apuntan a GitHub mientras no tengas tu
> propio dominio.
>
> - Buzón SOL: `https://raw.githubusercontent.com/SoftCax/PublishApps/main/BuzonSOL/BuzonSOL.exe`
> - FactuCont: `https://raw.githubusercontent.com/SoftCax/PublishApps/main/FactuContDesktop/FactuCont.exe?v=2`
>   (el `?v=2` fuerza a bajar la versión nueva; súbelo cuando reemplaces el .exe)
>
> Cuando publiques los archivos en tu dominio, cambia solo esos valores. Si
> `descargaFactuCont` queda vacío, sus botones vuelven a pedir el instalador por
> WhatsApp; no hace falta tocar el HTML.

### 2.3 Precios

Los planes están cargados en la portada (con un selector Buzón SOL / FactuCont),
en `buzon-sol.html#planes` y en `factucont.html#planes`:

**Buzón SOL**

| Plan | Precio | Empresas |
|---|---|---|
| Básico | S/ 150 al año por PC | 20 |
| Estándar (más solicitado) | S/ 250 al año por PC | 100 |
| Plus | S/ 300 al año por PC | 200 |

**FactuCont**

| Plan | Precio | Empresas emisoras |
|---|---|---|
| Básico | S/ 150 al año por PC | 5 |
| Estándar (más solicitado) | S/ 200 al año por PC | 10 |
| Plus | S/ 300 al año por PC | 20 |

En FactuCont los tres planes incluyen todas las funciones; solo cambia el
número de empresas (RUC) que se pueden registrar.

Para cambiar un precio, edita el bloque del plan correspondiente:

```html
<p class="plan__precio">S/ 200 <span>/ PC al año</span></p>
<p class="plan__empresas">Hasta 10 empresas</p>
```

Recuerda actualizar también el `offers` del JSON-LD en `index.html`,
`buzon-sol.html` y `factucont.html`, y el resumen de `contacto.html`.

La licencia de prueba (15 días, plan Básico) se pide en `prueba.html` para
Buzón SOL y en `prueba-factucont.html` para FactuCont. Cómo conectarlas a Google
Sheets, en el punto 2.4.

### 2.4 Formulario de licencia y Google Sheets

Hay dos formularios de licencia con los mismos campos del Google Form: DNI,
nombre, situación, código de PC, alias, celular y correo.

- `prueba.html` — Buzón SOL. Envía el campo oculto `aplicativo=BuzonSol`.
- `prueba-factucont.html` — FactuCont. Envía el campo oculto
  `aplicativo=FactuCont` y el formulario lleva `data-app="factucont"`, así que
  `pagina` se envía como `…/prueba-factucont.html?app=factucont`.

Ambos valores coinciden con `nombreBusqueda` de `ConfigProductos`, que es lo que
usa el Apps Script para decidir qué correo y qué licencia generar.

**Estado actual:** los dos formularios usan **el mismo Web App** de licencias
(`CONFIG.formulario`). El script lee el campo `aplicativo` de cada solicitud
(`BuzonSol` o `FactuCont`), lo guarda en la columna **APP** y, al generar el
correo, busca ese nombre en `ConfigProductos` para usar la licencia y la
plantilla que corresponden. `formularioFactuCont` quedó vacío; si algún día
quieres separar FactuCont en otro Web App, basta con pegar ahí su URL.

Los scripts viven **solo** en el proyecto de Apps Script vinculado a la hoja
(Extensiones → Apps Script); no forman parte del sitio y no se publican.

> **Probado el 30/11/2026:** ambos formularios envían al mismo Web App y
> respondieron `{"ok":true}`. Con la publicación final, las filas de Buzón SOL
> (`BUNZOSPLTABUNZOS`) y FactuCont (`FACTUCONTUOWWSAA`) quedaron con su licencia
> correcta en la hoja y su correo con el producto correspondiente. Las filas de
> prueba llevan alias `PRUEBA-*`; bórralas cuando termines.
>
> **Cada cambio en el Apps Script exige publicar una versión nueva.** Guardar el
> archivo no actualiza `/exec`: sin "Nueva versión" el formulario sigue usando el
> código anterior y puede generar la licencia con el producto equivocado.

```js
// assets/js/sitio.js
formulario: "https://script.google.com/macros/s/AKfy…/exec", // Buzón SOL y FactuCont
formularioFactuCont: "",                                      // usa el general
```

Funciona de dos maneras, sin cambiar el HTML:

1. **Con Apps Script (lo que está activo).** La solicitud se guarda en la hoja y
   el sitio muestra el panel de "Solicitud enviada", sin salir de la página.
2. **Sin Web App configurado.** Si la constante de esa aplicación queda vacía, el
   botón abre el Google Form con los datos ya cargados (`CONFIG.formCampos` tiene
   los `entry.*`). Sirve como respaldo si el Web App deja de responder.

Para cambiar de hoja o de pestaña:

1. Edita `NOMBRE_HOJA` en el script (debe coincidir exacto con el nombre de la
   pestaña; si no existe, se crea con los encabezados).
2. Republica: **Implementar → Administrar implementaciones → lápiz → Nueva
   versión**. La URL `/exec` no cambia.
3. La implementación debe ser **Aplicación web**, con *Ejecutar como: Yo* y
   *Quién tiene acceso: Cualquier persona*.

Para comprobar que responde, abre la URL `/exec`: devuelve
`{"ok":true,"servicio":"licencias"}`.

> El script está vinculado a la hoja, por eso usa `getActiveSpreadsheet()`. Si lo
> pasas a un proyecto independiente, cámbialo por
> `SpreadsheetApp.openById("ID_DEL_LIBRO")`.

### 2.4.1 Recordatorios de vencimiento

`enviarRecordatorioVencimientoProducto` recorre las hojas de licencias de
`ConfigProductos` y envía `mnsVencimiento` cuando `DiasRes` está entre 0 y 1
(por vencer) o entre -1 y -2 (licencia suspendida).

Cada hoja (`BuzonSol`, `FactuCont`) ya pertenece a un producto. Si la columna
`IdPro` de una fila trae el id de la otra aplicación, el correo sale con la
plantilla equivocada. Deja `IdPro` con el id correcto (6 = Buzón SOL,
7 = FactuCont), vacío, o usa directamente `cfgHoja` para no depender de esa
columna.

### 2.5 Tu dominio

Reemplaza `https://appscontables.com` por tu dominio real en:

- `sitemap.xml`
- `robots.txt`
- las etiquetas `<link rel="canonical">` y `og:url` de cada `.html`

Búsqueda y reemplazo global: `https://appscontables.com` → `https://tudominio.pe`.

### 2.6 Colores

Todo el sistema de diseño está en `assets/css/estilos.css`, bloque `:root` del inicio:

```css
--brand: #4a1fa0;       /* morado de enlaces, títulos y foco */
--accent: #10b583;      /* verde de los botones */
--accent-dark: #0da47a; /* verde del hover */
--accent-ink: #0a7d5e;  /* verde oscuro para textos pequeños sobre fondo claro */
--ok: #087657;          /* verde de los checks */
```

Los fondos morados (`#1b1035`, `#2a1160`) están en el hero, los bloques oscuros y
el pie. `--accent-ink` existe por accesibilidad: el verde brillante funciona en
botones, pero como texto pequeño no llega al contraste AA. Si cambias el verde,
mantén esa separación.

Cambia esos valores y el sitio entero se reajusta, incluido el modo oscuro
(que tiene su propio bloque `html[data-theme="dark"]`). El `theme-color` de todas
las páginas es `#1b1035`: si cambias el morado de fondo, actualízalo también en
el `<head>` de cada página.

---

## 3. Mapa de archivos

```
index.html                        Portada: carrusel, apps, cómo empezar y planes
buzon-sol.html                    Producto: Buzón SOL (capacitaciones, planes, novedades)
factucont.html                    Producto: FactuCont (guía rápida, planes, novedades)
sire-cpe.html                     En preparación · noindex
facturacion-electronica.html      Redirección a factucont.html · noindex
novedades.html                    Redirección a novedades-buzon.html · noindex
novedades-buzon.html              Blog de Buzón SOL
novedades-factucont.html          Blog de FactuCont (notas con anclas)
novedad-revisar-buzon.html        Nota: qué revisar antes de un plazo
novedad-adjuntos.html             Nota: adjuntos y respaldos
novedad-credenciales.html         Nota: claves SOL que fallan
contacto.html                     Formulario + datos de contacto
prueba.html                       Formulario de prueba de Buzón SOL (15 días)
prueba-factucont.html             Formulario de prueba de FactuCont (15 días)
404.html                          Página de error
assets/css/estilos.css            Diseño, modo oscuro, carrusel, mock de WhatsApp y planes
logo-apps-contables/              Marca: isotipo, lockups, favicons y og:image (ver su README)
assets/img/buzon-sol-icono-*.png  Logo de Buzón SOL (128 y 256 px)
assets/img/buzon-sol-horizontal-oscuro.png Logo horizontal de Buzón SOL para fondo oscuro
assets/img/factucont-icono-*-cuadrado.png Icono de FactuCont (64, 128 y 256 px, transparente)
assets/img/factucont-horizontal*.png Logo horizontal de FactuCont (claro y oscuro)
plantillas-correo/licencia.html    Correo de licencia (mnsLicencia)
plantillas-correo/vencimiento.html Correo de aviso de vencimiento (mnsVencimiento)
assets/js/sitio.js                Config, tema, menú, WhatsApp, descargas, carrusel y formularios
robots.txt / sitemap.xml          SEO
```

Cada página es HTML independiente: su contenido se indexa sin depender de
JavaScript. Es la diferencia principal con sitios de una sola página que cargan
todo por JS.

---

## 4. Publicar

Cualquiera de estas opciones sirve; todas son gratis con el plan básico.

1. **GitHub Pages** — repo público, Pages desde la rama principal. Ver abajo.
2. **Cloudflare Pages** — admite el repo **privado** y no pide tarjeta.
3. **Netlify** — arrastras la carpeta o conectas el repo (privado en el plan free).
4. **Amazon S3 + CloudFront** — control fino de caché y certificados; es de pago.

Como no hay build, el directorio de publicación es la raíz del proyecto.

### GitHub Pages

1. Crea un repo **público** (el plan free de Pages no publica repos privados).
2. Sube el contenido de esta carpeta **a la raíz del repo**, no en una subcarpeta.
3. Settings → Pages → Source: `Deploy from a branch` → `main` / `/ (root)`.
4. El sitio queda en `https://TU-USUARIO.github.io/NOMBRE-REPO/`.

El archivo `.nojekyll` ya está creado: evita que Jekyll procese el sitio y que
ignore carpetas con guion bajo. `.gitignore` deja fuera `apps-script/` y `*.gs`.

**Dominio propio:** Settings → Pages → Custom domain (`appscontables.com`), luego
en el DNS los registros `A` del dominio raíz a `185.199.108.153`,
`185.199.109.153`, `185.199.110.153` y `185.199.111.153`, y un `CNAME` de `www`
a `TU-USUARIO.github.io`. Al final, activa **Enforce HTTPS**. El `CNAME` no debe
crearse antes de tener el DNS listo: si existe, GitHub redirige la URL de prueba.

**Qué no debe llegar al repo:** el `.gs` del Web App. Un archivo borrado sigue en
el historial de git, así que la regla es no subirlo nunca (ya está en
`.gitignore`). La URL `/exec` de `assets/js/sitio.js` sí es pública por diseño:
la seguridad depende de las validaciones del script, no de esconder la URL.

---

## 5. Antes de publicar: lista de pendientes

- [x] Marca, dominio, WhatsApp y correo configurados.
- [x] Dos páginas de producto reales (Buzón SOL y FactuCont) y una "En preparación".
- [x] Planes anuales y formularios de prueba en `prueba.html` y `prueba-factucont.html`.
- [x] Formularios de Buzón SOL y FactuCont conectados al mismo Web App; la hoja
      guarda la columna APP con `BuzonSol` o `FactuCont` (confirmado el
      30/11/2026, ver 2.4).
- [x] Instalador de FactuCont publicado y conectado en
      `CONFIG.descargaFactuCont` (`assets/js/sitio.js`). Los botones descargan
      directo.
- [ ] En el proyecto FactuCont, poner `ModLicenciaWeb.ModoPruebas = False`
      antes de compilar el instalador para clientes (hoy está en `True` y deja
      usar la app sin licencia).
- [ ] Reemplazar el enlace del instalador de Buzón SOL por uno de tu propio
      dominio (`CONFIG.descarga` en `assets/js/sitio.js`).
- [ ] Añadir un aviso de privacidad propio si vas a pedir RUC, DNI o datos
      personales (Ley N.º 29733). El formulario ya incluye una mención breve.
- [ ] Cambiar los enlaces de YouTube y Facebook del pie (hoy son `#`).
- [ ] Añadir capturas reales de los aplicativos. El carrusel de la portada
      muestra hoy dos maquetas hechas en HTML/CSS: el correo de resumen de Buzón
      SOL y un comprobante de FactuCont. Si consigues capturas, puedes
      reemplazarlas por imágenes.
- [ ] Conectar Google Search Console y enviar `sitemap.xml`.

### Sobre `noindex`

`sire-cpe.html` incluye `<meta name="robots" content="noindex, follow">` y
**no** está en `sitemap.xml`. Cuando salga a producción: quita esa etiqueta y
agrégalo al sitemap.

`facturacion-electronica.html` también es `noindex`, pero no porque esté en
preparación: es una redirección a `factucont.html` para no romper enlaces
antiguos. No la agregues al sitemap.

### Sobre las afirmaciones de SUNAT

El pie incluye la nota de que el sitio no es un canal oficial. Mantén esa
aclaración y evita frases que sugieran respaldo de SUNAT. "Revisa el Buzón SOL de
SUNAT" es correcto; "conectado oficialmente a SUNAT" no lo es.

---

## 6. Cómo funcionan los formularios

Hay tres formularios y funcionan distinto:

**`contacto.html`** no tiene backend: al enviar, arma un mensaje con los datos y
abre WhatsApp con el texto listo. Ventaja: cero costo y cero base de datos que
proteger. Si prefieres recibir correos, cambia el `submit` por un servicio como
Formspree y quita el `preventDefault()` del listener.

**`prueba.html`** y **`prueba-factucont.html`** sí guardan en una hoja de Google.
Con `CONFIG.formulario` configurado envían un `POST` al Web App de Apps Script
(ver 2.4) y muestran el panel de confirmación; si el envío falla o no está
configurado, abren el Google Form con los datos ya cargados para no perder la
solicitud.

Los dos formularios de prueba comparten el mismo JavaScript (`iniciarLicencia`).
La diferencia está en el HTML: el de FactuCont envía `aplicativo=FactuCont` y
`data-app="factucont"` para identificar el origen.

---

## 7. Qué se puede sumar después

- **Página real para SIRE y CPE** cuando exista.
- **Área de clientes** con descarga de instaladores por RUC (requiere backend).
- **Pagos con pasarela** (Culqi, Mercado Pago, Niubiz) en lugar de Yape/transferencia.
- **Buscador de novedades** y paginación cuando el blog crezca.
- **Versión en inglés** si apuntas a clientes fuera del Perú.

Nada de esto está implementado: el sitio es la vitrina. El orden recomendado es
publicar primero, medir qué páginas reciben visitas y recién después invertir en
backend.

---

## 8. Contenido de producto

**Buzón SOL.** La copy sale de la guía real del aplicativo (`GuiaUsuario.md`).
Si cambias el comportamiento del software, actualiza `buzon-sol.html` y sus
notas de `novedades-buzon.html` para que no prometan algo distinto.

**Capacitaciones y novedades por aplicación.** El menú global ya no repite esas
secciones: cada producto las tiene en su propia página (`#capacitaciones`,
`#novedades`) y su blog (`novedades-buzon.html` o `novedades-factucont.html`).
FactuCont incluye una guía rápida de puesta en marcha; Buzón SOL mantiene sus
dos rutas de capacitación.

**FactuCont.** La copy sale del proyecto real del aplicativo:

- `README.md` del proyecto FactuCont: alcance y funciones.
- `docs/FacturacionElectronica.md`: detalle del flujo de emisión.

Funciones que el sitio promete hoy: factura, boleta y nota de crédito; UBL 2.1,
firma digital, envío a SUNAT y CDR; PDF A4 y ticket con QR; entrega por correo y
WhatsApp; clientes y productos con consulta de RUC/DNI; carga masiva desde Excel;
multiempresa; tablero de control; ventas al crédito. Si el aplicativo cambia,
actualiza `factucont.html` y su bloque en la portada.

> En esta versión **no** se anuncian notas de débito, retenciones, percepciones,
> guías de remisión ni operaciones especiales. No las agregues hasta que estén
> publicadas en el aplicativo.
