# HANDSOFF.md — Traspaso entre sesiones

Documento de continuidad del proyecto **Apuntes PAR**. Sustituye al antiguo
`planaseguir.txt`: al retomar el trabajo, leer esto primero y actualizarlo al
cerrar la sesión. Las convenciones permanentes (estructura de las unidades,
estilo, idioma es-ES, reglas de diagramas) viven en `AGENTS.md`; aquí solo va
el estado del trabajo.

- **Último estado:** punto nuevo de **VPN en la unidad de seguridad**
  (`11-acl-seguridad/06-vpn.md`, cierre renumerado a 07); revisión de
  diagramas UD01–UD13; tres boletines Packet Tracer (enrutamiento estático,
  OSPF y ACL) y ajustes en la unidad de traducción de direcciones.
- **Autoría:** solo Sergi Garcia Barea. Sin otros contribuidores y sin
  atribución a Codebuff/Freebuff en commits ni documentación (ver `AGENTS.md`).

## Qué se estaba haciendo

Revisar las **imágenes (diagramas Excalidraw)** de cada unidad siguiendo el
protocolo de `AGENTS.md` § «Revisión de diagramas de una unidad (checklist
reutilizable)»: inventario → huérfanos → duplicados ASCII → crear diagramas
solo donde aporten → verificar → actualizar la tabla de `AGENTS.md` → commit
solo con confirmación explícita.

## Hecho

- **UD01–UD04:** revisadas y con sus diagramas insertados.
- **UD05/06/07:** 5 diagramas nuevos (`u06-trunk-8021q`,
  `u06-router-on-a-stick`, `u07-dns-jerarquia`, `u07-ntp-strata`,
  `u07-escalera-servicio`), reutilización de `u04-dora` y 6 bloques ASCII
  sustituidos.
- **UD08:** `u08-secuencia-arranque`, `u08-topologia-r1-r2` y
  `u08-decision-router` creados y ASCII sustituido en los puntos 01, 03 y 05.
  **Repaso estético posterior:** routers dibujados como círculos, etiqueta del
  enlace WAN en una pastilla separada de la flecha, etiquetas `sí`/`no` fuera
  de las flechas, texto teal oscurecido a `#0f766e` para que se lea y flechas
  con punta limpia.
- **UD09–UD13:** 20 diagramas (`u09` ×5, `u10` ×3, `u11` ×2, `u12` ×5,
  `u13` ×5) y sus sustituciones de ASCII. **Repaso estético posterior:** texto
  por encima de las cajas (había etiquetas tapadas por el orden de capas, p. ej.
  NAT y FHRP), etiquetas `sí`/`no`, costes OSPF, `FULL`, `HSRP`, `Po1` y
  `roaming` fuera de las flechas, notas largas ajustadas al ancho del lienzo y
  `viewBox` ampliado para que nada se corte. Se añadió el rótulo que faltaba en
  la caja de clientes de FHRP y se separaron las dos flechas de PAT y de
  EtherChannel que se dibujaban superpuestas.
- **UD07–13, tanda extra:** `u07-dependencias`, `u07-lease-timeline`,
  `u07-dhcp-relay`, `u12-antenas-patron`, `u13-stp-failover`; `06-hsrp-cisco`
  reutiliza `u13-fhrp`.

### Boletines y contenido (sesión posterior)

- **VPN (UD11):** nuevo punto `06-vpn.md` («la frontera cifrada»): concepto
  de túnel cifrado, site-to-site vs acceso remoto, pilares
  confidencialidad/integridad/autenticación, IPsec/SSL/WireGuard a nivel idea,
  qué NO oculta la VPN y tabla ACL/firewall/VPN. El cierre pasó de 06 a 07
  (fichero, sidebar, índice, pies de navegación, objetivo y tabla de CEs
  apuntan al laboratorio en el punto 7). Trazos: NAT-T en U10 enlaza al punto,
  FAQ de cifrado del cierre de U11 enlaza, entrada **VPN** en el glosario de
  la introducción y pregunta 6 de entrevista sobre ACL vs VPN. Sin CEs
  oficiales de VPN (igual que HA). Verificado: check:unidad 11, check-uds,
  check-links, astro build (198 páginas); export completo (docx 83/0, EPUB y
  PDF regenerados con `pdf:local` + Chrome del sistema).


- **Boletines Packet Tracer de enrutamiento estático, OSPF y ACL:** creados
  `boletin-U08-packettracer(-resuelto)`, `boletin-U09-packettracer(-resuelto)` y
  `boletin-U11-packettracer(-resuelto)`. Ocho micro-prácticas y tres fallos
  intencionados por boletín, en el mismo formato que los PT anteriores:
  rutas estáticas y flotantes con ISP; OSPF de una sola área con el ISP
  simulado por `Loopback0` en `8.8.8.8/32`; ACL estándar, extendida y nombrada,
  VTY con `access-class` y port security. Enlazados en el bloque de boletines
  de cada índice y en el grupo «· Packet Tracer» del sidebar. Los comandos son
  IOS estándar, **sin ejecutar en Packet Tracer real**.
- **Unidad de traducción de direcciones:** título cambiado de «NAT y PAT» a
  «Traducción de direcciones: NAT y PAT» en frontmatter, sidebar, breadcrumbs
  de los 9 puntos, mapa del curso, portada, README y `AGENTS.md`.
- **CG-NAT:** sección nueva «📡 CG-NAT: el PAT del operador» en el punto 2
  (`100.64.0.0/10` de RFC 6598, NAT444 y la pérdida del *port forwarding*) y
  fila propia en la tabla de problemas del punto 7.
- **Revisión visual de los diagramas UD08–UD13** (23 SVG renderizados y
  revisados). Corregidos 7: `u09-igp-egp` (la flecha EGP une R2 con el router
  del ISP), `u09-areas-ospf` (caja de red externa conectada a R0 ASBR y nota
  ampliada), `u12-cobertura-canales` (celdas grandes que se solapan ~17 % en
  el pasillo y cubren las 6 aulas, con las aulas y el rótulo del pasillo por
  encima), `u12-capwap-wlc` (WLC y red cableada separados del AP para que
  respire el rótulo del túnel), `u13-stacking` (fuera los dos «acceso»
  sobrantes, título/subtítulo centrados y nota sin salto roto),
  `u13-redundancia-capas` («EtherChannel» pasa a ser etiqueta de capa a la
  izquierda) y `u13-stp-failover` (fuera el enlace sobrante Acceso-A ↔
  Acceso-B y su etiqueta). SVG regenerados con `render` offline del MCP y
  `check:diagrams` en 0 fallos. Resto de diagramas UD08–UD13 correctos.

## Pendiente (candidatos ya identificados)

No son urgentes: decidir caso a caso antes de crear nada.

1. UD03 `03-capa-de-enlace/03-trama-ethernet.md` — quitar el ASCII que replica
   literalmente `u03-trama-ethernet`.
2. `u04-anatomia-ip` → `04-direccionamiento-ip/01-estructura-ipv4.md`
   (32 bits = 4 octetos; no confundir con `u04-cabecera-ipv4`).
3. `u04-anycast` → `04-direccionamiento-ip/09-tipos-de-direcciones.md`.
4. `u06-trama-8021q` → `06-trunking-inter-vlan/01-trunks-y-8021q.md`
   (TPID 0x8100, PRI 3 bits, VLAN ID 12 bits).
5. `u05-router-broadcast` → `05-switching/03-dominios-colision-broadcast.md`.
6. `u05-bpduguard` → `05-switching/07-rstp-y-portfast.md`.
7. Coherencia en `07-servicios-red/01-por-que-servicios.md`: la cadena del
   diagrama es horizontal, así que el texto debe hablar del «primer eslabón
   (DHCP)» y no de «abajo/encima».
8. Regenerar PDF y EPUB (`npm run pdf` / `npm run epub`): siguen con el título
   antiguo de la unidad de traducción y no incluyen la sección de CG-NAT.
9. Probar los tres boletines PT en Packet Tracer real y corregir lo que falle.

Se descartó convertir a diagrama: pesos de bit (04/02), sumarización (04/03),
conteos de examen (05/03), cabeceras de laboratorio (06/02, 09/04), relay de
06/07 (las IP chocarían con `u07-dhcp-relay`), 10/03, 10/08 y 12/08.

## Workflow de los diagramas

El MCP `mcp-excalidraw-server` necesita la pestaña del lienzo abierta
(`http://127.0.0.1:3000`, o `EXPRESS_SERVER_URL` si se usa otro puerto). Si no
está disponible, se puede regenerar el `.svg` sin servidor con el render
headless del propio paquete (incrusta la fuente Cascadia):
`node ~/.npm/_npx/<hash>/node_modules/mcp-excalidraw-server/dist/bin.js render public/diagrams/x.excalidraw --out public/diagrams/x.svg`.
También se puede escribir el par `.excalidraw` + `.svg` con un script de Node
que emita la misma geometría; **nunca** usar `import-scene` para reimportar
(degrada el SVG).

Pasos por diagrama:

1. JSON de elementos → `npx -y mcp-excalidraw-server add fichero.json`
   (o un script que escriba el `.excalidraw` y el SVG a la vez).
2. `describe` + `screenshot` → revisar el PNG y corregir solapes y textos
   truncados.
3. Exportar `.excalidraw` y el `.svg` en `public/diagrams/`.
4. `clear --yes` antes del siguiente diagrama; no paralelizar
   clear/import/export.
5. `node scripts/fix-fonts.mjs && node scripts/fix-text-align.mjs` (si tocan el
   `.excalidraw`, rehacer el SVG).
6. `npm run check:diagrams` → 0 fallos.

Reglas de diseño que no se rompen: `fontFamily: 3`, texto ≥16 (títulos 20–28),
`fillStyle: solid`, paleta azul `#2563eb` / teal `#4ecdc4` / rojo `#e03131`
(fondos `#eff6ff`, `#f0fdf4`, `#ffe3e3`, `#f8f9fa`), texto teal legible en
`#0f766e`, cajas ≥120×60, separación 40–80 px, rejilla de 20 px, texto suelto
con `textAlign: left` y etiquetas vinculadas centradas, flechas con
`startElementId`/`endElementId` y etiquetas **fuera** de la línea.

## Verificación antes de cerrar

1. `npm run check:diagrams` → 0 fallos.
2. `npm run check:unidad XX` → 0 FALLOs (o `all`).
3. `node scripts/check-uds.mjs` → 0 restos.
4. `node scripts/check-links.mjs` → OK.
5. `npx astro build` → 197 páginas.
6. `npm run docx` (Pandoc 3.11) → 83 DOCX, 0 fallos.
7. Contar los `word/media/*.svg` del DOCX de la unidad: uno por diagrama
   referenciado.
8. Borrar `.tmp-*` de `public/diagrams/` y los `docx/**/.~lock.*#`.
9. Commit en español, sin atribución a herramientas y **solo con confirmación
   explícita** del usuario.
