# -S3-System-Brief-Backlog-en-herramienta-real
#  RestOrder — Gestión de Pedidos, Cocina y Caja

## 1) Nombre del sistema

**RestOrder — Gestión de Pedidos, Cocina y Caja**

---

## 2) Problema que resuelve (Resumen)

En muchos restaurantes, la toma de pedidos se realiza en papel o de forma verbal, lo que genera errores, retrasos y falta de coordinación entre meseros, cocina y caja.

Los pedidos pueden extraviarse, duplicarse o cobrarse incorrectamente.  
Además, no existe trazabilidad clara sobre tiempos de preparación ni control en tiempo real de ventas.

El sistema propone digitalizar el flujo completo: el mesero registra el pedido en una tableta, este se envía automáticamente a cocina y se sincroniza con el módulo de caja.

De esta manera se mejora la velocidad del servicio, se reducen errores y se obtiene control centralizado de la operación.

---

## 3) Usuarios / Stakeholders

- Mesero  
- Cocina (chef / personal de preparación)  
- Cajero  
- Administrador del restaurante  
- Cliente (impactado indirectamente por el servicio)  

---

## 4) Objetivos de éxito

- Reducir errores en pedidos en al menos **50%** comparado con el proceso manual.  
- Disminuir el tiempo promedio desde toma de pedido hasta envío a cocina a **< 5 segundos**.  
- Reducir el tiempo promedio de facturación a **< 2 minutos por mesa**.  
- Contar con reporte diario automático de ventas y productos más vendidos.  

---

## 5) Alcance (Scope) — incluye

- Registro de pedidos por mesa desde tableta del mesero.  
- Envío automático del pedido al sistema de cocina en tiempo real.  
- Visualización en cocina con estado del pedido (pendiente, en preparación, listo).  
- Actualización del estado visible para meseros.  
- Integración con módulo de caja para cálculo automático de cuenta.  
- Generación de factura o ticket.  
- Gestión básica de menú (crear, editar, activar/desactivar productos).  
- Reportes básicos de ventas diarias.  

---

## 6) No alcance (No-scope) — NO incluye

- Integración con plataformas externas de delivery (Uber Eats, etc.) en v1.  
- Gestión avanzada de inventario automático.  
- Facturación electrónica certificada ante autoridades fiscales (fase futura).  
- Programa de fidelización o puntos para clientes.  
- Aplicación móvil para clientes.  

---

## 7) Supuestos

- El restaurante cuenta con conexión estable a internet o red local interna.  
- Los meseros disponen de tabletas funcionales.  
- El menú está previamente digitalizado.  
- El personal recibirá capacitación básica del sistema.  
- El volumen inicial es de un solo restaurante (no cadena multi-sucursal).  

---

## 8) Riesgos y mitigaciones

### Riesgo 1: Fallo de red que impida enviar pedidos a cocina  
**Mitigación:** Modo offline temporal con sincronización automática al restablecer conexión.

### Riesgo 2: Resistencia del personal al cambio tecnológico  
**Mitigación:** Interfaz simple + capacitación práctica + soporte inicial en operación.

### Riesgo 3: Errores en precios configurados en el sistema  
**Mitigación:** Permisos restringidos para edición de menú + validación y revisión diaria por administrador.

---

## 9) Requerimientos v1

### Funcionales (FR)

- **FR-01:** El sistema debe permitir al mesero crear un pedido asociado a una mesa.  
- **FR-02:** El sistema debe permitir agregar, editar o eliminar productos antes de confirmar el pedido.  
- **FR-03:** El sistema debe enviar automáticamente el pedido confirmado al módulo de cocina en tiempo real.  
- **FR-04:** El personal de cocina debe poder cambiar el estado del pedido (pendiente, en preparación, listo).  
- **FR-05:** El mesero debe visualizar el estado actualizado del pedido de su mesa.  
- **FR-06:** El sistema debe calcular automáticamente el total de la cuenta incluyendo impuestos.  
- **FR-07:** El cajero debe poder registrar el pago (efectivo, tarjeta u otro método).  
- **FR-08:** El sistema debe generar un ticket o comprobante de pago.  
- **FR-09:** El administrador debe poder generar un reporte diario de ventas.  

---

### No funcionales (NFR) — medibles / verificables

- **NFR-01 (Performance):** El envío de pedido a cocina debe tardar ≤ 5 segundos en el 95% de los casos (p95).  
- **NFR-02 (Disponibilidad):** El sistema debe alcanzar 99% de disponibilidad mensual.  
- **NFR-03 (Usabilidad):** Un mesero nuevo debe poder registrar un pedido básico en menos de 3 minutos tras capacitación inicial.  
- **NFR-04 (Seguridad):** Acceso al sistema mediante autenticación por usuario y contraseña con roles (mesero, cocina, cajero, admin).  
- **NFR-05 (Integridad de datos):** Toda transacción de venta debe quedar registrada con fecha, hora y usuario responsable.


## Diagrama de Contexto

```mermaid
flowchart LR
    Mesero["Mesero (Tableta)"] -->|Registra pedido| RestOrder["RestOrder - Sistema de Pedidos"]
    Cocina["Cocina"] -->|Actualiza estado| RestOrder
    Cajero["Caja"] -->|Registra pago| RestOrder
    Admin["Administrador"] -->|Consulta reportes| RestOrder

    RestOrder --> DB["Base de datos"]
    RestOrder --> Printer["Impresora de tickets"]
```
