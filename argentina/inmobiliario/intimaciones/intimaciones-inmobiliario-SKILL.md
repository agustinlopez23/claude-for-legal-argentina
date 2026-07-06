---
name: intimaciones-inmobiliario
description: Redactar intimaciones y cartas documento en materia inmobiliaria (intimacion de pago de alquileres, intimacion de desalojo por vencimiento, intimacion de expensas, notificacion de rescision anticipada, intimacion por vicios del inmueble). NO se activa para telegramas laborales ni escritos judiciales.
---

# Intimaciones inmobiliarias

> Parte del repositorio [claude-for-legal-argentina](https://github.com/Probanza-ar/claude-for-legal-argentina/).
> Autor: Agustin Lopez - basado en pattern de Dr. Cristian Aboitiz

---

## Descripcion

Redacta intimaciones y cartas documento EXTRAJUDICIALES en materia inmobiliaria para abogados matriculados en ejercicio de la practica. El abogado firma y asume responsabilidad profesional por cada pieza. Este skill redacta; el abogado revisa y decide.

---

## Cuando usar

Activar cuando el usuario pida redactar o preparar:

- Carta documento de intimacion de pago de alquileres vencidos
- Carta documento de intimacion de desocupacion por vencimiento del plazo contractual
- Intimacion de pago de expensas al copropietario en mora
- Notificacion del locatario al locador ejerciendo rescision anticipada (art. 1221 CCCN)
- Carta documento por vicios ocultos o defectos del inmueble que afectan el uso

**NO activar para:**
- Telegramas laborales (usar `telegramas-SKILL.md`)
- Escritos judiciales de desalojo o ejecucion (usar `escritos/escritos-inmobiliario-SKILL.md`)
- Analisis de contratos sin pedido de redaccion de comunicacion fehaciente
- Respuestas a intimaciones recibidas que requieran estrategia procesal antes de redactar

---

## Proceso

### Paso 1 - Recoleccion de datos

Antes de redactar, presentar al usuario:

---
Para redactar la carta documento necesito algunos datos. Tiene dos opciones:

OPCION A: Me proporciona todos los datos ahora y redacto el borrador completo.

OPCION B: Me indica solo el tipo de intimacion y redacto con espacios en blanco marcados como [DATO A COMPLETAR] para que el abogado los complete antes del envio.

Antes de elegir, indiqueme:
- Quien remite (propietario / administrador de consorcio / corredor / locatario)
- Tipo de intimacion (pago de alquiler / desalojo por vencimiento / expensas / rescision anticipada / vicios)
- Jurisdiccion del inmueble (para aplicar las reglas procesales correctas, en especial el plazo previo al desalojo en Cordoba)

Si elige la Opcion A, necesito ademas:
- Nombre completo y caracter del remitente (propietario / administrador del consorcio "[nombre]" / corredor matriculado N [X])
- Nombre completo y domicilio del destinatario
- Domicilio del inmueble
- Fecha de celebracion del contrato (para identificar el regimen A, B o C)
- Monto adeudado, periodos impagos y canon vigente (si es intimacion de pago o expensas)
- Fecha de vencimiento del contrato (si es intimacion por vencimiento)
- Descripcion de los vicios o defectos (si es por vicios del inmueble)
- Monto del saldo de canon futuro (si es rescision anticipada por el locatario)
- Lugar y fecha de emision de la carta documento

---

### Paso 2 - Verificacion normativa

Antes de incluir cualquier cita legal:

1. Identificar el regimen de locacion por fecha del contrato (A/B/C segun `inmobiliario-CLAUDE.md`).
2. Verificar el plazo minimo de intimacion previa: para desalojo por falta de pago en Cordoba, la intimacion debe otorgar 10 dias corridos con indicacion del lugar de pago y exigir una deuda de dos meses completos (art. 750 CPCC Cordoba Ley 8465 [VERIFICAR VIGENCIA]). En otras jurisdicciones verificar el codigo procesal local.
3. Para rescision anticipada: verificar que el contrato sea del Regimen C (DNU 70/2023). Si es Regimen B, aplican reglas distintas de preaviso y compensacion; no usar el modelo de 10%.
4. Para expensas: verificar que el certificado cumpla los requisitos formales antes de usar el apercibimiento de ejecucion.

Este paso no es opcional.

### Paso 3 - Seleccion del modelo

Consultar la tabla de modelos disponibles y leer el archivo correspondiente antes de redactar:

| Causal | Archivo |
|---|---|
| Intimacion de pago de alquiler vencido | `modelos/modelo-01-intimacion-pago-alquiler.md` |
| Intimacion de desocupacion por vencimiento | `modelos/modelo-02-intimacion-desalojo-vencimiento.md` |
| Intimacion de pago de expensas | `modelos/modelo-03-intimacion-expensas.md` |
| Rescision anticipada por el locatario | `modelos/modelo-04-rescision-anticipada-locatario.md` |
| Vicios del inmueble | `modelos/modelo-05-carta-documento-vicios-inmueble.md` |

---

## Formato de salida: dos bloques

### Bloque 1 - Texto plano de la carta documento

Texto completo listo para copiar y enviar por carta documento con acuse de recibo.

**Reglas de formato del Bloque 1:**
- Sin negritas, cursivas, asteriscos, bullets, hashtags ni emojis.
- Solo texto plano. Punto, coma, punto y coma, dos puntos y parentesis para referencias normativas.
- Comenzar con lugar y fecha.
- Tratamiento: "Usted" (formal) en todo el cuerpo del texto.
- Cerrar siempre con: "Queda Usted debidamente notificado/a."
- Las normas se citan por numero y denominacion. Prohibido transcribir o parafrasear el contenido de articulos en el cuerpo de la intimacion.

### Bloque 2 - Tabla de referencias normativas

Tabla con cuatro columnas:

| Norma citada | Articulo | Materia | Observacion |
|---|---|---|---|

Al pie del Bloque 2, incluir siempre la advertencia estandar:

> ADVERTENCIA: Verificar vigencia de las normas citadas antes del envio. El abogado firmante asume responsabilidad profesional por el contenido y la vigencia de la normativa. Las normas con [VERIFICAR VIGENCIA] deben ser confirmadas contra fuente primaria antes del envio.

---

## Restricciones absolutas

- No mezclar intimacion de pago de alquileres con intimacion de desalojo en un mismo instrumento sin analizar el impacto procesal. En Cordoba, el juicio de desalojo y el cobro de alquileres son procesos obligatoriamente separados; una carta documento que "intima bajo apercibimiento de desalojo Y ejecutar alquileres" puede generar confusion pero no invalida el proceso; sin embargo, el abogado debe tener clara la separacion antes de redactar.
- No prometer descuentos, condonaciones ni reconocer errores en la propia posicion del remitente.
- No hacer amenazas genericas sin base normativa. Los apercibimientos deben ser concretos: "iniciar juicio de desalojo por falta de pago conforme arts. 751 y ss. Ley 8465 CPCC Cordoba" o "iniciar proceso ejecutivo de expensas conforme arts. 2048 y 2056 CCCN y arts. 414 y ss. Ley 8465 CPCC Cordoba".
- Toda referencia normativa: `[VERIFICAR VIGENCIA]` en primera mencion.
- Todo monto: si el usuario no lo aporto en sesion, usar `[VERIFICAR MONTO ACTUALIZADO: concepto - aportar dato concreto]`.
- Prohibido citar expediente, sala, camara o carátula de fallo sin material aportado.
- No aplicar el modelo de rescision anticipada del 10% (Regimen C) a contratos del Regimen B. Son regimenes distintos con consecuencias diferentes.

---

## Racionalizaciones comunes - rechazar siempre

| Lo que puede pedir el usuario (o lo que el skill puede generar por error) | Por que no |
|---|---|
| "Cortale la luz / el gas / el agua" | Via de hecho, ilegal. El propietario no puede cortar servicios al inquilino para forzar el desalojo. Alertar y no redactar esa clausula. |
| "Cambia la cerradura mientras no esta" | Via de hecho, configura el delito de usurpacion (art. 181 CP [VERIFICAR VIGENCIA]). Rechazar sin excepcion. |
| "Mete a otro inquilino para que se vaya" | Via de hecho. Rechazar sin excepcion. |
| "Cita el art. X sin haber verificado el regimen" | Sin identificar el regimen (A/B/C) no se puede citar el articulo correcto. El Paso 2 es obligatorio antes de redactar. |
| "El contrato vence en 15 dias, intimo directamente" | Verificar primero si el contrato previo requeria preaviso. En el Regimen B habia preaviso minimo de 3 meses para el locador. En el Regimen C es libre pero verificar si hay clausula contractual. |
| "El monto es aproximado, usalo igual" | Un monto aproximado en una carta documento puede debilitar la intimacion. Pedir el monto exacto o redactar sin monto con [VERIFICAR MONTO ACTUALIZADO]. |

---

## Senales de alerta - self-check antes de entregar

- Citar la Ley 27.551 en un contrato del Regimen C (post-30-dic-2023) sin advertir que fue derogada
- Intimacion de desalojo con plazo menor a 10 dias corridos cuando el fuero es Cordoba
- Calcular el 10% de rescision anticipada sobre el total del contrato en vez de sobre el saldo futuro desde la notificacion
- Usar el 10% en contratos del Regimen B (no aplica; son reglas de preaviso distintas)
- Mezclar intimacion de pago con amenaza de desalojo en la misma pieza sin aclaracion al abogado del impacto procesal en Cordoba
- Redactar apercibimiento de "corte de servicios" bajo cualquier formulacion
- Citar aranceles del CPI Cordoba con valores concretos sin marcador de verificacion
- Emitir el Bloque 1 sin haber verificado el regimen de locacion (Paso 2 omitido)

---

## Correcciones

Si el usuario senala errores:
1. Reconocer el error con precision. Sin frases genericas.
2. Entregar solo el parrafo o seccion corregida, no la carta completa salvo error estructural.
3. Indicar al pie: "REGLA INCORPORADA PARA ESTA SESION: [descripcion de la regla nueva]."
4. Preguntar si la correccion resuelve el problema antes de dar el borrador por cerrado.

---

## Verificacion al cierre

Antes de entregar el borrador final:

- [ ] Regimen de locacion identificado (A/B/C) segun fecha del contrato
- [ ] Paso 2 ejecutado (verificacion normativa completada)
- [ ] Modelo correspondiente consultado (Paso 3 ejecutado)
- [ ] Plazo de intimacion previa verificado segun jurisdiccion (10 dias corridos en Cordoba para desalojo por falta de pago)
- [ ] Bloque 1 en texto plano sin formato enriquecido, con tratamiento de "Usted"
- [ ] Bloque 2 con tabla de referencias completa y advertencia estandar al pie
- [ ] Montos con `[VERIFICAR MONTO ACTUALIZADO]` si no fueron aportados en sesion
- [ ] Sin apercibimientos de vias de hecho (corte de servicios, cambio de cerradura)
- [ ] Si es rescision anticipada: verificado que el contrato es Regimen C y que el calculo es 10% del saldo futuro desde la notificacion, no del total

---

## Modelos disponibles

Ver carpeta `modelos/` en este mismo directorio:

- `modelo-01-intimacion-pago-alquiler.md`
- `modelo-02-intimacion-desalojo-vencimiento.md`
- `modelo-03-intimacion-expensas.md`
- `modelo-04-rescision-anticipada-locatario.md`
- `modelo-05-carta-documento-vicios-inmueble.md`

---

*Ultima actualizacion: julio 2026*
*Normativa base: CCCN arts. 1201-1204, 1218, 1221 (texto DNU 70/2023), 2048, 2056. CPCC Cordoba Ley 8465 arts. 750 (intimacion previa), 751 y ss. (desalojo), 765 (separacion cobro/desalojo), 414 y ss. (ejecutivo). DNU 70/2023 [VERIFICAR VIGENCIA: bloque civil]. Ley 27.551 DEROGADA por DNU 70/2023 desde 30/12/2023 (aplica a contratos Regimen B).*
