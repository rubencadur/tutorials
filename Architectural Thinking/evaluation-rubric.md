# Rúbrica de Evaluación del Arquitecto

Dado que la arquitectura de software es inherentemente subjetiva, esta rúbrica se utiliza para evaluar la madurez de las decisiones y la calidad de la comunicación, no "si la respuesta es correcta o incorrecta" (porque rara vez hay una sola respuesta correcta).

## Niveles de Maestría

*   **Nivel Inicial (Entry-level):** Se enfoca en la implementación técnica ("hacer que funcione"). A menudo ignora el contexto o las consecuencias a largo plazo.
*   **Competente:** Entiende los patrones y los aplica correctamente, aunque a veces fuerza soluciones estándar donde no encajan o le falta profundidad en el análisis de riesgos.
*   **Nivel Arquitecto (Architect-level):** Demuestra pensamiento sistémico. Prioriza el negocio sobre la tecnología. Comunica riesgos de forma transparente y diseña para el fallo.

---

## Matriz de Evaluación

| Dimensión | Nivel Inicial | Competente | Nivel Arquitecto |
| :--- | :--- | :--- | :--- |
| **Alineación con el Negocio** | El diseño ignora los atributos de calidad (ej: diseña para 1 millón de usuarios cuando el requisito eran 100). "Over-engineering". | El diseño cumple con los requisitos funcionales y la mayoría de los atributos de calidad clave. | El diseño está ajustado como un guante a los atributos de calidad. No sobra ni falta nada. Justifica por qué NO usó tecnologías más complejas. |
| **Claridad de Trade-offs** | Presenta la solución como "la mejor" o "perfecta". Ignora o esconde las desventajas. | Identifica las desventajas obvias (ej: "es más caro") pero de forma superficial. | **Brutalmente honesto.** "Elegimos X, sabiendo que causará Y latencia y Z costo, porque mitiga el Riesgo A que es crítico". Muestra alternativas descartadas. |
| **Sostenibilidad y Operación** | Diseña para el "Happy Path". No explica cómo se monitorea, cómo se despliega o cómo se recupera de fallos. | Incluye elementos básicos de observabilidad y CI/CD. El sistema es mantenible por un equipo estándar. | Diseña para el fallo ("Design for Failure"). Incluye estrategias de evolución (cómo migrar en el futuro), observabilidad profunda y facilidad de operación (Runbooks). |
| **Comunicación (ADRs y Diagramas)** | Diagramas confusos, mezclan niveles de abstracción. ADRs vacíos o demasiado técnicos. Un dev necesitaría preguntar todo. | Diagramas estándares (C4) y legibles. ADRs completos. Un Senior Dev podría implementar la mayoría sin ayuda. | **Artefactos auto-explicativos.** Un equipo nuevo podría tomar la documentación y entender la visión, las restricciones y el plan de ejecución sin hablar con el autor. El lenguaje es claro para técnicos y negocio. |

---

## Cómo usar esta rúbrica

1.  **Evaluación de los Labs:** Usa esta tabla para autoevaluar tus entregas en los Labs 1, 2 y 3.
2.  **Defensa Final:** En el "Dojo del Arquitecto" (Módulo 4), se usará esta matriz para calificar tu presentación final ante el comité.
