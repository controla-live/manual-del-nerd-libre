# Capítulo 2. Tu ecosistema mínimo por menos de S/120 al mes

Aquí se acaban las excusas. "No tengo capital", "eso es para los que tienen plata", "primero tengo que ahorrar". No, bro. Con lo que gastas en dos salidas al mes, montas el taller completo.

Este capítulo es tu lista de compras y tu mapa. No vamos a meternos al detalle técnico de cada pieza (para eso están los módulos y, sobre todo, tus agentes de IA). Vamos a que entiendas **qué es cada cosa y para qué sirve**, porque si no lo entiendes tú, no se lo vas a poder vender a nadie.

## El mapa completo

![Diagrama 1](img/diagrama-1.svg)

Vamos pieza por pieza, en cristiano.

## 1. El dominio: tu dirección

Es el nombre de tu casa en internet: `tunegocio.com`. Se paga **una vez al año**.

Yo uso GoDaddy y lo recomiendo por comodidad, pero hay opciones más baratas (incluidas las peruanas para `.pe`). Mi primer dominio fue un `.digital` que me costó como siete soles. Sí, siete.

> [!WARNING]
> **La trampa del dominio barato:** esos dominios de S/7 son precio de primer año. La renovación puede costar varias veces más. Antes de comprar, mira el precio de renovación, no solo el de la portada. No digas que no te avisé.

## 2. Cloudflare: la guía telefónica

Cuando alguien escribe tu dominio, internet necesita saber a qué servidor mandarlo. Eso lo resuelve el **DNS**, y lo vas a administrar en Cloudflare (gratis).

Mi práctica: compro el dominio donde sea, pero **apunto el DNS a Cloudflare**, siempre. Y con los clientes, el DNS va en la cuenta de Cloudflare **del cliente**. El dominio es suyo y tiene que poder verlo. Eso genera confianza, y la confianza paga mejor que cualquier truco.

## 3. El VPS: tu casa en internet

Aquí está la diferencia entre el freelancer amateur y el que va en serio.

Un **hosting compartido** es un cuarto alquilado en una pensión: barato, pero no puedes cambiar ni un foco, y si el vecino hace bulla, te afecta. Un **VPS** (servidor privado virtual) es tu propio departamento: instalas lo que quieras, como quieras.

En un VPS puedes tener tus webs, tus apps, tu base de datos, tu propio correo, tus bots y hasta tus agentes de IA corriendo 24/7. Todo en un solo lugar y por un precio ridículo.

Yo uso Contabo. Su VPS más chico cuesta alrededor de **€4.40 al mes** el primer periodo, unos S/18 (y ojo, renueva cerca de €5.50). Hay otros proveedores, pero la idea es la misma: por menos de lo que cuesta un menú al día, tienes un servidor completo.

> [!TIP]
> **¿VPS o hosting?** Si solo vas a tener una web simple, un hosting sirve. Si vas a vender sistemas (y para eso estás leyendo esto), necesitas un VPS. El módulo A lo explica a fondo.

## 4. SSH: tu llave

Para entrar a tu VPS no hay botoncitos bonitos. Entras por **SSH**, que es básicamente una terminal remota: escribes comandos en tu computadora y se ejecutan en el servidor.

Ya sé, suena a película de hackers. Pero aquí va la verdad: hoy no necesitas memorizar comandos. Le pides al agente de IA lo que necesitas y él te dice qué escribir (o lo escribe él). Lo que sí necesitas es perderle el miedo a la pantalla negra.

- **En la PC:** Bitvise (Windows) o la terminal que ya trae tu sistema.
- **En el celular:** Termius. Tiene SSH y además un explorador de archivos (SFTP). Sí, puedes arreglar el servidor de un cliente desde la cola del banco. Bienvenido a la libertad, o a la esclavitud portátil, depende de cómo lo uses.

## 5. Git y GitHub: tu máquina del tiempo

Git guarda el historial de todos los cambios de tu código. Si algo se rompe, vuelves a la versión que funcionaba. GitHub es donde guardas ese historial en la nube.

> [!WARNING]
> Se puede trabajar directamente en producción, sin versiones, sin respaldo, cambiando el código en vivo. También se puede cruzar la Vía Expresa con los ojos cerrados. **Trabajar en producción sin Git es de suicidas.** No lo hagas.

## 6. La base de datos: la memoria

Todo sistema necesita guardar datos: clientes, pedidos, alumnos, leads. Mi recomendación, sin discusión: **PostgreSQL**.

No uses SQLite ni bases "de mentira" que viven en memoria para un sistema de cliente. Funcionan perfecto hasta el día que no, y ese día te llaman a ti a las once de la noche.

## 7. Backups: tu seguro de vida

Respaldos automáticos y recurrentes. La frecuencia depende de cuánto cambian los datos: si el cliente registra ventas todo el día, respaldo diario como mínimo.

Mi práctica, que te comparto porque me ha salvado varias veces: el cliente tiene su propio VPS, pero sus servicios también están en mis servidores, como **espejo**. El cliente lo sabe y se lo explico así: "tú tienes tu copia y yo tengo la mía, y la mía nunca se apaga". Los clientes a veces se olvidan de pagar su VPS o lo pierden. Yo nunca. Mi infraestructura no se apaga, punto.

## Lo que cuesta todo esto

| Pieza | Costo aproximado | Frecuencia |
|---|---|---|
| Dominio | Desde S/7 el primer año; la renovación cuesta varias veces más (revísala antes de comprar) | Anual |
| Cloudflare (DNS) | Gratis | — |
| VPS (Contabo, el más chico) | ~S/18-22 | Mensual |
| Agente de IA (Claude Pro, incluye Claude Code) | ~S/82 (US$20 + IGV) | Mensual |
| OpenCode (alternativa para empezar) | Gratis | — |
| GitHub | Gratis | — |
| Respaldo externo (tu propio VPS espejo u otro almacenamiento fuera del servidor principal) | Desde S/0 si reutilizas tu VPS; unos pocos soles si es aparte | Mensual |
| **Total mensual** | **Menos de S/120 (~US$35)** | |

*Precios de referencia a diciembre de 2026, con el dólar alrededor de S/3.47. Revísalos antes de comprar, que esto cambia.*

**Qué NO entra en esos S/120** (y por qué no te tiene que doler):

- **Lo del cliente lo paga el cliente:** su dominio, su VPS, su correo corporativo si quiere uno aparte.
- **Lo que crece con el volumen:** mensajes de la API oficial de WhatsApp, tokens de IA de los bots que atienden a *sus* clientes, envíos masivos de correo. Eso se cotiza aparte o va dentro del fee, nunca de tu bolsillo.
- **La publicidad:** el presupuesto de anuncios es del cliente, siempre.
- **El día que creces:** si pasas de unos pocos clientes a muchos, vas a necesitar un VPS más grande o un segundo servidor. Es un buen problema, pero es un costo.

Los S/120 son tu base fija para operar y prospectar, no la factura de todo el negocio.

Este capítulo te salió gratis y vas a gastar menos de 120 soles al mes para tener la misma infraestructura con la que yo atiendo a doce clientes. Si eso no te parece un regalo, no sé qué esperabas. ¿Un Lamborghini?

## Lo que te llevas de este capítulo

- Dominio (anual) + Cloudflare (gratis) + VPS (mensual) = tu presencia profesional.
- SSH no muerde. Y con IA, ni siquiera tienes que memorizar comandos.
- Git siempre. Producción sin Git es suicidio.
- PostgreSQL y backups automáticos. Siempre.
- Todo por menos de S/120 al mes.
