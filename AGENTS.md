# AGENTS.md — Guía para LLMs sobre el proyecto Apuntes PAR

Este archivo ayuda a cualquier agente LLM (como opencode, Claude, ChatGPT, etc.) a entender la estructura y convenciones del proyecto para trabajar de forma efectiva.

---

## 📋 Descripción del proyecto

Apuntes del módulo **PAR** (Planificación y Administración de Redes) para CFGS de Administración de Sistemas Informáticos en Red. 13 unidades didácticas (introducción + 12 unidades de temario) con enfoque 80% práctico y un estilo conversacional con humor. Publicado como web estática con Astro + Starlight + GitHub Pages.

---

## ✍️ Autoría (regla fija)

- El único autor del proyecto es **Sergi Garcia Barea** (`sergarb1`). **No** añadir otros contribuidores, agradecimientos ni menciones a herramientas en README, documentación, contenido ni en el historial de git.
- **Nada de atribución a Codebuff, Freebuff ni a ningún agente/LLM** en los commits: sin línea `Generated with…` y sin `Co-Authored-By`. El mensaje de commit termina en su propia última línea.
- Prohibido añadir secciones de «contribuidores», badges de herramientas o cualquier crédito que no sea el autor del proyecto.

---

## 🏗️ Stack

- **Framework:** Astro 7 + Starlight 0.41
- **Idioma:** Solo castellano (NO hay versión valenciana)
- **Tema:** Azul #2563eb + teal #4ecdc4, glassmorphism, degradados, Geist Sans
- **Exportación:** PDF (starlight-to-pdf con portada) + EPUB (Pandoc) + DOCX por unidad (Pandoc **3.11**, vía winget en Windows)
- **Despliegue:** GitHub Actions → GitHub Pages en rama `main`
- **Diagramas:** D2 (Terrastruct) + Excalidraw (MCP `mcp-excalidraw-server`) → SVGs en `public/diagrams/`


---

## 📁 Estructura de directorios

```
src/content/docs/            → Secciones en Markdown (raíz, índices de unidad)
src/content/docs/01-introduccion/… → 10 puntos (01-…, 10-mapa, 08-glosario, 09-preguntas-tontas)
src/content/docs/02-medios-y-cableado/…      → UD2 · Medios y cableado (9 puntos: 01–08 teoría capa 1, 09 cierre)
src/content/docs/03-capa-de-enlace/…          → UD3 · Capa de enlace (5 puntos: modelo OSI, direcciones MAC, trama Ethernet, encapsulación, cierre)
src/content/docs/04-direccionamiento-ip/…    → UD4 · Direccionamiento IP y subnetting (IPv4 + IPv6, 13 puntos)
src/content/docs/05-switching/…              → UD5 · Switching y VLAN
src/content/docs/06-trunking-inter-vlan/…    → UD6 · Trunking e inter-VLAN
src/content/docs/07-servicios-red/…          → UD7 · Servicios: DHCP, DNS y NTP
src/content/docs/08-enrutamiento-estatico/…  → UD8 · Enrutamiento estático
src/content/docs/09-ospf/…                   → UD9 · OSPF
src/content/docs/10-nat-pat/…                → UD10 · Traducción de direcciones: NAT y PAT
src/content/docs/11-acl-seguridad/…          → UD11 · ACL y seguridad básica
src/content/docs/12-redes-inalambricas/…     → UD12 · Redes inalámbricas
src/content/docs/13-alta-disponibilidad/…    → UD13 · Alta disponibilidad
src/content/docs/boletines/  → Ejercicios (inicial, avanzado + resueltos, por unidad; variante `packettracer` en capa de enlace, dirección IP, trunking/inter-VLAN, servicios de red, enrutamiento estático, OSPF de una sola área y ACL)
src/styles/custom.css        → CSS del tema (azul #2563eb + teal #4ecdc4, Geist Sans, glassmorphism)
src/assets/logo.svg          → Logo
scripts/                     → Scripts de exportación (PDF, EPUB, DOCX) y diagramas (D2)
docs/excalidraw-icons.md     → Diccionario de iconos de red para Excalidraw (los 10 de dwelle, JSON listo para copiar)
docs/libraries/              → Catálogo .excalidrawlib (redes, flujo, UML, arquitectura…); ver § Librerías Excalidraw
scripts/lib-add.mjs          → Inserta items de un .excalidrawlib en el canvas del MCP (ver § CLI útil)
docs/excalidraw-setup.md     → Prompt/guía reutilizable para montar Excalidraw MCP en otros proyectos Astro
public/diagrams/             → SVGs + fuentes `.excalidraw` (D2 y Excalidraw)
public/portada.svg           → Portada para web, PDF y EPUB
public/pdf/                  → PDFs generados (ApuntesPAR.pdf)
public/epub/                 → EPUBs generados (ApuntesPAR.epub)
docx/                        → DOCX por unidad (va al repo; NO está en .gitignore)
  <unidad>/<unidad>.docx     → índice + puntos de la unidad
  <unidad>/boletin-UXX-*.docx → cada boletín (y resuelto) por separado
```

---

## 📝 Convenciones para escribir unidades

### Frontmatter requerido

Cada unidad `.md` debe empezar con:

```yaml
---
title: Título de la unidad (sin prefijo "U0X —")
description: Descripción corta 😵
---
```

### Números de unidad en el texto (regla obligatoria)

El contenido de las unidades **no lleva números de unidad** (`UD3`, `U05`, `Unidad 01`…) en prosa, títulos, migajas, textos de enlace ni en los títulos de los boletines: así el temario se puede reordenar o renumerar sin reescribir las unidades. En su lugar:

- Referencias cruzadas → *"en unidades anteriores" / "en unidades posteriores"* o el nombre del tema (*"la unidad de dirección IP"*, *"el punto 7 de trunking e inter-VLAN"*).
- Títulos de boletín → *"Boletín de Trunking e inter-VLAN — Avanzado"* (nombre de la unidad, no número).
- Pie de navegación → `**Siguiente:** [Enrutamiento estático](…)` (sin `UD6 ·`).

**Exentos** (navegación/identidad, sí llevan números): las etiquetas del sidebar en `astro.config.mjs` (autonumeradas) y los **nombres de fichero/URLs/rutas** (`boletin-U06-…`, `u04-…svg`).

Verificación: `node scripts/check-uds.mjs` (scanner de referencias en el Markdown de `src/content/docs/` — landing y mapa incluidos — y en el texto de los SVG de `public/diagrams/`) tras cualquier edición masiva.

### Secciones obligatorias (nombres reales del contenido)

Las secciones viven repartidas entre el **índice** (`src/content/docs/NN-unidad.md`), los **puntos** y el **cierre** (`NN-cierre.md`). Estos son los nombres exactos que existe hoy en el contenido:

**Índice de las unidades 02–12** (5 secciones, en este orden):

1. `## 🎯 Objetivo de la unidad`
2. `## 🗺️ Mapa de la unidad` — la lista de contenidos (tabla que enlaza cada punto)
3. `## 📝 Boletines de la unidad` — enlaces `<a href>` con el slug en minúsculas (`boletin-u06-inicial`)
4. `## ✅ Criterios de evaluación cubiertos (RAx)` — tabla de CEs (los RA del índice y los del cierre deben coincidir)
5. `## 🚪 ¿Por dónde empiezo?`

*(El índice de la introducción sigue su propio patrón: `👋 ¿Empiezas aquí?`, `📚 Qué encontrarás en este tema`, `📝 Boletines de la unidad`, `🧭 Cómo usar estos apuntes`, `🏆 Logros de la unidad`… — **exento de la tabla de ✅ Criterios de evaluación (decisión de revisión: "sin CEs") y sin bloque ⭐**; `check-unidad` lo trata como excepción y sí exige la sección de boletines.)*

**Bloques obligatorios por unidad** (agregados índice + puntos + cierre; al menos uno de cada uno en la unidad):

- `## ⭐ …` — bloque de rol-play del cierre. Por defecto `⭐ Sé el Paquete`; variantes temáticas permitidas: `⭐ Sé el Bit` (Ethernet), `⭐ Sé el Router OSPF`, `⭐ Sé el NAT`
- `## 🔥 Fireside Chat` — debate entre dos conceptos
- `## 🕵️ ¿Quién Soy?` — adivinanzas con `<details>` para solución
- `## 🤬 CONRAD VS EL MUNDO` — error típico explicado con humor
- `## ⚡ Laboratorio de tortura` — práctica con fallo intencionado (siempre)
- `## 🧠 Atrévete a pensar` — ejercicios con `<details>` solución
- `## 🧩 Crucigrama de bits` — con `<details>` solución
- `## 💬 Preguntas de entrevista de trabajo` (variante corta: `## 💬 Entrevista de trabajo`) — preguntas reales
- `## 🤷 No hay preguntas tontas` — FAQ (con CONRAD)
- `## 🎬 Poscréditos` — escena cómica con "PRÓXIMAMENTE EN…" (sin números de unidad)
- `✅ Criterios de evaluación cubiertos` — tabla en el índice (repetida en el cierre)

**Plantilla de cada punto** (unidades 02–12):

1. Frontmatter (`title`, `description`) + `<p><small>…</small></p>` + breadcrumb `> 🗺️ **Estás en:** **Nombre de la unidad** → n · Título`
2. `## 📬 La idea en una frase` — apertura
3. Desarrollo con `##` temáticos
4. Cierre del punto: `## 🧠 Mini-chequeo`, `## ✅ Resumen en 3 frases`, `## 🐛 Vocabulario rápido`
5. Pie de navegación: `📚 [Volver al índice…] · **Anterior:** […] · **Siguiente:** […]`

**La introducción tiene plantilla propia:** cada punto lleva su bloque de juegos completo (Fireside, ¿Quién Soy?, CONRAD, Laboratorio, Atrévete, Crucigrama, Entrevista, No hay preguntas tontas, Poscréditos) y la unidad no tiene bloque ⭐ ni cierre de unidad. **Excepción:** `10-mapa-del-curso` (el mapa, página de navegación) no lleva bloque de juegos — decisión de revisión; no replicar en otras unidades.

**Verificación estructural:** `npm run check:unidad [unidad|all]` (`scripts/check-unidad.mjs`): FALLO = incumple la convención; AVISO = inconsistencia que se decide en la sesión de revisión de esa unidad.

### Secciones opcionales

- **🏆 Logros** — gamificación (meter al inicio o final)
- **🐍 Spoiler / Soluciones** — usar siempre `<details><summary>...</summary>...</details>`

### Límites de contenido por unidad (medios, capa de enlace y puentes)

- **La unidad de medios vive solo en la capa 1** (cobre, fibra, aire, crimpado, cableado estructurado). No meter en profundidad: modelo OSI, MAC, trama Ethernet (→ capa de enlace), WiFi/802.11 (→ redes inalámbricas), ARP, cabecera IPv4 ni fragmentación/MTU (→ dirección IP, ampliada en `01-estructura-ipv4.md`).
- Se puede **nombrar** ARP o capa 3 como puente hacia la unidad de dirección IP, sin desarrollarlos (el enlace natural es de la trama Ethernet a dirección IP).
- **OSI en la unidad de medios no aparece**: el modelo OSI vive en la unidad de capa de enlace (5 puntos: OSI, MAC, trama, encapsulación, cierre). La capa 1 se toca en medios; la capa 2 completa en capa de enlace.
- El punto de trama Ethernet (capa de enlace) cubre **medios guiados (802.3) y no guiados (802.11)** a alto nivel (mismas capas 1–2); el detalle WiFi va en redes inalámbricas.
- **Boletines:** si un ejercicio de medios toca WiFi → moverlo al boletín de redes inalámbricas; si toca ARP/MTU/cabecera → al de dirección IP (añadir ahí si no existe; no duplicar en medios).

### Estilo de escritura

- **Lenguaje:** Conversacional, humorístico, castellano
- **Personajes fijos:**
  - **CONRAD** — switch cascarrabias, responde con sarcasmo pero correcto
  - **Fireside Chat** — personificar tecnologías (Switch vs Hub, IPv4 vs IPv6, etc.)
- **Nota:** El personaje P4QU3T3 (mascota paquete IP) se ha eliminado del contenido. Las secciones que lo usaban (Sé el Paquete, No hay preguntas tontas, Poscréditos) se mantienen con un tono más profesional, sin personificación del paquete.
- **Formato:** Markdown con emojis, `>` blockquotes para secciones especiales
- **Código:** Usar bloques de código con lenguaje especificado
- **Soluciones:** Siempre dentro de `<details>` para no spoilear
- **Laboratorios:** Incluir SIEMPRE un fallo intencionado que el alumno deba diagnosticar

### Ejemplo de bloque de soluciones

```html
<details>
<summary>🔄 Respuestas</summary>
1. **Router** — El que siempre sabe por dónde ir.
</details>
```

---

---

## 📄 Estilo Markdown

- Títulos: `#` para título, `##` para secciones principales, `###` para subsecciones
- Listas: `-` con espacio, anidadas con 2 espacios
- Código inline: `` `backticks` ``
- Código bloque: ` ```lenguaje `
- Tablas: pipe syntax con `|---|---|`
- Emojis: usar emojis unicode directos (✅ ❌ 😡 🎬)
- Blockquotes: `> ` para citas normales
- Enlaces: `[texto](url)` formato estándar
- Imágenes: `![alt](/ApuntesRedes/ruta.png)` para imágenes en `public/`
- Fotos stock: `![alt es-ES](/ApuntesRedes/photos/nombre.jpg)` en `public/photos/`. Ver sección 📸 Fotos stock.
- Diagramas: D2 o Excalidraw → en `.md` referenciar como `![alt es-ES](/ApuntesRedes/diagrams/nombre.svg)`. Ver sección 📊 Diagramas Excalidraw.

---

## 🗣️ Requisito lingüístico (es-ES)

**Todo el contenido generado o modificado debe estar escrito en español de España (es-ES)**: apuntes, boletines, OpenSpec, documentación, títulos, ejemplos y comentarios. Español natural de profesor de FP de informática en España — no español latinoamericano ni traducción literal del inglés.

### Equivalencias obligatorias

| Evitar (LatAM / anglicismo) | Usar (es-ES) |
|---|---|
| computadora / computación | ordenador / informática |
| prender / prendida | encender / encendida |
| celular | móvil |
| laptop / notebook | portátil |
| manejar (gestionar/controlar) | gestionar, dominar, administrar |
| armar (montar algo) | montar |
| correr (servicio/proceso/paquete) | ejecutarse, arrancar, recorrer |
| bajar (una descarga) | descargar |
| chequear | comprobar, revisar |
| driver (en prosa) | controlador |
| email (en prosa) | correo / correo electrónico |
| monitorear / monitoreo | monitorizar / monitorización |
| ~4.3 mil millones (calco de *billion*) | unos 4.300 millones |
| Separadores miles US `16,777,216` | formato es-ES `16.777.216` |

No es sustitución mecánica: detecta también giros y construcciones que suenen a LatAm o a traducción automática y reformúlalos con naturalidad.

### Terminología técnica que se mantiene en inglés

`router`, `switch`, `firewall`, `gateway`, `socket`, `hostname`, `software`, `hardware`, `backup`… No traducir artificialmente términos asentados en la documentación profesional que leerá el alumnado.

### Reglas de estilo

- Claro, didáctico, directo y profesional, adecuado para alumnado de FP de informática.
- Sin coloquialismos excesivos ni formalidad burocrática ("se procederá a", "cabe destacar").
- Trato al alumno: tú / vosotros (nunca usted/ustedes).
- **Mayúsculas:** estilo oracional en títulos y secciones ("Laboratorio de tortura", "Atrévete a pensar", "Crucigrama de bits", "No hay preguntas tontas", "Poscréditos") — nada de Title Case ni TODO MAYÚSCULAS; las siglas técnicas (STP, VLAN, NAT…) conservan su forma.
- Formato numérico español: punto o espacio para millares (`65.536`), coma decimal.
- **Antes de dar por terminado cualquier contenido:** comprobación lingüística final — ¿suena a profesor español escribiendo en su idioma o a una traducción?

---

## 📊 Diagramas Excalidraw (MCP)

Diagramas interactivos/visuales generados con **`mcp-excalidraw-server`** (canvas local `http://127.0.0.1:3000`), exportados a `public/diagrams/*.svg` (+ fuente `*.excalidraw` editable).

### Configuración (recomendada; ya hecha en este entorno)

- MCP en `C:\Users\serga\.config\opencode\opencode.json` → bloque `"excalidraw"` (`npx -y mcp-excalidraw-server`).
- **Skill (recomendada):** instalar/actualizar con  
  `npx -y mcp-excalidraw-server install-skill --dir "C:\Users\serga\.config\opencode\skills"`  
  → `C:\Users\serga\.config\opencode\skills\excalidraw-skill\SKILL.md`. **Leerla antes de dibujar** (workflow, anti-patrones, checklist de calidad).
- Si en otro equipo falta el MCP: añadir el bloque `"excalidraw"` en `opencode.json` + abrir `http://127.0.0.1:3000` en el navegador + instalar la skill como arriba.
- El canvas necesita **pestaña de navegador abierta** para `screenshot`, `export_to_image` (svg/png) y `set_viewport`. Si falla con "No frontend client": `Start-Process "http://127.0.0.1:3000/"`.
- `import_scene` con `filePath` solo acepta rutas **dentro del proyecto** (path traversal); para JSON temporal usar `data` o copiar el fichero al repo a nivel raíz y borrarlo después.
- **Fuentes reeditables:** los `.excalidraw` en `public/diagrams/` (mismo nombre que el SVG); para regenerar un diagrama, `import_scene` con `mode: "replace"` o reconstruir desde el JSON y volver a exportar.

### Workflow obligatorio por diagrama

1. Escribir JSON de elementos → `npx -y mcp-excalidraw-server add fichero.json` (o tool MCP `batch_create_elements`).
2. `describe` + **`screenshot`** → corregir solapes/texto truncado hasta que quede limpio.
3. Exportar: `export_scene` → `public/diagrams/NOMBRE.excalidraw` y `export_to_image` (svg) → `public/diagrams/NOMBRE.svg`.
4. `clear --yes` (o tool `clear_canvas`) antes del siguiente diagrama.
5. Insertar en el `.md` y verificar build.

### Reglas de diseño (evitan texto mezclado con cajas)

| Caso | Cómo | Por qué |
|---|---|---|
| Caja de contenido | `"text"` **dentro del rectángulo** | MCP crea bound-label centrado; sin coordenadas manuales |
| Zona de fondo grande | **Sin** `text`; texto libre en esquina superior-iz | Si no, la etiqueta se centra en medio y tapa el interior |
| Flecha | `startElementId` + `endElementId` + `text` | Auto-ruta a bordes; gap **≥120px** si lleva etiqueta (si no, pisa cajas) |
| Título / nota | Texto libre suelto | Solo títulos, subtítulos, anotaciones |

- `fillStyle: "solid"` en shapes (el default hachure queda “borrador”).
- Paleta: stroke `#2563eb` / `#4ecdc4`, zonas `#eff6ff` / `#f0fdf4`, texto `#0f172a` / `#1e1e1e`, gris `#868e96`, error `#e03131` + fondo `#ffe3e3`.
- Texto ≥16 (títulos ≥20–28); shapes ≥120×60; gaps entre cajas 40–80; rejilla de 20px; ≤3–4 colores de relleno por diagrama.
- Etiquetas de flecha: ≤12 caracteres, solo si aportan; no etiquetar todas.
- Evitar flechas en diagonal que crucen otras zonas (preferir ortogonales o rejilla 2×2 con hueco central libre).
- **Texto suelto siempre con `textAlign: "left"`** (el `x` es el borde izquierdo); las etiquetas **vinculadas** se quedan en `center`.
- Guía completa: tool `excalidraw_read_diagram_guide` + skill instalada.

### Control de calidad de los diagramas

Tres scripts en `scripts/` (idempotentes; se pueden repetir):

- `node scripts/fix-fonts.mjs` — unifica `fontFamily: 3` (Cascadia) y sube a 16 px cualquier texto menor, escalando `width`/`height` en la misma proporción.
- `node scripts/fix-text-align.mjs` — pasa a `textAlign: "left"` todos los textos **sueltos** (sin `containerId`). *Por qué:* el cliente Excalidraw re-mide el texto al restaurar la escena y ancla el centrado en `element.x`, así que un `center` desplaza el texto media anchura a la izquierda (se sale de su caja y agranda el `viewBox` del SVG). Con `left` el texto empieza en `x`, igual que en los SVG aprobados del repo. Las etiquetas vinculadas a rectángulo o flecha **no se tocan** (el cliente las re-centra solo).
- `npm run check:diagrams` (`scripts/check-diagrams.mjs`) — 7 reglas: familia, tamaño ≥16, contención y aire, solapes texto↔texto, SVG >1 KB, título ≈ nombre base y paleta. **Devuelve 0 si todo está bien y 1 si hay fallos.**

**Flujo al tocar un diagrama:** editar el `.excalidraw` → re-exportar su SVG (workflow de arriba) → `npm run check:diagrams`. El checker lee las cajas renderizadas del SVG (posición del `<g>` + media anchura del `rotate`, que es la anchura real del texto), así que **sin re-exportar da falsos positivos**. Los `.tmp-*` de `public/diagrams/` son desechables: borrarlos antes de commitear.

*Pendiente:* la coordenada Y del SVG no es un traslado global (varía entre texto suelto y etiqueta vinculada), así que la contención vertical se calcula con el `y` guardado en el `.excalidraw` y la horizontal con el SVG.

### Revisión de diagramas de una unidad (checklist reutilizable)

Protocolo aplicado a la unidad de dirección IP; repetible para cualquier unidad `UXX` antes de darla por cerrada:

1. **Inventario punto a punto** — listar los diagramas de la unidad (`public/diagrams/uXX-*`, pares `.excalidraw` + `.svg`) y las referencias en su Markdown (`grep diagrams/uXX- src/content/docs/…`). De ahí salen dos listas:
   - **Huérfanos** → diagramas con 0 referencias. Decidir dónde insertarlos (tras la sección conceptual que ilustran), renderizarlos/screenshot para comprobar calidad y luego insertar.
   - **Duplicados ASCII+imagen** → bloques de código que ilustran lo mismo que un diagrama. Regla de revisión: **quitar el ASCII, dejar la imagen**. Solo se quitan los ASCII que el diagrama sustituye literalmente: los ejemplos de configuración, salidas de consola y los ASCII de detalle de subtemas (p. ej. uno por mecanismo) **se quedan**.
2. **Cobertura de la intro** — si la unidad encaja con un concepto transversal (p. ej. la capa OSI que ocupa IP en el índice de dirección IP), comprobar que el índice lo menciona; añadirlo si falta.
3. **Insertar huérfanos** — `![alt es-ES](/ApuntesRedes/diagrams/uXX-nombre.svg)` tras el párrafo/tabla correspondiente, alt explicativo en es-ES. Si el texto usa un ejemplo distinto al del diagrama (p. ej. /24 vs /26), el alt debe enlazar ambos para que no parezca una contradicción.
4. **Crear diagramas nuevos solo donde haga falta** — conceptos clave que hoy solo viven en ASCII (p. ej. NDP NS/NA y RS/RA en dirección IP). Workflow obligatorio (JSON → `add` → `screenshot` → corregir → `export` + SVG → `clear --yes`), clonando el estilo de un diagrama aprobado de la misma unidad: texto suelto encima de las cajas (no bound labels), `fontFamily: 3`, `textAlign: "left"`, título ≈ nombre base del fichero (regla 6 del checker).
5. **Verificación en este orden:**
   - `node scripts/fix-fonts.mjs` y `node scripts/fix-text-align.mjs` (solo si el checker acusa; idempotentes)
   - `npm run check:diagrams` → 0 fallos
   - `npm run check:unidad XX` → 0 fallos
   - `node scripts/check-uds.mjs` → restos 0
   - `node scripts/check-links.mjs` → OK
   - `npx astro build` → 197 páginas
   - `npm run docx` → 83 generados, 0 fallos
   - Contar `word/media/*.svg` en el DOCX de la unidad (descomprimiendo el zip): debe haber **un SVG por cada diagrama referenciado** en su Markdown.
6. **Actualizar la tabla de diagramas de esa unidad en AGENTS.md** (sección "Diagramas de la unidad … existentes"): añadir los insertados/creados y su sección `.md`.
7. **No commitear sin confirmación explícita.**

### Iconos de red

- Diccionario del proyecto: **`docs/excalidraw-icons.md`** — **los 10 iconos íntegros** de dwelle *network-topology-icons*: Computer (3 variantes), Server, Switch, Hub, Router, Client, Firewall y VPN. En JSON Excalidraw listo para copiar. Copiar el objeto, desplazar `x`/`y` del grupo, regenerar `id` si se reutiliza.
- Fuente local: **`docs/libraries/network-topology-icons.excalidrawlib`** (descarga de https://libraries.excalidraw.com/libraries/dwelle/network-topology-icons.excalidrawlib). Sirve para regenerar el diccionario o reimportar en Excalidraw.com.
- Otras librerías re-descargables: dwelle *network-elements* (5); `network-flat` corrupto (no usar).
- Regenerar el diccionario desde la `.excalidrawlib` si hace falta (script Node que vuelva cada `libraryItems` como sección `###`).

### Librerías Excalidraw (`docs/libraries/` + `scripts/lib-add.mjs`)

Catálogo local de `.excalidrawlib` del catálogo oficial (https://libraries.excalidraw.com), para dar por tierra a los diagramas sin teclear cajas a mano:

| Fichero | Items | Formato | Uso principal |
|---|---:|---|---|
| `network-topology-icons.excalidrawlib` | 10 | v2 | **Redes**: router, switch, hub, firewall, VPN, servidor, cliente, ordenadores 3D |
| `algorithms-data-structures-arrays-matrices-trees.excalidrawlib` | 22 | v2 | Algoritmos / EDA: arrays, listas, tablas hash, árboles |
| `decision-flow-control.excalidrawlib` | 8 | v1 | Flujos: rombos de condición sí/no |
| `software-architecture.excalidrawlib` | 7 | v1 | Arquitectura: caché, BD, cliente/servidor, pipeline |
| `uml-er.excalidrawlib` | 21 | v1 | UML y ER: clases, relaciones, cardinalidad |
| `programming-icons.excalidrawlib` | 65 | v2 | Iconos de lenguajes y tipos de fichero |
| `it-logos.excalidrawlib` | 31 | v2 | Logos IT: Docker, Kubernetes, GitLab, Python… |
| `graphs.excalidrawlib` | 12 | v1 | Grafos clásicos (Petersen, bipartitos…) |
| `stick-figures.excalidrawlib` | 9 | v2 | Personajes para actores y escenas |

**El canvas del MCP no carga `.excalidrawlib` directamente;** usar el helper `scripts/lib-add.mjs`, que extrae los items (v2 `libraryItems` y v1 `library`), los normaliza (escala a `--width` px, regenera ids/grupos/bindings) y los emite como batch JSON para `add -`:

```bash
# Catálogo de una librería (índice, tamaño, nº de elementos, etiqueta)
node scripts/lib-add.mjs --list docs/libraries/network-topology-icons.excalidrawlib

# Insertar items concretos (ej.: router=8, firewall=4, cliente=9) en el lienzo
node scripts/lib-add.mjs docs/libraries/network-topology-icons.excalidrawlib 8 4 9 \
  | npx -y mcp-excalidraw-server add -
```

- Tras insertar, recolocar con `update`/`arrange` y aplicar la **paleta del proyecto** (los items vienen con los colores de su autor).
- Los items insertados se fusionan en la escena: regenerar ids si se reutilizan en varios diagramas.
- Para reimportar en el navegador (excalidraw.com o el canvas local): menú de librería → «Open», o arrastrar el `.excalidrawlib`.
- Fuente y licencia de cada pack: `https://libraries.excalidraw.com/libraries/<autor>/<nombre>.excalidrawlib` (guidelines de `excalidraw/excalidraw-libraries`; respeta la atribución del autor en material público).

### Inserción en Markdown

```markdown
![Título descriptivo en es-ES](/ApuntesRedes/diagrams/u01-nombre.svg)
```

- Alt en español de España, tono profesor FP.
- Tras la sección conceptual correspondiente del `.md`.
- La fuente `.excalidraw` queda al lado del SVG en `public/diagrams/` para reeditar.

### Diagramas de la introducción existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u01-4-piezas` | `01-que-es-una-red.md` · Las 4 piezas | Topología real: Finales → Medio → Interconexión; **4. Protocolos abajo** (base) + pie con analogía del barrio |
| `u01-escalera-ping` | `07-metodo-diagnostico.md` · Escalera del Ping | 5 peldaños 0–4 de abajo arriba + caja roja de avería |
| `u01-mapa-curso` | `10-mapa-del-curso.md` · 12 etapas | 2 bandas de cuatrimestre, las etapas del curso con flechas |

### Diagramas de la unidad de medios y cableado existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u02-tres-medios` | `01-medios-de-transmision.md` · Los tres medios | Cob re, fibra y aire con sus características |
| `u02-anatomia-utp` | `02-cable-utp.md` · Anatomía UTP | Funda, 4 pares trenzados, colores T568B |
| `u02-pinout-t568` | `03-directo-cruzado-consola.md` · Pinout T568B | Orden de los 8 hilos en el RJ45 |
| `u02-crimpado-pasos` | `04-crimpado-y-comprobacion.md` · Crimpado paso a paso | 6 pasos T568B + error típico de funda |
| `u02-fibra-smf-mmf` | `05-fibra-optica.md` · SMF vs MMF | Núcleo, fuente, distancia y coste |
| `u02-atenuacion-crosstalk` | `06-conceptos-fisicos.md` · Atenuación y diafonía | Señal que se debilita + NEXT/FEXT |
| `u02-recorrido-senal` | `07-cableado-estructurado.md` · Recorrido de la señal | PC → latiguillo → keystone → horizontal → patch panel → switch |
| `u02-topologia-punto-a-punto` | `08-topologias-de-red.md` · Punto a punto | Dos dispositivos con un único enlace |
| `u02-topologia-bus` | `08-topologias-de-red.md` · Bus | Cable central con todos los dispositivos enganchados |
| `u02-topologia-anillo` | `08-topologias-de-red.md` · Anillo | Circuitos cerrado sin extremos |
| `u02-topologia-estrella` | `08-topologias-de-red.md` · Estrella | Cada equipo con su cable al switch central |
| `u02-topologia-malla` | `08-topologias-de-red.md` · Malla | Enlaces directos y caminos alternativos |
| `u02-topologia-hibrida` | `08-topologias-de-red.md` · Híbrida | Estrellas de acceso bajo un core jerárquico |

### Diagramas de la unidad de capa de enlace existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u03-modelo-osi` | `01-modelo-osi.md` · Modelo OSI | 7 capas apiladas, marca "AQUÍ ESTAMOS" en 1–2, nota TCP/IP |
| `u03-estructura-mac` | `02-direcciones-mac.md` · Cómo se escribe una MAC | OUI + NIC en 48 bits y bits I/G y U/L |
| `u03-unicast-multicast-broadcast` | `02-direcciones-mac.md` · Unicast, multicast y broadcast | Una tarjeta / el grupo / todas, según el bit I/G |
| `u03-trama-ethernet` | `03-trama-ethernet.md` · Trama Ethernet II | MACs, EtherType, payload, FCS |
| `u03-flujo-encapsulacion` | `04-encapsulacion.md` · Las muñecas rusas | Datos → segmento → paquete → trama → bits |
| `u03-viaje-macs` | `04-encapsulacion.md` · Un viaje de verdad | PC → router → servidor: MACs por salto, IP intacta |
| — | `05-cierre.md` | Cierre práctico: sin diagrama (actividades, no conceptos) |

### Diagramas de la unidad de dirección IP existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u04-cabecera-ipv4` | `01-estructura-ipv4.md` · Cabecera | Campos clave de la cabecera IPv4 (ver, IHL, TTL, protocolo, direcciones) |
| `u04-fragmentacion` | `01-estructura-ipv4.md` · Fragmentación y MTU | Paquete 4000 B → 3 fragmentos (1480+1480+1040) con MF/offset |
| `u04-arp` | `01-estructura-ipv4.md` · Flujo ARP | Descubrimiento de MAC en la capa 2 antes del envío IP (PC → broadcast → unicast respuesta) |
| `u04-mascara-bits` | `05-mascaras-y-cidr.md` · Máscara a nivel de bits | Ejemplo /26: 26 bits de red, 6 de host, rango útil y broadcast |
| `u04-subnetting-bloque` | `06-subnetting-paso-a-paso.md` · Bloque de subredes | Cómo se reparte un bloque mayor en subredes (paso 4) |
| `u04-dora` | `07-dhcp.md` · DORA | Secuencia Discover → Offer → Request → ACK (PC ↔ servidor) |
| `u04-ndp-ns-na` | `11-icmpv6-y-ndp.md` · NS/NA | Neighbor Solicitation (multicast solicited-node) → Neighbor Advertisement unicast con MAC |
| `u04-ndp-rs-ra` | `11-icmpv6-y-ndp.md` · RS/RA | Router Solicitation al encender → Router Advertisement con prefijo, flags M/O y RDNSS |
| `u04-transicion` | `12-mecanismos-de-transicion.md` · Visión general | Los tres mecanismos de transición IPv4↔IPv6 en un mapa (Dual Stack, túnel y NAT64/DNS64); los ASCII de detalle y el parche CG-NAT se quedan en el texto |

### Diagramas de la unidad de switching existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u05-hub-vs-switch` | `01-que-es-un-switch.md` · Switch vs hub | Inundación del hub frente a reenvío selectivo del switch |
| `u05-aprendizaje-mac` | `02-aprendizaje-mac.md` · Aprendizaje | Las 2 primeras tramas: inunda por desconocida, reenvía unicast al conocerla |
| `u05-dominios-colision` | `03-dominios-colision-broadcast.md` · Dominios de colisión | Hub (1 dominio compartido) frente a switch (1 por puerto) |
| `u05-tormenta-broadcast` | `04-tormenta-de-broadcast.md` · Bucle y tormenta | Bucle de dos caminos con la circulación numerada (1·3·5 / 2·4·6) |
| `u05-stp-fisica-logica` | `04-tormenta-de-broadcast.md` · La solución: STP **y** `05-stp-fundamentos.md` · Qué hace STP | Red física (2 caminos) vs red lógica con puerto bloqueado — **mismo SVG referenciado en dos páginas** |
| `u05-roles-stp` | `06-puertos-y-estados-stp.md` · Roles | Root bridge con todos DP, no-root con RP y AP bloqueado |
| `u05-estados-puerto` | `06-puertos-y-estados-stp.md` · Estados | Timeline Blocking → Listening → Learning → Forwarding (20/15/15 s) |
| `u05-vlan-dominios` | `08-que-es-una-vlan.md` · Dominio de broadcast | Switch plano (1 dominio) frente a 3 VLANs en el mismo switch físico |

### Diagramas de la unidad de trunking e inter-VLAN existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u06-trunk-8021q` | `01-trunks-y-8021q.md` · ¿Qué es un trunk? | Dos switches con trunk bidireccional 802.1Q llevando las VLANs 10/20/30 etiquetadas; la native cruza sin etiqueta |
| `u06-native-mismatch` | `01-trunks-y-8021q.md` · El problema clásico | Switch A (native 99) manda una trama sin etiqueta y Switch B (native 1) la entrega en la VLAN equivocada |
| `u06-escenario-departamental` | `02-configuracion-y-verificacion.md` · El escenario departamental | Router con subinterfaces 10/20 + trunk a Switch1, trunk a Switch2 y 4 PCs (VLANs 10/20) |
| `u06-router-on-a-stick` | `03-inter-vlan-routing.md` · Por qué las VLANs "no se ven" | Router con subinterfaz por VLAN (`.10`/`.20`/`.30`) conectado al switch por trunk, con PCs de Ventas y RRHH |
| `u06-pvlan` | `06-seguridad-en-vlans.md` · PVLAN | Gateway promiscuous arriba y tres clientes isolated que solo ven al gateway, nunca entre sí |
| `u06-double-tagging` | `06-seguridad-en-vlans.md` · VLAN hopping | Atacante → Switch 1 (quita la etiqueta exterior) → Switch 2 → objetivo en la VLAN 20 |
| `u06-dhcp-relay` | `07-dhcp-por-vlan.md` · DHCP relay | PC VLAN 10 → router (ip helper-address, unicast) → servidor VLAN 30, con DORA completo |

### Diagramas de la unidad de servicios de red existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u04-dora` | `02-dhcp.md` · DORA | Secuencia Discover → Offer → Request → ACK (PC ↔ servidor) — **reutilizado de dirección IP** |
| `u07-dependencias` | `01-por-que-servicios.md` · La dependencia entre servicios | Cadena DHCP → DNS → NTP: cada servicio necesita al siguiente (da la IP, mide la hora, se descubre por nombre) |
| `u07-lease-timeline` | `02-dhcp.md` · Ciclo de vida del lease | Barra 0–100 %: uso normal, T1 (50 %) renueva, T2 (87,5 %) rebroadcast y expiración |
| `u07-dhcp-relay` | `03-dhcp-cisco.md` · Agente de reenvío | CLIENTE → ROUTER SUCURSAL (broadcast → unicast con helper) → SERVIDOR 10.0.0.5, DISCOVER/OFFER hasta el ACK |
| `u07-dns-jerarquia` | `04-dns.md` · La jerarquía | Árbol raíz → `.es` → `ejemplo.es` → `www.ejemplo.es` con delegación en cadena |
| `u07-resolucion-dns` | `04-dns.md` · Resolución recursiva vs iterativa | El PC hace una sola consulta recursiva al resolver y este recorre la jerarquía (raíz → TLD → autoritativo) de forma iterativa |
| `u07-zona-dns` | `05-registros-dns.md` · Anatomía de una zona | Zona `empresa.local` con cabecera SOA/NS y los registros de servicio (A, CNAME, MX) debajo |
| `u07-ntp-strata` | `06-ntp.md` · Strata | Cadena Stratum 0 (GPS) → 1 → 2 (pool) → 3 (router) → clientes |
| `u07-diseno-ntp` | `07-ntp-cisco.md` · Diseño interno | Router CORE con `ntp master 3` → switches y router de sucursal con `ntp server`, PCs vía DHCP (opción 42) |
| `u07-escalera-servicio` | `08-diagnostico-servicios.md` · La escalera del servicio | 5 peldaños: DHCP → gateway → Internet por IP → DNS → NTP (patrón de la escalera del ping) |

### Diagramas de la unidad de enrutamiento estático existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u08-secuencia-arranque` | `01-componentes-del-router.md` · Secuencia de arranque | POST → Boot ROM/ROMMON → carga IOS (Flash/TFTP) → carga startup-config (NVRAM/setup mode) |
| `u08-topologia-r1-r2` | `03-rutas-estaticas.md` · La topología de cabecera | R1 con LAN 192.168.1.0/24, enlace WAN 10.0.0.0/30 y R2 con LAN 192.168.2.0/24 y salida a Internet |
| `u08-decision-router` | `05-como-decide-el-router.md` · El viaje de un paquete | Cascada de decisiones: red conectada → ruta en tabla → ruta por defecto → descarte con ICMP unreachable |

### Diagramas de la unidad de OSPF existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u09-igp-egp` | `01-intro-y-protocolos.md` · IGP frente a EGP | Autónomos internos (RIP, OSPF, IS-IS) frente a BGP entre AS; la flecha EGP va de R2 al router del ISP |
| `u09-areas-ospf` | `02-areas-y-tipos-de-routers.md` · Áreas OSPF | Backbone área 0 con ABR (R2) y ASBR (R0) conectado a la red externa 172.16.0.0/16; áreas 1 y 2 con routers internos |
| `u09-dr-bdr` | `03-drdbs-y-vecinos.md` · DR y BDR | Elección de DR/BDR en una red multiacceso y relación con los demás routers |
| `u09-coste-ruta` | `04-metrica-y-convergencia.md` · Coste y convergencia | Coste de ancho de banda y recálculo de LSAs al caer un enlace |
| `u09-escalera-ospf` | `08-diagnostico-ospf.md` · La escalera del diagnóstico | 5 peldaños de comprobación: neighbor → adjacency → LSDB → SPF → forwarding |

### Diagramas de la unidad de NAT y PAT existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u10-que-es-nat` | `01-que-es-nat.md` · Qué es NAT | PC con IP privada 192.168.1.10, router NAT con IP pública 83.45.12.78 y destino 8.8.8.8 |
| `u10-pat-flujo` | `04-pat-y-puertos.md` · Flujos PAT y traducción de puertos | Dos PCs (54321) con el mismo puerto origen traducidos a 60001 y 60002 hacia el mismo servidor |
| `u10-nat-destino` | `05-nat-estatico-y-destino.md` · NAT de destino | Servidor con IP pública 83.45.12.80 accesible desde Internet vía NAT de destino al 192.168.1.20 |

### Diagramas de la unidad de ACL existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u11-flujo-acl` | `02-flujo-evaluacion-acl.md` · Evaluación de una ACL | Evaluación línea a línea de arriba abajo con deny implícito al final |
| `u11-colocacion-acl` | `03-colocacion-y-numeracion.md` · Dónde colocar la ACL | Marcas A (cerca del origen) y B (cerca del destino) sobre la ruta de un paquete |

### Diagramas de la unidad de redes inalámbricas existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u12-ess-roaming` | `01-que-es-una-wlan.md` · Topología ESS y roaming | Un solo SSID "Empresa" con 3 APs (BSSID ...:01/02/03, canales 1/6/11) y clientes con roaming entre celdas |
| `u12-antenas-patron` | `02-medios-inalambricos.md` · Tipos de antena | Donut omnidireccional 360° alrededor del AP frente al haz direccional concentrado en el objetivo |
| `u12-cobertura-canales` | `03-planificacion-canales.md` · Cobertura y canales | 6 aulas en dos filas con AP-1 ch1, AP-2 ch6 y AP-3 ch11, celdas grandes solapadas ~15-20 % en el pasillo |
| `u12-ssid-vlan` | `05-seguridad-wlan.md` · SSID y VLAN | AP solo puente → switch 802.1Q → VLAN 10 CORP (802.1X + RADIUS) y VLAN 99 INVITADOS |
| `u12-capwap-wlc` | `07-aps-y-wlc.md` · AP lightweight y WLC | AP ligero (solo radio) + túnel CAPWAP al WLC (cerebro: SSIDs, VLANs, RRM, roaming, 802.1X) |

### Diagramas de la unidad de alta disponibilidad existentes

| Fichero | Sección `.md` | Contenido |
|---|---|---|
| `u13-redundancia-capas` | `01-disponibilidad-y-spofs.md` · Redundancia por capas | Redundancia de enlace, de equipo (apilado) y de ruta (FHRP) frente al punto único de fallo |
| `u13-stp-failover` | `02-stp-redundancia.md` · La redundancia en acción | Diamante Dist-1/2 + Acceso-A/B con el enlace Dist-2 ↔ Acceso-B bloqueado (dashed rojo) y el resto de caminos activos |
| `u13-etherchannel` | `03-etherchannel.md` · Etherchannel | Agregación de 2 enlaces físicos en 1 lógico (Po1) con LACP activo/activo |
| `u13-stacking` | `04-stacking.md` · Stacking | SW-1 (master) y SW-2/SW-3 (members) unidos en anillo stack: un solo sistema lógico |
| `u13-fhrp` | `05-fhrp.md` · FHRP y VRRP **y** `06-hsrp-cisco.md` · Escenario base | R1 activo (192.168.1.2) + R2 respaldo (192.168.1.3) con IP virtual 192.168.1.1 y MAC 0000.0c07.ac01 — **mismo SVG referenciado en dos páginas** |

### Fotos stock (criterio por unidad)

Las fotos **solo proceden cuando ilustran un objeto físico real** que el alumno debe reconocer (cable, conector, herramienta, panel, rack, AP…). **No** se usan para conceptos abstractos (subnetting, STP, OSPF, NAT, ACL, VLAN lógica…): ahí manda el diagrama Excalidraw o el esquema en código.

- Fuentes: **Pexels** o **Unsplash** (uso libre; no exigen atribución, pero se cita origen en esta tabla).
- Destino: `public/photos/uXX-nombre.jpg` (jpg, ~1260 px de ancho).
- Inserción: `![alt es-ES](/ApuntesRedes/photos/uXX-nombre.jpg)` junto a la sección conceptual; alt en español de España.
- **De momento solo la unidad de medios y cableado tiene fotos** (4, en los puntos 02, 04, 05 y 07). **La unidad de dirección IP no lleva fotos stock** (todo es abstracto: subnetting, DORA, cabecenas…). Al ampliar otra unidad, evaluar caso a caso con la regla de arriba y no saturar: 1–2 fotos por página como máximo. **Los boletines nunca llevan fotos ni diagramas** (ver ⚠️ Notas, punto 6).

| Fichero | `.md` | Muestra | Origen |
|---|---|---|---|
| `u02-cable-utp` | `02-cable-utp.md` | Cable UTP con RJ45 | Pexels |
| `u02-rj45` | `04-crimpado-y-comprobacion.md` | Conector RJ45 | Pexels |
| `u02-fibra-conectores` | `05-fibra-optica.md` | Conectores de fibra | Pexels |
| `u02-patch-panel` | `07-cableado-estructurado.md` | Patch panel etiquetado | Pexels |

### CLI útil

```bash
npx -y mcp-excalidraw-server status
npx -y mcp-excalidraw-server add archivo.json
npx -y mcp-excalidraw-server describe
npx -y mcp-excalidraw-server screenshot --out captura.png
npx -y mcp-excalidraw-server export --out public/diagrams/x.excalidraw
npx -y mcp-excalidraw-server clear --yes
npx -y mcp-excalidraw-server install-skill --dir <skills-root>
```

---

## 🤝 Traspaso entre sesiones

El estado de los trabajos en curso (revisión de diagramas, pendientes, workflow) vive en **`HANDSOFF.md`**, en la raíz del proyecto. Sustituye al antiguo `planaseguir.txt`: al retomar el proyecto, leer `HANDSOFF.md` antes de tocar nada y actualizarlo al cerrar la sesión. No crear otro fichero de seguimiento.

---

## 🚀 Comandos

```bash
npm run dev       # Servidor local
npm run build     # Build producción
npm run preview   # Previsualizar build
npm run pdf       # Generar PDFs
npm run pdf:local # Generar PDF desde localhost
npm run epub      # Generar EPUB
npm run docx      # Generar DOCX por unidad → docx/
npm run export    # PDF + EPUB + DOCX
npm run diagrams  # Generar diagramas con D2 (Terrastruct)
npm run check:diagrams  # Calidad de los diagramas Excalidraw (7 reglas)
npm run check:unidad    # Estructura de una unidad: secciones, enlaces, pie, boletines (usa: npm run check:unidad 03 | all)
node scripts/fix-fonts.mjs       # Unificar fuente Cascadia y tamaño mínimo 16
node scripts/fix-text-align.mjs  # Textos sueltos a textAlign left
npx astro build   # Solo Astro (si D2 NO está instalado; npm run build ejecuta diagrams antes)
```

---

## 🌐 URLs

- **Repositorio:** https://github.com/sergarb1/ApuntesRedes
- **GitHub Pages:** https://sergarb1.github.io/ApuntesRedes/
- **Base path:** `/ApuntesRedes` (configurado en `astro.config.mjs`)

---

## ⚠️ Notas importantes para el agente

1. **NO crear versiones en valenciano** — Solo castellano.
2. **NO modificar `astro.config.mjs`** a menos que sea necesario para nuevas secciones.
3. **Siempre mantener las secciones obligatorias** — cada unidad debe tener todas las secciones enumeradas arriba.
4. **Los ejercicios SIEMPRE con solución** en `<details>`.
5. **Laboratorios SIEMPRE con fallo intencionado** — el 80% práctico es obligatorio.
6. **Los boletines siguen el patrón:** `inicial` (fácil) y `avanzado` (difícil), cada uno con su `-resuelto`, en `src/content/docs/boletines/` con nombre `boletin-UXX-inicial(-resuelto).md` / `boletin-UXX-avanzado(-resuelto).md`. **Son texto puro por diseño: NO llevan diagramas ni fotos** (mismo criterio en las 70 hojas del curso; pegar el diagrama de la unidad bajo un ejercicio de recall regalaría la respuesta). La unidad de dirección IP tiene además la variante `boletin-U04-ipv6-*`. Capa de enlace, dirección IP, trunking/inter-VLAN, servicios de red, enrutamiento estático, OSPF (una sola área) y ACL tienen además la variante **`boletin-U03-packettracer-*` / `boletin-U04-packettracer-*` / `boletin-U06-packettracer-*` / `boletin-U07-packettracer-*` / `boletin-U08-packettracer-*` / `boletin-U09-packettracer-*` / `boletin-U11-packettracer-*`**: práctica guiada de nivel único (no es el par inicial/avanzado), 8 micro-prácticas + resuelto 1:1; se enlaza en el sidebar como grupo "· Packet Tracer" y en los índices de cada unidad.
7. **El CSS no debe romperse** — probar con `npm run build` después de cambios.
8. **CI/CD en rama `main`**.
9. **Puppeteer** instalado para PDFs, pero con `PUPPETEER_SKIP_DOWNLOAD=true` en CI. En local, si la versión cacheada de Chrome falla, se usa el Chrome del sistema con `PUPPETEER_EXECUTABLE_PATH="C:\Program Files\Google\Chrome\Application\chrome.exe"`.
10. **D2 (Terrastruct)** para diagramas — script en `scripts/generate-diagrams.mjs`, ejecuta D2 antes del build. Referenciar en `.mdx` como `/ApuntesRedes/diagrams/nombre.svg`. Requiere D2 CLI instalado.
11. **El build ejecuta `npm run build` que genera diagramas automáticamente** (prependido en el script).
12. **PDF** se genera con `starlight-to-pdf` — un único PDF con todas las unidades y portada. Ver `scripts/pdf-*.html`.
13. **EPUB** se genera con Pandoc — `scripts/generate-epub.ps1` + `scripts/epub.css`. El script reescribe las rutas `/ApuntesRedes/diagrams/` → `public/diagrams/` para que Pandoc encuentre los SVGs.
14. **DOCX por unidad** — `scripts/generate-docx.mjs` (`npm run docx`, requiere Pandoc CLI en PATH). Crea `docx/<unidad>/` con un `.docx` de la unidad completa y un `.docx` suelto por cada boletín (incl. `-resuelto` y variantes `U04-ipv6-*` y `U03/U04/U06/U07/U08/U09/U11-packettracer-*`). **Sí va al repo** (no está en `.gitignore`). Tras editar contenido de unidades o boletines, regenerar con `npm run docx` y commitear los DOCX juntos. Mismas reescrituras de rutas que el EPUB (`/ApuntesRedes/…` → `public/…` para diagrams/photos).
14b. **Pandoc 3.11** instalado en local con winget (`winget upgrade JohnMacFarlane.Pandoc`). Tras actualizar, refrescar el PATH de la shell (`$env:Path = [System.Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [System.Environment]::GetEnvironmentVariable('Path','User')`) o abrir una terminal nueva.
15. **Lenguaje es-ES obligatorio** — todo texto nuevo o editado cumple la sección 🗣️ Requisito lingüístico; hacer la comprobación lingüística antes de cerrar.
15. **Excalidraw** — MCP + skill instalados; **recomendado reinstalar/actualizar la skill** si se cambia de entorno (`install-skill --dir …`); seguir workflow y reglas de la sección 📊; verificar con screenshot antes de exportar; NO subir sin comprobar solapes.
16. **D2 puede no estar instalado** — en local usar `npx astro build` para validar Markdown/CSS sin fallar por D2; `npm run build` solo si hay D2 CLI.
17. **Antes de un diagrama Excalidraw nuevo:** leer `excalidraw-skill/SKILL.md` + `excalidraw_read_diagram_guide`; comprobar `npx -y mcp-excalidraw-server status` y pestaña abierta; iconos en `docs/excalidraw-icons.md`.
18. **Tras editar un diagrama:** re-exportar su `.excalidraw` **y** su SVG y pasar `npm run check:diagrams` (el checker lee el SVG, así que sin re-exportar acusa fallos falsos). Borrar los `.tmp-*` de `public/diagrams/` antes de commitear. Ver sección 📊 *Control de calidad de los diagramas*.

---

## 🧪 Checklist para nueva unidad

- [ ] Frontmatter (title, description con emoji)
- [ ] Sin números de unidad en prosa ni títulos (`node scripts/check-uds.mjs`)
- [ ] `npm run check:unidad <unidad>` sin FALLOs
- [ ] 🗺️ Ruta del paquete actualizada
- [ ] 📚 Contenidos listados
- [ ] ⭐ Sé el Paquete con 2-3 opciones
- [ ] 🔥 Fireside Chat entre dos conceptos
- [ ] 🕵️ ¿Quién Soy? (3-4 adivinanzas)
- [ ] 🤬 CONRAD VS EL MUNDO
- [ ] ⚡ Laboratorio de tortura (con fallo intencionado)
- [ ] 🧠 Atrévete a pensar (3-4 ejercicios)
- [ ] 🧩 Crucigrama de bits
- [ ] 💬 Entrevista de trabajo (3-5 preguntas)
- [ ] 🤷 No hay preguntas tontas (2-3 preguntas)
- [ ] 🎬 Poscréditos (con PRÓXIMAMENTE)
- [ ] ✅ CEs cubiertos (tabla)
- [ ] Sidebar actualizado en `astro.config.mjs`
- [ ] 🗣️ Comprobación lingüística es-ES superada (sección Requisito lingüístico)
- [ ] `npm run build` exitoso (o `npx astro build` si no hay D2)
- [ ] Boletín creado (inicial + avanzado + resueltos; o variante `packettracer`/`ipv6` si aplica)
- [ ] (Opcional) Diagrama Excalidraw: screenshot limpio → SVG en `public/diagrams/` + `![alt](/ApuntesRedes/diagrams/…)` en el `.md`
