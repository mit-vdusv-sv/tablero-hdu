# Modelo de datos v2 (pestañas nuevas `PE_*`; las pestañas existentes NO se tocan)

Se utiliza exclusivamente el nuevo libro de Hábitat. `setup()` crea solo pestañas nuevas, con formato **texto** en todas las celdas (evita fórmulas y cambios de fecha).

| Pestaña | Contenido / clave |
|---|---|
| `PE_Tramites` | Un trámite por fila. `id` estable (el original se conserva), `tematica`, `area`, `subseccion_origen`, `estado`, `estado_origen`, `responsable`, `avance` (vacío = «No reportado»), `situacion_actual`, `proxima_accion`, `proxima_responsable`, `fecha_compromiso`, `ultima_gestion_fecha`, `oculto_origen`, `revision`, auditoría y `version` (control de concurrencia) |
| `PE_Gestiones` | Historial **solo de agregado** (no se borra). `tipo`: creacion / gestion / rectificacion / reapertura. Tres fechas distintas: `fecha_gestion` (AAAA-MM-DD), `fecha_envio`, `fecha_registro_utc` (instante). `op_id` único por operación |
| `PE_Anexos` | Un registro por **archivo único** (no por cita): `sha256`, `size_bytes`, `claude_id_origen`, `estado_migracion`, `drive_file_id`, `drive_url` |
| `PE_AnexoRelaciones` | N:M archivo ↔ gestión ↔ trámite (un archivo citado dos veces no se duplica) |
| `PE_Tematicas` | Temáticas editables (crear/renombrar; al renombrar se actualizan los trámites) |
| `PE_Editores` | Accesos: rol (`consulta`/`editor`/`admin`), sal + hash SHA-256 del código. **Nunca el código** |
| `PE_Operaciones` | Idempotencia: resultado guardado por `opId` (doble clic/reintento no duplica) |
| `PE_Config` | Reservada |

## Fechas y zona horaria
- `fecha_gestion`, `fecha_envio`, `fecha_compromiso`: texto `AAAA-MM-DD` (sin hora → no hay desplazamientos de un día).
- `fecha_registro_utc`: instante ISO UTC; la interfaz lo muestra en **America/Guayaquil (UTC−5, sin horario de verano)**.

## Temáticas iniciales

La base de Hábitat comienza vacía, con la temática Otros. Los administradores pueden crear las temáticas sin importar datos de Vivienda.

## Reglas de escritura (backend)
Versión optimista (`expectedVersion` → error `conflicto` si otra persona editó) · `LockService` · `opId` idempotente · el estado **se conserva** si el formulario no lo cambia · trámite `Completado` exige «Reabrir» (con motivo, registrado) antes de nuevas gestiones · «rectificar» agrega una gestión de tipo rectificación (no edita ni borra la original) · validación de fechas reales, enlaces `http(s)`, avance 0–100, longitudes, estados y temáticas · neutralización de fórmulas (`'` si empieza por `= + - @`; se retira al leer).
