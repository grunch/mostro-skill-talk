---
theme: none
title: "Crea tu propia skill para OpenClaw"
info: |
  ## Caso mostro-skill
  Cómo un agente IA creó un proyecto funcional mientras su humano hacía las compras.

  Francisco Calderón — negrunch@mostro.network
author: Francisco Calderón
keywords: openclaw,mostro,bitcoin,p2p,ai,skills,nostr
download: true
exportFilename: mostro-skill-talk
highlighter: shiki
drawings:
  persist: false
transition: slide-left
mdc: true
---

<style>
:root {
  --slidev-theme-primary: #00ff41;
  --slidev-theme-accent: #f5a623;
}

.slidev-layout {
  background: #0a0a0a;
  color: #e0e0e0;
}

h1, h2, h3 {
  color: #00ff41 !important;
}

strong {
  color: #f5a623;
}

code {
  background: #1a1a2e !important;
  color: #00ff41 !important;
}

blockquote {
  border-left: 4px solid #00ff41;
  background: rgba(0, 255, 65, 0.05);
  padding: 1rem;
  border-radius: 0 8px 8px 0;
}

a {
  color: #00ff41 !important;
}

.text-green {
  color: #00ff41;
}

.text-gold {
  color: #f5a623;
}

.text-red {
  color: #ff4444;
}

.text-gray {
  color: #888;
}

.cyber-border {
  border: 1px solid #00ff4133;
  border-radius: 8px;
  padding: 1.5rem;
  background: rgba(0, 255, 65, 0.03);
}

.glow {
  text-shadow: 0 0 10px #00ff4166, 0 0 20px #00ff4133;
}
</style>

# Crea tu propia skill para OpenClaw

## Caso: mostro-skill

<div class="mt-12 flex items-center gap-4">
  <img src="/images/mostro-logo.png" class="h-16 rounded" />
  <div>
    <p class="text-lg">Francisco Calderón</p>
    <p class="text-sm text-gray">negrunch@mostro.network</p>
  </div>
</div>

<div class="abs-br m-6 text-sm text-gray">
  ⚡ Bitcoin P2P · Nostr · Lightning Network
</div>

<!--
Bienvenidos. Hoy les voy a contar cómo un agente de inteligencia artificial creó un proyecto de software funcional mientras yo estaba haciendo las compras en el supermercado. No es ciencia ficción — pasó hace unas semanas.
-->

---
layout: center
---

<div class="text-center">
  <p class="text-2xl text-gray mb-8 italic">Hace mucho tiempo,</p>
  <p class="text-2xl text-gray mb-8 italic">en una galaxia muy, muy lejana...</p>
  <p class="text-6xl glow mt-12">Diciembre 2025</p>
</div>

<!--
Diciembre del año pasado. Tuve una conversación con un desarrollador muy destacado sobre un problema que arrastramos desde los inicios del intercambio P2P de Bitcoin. Un problema que todos asumíamos que era prácticamente imposible de resolver.
-->

---

# El problema del fiat en P2P

El intercambio P2P de Bitcoin siempre ha tenido un cuello de botella:

<div class="cyber-border mt-6">

### ¿Cómo verificamos que el dinero fiat realmente llegó?

1. El comprador dice **"ya pagué"** ✅
2. El vendedor tiene que **verificar manualmente** 👀
3. Si se equivoca, **pierde Bitcoin** 💀

</div>

<div class="mt-8">

**La idea:** Leer automáticamente los emails firmados por los bancos para detectar cuándo llega el dinero.

<span class="text-gray">Conectarse a APIs bancarias, parsear confirmaciones, automatizar la verificación...</span>

</div>

<!--
En P2P, la parte de Bitcoin funciona perfecta — Lightning, Nostr, criptografía. Pero la parte fiat sigue siendo manual. El comprador dice "pagué" y el vendedor tiene que ir a su banco a verificar. La idea era automatizar esto leyendo los emails del banco. Suena simple, ¿no?
-->

---

# ¿Por qué era "imposible"?

La conclusión de esa conversación fue clara: **inviable.**

<div class="grid grid-cols-2 gap-4 mt-6">
<div class="cyber-border">

🏦 Cada banco tiene un **formato diferente**

📧 Algunos bancos **no envían email**

⏰ Otros lo envían **con retraso**

</div>
<div class="cyber-border">

💰 Parsers por banco = **costos enormes**

🌍 Escala internacional = **cientos de formatos**

🔐 APIs bancarias = **permisos especiales**

</div>
</div>

<div class="mt-8 text-center text-2xl">
  <span class="text-red">Demasiado costoso.</span>
  <span class="text-red">Demasiado complejo.</span>
  <span class="text-red">Demasiado frágil.</span>
</div>

<!--
La realidad es brutal. Cada banco tiene su propio formato de email. Algunos ni siquiera envían confirmación. Implementar parsers para cada banco de cada país es un trabajo monumental. La conclusión fue clara: este feature es inviable. Al menos para un equipo de desarrollo humano.
-->

---
layout: center
---

<div class="text-center">
  <p class="text-xl text-gray mb-4">De diciembre a febrero...</p>
  <p class="text-4xl glow mb-8">Todo cambió.</p>

  <div class="mt-8 text-lg text-gray">
    <p>No cambió la tecnología bancaria.</p>
    <p>No cambió el protocolo de email.</p>
    <p>No cambió el sistema financiero.</p>
  </div>

  <p class="text-3xl text-gold mt-12">Cambió quién estaba escribiendo el código.</p>
</div>

<!--
Dos meses después, todo cambió. Y no porque cambiara algo del lado bancario. Lo que cambió fue quién estaba sentado — o parado — escribiendo el código.
-->

---

# Mostronator 🧌

<div class="flex gap-8 items-start mt-4">
<div class="flex-1">

Mi agente de inteligencia artificial sobre **OpenClaw**

- 🇻🇪 Habla español venezolano
- 😈 Sarcástico pero competente
- 🦀 Programa en **Rust, Flutter, Nostr**
- 💬 Se comunica por **Telegram**
- 🔧 Acceso a **GitHub, terminal, herramientas de dev**

<div class="cyber-border mt-4">

No es un chatbot. Es un **desarrollador autónomo** con contexto completo del proyecto.

</div>

</div>
<div class="w-48">
  <img src="/images/mostronator-dark.png" class="rounded-lg" />
</div>
</div>

<!--
Les presento a Mostronator. Es mi agente IA corriendo sobre OpenClaw. Habla español venezolano, es sarcástico, y programa en Rust y Flutter. Pero lo importante no es lo que es, sino cómo trabaja: se comunica conmigo por Telegram, tiene acceso a GitHub, puede ejecutar comandos, crear PRs, abrir issues. No es un chatbot que te responde preguntas — es un desarrollador que ejecuta tareas.
-->

---

# El supermercado 🛒

<div class="mt-6">

Un día, haciendo las compras, le escribí por Telegram:

<div class="mt-4 space-y-4">

> 🧑 *"Explicame qué son las skills de OpenClaw"*

> 🧌 *"Son colecciones organizadas de archivos que empaquetan conocimiento procedimental modular para los agentes..."*

> 🧑 *"¿Cómo las implemento en Mostro Mobile?"*

> 🧌 *[Explicación detallada: estructura, SKILL.md, scripts, ejemplos...]*

</div>

<p class="text-gray mt-6 text-center italic">Todo esto mientras caminaba por los pasillos del supermercado.</p>

</div>

<!--
Un día estaba haciendo las compras en el supermercado. Y mientras elegía productos, le escribía a Mostronator por Telegram. Le pregunté qué eran las skills de OpenClaw, cómo funcionaban, cómo implementarlas para Mostro. Me explicó todo con lujo de detalles. Todo por chat, mientras yo empujaba el carrito.
-->

---
layout: center
---

<div class="text-center">
  <p class="text-2xl mb-8">Cuando entendí todo lo que necesitaba:</p>

  <div class="cyber-border inline-block text-left text-xl px-12 py-6">
    <p>🧑 <em>"Crea un issue en GitHub explicando</em></p>
    <p class="ml-8"><em>con lujo de detalles cómo implementar</em></p>
    <p class="ml-8"><em>mostro-skill."</em></p>
  </div>

  <p class="text-gray mt-8">Mientras yo seguía eligiendo verduras. 🥕</p>
</div>

<!--
Cuando tuve claro qué quería, le dije: crea un issue en GitHub con todo el detalle de la implementación. Qué es, por qué lo necesitamos, qué ventajas tiene, cómo debe funcionar. Mostronator creó un issue completo mientras yo elegía tomates.
-->

---
layout: center
---

<div class="text-center">
  <p class="text-2xl mb-4">En la fila de la caja:</p>

  <div class="cyber-border inline-block text-left text-2xl px-12 py-6">
    <p>🧑 <em>"Implementa el issue."</em></p>
  </div>

  <div class="mt-12">
    <p class="text-5xl glow">10 minutos después...</p>
    <p class="text-xl text-gray mt-4">PR funcional en GitHub.</p>
  </div>

  <div class="mt-8 text-left inline-block">
    <p>✅ Código escrito</p>
    <p>✅ Documentación lista</p>
    <p>✅ PR creado con descripción completa</p>
    <p>✅ Lo probé al día siguiente — <span class="text-gold">funcionaba</span></p>
  </div>
</div>

<!--
Cuando estaba a punto de pagar, le dije "implementa el issue". 10 minutos después tenía un PR funcional en GitHub. Código, documentación, todo. Lo probé al día siguiente y funcionaba. Tenía bugs, pero fueron fáciles de corregir. Del supermercado a un PR funcional — el poder de los agentes autónomos.
-->

---

# ¿Qué son las skills?

**Habilidades** que empaquetan conocimiento procedimental modular para agentes.

<div class="cyber-border mt-6">

```
mi-skill/
├── SKILL.md          ← Instrucciones para el agente
├── scripts/          ← Código ejecutable
│   ├── create-order.ts
│   └── list-orders.ts
├── lib/              ← Bibliotecas auxiliares
│   └── nostr.ts
└── package.json      ← Dependencias
```

</div>

<div class="mt-6">

El agente lee `SKILL.md` y sabe **exactamente qué hacer**, qué herramientas usar, y cómo ejecutar la tarea.

- 📦 **Modulares** — una skill por dominio
- 🔄 **Reutilizables** — cualquier agente puede usarlas
- 📝 **Auto-documentadas** — SKILL.md es la documentación
- 🛠️ **Ejecutables** — scripts que el agente corre directamente

</div>

<!--
¿Qué son las skills? Son paquetes de conocimiento. Un directorio con un archivo SKILL.md que le dice al agente qué hacer, scripts que puede ejecutar, y bibliotecas auxiliares. Es la forma de darle superpoderes específicos a tu agente.
-->

---

# mostro-skill

<div class="flex gap-6 items-start">
<div class="flex-1">

La skill que conecta cualquier agente OpenClaw con **Mostro**:

- 📡 Conectar con **relays Nostr**
- 🔐 Cifrar/descifrar mensajes **(NIP-59)**
- 💱 Crear **órdenes de compra/venta**
- 📋 Listar **órdenes disponibles**
- ⚡ Ejecutar operaciones **P2P sobre Lightning**

<div class="cyber-border mt-4">

**¿Recuerdan el problema "imposible" de diciembre?**

Con una skill, un agente puede monitorear emails, verificar pagos y confirmar operaciones automáticamente.

Lo que era <span class="text-red">inviable</span> para un equipo humano, ahora es una skill que cualquier agente puede usar.

</div>

</div>
<div class="w-36">
  <img src="/images/mostro-icon.png" class="rounded" />
</div>
</div>

<!--
Mostro-skill es la skill que conecta a cualquier agente con el protocolo Mostro. Puede crear órdenes, listarlas, ejecutar trades. Y aquí es donde se conecta con la historia de diciembre: lo que era imposible para un equipo de desarrollo humano — automatizar la verificación de fiat — ahora es un problema que un agente con las skills adecuadas puede resolver.
-->

---

# Lo que hizo Mostronator en 10 días

<div class="mt-6">
<img src="/images/contribution-stats.png" class="rounded-lg mx-auto" style="max-height: 180px" />
</div>

<div class="grid grid-cols-2 gap-4 mt-6">
<div class="cyber-border">

| Repo | PRs | Issues |
|------|-----|--------|
| **mostro** (Rust) | 10 (8 merged) | 12 |
| **mobile** (Flutter) | 18 (16 merged) | 10 |
| **watchdog** (Rust) | 5 (todos merged) | 7 |
| **website** | 10 (todos merged) | — |

</div>
<div class="cyber-border text-center flex flex-col justify-center">

<p class="text-4xl glow">43 PRs</p>
<p class="text-2xl text-gold">29 issues</p>
<p class="text-lg text-gray mt-2">en 10 días</p>

</div>
</div>

<!--
Estos son los números concretos. En 10 días, Mostronator creó 43 pull requests y 29 issues en 4 repositorios diferentes. Código en Rust, Flutter, documentación, CI/CD. No son commits vacíos — son features funcionales, bug fixes, y código que pasó code review.
-->

---

# Dos proyectos creados desde cero

<div class="grid grid-cols-2 gap-6 mt-8">
<div class="cyber-border">

### 🐕 mostro-watchdog

Bot en Rust que **monitorea disputas** de Mostro y notifica a administradores por Telegram.

- Health checks completos
- Distribución de binarios
- CI/CD configurado
- Documentación completa

**100% creado por Mostronator**

</div>
<div class="cyber-border">

### 🧩 mostro-skill

Skill de OpenClaw para interactuar con el **protocolo Mostro**.

- Conexión a relays Nostr
- Cifrado NIP-59
- Creación de órdenes
- Ejecución de trades P2P

**De la conversación en el super a código funcional**

</div>
</div>

<!--
Pero lo más impresionante no son las contribuciones a repos existentes. Son estos dos proyectos que Mostronator creó completamente por su cuenta. El watchdog es un bot de monitoreo en Rust, y mostro-skill es la skill que les acabo de mostrar. Ambos 100% operativos.
-->

---
layout: center
---

<div class="text-center">
  <p class="text-3xl mb-8">No se trata de reemplazar desarrolladores.</p>

  <p class="text-4xl glow mb-12">Se trata de <span class="text-gold">multiplicarlos</span>.</p>

  <div class="grid grid-cols-2 gap-8 text-left mt-8">
  <div class="cyber-border">

  - 💡 **Tú piensas** la arquitectura
  - 🎯 **Tú decides** la dirección
  - 👁️ **Tú revisas** la calidad

  </div>
  <div class="cyber-border">

  - 🧌 **El agente ejecuta** con velocidad
  - 🔄 **El agente itera** sin cansarse
  - 📱 **Desde cualquier lugar** — Telegram basta

  </div>
  </div>

  <p class="text-xl text-gray mt-8">El cuello de botella ya no es escribir código. Es tener <span class="text-gold">las ideas claras</span>.</p>
</div>

<!--
El mensaje que quiero dejarles no es "la IA va a reemplazar a los programadores". El mensaje es: la IA multiplica lo que un desarrollador puede hacer. Yo pienso la arquitectura, decido la dirección, reviso la calidad. El agente ejecuta con una velocidad que ningún humano puede igualar. Y lo puedo hacer desde la fila del supermercado.
-->

---

# ¿Cómo empezar?

<div class="mt-6 space-y-4">

<div class="cyber-border">

### 1. Instala OpenClaw
```bash
npm install -g openclaw
```
</div>

<div class="cyber-border">

### 2. Configura tu agente
Dale personalidad, contexto del proyecto, acceso a herramientas.
</div>

<div class="cyber-border">

### 3. Crea tu primera skill
Un `SKILL.md` + scripts = tu agente tiene un nuevo superpoder.
</div>

<div class="cyber-border">

### 4. Dale una tarea y observa
Las skills son el puente entre tu conocimiento y la capacidad de ejecución del agente.
</div>

</div>

<!--
¿Cómo empezar? Es más simple de lo que creen. Instalan OpenClaw, configuran su agente, crean una skill con un SKILL.md y scripts, y le dan una tarea. Las skills son el puente entre lo que ustedes saben y lo que el agente puede ejecutar.
-->

---
layout: center
---

<div class="text-center">
  <img src="/images/mostro-openclaw-mascots.png" class="h-48 mx-auto mb-8 rounded-lg" />

  <div class="grid grid-cols-2 gap-8 text-left mb-8">
  <div class="cyber-border text-center">

  🌐 [mostro.network](https://mostro.network)

  💻 [github.com/MostroP2P](https://github.com/MostroP2P)

  🐦 [@MostroP2P](https://x.com/MostroP2P)

  </div>
  <div class="cyber-border text-center">

  🤖 [openclaw.ai](https://openclaw.ai)

  📦 [clawhub.com](https://clawhub.com)

  💬 [discord.gg/clawd](https://discord.com/invite/clawd)

  </div>
  </div>

  <p class="text-3xl glow">¡Restablezcamos la naturaleza peer-to-peer de Bitcoin!</p>

  <p class="text-lg text-gray mt-4">Gracias por tu atención ⚡</p>
</div>

<!--
Estos son los links. Mostro es el exchange P2P de Bitcoin sobre Lightning y Nostr. OpenClaw es la plataforma de agentes. Y clawhub.com es donde encuentran skills para instalar. Gracias por su atención. ¡Restablezcamos la naturaleza peer-to-peer de Bitcoin!
-->
