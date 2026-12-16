# Apuntes de clase · 2/12

> Notas tomadas en la clase en vivo. Complementan el [resumen de la U4](/modulo-1/unidad-4/README.md) (roadmap y backlog).

## Roadmap

Un **roadmap de producto** es un documento que describe el **progreso, la visión y la dirección de un producto** a lo largo del tiempo. Es una **herramienta visual** que ayuda a alinear a los equipos de desarrollo y a otros departamentos de la organización.

Es una guía que ayuda a:

- Priorizar las tareas.
- Gestionar los recursos y procesos.
- Anticipar desafíos.
- Adaptar la estrategia del producto.
- Entregar un producto exitoso.

| ✅ ES | ❌ NO ES |
|---|---|
| Una herramienta para **comunicar la estrategia y la propuesta de valor** | Un **Gantt** de implementación |
| Un **mapa** para alinear a los equipos | Un **backlog** |
| **Dinámico** | Un **compromiso grabado en piedra** |

> Conexión con la U4: el objetivo principal del roadmap es **comunicar cómo va a evolucionar el producto según la información actual**, y lo que importa es el **proceso de planificar** más que el documento ("los planes no valen nada, pero planear es esencial").

## Backlog: el método ICE Score

Del libro ***Hacking Growth*** (Sean Ellis y Morgan Brown), un framework para **priorizar** ideas o ítems del backlog puntuando tres factores:

```mermaid
flowchart LR
  I["💥 I · Impacto<br/>¿qué tan grande es el<br/>potencial impacto<br/>económico?"] --> S((ICE<br/>Score))
  C["🎯 C · Confianza<br/>¿qué tan seguros estamos<br/>de que va a funcionar?"] --> S
  E["🛠️ E · Esfuerzo<br/>¿cuánto esfuerzo técnico<br/>necesito para<br/>desarrollarlo?"] --> S
```

| Letra | Pregunta |
|---|---|
| **I · Impacto** | ¿Qué tan grande es el potencial del impacto económico? |
| **C · Confianza** | ¿Qué tan seguros estamos de que eso va a funcionar? |
| **E · Esfuerzo** | ¿Qué tanto esfuerzo técnico necesito para desarrollar esto? |

> **Cómo se usa (complemento):** se puntúa cada factor (por ejemplo de 1 a 10) y se combinan; se priorizan los ítems con mayor puntaje. En el **Esfuerzo** la escala va al revés que las otras dos: cuanto **menos** esfuerzo, **más** puntos (en algunas versiones se lo llama *Ease*, facilidad). Esto no estaba en los apuntes: confirmalo con el material de clase.

Conexión: es la misma lógica que **Valor vs Complejidad** de [M2 · U2](/modulo-2/unidad-2/README.md), con un factor extra de **confianza**.

## Fichas de repaso de esta clase

<details>
<summary>1. ¿Qué es un roadmap de producto?</summary>

Un documento **visual** que describe el **progreso, la visión y la dirección** del producto en el tiempo, y alinea a desarrollo y a otras áreas.

</details>

<details>
<summary>2. ¿Qué NO es un roadmap?</summary>

No es un **Gantt** de implementación, no es un **backlog** y no es un **compromiso grabado en piedra**: es dinámico.

</details>

<details>
<summary>3. ¿Qué significa ICE y de dónde sale?</summary>

**Impacto, Confianza y Esfuerzo**. Sale del libro *Hacking Growth*. Sirve para priorizar el backlog.

</details>
