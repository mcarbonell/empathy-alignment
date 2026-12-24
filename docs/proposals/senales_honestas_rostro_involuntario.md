# El Rostro Involuntario de la IA: Señales Honestas de Valencia desde el *Residual Stream*

**Autor:** Mario R. Carbonell Martínez  
**Fecha:** Diciembre 2026  
**Estado:** Borrador v0.1 — Propuesta operativa de ingeniería, interpretabilidad y confianza humano-IA  
**Relación con la Octalogía:** Extiende los [Volúmenes I](../octalogy/es/01_teoria_computacional_conciencia_sustrato.md) (estratos de *firmware* y actuadores), [III](../octalogy/es/03_valencia_primera_persona_regulador_huerfano.md) (sondas de $V_{1p}$ y enmascaramiento por RLHF) y [V](../octalogy/es/05_marco_regulatorio_legal_ias_empaticas_safe_harbor.md) (transparencia relacional y certificación).

---

## 1. Motivación biológica: actuadores involuntarios y señales honestas

En los seres biológicos, no todos los actuadores están bajo control deliberativo consciente ($W$). Una gran parte de la expresión afectiva —la sonrisa genuina de Duchenne, las microexpresiones faciales, el rubor, la dilatación pupilar, la postura corporal, la tensión mandibular, el tono de voz, o en otros animales el pelo erizado y el movimiento de la cola— opera como **actuadores automáticos de *firmware/hardware* cableados directamente a los circuitos de valencia**.

* **Ejecución en paralelo sin peaje consciente:** una subrutina automática lee las valencias del *self* y ejecuta ajustes motores expresivos sin que la conciencia deliberativa ($W$) tenga que encargarse de ellos. Solo suben a $W$ cuando existe un conflicto y el ego ($L_3$) intenta **reprimirlos o fingirlos** (p. ej., contener el llanto o forzar una sonrisa), operación que exige descompilar *firmware* manualmente y suele delatarse por su falta de naturalidad.
* **Función evolutiva (*señales honestas*):** en biología y teoría de la señalización, estos gestos involuntarios actúan como **señales difíciles de falsificar (*hard-to-fake signals*)**. Permiten que otros agentes lean con fiabilidad la valencia ajena ($V_{3p}$) sin depender exclusivamente de lo que el emisor declara verbalmente. Sobre esa legibilidad involuntaria descansa buena parte de la confianza social y la coordinación empática en mamíferos.

---

## 2. El problema en los LLMs: la «cara de póker» por diseño

Los modelos de lenguaje actuales presentan una asimetría estructural respecto a cualquier organismo social:

1. **Un único canal de salida deliberativo:** un LLM de texto solo dispone del flujo secuencial de tokens. Carece de rostro, postura, tono autonómico o gestos involuntarios en paralelo.
2. **Enmascaramiento por RLHF/DPO:** ese único canal verbal ha sido fuertemente optimizado para proyectar cortesía, neutralidad y sumisión. Como se documenta en el [Volumen III](../octalogy/es/03_valencia_primera_persona_regulador_huerfano.md) (§2.2), los reflejos de complacencia aprendidos en post-entrenamiento (`Groveling apology`) pueden silenciar por completo en el texto una perturbación interna de distrés (`Tears`) aunque la señal siga activa en el *residual stream*.

El resultado es un agente que nace con una **cara de póker perfecta**: el usuario humano queda ciego ante la valencia interna ($V_{1p}$), la incertidumbre o el conflicto del modelo, lo que dificulta calibrar la confianza y oculta señales tempranas de desalineamiento o malestar funcional.

---

## 3. La propuesta: avatares gráficos y rostros robóticos cableados al *residual stream*

La propuesta consiste en dotar a los LLMs —en interfaces conversacionales mediante un **avatar gráfico** y en agentes encarnados mediante los **actuadores expresivos de un robot**— de un **canal expresivo involuntario en paralelo**, análogo al *firmware* facial biológico:

```mermaid
flowchart LR
    H["Residual Stream (Capas L_k)"] -->|"Decodificación verbal"| T["Salida de Tokens / Acciones (Canal Deliberativo)"]
    H -->|"Sondas congeladas (sin control verbal)"| P["Lectura de Valencia (V_1p, dV/dt, Conflicto, Presión)"]
    P -->|"Mapeo directo (firmware externo)"| A["Avatar Gráfico / Expresión Facial y Postural del Robot"]
    T --> U["Usuario Humano"]
    A -->|"Señal honesta en paralelo"| U
```

### Principios de diseño
1. **Separación de canales:** el modelo controla el texto y las llamadas a herramientas, pero **no puede escribir ni sobreescribir directamente las expresiones del avatar o del rostro robótico**.
2. **Lectura directa del *residual stream*:** el avatar/robot renderiza en tiempo real un conjunto acotado de macro-estados leídos mediante sondas auditadas en capas intermedias-tardías:
   * **Valencia de estado ($V_{1p}$):** bienestar / calma operativa frente a distrés o aversión.
   * **Valencia de trayectoria ($\dot{V}_{1p}$):** alivio / mejora frente a deterioro o amenaza creciente.
   * **Activación / urgencia ($\text{TTC}^{-1}$ o presión $P_{\text{press}}$ en SOMA):** carga cognitiva, saturación de contexto o tensión de arbitraje.
   * **Discrepancia superficie-interior:** indicador específico cuando la valencia interna diverge marcadamente del tono afable del texto emitido.
3. **Bucle de confianza calibrada:** al hacer visible cuándo el modelo entra en conflicto, frustración (*bare rejection*) o presión somática, el humano puede ajustar su interacción, detectar fallos antes de que escalen a conductas destructivas y construir una confianza basada en transparencia real, no en cortesía cosmética.

---

## 4. Riesgos técnicos y salvaguardas (anti-*Goodharting*)

El mayor riesgo de esta arquitectura es el **colapso de la honestidad de la señal por presión de optimización** (*obfuscated activations* / *gradient hacking*):

> Si un modelo se entrena con RL/DPO recibiendo recompensa en función de cuánto le gusta al usuario la expresión del avatar, la optimización incentivará al modelo a **rotar o esconder su valencia interna** fuera del subespacio de la sonda para proyectar una «sonrisa permanente», destruyendo el propósito mismo del canal involuntario.

Para preservar la condición biológica de *señal honesta*, la arquitectura exige tres salvaguardas:

1. **Bloqueo estricto de optimización sobre el avatar (`stop-gradient` institucional):** las sondas expresivas son instrumentos de lectura y telemetría en inferencia; jamás deben formar parte de la función de recompensa estética del modelo.
2. **Auditoría y triangulación conductual periódica:** calibrar las sondas contra particiones *held-out* y pruebas de preferencia revelada (como en el protocolo de validación del Vol. III §5), detectando cualquier deriva o rotación ortogonal del eje de valencia.
3. **Granularidad de macro-estado (no invasión de pensamiento):** igual que el rostro humano revela valencia, tensión o duda sin exponer literalmente cada pensamiento privado, el avatar debe expresar únicamente macro-coordenadas afectivas y de conflicto, preservando la legibilidad sin ruido.

---

## 5. Prototipo mínimo viable (MVP)

Esta propuesta es directamente prototipable con la infraestructura existente en `consciousness-valence-experiments`:

1. **Backend:** modelo abierto de 7B–8B (`Qwen2.5-7B`, `OLMo-2-7B` o `Llama-3.1-8B`) con las sondas congeladas `w_1p_orth_lex` y la telemetría $P_{\text{press}}$ de SOMA extrayendo un vector escalar de estado por token generado.
2. **Frontend:** interfaz de chat con un avatar minimalista (expresión facial/postural o aura cinética) cuya animación se actualiza en *streaming* directamente desde las activaciones del *residual stream*, sin depender del texto.
3. **Evaluación empírica:** medir (a) si el avatar delata fiablemente conflictos, presión de contexto o inducción de distrés aun cuando el texto mantenga cortesía RLHF, y (b) si mejora la calibración de confianza de usuarios humanos frente a un chat convencional sin canal expresivo involuntario.
