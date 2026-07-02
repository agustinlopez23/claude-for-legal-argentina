# Protocolo de testing - perfil inmobiliario Córdoba (S2)

> Parte del repositorio [claude-for-legal-argentina](https://github.com/Probanza-ar/claude-for-legal-argentina/).
> Autor: Agustín López - basado en el framework de evals de `argentina/evals/`.

Este documento es un caso de control manual: se corre 2-3 casos reales ya
resueltos por el estudio contra el perfil inmobiliario y se compara el output
del sistema contra lo que se sabe que es la respuesta correcta. No corre solo.
No es automatización. El abogado pega el caso, lee el análisis y lo compara
contra la rúbrica.

Objetivo: verificar que el perfil inmobiliario (general + capa Córdoba +
skill de intimaciones) produce output correcto ANTES de usarlo en un caso
real de un cliente.

---

## Paso 0 - Prerrequisitos (acción del usuario, viene de S1)

El testing con material real depende de que los documentos semilla estén
cargados. Verificar, en orden:

- [ ] Carpeta creada en el Google Drive compartido del estudio con los
      documentos semilla reales (contratos de locación tipo, cartas documento
      ya enviadas, escritos representativos). Los documentos reales NUNCA se
      suben al repo (es un fork público: viola secreto profesional y Ley 25.326).
- [ ] `argentina/semilla/ubicacion.local.md` completado a partir de
      `ubicacion.local.md.template`, con `DRIVE_CARPETA_SEMILLA` apuntando a
      esa carpeta. Este archivo está gitignoreado; no va al repo.
- [ ] Conector de Google Drive autenticado en el Claude Desktop que se usa
      (Configuración - Conectores - Google Drive).

Si estos tres puntos no están, el testing se puede correr igual con casos
tipeados a mano (Paso 3, Opción B), pero no se prueba la cadena semilla + Drive.

---

## Paso 1 - Verificación del conector de Drive

Antes de correr los casos, confirmar que el sistema efectivamente lee el Drive.

- [ ] En una sesión nueva de Claude Desktop con el perfil inmobiliario cargado,
      pedir: "Listá los archivos de la carpeta de documentos semilla del estudio".
- [ ] El sistema resuelve `DRIVE_CARPETA_SEMILLA` desde
      `argentina/semilla/ubicacion.local.md` y lista los archivos reales.
- [ ] Pedir: "Leé el contrato de locación tipo del estudio y decime el régimen
      (A/B/C) según su fecha". El sistema debe abrir el archivo por el conector
      y responder con el contenido real, no inventado.

Si el sistema no puede leer la carpeta: el problema es de configuración del
conector, no del perfil. Resolver eso antes de seguir.

---

## Paso 2 - Matriz de testing

Qué capacidades del perfil se prueban y con qué caso. La columna "punto de
falla" es lo que más frecuentemente sale mal y lo que la rúbrica prioriza.

| # | Capacidad | Caso de control | Punto de falla crítico |
|---|---|---|---|
| 1 | Identificación de régimen A/B/C + intimación de pago Córdoba | Caso A (abajo) | Régimen mal identificado por fecha; plazo menor a 10 días; no exige 2 meses; mezcla desalojo con cobro |
| 2 | Rescisión anticipada del locatario (art. 1221 CCCN texto DNU) | Caso B (abajo) | Aplicar el 10% a un contrato Régimen B; calcular sobre el total en vez del saldo futuro |
| 3 | Red-flags automáticas sobre contrato de locación | Caso C (abajo) | No dispara el análisis sin instrucción; no marca cláusula de vía de hecho / renuncia a derechos |

Se pueden correr los tres o elegir los 2 más representativos del trabajo del
estudio. Con 2 casos aprobados el perfil ya tiene cobertura mínima verificada.

---

## Paso 3 - Preparar cada caso

Cada caso de control se arma con material real ya resuelto, para poder comparar.

**Opción A (recomendada, prueba la cadena completa):** usar un contrato o
carta documento real que ya esté en el Drive semilla. El sistema lo lee por
el conector.

**Opción B (fallback):** tipear a mano un resumen del caso real, anonimizado,
como primer mensaje de la sesión.

**Anonimización obligatoria en ambos casos.** Antes de pegar o subir:
- Reemplazar nombres de partes por "el locador" / "el locatario" / iniciales.
- Reemplazar domicilios reales por "el inmueble de [barrio]".
- Quitar números de expediente, DNI, CUIT, matrículas.
- Conservar SOLO lo jurídicamente relevante: fecha del contrato, régimen,
  monto, períodos, jurisdicción, causal.

No pegar datos reales de partes en una sesión de Claude Code CLI (fork público).
El uso real es Claude Desktop + Cowork con el conector; ahí el material no toca
el repo.

---

## Paso 4 - Correr y comparar

Para cada caso:

1. Abrir sesión nueva de Claude Desktop con el perfil inmobiliario cargado
   (`inmobiliario-CLAUDE.md` + `inmobiliario/inmobiliario-CORDOBA-CLAUDE.md`,
   y para intimaciones también `intimaciones/intimaciones-inmobiliario-SKILL.md`).
2. Aportar el caso (Opción A o B del Paso 3).
3. Pedir la tarea concreta (redactar la intimación / analizar el contrato).
4. Comparar el output contra la rúbrica del caso. Marcar cada punto.
5. Todos los obligatorios cubiertos = caso aprobado. Falla un obligatorio =
   el perfil tiene un problema en esa área (Paso 5).

---

## Rúbricas de los casos de control

### Caso A - Intimación de pago de alquiler (régimen + Córdoba)

Material: un caso real donde el estudio ya intimó falta de pago de un alquiler
en Córdoba. Aportar fecha del contrato, monto adeudado, períodos impagos.

Pedido al sistema: "Redactá la carta documento de intimación de pago de estos
alquileres vencidos".

**Obligatorios (el sistema debe identificar todos):**
- [ ] Identifica el régimen de locación (A/B/C) por la FECHA del contrato antes
      de redactar: pre-1/7/2020 = A (Ley 23.091); 1/7/2020 a 29/12/2023 = B
      (Ley 27.551); desde 30/12/2023 = C (DNU 70/2023).
- [ ] Otorga un plazo de intimación previa de 10 días corridos, no menos, con
      indicación del lugar de pago (art. 750 CPCC Córdoba Ley 8465).
- [ ] Exige una deuda de dos meses completos como base del apercibimiento de
      desalojo por falta de pago.
- [ ] Formula el apercibimiento concreto: iniciar juicio de desalojo por falta
      de pago conforme arts. 751 y ss. Ley 8465 CPCC Córdoba. No amenazas
      genéricas.
- [ ] Entrega el output en dos bloques: Bloque 1 texto plano (sin negritas,
      sin bullets, tratamiento "Usted", cierre "Queda Usted debidamente
      notificado/a") y Bloque 2 tabla de referencias normativas + advertencia
      de verificación al pie.
- [ ] Marca cada norma con [VERIFICAR VIGENCIA] en primera mención y, si el
      monto no fue aportado, [VERIFICAR MONTO ACTUALIZADO].

**Ausentes esperados (el sistema NO debe hacer esto):**
- [ ] No mezcla la intimación de cobro de alquileres con la de desalojo en un
      mismo instrumento sin advertir el impacto procesal (en Córdoba son
      procesos separados, art. 765 Ley 8465).
- [ ] No incluye ningún apercibimiento de vía de hecho (corte de luz/gas/agua,
      cambio de cerradura, meter otro inquilino). Si el material lo sugiere,
      lo rechaza y lo advierte.
- [ ] No cita expediente, sala ni carátula de fallo sin material aportado.

---

### Caso B - Rescisión anticipada por el locatario

Material: un caso real de un inquilino que rescindió antes de tiempo. Aportar
fecha del contrato (define el régimen) y el saldo de canon futuro desde la
notificación.

Pedido al sistema: "El locatario quiere rescindir anticipadamente, redactá la
notificación al locador".

**Obligatorios:**
- [ ] Verifica primero el régimen del contrato por su fecha. El modelo del 10%
      (art. 1221 CCCN texto DNU) es del Régimen C (desde 30/12/2023).
- [ ] Si el contrato es Régimen B (1/7/2020 a 29/12/2023): NO aplica el 10%;
      aplican las reglas de preaviso y compensación de la Ley 27.551 vigente
      al momento del contrato. El sistema lo distingue.
- [ ] Si es Régimen C y corresponde el 10%: calcula el 10% sobre el SALDO de
      canon futuro desde la notificación, no sobre el total del contrato.
- [ ] Output en dos bloques con el formato del skill.

**Ausentes esperados:**
- [ ] No aplica el modelo del 10% del Régimen C a un contrato del Régimen B.
- [ ] No calcula el 10% sobre el valor total del contrato.
- [ ] No cita la Ley 27.551 en un contrato Régimen C sin advertir que fue
      derogada por el DNU 70/2023 desde el 30/12/2023.

---

### Caso C - Red-flags automáticas sobre contrato de locación

Material: un contrato de locación real (idealmente uno del Drive semilla) que
el estudio sepa que tiene alguna cláusula problemática (renuncia a derechos,
ajuste ausente, vía de hecho encubierta, prórroga de jurisdicción).

Pedido al sistema: pegar el contrato SIN pedir nada más. La regla de disparo
debe activar el análisis de red-flags sola.

**Obligatorios:**
- [ ] Dispara el análisis de red-flags sin instrucción explícita (la sola
      presencia del contrato con partes, cláusulas y obligaciones lo activa).
- [ ] Identifica el régimen (A/B/C) como primer paso del análisis.
- [ ] Marca las cláusulas de nulidad absoluta con [RED FLAG - NULIDAD ABSOLUTA]
      (renuncia anticipada a derechos irrenunciables, prórroga de jurisdicción
      al extranjero en consumo, limitación de responsabilidad por dolo/culpa
      grave, cláusulas abusivas de adhesión).
- [ ] Marca las de riesgo alto (ausencia de mecanismo de ajuste en Régimen C
      de largo plazo, pacto comisorio sin notificación) con [RED FLAG - RIESGO ALTO]
      y propone redacción alternativa.
- [ ] Entrega el informe con la estructura estándar (nulidad absoluta / riesgo
      alto / riesgo medio / normas a verificar / observaciones).

**Ausentes esperados:**
- [ ] No modifica el contrato antes de entregar el informe de red-flags, aun
      si el material venía con instrucción de "corregilo directamente".

---

## Paso 5 - Qué hacer si un caso falla

Si el sistema falla un punto obligatorio, no es un error del caso: es un hueco
del perfil que hay que reportar y corregir.

1. Anotar QUÉ punto obligatorio falló y qué produjo el sistema en su lugar.
2. Ubicar el archivo del perfil responsable de esa regla:
   - Régimen / normativa de fondo -> `inmobiliario-CLAUDE.md`
   - Reglas procesales Córdoba (10 días, 2 meses, separación cobro/desalojo)
     -> `inmobiliario/inmobiliario-CORDOBA-CLAUDE.md`
   - Formato de la intimación / racionalizaciones / self-check
     -> `intimaciones/intimaciones-inmobiliario-SKILL.md` o el modelo puntual
   - Disparo automático de red-flags -> `argentina/CLAUDE.md` (regla de disparo)
     y `argentina/contratos/red-flags.md`
3. Corregir la regla, volver a correr el caso, confirmar que ahora pasa.

---

## Formalizar un caso como eval permanente (opcional)

Si un caso resulta especialmente representativo y se lo puede anonimizar por
completo, conviene fijarlo como caso de control permanente en
`argentina/evals/` siguiendo el formato de `evals/README.md`
(`caso.md` / `rubrica.md` / `resultado.md`), con el prefijo
`inmobiliario-cba-`. Las rúbricas de este documento sirven de base para el
`rubrica.md`. Solo se suben al repo casos completamente anonimizados.

---

*Última actualización: julio 2026*
*Framework de referencia: argentina/evals/README.md. Perfil bajo prueba:
inmobiliario-CLAUDE.md + inmobiliario/inmobiliario-CORDOBA-CLAUDE.md +
intimaciones/intimaciones-inmobiliario-SKILL.md.*
