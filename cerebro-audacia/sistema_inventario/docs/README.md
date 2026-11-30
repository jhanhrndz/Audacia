# Documentación Oficial — Sistema de Inventario AudacIA (`sistema_inventario`)

Esta carpeta organiza de forma separada la **Guía de Usuario final (PDF)** y la **Documentación Técnica y de Arquitectura** del módulo **`sistema_inventario`** (*Hacu Inventario*).

---

## 1. Guía de Usuario (PDF — Usuarios Finales)

* **[`Guia_de_Usuario_Hacu_Inventario.pdf`](Guia_de_Usuario_Hacu_Inventario.pdf)**  
  Manual práctico e ilustrado en PDF diseñado para **operarios de bodega, almacenistas, administradores y superusuario**. Cubre encendido y acceso en red local HTTPS, roles y plantillas 1-clic, Dashboard, catálogo, escáner de códigos de barras, movimientos (entradas, dotaciones, préstamos, devoluciones, bajas, traslados, conteos y reversiones), infraestructura, alertas, asistente de voz/chat **Hacu Inventario**, reportes, exportaciones, respaldos y preguntas frecuentes.

---

## 2. Documentación Técnica y de Arquitectura (`tecnica/`)

Documentación modular orientada a **desarrolladores, arquitectura, soporte técnico y administradores del servidor**:

| Documento | Contenido |
| :--- | :--- |
| **[`tecnica/01_arquitectura_y_modulos.md`](tecnica/01_arquitectura_y_modulos.md)** | Arquitectura en capas (`Uvicorn ASGI + TLS`, Django 4.2, SQLite WAL / PostgreSQL, conexión a El Cerebro LLM), stack tecnológico y mapa completo de carpetas. |
| **[`tecnica/02_modelo_datos_e_invariantes.md`](tecnica/02_modelo_datos_e_invariantes.md)** | Catálogo de los **16 modelos** (`cuentas` + `inventario`), diagrama entidad-relación, migraciones y reglas invariantes de dominio (`almacén único`, `DN-01`, `es_prestable`, `clave_canonica`). |
| **[`tecnica/03_motor_transaccional_y_seguridad.md`](tecnica/03_motor_transaccional_y_seguridad.md)** | Transacciones ACID (`transaction.atomic`, `select_for_update`), idempotencia + SHA-256, tolerancia a cortes de Wi-Fi, seguridad HTTP, matriz de **19 permisos granulares (PBAC)**, sesiones y auditoría inmutable. |
| **[`tecnica/04_motor_haku_voz_y_api.md`](tecnica/04_motor_haku_voz_y_api.md)** | Pipeline de audio (`faster-whisper` + VAD + `Piper TTS`), arquitectura del agente (`PlanHaku`), sesiones OCC/HMAC, caché con firma de permisos, **18 endpoints `/api/haku/`**, escáner web e importador CSV. |
| **[`tecnica/05_despliegue_y_operacion.md`](tecnica/05_despliegue_y_operacion.md)** | Despliegue en la Torre LAN HTTPS, Firewall, certificados TLS, tabla de variables `.env`, comandos CLI `manage.py` y respaldos/restauración SHA-256. |
