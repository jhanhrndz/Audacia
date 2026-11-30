# 05. Despliegue en la Torre, Configuración `.env` y Comandos CLI

---

## 1. Requisitos del Servidor (La Torre)

* **Sistema operativo:** Windows 10 / 11 de 64 bits con PowerShell 5.1+.
* **Python:** **Python 3.12 (64-bit)** disponible en `PATH` (validado automáticamente por `scripts/iniciar_hacu_inventario.ps1`).
* **Dependencias:** `sistema_inventario/requirements-django.txt` (Django 4.2, Uvicorn, Cryptography, OpenPyXL, Psycopg2, NumPy) y `sistema_inventario/requirements-haku-voz.txt` (`faster-whisper`, `av`, `piper-tts`).
* **Red recomendada:** Torre conectada por **cable Ethernet (RJ45)** al router con **IP estática o reserva DHCP**, y puerto TCP `8000` habilitado en Firewall.

---

## 2. Puesta en Marcha y Certificados TLS

### Arranque automatizado (1 clic)
Ejecuta desde la raíz del repositorio:
```cmd
iniciar_hacu_inventario.cmd
```
*(Opcional: fija la IP mediante parámetro `iniciar_hacu_inventario.cmd -IpFija 172.16.130.73` o en `sistema_inventario/.env`.)*

El lanzador ejecuta 7 pasos automáticos:
1. Verifica o crea `.venv` con Python 3.12 (64-bit).
2. Instala las dependencias faltantes.
3. Crea `sistema_inventario/.env` con clave secreta aleatoria si no existe.
4. Aplica migraciones (`manage.py migrate`).
5. Genera/valida certificados TLS (`sistema_inventario/certs/localhost.pem` y `localhost-key.pem`) con SAN para `localhost`, `127.0.0.1` y la IP LAN de la Torre (usando `mkcert` si está instalado, o RSA 2048-bit SHA-256 mediante `scripts/plataforma/generar_certificados_python.py`).
6. Inicia **El Cerebro** en `http://127.0.0.1:8080`.
7. Levanta **Uvicorn ASGI HTTPS** en `https://0.0.0.0:8000`, espera la salud de precarga (`/api/haku/salud/`) y abre el navegador.

### Configuración única en el primer despliegue
```powershell
# 1. Crear el superusuario único
.\.venv\Scripts\python.exe sistema_inventario\manage.py createsuperuser

# 2. Habilitar puerto 8000 en el Firewall de Windows (PowerShell como Administrador)
netsh advfirewall firewall add rule name="Hacu Inventario HTTPS" dir=in action=allow protocol=TCP localport=8000
```

---

## 3. Referencia de Variables de Entorno (`sistema_inventario/.env`)

> Nunca versionar el archivo `.env`, `db.sqlite3` ni los certificados privados en Git.

| Variable | Valor por Defecto / Ejemplo | Descripción |
| :--- | :--- | :--- |
| `SERVER_IP` | *(vacío = autodetección)* | IP fija LAN de la Torre (se inyecta en `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS` y SAN del certificado TLS). |
| `SERVER_PORT` | `8000` | Puerto HTTPS donde escucha Uvicorn. |
| `DJANGO_SECRET_KEY` | Generada con `generar_secret_key.py` | Clave criptográfica para sesiones, CSRF y firmas HMAC. |
| `DJANGO_DEBUG` | `False` en producción | Desactivar en operación real para no exponer trazas internas. |
| `DJANGO_ALLOWED_HOSTS` | `localhost,127.0.0.1,0.0.0.0` | Hosts permitidos adicionales (complementados por `SERVER_IP` y hostname). |
| `USE_SQLITE` / `DB_ENGINE` | `True` / `sqlite` o `postgresql` | Motor de base de datos. Para alta concurrencia multiequipo en LAN se recomienda **PostgreSQL**. |
| `DB_NAME` / `DB_USER` / `DB_PASSWORD` / `DB_HOST` / `DB_PORT` | `inventario_audacia` / `5432` | Parámetros de conexión PostgreSQL cuando `USE_SQLITE=False`. |
| `CACHE_BACKEND` | `locmem` o `database` | Caché en RAM (mono-proceso) o compartida en PostgreSQL. |
| `SESSION_COOKIE_AGE_DAYS` | `7` | Vigencia en días cuando el usuario marca *"Recordar este dispositivo"*. |
| `LOGIN_MAX_ATTEMPTS` / `LOGIN_LOCKOUT_MINUTES` | `5` / `15` | Umbral y duración del bloqueo temporal ante intentos fallidos. |
| `HAKU_AGENTE_HABILITADO` | `1` | Activa el agente planificador conectado al Cerebro Central. |
| `HAKU_STT_MODEL` / `HAKU_STT_DEVICE` / `HAKU_STT_COMPUTE` | `small` / `cuda` / `float16` | Configuración del modelo local `faster-whisper`. |
| `HAKU_CONTEXT_TIMEOUT` / `HAKU_PROPOSAL_TIMEOUT` | `7200` / `1800` | Vigencia en segundos del contexto conversacional (2 h) y propuestas activas (30 min). |
| `TIME_ZONE` | `America/Bogota` | Zona horaria local para Kardex, reportes y exportaciones. |

---

## 4. Comandos Administrativos de Mantenimiento (`manage.py`)

Todos los comandos se ejecutan desde la raíz del proyecto usando `.\.venv\Scripts\python.exe sistema_inventario\manage.py <comando>`:

| Comando | Uso y Comportamiento |
| :--- | :--- |
| **`createsuperuser`** | Crea el único superusuario inicial del sistema. |
| **`recuperar_superusuario`** | Reactiva y restablece de forma segura e interactiva la contraseña del superusuario existente si se perdió el acceso (no imprime contraseñas en pantalla). |
| **`backup_inventario`** | Genera una copia de seguridad comprimida (`.sqlite3.gz` en SQLite o `.sql.gz` en PostgreSQL) junto con su suma de verificación **SHA-256** sin bloquear el servidor. |
| **`restaurar_inventario <ruta>`** | Restaura una copia de seguridad previa **verificación obligatoria del checksum SHA-256** (soporta SQLite y PostgreSQL mediante `inventario/servicios/respaldo/`). |
| **`verificar_integridad_inventario`** | Auditoría de solo lectura que verifica ausencia de stocks negativos, coherencia de préstamos y consistencia de almacenes/categorías. |
| **`poblar_datos_prueba`** | Inserta un conjunto idempotente de almacenes, usuarios de los 3 roles, categorías, productos, movimientos y préstamos (exclusivo para entornos de pruebas o capacitación). |

---

## 5. Notas de Operación y Diagnóstico Rápido

* **Verificación de salud del servidor y voz:** consultar `GET https://<IP_FIJA>:8000/api/haku/salud/` — retorna JSON con el estado booleano de `servidor_web`, `indice_listo`, `vad_listo`, `stt_listo`, `tts_listo` y `listo_para_voz`.
* **Migración de SQLite a PostgreSQL:** configurar `USE_SQLITE=False`, `DB_ENGINE=postgresql` y credenciales en `.env`, ejecutar `manage.py migrate` y verificar con `manage.py verificar_integridad_inventario`.
