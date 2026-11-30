# 02. Modelo de Datos e Invariantes de Dominio

El esquema relacional está compuesto por **16 modelos** distribuidos en las apps `cuentas` (3 modelos) e `inventario` (13 modelos), con historial lineal y limpio de migraciones (`cuentas` `0001`→`0010` e `inventario` `0001`→`0012`).

---

## 1. Diagrama Entidad-Relación

```mermaid
erDiagram
    ALMACEN ||--o{ UBICACION : contiene
    ALMACEN ||--o{ CATEGORIA : "almacen_principal"
    CATEGORIA ||--o{ TIPO_CATEGORIA : clasifica
    CATEGORIA ||--o{ PRODUCTO : agrupa
    UBICACION ||--o{ PRODUCTO : ubica
    PRODUCTO ||--|| EXISTENCIA : "saldo vivo (1:1)"
    ALMACEN ||--o{ EXISTENCIA : almacena
    PRODUCTO ||--o{ MOVIMIENTO : "kardex inmutable"
    MOVIMIENTO ||--o| PRESTAMO : origina
    PRESTAMO ||--o{ DEVOLUCION_PRESTAMO : "devoluciones / bajas"
    PRODUCTO ||--o{ CONTEO_FISICO : "auditoria fisica"
    USUARIO_AUDACIA }o--o{ PERMISO_AUDACIA : "permisos_personalizados"
    USUARIO_AUDACIA }o--o{ ALMACEN : "almacenes_asignados"
    USUARIO_AUDACIA ||--o{ INTENTO_FALLIDO : "bloqueo login"
    USUARIO_AUDACIA ||--o{ AUDITORIA : ejecuta
    USUARIO_AUDACIA ||--o{ ALERTA_STOCK_LEIDA : marca_leida
```

---

## 2. Catálogo de los 16 Modelos

### App `cuentas` (3 modelos)
| Modelo | Responsabilidad y campos clave |
| :--- | :--- |
| **`UsuarioAudacIA`** | Extiende `AbstractUser` eliminando obligatoriedad de email (`first_name`/`last_name` sustituidos por `nombre_completo`). Define `rol` (`SUPERUSUARIO`, `ADMINISTRADOR`, `USUARIO`), `almacen_asignado` (FK retrocompatible), `almacenes_asignados` (M2M), `acceso_todos_almacenes` (Boolean), `creado_por` (FK a sí mismo), `permisos_personalizados` (M2M), `permisos_version` y `eliminado_logicamente`. |
| **`PermisoAudacIA`** | Catálogo de 19 permisos granulares (`codigo` único, `modulo`, `nombre`, `descripcion`, `orden`) con caché en memoria por clase (`get_todos_codigos()`). |
| **`IntentoFallido`** | Registro indexado `(usuario, -fecha_intento)` con IP para aplicar bloqueo temporal de cuenta. |

### App `inventario` (13 modelos)
| Modelo | Responsabilidad y restricciones clave |
| :--- | :--- |
| **`Almacen`** | Bodega física. Restricción `UniqueConstraint` condicional sobre `nombre` cuando `eliminado=False`. |
| **`Ubicacion`** | Estante, gaveta o zona asociada a un `Almacen`. Mantiene `nombre_normalizado` y `clave_canonica` (indexada) calculada mediante `inventario/servicios_ubicacion.py` para unicidad insensible a tildes, mayúsculas, espacios y números en palabras (`"Estante uno"` ≡ `"Estante 01"` ≡ `"estante 1"`). |
| **`Categoria`** | Agrupación con `almacen_principal` (FK obligatorio) y `prefijo_codigo` (ej. `HER`, `CAB`). |
| **`TipoCategoria`** | Subclasificación opcional dependiente de una `Categoria` (`unique_together=(categoria, nombre)`). |
| **`SecuenciaCodigo`** | Secuencia persistente por `prefijo` que evita colisiones al asignar `codigo_interno` correlativo (`PRE-0001`). |
| **`Producto`** | Ficha maestra: `codigo_interno` único, `codigo_barras` opcional, `stock_inicial`, `stock_minimo`, `es_prestable` (Boolean, default `False`), `nombre_empaque`, `unidades_por_empaque`, `ubicacion` (FK), `categoria` (FK), `tipo` (FK opcional), `activo`, `archivado`. |
| **`Existencia`** | Saldo vivo del producto (`stock_disponible`, `stock_en_prestamo`). Restricción de 1 existencia única por producto + `CheckConstraint` de no negatividad (`stock_disponible >= 0`, `stock_en_prestamo >= 0`). |
| **`Movimiento`** | Libro mayor inmutable con PK `UUID`. Soporta 10 tipos (`ENTRADA`, `SALIDA`, `PRESTAMO`, `DEVOLUCION`, `BAJA_PRESTAMO`, `TRASLADO_INTERNO`, `TRASLADO_ENTRE`, `AJUSTE_CONTEO`, `MOVIMIENTO_INICIAL`, `REVERSION`), estados (`CONFIRMADO`, `REVERTIDO`), saldos anterior/posterior, `clave_idempotencia` (`unique=True`), `huella_payload` (SHA-256) y marca `via_haku`. |
| **`Prestamo`** | Registro de entregas retornables (`destinatario`, `cantidad_original`, `cantidad_pendiente_devolucion`, estado `ABIERTO` / `DEVUELTO_PARCIAL` / `CERRADO`). `CheckConstraint`: `0 <= cantidad_pendiente_devolucion <= cantidad_original`. |
| **`DevolucionPrestamo`** | Detalle individual de cada devolución parcial, total o baja por daño/pérdida vinculada al `Prestamo` y su `Movimiento`. |
| **`ConteoFisico`** | Ciclo de auditoría física en 2 pasos (`PENDIENTE`, `CONFIRMADO`, `RECHAZADO`, `motivo_rechazo`). `UniqueConstraint` condicional: máximo **1 conteo `PENDIENTE` por producto**. |
| **`Auditoria`** | Bitácora inmutable de acciones críticas con `valores_anteriores` y `valores_nuevos` en JSON, usuario, IP y `via_haku`. |
| **`AlertaStockLeida`** | Registro por `(usuario, clave)` de alertas de stock o conteos marcados como leídos en el centro de notificaciones. |

---

## 3. Reglas Invariantes de Dominio

1. **Almacén Único por Producto:** Todo producto pertenece exclusivamente al almacén definido por `producto.categoria.almacen_principal`.
   * Las entradas directas (`ENTRADA`) solo se admiten en ese almacén (bloqueado en formulario web, servicio y Haku).
   * Para mover un producto a otro almacén se requiere obligatoriamente `TRASLADO_ENTRE` trasladando la **totalidad del stock disponible**.
2. **Clasificación `es_prestable` unificada (Web + Haku):**
   * Solo los artículos con `es_prestable=True` son elegibles para `PRESTAMO`.
   * Esta invariante se aplica en tres capas: `registrar_prestamo()` (`inventario/servicios/operaciones.py`), `PrestamoForm` (`inventario/forms.py`) y el selector de préstamos en `MovimientoListaView` (`inventario/views/movimientos.py`), en completa paridad con el motor Haku.
   * Los consumibles (`es_prestable=False`) salen exclusivamente como `SALIDA` (Dotación definitiva).
3. **Integridad Estructural DN-01 (`validar_integridad_dn01_producto`):** Política *Fail-Closed* antes de cambios de estado de catálogo: rechaza productos sin categoría, sin ubicación válida, con almacén de ubicación distinto al de categoría o con estado híbrido inválido (`activo=True` y `archivado=True`).
4. **Inmutabilidad del Kardex:** Los movimientos y registros de auditoría nunca se eliminan ni sobrescriben. Toda corrección se ejecuta mediante un movimiento compensatorio `REVERSION` y marcando el original como `REVERTIDO`.
5. **Protección de Infraestructura con Stock:** Ningún almacén ni ubicación con existencias o préstamos activos puede desactivarse o eliminarse sin ejecutar previamente el traslado estructural atómico (que migra existencias, préstamos y conteos pendientes).
