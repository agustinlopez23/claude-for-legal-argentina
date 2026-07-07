# Cómo funciona y cómo se configura — Sistema inmobiliario Córdoba

Referencia técnica del perfil inmobiliario: cómo está armado por dentro, qué valores
podés modificar (y en qué archivo), dónde van los documentos semilla y qué conviene
no tocar. Es el complemento del manual de uso: si buscás *qué pedirle al sistema*, andá
a [`MANUAL-COWORK.md`](MANUAL-COWORK.md); si buscás *cómo funciona y qué configurar*,
estás en el lugar correcto.

---

## Cómo funciona: capas

El sistema no es un programa: son **archivos de instrucciones** (`.md`) que Claude lee.
Se cargan en capas, de lo general a lo específico. La capa más específica manda sobre
la general cuando hay conflicto.

| Capa | Archivo | Qué aporta |
|---|---|---|
| 1. Perfil raíz | `argentina/CLAUDE.md` | Reglas generales, routing, reglas de citación inmodificables |
| 2. Perfil de área | `argentina/inmobiliario-CLAUDE.md` | Lógica inmobiliaria: 3 regímenes de locación, compraventa, PH, corretaje |
| 3. Capa jurisdiccional | `inmobiliario/inmobiliario-CORDOBA-CLAUDE.md` | Córdoba: CPCC Ley 8465 (desalojo arts. 750-765), sellos, Registro General |
| 4. Skills | `inmobiliario/consulta/`, `inmobiliario/intimaciones/` y `inmobiliario/escritos/` | Cómo responder una consulta (formato consultivo) y cómo redactar cada pieza (intimaciones, demandas, ejecuciones) |
| 5. Semilla | Google Drive (fuera del repo) | Estilo y criterio reales del estudio |

**Routing automático:** cuando tu consulta es de locación / desalojo / ejecución, el
perfil raíz carga solo las capas 2 y 3. Si además pedís redactar, se suma la skill (capa 4).
No tenés que nombrar los archivos: el sistema los dispara por el tema de la consulta.

**Verificación permanente:** toda norma se cita con `[VERIFICAR VIGENCIA]` y nunca se
inventa jurisprudencia. Es a propósito — el sistema marca lo que vos tenés que confirmar,
en vez de afirmar con falsa certeza. Glosario de marcadores: `argentina/marcadores-GLOSARIO.md`.

---

## Qué valores modificar y dónde

Regla general: **los datos que cambian por estudio o por persona NO se editan en los
archivos del perfil** (esos son comunes a todos). Van en tus archivos locales, que están
gitignoreados y no viajan al repo.

| Querés cambiar… | Archivo a editar | Cómo |
|---|---|---|
| Tu firma, matrícula, domicilio | `argentina/legal.local.md` → sección *Estudio* | Copiar de `legal.local.md.template` y completar |
| Rol, tipo de operación, jurisdicción inmobiliaria | `argentina/legal.local.md` → sección *Inmobiliario* | `ROL_PREDOMINANTE`, `TIPO_OPERACION_HABITUAL`, `JURISDICCION_HABITUAL` |
| Matrícula de corredor, registro | `argentina/legal.local.md` → *Inmobiliario* | `MATRICULA_CORREDOR`, `REGISTRO_INMOBILIARIO` |
| Carpeta de documentos semilla (Drive) | `argentina/semilla/ubicacion.local.md` | `DRIVE_CARPETA_SEMILLA` |
| Formato de carátula, firma, estilo de citas | `argentina/legal.local.md` → *Preferencias de formato* | `FORMATO_CARATULA`, `FORMATO_FIRMA`, `ESTILO_CITAS` |
| Preferencias sueltas (jueces, criterios) | `argentina/legal.local.md` → *Notas libres* | Campo `NOTAS` |

**Dos formas de cargar la config inmobiliaria** (elegí una):
1. **Entrevista** — "Corré la entrevista de configuración". Integra las respuestas al
   generar tu `CLAUDE.md` personalizado. Ideal la primera vez.
2. **Archivo local** — completar `legal.local.md`. El sistema lo lee cuando está disponible.
   Ideal para ajustar valores sueltos sin rehacer la entrevista.

> Mientras `ROL_PREDOMINANTE`, `TIPO_OPERACION_HABITUAL` y `JURISDICCION_HABITUAL` estén
> vacías, el sistema emite `[CONFIGURACIÓN INCOMPLETA]` en vez de asumir el rol o la
> jurisdicción. Si ponés `JURISDICCION_HABITUAL: Córdoba capital`, carga sola la capa Córdoba.

---

## Dónde van los documentos semilla

Los "documentos semilla" son tus escritos reales (contratos, autorizaciones, demandas)
que el sistema usa como referencia de estilo. **Nunca van al repo** — es un fork público
en GitHub; subir datos de clientes viola secreto profesional y la Ley 25.326.

```
  Google Drive compartido            Repo (público)
  ┌───────────────────────┐          ┌───────────────────────┐
  │ Semilla Legal -Estudio│          │ argentina/inmobiliario/ │
  │  ├─ contratos/        │  datos   │  (perfil, skills,       │
  │  ├─ demandas/         │  reales  │   modelos, manuales)    │
  │  └─ intimaciones/     │  acá ────►  código acá, sin datos  │
  └───────────────────────┘  NO      └───────────────────────┘
```

- Los archivos reales viven en **Google Drive**; Claude Desktop los lee con el conector.
- El nombre/URL de esa carpeta se declara en `semilla/ubicacion.local.md` (gitignoreado).
- Setup completo, qué subir y en qué formato: [`../semilla/README.md`](../semilla/README.md).

---

## Los archivos locales (gitignoreados)

Estos dos archivos son **tuyos**, no viajan al repo (patrón `*.local.md` en `.gitignore`).
Si no existen, el sistema pregunta o usa valores genéricos.

| Archivo | Qué guarda | Se crea copiando… |
|---|---|---|
| `argentina/legal.local.md` | Datos del estudio y preferencias por área | `argentina/legal.local.md.template` |
| `argentina/semilla/ubicacion.local.md` | Carpeta de Drive de la semilla | `semilla/ubicacion.local.md.template` |

`legal.local.md` va en el mismo directorio donde tenés tu `CLAUDE.md`.

---

## Mapa de archivos del perfil

Qué es cada cosa dentro de `argentina/inmobiliario/`:

```
inmobiliario/
  MANUAL-COWORK.md                 # Manual de uso para el equipo (empezá acá)
  COMO-FUNCIONA.md                 # Este archivo: cómo funciona y qué configurar
  inmobiliario-CORDOBA-CLAUDE.md   # Capa Córdoba: arts. verificados 750-765, 414 y ss.
  red-flags-locacion.md            # Alertas al revisar un contrato de locación
  protocolo-testing.md             # Casos de control manuales (calidad)
  consulta/                        # Skill de consulta y escenarios (formato consultivo) - puerta de entrada
  intimaciones/                    # Skill de cartas documento / intimaciones + 5 modelos
  escritos/                        # Skill de demandas y ejecuciones + 4 modelos
```

Y fuera de la carpeta: `argentina/inmobiliario-CLAUDE.md` (perfil de fondo),
`argentina/ejemplos-inmobiliario.md` (casos con quantum) y
`argentina/evals/inmobiliario-cba-*` (casos de control para verificar el sistema).

---

## Cuándo cambia la ley

El régimen de locación y el proceso están en cambio. El sistema está diseñado para eso:

- **Los artículos de Córdoba verificados** (750/751/761/765/414) viven en
  `inmobiliario-CORDOBA-CLAUDE.md`. Si el TSJ o una reforma los toca, se actualiza ahí
  y en los modelos que los citan.
- **No congelar el régimen de alquileres**: el sistema siempre marca `[VERIFICAR VIGENCIA]`
  porque el bloque civil (DNU 70/2023 y sucesivos) puede cambiar. No hardcodees una ley
  como definitiva.
- **Antecedente ya resuelto**: la Ley 10906/2023 reformó el Beneficio de Litigar sin
  Gastos (arts. 101-109), **no** el desalojo. No la cites como reforma del desalojo.
- Historial de cambios normativos del sistema: `argentina/CHANGELOG.md`.

---

## Qué conviene no tocar

- **Reglas de citación y verificación** en `argentina/CLAUDE.md`: son inmodificables por
  diseño; sostienen que el sistema no invente normas ni fallos.
- **Los artículos verificados** en `inmobiliario-CORDOBA-CLAUDE.md`: no los edites "de
  memoria". Cambialos solo contra fuente primaria (InfoLEG / texto de la Ley 8465 / TSJ).
- **La estructura de los modelos** (secciones romanas, `ESTADO DEL ESCRITO`): mantiene el
  output consistente y revisable.

Si algo de esto hay que cambiarlo, primero verificá contra fuente primaria y dejá el
motivo en `CHANGELOG.md`.

---

*Perfil de fondo: `../inmobiliario-CLAUDE.md`. Capa Córdoba: `inmobiliario-CORDOBA-CLAUDE.md`.
Uso: [`MANUAL-COWORK.md`](MANUAL-COWORK.md). Semilla: [`../semilla/README.md`](../semilla/README.md).*
