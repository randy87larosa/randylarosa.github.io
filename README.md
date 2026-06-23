# Randy La Rosa — Odoo Solution Architect · Technical Lead · Portfolio

Portafolio personal disponible en [randylarosa.github.io](https://randylarosa.github.io).

---

## Sobre mí

Ingeniero en Ciencias Informáticas con más de **13 años en el ecosistema Odoo**, evolucionando desde desarrollador hasta **Solution Architect** y **Technical Lead**. Backend en Python, frontend en OWL/TypeScript, sobre PostgreSQL y Odoo.sh. Especialización en contabilidad, POS, integraciones fiscales LATAM, migraciones entre versiones y liderazgo técnico.

- **Odoo:** versiones 14 → 19
- **Países:** Costa Rica, Gibraltar, España, México, Argentina, Canadá y Estados Unidos
- **Disponibilidad:** remoto

---

## Stack técnico

### Backend
- Python 3 · Odoo ORM
- Computed fields · constraints · wizards · onchange · services
- Seguridad: access rules, record rules
- Crons y procesos automatizados

### Frontend
- OWL Components · TypeScript
- XML templates · QWeb
- Client actions
- Assets backend / website

### Base de datos
- PostgreSQL
- Índices en campos críticos
- Análisis de consultas lentas
- `read_group` y agrupaciones

### DevOps
- Odoo.sh · GitHub
- Branching: feature / fix / release
- Staging y testing funcional
- Logs · trazas · rollback

### Integraciones
- APIs REST
- Payloads XML / JSON
- Integraciones fiscales (Hacienda Costa Rica)
- Google Merchant Center
- Servicios de validación externos

### Entornos
- Multi-compañía
- Migración entre versiones de Odoo
- POS online / offline
- Reportes financieros

---

## Proyectos destacados

> **Nota de confidencialidad:** No se muestran capturas ni enlaces reales. Los proyectos se presentan como casos de estudio con código anonimizado o demostrativo.

### OSG Security · Gibraltar · v18
Sistema de gestión y captura de información de sistemas de alarmas para empresa de seguridad de bancos y cajeros. Modelos a medida, clasificación de datos y reportes QWeb/PDF.

**Tags:** Modelos a medida · QWeb / PDF · Reportes

---

### IEF · ief.org · España · v16 → v18
Plataforma de gestión de formación: catálogo de cursos, planificación de ediciones, clases, estudiantes y evaluaciones. Módulos a medida con Website/Portal. Migrado de v16 a v18.

**Tags:** Modelos a medida · Website / Portal · v16 → v18

---

### RESA Expo · España · v19
Sistema de logística para control de traslado completo de mercancías y módulo de gestión de precios diferenciados. Desarrollado sobre Odoo 19.

**Tags:** Logística · Inventory · Pricelists

---

### Facturación Electrónica · Costa Rica
Capa EDI sobre `account.move` para generar, validar, enviar y consultar documentos fiscales: XML, estados asíncronos, documentos relacionados, pagos parciales y trazabilidad en chatter.

**Tags:** Accounting · XML · Multi-company

---

### POS Kiosko con stock centralizado
Flujo POS para kioskos sin inventario propio: cada venta genera compra, venta intercompañía y pickings hacia/desde una compañía central, con trazabilidad por lote y reversión en devoluciones.

**Tags:** Point of Sale · Inventory · Intercompany

---

### Reporte financiero P&L personalizado
Personalización del motor de reportes financieros: agrupaciones contables, líneas de total por grupo, comparación por períodos y normalización de columnas con valores `None`/cero.

**Tags:** Account Reports · Python

---

### Website de subastas de vehículos
Plataforma de subastas sobre Odoo Website: modelos de subasta/vehículo/oferta, controladores y formularios públicos, vistas portal, slugs limpios y flujo de mejor oferta.

**Tags:** Website · Portal · Controllers

---

### Conector Google Merchant Center
Sincronización de productos Odoo → Google Merchant Center: extensión de `product.template`, payloads JSON, validación de imágenes públicas, cron e idempotencia entre creados y actualizados.

**Tags:** REST API · eCommerce · Cron

---

### Extensiones de Odoo Survey
Nuevos tipos de respuesta: selección de empleado, firma digital en la última página, multi-upload de imágenes e impresión PDF, sin romper el submit estándar.

**Tags:** Survey · Attachments · QWeb

---

### Integración Twilio + CRM
Control de llamadas y estados de agentes integrado con el CRM de Odoo: registro automático de comunicaciones, automatización de procesos comerciales y trazabilidad sobre leads y oportunidades.

**Tags:** Twilio · CRM · Webhooks

---

### Discuss Plus / OWL Frontend
Experiencia tipo Discuss personalizada con componentes OWL: client action propia, sidebar extendida, categorías, búsqueda rápida de canales y botones adicionales en el composer, heredando templates del módulo Mail sin conflictos.

**Tags:** OWL · Mail / Discuss · Client actions · JS assets

---

## Trayectoria profesional

| Periodo | Empresa | Rol |
|---|---|---|
| 2023 — Actualidad | **Prointec** | Senior Odoo Developer · Technical Lead |
| 2022 — 2023 | **Birtum** | Odoo Development Lead |
| 2019 — 2021 | **Unoobi** | Senior Odoo Developer |
| 2018 — 2019 | **Diagram Software Europa S.L.U.** | Senior Odoo Developer |
| 2013 — 2018 | **Desoft** | Odoo Developer |

---

## Educación

- **Ingeniero en Ciencias Informáticas** — Universidad de las Ciencias Informáticas (UCI), 2007 — 2012

## Certificaciones

- Certificación Funcional Odoo 17
- Claude Code in Action

## Idiomas

- **Español:** Nativo
- **Inglés:** Básico — lectura técnica y comunicación profesional escrita

---

## Migraciones

Migro bases de datos y desarrollos personalizados desde **cualquier versión de Odoo hacia cualquier versión superior**, incluyendo saltos de varias versiones a la vez (ej: v14 → v18, v16 → v19).

**Rango soportado:** v14 · v15 · v16 · v17 · v18 → v19

### Áreas migradas
Modelos · Vistas XML · Seguridad · QWeb · Reportes contables · POS · OWL · Controllers · Integraciones · Datos + scripts

### Proceso de migración
1. Auditoría de módulos, dependencias y deuda técnica
2. Adaptación de código Python, XML y assets OWL
3. Scripts de migración de datos en PostgreSQL
4. Pruebas funcionales por flujo crítico
5. Validación de rendimiento y consistencia

### Retos que resuelvo
- Métodos estándar renombrados o eliminados
- Cambios en reportes financieros
- Cambios en POS y frontend OWL
- Campos obsoletos o reubicados en la BD
- Localizaciones personalizadas incompatibles

**Ejemplo real:** la plataforma de formación de IEF nació en Odoo 16 y fue migrada a Odoo 18, conservando cursos, ediciones, estudiantes y evaluaciones sin pérdida de datos.

---

## Contacto

- **Email:** [randylarosa87@gmail.com](mailto:randylarosa87@gmail.com)
- **LinkedIn:** [linkedin.com/in/randy-la-rosa-56789b20a](https://www.linkedin.com/in/randy-la-rosa-56789b20a/)
- **GitHub:** [github.com/randylarosa87](https://github.com/randylarosa87)
- **CV:** [`Randy_La_Rosa_CV.pdf`](./Randy_La_Rosa_CV.pdf)

---

## Estructura del repositorio

```
randylarosa.github.io/
├── index.html           # Portafolio (ES/EN, bilingüe)
├── Randy_La_Rosa_CV.pdf # Currículum vitae
└── README.md            # Este archivo
```

---

© Randy La Rosa · Senior Odoo Developer
