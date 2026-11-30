# 01. Arquitectura General y Organización Modular

El módulo **`sistema_inventario`** (*Hacu Inventario*) es una aplicación web monolítica modular desarrollada en **Python 3.12 + Django 4.2**, desplegada localmente en una estación central (**la Torre**) mediante **Uvicorn ASGI con terminación TLS directa (HTTPS)** para atender múltiples dispositivos (PCs, tablets y celulares) en la red local (LAN / Wi-Fi).

---

## 1. Arquitectura en Capas

```mermaid
flowchart TD
    CLI["Clientes LAN / Wi-Fi (Chrome / Edge en PC, Tablet, Móvil)"]
    UV["Uvicorn ASGI Server (0.0.0.0:8000) — Terminación TLS HTTPS"]

    subgraph DJ ["Aplicación Django (inventario_audacia)"]
        direction LR
        C["cuentas<br/>Auth · RBAC · Sesiones"]
        I["inventario<br/>Core ACID · Kardex · CSV"]
        W["web<br/>Dashboard · Excel/CSV"]
        H["integraciones.haku<br/>Voz STT/TTS · Agente"]
    end

    LLM["El Cerebro Central<br/>llama-server (127.0.0.1:8080)<br/>Solo planificación semántica"]
    VOZ["Audio Local<br/>faster-whisper + Piper TTS"]
    DB["Persistencia Dual<br/>SQLite (WAL) o PostgreSQL<br/>+ Respaldos SHA-256"]

    CLI -- "HTTPS / TLS 1.3 (Puerto 8000)" --> UV
    UV --> DJ
    H -- "HTTP Loopback (Solo Lectura)" --> LLM
    H --> VOZ
    DJ --> DB
```

### Principios arquitectónicos clave
1. **Separación estricta entre Comprensión y Ejecución:** El modelo LLM local (**El Cerebro**) jamás accede directamente a la base de datos ni ejecuta escrituras. Solo produce planes estructurados (`PlanHaku`) que el backend de Django valida y convierte en consultas de solo lectura o en propuestas que exigen confirmación humana explícita.
2. **Capa de Servicios como Única Puerta de Escritura:** Toda mutación de datos maestros o existencias se centraliza en `inventario/servicios/` (`datos_maestros.py`, `operaciones.py`, `stock.py`), evitando lógica de negocio duplicada en vistas o endpoints API.
3. **HTTPS nativo en LAN:** Los navegadores modernos bloquean `getUserMedia` (micrófono de Hacu y cámara del escáner de códigos de barras) sobre HTTP plano en IPs de red local. Uvicorn realiza terminación TLS directa usando certificados generados con SAN para `localhost`, `127.0.0.1` y la IP fija de la Torre.

---

## 2. Stack Tecnológico

| Capa | Tecnología | Propósito |
| :--- | :--- | :--- |
| **Runtime & Framework** | Python 3.12 (64-bit) · Django `>=4.2,<5.0` | Núcleo web, ORM, migraciones, formularios, sesiones y RBAC. |
| **Servidor de Aplicación** | Uvicorn `>=0.30` (ASGI) + `cryptography` | Servidor multihilo/asíncrono con terminación HTTPS nativa. |
| **Base de Datos** | SQLite (WAL + `busy_timeout=20000`) / PostgreSQL (`psycopg2-binary`) | Persistencia dual con integridad referencial y restricciones `CHECK`/`UNIQUE`. |
| **Reportes y Exportación** | `openpyxl >=3.1.2` · `csv` (UTF-8 BOM) · Chart.js (local) | Informes analíticos, gráficos sin dependencias externas y descargas Excel/CSV. |
| **Voz Local (Hacu)** | `faster-whisper >=1.2` · `av` · `piper-tts >=1.8` · `numpy` | Transcripción STT (CUDA/CPU), VAD, normalización RMS y síntesis WAV enviada al navegador. |
| **Frontend** | HTML5 + CSS Tokens (Dark Mode) + JS Vanilla | Cero dependencias CDN externas: fuentes, Chart.js y escáner servidos 100% en local. |

---

## 3. Mapa de Aplicaciones y Estructura de Carpetas

```text
sistema_inventario/
├── manage.py
├── .env.example
├── requirements-django.txt          # Dependencias base web, ASGI y BD
├── requirements-haku-voz.txt        # Dependencias opcionales STT/TTS local
├── inventario_audacia/              # Proyecto Django raíz
│   ├── settings.py                  # Configuración dual BD, HTTPS/LAN, sesiones, Haku
│   ├── urls.py                      # Enrutador raíz (admin, cuentas, inventario, api/haku, web)
│   ├── asgi.py / wsgi.py
├── cuentas/                         # Identidad, autenticación y autorización (RBAC/PBAC)
│   ├── models.py                    # UsuarioAudacIA, PermisoAudacIA, IntentoFallido, Presets
│   ├── forms.py / views.py / urls.py
│   ├── permisos.py                  # Mixins y decoradores (Rol, Permiso, Almacén, Superusuario)
│   ├── signals.py                   # Invariantes de cuentas y asignación de permisos base
│   ├── middleware.py                # SesionAudaciaAdminMiddleware (sesión continua de voz)
│   ├── services.py                  # Purga inmediata de sesiones activas
│   └── management/commands/         # recuperar_superusuario.py
├── inventario/                      # Núcleo operativo del inventario
│   ├── models.py                    # 13 modelos de dominio e invariantes de BD
│   ├── forms.py                     # Validación de formularios (incluye es_prestable y almacén único)
│   ├── auditoria.py                 # Registro inmutable de eventos
│   ├── importador_csv.py            # Importador por fases atómico e idempotente (SHA-256)
│   ├── servicios_ubicacion.py       # Normalización visual y clave canónica anti-duplicados
│   ├── servicios/                   # datos_maestros.py, operaciones.py, stock.py, alertas.py, respaldo/
│   ├── views/                       # catalogo, movimientos, prestamos, conteos, infraestructura, alertas, respaldos
│   └── management/commands/         # backup_inventario, restaurar_inventario, verificar_integridad_inventario, poblar_datos_prueba
├── web/                             # Dashboard analítico, informes y exportaciones
│   ├── views.py / urls.py
│   └── servicios/                   # reportes.py, excel_export.py, csv_export.py
├── integraciones/haku/              # Asistente conversacional por voz y chat
│   ├── agente/                      # contrato.py, planificador.py, herramientas.py, redactor.py, agente.py
│   ├── audio/                       # decoder, vad, normalizer, transcriber, synthesizer, pipeline
│   ├── lenguaje/                    # normalizador, interprete_semantico, costeno, siglas, numeros
│   ├── services.py                  # Orquestación, confirmación 2 pasos y ejecución segura
│   ├── servicios_sesion.py          # Persistencia OCC y firmas HMAC sobre django_session
│   ├── cache.py / buscador.py / views.py / urls.py
├── scripts/plataforma/              # Generadores TLS (PowerShell y Python X.509)
├── static/                          # haku_voz.js, barcode_scanner_web.js, haku_panel.css, chartjs, fuentes
├── templates/                       # base.html y páginas de error (403, 404, 500)
└── docs/                            # Documentación oficial (Guía de Usuario PDF + docs/tecnica/)
```
