# 04. Motor Interno de Hacu Inventario, Escáner Web e Importador CSV

---

## 1. Arquitectura Conversacional y de Voz (`integraciones/haku/`)

El módulo `integraciones/haku/` conecta la interfaz web (`panel_voz.html` + `static/js/haku_voz.js`) con audio local, planificación semántica y ejecución transaccional segura:

```mermaid
flowchart LR
    MIC["Audio Cliente<br/>(Micrófono / Espacio)"] --> AUD["Pipeline Audio<br/>av → VAD → RMS → faster-whisper"]
    TXT["Chat Escrito"] --> PLN
    AUD --> PLN["Planificador<br/>Fast-Paths + NLU Costeño<br/>+ Cerebro LLM → PlanHaku"]
    PLN -- "Lectura" --> HER["herramientas.py<br/>(Scope Almacenes)<br/>→ redactor.py"]
    PLN -- "Mutación" --> PROP["Propuesta OCC + HMAC<br/>(servicios_sesion.py)"]
    PROP -- "POST /confirmar/" --> OP["inventario/servicios/<br/>operaciones.py (ACID)"]
    HER --> RESP["Respuesta UI + Piper TTS<br/>(WAV reproducido en cliente)"]
    OP --> RESP
```

### 1.1. Pipeline de Audio (`integraciones/haku/audio/`)
1. **Decodificación (`decoder.py`):** convierte audio capturado en el navegador (WebM/Opus/WAV) mediante `PyAV` (`av`) a PCM mono 16 kHz.
2. **Análisis y VAD (`vad.py`):** detecta segmentos reales de voz y descarta silencio o ruido de fondo antes de invocar Whisper.
3. **Normalización (`normalizer.py`):** ajusta el nivel RMS a `-18 dBFS` con limitador suave de picos (`peak_limit=0.92`) calculado sobre muestras activas.
4. **Transcripción STT (`transcriber.py`):** ejecuta `faster-whisper` localmente (GPU `cuda` con `float16` o fallback `cpu`), precargado en arranque (`apps.py` warmup).
5. **Síntesis TTS (`synthesizer.py`):** normaliza abreviaturas/pronunciación (`AudacIA` → `Audacia`) y genera bytes WAV con `Piper TTS`. **Regla estricta:** el audio se envía por HTTP para reproducirse exclusivamente en el navegador del cliente, nunca en los parlantes del servidor.

### 1.2. Agente, Comprensión y Caché (`agente/`, `lenguaje/`, `cache.py`)
* **Contrato `PlanHaku` (`agente/contrato.py`):** unifica toda entrada en 4 familias: `consulta`, `mutacion_propuesta`, `formulario_asistido` y `conversacion`.
* **Planificador híbrido (`agente/planificador.py`):** combina rutas deterministas de baja latencia (*fast-paths*), normalizador léxico y expresiones regionales (`lenguaje/costeno.py`, `siglas.py`, `numeros.py`, `normalizador.py`) con inferencia al Cerebro Central (`127.0.0.1:8080`) bajo el perfil Llama 12B.
* **Herramientas de solo lectura (`agente/herramientas.py`):** ejecutan consultas ORM acotadas obligatoriamente a `usuario.obtener_almacenes_accesibles()` y soportan búsqueda indexada (`buscador.py`), filtros de reposición, `es_prestable` y consultas temporales (`servicios_temporales.py`).
* **Normalización de personas (`servicios_personas.py`):** valida nombres de destinatarios hablados mediante similitud léxica (`SequenceMatcher`); si hay ambigüedad o baja certidumbre en audio, detiene la mutación y solicita confirmación escrita (`requiere_escritura=True`).
* **Caché consistente (`cache.py`):** `HakuCacheManager` aísla entradas por firma determinista de usuario y almacenes autorizados (`user_{id}_alms_{firma}`), invalidando atómicamente tras cada transacción mediante `transaction.on_commit` y ante cambios en `UsuarioAudacIA`.

### 1.3. Persistencia OCC y Confirmación Anti-Manipulación (`servicios_sesion.py`)
* Una única propuesta pendiente por sesión con **Control de Concurrencia Optimista (OCC)** sobre `django_session` (evita sobreescrituras tardías y resurrección de propuestas canceladas o ya ejecutadas).
* Al confirmar (`POST /api/haku/confirmar/`), el cliente solo envía `propuesta_id` (y opcionalmente `idempotency_key`); el backend recupera el payload firmado con HMAC desde la sesión del servidor y lo ejecuta vía `operaciones.py` con `via_haku=True` y `huella_payload` SHA-256.

---

## 2. Catálogo de Endpoints REST (`/api/haku/`)

Todas las rutas heredan de `HakuApiBaseView` (`LoginRequiredMixin` + verificación de cuenta activa y permisos granulares), con excepción de `/api/haku/salud/` que solo expone banderas booleanas de disponibilidad del servidor:

| Categoría | Método y Ruta | Función |
| :--- | :--- | :--- |
| **Diálogo** | `POST /api/haku/mensaje/` | Procesa texto o transcripción y retorna respuesta o propuesta. |
| **Propuestas** | `POST /api/haku/confirmar/` | Ejecuta atómicamente la propuesta activa validada por HMAC. |
| **Propuestas** | `POST /api/haku/cancelar/` | Cancela y descarta la propuesta pendiente en sesión. |
| **Propuestas** | `POST /api/haku/propuesta/actualizar-destinatario/` | Resuelve por escrito un destinatario ambiguo antes de confirmar. |
| **Consultas** | `GET /api/haku/consultar-stock/` | Consulta directa de stock (`catalogo.ver`). |
| **Consultas** | `GET /api/haku/alertas/` | Alertas activas por almacén (`analitica.ver_alertas`). |
| **Consultas** | `GET /api/haku/faltantes-reposicion/` | Resumen de faltantes/compras hacia el mínimo (`analitica.ver_alertas`). |
| **Consultas** | `GET /api/haku/prestamos-activos/` | Préstamos abiertos o parciales (`movimientos.ver`). |
| **Voz** | `POST /api/haku/voz/transcribir/` | Recibe audio del navegador y retorna texto transcrito. |
| **Voz** | `POST /api/haku/voz/sintetizar/` | Recibe texto y retorna audio WAV (`audio/wav`) para el cliente. |
| **Formularios** | `POST /api/haku/producto/crear/` | Crea producto desde modal asistido (`catalogo.crear`). |
| **Formularios** | `POST /api/haku/producto/editar/` | Edita producto desde modal asistido (`catalogo.editar`). |
| **Formularios** | `GET /api/haku/producto/consultar-codigo-barras/` | Verifica existencia y ficha por EAN/UPC/QR (`catalogo.ver`). |
| **Formularios** | `POST /api/haku/usuario/crear/` · `POST .../editar/` | Gestión asistida de cuentas (solo Admin/Superusuario). |
| **Estado / UI** | `GET /api/haku/salud/` · `GET .../estado/` · `GET .../panel/` | Salud de precarga (pública sin datos), estado de sesión y vista web principal. |

---

## 3. Escáner Web de Códigos de Barras e Importador CSV

* **Escáner Web (`static/js/barcode_scanner_web.js`):** integrado en `inventario/templates/inventario/producto_form.html`. Utiliza la API nativa `window.BarcodeDetector` (soportada en Chrome/Edge/Android Chromium) para leer `ean_13`, `ean_8`, `upc_a`, `upc_e`, `code_128`, `code_39` y `qr_code` tanto en video en vivo (`getUserMedia`, con selector de cámara) como desde fotografías cargadas (`<input type="file" capture="environment">`), consultando en vivo `/api/haku/producto/consultar-codigo-barras/`.
* **Importador CSV (`inventario/importador_csv.py`):** servicio desacoplado por fases:
  1. **Análisis y validación en solo lectura (`analizar_y_validar`):** normaliza ortografía conocida, valida columnas y sugiere `stock_minimo` (regla de referencia 5).
  2. **Persistencia atómica e idempotente:** calcula la huella `SHA-256` del archivo CSV completo para impedir cargas duplicadas y registra productos, existencias, movimientos iniciales y auditoría dentro de transacciones seguras.
