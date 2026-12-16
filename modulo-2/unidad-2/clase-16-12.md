# Apuntes de clase · 16/12

> Notas tomadas en la clase en vivo. Complementan el [resumen de la U2 del Módulo 2](/modulo-2/unidad-2/README.md): User Research y MVP.

## User Research y MVP

> "No hay nada más inútil que hacer con eficiencia lo que no se debe hacer para nada." (**Peter Drucker**)

## El arte de priorizar

- Nuestra **tendencia natural** es **sobrecargar** los productos con características innecesarias.
- Para maximizar las probabilidades de éxito, hay que **mostrarle al mercado solo lo que tenga sentido**.
- El objetivo concreto: **conseguir el mejor y mayor feedback posible**.
- Hay que encarar el **MVP** asumiendo que **quizás no resista el primer combate con el mercado** y que haya que **cambiar el rumbo radicalmente** (pivotar).

Conexión: es la misma idea que el **"MVP real"** de la U2 (¿cómo valido mi propuesta de valor?) y que la frase de Reid Hoffman sobre avergonzarse de la primera versión.

## Experimentos

**¿Para qué se usan?** Son distintas técnicas, que nos da la metodología **Lean**, para **validar hipótesis**: probar rápido para **aprender en el menor tiempo y con el menor costo posible**.

Uno de los principios básicos es iterar con el ciclo **Construir → Medir → Aprender**:

```mermaid
flowchart LR
  C["🔨 Construir<br/>un MVP"] --> M["📏 Medir<br/>qué sucede"] --> A{"🧠 Aprender"}
  A -- "funciona" --> P["Perseverar<br/>con la solución"]
  A -- "no funciona" --> PV["Pivotar<br/>buscar otra"]
  P --> C
  PV --> C
```

También sirven para **repensar o ajustar una solución ya implementada**.

**¿Cuándo se aplican?** En **cualquier etapa** del proyecto: para idear una solución desde cero o para entender cómo **mejorar la conversión de un flujo existente**.

Ejemplos de experimentos en la U2: A/B testing, Concierge, Mystery Shopper, Feature Stub, prueba de humo, MVP en video, Mago de Oz.

## Factores que inciden en la priorización

```mermaid
flowchart TB
  F((¿Priorizo<br/>esta feature?))
  V["1 · 💰 Valor<br/>que agrega al negocio"] --> F
  C["2 · 🧾 Costo<br/>de desarrollarla<br/>y mantenerla"] --> F
  A["3 · 🧠 Aprendizaje<br/>reducción de<br/>incertidumbre"] --> F
  R["4 · 🛡️ Riesgos<br/>que se resuelven<br/>al desarrollarla"] --> F
```

1. El **valor** que agregará al negocio contar con la nueva feature.
2. El **costo** de desarrollar (**y mantener**) la nueva feature.
3. El **grado de aprendizaje** (reducción de incertidumbre) que aportará.
4. Los **riesgos** que se resolverán al desarrollarla.

> Fijate que no es solo **valor vs costo**: también cuenta **cuánto aprendemos** y **qué riesgo sacamos de encima**. Conecta con los criterios de valor del backlog de [M1 · U4](/modulo-1/unidad-4/README.md) y con "empezá por la hipótesis que más te asusta" (Jeff Patton).

## Fichas de repaso de esta clase

<details>
<summary>1. ¿Qué dice la frase de Peter Drucker citada en clase?</summary>

"No hay nada más inútil que hacer con eficiencia lo que no se debe hacer para nada." Por eso primero validamos **qué** hacer.

</details>

<details>
<summary>2. ¿Con qué mentalidad hay que encarar un MVP?</summary>

Mostrando al mercado **solo lo que tiene sentido**, para obtener el **mejor y mayor feedback**, y asumiendo que **quizás no resista el primer combate** con el mercado y haya que cambiar el rumbo.

</details>

<details>
<summary>3. ¿Para qué sirven los experimentos y cuándo se aplican?</summary>

Para **validar hipótesis** rápido, aprendiendo con el menor tiempo y costo, con el ciclo Construir-Medir-Aprender (perseverar o pivotar). Se aplican en **cualquier etapa**, también para mejorar un flujo existente.

</details>

<details>
<summary>4. ¿Qué 4 factores inciden en la priorización de una feature?</summary>

**Valor** para el negocio, **costo** de desarrollarla y mantenerla, **aprendizaje** (reducción de incertidumbre) y **riesgos** que resuelve.

</details>
