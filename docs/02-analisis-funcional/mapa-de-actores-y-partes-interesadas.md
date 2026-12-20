# Mapa de actores y partes interesadas

**Proyecto:** Portfolio Insurtech – Análisis Funcional, Sistemas y Datos  
**Empresa:** HBS Seguros S.A.  
**MVP:** 01 – Gestión de clientes y cotización de seguros automotores  
**Versión:** 0.1  
**Estado:** Borrador de análisis funcional

---

## 1. Objetivo

Identificar las partes interesadas y los actores que participan en el proceso de gestión de clientes y cotización de seguros automotores.

El análisis busca establecer sus intereses, responsabilidades y participación en el proceso, como base para definir posteriormente los requerimientos funcionales, las reglas de negocio, los permisos y los procesos BPMN.

## 2. Clasificación conceptual

Se utilizan las siguientes definiciones:

- **Parte interesada (stakeholder):** persona, grupo, área u organización que puede afectar al proyecto, verse afectada por él o tener interés en sus resultados.
- **Actor del proceso:** persona o rol que participa en una o varias actividades del proceso de negocio.
- **Actor del sistema:** usuario o sistema externo que interactúa directamente con la solución informática.

Un participante puede pertenecer a más de una categoría.

Los canales comerciales no se consideran actores por sí mismos: representan los medios mediante los cuales se inicia o gestiona una operación.

## 3. Partes interesadas internas

| Parte interesada | Interés principal | Participación |
|---|---|---|
| Dirección General | Resultados comerciales, eficiencia y control del negocio | Patrocinio y supervisión |
| Comercial | Captación y seguimiento de oportunidades | Definición de necesidades comerciales |
| Suscripción | Selección y evaluación de riesgos | Definición de criterios y resolución de casos especiales |
| Emisión y Operaciones | Continuidad entre cotización y futura emisión | Recepción de operaciones aceptadas |
| Atención al Cliente | Calidad de atención y seguimiento | Consulta y asistencia sobre solicitudes y cotizaciones |
| Tecnología y Sistemas | Solución funcional, técnica y mantenible | Diseño, desarrollo y mantenimiento |
| Datos y BI | Disponibilidad y calidad de información | Indicadores y análisis del negocio |
| Legales y Cumplimiento | Cumplimiento normativo y controles | Definición de restricciones y obligaciones aplicables |
| Administración y Finanzas | Información económica y financiera | Participación indirecta, pendiente de precisar |

La participación indicada representa el interés inicial identificado para el MVP. No implica que todas estas áreas tengan intervención operativa directa.

## 4. Partes interesadas externas

| Parte interesada | Interés principal | Participación |
|---|---|---|
| Clientes | Obtener cotizaciones adecuadas a sus necesidades | Solicitud, provisión de información y respuesta |
| Productores Asesores de Seguros (PAS) | Comercializar productos y acompañar clientes | Intermediación y gestión de solicitudes |
| Brokers y organizaciones de productores | Gestionar operaciones de sus clientes | Intermediación y seguimiento comercial |
| Bancos y entidades financieras | Ofrecer productos aseguradores a sus clientes | Distribución mediante alianzas |
| Empresas y organizaciones aliadas | Incorporar seguros a sus propuestas comerciales | Canalización de oportunidades |

## 5. Actores humanos del proceso

| ID | Actor | Clasificación | Responsabilidad principal |
|---|---|---|---|
| ACT-01 | Cliente | Externo | Solicitar cotizaciones, proporcionar información y responder ofertas |
| ACT-02 | Productor Asesor de Seguros | Externo | Iniciar solicitudes y acompañar al cliente |
| ACT-03 | Broker | Externo | Canalizar solicitudes y gestionar operaciones de clientes vinculados |
| ACT-04 | Ejecutivo comercial propio | Interno | Gestionar oportunidades y solicitudes comerciales |
| ACT-05 | Representante de entidad aliada | Externo, sujeto a confirmación | Canalizar solicitudes provenientes de alianzas |
| ACT-06 | Analista de Suscripción | Interno | Evaluar riesgos especiales y tomar decisiones técnicas |

## 6. Canales comerciales

HBS Seguros contempla los siguientes canales:

| Canal | Participantes asociados |
|---|---|
| PAS | Cliente y Productor Asesor de Seguros |
| Brokers | Cliente y Broker |
| Venta directa digital | Cliente |
| Ejecutivos comerciales propios | Cliente y Ejecutivo comercial |
| Alianzas y seguros embebidos | Cliente y Representante de entidad aliada |
| Bancos y entidades financieras | Cliente y personal de la entidad asociada |

La identificación del canal de origen debe conservarse durante el ciclo de la solicitud y su cotización.

## 7. Elementos del sistema

Los siguientes elementos no se consideran actores humanos:

| Elemento | Clasificación | Observación |
|---|---|---|
| Sistema de cotización | Solución informática del MVP | Centraliza el proceso de cotización |
| Motor de evaluación de riesgos | Componente funcional | Aplica reglas de elegibilidad y evaluación |
| Portal de PAS | Posible interfaz | Su implementación queda pendiente de definición |
| Portal de brokers | Posible interfaz | Su implementación queda pendiente de definición |
| Canal web directo | Medio de acceso | Permite iniciar solicitudes digitales |

No se identificaron todavía integraciones externas concretas. Su necesidad se evaluará durante el análisis de sistemas.

## 8. Matriz de responsabilidades funcionales

| Actividad | Cliente | Canal comercial autorizado | Suscripción |
|---|---|---|---|
| Iniciar solicitud | Sí | Sí | No |
| Completar información | Sí | Sí, según autorización | No |
| Consultar cotización | Sí | Sí, si está autorizado | Sí |
| Evaluar riesgos especiales | No | No | Sí |
| Aprobar o rechazar riesgo | No | No | Sí |
| Solicitar información adicional | No | No | Sí |
| Aceptar o rechazar cotización | Sí | No | No |

La matriz establece responsabilidades funcionales generales. Los permisos técnicos y las restricciones de acceso se especificarán en una etapa posterior.

## 9. Decisiones funcionales aprobadas

### DF-01 – Separación de responsabilidades comerciales y técnicas

Los canales comerciales pueden iniciar solicitudes, gestionar información y consultar cotizaciones de sus clientes autorizados.

No pueden modificar ni sustituir las decisiones técnicas de evaluación del riesgo, que corresponden exclusivamente al área de Suscripción.

La decisión del cliente sobre la cotización es independiente de la decisión técnica de Suscripción.

### DF-02 – Independencia entre aceptación comercial y emisión

La aceptación de una cotización corresponde al cliente.

La aceptación no implica la emisión automática de una póliza ni significa que exista una cobertura vigente.

La eventual emisión pertenece a un proceso posterior, fuera del alcance del MVP 01.

## 10. Supuestos y cuestiones pendientes

Los siguientes puntos requieren análisis adicional:

1. Determinar si el representante de una entidad aliada pertenece siempre a la organización asociada o puede ser personal propio de HBS.
2. Definir los permisos específicos de PAS, brokers y ejecutivos comerciales.
3. Determinar cómo se establece y valida la relación entre un intermediario y sus clientes.
4. Definir qué datos puede modificar cada actor y bajo qué condiciones.
5. Precisar la participación de Atención al Cliente en la gestión de solicitudes.
6. Determinar si existen sistemas externos que deban integrarse con el proceso.
7. Definir los perfiles y permisos de consulta de Dirección General y Datos y BI.

Estos puntos no deben interpretarse como requisitos aprobados.

## 11. Relación con otros entregables

Este documento servirá como referencia para:

- Modelado del proceso de cotización mediante BPMN.
- Identificación de requerimientos funcionales.
- Definición de reglas de negocio.
- Modelado de casos de uso.
- Definición de roles y permisos.
- Diseño del modelo de datos.
- Diseño de pruebas funcionales.

## 12. Control de cambios

| Versión | Descripción |
|---|---|
| 0.1 | Primera identificación de partes interesadas, actores y responsabilidades. Incorporación de DF-01 y DF-02. |