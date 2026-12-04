---
title: "6 · VPN: la frontera cifrada"
description: "Un túnel privado atravesando la calle pública 🔐"
---

<p><small>Un túnel privado atravesando la calle pública 🔐</small></p>

> 🗺️ **Estás en:** 🛡️ **ACLs y seguridad de red** → 6 · VPN

---

## 📬 La idea en una frase

> Una **VPN** (Virtual Private Network) crea un **túnel cifrado** a través de una red que no controlas (como Internet), para que dos equipos o dos redes hablen como si estuvieran en el mismo cable privado.

Las ACL deciden quién pasa; Port Security decide quién se enchufa. La VPN responde a otra pregunta: **¿y si el propio medio por el que viaja mi tráfico es hostil?** No filtra: **cifra y encapsula**.

---

## 🌍 ¿Qué problema resuelve?

Imagina dos escenarios de libro:

1. **Sede central ↔ sucursal:** dos oficinas separadas por 200 km necesitan compartir el ERP como si estuvieran en la misma LAN. Alquilar un cable dedicado cuesta una fortuna; usar Internet es regalar el tráfico a cualquiera que lo mira.
2. **Empleado en casa (teletrabajo):** necesita acceder al servidor de ficheros de la empresa desde una red de cafetería. Sin más, esa red ve (o puede intentar ver) todo lo que viaja.

La VPN resuelve ambos con la misma idea: **por encima de Internet (red pública e insegura), construir un conducto privado y cifrado** entre los dos extremos.

```
 SIN VPN                          CON VPN

 PC casa ──► Internet ──► oficina   PC casa ══╗
   (todo legible, cualquiera            ║ túnel cifrado ║  ◄── solo los dos
    que sniffée ve el contenido)   ══╝   extremos lo leen
```

---

## 🏠 Los dos grandes tipos

| Tipo | Qué une | Quién lo configura | Ejemplo típico |
|---|---|---|---|
| **Site-to-site** | Red ↔ red (sede con sucursal) | El router o firewall de cada sede | Las dos oficinas ven las LANs del otro como propias |
| **Acceso remoto** | Un equipo ↔ red | El equipo (cliente) + servidor VPN | El empleado desde casa o en viaje |

- **Site-to-site:** túnel siempre arriba, transparente para el usuario: el portátil de contabilidad en la sucursal habla con 192.168.1.50 de la central y ni se entera de que cruza Internet.
- **Acceso remoto:** el equipo instala un cliente (o se conecta con el cliente VPN del sistema) y «se une» a la red de la empresa. Es la VPN del cine («conéctate a la VPN») y la de las empresas con teletrabajo.

---

## 🔐 Qué hace el cifrado (nivel idea)

Toda VPN apoya tres pilares; no necesitas la matemática, solo el concepto:

| Pilar | Qué garantiza | Analogía |
|---|---|---|
| **Confidencialidad** | Nadie de fuera lee el contenido | Sobre lacrado y con candado |
| **Integridad** | Nadie altera el contenido por el camino (y si lo hace, se detecta) | Sello holográfico que se rompe si abren |
| **Autenticación** | Sabes con quién hablas (que el otro extremo es quien dice ser) | DNI en la frontera |

Los protocolos que lo materializan, de más clásico a más moderno:

- **IPsec** — el estándar de la red: cifra en la capa 3; es el que usa el site-to-site «de router a router». En la [unidad de traducción de direcciones](/ApuntesRedes/10-nat-pat/07-problemas-y-soluciones) ya viste su problema clásico con NAT y su parche (**NAT-T**, encapsulado en UDP 4500): ahí solo lo nombrábamos; aquí es el protocolo del que hablamos.
- **SSL/TLS (o OpenVPN)** — el de acceso remoto «desde el navegador o el cliente sencillo»; funciona sobre TLS, el mismo cifrado del candado de tu barra de direcciones.
- **WireGuard** — el recién llegado: código minimalista, moderno y rápido; cada vez más presente en routers y sistemas operativos.

> 💡 **Distinción de examen:** TLS (el candado de HTTPS) protege **una aplicación** (el navegador). Una VPN protege **todo el tráfico del equipo o de la red** que pasa por el túnel. Complementarios, no sustitutivos.

---

## ⚠️ Lo que una VPN **no** hace

Aquí es donde se caen los mitos (y donde ya te avisó el [glosario de preguntas tontas](/ApuntesRedes/01-introduccion/09-preguntas-tontas)):

- **No te hace invisible:** tu operador o el administrador de la red local ve que estás usando una VPN y hacia qué IP te conectas (el túnel cifra el *contenido*, no la existencia del túnel).
- **No sustituye a las ACL ni al firewall:** por el túnel puede viajar tráfico legítimo *y* malicioso; hay que filtrar igualmente quién entra y a qué tiene acceso.
- **No arregla un router mal configurado:** cifra el camino, no repara la red.
- **No protege contra un equipo ya infectado:** si el ordenador está comprometido antes de conectar, el atacante viaja dentro del túnel con él.

---

## 🧩 VPN, ACL y firewall: tres guardias distintas

| Guardia | Pregunta que responde | Capa |
|---|---|---|
| **ACL** | ¿Qué tráfico pasa por este router? | Filtrado (cabeceras) |
| **Firewall** | ¿Qué conexiones están permitidas y en qué contexto? | Filtrado con estado |
| **VPN** | ¿Quién puede leer (y tocar) este tráfico en tránsito? | Cifrado y túnel |

En una red de empresa se usan **los tres**: sin ACL, el túnel de VPN no impide que un invitado se cuele hacia el servidor de nóminas; sin VPN, las ACL perfectas dejan el tráfico entre sedes en claro por Internet.

---

## 🧠 Mini-chequeo

1. ¿Qué palabra clave define a una VPN: cifrar, enrutar o traducir direcciones?
2. Estás en un hotel y necesitas los ficheros de la empresa: ¿qué tipo de VPN usarías?
3. Dos oficinas quieren verse como una sola red: ¿site-to-site o acceso remoto?
4. Menciona los tres pilares de seguridad que da una VPN.
5. ¿Puede el ISP ver hacia qué web viajo si uso una VPN? ¿Y el contenido?

<details>
<summary>🔄 Respuestas</summary>

1. **Cifrar** (y encapsular): crea un túnel privado sobre una red pública.
2. **Acceso remoto** — cliente VPN hacia el servidor VPN de la empresa.
3. **Site-to-site** — el túnel lo mantienen los routers/firewalls de cada sede.
4. **Confidencialidad, integridad y autenticación.**
5. Ve que usas una VPN y la IP del extremo del túnel (el servidor VPN), **no** el contenido ni las conexiones de dentro del túnel.
</details>

---

## ✅ Resumen en 3 frases

- Una VPN crea un **túnel cifrado** por una red pública, para que equipos o sedes hablen como si tuvieran cable privado.
- Los dos tipos: **site-to-site** (red ↔ red) y **acceso remoto** (equipo ↔ red); IPsec, SSL/TLS y WireGuard son sus protocolos típicos.
- Cifra **el contenido**, no te oculta: el ISP ve que usas VPN; y no sustituye a ACLs ni firewall.

## 🐛 Vocabulario rápido

| Término | Idea general |
|---|---|
| VPN | Túnel cifrado sobre una red que no controlas |
| Túnel | Conducto lógico encapsula y protege el tráfico por dentro |
| Site-to-site | VPN que une dos redes completas |
| Acceso remoto | VPN que conecta un equipo suelto a la red de la empresa |
| IPsec | Protocolo de cifrado de red (capa 3), típico de site-to-site |
| NAT-T | Parche de IPsec para atravesar NAT (puerto UDP 4500) |
| Confidencialidad | Nadie de fuera puede leer el contenido |

---

📚 [Volver al índice de la unidad](/ApuntesRedes/11-acl-seguridad) · **Anterior:** [5 · Port Security](/ApuntesRedes/11-acl-seguridad/05-port-security) · **Siguiente:** [7 · Cierre](/ApuntesRedes/11-acl-seguridad/07-cierre)
