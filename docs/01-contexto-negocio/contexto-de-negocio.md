# Contexto de negocio – HBS Seguros S.A.

**Proyecto:** Portfolio Insurtech – Análisis Funcional, Sistemas y Datos  
**Empresa:** HBS Seguros S.A.  
**País:** Argentina  
**Versión:** 0.1 – Borrador

---

## 1. Propósito del documento

Este documento describe el contexto empresarial y operativo de HBS Seguros S.A., una compañía aseguradora ficticia creada como escenario de práctica para desarrollar un caso integral de análisis funcional, análisis de sistemas y análisis de datos.

Su propósito es establecer una referencia común para comprender el negocio, identificar sus actores, estudiar sus procesos y definir las necesidades de información y los requerimientos de los sistemas.

## 2. Descripción de la empresa

HBS Seguros S.A. es una compañía aseguradora argentina de operación nacional que comercializa productos de diferentes ramos.

La compañía actúa como aseguradora y asume los riesgos de los contratos que suscribe. Comercializa productos propios, evalúa solicitudes, determina condiciones de aceptación, emite pólizas y administra las operaciones relacionadas con sus contratos.

Su casa central se encuentra en Buenos Aires y cuenta con una red comercial distribuida en distintas provincias.

La compañía utiliza canales presenciales, intermediados, digitales y alianzas comerciales para distribuir sus productos.

## 3. Ramos de seguros

La cartera de productos contempla inicialmente los siguientes ramos:

- Automotores: automóviles y motocicletas.
- Hogar: incendio, robo y daños.
- Integral de comercio: comercios y pequeñas empresas.
- Vida: seguros individuales y colectivos.
- Accidentes personales: individuales y colectivos.
- Riesgos varios: coberturas específicas.

## 4. Modelo de negocio

HBS Seguros S.A. es responsable de:

- Diseñar y comercializar sus propios productos.
- Evaluar y aceptar o rechazar riesgos.
- Definir condiciones de cobertura y precios.
- Emitir y administrar pólizas.
- Gestionar siniestros.
- Administrar cobranzas y pagos.

Los intermediarios y aliados comerciales participan en la distribución de los productos, de acuerdo con la modalidad de comercialización correspondiente.

La participación de un intermediario no modifica la condición de HBS Seguros S.A. como entidad aseguradora.

## 5. Canales comerciales

La compañía utiliza los siguientes canales:

1. Productores asesores de seguros (PAS).
2. Brokers y organizaciones de productores.
3. Venta directa digital mediante canales web.
4. Ejecutivos comerciales propios.
5. Alianzas y seguros embebidos.
6. Bancos y entidades financieras.

El modelo comercial combina:

- Venta directa.
- Venta intermediada.
- Venta mediante alianzas.

## 6. Estructura organizacional

Las principales áreas de HBS Seguros S.A. son:

- Dirección General.
- Comercial.
- Suscripción.
- Emisión y Operaciones.
- Siniestros.
- Administración y Finanzas.
- Atención al Cliente.
- Tecnología y Sistemas.
- Datos y BI.
- Legales y Cumplimiento.

## 7. Alcance geográfico y operativo

La compañía opera en todo el territorio argentino.

Sus características operativas son:

- Casa central en Buenos Aires.
- Red de PAS y brokers en distintas provincias.
- Canales digitales de alcance nacional.
- Alianzas con entidades financieras y otras organizaciones.
- Gestión centralizada de operaciones y sistemas.

## 8. Caso práctico inicial: MVP 01

El primer caso práctico del portfolio se centrará en el proceso de gestión de clientes y cotización de seguros automotores.

El objetivo es estudiar cómo una solicitud ingresa a la compañía, cómo se evalúa el riesgo y cómo se genera y presenta una propuesta comercial.

### 8.1. Alcance funcional inicial

El MVP contempla:

- Registro y consulta de clientes.
- Identificación de personas humanas y jurídicas.
- Registro de solicitudes de cotización.
- Identificación del canal de origen.
- Registro de información del vehículo.
- Selección de productos y coberturas.
- Validación de datos y elegibilidad.
- Evaluación automática de riesgos.
- Derivación de casos especiales a suscripción.
- Gestión de solicitudes de información adicional.
- Cálculo de primas estimadas.
- Generación y consulta de cotizaciones.
- Registro de aceptación, rechazo o ausencia de respuesta.
- Conservación del historial de solicitudes y cotizaciones.

### 8.2. Modelo omnicanal

Las solicitudes podrán originarse en cualquiera de los canales comerciales habilitados.

El cliente podrá iniciar una solicitud directamente o recibir asistencia de un intermediario o representante comercial.

Independientemente del canal de origen, las solicitudes deberán ingresar a un proceso común y centralizado de cotización.

### 8.3. Evaluación de riesgos

Se utilizará un modelo mixto:

- Evaluación automática para los riesgos que cumplan las reglas de elegibilidad.
- Revisión de un analista de suscripción para los casos que requieran intervención humana.

Los resultados posibles serán:

- Elegible.
- Requiere revisión.
- No elegible.

El analista podrá aprobar, rechazar o solicitar información adicional.

### 8.4. Gestión de información adicional

Cuando se requieran datos o documentación complementaria:

- El analista deberá especificar qué información falta.
- La solicitud quedará pendiente.
- El cliente o el canal comercial podrá completar la información.
- La información recibida quedará asociada a la solicitud original.
- La solicitud regresará al proceso de evaluación.

### 8.5. Generación y presentación de cotizaciones

Las cotizaciones deberán:

- Estar asociadas a una solicitud.
- Identificar al cliente y el canal de origen.
- Registrar las condiciones comerciales aplicadas.
- Tener una vigencia configurable.
- Poder ser consultadas por el cliente y el canal comercial autorizado.
- Conservar su historial.

Cuando una cotización venza, podrá solicitarse una nueva. Esta se calculará con las condiciones y reglas vigentes al momento de su generación, sin modificar la cotización anterior.

### 8.6. Respuesta del cliente

El sistema deberá registrar tres posibles resultados:

- Aceptada.
- Rechazada.
- Sin respuesta antes del vencimiento.

Cuando una cotización sea aceptada, se registrará la aceptación y se habilitará su derivación al proceso posterior de emisión.

La aceptación no equivale a una póliza emitida.

## 9. Exclusiones iniciales del MVP

Quedan fuera de la primera implementación:

- Emisión efectiva de pólizas.
- Administración integral de pólizas.
- Gestión de endosos y renovaciones.
- Gestión de siniestros.
- Cobranzas y pagos.
- Integraciones productivas con aseguradoras, bancos o terceros.
- Gestión integral de comisiones.
- Desarrollo de todos los canales comerciales.

Estas funcionalidades podrán analizarse en futuras etapas.

## 10. Enfoque del proyecto de portfolio

El proyecto busca demostrar competencias profesionales en:

- Análisis funcional.
- Análisis de procesos de negocio.
- Relevamiento y documentación de requerimientos.
- Modelado de procesos mediante BPMN.
- Modelado de sistemas y datos.
- Consultas y análisis con SQL.
- Análisis exploratorio y tratamiento de datos.
- Definición de soluciones tecnológicas.
- Diseño y validación de APIs.
- Pruebas funcionales y técnicas.
- Documentación y comunicación técnica.

La programación se utilizará cuando aporte valor para comprender, validar o materializar las soluciones propuestas.

La selección de tecnologías se realizará según las necesidades funcionales y técnicas de cada componente, sin imponer una arquitectura antes de conocer los requerimientos.

---

**Estado del documento:** borrador pendiente de revisión y aprobación.