# Documentos semilla del estudio

Los "documentos semilla" son los escritos reales del estudio que el sistema usa
como referencia de **estilo y criterio**: contratos de locación, autorizaciones
de venta y de alquiler, boletos de compraventa, intimaciones, demandas de
desalojo, reglamentos de copropiedad, etc.

Es la pieza de **mayor impacto en la calidad del output**: con buenos documentos
semilla, el sistema redacta en el lenguaje y con los criterios del estudio, no
con plantillas genéricas.

---

## Regla de oro (leer antes de cargar nada)

**Los documentos reales NUNCA se suben a este repo.**

Este repositorio es un **fork público** en GitHub (no se puede convertir a
privado: GitHub bloquea cambiar la visibilidad de un fork). Un contrato, una
autorización o una demanda reales llevan nombre, DNI/CUIT, domicilio y datos de
clientes. Subirlos al repo es publicarlos en internet → viola el **secreto
profesional** y la **Ley 25.326** de datos personales.

Por eso los documentos viven **fuera del repo**, en una carpeta de **Google Drive
compartido** del estudio, y el sistema los lee vía el **conector de Google Drive**
de Claude Desktop.

---

## Cómo funciona (uso real: Claude Desktop + Cowork)

```
  Google Drive compartido del estudio          Claude Desktop + Cowork
  ┌───────────────────────────────┐            ┌──────────────────────────┐
  │ Semilla Legal - Estudio/      │            │  Conector Google Drive   │
  │  ├─ contratos/                │  ◄────────►│  (autenticado 1 vez)     │
  │  ├─ autorizaciones-venta/     │   lee on-  │                          │
  │  ├─ autorizaciones-alquiler/  │   demand   │  CLAUDE.md le dice en    │
  │  ├─ intimaciones/             │            │  qué carpeta buscar      │
  │  └─ demandas/                 │            └──────────────────────────┘
  └───────────────────────────────┘
        (datos reales, en la nube; nunca tocan el repo ni el disco local)
```

- Los documentos reales están en una carpeta de **Google Drive compartido**,
  accesible para las cuentas del equipo.
- Claude Desktop tiene el **conector de Google Drive** autenticado. Lee los
  documentos directamente de la nube, on-demand. No hay copia local ni en el repo.
- `CLAUDE.md` le indica al sistema en qué carpeta de Drive buscar. El nombre/URL
  de esa carpeta se declara en `ubicacion.local.md` (gitignoreado), así que ni el
  nombre de la carpeta viaja al repo público.
- Ventaja de confidencialidad: el conector se puede **scopear a una sola carpeta**
  (la de semilla), y los documentos nunca se descargan a ningún disco.

---

## Setup

**Una vez, a nivel estudio:**

1. Creá una carpeta en el **Google Drive compartido** del estudio, por ej.
   `Semilla Legal - Estudio`, y subí ahí los documentos (ver tabla abajo).
2. Copiá `ubicacion.local.md.template` como `ubicacion.local.md` (misma carpeta) y
   completá `DRIVE_CARPETA_SEMILLA` con el nombre o la URL de esa carpeta de Drive.

**Una vez por persona (en su Claude Desktop):**

3. Activá el conector de Google Drive: **Claude Desktop → Configuración →
   Conectores → Google Drive → conectar**, y autenticá con la cuenta que tiene
   acceso a la carpeta compartida.

Listo. Cuando el sistema necesite documentos semilla, resuelve la carpeta desde
`ubicacion.local.md` y la lee con el conector de Drive.

---

## Qué cargar en la carpeta de Drive

Organizá la carpeta con una subcarpeta por tipo. Sugerido para la inmobiliaria:

| Subcarpeta | Contenido |
|---|---|
| `contratos/` | Contratos de locación tipo del estudio (uno o dos representativos) |
| `autorizaciones-venta/` | Autorización de venta estándar |
| `autorizaciones-alquiler/` | Autorización de alquiler estándar |
| `boletos/` | Boleto de compraventa modelo |
| `intimaciones/` | Una intimación real representativa (pago, desalojo, expensas) |
| `demandas/` | Una demanda de desalojo real ya presentada |
| `reglamentos/` | Un reglamento de copropiedad de un edificio administrado |

No hace falta cargar todo de una. Con **un** documento bueno por tipo ya sube
mucho la calidad. Priorizá los que más usás.

**Formato:** que sean legibles como texto — Google Docs, PDF con texto (no
escaneado como imagen) o DOCX. Un PDF escaneado sin OCR el conector no lo lee bien.

---

## Alternativa: uso desde Claude Code CLI (opcional)

Si en algún momento generás documentos desde el **CLI** (no desde Claude Desktop),
el conector de Drive no aplica: el CLI lee del disco. En ese caso sincronizá la
carpeta de Drive a una carpeta local con la app de escritorio de Google Drive y
completá `RUTA_SEMILLA_LOCAL` en `ubicacion.local.md` con esa ruta. Es un fallback;
el uso principal es Claude Desktop + conector.

---

## Ejemplos anonimizados en el repo (opcional)

Si querés que un modelo viaje **con el repo** (por ejemplo un contrato de locación
tipo sin datos de nadie), **anonimizalo primero**:

- Nombres → `[NOMBRE LOCADOR]`, `[NOMBRE LOCATARIO]`, etc.
- DNI/CUIT → `[DNI]` / `[CUIT]`. Domicilios → `[DOMICILIO]`. Montos reales → `[MONTO]`.
- Revisá los metadatos del archivo (autor, comentarios) antes de subir.

Recién ahí puede ir versionado. Si hay **cualquier** duda de que quede un dato
real, va a la carpeta de Drive, no al repo.
