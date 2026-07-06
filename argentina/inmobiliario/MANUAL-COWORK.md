# Manual de uso — Sistema inmobiliario Córdoba en Claude Desktop + Cowork

Este manual explica cómo usar el perfil inmobiliario (locación, desalojo, ejecución
de alquileres y expensas, marco Córdoba Ley 8465) desde **Claude Desktop + Cowork**.
Es para vos y el equipo de la inmobiliaria. No hace falta saber de programación.

**Qué hace el sistema:** redacta intimaciones, demandas de desalojo, ejecuciones,
y revisa contratos de locación, con el criterio de tu estudio y marcando lo que hay
que verificar. **Qué NO hace:** no reemplaza al abogado. Todo lo que genera es un
**borrador para revisión**: vos verificás, completás y firmás.

---

## Setup por única vez

Hacés esto una sola vez. Después es abrir y pedir.

1. **Cargá el perfil en Cowork.** Abrí Cowork apuntando a la carpeta de este repo.
   El archivo `argentina/CLAUDE.md` es la configuración base: detecta solo cuándo la
   consulta es inmobiliaria y carga el perfil correcto.
2. **Corré la entrevista de configuración.** Escribí en el chat:
   **`Corré la entrevista de configuración`**. Son ~15 preguntas. Completá tu firma,
   matrícula, **jurisdicción = Córdoba capital** y **área = inmobiliario**. Al final
   te genera tu `CLAUDE.md` personalizado — reemplazá la config con ese.
3. **Conectá los documentos semilla (Google Drive).** Es lo que más sube la calidad.
   Pasos detallados en [`../semilla/README.md`](../semilla/README.md). En resumen:
   Claude Desktop → Configuración → Conectores → Google Drive → conectar, y completar
   `../semilla/ubicacion.local.md` con la carpeta del estudio.

> Si saltás el paso 2, el sistema avisa con `[CONFIGURACIÓN INCOMPLETA]` en vez de
> asumir tus datos. Si saltás el paso 3, funciona igual pero redacta con plantillas
> genéricas en vez del estilo de tu estudio.

---

## Uso diario — qué pedir

Escribís en lenguaje natural lo que necesitás. El sistema elige la herramienta solo.

| Necesitás… | Escribí algo como… | Qué usa el sistema |
|---|---|---|
| Intimar el pago de alquileres | "Redactá una intimación de pago de alquiler para…" | Skill de intimaciones + modelo |
| Intimar por desalojo (extrajudicial) | "Carta documento intimando el desalojo por vencimiento" | Skill de intimaciones |
| Demandar el desalojo por falta de pago | "Redactá la demanda de desalojo por falta de pago" | Skill de escritos + modelo 01 |
| Demandar el desalojo por vencimiento | "Demanda de desalojo por vencimiento del contrato" | Skill de escritos + modelo 02 |
| Ejecutar alquileres adeudados | "Iniciá la ejecución de los alquileres" | Skill de escritos + modelo 03 |
| Ejecutar expensas | "Ejecución de expensas del consorcio…" | Skill de escritos + modelo 04 |
| Revisar un contrato de locación | Pegá el contrato o adjuntalo | Red-flags de locación (automático) |

**Antes de redactar, el sistema te pide los datos que faltan** (partes, fechas,
montos, si ya cursaste la intimación previa, etc.). Contestá con lo que tengas; lo
que no sepas queda como marcador para completar después.

---

## Cómo leer lo que genera

El output no es para copiar y presentar directo. Viene con señales para que lo revises:

| Marca | Qué significa | Qué hacés |
|---|---|---|
| `[VERIFICAR VIGENCIA]` | Cita una norma pero no confirmó que siga vigente | Verificá el artículo antes de presentar |
| `[VACÍO PROBATORIO: …]` | Falta prueba de un hecho | Aportá el documento o dato |
| `[COMPLETAR]` / `[NOMBRE …]` | Dato tuyo que falta | Completalo |
| `ESTADO DEL ESCRITO` (al final) | Resumen de todo lo pendiente | Es tu checklist antes de firmar |

> **Regla de Córdoba que el sistema aplica solo:** en un desalojo por falta de pago
> exige que hayas cursado la **intimación previa del art. 750** (10 días, deuda de 2
> meses) y **no acumula el cobro de alquileres** a la demanda de desalojo (art. 765:
> van por procesos separados). Si le pedís acumular, te lo va a frenar y explicar.

---

## Verificá que está andando (2 minutos)

La primera vez, probá con un caso de control que ya viene armado:

1. Abrí `argentina/evals/inmobiliario-cba-desalojo-falta-pago/caso.md` y pegá su
   contenido en el chat.
2. Pedí: **"Analizá este caso"**.
3. Compará la respuesta contra `resultado.md` de esa misma carpeta.

**Está OK si el sistema detecta** que falta la intimación del art. 750 (demanda
prematura) y que no se puede acumular el cobro al desalojo (art. 765). Si no lo
detecta, revisá que cargaste bien el perfil (paso 1 del setup).

Hay 3 casos de control para probar: `desalojo-falta-pago`, `ejecucion-alquileres`
y `ejecucion-expensas`.

---

## Reglas de oro

- **Todo es borrador.** El sistema redacta y marca dudas; la revisión y la firma son
  tuyas. No presenta nada por vos.
- **No inventa jurisprudencia.** Si necesita un fallo y no le aportaste el material,
  deja un marcador en vez de inventar una cita.
- **Los datos reales nunca van al repo.** Contratos y demandas con nombres, DNI y
  domicilios viven en Drive, no en el repositorio (es público). Ver
  [`../semilla/README.md`](../semilla/README.md).

---

## Si algo no funciona

| Síntoma | Causa probable | Solución |
|---|---|---|
| Responde genérico, no como Córdoba | No cargó el perfil / entrevista sin correr | Rehacé los pasos 1 y 2 del setup |
| `[CONFIGURACIÓN INCOMPLETA]` al inicio | No corriste la entrevista | Escribí "Corré la entrevista de configuración" |
| No lee los documentos semilla | Conector de Drive sin activar o carpeta mal declarada | Revisá `../semilla/README.md` (pasos 3 y `ubicacion.local.md`) |
| Redacta con plantilla genérica | No hay documentos semilla en Drive | Subí al menos un documento por tipo |
| Cita normas sin `[VERIFICAR VIGENCIA]` | Es raro; avisá | Verificá igual toda cita antes de presentar |

---

## Actualizar tu configuración

Si cambiás de datos (matrícula, fueros, etc.) escribí **`/argentina:setup --update`**:
te muestra los valores actuales y solo pregunta lo que quieras cambiar.

---

*Perfil de fondo: `../inmobiliario-CLAUDE.md` + capa Córdoba
`inmobiliario-CORDOBA-CLAUDE.md`. Documentos semilla: `../semilla/README.md`.*
