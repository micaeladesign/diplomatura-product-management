# Apuntes de clase · 9/12

> Notas tomadas en la clase en vivo. Complementan el [resumen de la U1 del Módulo 2](/modulo-2/unidad-1/README.md): herramientas para entender al usuario y trabajar con hipótesis. En el documento de apuntes había imágenes (canvas, persona, ejemplo de la industria financiera, template de journey) que no se pasaron acá: miralas en el doc original o en la presentación de clase.

## Mapa de la clase: qué herramienta en qué etapa

```mermaid
flowchart LR
  A["🧭 Inicio<br/>Lean UX Canvas<br/>organizar y hacer foco"] --> B["🔍 Investigación<br/>User Persona<br/>quiénes son"] --> C["💡 Ideación<br/>Customer Journey<br/>qué viven"]
  H["🧪 Cualquier etapa<br/>Ficha de hipótesis"] -.-> A
  H -.-> B
  H -.-> C
```

## Lean UX Canvas

- **Vista macro** para entender **qué** se está creando, **por qué** y **para quién**.
- Se aplica **al inicio de un proyecto**: sirve para **organizar y hacer foco**.
- **El orden para completarlo es el recomendado** (del 1 al 8).

```mermaid
flowchart TB
  C1["1 · Problema de negocio"] --> C2["2 · Resultados de negocio<br/>(traducibles en métricas)"]
  C2 --> C3["3 · Usuarios<br/>(cuanto más específicos,<br/>mejores ideas en 5)"]
  C3 --> C4["4 · Beneficios para<br/>el usuario"]
  C4 --> C5["5 · Ideas de solución"]
  C5 --> C6["6 · Hipótesis"]
  C6 --> C7["7 · ¿Qué es lo más importante<br/>que tenemos que aprender primero?"]
  C7 --> C8["8 · ¿Cuál es el menor trabajo<br/>para aprenderlo?"]
```

**Lo que remarcó la clase:**

- Los **resultados de negocio (2)** tienen que poder **traducirse en métricas**.
- Cuanto **más específico y concreto** sea el **target (3)**, mejores serán las **ideas del punto 5**.
- Las **ideas de solución (5)** tienen que relacionarse con el **beneficio (4)** que buscan los **usuarios (3)** y, a la vez, resolver el **problema de negocio (1)** con **resultados concretos (2)**.
- **"Hacer chico, equivocarnos chico" (7 y 8):** es más eficiente y menos costoso.

```mermaid
flowchart LR
  U["3 · Usuarios"] --> B["4 · Beneficio"] --> S["5 · Solución"] --> R["2 · Resultados"] --> P["1 · Problema<br/>de negocio"]
```

Conexión: el canvas completo, con el ejemplo de la billetera, está en [M1 · U2](/modulo-1/unidad-2/README.md).

## User Persona

- Herramienta para **documentar quiénes son nuestros clientes**.
- Se aplica en la **etapa de investigación**.
- En clase se vio un **ejemplo real de la industria financiera**.

Conexión: la teoría (Alan Cooper, Persona Grid, primarias, secundarias, servidas y anti-personas) está en la [U1](/modulo-2/unidad-1/README.md).

## Customer Journey

- Una manera **fácil de entender a los clientes**.
- Permite una **interpretación rápida de la experiencia**.
- Ayuda a pensar y entender **lo que vive y transita la persona** con el producto o servicio.
- Se aplica en la **etapa de ideación**.
- Se vio un **template de Journey map**.

> Ojo con la etapa: en la clase el Journey se ubica en **ideación**, mientras que en el material de la U1 aparece dentro de **Empatizar** (divergencia). Las dos cosas conviven: el journey de la situación actual sirve para empatizar, y el journey deseado sirve para idear.

## Ficha de hipótesis

- Pensar en hipótesis es intuitivo, pero **no se vuelve una herramienta cotidiana**: por eso existe un **template**.
- **Da foco** y ayuda a **volver a las hipótesis desde el día a día**.
- Tener una hipótesis para validar ayuda a tener siempre presente **cuál es el rumbo**.
- Se aplica en **cualquier etapa** del proyecto: para idear una solución nueva o para entender cómo mejorar un flujo o producto existente.

Formato de la U1 para completar la ficha:

> **CREEMOS QUE** ‹esta capacidad›
> **RESULTARÁ EN** ‹resultado/outcome›
> **SERÁ CONSIDERADO EXITOSO CUANDO** ‹métrica/s›

## Fichas de repaso de esta clase

<details>
<summary>1. ¿Para qué sirve el Lean UX Canvas y cuándo se usa?</summary>

Es una **vista macro** para entender qué se crea, por qué y para quién. Se usa **al inicio** del proyecto para **organizar y hacer foco**, completándolo en el orden recomendado.

</details>

<details>
<summary>2. ¿Qué relación tienen los bloques 1 a 5 del Lean UX Canvas?</summary>

Las **ideas de solución (5)** tienen que responder al **beneficio (4)** que buscan los **usuarios (3)** y resolver el **problema de negocio (1)** con **resultados medibles (2)**. Cuanto más específico el target, mejores las ideas.

</details>

<details>
<summary>3. ¿Qué significa "hacer chico, equivocarnos chico"?</summary>

Los bloques 7 y 8: aprender primero lo más importante con **el menor trabajo posible**. Es más eficiente y menos costoso.

</details>

<details>
<summary>4. ¿En qué etapa se usa cada herramienta: Persona, Journey, Ficha de hipótesis?</summary>

**User Persona:** investigación. **Customer Journey:** ideación. **Ficha de hipótesis:** cualquier etapa.

</details>

<details>
<summary>5. ¿Por qué existe un template de ficha de hipótesis si pensar en hipótesis es intuitivo?</summary>

Porque **no se vuelve una herramienta cotidiana** por sí sola. El template da **foco** y ayuda a volver a la hipótesis en el día a día, para no perder el rumbo.

</details>
