# Antecedentes Consolidados para Entorno Remoto — CORDANO PMS (v2.0.0)

> **Propósito:** Documento maestro de recopilación de antecedentes para iniciar sesiones en **Antigravity Cloud Environment** (`https://antigravity.google`) conectado a `brau450unab/cordano-pms-oficial`.  
> **Fuentes consolidadas:** Sesiones **`1 PRINCIPAL V4`** (`a0d0d2eb-3584-4746-8720-c446f9a56dce`) y **`6 DOCUMENTACION`** (`33563bff-fe19-497c-b065-97d247aa58f8`).

---

## 1. Identidad del Sistema y Recinto
- **Plataforma:** Cordano Parking Management System (PMS) — *ParkOps*.
- **Recinto físico:** Serrano 447, Iquique, Chile.
- **Capacidad oficial:** 30 plazas físicas (**Sector A `01–15`** techado / **Sector B `16–30`** general) + 5 sobrecupos (`SC-01..05`).
- **Base legal:** Ley N° 20.967 de Estacionamientos en Chile (tramos `30+10` min, truncamiento pro-consumidor `Math.floor`, gracia de **15 minutos**, recargo por ticket extraviado de **`$ 8.000 CLP`** con validación diferida).
- **Stack técnico:** React 18 + Vite + TypeScript + Tailwind CSS + Firebase/Firestore + Offline-First (IndexedDB + Service Worker `sw.js`) + Docker/Cloud Run.

---

## 2. Alcance Definitivo y Exclusiones Formales (Consolidado en `6 DOCUMENTACION`)
Para evitar reabrir requerimientos descartados en sesiones futuras, estas 3 integraciones están **formalmente anuladas**:
1. **Sin conexión SOAP directa al SII:** No usa certificado `.pfx` ni envío telemático en vivo. Emite comprobantes internos de garita con desglose Neto + IVA (19%) y Resumen de Ventas Diarias (RVD).
2. **Sin cámaras LPR / RTSP:** No hay integración con streams CCTV. El ingreso de patentes es **Keyboard-First** (<5 s) con validación de formato chileno y placas extranjeras (ZOFRI / Bolivia / Perú / Argentina).
3. **Sin pasarela de pago online para abonados:** Los convenios mensuales (`$ 75.000 CLP`) y pernoctaciones (`$ 8.000 CLP`) se administran internamente asentando manualmente transferencias o pagos POS Transbank físicos.

---

## 3. Reglas Operativas, RBAC y Arquitectura (`1 PRINCIPAL V4` + `6 DOCUMENTACION`)

### 3.1. Segregación Estricta de Roles (RBAC)
- **Sin switcher rápido de rol:** El cambio de perfil exige `logout()` explícito.
- **Operador / Cajero (`isShiftOwner`):** Modelo *Single-Writer*. Al iniciar sesión el POS está bloqueado hasta pulsar **"Iniciar Turno"** y declarar el fondo base (**`$ 50.000 CLP`**). Solo el cajero titular del turno puede emitir tickets y cobrar; otros usuarios quedan en modo visor (`isViewerOnly`). No puede editar tarifas ni convenios.
- **Supervisor:** Control de patio 2D (Drag & Drop), autorización presencial con PIN de 4 dígitos, sangrías de caja y validación en lote de **Aprobaciones Express Diferidas** (`PIN 9988`). Si entra a `/pos` durante un turno ajeno, ve modo solo lectura.
- **Administrador:** Incompatibilidad contable estricta con caja (`canOperatePos: false`: no abre turnos ni cobra en POS). Gestiona tarifas versionadas (sin afectar retroactivamente vehículos ya en patio), convenios, auditoría SHA-256 y reportes RevPAS.

### 3.2. Flujos Críticos Implementados
- **Garita POS Split-Screen (`PosView.tsx`, `PatioMatrix2D.tsx`):** Check-in a la izquierda, Check-out a la derecha, atajos `F1`–`F10`, matriz 2D con Drag & Drop nativo (`moveOrSwapVehicleSlot`) y reubicación táctil en móvil.
- **Ticket Térmico 80mm (`CheckoutReceiptModal.tsx`, `pdfGenerator.ts`, `escPosDriver.ts`):** Impresión `@media print` 80mm, PDF vectorial, QR de verificación, enlace WhatsApp y soporte ESC/POS.
- **Aprobaciones Express Diferidas (`AntifraudPinModal.tsx`):** Para no trabar la barrera en hora punta, el cajero libera excepciones con justificación obligatoria (`>30` caracteres en alertas rojas, `>10` en verdes) y la validación con PIN de Supervisor (`9988`) se realiza en lote al cierre.
- **Cierre Ciego en Stepper (`CierreCajaCiego.tsx`, `/operacion/cierre`):**
  1. Pre-cierre y validación en lote de Aprobaciones Express Diferidas (`PIN 9988`).
  2. Control 1 a 1 de custodia vehicular en patio (o traspaso al relevo).
  3. Conciliación de vouchers POS Transbank y transferencias.
  4. Arqueo físico ciego (el cajero no ve el esperado del sistema), separando fondo de gaveta (`$ 50.000 CLP`) vs. sobre de remesa.
  5. Sellado criptográfico `SHA-256` (`cryptoSha256.ts`), bloqueo del turno y **Reporte Z en hoja A4** obligatorio en **2 copias** (Garita y Administración) con **2 casillas de firma física**.

### 3.3. Suite Móvil de Supervisión & WCAG 2.2 AA (`1 PRINCIPAL V4`)
- **Vista Móvil (`SupervisorMobileView.tsx`) & Dock (`PlatformNavbar.tsx`):** Dock inferior táctil de 5 pestañas (`supervision`, `patio`, `flujo`, `reportes`, `ajustes`), contenedor con `pb-28 md:pb-0` anti-colisión y selector claro/oscuro.
- **Accesibilidad:** Touch targets $\ge 44\times 44\text{ px}$ ($48\times 48\text{ px}$ en POS), cero emojis en UI operativa (100% `lucide-react`), `ShiftNotificationPill.tsx` posicionado en `bottom-20 md:bottom-4 left-4 z-40`, cierre de modales con `Escape`.
- **Formato CLP y Paleta:** `$ 50.000` (espacio y punto de miles, `font-mono tabular-nums`); Rosa Cordano `#E2498A` / `#C83472`, Slate `#F8FAFC`, Dark `#1E1E2F` / `#2D2D44`.

---

## 4. Estado Técnico Verificado del Repositorio
- **Código base en `origin/main`:** Sincronizado en `d824f04` (+ commits de documentación).
- **Validación ejecutada:** `tsc --noEmit` con **0 errores** y `vitest run` con **29/29 tests aprobados** (`shiftSupervision.test.ts`, `tariffEngine.test.ts`, `combinatorialCertification.test.ts`).
- **Nota sobre Cloud Run:** El servicio `cordano-pms` en `gen-lang-client-0862587160` (`us-west1`, rev. `cordano-pms-00015-4m6`) tiene actualmente la facturación de GCP deshabilitada (`403` en GCS / `500` en endpoint), por lo que este repositorio GitHub es la fuente activa de trabajo en la nube.

---

## 5. Prompt Inicial Recomendado para la Nueva Conversación Remota

Copia y pega este texto al abrir tu nueva conversación en **Antigravity Cloud Environment**:

```text
Hola Antigravity. Estoy iniciando el trabajo en el entorno remoto sobre el repositorio conectado de Cordano PMS (Serrano 447, Iquique).

Por favor lee estos archivos para recopilar todos los antecedentes consolidados de las sesiones anteriores ("1 PRINCIPAL V4" y "6 DOCUMENTACION"):
- @AGENTS.md
- @ANTECEDENTES_ENTORNO_REMOTO.md
- @MAPA_PROYECTO_Y_SESIONES.md

Confírmame cuando hayas asimilado:
1. El alcance definitivo y las 3 exclusiones formales (sin SII SOAP, sin LPR CCTV, sin pasarela online de abonados).
2. Las reglas de negocio (Ley 20.967, RBAC estricto sin switcher rápido, Cierre Ciego SHA-256, Aprobaciones Express Diferidas y WCAG 2.2 AA móvil).
3. El estado actual del código en main.

Mi primer objetivo en este entorno remoto es: [INDICA AQUÍ TU TAREA]
```
