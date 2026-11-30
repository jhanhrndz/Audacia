# 03. Motor Transaccional, Seguridad RBAC/PBAC y Sesiones

---

## 1. Motor Transaccional ACID y Concurrencia

Todas las operaciones que alteran existencias están encapsuladas en `inventario/servicios/operaciones.py` y `inventario/servicios/stock.py`:

* **Atomicidad estricta (`with transaction.atomic():`):** La actualización de `Existencia`, la creación del `Movimiento` (y `Prestamo`/`DevolucionPrestamo` si aplica) y el registro en `Auditoria` ocurren en una sola unidad atómica. Ante cualquier fallo de validación o excepción, se ejecuta `ROLLBACK` total.
* **Bloqueo pesimista de filas (`select_for_update()`):** Serializa escritores concurrentes que operen sobre el mismo producto o conteo físico, eliminando condiciones de carrera y sobre-entregas de stock.
* **Reintento automático ante contención (`@transaccion_con_reintento`):** Maneja bloqueos transitorios de base de datos sin perder integridad.
* **Restricciones en motor de BD:** `CheckConstraint` garantiza a nivel de esquema que `stock_disponible >= 0`, `stock_en_prestamo >= 0` y `0 <= cantidad_pendiente_devolucion <= cantidad_original`.

### Idempotencia y Tolerancia a Caídas de Wi-Fi en LAN

En entornos locales donde los clientes se conectan por Wi-Fi a la Torre servidora, el sistema protege la integridad en los 3 micro-escenarios posibles:

| Momento del corte Wi-Fi | Comportamiento en la Torre | Garantía |
| :--- | :--- | :--- |
| **Antes / durante el POST** (Cliente → Torre) | La petición no llega completa; no se inicia transacción. | Cero cambios en BD; el cliente reintenta al reconectar. |
| **Durante la ejecución** (Dentro de la Torre) | La Torre procesa localmente en RAM/disco sin depender del Wi-Fi y ejecuta `COMMIT` o `ROLLBACK`. | Nunca quedan registros a medias ni saldos descuadrados. |
| **Después del `COMMIT`** (Torre → Cliente) | El cambio ya fue persistido, pero la respuesta HTTP se pierde en el aire. | Al reintentar el usuario, `clave_idempotencia` (`UNIQUE`) detecta el movimiento original y lo retorna **sin duplicar el stock**. |

* **Doble blindaje de idempotencia:**
  1. **Web:** Los formularios generan claves únicas y el JavaScript de `base.html` deshabilita el botón de envío inmediatamente (`disabled = true`, *"Procesando..."*) para prevenir doble clic. Si no llega clave explícita, `operaciones.py` deriva una clave determinista en ventana de 10 segundos.
  2. **Haku:** Exige claves canónicas `haku-prop-<id>` acompañadas de `huella_payload` (SHA-256 de 64 hex) verificada con `hmac.compare_digest()`. Si alguien reutiliza una clave con otro payload, lanza `IdempotencyConflictError`.

---

## 2. Arquitectura de Seguridad y Blindaje HTTP

Configurado en `inventario_audacia/settings.py` y validado en `cuentas/views.py` e `inventario/views/`:

| Control | Configuración / Implementación |
| :--- | :--- |
| **Cookies seguras** | `SESSION_COOKIE_SECURE = True`, `CSRF_COOKIE_SECURE = True`, `SESSION_COOKIE_HTTPONLY = True`, `SESSION_COOKIE_SAMESITE = "Lax"`. |
| **Cabeceras HTTP** | `X_FRAME_OPTIONS = "DENY"` (anti-clickjacking), `SECURE_REFERRER_POLICY = "same-origin"`. |
| **Protección CSRF** | Activa globalmente en todas las vistas web y API; **0 usos de `@csrf_exempt`**. |
| **Anti Open Redirect** | Validación estricta de parámetros `next` / `redirect_to` mediante `url_has_allowed_host_and_scheme` en `cuentas/views.py` y `inventario/views/alertas.py`. |
| **Bloqueo por fuerza bruta** | Modelo `IntentoFallido`: 5 intentos fallidos consecutivos bloquean la cuenta durante 15 minutos (`LOGIN_MAX_ATTEMPTS`, `LOGIN_LOCKOUT_MINUTES`). |
| **Política de contraseñas** | Mínimo 7 caracteres combinando al menos una letra y un número (`validate_password`). |
| **Invariantes de cuentas** | Señales `pre_save` / `pre_delete` en `cuentas/signals.py` garantizan un único superusuario ineliminable, sincronizan `is_superuser`/`is_staff` y exigen alcance de almacén para usuarios operativos. |

---

## 3. Control de Acceso: RBAC + Permisos Granulares (PBAC)

La autorización combina tres niveles verificados siempre en servidor (`cuentas/permisos.py`):

1. **Roles cerrados:**
   * `SUPERUSUARIO`: acceso total + gestión de Administradores + cambio de `username` + módulo exclusivo de **Respaldos** (`SuperusuarioRequeridoMixin`).
   * `ADMINISTRADOR`: acceso global a inventario, **Centro de Exportaciones** (`AdministradorRequeridoMixin`), resolución de conteos físicos y gestión de usuarios operativos (solo puede eliminar cuentas `Rol.USUARIO` cuyo `creado_por_id` sea él mismo).
   * `USUARIO`: acceso condicionado por permisos granulares y alcance de almacenes.
2. **Alcance de almacenes (`tiene_acceso_almacen` / `get_almacenes_asignados` / `obtener_almacenes_accesibles`):**
   * Un `USUARIO` tiene asignados almacenes específicos (`almacenes_asignados`) **o** el flag mutuamente excluyente `acceso_todos_almacenes=True` (permite operar/consultar en todas las bodegas activas sin otorgar privilegios de administrador).
   * `filtrar_por_almacen()` aísla todos los QuerySets web, reportes y exportaciones al universo autorizado del usuario.
3. **Catálogo de 19 permisos granulares (`PermisoAudacIA`):**
   * **Catálogo (4):** `catalogo.ver`, `catalogo.crear`, `catalogo.editar`, `catalogo.eliminar`.
   * **Movimientos (9):** `movimientos.ver`, `movimientos.entrada`, `movimientos.prestamo`, `movimientos.dotacion`, `movimientos.devolucion`, `movimientos.baja`, `movimientos.traslado_interno`, `movimientos.traslado_almacen`, `movimientos.revertir`.
   * **Infraestructura (3):** `infraestructura.ver`, `infraestructura.gestionar_ubicaciones`, `infraestructura.gestionar_categorias`.
   * **Analítica (3):** `analitica.ver_alertas`, `analitica.ver_reportes`, `analitica.exportar`.
   * **5 Presets 1-clic (`PRESETS_PERMISOS`):** `OPERADOR_INTEGRAL`, `ABASTECIMIENTO`, `PANOLERO`, `GESTOR_CATALOGO`, `AUDITOR`.

---

## 4. Ciclo de Vida de Sesiones y Auditoría

* **Usuarios estándar:** expiración de **8 horas** por inactividad (`SESSION_IDLE_TIMEOUT_SECONDS = 28800`) y cierre al cerrar navegador, o **7 días** (`604800 s`) cuando el usuario marca *"Recordar este dispositivo"*.
* **Sesión continua para asistente de voz:** `cuentas.middleware.SesionAudaciaAdminMiddleware` renueva automáticamente la vigencia de la sesión del superusuario `AudaciaAdmin` mientras continúe en uso activo, evitando desconexiones del terminal/asistente de voz.
* **Revocación instantánea:** cuando un administrador cambia el rol, edita permisos o desactiva una cuenta en `UsuarioForm.save()`, se incrementa `permisos_version` y se invoca `purgar_sesiones_activas(user)` para expulsar sesiones vigentes de inmediato.
* **Auditoría inmutable:** cada creación, edición, movimiento, reversión y conteo se registra en `inventario.Auditoria` con instantáneas JSON (`valores_anteriores`, `valores_nuevos`), dirección IP y origen (`via_haku`).
