# 🎉 Color Party

## Plataforma Integral de Gestión de Eventos, Ventas e Inventario

> **De procesos operativos independientes a una plataforma diseñada alrededor del funcionamiento real del negocio.**

**Caso de estudio desarrollado por [INCORE | Consulting & Dev](https://github.com/RAFA271284)**

---

## 🏢 El proyecto

Color Party es una empresa dedicada a la organización y operación de eventos.

Su funcionamiento involucra diferentes áreas que deben mantenerse coordinadas: atención al cliente, ventas, cotizaciones, agenda, pagos, preparación de eventos, inventario, logística, entrega de materiales y retorno de equipo.

El proyecto parte de una premisa:

> **Antes de desarrollar software, había que entender cómo funciona realmente la empresa.**

Por ello, el desarrollo comenzó con un proceso de análisis y levantamiento de información con las personas involucradas directamente en la operación.

---

## 🎯 El reto

La operación de una empresa de eventos genera información que atraviesa diferentes áreas.

Una venta puede comenzar como una cotización, convertirse en un evento, generar un anticipo, reservar una fecha, requerir determinados artículos de inventario, involucrar personal y vehículos y, finalmente, necesitar controlar la devolución de los materiales utilizados.

Administrar estos procesos de manera independiente puede provocar:

* Información dispersa.
* Duplicidad de registros.
* Falta de visibilidad entre áreas.
* Errores de comunicación.
* Dificultad para conocer disponibilidad.
* Procesos manuales repetitivos.
* Poca trazabilidad sobre materiales.
* Dificultad para conocer el estado real de cada evento.

El reto era diseñar una plataforma donde **ventas, operación e inventario dejaran de funcionar como procesos aislados**.

---

# 💡 La solución

Se diseñó una **plataforma web integral de gestión empresarial**, construida alrededor del flujo operativo real de Color Party.

El sistema busca conectar el ciclo completo:

`Cliente → Cotización → Venta → Evento → Agenda → Inventario → Operación → Retorno`

De esta manera, la información generada durante una etapa puede acompañar al evento durante todo su ciclo operativo.

> **Un mismo evento conecta información comercial, financiera, logística y operativa.**

---

# ⚙️ Principales módulos

## 📅 Agenda

Vista centralizada de los eventos programados.

Permite consultar la operación desde diferentes perspectivas y facilita la coordinación entre las áreas involucradas.

La agenda funciona como uno de los puntos principales para conocer:

* Eventos próximos.
* Fechas comprometidas.
* Información operativa.
* Estado de los eventos.
* Carga de trabajo programada.

---

## 🎉 Eventos

Cada evento concentra la información necesaria para darle seguimiento desde su contratación hasta su cierre.

Puede integrar información relacionada con:

* Cliente.
* Fecha.
* Servicios contratados.
* Pagos.
* Descuentos.
* Productos adicionales.
* Notas.
* Operación.
* Material requerido.
* Estado del evento.

Esto permite reducir la dependencia de información distribuida entre diferentes controles.

---

## 🧾 Cotizaciones

El módulo de cotizaciones permite estructurar el proceso comercial antes de confirmar un evento.

El flujo contempla diferentes responsabilidades dentro de la empresa.

Entre sus funciones se encuentran:

* Creación de cotizaciones.
* Modificación de propuestas.
* Control de descuentos.
* Autorizaciones.
* Registro de anticipos.
* Justificación de determinados cambios.
* Conversión de una oportunidad comercial en operación.

El objetivo es mantener **trazabilidad desde la negociación hasta la ejecución del evento**.

---

## 👥 Clientes y contactos

Centralización de la información necesaria para mantener el seguimiento de clientes y prospectos.

Esto permite relacionar la información comercial con cotizaciones y eventos dentro del mismo sistema.

---

# 📦 Gestión de inventario

El inventario representa uno de los componentes más importantes del proyecto.

En una empresa de eventos no basta con saber:

> “¿Cuántos artículos tenemos?”

También es necesario responder:

> “¿Cuántos están realmente disponibles para el siguiente evento?”

Por ello, el sistema considera diferentes etapas del ciclo de vida del material.

---

## 🏷️ Catálogo de artículos

Estructuración de los diferentes elementos utilizados dentro de la operación.

Permite organizar y clasificar los recursos necesarios para los eventos.

---

## 📤 Salidas de inventario

Los materiales asignados a un evento pueden registrar su salida de almacén.

Esto permite conocer qué artículos:

* Fueron preparados.
* Salieron del inventario.
* Están relacionados con determinado evento.
* Se encuentran temporalmente fuera de disponibilidad.

---

## 📥 Retornos

Al finalizar un evento, el material debe regresar a la operación.

El sistema permite registrar retornos y mantener trazabilidad sobre los artículos que vuelven al inventario.

También contempla situaciones donde el retorno ocurre después de lo esperado.

---

## ⚠️ Daños y pérdidas

Un artículo que regresa físicamente no necesariamente está disponible para volver a utilizarse.

Por ello, la plataforma contempla estados como:

`Disponible` · `En uso` · `Dañado` · `Perdido` · `En reparación`

Esto permite diferenciar entre **existencia física y disponibilidad operativa**.

---

## 🔧 Ciclo de reparación

Cuando un artículo presenta daños, puede entrar en un proceso de reparación antes de regresar al inventario disponible.

De esta forma, el sistema conserva la trazabilidad del material durante todo su ciclo.

---

# 🔄 Flujo integral

Uno de los principales objetivos del proyecto es conectar las distintas áreas del negocio.

Un flujo simplificado puede visualizarse así:

```text
PROSPECTO
   ↓
COTIZACIÓN
   ↓
APROBACIÓN
   ↓
ANTICIPO
   ↓
EVENTO
   ↓
AGENDA
   ↓
PREPARACIÓN
   ↓
INVENTARIO
   ↓
SALIDA
   ↓
OPERACIÓN DEL EVENTO
   ↓
RETORNO
   ↓
REVISIÓN
   ↓
DISPONIBLE / DAÑADO / PERDIDO
```

Cada etapa genera información que puede ser utilizada por la siguiente.

---

# 👤 Roles y responsabilidades

La plataforma contempla diferentes perfiles dentro de la operación.

El objetivo no es que todos los usuarios puedan realizar las mismas acciones, sino que cada área tenga acceso a las herramientas necesarias para su función.

Entre los perfiles contemplados se encuentran áreas como:

* Administración.
* Ventas.
* Operaciones.
* Logística.
* Personal encargado de traslado y manejo de materiales.

Esto permite diseñar flujos y permisos acordes con las responsabilidades reales de cada usuario.

---

# 🔎 Del proceso al software

Una parte fundamental del proyecto ha sido el **levantamiento de procesos**.

Antes de implementar determinadas funcionalidades se analizaron preguntas como:

* ¿Quién realiza esta actividad?
* ¿Cuándo ocurre?
* ¿Qué información necesita?
* ¿Quién puede modificarla?
* ¿Qué sucede si existe una excepción?
* ¿Qué proceso depende de este dato?
* ¿Qué debería ocurrir automáticamente?
* ¿Qué información necesita conservarse como evidencia?

Este análisis permite transformar situaciones operativas en **reglas de negocio implementables dentro del sistema**.

---

# 🧠 Principios de diseño

La plataforma se desarrolla considerando:

`Trazabilidad`

`Integridad de datos`

`Disponibilidad operativa`

`Roles y permisos`

`Automatización`

`Control de excepciones`

`Escalabilidad`

`Experiencia de usuario`

---

# 🛠️ Tecnologías

La solución está desarrollada utilizando tecnologías web modernas.

### Frontend

`Next.js` · `React` · `TypeScript`

### Backend & Datos

`Supabase` · `PostgreSQL`

### Desarrollo

`Git` · `GitHub`

### Arquitectura

`Aplicación Web` · `Base de Datos Relacional` · `Autenticación` · `Roles` · `Reglas de Negocio`

---

# 👨‍💻 Mi participación

Mi participación en Color Party comprende diferentes etapas del desarrollo de la solución.

### 🔎 Levantamiento de información

Entrevistas y análisis de los procesos realizados por las diferentes áreas de la empresa.

### 🧩 Análisis funcional

Transformación de necesidades operativas en funcionalidades y reglas de negocio.

### 🗺️ Diseño de procesos

Documentación de flujos, responsabilidades, excepciones y relaciones entre áreas.

### 🗄️ Modelado de información

Diseño de las relaciones necesarias entre clientes, eventos, cotizaciones, inventario y operación.

### 💻 Desarrollo

Construcción e integración progresiva de los diferentes módulos de la plataforma.

### 🧪 Validación

Revisión de escenarios y casos reales para comprobar que el comportamiento del sistema represente correctamente la operación.

### 🔄 Mejora continua

Evolución de la plataforma conforme aparecen nuevos escenarios y se obtiene retroalimentación de los usuarios.

---

# 📈 Objetivo e impacto

La plataforma busca transformar una operación distribuida en un sistema donde la información pueda acompañar al negocio durante todo el ciclo de un evento.

El objetivo es avanzar hacia una operación:

* **Centralizada**
* **Conectada**
* **Trazable**
* **Organizada**
* **Automatizada**
* **Escalable**

Además de reducir tareas manuales, el sistema busca proporcionar información más confiable para la toma de decisiones.

---

# 📸 Interfaz

> Las imágenes utilizadas en este caso de estudio deberán contener información demostrativa o anonimizada para proteger los datos internos de la empresa.

### Dashboard / Agenda

*Captura próximamente.*

### Gestión de eventos

*Captura próximamente.*

### Cotizaciones

*Captura próximamente.*

### Inventario

*Captura próximamente.*

### Salidas y retornos

*Captura próximamente.*

---

# 🚧 Estado del proyecto

**En desarrollo y evolución continua.**

La plataforma se construye por etapas, incorporando funcionalidades conforme se validan los procesos y reglas de negocio con las personas involucradas en la operación.

Esto permite evitar desarrollar funcionalidades basadas únicamente en supuestos y mantener el sistema alineado con las necesidades reales de la empresa.

---

# 🔐 Privacidad

Este repositorio funciona exclusivamente como **caso de estudio profesional**.

No contiene:

* Código fuente del sistema.
* Credenciales.
* Información privada de clientes.
* Información financiera sensible.
* Datos personales.
* Configuraciones internas de producción.

Las capturas y ejemplos publicados tienen fines exclusivamente demostrativos.

---

# 💭 Aprendizaje del proyecto

Color Party representa una idea fundamental dentro de mi forma de desarrollar soluciones:

> **Digitalizar un negocio no significa convertir sus formatos actuales en pantallas.**

Significa entender por qué existe cada proceso, quién participa, qué información genera, qué excepciones ocurren y cómo se relaciona con el resto de la organización.

Solo después de entenderlo tiene sentido construir la tecnología.

---

# INCORE | Consulting & Dev

### Tecnología aplicada al negocio.

**Consultoría · Desarrollo · Estrategia · Resultados**

> *opero desde adentro · no opino desde afuera.*

---

## 📫 Contacto

**Rafael García Rodríguez**
Consultor & Desarrollador

📍 Guadalajara, Jalisco, México
📱 33 3457 0426
✉️ [garod_rafa@hotmail.com](mailto:garod_rafa@hotmail.com)
🌐 [GitHub / Portafolio](https://github.com/RAFA271284)
