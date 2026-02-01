# Proyecto Final (Capstone): Intercambio Global de Salud

Bienvenido al desafío final. Aquí es donde demuestras que has asimilado la mentalidad de arquitecto. No hay tutoriales, solo requisitos, restricciones y tus decisiones.

## 1. El Escenario: "MediLink Global"

Una coalición de hospitales de la Unión Europea y América Latina te ha contratado para construir **MediLink Global**, una plataforma para el intercambio seguro de historiales médicos transfronterizos.

### Requisitos de Negocio
1.  **Interoperabilidad:** Un médico en Madrid debe poder consultar las alergias de un turista brasileño accidentado en tiempo real.
2.  **Privacidad Extrema:** Los datos médicos completos NUNCA deben almacenarse centralmente. Deben residir en el hospital de origen y ser consultados "on-demand" solo cuando el paciente lo autorice.
3.  **Auditoría Inmutable:** Cada acceso a un registro médico debe quedar grabado para siempre. Nadie (ni los administradores) debe poder borrar logs de acceso.
4.  **Resiliencia:** Si la red de hospitales de Brasil se cae, el sistema en Europa no debe colapsar (aunque no se puedan consultar datos de Brasil).

### Requisitos Técnicos (Restricciones)
*   **Volumen:** 50 millones de pacientes potenciales.
*   **Latencia:** La ficha de emergencia (Sangre/Alergias) debe cargar en < 3 segundos, incluso con conexiones transatlánticas.
*   **Formatos:** Los hospitales usan estándares antiguos (HL7 v2) y modernos (FHIR). Tu sistema debe entender ambos.

---

## 2. Entregables

No vas a escribir código. Vas a entregar el diseño completo en un Repositorio de GitHub (simulado o real) con la siguiente estructura:

### A. Visión (`Vision.md`)
Un documento ejecutivo que define:
*   Los **Drivers Arquitectónicos** principales (mínimo 3).
*   El mapeo de requisitos de negocio a decisiones técnicas.
*   Los supuestos que has hecho (ej: "Asumimos que todos los hospitales tienen internet estable").

### B. Modelo C4 (Diagramas)
*   **1 x Diagrama de Contexto:** MediLink vs Médicos, Pacientes y Sistemas Hospitalarios Externos.
*   **1 x Diagrama de Contenedores:** ¿Microservicios? ¿Colas? ¿APIs? ¿Bases de datos de caché? Muestra la tecnología elegida.
*   **1 x Diagrama de Despliegue:** ¿Nube? ¿On-premise? ¿Regiones?

### C. Los 5 ADRs Obligatorios
Debes documentar formalmente estas 5 decisiones usando la plantilla del curso:
1.  **Base de Datos:** ¿Qué tecnología usas para el índice de pacientes? (SQL, NoSQL, Grafo...).
2.  **Estilo de Comunicación:** ¿REST, GraphQL, gRPC o Mensajería Asíncrona?
3.  **Seguridad:** ¿Cómo autenticas a un médico de otro continente? (OAuth2, mTLS...).
4.  **Estrategia de Despliegue:** ¿Kubernetes, Serverless, VMs?
5.  **Observabilidad:** ¿Cómo trazas una petición que viaja por 3 países?

---

## 3. El Elemento del Caos

**¡ALTO!** Tu diseño no está completo.

Para aprobar este proyecto, debes incorporar explícitamente **UNA** de las "Restricciones del Caos" del [Módulo 4](../modules/epoca-4-katas/04-katas-arquitectura.md):

*   **Opción A:** Recorte de Presupuesto (40%).
*   **Opción B:** Soberanía de Datos (Híbrido).
*   **Opción C:** Integración Legado (Mainframe).

En tu `Vision.md`, debe haber una sección dedicada llamada **"Adaptación al Caos"** donde expliques cómo tu diseño sobrevivió a esta restricción.

---

## Evaluación

Tu proyecto será evaluado utilizando la [Rúbrica de Evaluación](../evaluation-rubric.md). Asegúrate de leerla antes de entregar.

¡Buena suerte, Arquitecto!
