# VERUS SIGN — Guía de construcción del prototipo
### Documento de handoff para Claude Code · v1.0 · Julio 2026

---

## 0. Cómo usar este documento

Eres el implementador. Este documento contiene todo lo necesario para construir el prototipo MVP de Verus Sign: tokens, tipografía, reglas de grabado, especificaciones de ilustración, estructura sección por sección, copy exacto en inglés, lógica de flujos y criterios de aceptación.

**Archivos de referencia que acompañan esta guía** (si están disponibles en el directorio de trabajo, úsalos como fuente de verdad visual):
- `verus-sign-system-mockups.html` — sistema visual + mockups mid-fi de las 5 pantallas
- `verus-sign-illustration-layer.html` — los 4 SVG maestros de ilustración (extráelos de aquí, no los redibujes desde cero)

Si los archivos no están, cada ilustración incluye su receta de construcción en §6.

**Regla de oro**: cuando dudes entre agregar o quitar, quita. La audiencia son abogados conservadores. La sobriedad ES el diseño.

---

## 1. Contexto de producto (léelo, condiciona cada decisión)

**Verus Sign** = "DocuSign para contratos inteligentes". Firma de contratos cuya ejecución es automática (escrow, pagos condicionales, organizaciones digitales), usando criptografía. La identidad del usuario es una contraseña de 22 caracteres — sin email, sin cuenta, sin recovery.

**Audiencia**: abogados (conservadores, desconfían de la IA y del cripto) y agentes de remesas.

**Posicionamiento**: legaltech de máxima seriedad. "Built by lawyers and engineers, together." Privacidad y seguridad lideran; cripto es plomería invisible.

**Prohibiciones absolutas de tono**:
1. Cero estética cripto/web3: nada de tokens, monedas 3D, glows, gradientes, dark-mode-neón.
2. Nunca implicar que un proveedor de IA ve los contratos — afirmar explícitamente lo contrario.
3. El marketplace de contratos y las regalías de abogados existen pero NUNCA como titular — una línea discreta, descubrible.
4. Claim cuántico en su forma calibrada: "resist quantum-scale attacks" / "resists brute-force search at any scale we can model — including quantum-assisted attacks", con asterisco a fine print. NO usar "unbreakable" ni "quantum-proof".

---

## 2. Entregable y arquitectura

**Un solo archivo `index.html` autocontenido** (CSS y JS inline). Sin frameworks, sin build step, sin dependencias más allá de Google Fonts. El desarrollador debe poder integrarlo sin fricción.

**Tres vistas con routing por hash**:
- `#/` → Landing completa (secciones 1–9 de §7)
- `#/invite` → Entrada de código de beta cerrada (M2)
- `#/request` → Flujo "request an invite" en 2 pasos con rama (M3→M4 o M3→M5)

Navegación: los CTAs de la landing enlazan a `#/invite` y `#/request`. El logo/roseta siempre vuelve a `#/`.

**Prohibido**: `localStorage`, `sessionStorage` o cualquier storage del navegador. Todo estado en variables JS en memoria.

---

## 3. Design tokens (copiar literal)

```css
:root{
  /* Paleta "papel de seguridad" */
  --bond: #F2F1EC;        /* fondo base — papel bond/security paper */
  --bond-deep: #E9E7DE;   /* papel hundido — headers de tabla, zonas secundarias */
  --ink: #16221D;         /* tinta de grabado — texto, líneas, hatching */
  --ink-60: rgba(22,34,29,.6);
  --ink-35: rgba(22,34,29,.35);
  --ink-15: rgba(22,34,29,.15);
  --seal: #1E5C48;        /* acento — verde billete/Tesoro. Solo donde hay decisión o firma */
  --seal-soft: rgba(30,92,72,.12);
  --verdigris: #4A9B8C;   /* SOLO estados interactivos: focus, hover. Nunca en reposo */
  --wax: #B3402F;         /* SOLO errores y validación */
  --wax-soft: rgba(179,64,47,.1);
}
```

**Reglas de proporción de color**:
- BOND domina ~80% de cada viewport.
- SEAL aparece solo en: CTAs primarios, § de cláusulas, elementos-historia de ilustraciones, links.
- VERDIGRIS jamás como color de reposo. Excepción única: en la sección oscura §4 puede ser tinta de línea.
- Nada de gradientes en ninguna parte. Tintas planas, como impresión calcográfica.
- Solo UNA sección oscura en toda la landing (la §4 taglines, fondo `--ink`).

---

## 4. Tipografía

```html
<link href="https://fonts.googleapis.com/css2?family=Libre+Caslon+Text:ital,wght@0,400;0,700;1,400&family=Libre+Franklin:wght@300;400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
```

| Rol | Fuente | Uso | Notas |
|---|---|---|---|
| Display | Libre Caslon Text 400 | H1, H2, titulares, la "×" caligráfica | Itálica para énfasis. Nunca bold en display grande |
| Cuerpo | Libre Franklin 300–500 | Párrafos, UI, botones, labels | Sentence case siempre |
| Criptográfico | IBM Plex Mono 400–500 | Contraseñas, cláusulas ejecutables, eyebrows, metadatos, contadores | letter-spacing .14–.2em en eyebrows uppercase |

**Escala orientativa (desktop)**: H1 hero 52px / H2 sección 26–30px / cuerpo 14–16.5px / fine print 11px / eyebrow mono 10.5px.

**El glifo "×"**: Caslon itálica, siempre. Es el hilo conductor de toda la página — aparece como línea de firma (hero), cerradura (ilustraciones), firma de partes (escrow), centro de la roseta. Cada vez que necesites representar "firma/identidad/llave", es esta ×.

---

## 5. Lenguaje de grabado — reglas de aplicación

### 5.1 Hatching (heredado de VerusKey, invertido a tinta-sobre-papel)

Cuatro densidades como patrones SVG (para ilustraciones) o repeating-linear-gradient (para fondos de superficie):

```svg
<pattern id="h10" width="10" height="10" patternTransform="rotate(45)" patternUnits="userSpaceOnUse">
  <line x1="0" y1="0" x2="0" y2="10" stroke="#16221D" stroke-width=".8"/></pattern>
<pattern id="h25" width="5" height="5" patternTransform="rotate(45)" patternUnits="userSpaceOnUse">
  <line x1="0" y1="0" x2="0" y2="5" stroke="#16221D" stroke-width=".8"/></pattern>
<pattern id="h50" width="3" height="3" patternTransform="rotate(45)" patternUnits="userSpaceOnUse">
  <line x1="0" y1="0" x2="0" y2="3" stroke="#16221D" stroke-width=".8"/></pattern>
<!-- h75 = h50 + capa cruzada a -45° -->
```

- Uso: volumen en ilustraciones, sombras de apoyo, zonas de una viñeta.
- **PROHIBIDO detrás de texto de lectura y cerca de inputs de formulario.**
- Máximo una viñeta densa (h50+) por viewport de scroll.

### 5.2 Guilloché (nuevo, exclusivo de Sign)

Bandas de ondas sinusoidales entrelazadas (paths SVG con Q/T, 4–6 capas, dos de ellas a opacity .5) y rosetas (elipses rotadas). Trazo 0.6–0.8px, en SEAL o INK, nunca relleno.

Uso: bandas divisorias entre actos de la landing (una tras el hero como mínimo), marco del certificado en `#/invite`, banda de cierre en footer.

### 5.3 Diferencias con VerusKey (no heredar)

- NO materialización ASCII del agente (track congelado).
- NO bordes disueltos: en Sign los bordes son firmes y cerrados — un contrato no se disuelve.
- NO turquesa saturado: el drama lo pone Caslon, no el color.

---

## 6. Ilustraciones (4 piezas — extraer de `verus-sign-illustration-layer.html`)

### A. Roseta guilloché — emblema de la casa
- Construcción: 8 elipses (rx 52 / ry 20) rotadas en pasos de 22.5° en SEAL stroke .7; círculos concéntricos INK (r 55, 67 dasharray, 70); texto circular Plex Mono 8.5px "VERUS SIGN · TRUE SIGNATURE · EST. 2026 ·" sobre textPath; centro círculo BOND r 22 con "×" Caslon itálica 30px.
- **Regla de escala: bajo 100px, versión simplificada de 4 elipses** (el guilloché denso se empasta).
- Ubicación: hero (pequeña, sobre el eyebrow, ~72px), certificado `#/invite` (grande, presidiendo), footer (reducida).

### B. La bóveda — viñeta mayor del escrow (§2)
- Es el ÚNICO momento de tinta densa de la landing. Reemplaza cualquier diagrama de cajas.
- Elementos: rayos radiantes finos (stroke .55, opacity .5) desde el centro de la bóveda; arco de "nube" de hatching h10 que corta los rayos (cita al reverso del billete de un dólar); bóveda con frente BOND, tapa h25, lateral h50; puerta circular con anillo h10 y 8 tuercas; cerradura central = círculo SEAL con "×"; línea de suelo con hatching de apoyo; tres firmas en la base — BUYER / ARBITRATION / SELLER, cada una con "×" Caslon y línea de firma debajo; banda inferior Plex Mono: `USD · BACKED BY U.S. TREASURY BILLS · NO BANK INVOLVED`.
- Overlay funcional (añadir sobre el SVG maestro): flechas de flujo finas con etiquetas Plex Mono 8.5px — `DEPOSITS` (buyer→bóveda, INK sólida), `RELEASES` (bóveda→seller, SEAL discontinua), `ON DISPUTE ONLY` (arbitration→bóveda, INK punteada).

### C. Pictogramas de educación — serie de 3 (§1, uno por panel, ~120px, sobre el título)
- i "Se ejecuta a sí mismo": documento con líneas de texto, cláusula resaltada en h10 con borde SEAL, flecha circular SEAL alrededor.
- ii "Nada sale del navegador": marco de navegador (3 puntos), documento interior cubierto de h10, cerradura circular SEAL con "×", flecha punteada que sale cortada por un trazo WAX.
- iii "El contrato gana manos": documento con cláusula h10, monedas $ con hatching emergiendo, trayectorias SEAL finas.
- Reglas de serie: trazo cuerpo 1.1–1.2px, detalle 0.8–0.9px; SOLO h10 y h25; SEAL únicamente en el elemento que cuenta la historia de cada pictograma.

### D. La plancha invertida — sección oscura §4
- Concepto: la página es papel impreso; la única sección oscura es la plancha de impresión. Mismas formas, tinta invertida: BOND y VERDIGRIS como líneas sobre INK.
- Elementos: roseta de 4 elipses en VERDIGRIS con anillo BOND y texto circular "WHY THESE CONTRACTS HOLD · § · § · § ·"; esquinas de plancha (escuadras BOND); paneles laterales de hatching BOND a opacity .35.
- Posición: lateral/fondo de la sección, **nunca detrás del texto de las taglines**.

---

## 7. Landing (`#/`) — estructura y copy exacto

Las secciones se numeran como cláusulas de contrato (§1, §2...) con el símbolo § en Caslon SEAL. Esta numeración es semántica, no decorativa: la página ES un documento.

### 7.1 Hero
- Roseta A pequeña centrada → eyebrow mono: `§ VERUS SIGN — TRUE SIGNATURE`
- H1 (Caslon, "your signature" en itálica): `Your password is your signature.`
- Sub: `Sign intelligent contracts with a single 22-character key. No email. No account. No one — not even us — knows who you are.`
- **Campo línea-de-firma** (elemento firma del sistema): label mono `SIGN IN TO THE CLOSED BETA`; línea inferior 1.5px INK; "×" Caslon itálica 24px a la izquierda; input transparente Plex Mono, placeholder `Enter your 22-character key`; metadata bajo la línea: izquierda contador vivo `0 / 22` (se actualiza al tipear, pasa a SEAL al llegar a 22), derecha `never leaves your browser`.
- CTAs: botón primario SEAL `Enter with your key` (deshabilitado hasta 22 chars) + link `Don't have an invite? Request one →` (→ `#/request`).
- Fine print: `Your key is generated and held only by you. 22 characters of mixed entropy resist brute-force search at any scale we can model — including quantum-assisted attacks.* Audit the open-source code.`

### 7.2 Banda guilloché divisoria (SEAL, 44px)

### 7.3 §1 — What is an intelligent contract?
Tres paneles con pictograma C arriba:
- i. `A contract that executes itself` / `Its conditions, obligations and rules are read from plain English — and enforced automatically, under the rules you wrote. Bring intelligence to your real-world contracts.`
- ii. `Read by math, not by AI companies` / `We analyze your contract with natural-language processing running entirely in your browser.` + caja privacy (fondo seal-soft): `Nothing is ever sent to any AI provider — not Anthropic, not anyone. Your contract never leaves your machine.`
- iii. `Capabilities that never existed` / `Executable clauses: money that moves when conditions are met, penalties that apply themselves, escrow without a bank. Your contract gains hands.`

### 7.4 §2 — One clause, shown live: the escrow deposit
Layout 2 columnas: viñeta B a la izquierda; a la derecha caja de cláusula (borde INK, Plex Mono) + 3 claims con marcador §:
- Cláusula: `"Create a joint account among Buyer, Seller and the Arbitration Chamber. Deposit the purchase amount. On dispute, the Chamber decides its destination; otherwise, funds release directly to Seller."`
- Claims: `No banks are involved. Funds move with cryptographic signatures — like yours.` / `Real dollars, backed under the GENIUS Act: your money sits in U.S. Treasury bills while the parties decide its destination.` / `The arbitration path is pre-linked: you know the forum and who decides, before anyone signs.`
- Pie de viñeta: `UP TO 8 PARTIES PER ACCOUNT`

### 7.5 §3 — What you can write into a contract
Retícula 3×2 con bordes hairline, SIN ilustración:
`Joint accounts & escrow` · `Digital organizations` · `Conditional payments` · `Loans against contracts` · `Registry & notary functions` · `Open to anyone` (descripciones cortas en el mockup de referencia).

### 7.6 §4 — Taglines (ÚNICA sección oscura, fondo INK)
Ilustración D lateral. Eyebrow VERDIGRIS: `§4 — WHY THESE CONTRACTS HOLD`. Cuatro líneas Caslon 24px separadas por hairlines, palabra clave en itálica VERDIGRIS:
- `Our contracts are secure because they're intelligent — intelligence built from cryptography.`
- `Our contracts are secure because they're backed — Treasury-bill dollars under the GENIUS Act.`
- `Our contracts are secure because the cryptography resists quantum-scale attacks.`
- `Our contracts are secure because we don't know who you are — you sign only with your signature.`
Párrafo de justicia (13.5px, 65% opacidad): `Private arbitration in America is powerful — and expensive, complex, out of reach. Every Verus contract ships with its arbitration path pre-linked: forum known, decider known, everything anticipated. We're democratizing access to justice by making contracts predictable.`

### 7.7 §5 — For the lawyer who writes it
Dos columnas, SIN ilustración. Izquierda: H2 `Write it once. Earn every time it's used.` + párrafo de comisiones embebidas + línea discreta única sobre el marketplace: `Standardized, customizable contracts are discoverable inside the platform.` Derecha: ledger Plex Mono (tabla de usos y comisiones — usar las cifras del mockup o rotularlas `example figures` en fine print, decisión pendiente del stakeholder: implementar con el rótulo).

### 7.8 §6 — Ready to use today
Card única: `Intermediation of crypto purchase & sale` + `Escrow, arbitration pre-linked, intermediary fee guaranteed. Click, fill the parties, sign. The client never needs to understand the rails — the money just arrives.` + botón ghost `Open this contract` (sin destino en el prototipo, estado disabled con tooltip `Available in the beta`).

### 7.9 Cierre — equipo + footer
- `Built by lawyers and engineers, together.` / `Every clause reviewed by counsel. Every primitive audited in the open. Read the source code.` + botón `Request an invite`.
- Footer: roseta reducida + banda guilloché + fine print del asterisco cuántico: `* Resistance claims are based on key-space entropy (~131 bits) against modeled brute-force search, including quantum-assisted (Grover-type) attacks.`

---

## 8. Vista `#/invite` — código de invitación (M2)

Certificado centrado: doble borde (1.5px INK exterior, 1px ink-35 interior separados 8px), roseta A grande arriba, eyebrow `CLOSED BETA · BY INVITATION`, H1 `Present your invitation`, sub `Your invite code and your 22-character key are all it takes to create your identity and start signing.`

- Campo: label `INVITE CODE`, input centrado letter-spacing .18em, placeholder `VS-XXXX-XXXX`. Auto-formatear a mayúsculas e insertar guiones al tipear.
- Botón full-width `Verify invitation`.
- Estados: (a) código con formato inválido al blur → error WAX `Codes look like VS-XXXX-XXXX — check yours and try again`; (b) simular verificación: cualquier código bien formado muestra 900ms de estado `Verifying…` y luego transiciona a un paso de creación de key (puede ser un placeholder con la línea de firma y el contador 0/22, reutilizando el componente del hero).
- Link inferior: `Don't have a code? Request an invite — we review every request personally.` (→ `#/request`)

---

## 9. Vista `#/request` — flujo de invitación (M3 → M4/M5)

### Paso 1 (M3): Tell us who you are
Eyebrow `REQUEST AN INVITE · STEP 1 OF 2`. Sub: `Don't have an invite? No problem — we can give you one.`
Dos choice-cards (borde SEAL + fondo seal-soft al seleccionar):
- `I'm an intermediary` / `I close deals between parties and I want contracts that guarantee my intermediation fee.` (glifo §)
- `I'm a lawyer` / `I draft contracts and want to make them executable — and earn when they're used.` (glifo ×)
Botón `Continue` deshabilitado hasta seleccionar.

### Paso 2a (M4): rama intermediario — In which area?
Grid de chips multi-select (2 columnas), estados: reposo borde ink-35, hover borde SEAL, seleccionado fondo SEAL texto BOND:
`Real estate` · `Car dealing` · `Business brokerage` · `Remittance / money transfer` · `Insurance` · `Freight & logistics` · `Loans & mortgages` · `Escrow & settlement` · `Art, yachts & aircraft` · `Recruiting / staffing` · `Import–export` · `OTC / crypto desk` · `Other…` (ancho completo; al seleccionar, revela input de texto libre).
Campo email: label `EMAIL — WHERE WE SEND YOUR INVITE`. Botón `Send my request` (requiere ≥1 chip + email válido).

### Paso 2b (M5): rama abogado — Your credentials
Campos en orden:
1. `BAR ADMISSION — BAR, STATE, YEAR` placeholder `e.g. New York State Bar, 2014`
2. `LINKEDIN PROFILE` — validar que contenga `linkedin.com/`; error WAX: `Enter the full URL — e.g. linkedin.com/in/jsmith`
3. `EMAIL` — validación de formato estándar
4. `TELL US A BIT ABOUT YOU` textarea, placeholder exacto: `I've been a licensed attorney in [state] since [year]. I practice in [areas]. I heard about Verus Sign through [source].`
Botón `Send my request`. Fine print: `Requests are reviewed personally. We only use your email to send the invite.`

### Confirmación (ambas ramas)
Vista de éxito reutilizando el marco de certificado: H1 `Request received.` + `We review every request personally. If it's a fit, your invite code arrives by email.` + link `← Back to Verus Sign`.

### Patrón de errores (global)
Bloque bajo el campo: fondo wax-soft, texto WAX 12px, prefijo `✕` en mono. Los errores nunca se disculpan y siempre dicen cómo corregir. Aparecen al blur o al intentar enviar, nunca mientras se tipea por primera vez.

---

## 10. Interacción y estados globales

- **Focus**: borde VERDIGRIS + `box-shadow: 0 0 0 3px rgba(74,155,140,.18)`. Visible SIEMPRE con teclado.
- **Hover en botones SEAL**: oscurecer ~8% (`#194E3D`), transición 120ms. Sin transformaciones ni sombras.
- **Contador del hero**: vivo por keystroke; en 22+ pasa a SEAL y habilita el CTA.
- **Motion**: máximo permitido — un fade-up sutil (12px, 400ms) por sección al entrar al viewport, y las flechas de flujo del escrow dibujándose (stroke-dashoffset) cuando §2 entra al viewport. Nada más. Respetar `prefers-reduced-motion: reduce` desactivando todo.
- **Responsive**: breakpoint único a 900px — columnas a una, paneles apilados, hero H1 a 36px, viñeta B escala fluida (SVG con viewBox), chips del M4 siguen a 2 columnas hasta 480px y luego a 1.
- Password/key inputs: `type="password"` con toggle mostrar/ocultar en mono (`SHOW`/`HIDE`) alineado a la derecha de la línea de firma.

---

## 11. Checklist de aceptación (verificar antes de entregar)

**Sistema**
- [ ] Cero gradientes, cero sombras difusas, cero border-radius mayor a 2px
- [ ] VERDIGRIS solo aparece en focus/hover (y como línea en §4)
- [ ] Una sola sección oscura en toda la landing
- [ ] Máximo una viñeta densa por viewport; §3, §5 y formularios sin ilustración
- [ ] Ningún hatching detrás de texto corrido ni junto a inputs
- [ ] La "×" es Caslon itálica en todas sus apariciones

**Copy**
- [ ] Claim cuántico solo en forma calibrada + asterisco con fine print de entropía
- [ ] La frase de privacidad anti-IA aparece literal en §1-ii
- [ ] Marketplace mencionado exactamente una vez, en una línea, en §5
- [ ] Cero jerga cripto en titulares (blockchain solo puede aparecer en fine print)
- [ ] Botones con verbo de acción exacto; el mismo nombre de acción en todo el flujo

**Funcional**
- [ ] Tres rutas hash funcionan y el logo vuelve a `#/`
- [ ] Contador 0/22 vivo, CTA gated
- [ ] Rama intermediario/abogado con validaciones y errores WAX descritos
- [ ] Vista de confirmación en ambas ramas
- [ ] Sin localStorage/sessionStorage
- [ ] Teclado: tab recorre todo con focus visible; Enter envía en formularios
- [ ] `prefers-reduced-motion` respetado
- [ ] Se ve correcto a 380px, 768px y 1280px

---

## 12. Qué NO hacer (resumen final)

- No inventar secciones, testimonios, logos de clientes ni métricas no especificadas.
- No agregar dark mode: solo existe la sección-plancha §4.
- No usar iconografía de librerías (lucide, etc.): toda imagen es SVG grabado propio según §6.
- No suavizar el modelo sin-recovery con promesas tipo "never lose it": el contrato de UX es "solo tú tienes la llave".
- No convertir el prototipo en múltiples archivos ni añadir tooling: un HTML, cero fricción.
