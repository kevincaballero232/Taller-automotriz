# Sistema de Gestión de Talleres Automotrices - kevin caballero

Aplicación web interna de arquitectura cliente-servidor (MVC) para centralizar y controlar el ciclo de atención de vehículos en un taller automotriz, desde el ingreso del vehículo hasta el cierre y entrega al cliente.

> **Proyecto 4 · Análisis y Desarrollo de Software (ADSO) — SENA**  
> **Estado actual:** Semana 1 — Análisis y diseño (Línea base [SRS v1.2](documentacion/SRS_Talleres_Automotrices_v1_2.docx) propuesta para revisión y aprobación).

---

## Tabla de contenido

- [Descripción general](#descripción-general)
- [Módulos y alcance](#módulos-y-alcance)
- [Actores y roles](#actores-y-roles)
- [Ciclo de vida de la orden de servicio](#ciclo-de-vida-de-la-orden-de-servicio)
- [Pila tecnológica](#pila-tecnológica)
- [Entidades principales de datos](#entidades-principales-de-datos)
- [Metodología y planificación](#metodología-y-planificación)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Documentación de referencia](#documentación-de-referencia)

---

## Descripción general

El sistema reemplaza el registro manual o disperso (cuadernos, hojas de cálculo y mensajes) por una plataforma web única que conecta la recepción, el diagnóstico, la autorización de costos, la ejecución técnica y la entrega del vehículo.

**Objetivos clave del MVP:**
- Evitar fichas duplicadas de clientes y vehículos mediante identificadores únicos y búsqueda previa.
- Conservar el historial completo de visitas, reparaciones, repuestos y cambios de propietario por vehículo.
- Comunicar a recepción el estado, el último avance y la bitácora de cada orden sin interrumpir al mecánico.
- Controlar cotizaciones y autorizaciones del propietario antes y durante la reparación.
- Garantizar la trazabilidad mediante baja lógica, bitácora de solo inserción y control de acceso por rol.

---

## Módulos y alcance

La primera versión contempla **6 módulos funcionales** y capacidades transversales (`RF-001` a `RF-037` obligatorios; `RF-038` reportes como ampliación opcional del Sprint 3):

| Módulo | Capacidades principales |
| :--- | :--- |
| **Clientes** | Búsqueda, registro sin duplicados (`CC`, `CE`, `NIT`, `PAS`), actualización de contacto y baja lógica. |
| **Vehículos** | Registro con placa única normalizada (5–7 caracteres alfanuméricos), vinculación a propietario, historial de propietarios y antecedentes técnicos. |
| **Mecánicos** | Gestión de fichas del personal técnico, especialidad, estado y conteo de órdenes abiertas asignadas. |
| **Servicios** | Catálogo con código único y precio base en COP; el precio aplicado se fija en la orden y no cambia si se edita el catálogo. |
| **Órdenes de servicio** | Apertura (`OS-AAAA-NNNNN`), cotización, asignación/reasignación de mecánico, seguimiento de estados, autorización del cliente, cierre, cancelación, bitácora y comprobante PDF. |
| **Reparaciones** | Registro de actividades técnicas, ejecutor real (con soporte para captura por tercero), repuestos asociados y trabajos pendientes. |
| **Transversal** | Autenticación, políticas de acceso por rol, gestión de usuarios, panel de inicio y reportes básicos. |

### Exclusiones del MVP
Quedan fuera de esta versión: aplicación móvil nativa, integración con hardware de diagnóstico, facturación electrónica, pasarelas de pago, inventario avanzado de repuestos, integración con proveedores, IA para diagnóstico mecánico, portal de clientes con notificaciones automáticas (SMS, correo o WhatsApp) y gestión multisucursal.

---

## Actores y roles

| Rol | Responsabilidades y permisos principales |
| :--- | :--- |
| **Administrador** | Acceso total a todos los módulos (`C/R/U`), gestión de usuarios, asignación/reasignación, cierre y cancelación (incluidas órdenes que ya estuvieron *En reparación*), y generación de reportes. |
| **Recepcionista** | Gestión de clientes y vehículos (`C/R/U`), apertura y gestión de órdenes (`C/R/U/A`), registro de autorizaciones, cierre, cancelación antes de reparación, generación de comprobante PDF y registro de avances por tercero. |
| **Mecánico** | Consulta de vehículos de sus órdenes y del catálogo de servicios; consulta y actualización de órdenes asignadas; registro, corrección y anulación de reparaciones propias. |
| **Cliente** | Actor de negocio indirecto (sin cuenta en el sistema); recibe la información y entrega autorizaciones a través de recepción. |

---

## Ciclo de vida de la orden de servicio

Cada orden posee un número único consecutivo anual (`OS-AAAA-NNNNN`) y transita por **7 estados** controlados (`RN-009`):

```mermaid
flowchart LR
    N((Nueva)) --> R[Recibida]
    R --> D[En diagnóstico]
    D --> EA[Esperando autorización]
    D --> ER[En reparación]
    D --> F[Finalizada]
    EA --> ER
    ER --> EA
    ER --> F
    F --> ER
    F --> EA
    F --> C[Cerrada]
    R --> X[Cancelada]
    D --> X
    EA --> X
    ER --> X
```

**Reglas de negocio destacadas:**
- **Orden abierta única:** Un vehículo no puede tener más de una orden abierta simultáneamente (estados distintos de `Cerrada` y `Cancelada`).
- **Autorización del propietario (`RN-015`):** Solo el propietario registrado al ingreso puede autorizar. Si durante *En reparación* el total supera el **110 %** del último monto aprobado, la orden vuelve automáticamente a *Esperando autorización*.
- **Pendientes y cierre (`RN-010`):** No se puede pasar a `Finalizada` ni `Cerrada` mientras existan trabajos pendientes abiertos.
- **Inmutabilidad y baja lógica (`RN-013`, `RN-016`):** Las órdenes `Cerrada` y `Cancelada` son de solo lectura. No se eliminan registros físicamente; los registros se desactivan o anulan conservando la bitácora y el historial.

---

## Pila tecnológica

| Componente | Tecnología | Uso en el proyecto |
| :--- | :--- | :--- |
| **Lenguaje de servidor** | PHP 8.3+ | Lógica de negocio en el servidor |
| **Framework** | Laravel 13 (MVC) | Rutas, controladores, Eloquent ORM, Blade, Artisan, Policies y Gates |
| **Base de datos** | MySQL 8.4 (InnoDB, `utf8mb4`) | Persistencia relacional con integridad referencial (`ON DELETE RESTRICT`) |
| **Frontend** | HTML5, CSS3, Bootstrap 5, JavaScript (ES6+) | Vistas Blade responsivas (≥ 768 px y ≥ 1280 × 720) e interacción con Vite |
| **Comprobantes PDF** | `laravel-dompdf` | Generación del comprobante imprimible de la orden de servicio |
| **Pruebas** | Pest / PHPUnit | Pruebas automatizadas de reglas críticas y flujos de aceptación |
| **Herramientas** | Composer, npm, Git, GitHub | Gestión de dependencias y control de versiones |
| **Entorno local** | Laragon, XAMPP o Laravel Sail (Docker) | Ejecución y demostración local |

> **Convenciones de datos:** Zona horaria `America/Bogota`, valores monetarios en **COP** (`DECIMAL(12,2)`) sin impuestos ni facturación electrónica.

---

## Entidades principales de datos

El modelo relacional especificado en el SRS se organiza alrededor de las siguientes entidades:

- `clientes` — Propietarios de vehículos y solicitantes de órdenes.
- `vehiculos` & `historial_propietarios` — Identificación por placa única y trazabilidad de cambios de dueño.
- `mecanicos` & `usuarios` — Personal técnico (opcionalmente vinculado a usuario) y cuentas con rol.
- `servicios` & `orden_servicio` — Catálogo de servicios y relación N:M con precio aplicado inmutable.
- `ordenes` — Solicitud de atención, kilometraje, motivo, estado, responsable y total.
- `autorizaciones` — Decisiones de aprobación/rechazo del propietario y montos cubiertos.
- `reparaciones`, `repuestos` & `pendientes` — Actividades técnicas, insumos y trabajos pendientes por resolver.
- `bitacora_orden` — Registro cronológico de solo inserción para auditoría de eventos relevantes.

---

## Metodología y planificación

El proyecto sigue **Scrum simplificado** con una duración total de **4 semanas**:

1. **Semana 1 — Análisis y diseño:** Levantamiento de necesidades (`NEC-001` a `NEC-014`), especificación de requisitos (`SRS v1.2`), MER, diagramas UML y prototipos.
2. **Semanas 2 a 4 — Sprints 1, 2 y 3:** Desarrollo incremental en Laravel/MySQL, seeders de datos de ejemplo y verificación con la matriz de pruebas de aceptación (`CP-01` a `CP-25`).

---

## Estructura del repositorio

```text
Taller-automotriz/
├── documentacion/
│   ├── HISTORIAS_DE_USUARIO.md                       # Historias de usuario en Markdown (HU-01 a HU-38)
│   ├── Historias_de_Usuario_Taller_Automotriz.docx   # Historias de usuario en Word (HU-01 a HU-38)
│   ├── MER_Taller_Automotriz.drawio                  # Modelo Entidad-Relación editable (Draw.io)
│   ├── MER_Taller_Automotriz.png                     # Modelo Entidad-Relación (imagen PNG)
│   ├── PRODUCT_BACKLOG.md                            # Product Backlog en Markdown
│   ├── Product_Backlog_Taller_Automotriz.xlsx        # Product Backlog priorizado en Excel
│   └── SRS_Talleres_Automotrices_v1_2.docx           # Especificación de Requisitos de Software (v1.2)
└── README.md                                         # Documentación principal del proyecto
```

---

## Documentación de referencia

- **Especificación de Requisitos de Software (SRS v1.2):** [documentacion/SRS_Talleres_Automotrices_v1_2.docx](documentacion/SRS_Talleres_Automotrices_v1_2.docx)
- **Modelo Entidad–Relación (MER):** [Imagen PNG](documentacion/MER_Taller_Automotriz.png) · [Archivo editable Draw.io](documentacion/MER_Taller_Automotriz.drawio)
- **Historias de Usuario (Word):** [documentacion/Historias_de_Usuario_Taller_Automotriz.docx](documentacion/Historias_de_Usuario_Taller_Automotriz.docx) · ([versión Markdown](documentacion/HISTORIAS_DE_USUARIO.md))
- **Product Backlog (Excel):** [documentacion/Product_Backlog_Taller_Automotriz.xlsx](documentacion/Product_Backlog_Taller_Automotriz.xlsx) · ([versión Markdown](documentacion/PRODUCT_BACKLOG.md))
- **Estándares de referencia:** ISO/IEC/IEEE 29148 (ingeniería de requisitos) e ISO/IEC 25010 (calidad de software).
