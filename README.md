# Proyecto integrador Final

## Fundamentos de Computación

**Grupo** 1-A

**Docente:** Ubaldo Narvaez Montoya

**Integrantes:** · Farah Sánchez Yuseff Gael · Giraldo Lizama Jadiel Ernesto · Amairani Yamile Pacheco Uc

**Asignatura:** Fundamentos de computación

# Introducción
El presente proyecto tiene como propósito diseñar y planificar una aplicación web de gestión de incidencias para los activos del Tecnológico de Software, con el fin de ofrecer un canal directo entre los alumnos y el personal encargado del mantenimiento. En este documento se establecen los objetivos, el perfil de los usuarios, los requerimientos funcionales y no funcionales, el alcance de la solución, la organización de actividades y la distribución de responsabilidades del equipo para su implementación.

## 1. Objetivo del proyecto

**Objetivo general:** Desarrollar un sistema de gestión de incidencias vinculado a la base de datos de activos de la universidad, dirigido a los alumnos y al personal de la empresa colaboradora, con el fin de optimizar el canal de comunicación, reducir los tiempos de respuesta y evitar el deterioro mayor de los equipos institucionales.

**Qué se desarrollará:** Una aplicación web funcional con autenticación basada en roles (alumno y personal encargado), formulario de creación de reportes vinculados a activos, opción para sumarse a reportes existentes aumentando su prioridad, y un módulo de seguimiento de estados en tiempo real.

**Para quién estará dirigido:** Principalmente a los alumnos (quienes detectan y reportan las fallas) y al personal encargado de la empresa colaboradora (quienes administran, priorizan y resuelven las incidencias).

**Problema que resolverá:** La falta de un canal directo para reportar fallas, la ausencia de visibilidad sobre su estado de atención y el retraso en el mantenimiento de los activos universitarios.

**Resultado esperado:** Al finalizar el proyecto, el equipo contará con un sistema web funcional y probado en localhost, con su respectivo diseño de base de datos garantizando la integridad de la información. El sistema permitirá que un alumno cree o respalde un reporte y consulte su estado, mientras que el personal encargado podrá visualizar las incidencias ordenadas por prioridad y actualizar su estado.

## 2. Identificación de usuarios y necesidades

El sistema tendrá dos tipos de usuarios. El alumno es el usuario principal y el personal encargado (de la empresa colaboradora) que tiene funciones administrativas de gestión sobre los reportes.

### 2.1. Alumno (El usuario principal)

**Actividades**

- Registrarse e iniciar sesión.
- Consultar los activos registrados.
- Crear un reporte de falla vinculado a un activo.
- Sumarse a un reporte ya existente.
- Consultar el estado de los reportes.

**Necesidades**

- Un canal directo para reportar sin tener que localizar al personal.
- Saber si la falla ya fue reportada por otro compañero.
- Conocer en qué estado se encuentra la atención.
- Un formulario sencillo que pueda usar desde computadora o celular.

### 2.2. Personal encargado

**Actividades**

- Iniciar sesión con su rol.
- Consultar la lista de reportes ordenada por prioridad.
- Revisar el detalle de cada reporte.
- Actualizar el estado de cada reporte.

**Necesidades**

- Contar con los reportes concentrados en un solo lugar.
- Identificar cuáles fallas son más urgentes según el respaldo de los alumnos.
- Evitar atender reportes duplicados.
- Comunicar el avance de la atención sin contactar a cada alumno.

## 3. Requerimientos funcionales

**RF-01. Gestión de acceso y control por rol.** El sistema deberá permitir que el usuario se registre e inicie sesión con sus credenciales, identifique su rol (Alumno o Personal encargado) y habilite únicamente las funciones y permisos correspondientes a dicho rol.

**RF-02. Creación de reportes.** El sistema deberá ofrecer un formulario para crear un reporte, donde el alumno seleccione un activo registrado en la base de datos e ingrese la descripción de la falla. **Resultado esperado:** se guarda el reporte con un folio único, la fecha de creación y el estado inicial (Recibido).

**RF-03. Detección y agrupación de reportes similares.** Antes de guardar un nuevo reporte, el sistema deberá mostrar los reportes abiertos del mismo activo para evitar duplicados. **Resultado esperado:** si ya existe un reporte igual el alumno puede sumarse a él en lugar de crear uno nuevo.

**RF-04. Suma a reportes existentes.** El sistema deberá permitir que un alumno se adhiera a un reporte ya creado, una sola vez por reporte. **Resultado esperado:** se incrementa en uno el contador de alumnos que respaldan el reporte.

**RF-05. Cálculo de prioridad.** El sistema deberá actualizar automáticamente la prioridad de un reporte según el número de alumnos que lo respaldan. Como valores de referencia: Baja (1 a 2 alumnos), Media (3 a 5) y Alta (6 o más). **Resultado esperado:** los reportes con más respaldo aparecen con mayor prioridad.

**RF-06. Consulta y seguimiento de reportes.** El sistema deberá mostrar la lista de reportes con su activo, prioridad y estado actual, y permitir filtrarlos por estado. **Resultado esperado:** el alumno consulta el avance de cualquier reporte sin contactar al personal.

**RF-07. Actualización de estado.** El sistema deberá permitir al personal encargado cambiar el estado de un reporte entre las opciones: recibido, en revisión, buscando solución, a punto de resolverse y resuelto. **Resultado esperado:** el nuevo estado queda guardado y es visible de inmediato para los alumnos.

## 4. Requerimientos no funcionales

**RNF-01. Seguridad de contraseñas.** Las contraseñas deberán almacenarse de manera que estas sean procesadas como una cadena de caracteres con un valor fijo. De este modo el 100 % de las contraseñas almacenadas en la base de datos aparecerán cifradas y ninguna se guardará en texto plano.

**RNF-02. Seguridad en el acceso.** Las funciones del sistema deberán requerir una sesión autenticada y validar el rol en el servidor. En las pruebas, ningún intento de un alumno logra ejecutar funciones exclusivas del personal encargado.

**RNF-03. Rendimiento.** El sistema deberá responder en tiempos cortos las operaciones principales ya sea el iniciar sesión, consulta a la lista de reportes, creación de un reporte y sumarse a uno en condiciones normales de uso. De esa manera, al menos el 90 % de estas operaciones deben responder en 3 segundos o menos.

**RNF-04. Usabilidad y accesibilidad.** La interfaz deberá permitir crear un reporte sin ser tanto problema para el usuario, con formularios etiquetados y diferencia en los textos de la interfaz.

**RNF-05. Compatibilidad y diseño responsivo.** El sistema deberá funcionar en las versiones recientes de Chrome, Edge o Safari, y adaptarse a distintos tamaños de pantalla. De este modo debería de poderse visualizar bien ya sea en la pantalla de un celular o en un monitor de computadora.

**RNF-06. Mantenibilidad.** El código deberá estar organizado de forma organizada y documentada en el repositorio de GitHub. El repositorio incluye un README con las instrucciones de instalación, y todos los cambios se integran a la rama main.

**RNF-07. Integridad de los datos.** La base de datos deberá garantizar la consistencia de usuarios, activos y reportes. Criterio: 0 reportes sin activo asociado y 0 casos de un mismo alumno sumado más de una vez al mismo reporte.

## 5. Alcance y limitaciones

### 5.1. Funciones y características incluidas

- Autenticación y control de acceso con roles de alumno y personal encargado.
- Creación de reportes vinculados a un activo registrado.
- Suma a reportes existentes, con prioridad según el número de reportes.
- Seguimiento de estado de cada reporte.
- Base de datos con usuarios, activos y reportes en un gestor elegido.
- Interfaz web responsiva e interactiva para el usuario.
- Control de versiones en GitHub y desarrollo en Visual Studio Code.

### 5.2. Actividades que podrá realizar el sistema

El sistema permitirá registrar usuarios, iniciar sesión, crear reportes, detectar reportes similares, sumarse a estos, calcular su prioridad, consultar su estado y actualizar el mismo.

### 5.3. Funciones que no se desarrollarán en esta etapa

- **Integración con Teams:** Depende de los permisos y políticas de la institución. Requeriría la autorización, como también el uso de herramientas que no conocemos al momento de su funcionalidad y capacidad.
- **Notificaciones a los alumnos:** Incluir está función implica trabajo adicional a las funciones principales. Requeriría un servicio de correo o mensajería, ya sea un API externo y programación de eventos.
- **Infraestructura propia y alta disponibilidad:** Por el momento realmente no se tiene un presupuesto ni instalaciones para un servidor físico. Requeriría un servidor dedicado o plan de nube de pagos.

### 5.4. Limitaciones

- **Económicas:** no hay presupuesto para servidores físicos, dominio ni servicios de pago.
- **De tiempo:** el proyecto debe completarse dentro del periodo del curso restante.
- **De recursos:** el equipo es de tres integrantes, con experiencia y conocimientos en el área limitados. Además, depende de obtener los datos de los activos de la institución.

### 5.5. Delimitación de la solución

La solución llega hasta el registro, la agrupación, la priorización y el seguimiento de estado de los reportes de falla. No realiza la reparación de los activos, no administra el inventario de la universidad, solo consulta los activos registrados y no se comunica con plataformas externas.

## 6. Descripción general de la solución

### 6.1. Tipo de software

Se desarrollará una aplicación web responsiva para gestionar incidencias en los activos del Tecnológico de Software, pensada para ejecutarse en localhost. El proyecto se trabajará con control de versiones en GitHub y desarrollo en Visual Studio Code.

### 6.2. Cómo resuelve la problemática identificada

En la situación actual, los alumnos reportan fallas en equipos de cómputo, proyectores y mobiliario de manera verbal o buscando por su cuenta al personal de mantenimiento externo, sin contar con un folio, sin saber si alguien más ya reportó la misma falla y sin recibir aviso del avance. Esta solución centraliza los reportes en una plataforma web, vincula cada falla a un activo registrado, permite sumarse a reportes ya abiertos para elevar su prioridad según el respaldo de los alumnos y muestra el estado actual de cada caso (Recibido, En revisión, Buscando solución, A punto de resolverse y Resuelto).

### 6.3. Módulos y componentes principales

- **Módulo de acceso y control por rol:** Administra el registro e inicio de sesión, comprueba las credenciales y el rol del usuario (Alumno o Personal encargado) y habilita únicamente las funciones permitidas para cada perfil.
- **Módulo de reportes, agrupación y prioridad:** Permite elegir un activo registrado, consultar si existen reportes abiertos de una falla similar para evitar duplicados, crear un reporte nuevo con folio y estado inicial Recibido o sumarse una sola vez a un reporte ya creado, ajustando su prioridad de forma automática (Baja de 1 a 2 alumnos, Media de 3 a 5 y Alta de 6 o más).
- **Módulo de seguimiento y actualización de estado:** Muestra la lista de reportes con su activo, prioridad y estado actual, habilita el filtrado por estado y permite al personal encargado modificar el estado de las incidencias.
- **Capa de datos y entorno de trabajo:** Organiza la información de usuarios, activos, reportes y respaldos con reglas de integridad, con pruebas locales en localhost y control de versiones en GitHub.

### 6.4. Interacción de los usuarios con la solución

- **Alumno:** Se registra o inicia sesión, consulta los activos disponibles, revisa si ya hay reportes abiertos de la falla para sumarse a uno existente o crear un reporte nuevo vinculado al activo, y consulta el estado de los reportes filtrándose por estado.
- **Personal encargado:** Inicia sesión con su rol, consulta la lista de reportes ordenada por prioridad para ubicar lo más urgente, revisa el detalle de cada reporte y actualiza su estado para que los alumnos vean el avance de inmediato.

## 7. Organización y priorización de actividades

| Actividad | Importancia | Dependencia | Fechas |
|---|---|---|---|
| 1. Preparar el repositorio en GitHub con su estructura organizada, ramas de trabajo y archivo README de instalación. | Alta | Ninguna | 24 noviembre – 26 noviembre 2026 |
| 2. Diseñar y crear las tablas de la base de datos (usuarios, activos, reportes y respaldos), cargar los activos registrados y aplicar las reglas de integridad (cero reportes sin activo y cero respaldos repetidos por alumno). | Alta | Apartado 1 | 27 noviembre – 01 diciembre 2026 |
| 3. Levantar el entorno de pruebas en localhost y configurar la comunicación base entre el servidor web y la base de datos. | Alta | Apartado 1 | 27 noviembre – 02 diciembre 2026 |
| 4. Construir el registro e inicio de sesión con cifrado de contraseñas y validación de roles en el servidor (Alumno y Personal encargado). | Alta | Apartado 2 y 3 | 03 diciembre – 07 diciembre 2026 |
| 5. Diseñar y maquetar las vistas web responsivas para el acceso, consulta de activos, reporte de fallas y paneles de cada rol. | Alta | Apartado 1 | 27 noviembre – 05 diciembre 2026 |
| 6. Programar el registro de reportes asociados a un activo (con folio único y estado inicial Recibido) junto con la búsqueda de reportes abiertos similares. | Alta | Apartado 4 y 5 | 08 diciembre – 12 diciembre 2026 |
| 7. Habilitar la opción para sumarse a reportes existentes (una sola vez por alumno) y el cálculo automático de prioridad (Baja, Media, Alta) según el respaldo. | Media | Apartado 6 | 13 diciembre – 15 diciembre 2026 |
| 8. Implementar la consulta y filtrado por estado para alumnos y el panel de cambio de estados para el personal encargado (Recibido, En revisión, Buscando solución, A punto de resolverse y Resuelto). | Media | Apartado 6 y 7 | 15 diciembre – 18 diciembre 2026 |
| 9. Ejecutar pruebas generales en localhost, medir tiempos de respuesta (3 s), comprobar restricciones por rol y revisar la vista en distintos navegadores y pantallas. | Baja | Apartado 8 | 19 diciembre – 21 diciembre 2026 |
| 10. Resolver ajustes finales y unir los cambios a la rama main en GitHub. | Media | Apartado 9 | 21 diciembre – 23 diciembre 2026 |

## 8. Distribución de responsabilidades

| Integrante | Rol | Actividades asignadas | Responsabilidades |
|---|---|---|---|
| Giraldo Lizama Jadiel Ernesto | Desarrollo backend, lógica del sistema y seguridad | Actividades 3, 4, 6, 7, 8, 9, 10 | Configurar localhost y la conexión a la base de datos, programar el acceso con cifrado de contraseñas y validación de roles en el servidor, desarrollar la gestión de reportes (folio único, estado inicial Recibido, detección de duplicados, respaldo único por alumno, cálculo automático de prioridad y cambio de estados por rol), y apoyar en pruebas integrales, corrección de fallos y ajustes finales. |
| Farah Sánchez Yuseff Gael | Desarrollo frontend, diseño UI/UX y documentación de usuario | Actividades 5, 6, 7, 8, 9, 10 | Diseñar y maquetar la interfaz web responsiva, vistas y formularios (acceso, consulta de activos, creación y respaldo de reportes, filtrado/seguimiento y paneles de alumno y personal encargado), además de documentar el uso y validar usabilidad y compatibilidad en distintos navegadores y pantallas. |
| Pacheco Uc Amairani Yamile | Base de datos, despliegue y control de versiones | Actividades 1, 2, 4, 9, 10 | Administrar el repositorio en GitHub (carpetas, ramas, README y merges a main), crear las tablas (usuarios, activos, reportes y respaldos), cargar los activos y asegurar las reglas de integridad (sin reportes huérfanos ni respaldos repetidos por alumno), y colaborar en pruebas locales y revisión de errores. |

## 9. Tecnologías utilizadas

## Frontend (Interfaz web)

Es la capa visual con la que interactúan los alumnos y el personal encargado desde cualquier navegador web (computadora o celular) mediante un diseño responsivo.

Sus principales funciones son:

* Mostrar las pantallas de registro e inicio de sesión.
* Permitir la consulta de los activos institucionales registrados.
* Mostrar los reportes abiertos de un activo para que el alumno pueda sumarse a uno existente.
* Mostrar el formulario para registrar reportes nuevos con descripción de falla.
* Visualizar el listado, filtrado y estado actual de los reportes en tiempo real.
* Proporcionar el panel administrativo ordenado por prioridad para que el personal encargado actualice los estados.

---

## Backend (Servidor web)

Es el encargado de procesar toda la lógica del sistema y gestionar las peticiones enviadas desde el Frontend.

Sus principales funciones son:

* Recibir solicitudes del Frontend y validar la información ingresada.
* Verificar la autenticación de los usuarios mediante contraseñas cifradas y controlar los permisos según su rol (Alumno o Personal encargado).
* Generar folios únicos para cada reporte nuevo con estado inicial **Recibido**.
* Evitar reportes duplicados y validar que cada alumno pueda sumarse una sola vez a un mismo reporte.
* Calcular automáticamente el nivel de prioridad (**Baja**, **Media** o **Alta**) según la cantidad de respaldos.
* Actualizar el estado de las incidencias y consultar o guardar la información en la base de datos.

---

## Base de datos

Es la capa encargada de almacenar y organizar de forma persistente y segura toda la información del sistema, garantizando la integridad de los datos mediante las tablas `usuarios`, `activos`, `reportes` y `respaldos`.

Sus principales funciones son:

* Almacenar los datos de los usuarios registrados, sus credenciales cifradas y su rol asignado.
* Mantener el catálogo de activos institucionales vinculados a los reportes (evitando reportes sin activo asociado).
* Registrar cada incidencia con su folio único, descripción, fecha, estado y contador de respaldos.
* Controlar el registro de adhesiones por alumno para impedir respaldos duplicados sobre un mismo reporte.

- **Editor de código:** Visual Studio Code
- **Control de versiones:** Git y GitHub
- **Entorno de ejecución:** localhost

## Conclusión

Con la estructuración de este proyecto se logra traducir la problemática operativa del mantenimiento de activos en una propuesta de software viable, segura y escalable dentro del alcance académico establecido. La integración de controles de acceso por rol, validación de integridad en la base de datos y priorización automática según el respaldo estudiantil permite dar trazabilidad completa a cada incidencia desde su registro hasta su resolución.

Finalmente, el cronograma definido y el reparto de responsabilidades en las áreas de base de datos, backend y frontend proporcionan al equipo una guía precisa para desarrollar, probar en localhost y validar cada módulo del sistema sin inconsistencias.