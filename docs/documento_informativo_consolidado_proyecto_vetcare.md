# VETCARE – Sistema Integral de Gestión Veterinaria
## Documento Informativo Consolidado de Contexto, Análisis, Diseño, Desarrollo y Entrega

---

## 1. Ficha de Asignación Real y Contexto del Aprendiz

* **Número de proyecto / ficha:** #15 – Sistema de gestión veterinaria
* **ID / Registro del aprendiz:** 23
* **Aprendiz responsable:** Santiago Castro Cerón
* **Programa / Área:** Análisis y Desarrollo de Software (ADSO)
* **Tipo de solución:** Aplicación web de gestión administrativa veterinaria
* **Modalidad:** Desarrollo individual
* **Duración objetivo:** 4 semanas (1 mes / 20 días hábiles)
* **Metodología:** Scrum simplificado
* **Enfoque:** Desarrollo de un Producto Mínimo Viable (MVP) con apoyo de Inteligencia Artificial
* **Nivel técnico asignado:** Intermedio
* **Stack tecnológico asignado:** **Spring Boot / PostgreSQL** *(Nota: la guía base original proponía PHP 8.x / MySQL 8.x / XAMPP como referencia genérica; el stack oficial asignado al aprendiz es Spring Boot y PostgreSQL).*
* **Referencia visual / funcional solicitada:** Página similar a `https://vetcare-1.ai.studio`
* **Recomendaciones y herramientas indicadas por el instructor:**
  * **Stitch:** Diseño de mockups / prototipos de interfaz.
  * **Notebook:** Organización de notas, análisis y documentación.
  * **Gemini Canvas:** Apoyo en redacción, estructuración y revisión colaborativa.
  * **Antigravity:** Entorno/asistente de desarrollo.
  * **Prompt Cowboy:** Construcción y optimización de prompts.
  * **AI Studio (Google AI Studio):** Experimentación, prototipado y asistencia con IA.
  * **GitHub:** Control de versiones con **tres ramas principales: `main`, `dev`, `QA`**.
  * **Arquitectura / Organización del código:** Trabajar por dominios (*Domain-driven / modular por dominio*).
  * **Servidor / Despliegue:** Windows Information Services (IIS).

---

## 2. Identificación y Descripción del Proyecto

### 2.1. Nombre del proyecto
**VetCare – Sistema Integral de Gestión Veterinaria.**

### 2.2. Descripción general
VetCare será una aplicación web diseñada para facilitar la administración de clínicas y consultorios veterinarios pequeños o medianos.

Actualmente, algunos establecimientos veterinarios administran la información de sus pacientes mediante cuadernos, hojas de cálculo o documentos independientes, lo cual ocasiona pérdida de información, dificultades para consultar historiales médicos, confusión en las citas y problemas para llevar el seguimiento de las vacunas.

La solución propone centralizar esta información en una plataforma única que permita registrar propietarios, administrar mascotas, programar citas, almacenar consultas y llevar un control de vacunación. El sistema contará con autenticación para proteger la información y una interfaz sencilla que permita al personal veterinario realizar sus actividades sin conocimientos técnicos avanzados.

### 2.3. Planteamiento del problema
Las clínicas veterinarias necesitan administrar diariamente información relacionada con los animales que atienden, sus propietarios, citas, consultas y procedimientos realizados. Cuando esta información se almacena de forma manual o desorganizada, se presentan situaciones como:
* Dificultad para encontrar los datos de una mascota.
* Pérdida de antecedentes de consultas anteriores.
* Confusión en la programación de citas.
* Falta de seguimiento de las vacunas aplicadas.
* Duplicación de registros.
* Dificultad para conocer las actividades realizadas durante el día.

Esto genera pérdida de tiempo, desorganización administrativa y dificultades para ofrecer una atención eficiente.

* **Pregunta problema:** ¿Cómo puede un sistema de información web mejorar la administración de pacientes, propietarios, citas y registros veterinarios en una clínica veterinaria?

### 2.4. Justificación
El desarrollo de VetCare surge de la necesidad de mejorar la organización y el manejo de la información en establecimientos veterinarios. Una plataforma centralizada permitirá almacenar información de manera estructurada, facilitar la consulta de historiales, reducir errores administrativos y mejorar el seguimiento de las actividades veterinarias.

Desde el punto de vista tecnológico y formativo (ADSO), el proyecto permite aplicar conocimientos de análisis de requisitos, programación, bases de datos, desarrollo web, seguridad informática y pruebas de software. El uso de herramientas de Inteligencia Artificial optimizará actividades como elaboración de documentación, generación de código, identificación de errores y diseño de pruebas, siempre bajo supervisión y validación del aprendiz.

### 2.5. Objetivos

#### Objetivo general
Desarrollar una aplicación web para la gestión administrativa de una clínica veterinaria, que permita organizar la información de propietarios, mascotas, citas, consultas y vacunas, mejorando la disponibilidad y administración de los datos.

#### Objetivos específicos
1. Identificar los requisitos funcionales y no funcionales del sistema.
2. Diseñar una base de datos relacional que permita almacenar la información de manera organizada.
3. Implementar un módulo de autenticación para controlar el acceso al sistema.
4. Desarrollar módulos para administrar propietarios y mascotas.
5. Implementar un sistema de programación y seguimiento de citas.
6. Permitir el registro y consulta del historial veterinario.
7. Incorporar un módulo de vacunación para controlar las vacunas aplicadas y sus próximas fechas.
8. Realizar pruebas funcionales para verificar el correcto funcionamiento del sistema.
9. Implementar una interfaz intuitiva y adaptable a diferentes dispositivos.

---

## 3. Alcance del Proyecto, Exclusiones y Actores

### 3.1. Módulos y funcionalidades incluidas (MVP)
1. **Autenticación y usuarios:**
   * Iniciar y cerrar sesión.
   * Registrar usuarios autorizados.
   * Recuperación de contraseña *(mencionada en el alcance de módulos; requiere definir si se incluye o se acota en el MVP)*.
   * Control de acceso según rol.
2. **Gestión de propietarios:**
   * Registrar propietarios.
   * Consultar información.
   * Editar datos.
   * Desactivar registros.
   * Consultar sus mascotas asociadas.
3. **Gestión de mascotas:**
   * Registrar perros, gatos y otros animales.
   * Guardar nombre, especie, raza, sexo y fecha de nacimiento (además de peso, observaciones y estado).
   * Asociar una mascota con su propietario.
   * Consultar y actualizar información.
   * Registrar fotografía opcional.
4. **Gestión de citas:**
   * Programar citas.
   * Seleccionar mascota y veterinario.
   * Registrar fecha y hora.
   * Consultar agenda.
   * Cambiar estado de una cita.
   * Cancelar citas.
5. **Historial veterinario (Consultas):**
   * Registrar consultas.
   * Guardar motivo de consulta.
   * Registrar observaciones.
   * Registrar diagnóstico realizado por el veterinario (y tratamiento).
   * Consultar antecedentes.
6. **Gestión de vacunas:**
   * Mantener catálogo de vacunas.
   * Registrar vacunas aplicadas.
   * Asociar vacuna con mascota.
   * Guardar fecha de aplicación.
   * Registrar próxima fecha recomendada.
   * Consultar vacunas pendientes.
7. **Panel principal y reportes (Dashboard):**
   * Total de mascotas registradas.
   * Total de propietarios.
   * Citas del día.
   * Próximas citas.
   * Vacunas pendientes.

### 3.2. Funcionalidades que NO se desarrollarán (Exclusiones explícitas)
Para mantener el alcance controlado y garantizar la entrega en 4 semanas, se excluyen:
* Pagos en línea.
* Facturación electrónica DIAN.
* Aplicación móvil independiente.
* Videoconsultas.
* Diagnóstico automático mediante Inteligencia Artificial.
* Prescripción automatizada de medicamentos.
* Integración con laboratorios externos.
* Gestión avanzada de inventario farmacéutico.
* Notificaciones por WhatsApp o SMS.
* Múltiples sucursales.

> **Nota importante:** VetCare es una herramienta de gestión administrativa y de información; no reemplaza el criterio profesional del médico veterinario ni realiza diagnósticos médicos automáticos.

### 3.3. Usuarios del sistema (Roles y responsabilidades)

| Rol | Responsabilidades y permisos |
| :--- | :--- |
| **Administrador** | Gestionar usuarios, propietarios, mascotas, citas y consultar información general y reportes. |
| **Veterinario** | Consultar pacientes (propietarios y mascotas), gestionar citas / consultar agenda, registrar consultas y vacunas, y consultar historiales. No administra cuentas de usuario. |

* **Nota sobre propietarios:** El propietario de la mascota **no tendrá una cuenta** en esta primera versión; sus datos serán administrados por el personal de la clínica.

---

## 4. Requisitos del Sistema (Base SRS)

### 4.1. Requisitos Funcionales (RF)

| Código | Requisito funcional |
| :--- | :--- |
| **RF-01** | El sistema debe permitir iniciar sesión con correo electrónico y contraseña. |
| **RF-02** | El sistema debe permitir cerrar sesión. |
| **RF-03** | El administrador debe poder registrar usuarios. |
| **RF-04** | El sistema debe permitir asignar roles a los usuarios. |
| **RF-05** | El sistema debe permitir registrar propietarios. |
| **RF-06** | El sistema debe permitir consultar, editar y desactivar propietarios. |
| **RF-07** | El sistema debe permitir registrar mascotas. |
| **RF-08** | El sistema debe permitir asociar mascotas con propietarios. |
| **RF-09** | El sistema debe permitir consultar, editar y desactivar mascotas. |
| **RF-10** | El sistema debe permitir registrar citas veterinarias. |
| **RF-11** | El sistema debe permitir consultar las citas programadas. |
| **RF-12** | El sistema debe permitir modificar y cancelar citas. |
| **RF-13** | El sistema debe permitir registrar consultas veterinarias. |
| **RF-14** | El sistema debe permitir consultar el historial veterinario de cada mascota. |
| **RF-15** | El sistema debe permitir registrar vacunas aplicadas. |
| **RF-16** | El sistema debe permitir consultar vacunas pendientes y próximas fechas de aplicación. |
| **RF-17** | El sistema debe mostrar estadísticas generales en un panel principal. |
| **RF-18** | El sistema debe permitir buscar propietarios y mascotas. |

### 4.2. Requisitos No Funcionales (RNF)

| Código | Atributo | Descripción |
| :--- | :--- | :--- |
| **RNF-01** | **Seguridad** | Las contraseñas deben almacenarse mediante hash seguro (ej. BCrypt en Spring Security). |
| **RNF-02** | **Usabilidad** | La interfaz debe ser sencilla e intuitiva. |
| **RNF-03** | **Rendimiento** | Las consultas habituales deben responder en un tiempo razonable. |
| **RNF-04** | **Compatibilidad** | Debe funcionar en navegadores modernos. |
| **RNF-05** | **Adaptabilidad** | Debe visualizarse correctamente en computador, tablet y celular (diseño responsive). |
| **RNF-06** | **Integridad** | Los registros deben mantener relaciones válidas entre tablas (claves primarias, foráneas y restricciones). |
| **RNF-07** | **Mantenibilidad** | El código debe estar organizado por módulos / dominios. |
| **RNF-08** | **Disponibilidad** | La aplicación debe poder utilizarse durante el horario de atención de la clínica. |
| **RNF-09** | **Privacidad** | Solo usuarios autorizados podrán consultar información protegida. |
| **RNF-10** | **Recuperación** | Se deben realizar copias de seguridad de la base de datos. |

### 4.3. Reglas de Negocio (RN)
1. **RN-01:** Una mascota debe estar asociada a un propietario.
2. **RN-02:** Un propietario puede registrar varias mascotas.
3. **RN-03:** Una cita debe estar relacionada con una mascota y un veterinario.
4. **RN-04:** Un veterinario no debe tener dos citas activas en el mismo horario (sin solapamientos).
5. **RN-05:** Una cita cancelada no debe aparecer como una cita activa.
6. **RN-06:** Una consulta veterinaria debe estar asociada a una mascota (y puede existir sin cita previa para atención sin reserva, por lo que la relación con `cita` es opcional/anulable).
7. **RN-07:** Una vacuna aplicada debe tener una fecha de aplicación.
8. **RN-08:** La próxima fecha de vacunación, si se registra, debe ser posterior a la fecha de aplicación.
9. **RN-09:** Los usuarios sin permisos administrativos no podrán administrar cuentas ni roles.
10. **RN-10:** Los registros históricos no deben eliminarse físicamente cuando puedan afectar la trazabilidad del paciente (borrado lógico / desactivación).

---

## 5. Historias de Usuario y Casos de Uso

### 5.1. Catálogo de Historias de Usuario

| Código | Historia de usuario | Prioridad |
| :--- | :--- | :--- |
| **HU-01** | Como usuario, quiero iniciar sesión para acceder al sistema de forma segura. | Alta |
| **HU-02** | Como administrador, quiero registrar usuarios para controlar quién puede utilizar la aplicación. | Alta |
| **HU-03** | Como administrador, quiero registrar propietarios para mantener sus datos organizados. | Alta |
| **HU-04** | Como administrador, quiero registrar mascotas y asociarlas a sus propietarios. | Alta |
| **HU-05** | Como usuario, quiero buscar mascotas para consultar rápidamente sus datos. | Alta |
| **HU-06** | Como administrador, quiero programar citas para organizar la atención veterinaria. | Alta |
| **HU-07** | Como veterinario, quiero consultar mi agenda para conocer las citas pendientes. | Alta |
| **HU-08** | Como veterinario, quiero registrar consultas para mantener un historial de atención. | Alta |
| **HU-09** | Como veterinario, quiero consultar los antecedentes de una mascota para conocer su historial. | Alta |
| **HU-10** | Como veterinario, quiero registrar vacunas para llevar el control de su aplicación. | Media |
| **HU-11** | Como usuario, quiero consultar las próximas vacunas para facilitar el seguimiento. | Media |
| **HU-12** | Como administrador, quiero visualizar estadísticas para conocer el estado general de la clínica. | Media |

### 5.2. Ejemplo de Criterios de Aceptación (HU-04: Registrar mascotas)
* **Historia:** Como administrador, quiero registrar mascotas y asociarlas a sus propietarios para mantener la información de los pacientes organizada.
* **Criterios de aceptación:**
  1. El sistema debe solicitar el nombre de la mascota.
  2. Debe permitir seleccionar un propietario previamente registrado.
  3. Debe solicitar la especie.
  4. Debe validar los campos obligatorios.
  5. No debe permitir guardar una mascota sin propietario.
  6. Después de guardar, la mascota debe aparecer en el listado.
  7. El usuario debe poder consultar y editar el registro.

### 5.3. Casos de Uso Principales por Actor

| Actor | Casos de uso principales |
| :--- | :--- |
| **Administrador** | Iniciar sesión, gestionar usuarios, gestionar propietarios, gestionar mascotas, gestionar citas y consultar reportes. |
| **Veterinario** | Iniciar sesión, consultar agenda, consultar mascotas, registrar consultas, consultar historiales y registrar vacunas. |

*(Artefactos UML sugeridos como base: Diagrama general de casos de uso y Diagrama de clases del dominio, complementados con diagramas de secuencia para los flujos críticos si se requieren).*

---

## 6. Diseño de Base de Datos (8 Tablas Principales)

El modelo relacional se compone de **8 tablas principales** (adaptables a **PostgreSQL**, usando `SERIAL` / `GENERATED ALWAYS AS IDENTITY` para autoincrementales y tipos estándar de PostgreSQL como `VARCHAR`, `BOOLEAN`, `DATE`, `TIMESTAMP`, `NUMERIC(6,2)` y `TEXT`):

### 6.1. Resumen de tablas

| Tabla | Función |
| :--- | :--- |
| `roles` | Define los permisos/perfiles de cada usuario. |
| `usuarios` | Almacena las cuentas de acceso al sistema. |
| `propietarios` | Almacena la información de los dueños de las mascotas. |
| `mascotas` | Almacena los datos de los pacientes veterinarios. |
| `citas` | Administra la programación de citas veterinarias. |
| `consultas` | Guarda los registros de atención veterinaria e historial clínico. |
| `vacunas` | Almacena el catálogo de vacunas disponibles. |
| `vacunaciones` | Registra las vacunas aplicadas a cada mascota y próximas fechas. |

### 6.2. Estructura detallada de atributos y restricciones

#### 1. Tabla: `roles`
| Campo | Tipo base | Restricción |
| :--- | :--- | :--- |
| `id_rol` | INT / SERIAL | PK, AUTO_INCREMENT |
| `nombre` | VARCHAR(30) | UNIQUE, NOT NULL |
| `descripcion` | VARCHAR(150) | NULL |

#### 2. Tabla: `usuarios`
| Campo | Tipo base | Restricción |
| :--- | :--- | :--- |
| `id_usuario` | INT / SERIAL | PK, AUTO_INCREMENT |
| `id_rol` | INT | FK -> `roles(id_rol)` |
| `nombre` | VARCHAR(100) | NOT NULL |
| `correo` | VARCHAR(120) | UNIQUE, NOT NULL |
| `password` | VARCHAR(255) | NOT NULL (almacenar hash) |
| `estado` | BOOLEAN | NOT NULL |
| `fecha_creacion` | DATETIME / TIMESTAMP | NOT NULL |

#### 3. Tabla: `propietarios`
| Campo | Tipo base | Restricción |
| :--- | :--- | :--- |
| `id_propietario` | INT / SERIAL | PK, AUTO_INCREMENT |
| `nombre` | VARCHAR(100) | NOT NULL |
| `documento` | VARCHAR(30) | UNIQUE |
| `telefono` | VARCHAR(20) | NOT NULL |
| `correo` | VARCHAR(120) | NULL |
| `direccion` | VARCHAR(200) | NULL |
| `fecha_registro` | DATETIME / TIMESTAMP | NOT NULL |
| *(Nota diseño)* | *(Considerar campo `estado` BOOLEAN para soportar RF-06 de desactivar propietarios).* | |

#### 4. Tabla: `mascotas`
| Campo | Tipo base | Restricción |
| :--- | :--- | :--- |
| `id_mascota` | INT / SERIAL | PK, AUTO_INCREMENT |
| `id_propietario` | INT | FK -> `propietarios(id_propietario)` |
| `nombre` | VARCHAR(80) | NOT NULL |
| `especie` | VARCHAR(50) | NOT NULL |
| `raza` | VARCHAR(80) | NULL |
| `sexo` | VARCHAR(15) | NULL |
| `fecha_nacimiento` | DATE | NULL |
| `peso` | DECIMAL(6,2) / NUMERIC(6,2) | NULL |
| `observaciones` | TEXT | NULL |
| `foto` | VARCHAR(255) | NULL |
| `estado` | BOOLEAN | NOT NULL |

#### 5. Tabla: `citas`
| Campo | Tipo base | Restricción |
| :--- | :--- | :--- |
| `id_cita` | INT / SERIAL | PK, AUTO_INCREMENT |
| `id_mascota` | INT | FK -> `mascotas(id_mascota)` |
| `id_veterinario` | INT | FK -> `usuarios(id_usuario)` |
| `fecha_hora` | DATETIME / TIMESTAMP | NOT NULL |
| `motivo` | VARCHAR(200) | NOT NULL |
| `estado` | VARCHAR(20) | NOT NULL |
| `observaciones` | TEXT | NULL |

#### 6. Tabla: `consultas`
| Campo | Tipo base | Restricción |
| :--- | :--- | :--- |
| `id_consulta` | INT / SERIAL | PK, AUTO_INCREMENT |
| `id_mascota` | INT | FK -> `mascotas(id_mascota)` |
| `id_veterinario` | INT | FK -> `usuarios(id_usuario)` |
| `id_cita` | INT | FK -> `citas(id_cita)`, NULL |
| `fecha_consulta` | DATETIME / TIMESTAMP | NOT NULL |
| `motivo` | TEXT | NOT NULL |
| `diagnostico` | TEXT | NULL |
| `tratamiento` | TEXT | NULL |
| `observaciones` | TEXT | NULL |

#### 7. Tabla: `vacunas`
| Campo | Tipo base | Restricción |
| :--- | :--- | :--- |
| `id_vacuna` | INT / SERIAL | PK, AUTO_INCREMENT |
| `nombre` | VARCHAR(100) | NOT NULL |
| `especie` | VARCHAR(50) | NULL |
| `descripcion` | TEXT | NULL |

#### 8. Tabla: `vacunaciones`
| Campo | Tipo base | Restricción |
| :--- | :--- | :--- |
| `id_vacunacion` | INT / SERIAL | PK, AUTO_INCREMENT |
| `id_mascota` | INT | FK -> `mascotas(id_mascota)` |
| `id_vacuna` | INT | FK -> `vacunas(id_vacuna)` |
| `id_veterinario` | INT | FK -> `usuarios(id_usuario)` |
| `fecha_aplicacion` | DATE | NOT NULL |
| `proxima_fecha` | DATE | NULL |
| `observaciones` | TEXT | NULL |

### 6.3. Relaciones entre las tablas
* Un rol puede estar asociado a muchos usuarios (`roles` **1:N** `usuarios`).
* Un propietario puede tener muchas mascotas (`propietarios` **1:N** `mascotas`).
* Una mascota puede tener muchas citas (`mascotas` **1:N** `citas`).
* Un veterinario puede atender muchas citas (`usuarios` **1:N** `citas`).
* Una mascota puede tener muchas consultas (`mascotas` **1:N** `consultas`).
* Un veterinario puede registrar muchas consultas (`usuarios` **1:N** `consultas`).
* Una cita puede originar opcionalmente una consulta (`citas` **0..1 : 0..1 / 1:N** `consultas`; una consulta puede existir sin cita previa cuando se atiende sin reserva).
* Una mascota puede tener muchos registros de vacunación (`mascotas` **1:N** `vacunaciones`).
* Una vacuna puede aparecer en muchos registros de vacunación (`vacunas` **1:N** `vacunaciones`).
* Un veterinario aplica/registra muchas vacunaciones (`usuarios` **1:N** `vacunaciones`).

---

## 7. Arquitectura, Organización por Dominios y Diseño de API REST

### 7.1. Arquitectura Cliente-Servidor y Stack Real
* **Arquitectura:** Cliente-Servidor con API REST y comunicación HTTP / JSON.
* **Backend:** **Spring Boot** (Java), organizado **por dominios** (ej. `auth`/`usuarios`, `propietarios`, `mascotas`, `citas`, `consultas`, `vacunas`, `dashboard`), manejando autenticación/autorización (roles), validaciones de servidor, reglas de negocio y acceso a datos con Spring Data JPA / consultas parametrizadas.
* **Base de datos:** **PostgreSQL** (integridad referencial con PK, FK, restricciones y copias de seguridad).
* **Frontend:** Interfaz web responsive (HTML5, CSS3, Bootstrap 5, JavaScript) inspirada en la referencia visual `https://vetcare-1.ai.studio`, con tonos verdes, blancos y azules suaves, priorizando legibilidad.
* **Despliegue / Servidor:** Windows Information Services (IIS) (como proxy inverso o alojamiento del frontend estático hacia el backend Spring Boot).
* **Control de versiones en GitHub:** Repositorio `vetcare-sistema-veterinario` gestionado con **tres ramas principales**:
  * `main`: Versión estable y lista para entrega/sustentación.
  * `QA`: Rama de integración, pruebas funcionales y validación de calidad.
  * `dev`: Rama principal de desarrollo donde convergen los avances por dominios.

### 7.2. Estructura de carpetas sugerida del proyecto
```text
VetCare/
├── frontend/
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html
│   ├── pages/
│   │   ├── propietarios.html
│   │   ├── mascotas.html
│   │   ├── citas.html
│   │   ├── consultas.html
│   │   └── vacunas.html
│   ├── css/
│   │   └── styles.css
│   ├── js/
│   │   ├── auth.js
│   │   ├── mascotas.js
│   │   ├── propietarios.js
│   │   ├── citas.js
│   │   └── consultas.js
│   └── assets/
├── backend/              # Proyecto Spring Boot organizado por dominios
│   └── src/main/java/... # Dominios: auth, usuarios, propietarios, mascotas, citas, consultas, vacunas, dashboard
├── database/
│   └── vetcare.sql       # Script DDL y datos semilla para PostgreSQL
├── docs/
│   ├── SRS.md
│   ├── diagramas/
│   ├── pruebas/
│   ├── manual_usuario.md
│   └── manual_tecnico.md
└── README.md
```

### 7.3. Endpoints REST propuestos

| Método | Endpoint | Función |
| :--- | :--- | :--- |
| `POST` | `/api/auth/login` | Iniciar sesión. |
| `POST` | `/api/auth/logout` | Cerrar sesión. |
| `GET` | `/api/propietarios` | Listar propietarios. |
| `POST` | `/api/propietarios` | Registrar propietario. |
| `GET` | `/api/propietarios/{id}` | Consultar propietario. |
| `PUT` | `/api/propietarios/{id}` | Actualizar propietario. |
| `GET` | `/api/mascotas` | Listar mascotas. |
| `POST` | `/api/mascotas` | Registrar mascota. |
| `GET` | `/api/mascotas/{id}` | Consultar mascota. |
| `PUT` | `/api/mascotas/{id}` | Actualizar mascota. |
| `GET` | `/api/citas` | Consultar citas. |
| `POST` | `/api/citas` | Programar cita. |
| `PUT` | `/api/citas/{id}` | Actualizar / cancelar cita. |
| `GET` | `/api/consultas` | Consultar registros. |
| `POST` | `/api/consultas` | Registrar consulta. |
| `GET` | `/api/vacunas` | Consultar catálogo de vacunas. |
| `POST` | `/api/vacunaciones` | Registrar aplicación de vacuna. |
| `GET` | `/api/vacunaciones/pendientes` | Consultar próximas vacunas. |

#### Ejemplo de respuesta JSON (Consulta de mascota)
```json
{
  "id_mascota": 1,
  "nombre": "Max",
  "especie": "Perro",
  "raza": "Labrador",
  "sexo": "Macho",
  "propietario": {
    "id_propietario": 1,
    "nombre": "Carlos Ramirez"
  }
}
```

### 7.4. Pantallas principales de interfaz
1. **Pantalla 1 – Inicio de sesión:** Acceso mediante correo y contraseña.
2. **Pantalla 2 – Panel principal (Dashboard):** Resumen de mascotas, propietarios, citas del día, próximas citas y vacunaciones pendientes.
3. **Pantalla 3 – Listado de mascotas:** Tabla con búsqueda, información básica y acciones de edición.
4. **Pantalla 4 – Perfil de mascota:** Información del paciente y acceso a sus registros (consultas y vacunas).
5. **Pantalla 5 – Agenda veterinaria:** Calendario/listado de citas y estados de atención.
6. **Pantallas complementarias:** Gestión de propietarios, registro de consultas, gestión de vacunas y administración de usuarios (solo Administrador).

---

## 8. Plan de Trabajo de Cuatro Semanas y Tablero de Seguimiento

Planificado para **1 persona**, con una dedicación de **3 a 4 horas diarias**, **5 días a la semana** (20 días hábiles):

### Semana 1 (25%) – Planificación y diseño
* **Meta:** Diseño aprobado.
* **Día 1:** Investigar necesidades de una veterinaria y definir problema -> *Planteamiento y justificación.*
* **Día 2:** Elaborar requisitos funcionales y no funcionales -> *Documento SRS.*
* **Día 3:** Crear historias de usuario y casos de uso -> *Backlog inicial y UML.*
* **Día 4:** Diseñar el modelo entidad-relación -> *Modelo de base de datos.*
* **Día 5:** Crear prototipos de las interfaces (Stitch / AI Studio) -> *Diseños de pantallas.*
* **Entregables:** Documento de requisitos, Historias de usuario, Diagramas UML, Modelo de base de datos, Prototipo visual.

### Semana 2 (25%) – Backend y base de datos
* **Meta:** Backend operativo.
* **Día 6:** Crear proyecto Spring Boot y configurar PostgreSQL y repositorio -> *Entorno funcional.*
* **Día 7:** Crear tablas y relaciones -> *Base de datos operativa.*
* **Día 8:** Desarrollar autenticación y roles -> *Inicio de sesión.*
* **Día 9:** Implementar CRUD de propietarios y mascotas -> *Gestión de pacientes.*
* **Día 10:** Implementar endpoints de citas y consultas -> *API inicial.*
* **Entregables:** Base de datos funcionando, Autenticación, CRUD de propietarios, CRUD de mascotas, Endpoints principales.

### Semana 3 (25%) – Frontend e integración
* **Meta:** MVP funcionando.
* **Día 11:** Crear login y estructura general -> *Interfaz principal.*
* **Día 12:** Crear panel administrativo -> *Dashboard.*
* **Día 13:** Construir pantallas de propietarios y mascotas -> *Módulos integrados.*
* **Día 14:** Construir agenda y consultas -> *Gestión veterinaria.*
* **Día 15:** Integrar vacunación y estadísticas -> *MVP integrado.*
* **Entregables:** Interfaz responsive, Módulos conectados a PostgreSQL, Formularios funcionales, Navegación completa.

### Semana 4 (25%) – Pruebas, correcciones y entrega
* **Meta:** Proyecto entregable.
* **Día 16:** Pruebas de autenticación y permisos -> *Seguridad validada.*
* **Día 17:** Pruebas de propietarios y mascotas -> *CRUD validado.*
* **Día 18:** Pruebas de citas, consultas y vacunas -> *Procesos validados.*
* **Día 19:** Corregir errores y documentar -> *Versión estable.*
* **Día 20:** Desplegar (IIS), preparar presentación y sustentación -> *Proyecto final.*
* **Entregables:** Aplicación funcional, Evidencias de pruebas, Manual de usuario, Manual técnico, Repositorio GitHub, Presentación de sustentación.

### Tablero de seguimiento (26 actividades)
* **Semana 1 – Análisis y diseño (7 actividades):** Planteamiento del problema, Objetivos y justificación, Documento SRS, Historias de usuario, Diagramas UML, Modelo entidad-relación, Prototipos de interfaz.
* **Semana 2 – Backend (6 actividades):** Configurar entorno, Crear base de datos, Implementar autenticación, CRUD propietarios, CRUD mascotas, API de citas y consultas.
* **Semana 3 – Frontend (7 actividades):** Login y navegación, Dashboard, Interfaz de propietarios, Interfaz de mascotas, Agenda y consultas, Vacunación, Integración completa.
* **Semana 4 – Entrega (6 actividades):** Pruebas de autenticación, Pruebas de módulos, Corregir errores, Manual de usuario, Documentación técnica, Despliegue y sustentación.

---

## 9. Uso de Inteligencia Artificial y Prompts Preparados

### 9.1. Herramientas recomendadas y asignadas
* **ChatGPT / Gemini / AI Studio / Gemini Canvas:** Análisis, planificación, redacción de SRS, programación, revisión y depuración.
* **GitHub Copilot / Antigravity:** Asistencia mientras programas.
* **Prompt Cowboy:** Estructuración y mejora de prompts.
* **Stitch / Figma:** Diseño de mockups y prototipos.
* **Notebook:** Gestión de apuntes y documentación del proyecto.
* **draw.io:** Diagramas UML y entidad-relación.
* **Postman:** Pruebas de API REST.
* **GitHub:** Control de versiones (`main`, `dev`, `QA`).

### 9.2. Flujo de trabajo con IA
1. Explicar a la IA el contexto completo de VetCare.
2. Compartir los requisitos o archivos relacionados con la tarea.
3. Solicitar una solución pequeña y específica (un dominio/módulo a la vez).
4. Revisar el código generado.
5. Ejecutar el código en el entorno local.
6. Comprobar que funciona.
7. Guardar los cambios en GitHub (en rama `dev` -> `QA` -> `main`).
8. Documentar qué aportó la IA y qué modificaste.

### 9.3. Prompts base por etapa
* **Prompt 1 – Analista de requisitos (Semana 1):** Redacción y validación de RF, RNF, actores, reglas de negocio, restricciones y criterios de aceptación con códigos únicos y redacción verificable dentro del alcance de 4 semanas.
* **Prompt 2 – Diseñador de base de datos (Semana 1):** Diseño del modelo ER en PostgreSQL con las 8 entidades (`usuarios`, `roles`, `propietarios`, `mascotas`, `citas`, `consultas`, `vacunas`, `vacunaciones`), PK, FK, cardinalidades, restricciones, 3FN y script SQL inicial.
* **Prompt 3 – Arquitecto de software (Semana 1–2):** Diseño de arquitectura cliente-servidor por dominios con Spring Boot y PostgreSQL, flujo de información, estructura de carpetas y seguridad básica.
* **Prompt 4 – Desarrollador backend (Semana 2):** Construcción incremental de la API REST por dominios (comenzando por autenticación, luego propietarios y mascotas), con consultas parametrizadas, validaciones de servidor, respuestas JSON y manejo de errores.
* **Prompt 5 – Diseñador frontend (Semana 3):** Diseño de interfaz moderna responsive (HTML5, CSS3, Bootstrap 5, JS) con dashboard, navegación lateral, formularios y tablas, separando HTML, CSS y JS.
* **Prompt 6 – Ingeniero de pruebas (Semana 4):** Diseño de plan de pruebas con código, objetivo, precondiciones, pasos, datos de entrada, resultado esperado y resultado obtenido (casos positivos, negativos, validaciones, permisos e integridad).
* **Prompt 7 – Auditor de código (Todo el desarrollo):** Revisión de errores lógicos, vulnerabilidades, consultas inseguras, validaciones incompletas y malas prácticas, explicando ubicación, causa, corrección y verificación antes de reemplazar código.

---

## 10. Reglas de Trabajo, Calidad, Seguridad y Datos de Prueba

### 10.1. Recomendaciones y reglas técnicas
* Utilizar una única base de datos relacional (**PostgreSQL**) con PK y FK correctamente definidas.
* Usar consultas parametrizadas / ORM seguro para evitar inyecciones SQL.
* Almacenar contraseñas con hash seguro (`BCrypt` / `password_hash`), nunca en texto plano.
* Validar datos tanto en frontend como en backend; no confiar solo en validaciones de JavaScript.
* Usar sesiones/tokens seguros y comprobar permisos en cada endpoint protegido en el backend.
* Proteger formularios contra ataques CSRF cuando se utilicen sesiones y escapar salidas para evitar XSS.
* Limitar intentos de acceso cuando sea posible y no exponer errores técnicos ni credenciales en GitHub.
* Evitar borrado físico de registros con historial asociado (usar desactivación / borrado lógico).
* Mantener copias de seguridad periódicas de la base de datos.

### 10.2. Reglas de desarrollo y autoría con IA
* Trabajar un módulo/dominio a la vez y probarlo antes de avanzar.
* Usar Git desde el primer día con flujo en ramas `main`, `dev` y `QA`.
* Realizar al menos un commit por funcionalidad terminada y mantener documentación actualizada.
* No cambiar de tecnologías a mitad del proyecto ni agregar funcionalidades fuera del alcance.
* Comprender, revisar y probar todo el código generado por IA; documentar qué partes fueron apoyadas por IA y los errores corregidos.
* No compartir contraseñas reales ni datos personales reales con herramientas de IA.

### 10.3. Datos ficticios recomendados para pruebas y demostración
* **Propietarios y mascotas de prueba:**
  * Carlos Ramírez -> **Max** (Perro)
  * Laura Gómez -> **Luna** (Gato)
  * Andrés Pérez -> **Toby** (Perro)
  * María Torres -> **Nala** (Gato)
  * Juan Rodríguez -> **Rocky** (Conejo)

---

## 11. Evaluación, Entregables y Criterios de Terminado

### 11.1. Rúbrica de evaluación (100 puntos)

| Criterio | Puntos | Aspectos evaluados |
| :--- | :--- | :--- |
| **1. Análisis de requisitos e historias de usuario** | 10 | Problema bien identificado, objetivos claros, RF y RNF, historias de usuario coherentes. |
| **2. Diseño de arquitectura y base de datos** | 15 | Diagrama ER, PK y FK, relaciones correctas, estructura lógica de carpetas/dominios, arquitectura coherente. |
| **3. Desarrollo del backend** | 15 | API funcional, operaciones CRUD, autenticación, validaciones, seguridad básica. |
| **4. Desarrollo del frontend** | 15 | Diseño organizado, navegación, formularios, tablas, adaptabilidad (responsive). |
| **5. Integración y funcionamiento** | 15 | Conexión frontend-backend, persistencia de información, funcionamiento de módulos, sin errores críticos. |
| **6. Pruebas de software y calidad** | 15 | Casos de prueba, pruebas positivas y negativas, corrección de errores, validación de permisos, evidencias. |
| **7. Uso responsable y documentado de IA** | 5 | Prompts documentados, evidencia de uso, verificación de código, identificación de aportes y limitaciones. |
| **8. Sustentación y dominio técnico** | 10 | Explicación del proyecto, dominio de arquitectura y BD, capacidad para explicar y modificar código en vivo. |
| **TOTAL** | **100** | *Escala sugerida: 90–100 Excelente; 80–89 Alto; 70–79 Básico satisfactorio; 60–69 Bajo; 0–59 Insuficiente.* |

### 11.2. Lista oficial de 14 entregables finales
1. **Documento SRS:** Problema, objetivos, alcance, actores y requisitos.
2. **Historias de usuario:** Funcionalidades y criterios de aceptación.
3. **Diagrama de casos de uso:** Actores y funcionalidades.
4. **Diagrama de clases:** Estructura conceptual del sistema.
5. **Modelo entidad-relación:** Entidades, atributos y relaciones.
6. **Diccionario de datos:** Descripción de campos y tipos de datos.
7. **Diseño de interfaces:** Prototipos de pantallas (Stitch / referencia AI Studio).
8. **Código fuente:** Frontend y backend organizados por dominios.
9. **Script SQL:** Creación y datos iniciales de la base de datos PostgreSQL.
10. **Plan de pruebas:** Casos de prueba y resultados.
11. **Manual de usuario:** Cómo utilizar VetCare.
12. **Manual técnico:** Instalación, configuración, arquitectura y despliegue en IIS.
13. **Repositorio GitHub:** Historial, código y ramas (`main`, `dev`, `QA`).
14. **Presentación final:** Problema, solución, arquitectura y demostración.

### 11.3. Criterios para considerar terminado el MVP
* El usuario puede iniciar sesión y los roles restringen las funcionalidades correspondientes.
* Se pueden registrar propietarios y mascotas asociadas, además de consultarlas y editarlas.
* Se pueden programar citas y evitar conflictos de horarios para un mismo veterinario.
* Se pueden registrar consultas y consultar el historial de una mascota.
* Se pueden registrar vacunas y consultar próximas fechas de vacunación.
* Los datos permanecen almacenados en PostgreSQL.
* La aplicación funciona en diferentes tamaños de pantalla.
* Existe documentación para instalar (README / Manual técnico) y utilizar el sistema.

---

## 12. Cinco Decisiones Fundamentales y Orden de Ejecución

1. **No amplíes el alcance:** 8 tablas principales y 7 módulos son suficientes para la primera versión.
2. **Prioriza que funcione:** Es mejor tener 6 módulos funcionales que 10 incompletos.
3. **Documenta mientras desarrollas:** No dejes todos los documentos para la última semana.
4. **Utiliza la IA como asistente:** Debe ayudarte a razonar, no reemplazar tu aprendizaje.
5. **Construye pensando en el usuario:** El personal veterinario debe poder utilizar el sistema sin complicaciones.

### Orden de trabajo recomendado (10 etapas)
1. Análisis y documentación SRS.
2. Historias de usuario y diagramas UML.
3. Diseño y normalización de la base de datos (PostgreSQL).
4. Prototipo de interfaces (Stitch / referencia `vetcare-1.ai.studio`).
5. Configuración del entorno (Spring Boot, PostgreSQL, IIS) y GitHub (`main`, `dev`, `QA`).
6. Desarrollo del backend por dominios.
7. Desarrollo del frontend.
8. Integración de módulos.
9. Pruebas y correcciones (rama `QA`).
10. Despliegue y sustentación (rama `main`).