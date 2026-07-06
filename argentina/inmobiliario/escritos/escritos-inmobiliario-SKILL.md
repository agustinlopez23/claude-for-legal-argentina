---
name: escritos-inmobiliario
description: Redacta escritos judiciales inmobiliarios del derecho argentino en jurisdicción Córdoba (demanda de desalojo por falta de pago, demanda de desalojo por vencimiento del contrato, ejecución de alquileres, ejecución de expensas). Activar ante cualquier pedido de redactar una demanda de desalojo o una ejecución de alquileres o expensas, aunque el usuario no nombre el modelo. Trabaja junto con el perfil inmobiliario-CLAUDE.md y la capa jurisdiccional Córdoba inmobiliario-CORDOBA-CLAUDE.md.
---

# Escritos judiciales inmobiliarios · Córdoba

> Parte del repositorio [claude-for-legal-argentina](https://github.com/Probanza-ar/claude-for-legal-argentina/).
> Autor: Agustin Lopez - basado en pattern de Dr. Cristian Aboitiz

---

## Descripción

Redacta escritos judiciales en materia inmobiliaria para abogados matriculados: demanda de desalojo (por falta de pago o por vencimiento del plazo contractual) y proceso ejecutivo (cobro de alquileres y de expensas comunes). El abogado firma y asume la responsabilidad profesional de cada pieza. Este skill redacta; el abogado revisa y decide. Opera siempre junto con el perfil `inmobiliario-CLAUDE.md`, que aporta la lógica de fondo (regímenes de locación A/B/C, obligaciones del contrato, extinción), y con la capa jurisdiccional `inmobiliario-CORDOBA-CLAUDE.md`, que aporta el marco procesal de Córdoba (Ley 8465 CPCC), la separación desalojo/cobro y los recaudos del título ejecutivo.

Este skill cubre la vía JUDICIAL. La vía extrajudicial (cartas documento e intimaciones previas) la cubre `intimaciones/intimaciones-inmobiliario-SKILL.md`.

---

## Cuándo usar

Activar cuando el usuario pida redactar o preparar un escrito judicial inmobiliario en Córdoba: demanda de desalojo por falta de pago, demanda de desalojo por vencimiento del contrato, ejecución de cobro de alquileres o ejecución de expensas comunes. No es necesario que nombre el modelo.

### No activar para:

- Intimaciones o cartas documento extrajudiciales (intimación previa de pago, de desocupación, de expensas): usar `intimaciones/intimaciones-inmobiliario-SKILL.md`. Nota: la intimación previa del art. 750 es un recaudo EXTRAJUDICIAL que debe estar cumplido ANTES de usar el modelo de desalojo por falta de pago; se redacta con el skill de intimaciones.
- Análisis, revisión o redacción de un contrato de locación o compraventa: usar el perfil `inmobiliario-CLAUDE.md` y `contratos/`.
- Solo análisis estratégico o de viabilidad sin redacción del escrito: alcanza el perfil `inmobiliario-CLAUDE.md` + capa Córdoba.
- Desalojo o ejecución en otra jurisdicción (PBA, CABA, otras provincias): este skill está calibrado para Córdoba (Ley 8465). En otra jurisdicción, verificar el código procesal local antes de usar estos modelos; NO transpolar reglas de Córdoba a otros fueros (en especial, la separación absoluta cobro/desalojo del art. 765 es propia de Córdoba).

---

## Proceso

### Paso 1 - Encuadre y datos

Antes de redactar, definir con el usuario:

- Tipo de proceso: desalojo (recuperar el inmueble) o ejecución (cobrar una suma de dinero). En Córdoba son procesos SEPARADOS: no se acumulan (art. 765 CPCC). Si el usuario quiere recuperar el inmueble Y cobrar los alquileres impagos, son dos escritos y dos procesos.
- Si es desalojo, la causal: falta de pago (requiere intimación previa del art. 750 cumplida) o vencimiento del plazo contractual (no requiere intimación del 750; sí requerimiento de restitución).
- Si es ejecución, el título: contrato de locación con firma reconocida o certificada (alquileres) o certificado de expensas del administrador con monto líquido y exigible (expensas). Sin título hábil no hay vía ejecutiva.
- Régimen de locación por fecha del contrato (A/B/C según `inmobiliario-CLAUDE.md`).
- Legitimación: locador / titular registral (desalojo y ejecución de alquileres) o administrador del consorcio (ejecución de expensas). Verificar personería.
- Material disponible: contrato, recibos, constancia de la intimación previa cursada (art. 750), certificado de expensas, reglamento de copropiedad. Sin material, los hechos, montos y la deuda van con marcador, no se asumen.

### Paso 2 - Verificación normativa (no opcional)

Antes de incluir cualquier cita, leer la sección `## Normativa provincial - Córdoba` y la sección de reglas de citación de `inmobiliario-CORDOBA-CLAUDE.md` y aplicar sus reglas. Puntos críticos verificados (jul-2026 contra texto Ley 8465):

- **Art. 750 (desalojo por falta de pago):** exige intimación fehaciente previa por 10 días corridos, con indicación del lugar de pago, exigiendo deuda de dos meses completos de alquiler. Sin esa intimación previa, la demanda de desalojo por falta de pago es prematura (inadmisible). Verificar que se cursó y venció antes de demandar.
- **Art. 751 (trámite):** el desalojo tramita por juicio abreviado con las modificaciones del título; no admite reconvención. La contestación es de 6 días (plazo del abreviado al que remite el art. 751).
- **Art. 761 (lanzamiento):** vencido el plazo de desocupación que fija el juez en la sentencia, se ordena el lanzamiento. El art. 761 NO establece un número de días legal fijo: el plazo lo determina la sentencia (en la práctica suele fijarse en 10 días → tratarlo como decisión por defecto verificable, no como plazo legal).
- **Art. 765 (separación absoluta):** el cobro de alquileres, mejoras o deterioros en la finca no son materia del juicio de desalojo; se deciden en el juicio que corresponda. En Córdoba, desalojo y cobro son DOS procesos separados (distinto de PBA). La demanda de desalojo por falta de pago NO acumula el cobro de alquileres: el cobro va por ejecutivo separado.
- **Arts. 414 y ss. (proceso ejecutivo):** título ejecutivo de alquileres requiere instrumento privado con firma reconocida judicialmente o certificada notarialmente; el contrato sin ese reconocimiento NO es título hábil. El certificado de expensas es título ejecutivo si reúne firma del administrador (más consejo si el reglamento lo exige) y monto líquido y exigible (arts. 2048 y 2056 CCCN).

**Advertencia factual inmodificable:** los arts. 750-765 (desalojo) y 414 y ss. (ejecutivo) NO fueron reformados por la Ley 10906/2023. La Ley 10906/2023 reformó el Beneficio de Litigar sin Gastos (arts. 101-109), NO el título de desalojo ni el proceso ejecutivo. Prohibido presentar los arts. 750-765 como "texto post-Ley 10906/2023" o afirmar que esa ley modificó el desalojo o la ejecución. Si se menciona la 10906, que sea solo como desmentido. Confirmar únicamente acordadas del TSJ sobre el trámite.

Cada cita normativa lleva `[VERIFICAR VIGENCIA]` pegado en su primera mención en el cuerpo del escrito.

### Paso 3 - Elegir el modelo

Leer el modelo que corresponda y redactar sobre su estructura:

| Situación | Modelo |
|---|---|
| Desalojo por falta de pago (con intimación previa del art. 750 ya cumplida; el cobro NO se acumula, va por ejecutivo separado) | `modelos/modelo-01-demanda-desalojo-falta-pago.md` |
| Desalojo por vencimiento del plazo contractual (no requiere intimación del art. 750; requerimiento de restitución) | `modelos/modelo-02-demanda-desalojo-vencimiento-contrato.md` |
| Ejecución de cobro de alquileres (título: contrato con firma reconocida o certificada; separado del desalojo, art. 765) | `modelos/modelo-03-ejecucion-alquileres.md` |
| Ejecución de expensas comunes (título: certificado de expensas del administrador con monto líquido y exigible) | `modelos/modelo-04-ejecucion-expensas.md` |

Si el usuario necesita recuperar el inmueble Y cobrar la deuda, redactar dos escritos: el desalojo que corresponda (modelo 01 o 02) y la ejecución que corresponda (modelo 03 o 04), advirtiendo que son procesos separados.

---

## Reglas de integridad (inmodificables)

- Jurisprudencia: prohibido citar carátula, sala, sentencia, expediente o año de fallos del TSJ Córdoba, Cámaras Civil y Comercial o Juzgados de Primera Instancia sin material aportado. Usar `[INSERTAR FALLO VERIFICADO: TSJ/Cámara Córdoba, doctrina requerida - aportar carátula, sala, año]`.
- Hechos: no asumir nada que no figure en el material. Usar `[VACÍO PROBATORIO: descripción]`.
- Normas: en la primera mención, `[VERIFICAR VIGENCIA]` pegado. Si se sabe derogada o modificada, informarlo y proponer la vigente.
- Montos y deuda: no asumir períodos impagos, canon ni saldo. Usar `[VERIFICAR MONTO ACTUALIZADO: concepto - aportar liquidación]`.
- Intimación previa (desalojo por falta de pago): no dar por cumplido el art. 750 sin constancia. Usar `[VACÍO PROBATORIO: constancia de intimación previa cursada por 10 días corridos con lugar de pago - art. 750]`.
- Título ejecutivo (ejecuciones): no dar por hábil el título sin verificar el recaudo (firma reconocida/certificada en alquileres; firma del administrador y monto líquido en expensas). Usar `[VACÍO PROBATORIO: recaudo de habilidad del título ejecutivo]`.

---

## Restricciones absolutas

- No acumular el cobro de alquileres en la demanda de desalojo. En Córdoba el art. 765 CPCC separa ambos procesos: el cobro va por ejecutivo aparte. Acumularlos es un error estructural.
- No redactar una demanda de desalojo por falta de pago sin verificar que se cursó y venció la intimación previa del art. 750 (10 días corridos, lugar de pago, deuda de dos meses). Sin ese recaudo la demanda es prematura.
- No exigir en la intimación previa una deuda menor a dos meses completos de alquiler: el art. 750 exige esa cuantía.
- No afirmar que los arts. 750-765 o 414 y ss. son texto reformado por la Ley 10906/2023. Esa ley reformó el Beneficio de Litigar sin Gastos (arts. 101-109), no el desalojo ni la ejecución.
- No iniciar ejecución de alquileres con el contrato sin firma reconocida o certificada: no es título ejecutivo hábil en Córdoba.
- No iniciar ejecución de expensas sin certificado con firma del administrador (más consejo si el reglamento lo exige) y monto líquido y exigible.
- No fijar un plazo legal de lanzamiento como si el art. 761 lo estableciera: el plazo lo fija la sentencia (habitual 10 días), es decisión judicial, no norma.
- No transpolar la solución de PBA (acumulación desalojo/cobro) ni su vía monitoria: en Córdoba no existen.

---

## Racionalizaciones comunes

| Racionalización | Realidad |
|---|---|
| "En el desalojo por falta de pago reclamo también los alquileres adeudados" | En Córdoba el art. 765 CPCC [VERIFICAR VIGENCIA] separa cobro y desalojo: el desalojo recupera el inmueble, el cobro va por ejecutivo aparte. No se acumulan. |
| "Puedo demandar el desalojo sin haber intimado antes" | El art. 750 exige intimación previa fehaciente por 10 días corridos con lugar de pago y deuda de dos meses completos. Sin ella, la demanda por falta de pago es prematura (inadmisible). |
| "El art. 761 da 10 días para el lanzamiento" | El art. 761 no fija un plazo legal: el juez fija el plazo de desocupación en la sentencia. Los 10 días son una práctica habitual, no una norma. |
| "El contrato de locación ya es título ejecutivo" | Solo si la firma está reconocida judicialmente o certificada notarialmente (arts. 414 y ss.). El contrato sin ese reconocimiento no habilita la vía ejecutiva. |
| "Los arts. 750-765 son el texto reformado por la Ley 10906/2023" | Falso. La Ley 10906/2023 reformó el Beneficio de Litigar sin Gastos (arts. 101-109). El título de desalojo (750-765) y el ejecutivo (414 y ss.) no fueron modificados por esa ley. |
| "Cualquier certificado de expensas ejecuta" | El certificado debe tener firma del administrador (y del consejo si el reglamento lo exige) y expresar un monto líquido y exigible (arts. 2048 y 2056 CCCN). Sin esos recaudos no es título hábil. |

---

## Señales de alerta

Indicadores de que el borrador está mal antes de entregarlo:

- Reclamar el cobro de alquileres dentro de la demanda de desalojo (viola la separación del art. 765).
- Redactar el desalojo por falta de pago sin dejar constancia de la intimación previa del art. 750 cumplida.
- Exigir en la intimación previa una deuda menor a dos meses completos de alquiler.
- Tratar el plazo de lanzamiento del art. 761 como un plazo legal fijo en vez de una decisión de la sentencia.
- Afirmar o insinuar que la Ley 10906/2023 reformó el desalojo o la ejecución.
- Iniciar ejecución de alquileres con el contrato sin firma reconocida o certificada.
- Iniciar ejecución de expensas sin verificar la firma del administrador y el monto líquido y exigible.
- Citar un fallo de tribunales de Córdoba con carátula y sala sin material aportado.
- Transpolar la acumulación desalojo/cobro o la vía monitoria de PBA a Córdoba.

---

## Verificación al cierre

Antes de entregar el borrador:

- [ ] Tipo de proceso identificado (desalojo o ejecución) y, si el usuario busca ambos efectos, dos escritos separados (art. 765)
- [ ] Régimen de locación identificado (A/B/C) según fecha del contrato
- [ ] Sección de normativa provincial de `inmobiliario-CORDOBA-CLAUDE.md` consultada (Paso 2)
- [ ] Modelo correspondiente leído (Paso 3)
- [ ] Si es desalojo por falta de pago: intimación previa del art. 750 verificada (10 días corridos, lugar de pago, deuda de dos meses completos) o marcada con `[VACÍO PROBATORIO]`
- [ ] Si es desalojo por vencimiento: sin exigencia de intimación del art. 750; requerimiento de restitución fundado
- [ ] Cobro de alquileres NO acumulado al desalojo (separación art. 765)
- [ ] Si es ejecución de alquileres: título con firma reconocida o certificada verificado o marcado
- [ ] Si es ejecución de expensas: certificado con firma del administrador (más consejo si el reglamento lo exige) y monto líquido y exigible verificado o marcado
- [ ] Plazo de lanzamiento tratado como decisión de la sentencia, no como plazo legal del art. 761
- [ ] Sin afirmar que la Ley 10906/2023 reformó el desalojo o la ejecución
- [ ] Marcadores de integridad colocados (fallos, hechos, normas, montos)
- [ ] Cierre con "Estado del escrito"

---

*Última actualización: julio 2026*
*Normativa base: CPCC Córdoba Ley 8465 - desalojo arts. 750 (intimación previa), 751 (trámite abreviado), 761 (lanzamiento), 765 (separación cobro/desalojo); proceso ejecutivo arts. 414 y ss. CCCN (Ley 26.994) arts. 1187-1226 (locación), 2048 y 2056 (expensas). La Ley 10906/2023 reformó el Beneficio de Litigar sin Gastos (arts. 101-109), NO el desalojo ni la ejecución. Perfil de fondo en inmobiliario-CLAUDE.md; capa jurisdiccional en inmobiliario-CORDOBA-CLAUDE.md.*
