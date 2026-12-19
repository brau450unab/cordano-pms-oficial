# Mapa del Proyecto, Organización de Archivos y Sesiones Vinculadas

> **Directorio:** `PROYECTO CORDANO ENTREGABLE`  
> **Iniciativa / Sistema:** **Cordano PMS (Parking Operations & Management System)**  
> **Ubicación Cloud / Drive:** `Mi unidad (automatizable@gmail.com)/PROYECTOS ANTIGRAVITY/PROYECTO CORDANO ENTREGABLE`  
> **Repositorio GitHub Oficial:** `https://github.com/brau450unab/cordano-pms-oficial` (`main` @ `d824f04`)  
> **Producción Cloud Run:** `https://cordanopms.ai.studio` (`cordano-pms-00015-4m6`, `us-west1`)  
> **Última Actualización del Índice:** Diciembre 2026

> [!IMPORTANT]
> Este documento es la **fuente canónica de orientación** para cualquier sesión de Antigravity (local o **Antigravity Cloud Environment**). Resume la arquitectura real vigente en `v2.0.0`, la estructura de carpetas y la línea de sesiones que construyeron la versión publicada, tomando como eje principal la conversación **`1 PRINCIPAL V4` (`a0d0d2eb-3584-4746-8720-c446f9a56dce`)**.

---

## 🎯 1. Visión General del Proyecto (v2.0.0 Master Release)

Sistema integral de gestión operativa, control de accesos y punto de venta para el estacionamiento **Serrano 447, Iquique, Chile** (30 plazas: Sector A `01–15` y Sector B `16–30`). Cumple con la Ley N° 20.967 de Estacionamientos, gracia de 15 minutos, recargo antifraude por ticket extraviado ($ 8.000 CLP), Arqueo Ciego de Caja sellado con SHA-256 y supervisión móvil certificada WCAG 2.2 AA.

- **Stack Tecnológico Real Vigente:** `React 18 + Vite + TypeScript + Tailwind CSS + Firebase + Google Cloud Run + Cloud Functions + Docker`
- **Documentos de Referencia Canónica:** [AGENTS.md](AGENTS.md), [GEMINI.md](GEMINI.md), [CONTEXT.md](CONTEXT.md), [HANDOFF.md](HANDOFF.md), [VERSION_CANONICA_v2.0.md](VERSION_CANONICA_v2.0.md), [DESIGN.md](DESIGN.md)

---

## 📁 2. Organización Real del Directorio (Post-Purga)

| Carpeta / Archivo | Propósito y Contenido Vigente |
| :--- | :--- |
| `src/` | Núcleo productivo React 18 + TypeScript: Garita POS (`PosView.tsx`, `LiveOperationsView.tsx`), Matriz 2D Drag & Drop (`PatioMatrix2D.tsx`), Supervisión Móvil (`SupervisorMobileView.tsx`), Cierre Ciego (`CierreCajaCiego.tsx`), Ticket 80mm (`CheckoutReceiptModal.tsx`), Contexto & RBAC (`ParkingContext.tsx`). |
| `public/` | Activos estáticos, branding oficial y Service Worker PWA `v2.0.0`. |
| `cloud-functions/` | Funciones serverless de apoyo y sincronización en la nube. |
| `tests/` | Suite de pruebas unitarias/combinatorias (Vitest — 47/47 tests) y E2E (Playwright). |
| `scripts/` y `cloudbuild.yaml` | Scripts de despliegue y pipeline de compilación hacia Google Cloud Run. |
| `documentacion_historica/` | Archivo histórico consolidado (`contexto_conversaciones/`, `docs_arquitectura_y_prds/`, `docs_versiones_archivadas/`). Contiene antecedentes de diseño y evolución previa sin mezclar código obsoleto. |

### ⚡ Comandos Rápidos de Desarrollo
- **Servidor Local (`localhost:3000`):** `npm run dev`
- **Pruebas Unitarias / Combinatorias:** `npx vitest run`
- **Verificación TypeScript:** `npx tsc --noEmit`
- **Build de Producción:** `npm run build`

---

## 🧠 3. Consolidación de Conversaciones del Proyecto

### Sesión Principal Canónica
| Sesión | ID | Rol en la Versión Publicada (`v2.0.0`) |
| :--- | :--- | :--- |
| **1 PRINCIPAL V4** | `a0d0d2eb-3584-4746-8720-c446f9a56dce` | **Sesión Maestra de Consolidación y Publicación.** Centralizó la purga de carpetas legadas (`cordano-pms-version-publicada`, `NUEVO PMS CORDANO`), la segregación estricta de roles RBAC (eliminación del switcher rápido), la suite de Supervisión Móvil (`SupervisorMobileView.tsx`), la certificación WCAG 2.2 AA, los 47/47 tests Vitest y el despliegue final a Cloud Run (`cordano-pms-00015-4m6`) y GitHub (`d824f04`). |

### Sesiones Especializadas que Alimentaron la Versión Final
Estas sesiones aportaron definiciones de arquitectura, negocio o diseño que quedaron incorporadas en `v2.0.0` (y cuyos antecedentes documentales viven en `documentacion_historica/`):

| Sesión | ID | Aporte Consolidado en `v2.0.0` |
| :--- | :--- | :--- |
| **6 DOCUMENTACION** | `33563bff` | PRDs oficiales, modelo de datos de Serrano 447 (30 plazas) y flujo de **Aprobaciones Express Diferidas**. |
| **INTERFAZ** | `6eeff568` | UX de garita split-screen, atajos `F1`–`F10` y paleta corporativa Cordano (`#E2498A`, `#F8FAFC`, `#1E1E2F`). |
| **Flujo De Turnos Y Caja** | `cae2017a` | Bloqueo previo a apertura de turno, fondo base `$ 50.000 CLP` y stepper de Cierre Ciego en 4 etapas. |
| **2 DISEÑO MOVIL** | `0351511d` | Auditoría inicial de vistas móviles, reducción de redundancia y dock inferior táctil. |
| **3 BACKEND** | `26fdce23` | Estructura de persistencia Firebase / Firestore y durabilidad de registros y turnos. |
| **4 ARQ. REPORTES** | `76e7ff7c` | Enfoque de reportes en rentabilidad, prevención de fugas, Corte Z A4 (2 copias, 2 firmas) y auditoría SHA-256. |
| **5 ARQ. CONFIGURACIONES** | `bae3075a` | Arquitectura de configuración de tarifas, tolerancia de 15 min y reglas operativas sin barreras. |

> *(Las sesiones exploratorias tempranas de septiembre 2026 sobre `NUEVO PMS CORDANO` y prototipos v0.x/v1.0 se consideran **superadas** por `1 PRINCIPAL V4` y permanecen solo como referencia histórica en `documentacion_historica/`).*

---

## 🤖 4. Prompt de Inicio Rápido para Nuevas Sesiones (Local o Cloud)

```text
Hola Antigravity. Estoy trabajando en "Cordano PMS" (Serrano 447, Iquique) versión v2.0.0 Master Release.
Por favor lee @AGENTS.md @CONTEXT.md @HANDOFF.md @MAPA_PROYECTO_Y_SESIONES.md para alinear el contexto completo de la versión publicada en Cloud Run y GitHub.
Mi objetivo actual es: [DESCRIBE TU TAREA AQUÍ]
```
