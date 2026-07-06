# Red flags para revisión de contratos de locación urbana · Córdoba capital

> Complementa `argentina/contratos/red-flags.md` (red flags generales de contratos). Este archivo
> cubre alertas ESPECÍFICAS del contrato de locación urbana bajo derecho argentino, con foco en
> Córdoba capital. Cargar junto con `argentina/inmobiliario-CLAUDE.md` y, en operaciones cordobesas,
> `argentina/inmobiliario/inmobiliario-CORDOBA-CLAUDE.md`.

Lista de alertas prioritarias para análisis automatizado de contratos de locación urbana.
Ordenadas por nivel de riesgo.

**Alerta de vigencia previa a todo el archivo:** el régimen legal de la locación urbana en
Argentina estuvo sujeto a cambios sucesivos (CCCN original, Ley 27.551, derogación de la Ley
27.551 por el DNU 70/2023) y el bloque civil del DNU 70/2023 puede estar vigente, parcialmente
vigente o cuestionado judicialmente al momento del análisis. Ninguna referencia normativa de
este archivo debe leerse como afirmación cerrada del régimen aplicable: cada cita normativa
lleva `[VERIFICAR VIGENCIA]` y el primer paso de cualquier análisis es determinar la fecha de
celebración del contrato y el régimen correspondiente (ver `argentina/inmobiliario-CLAUDE.md`,
sección "TRES REGÍMENES DE LOCACIÓN URBANA").

---

## Nulidad absoluta / cláusulas prohibidas

Estas situaciones invalidan la cláusula de pleno derecho, con independencia del régimen
vigente al momento del contrato. Marcar siempre, sin excepción.

### 1. Renuncia anticipada a derechos irrenunciables del locatario

**Normas:** Arts. 944-954 CCCN [VERIFICAR VIGENCIA] / Art. 12 CCCN (orden público) [VERIFICAR VIGENCIA] / Art. 1198 CCCN (plazo mínimo) [VERIFICAR VIGENCIA] / Art. 1221 CCCN (rescisión anticipada) [VERIFICAR VIGENCIA]

Cualquier cláusula que haga renunciar al locatario, de manera anticipada y genérica, a un
derecho irrenunciable del régimen locativo vigente al momento del contrato (plazo mínimo legal,
rescisión anticipada, acción por vicios del inmueble) es nula. El contrato subsiste sin la
cláusula; se aplica la norma que corresponda.

Formas habituales:
- "El locatario renuncia expresamente a cualquier derecho de rescisión anticipada durante toda la vigencia del contrato"
- "Las partes acuerdan que el plazo pactado no admite prórroga legal alguna, cualquiera sea la norma vigente"
- "El locatario declara conocer el estado del inmueble y renuncia a todo reclamo presente o futuro por vicios o deterioros, incluso los preexistentes no visibles"

### 2. Traslado al locatario del pago de expensas extraordinarias

**Normas:** Arts. 1187-1226 CCCN (régimen de locación) [VERIFICAR VIGENCIA] / Arts. 2037-2072 CCCN (propiedad horizontal) [VERIFICAR VIGENCIA]

Doctrina y práctica consolidada distinguen expensas ordinarias (mantenimiento y funcionamiento
corriente del edificio: limpieza, sueldos de personal, seguridad, servicios comunes) de expensas
extraordinarias (reparaciones estructurales, mejoras de capital, obras que incrementan el valor
del inmueble). Las ordinarias son trasladables al locatario por su vínculo con el uso y goce
cotidiano; las extraordinarias benefician el capital del propietario y corresponden al locador.
Durante la vigencia de la Ley 27.551 [VERIFICAR VIGENCIA: DEROGADA por DNU 70/2023 - aplica solo
a contratos del Régimen B] esta distribución tuvo carácter imperativo para los contratos
celebrados en ese período.

```
[REVISIÓN NORMATIVA REQUERIDA: confirmar número exacto del artículo CCCN modificado por la
Ley 27.551 sobre distribución imperativa de expensas ordinarias/extraordinarias en la locación,
contra el texto legal vigente al momento de celebración del contrato bajo análisis]
```

Formas problemáticas:
- "El locatario abonará la totalidad de las expensas, ordinarias y extraordinarias, que se devenguen durante la vigencia del contrato"
- "Toda obra de reparación estructural, refacción de fachada o mejora edilicia dispuesta por el consorcio será solventada por el locatario"

Proponer: cláusula que discrimine expresamente expensas ordinarias (a cargo del locatario) de
extraordinarias (a cargo del locador), con remisión al reglamento de copropiedad para los casos
dudosos.

### 3. Garantías fuera del régimen legal aplicable

**Normas:** Ley 27.551 [VERIFICAR VIGENCIA: DEROGADA por DNU 70/2023 - aplica a contratos del Régimen B] / Art. 1225 CCCN (caducidad de la fianza. Renovación) [VERIFICAR VIGENCIA]

Durante la vigencia de la Ley 27.551 (contratos celebrados entre el 1/7/2020 y el 29/12/2023 -
Régimen B), la ley fijaba una lista taxativa de garantías admisibles. Cualquier garantía pactada
fuera de esa lista, en un contrato del Régimen B, es de nulidad absoluta. En el Régimen C
(DNU 70/2023, contratos desde el 30/12/2023) el pacto de garantías es libre entre partes; el
riesgo en ese régimen deja de ser de nulidad absoluta y pasa a ser de oponibilidad registral
(ver red flag 10 de `argentina/contratos/red-flags.md`).

Separadamente, la fianza o garantía personal cuya redacción pretenda extenderse de manera
automática a la continuación de la locación más allá del plazo pactado (tácita continuación),
sin nueva ratificación del garante, contradice el criterio del art. 1225 CCCN sobre continuación
de la locación concluida: las garantías no se extienden de pleno derecho a ese período posterior
salvo pacto expreso del garante. Es nulidad absoluta en la porción que pretende obligar al
garante sin su consentimiento renovado.

Formas problemáticas:
- Garantía atípica no prevista por la Ley 27.551 en un contrato celebrado durante su vigencia (Régimen B)
- "La presente fianza permanecerá vigente de manera automática e indefinida ante cualquier renovación, prórroga o continuación de hecho de la locación, sin necesidad de ratificación del fiador"

### 4. Cláusulas que evaden el régimen locativo vigente (fraude a la ley)

**Normas:** Art. 12 CCCN (fraude a la ley) [VERIFICAR VIGENCIA] / Art. 1198 CCCN [VERIFICAR VIGENCIA]

Cualquier estructura contractual cuyo único o principal propósito sea eludir el régimen
locativo de orden público vigente al momento del contrato (plazo mínimo, rescisión anticipada,
distribución de gastos) mediante otra figura jurídica es nula por fraude a la ley: se aplica la
norma que se pretendió evadir.

Formas habituales:
- Encadenar contratos sucesivos de corta duración (por ejemplo, "reservas" mensuales renovables) sobre el mismo inmueble y las mismas partes para evitar el plazo mínimo legal
- Denominar el contrato "comodato oneroso", "depósito con uso" o "convenio de ocupación temporaria" cuando en los hechos hay contraprestación dineraria periódica y uso exclusivo típico de una locación
- Fijar un "período de prueba" sin canon reducido pero con facultad del locador de rescindir sin causa antes del plazo mínimo aplicable

---

## Riesgo alto

Marcar y desarrollar en el informe. Requieren análisis específico o propuesta de redacción
alternativa. En todos los casos, determinar primero el régimen aplicable (A, B o C) según la
fecha de celebración.

### 5. Plazo mínimo legal no respetado o mal calculado

**Normas:** Art. 1198 CCCN [VERIFICAR VIGENCIA: plazo mínimo supletorio 2 años cualquier destino, texto post-DNU 70/2023] / Art. 1199 CCCN (excepciones al plazo mínimo) [VERIFICAR VIGENCIA] / Ley 27.551 [VERIFICAR VIGENCIA: DEROGADA - plazo mínimo 3 años para contratos del Régimen B]

El plazo mínimo aplicable depende del régimen vigente a la fecha de celebración, no de la fecha
de la consulta. Verificar si el contrato encuadra en alguna excepción del art. 1199 CCCN
(turismo, guarda de cosas, puestos de exposición o feria, sedes diplomáticas) antes de aplicar
el mínimo general.

Formas problemáticas:
- "El presente contrato se celebra por el plazo de seis meses, prorrogable mes a mes a exclusiva discreción del locador" sin encuadrar en ninguna excepción del art. 1199 CCCN
- Contrato que fija un plazo inferior al mínimo del régimen aplicable a su fecha de celebración, sin cláusula de conversión al mínimo legal

Proponer: si el contrato no encuadra en una excepción y el plazo pactado es inferior al mínimo
del régimen aplicable, el plazo se tiene por celebrado por el mínimo legal; incluirlo
expresamente evita litigio sobre el punto.

### 6. Ausencia o indeterminación del mecanismo de actualización del alquiler

**Normas:** Arts. 765-766 CCCN (moneda) [VERIFICAR VIGENCIA: reformados por DNU 70/2023] / Régimen de ajuste según fecha del contrato [VERIFICAR VIGENCIA]

En el Régimen C (DNU 70/2023) el índice de ajuste es libre entre partes; en el Régimen B
(Ley 27.551) el único índice admitido era el ICL (BCRA) con periodicidad anual; en el Régimen A
el ajuste era libre o inexistente. Un contrato de tracto sucesivo sin mecanismo de actualización,
o con un mecanismo indeterminado, expone a la parte acreedora del canon a licuación en contexto
inflacionario y a la parte deudora a incertidumbre sobre el monto exigible.

Formas problemáticas:
- "El alquiler se ajustará según el criterio que el locador estime pertinente al momento de cada actualización"
- Contrato de más de seis meses de plazo sin ninguna cláusula de ajuste ni referencia a índice
- Cláusula de ajuste por índice derogado o inaplicable al régimen del contrato (por ejemplo, pactar ICL en un contrato Régimen C sin verificar que sigue siendo válido como opción libre)

Proponer: cláusula de ajuste con índice identificado, periodicidad y fórmula de cálculo
verificable, más `[VERIFICAR MONTO ACTUALIZADO: índice pactado - fuente BCRA/INDEC]` en la
primera mención del índice.

### 7. Depósito en garantía: monto, forma y plazo de devolución

**Normas:** Ley 23.091 [VERIFICAR VIGENCIA: Régimen A] / Ley 27.551 [VERIFICAR VIGENCIA: DEROGADA - tope y forma de devolución para Régimen B] / Régimen C: pacto libre [VERIFICAR VIGENCIA]

El tope legal del depósito y las reglas de devolución (plazo, actualización) dependen del
régimen aplicable. En el Régimen C no hay tope legal, pero un depósito manifiestamente
desproporcionado frente a un locatario consumidor puede analizarse como cláusula abusiva
(arts. 985-989 CCCN / arts. 37-38 LDC [VERIFICAR VIGENCIA], ver red flag 4 de
`argentina/contratos/red-flags.md`).

Formas problemáticas:
- "El depósito en garantía no será reintegrado bajo ninguna circunstancia al finalizar la locación"
- "El depósito se aplicará automáticamente al pago del último mes de alquiler" (desnaturaliza su función de garantía por daños y deja al locador sin cobertura frente a deterioros)
- Depósito equivalente a varios meses de alquiler sin justificación, pactado con un locatario consumidor

Proponer: cláusula que fije monto, momento y forma de devolución (con o sin actualización según
lo pactado), y destino específico del depósito (cobertura de daños e impagos, no sustituto del
último canon).

### 8. Régimen de mejoras mal pactado

**Normas:** Arts. 1187-1226 CCCN (régimen de locación, mejoras) [VERIFICAR VIGENCIA]

El locatario conserva, en general, el derecho a realizar y a que se le reintegren las mejoras
necesarias para mantener la aptitud del inmueble para el uso convenido, con independencia de lo
que el contrato disponga sobre mejoras útiles o suntuarias. Una cláusula que prive al locatario
de toda posibilidad de mejora, incluidas las necesarias, o que le imponga la totalidad del costo
de reparaciones estructurales sin reintegro, es de validez cuestionable.

Formas problemáticas:
- "El locatario no podrá realizar ninguna mejora, reparación o intervención sobre el inmueble bajo ningún concepto, incluidas las necesarias para su habitabilidad"
- "Toda mejora realizada por el locatario, sin distinción de su naturaleza, queda en beneficio del inmueble sin derecho a reintegro alguno"

Proponer: distinguir expresamente mejoras necesarias (con derecho a reintegro o compensación),
útiles y suntuarias (a criterio de las partes), y requerir autorización previa por escrito para
estas últimas dos categorías.

### 9. Causales y procedimiento de resolución/rescisión anticipada

**Normas:** Art. 1088 CCCN (intimación previa) [VERIFICAR VIGENCIA] / Art. 1219 CCCN (resolución imputable al locatario) [VERIFICAR VIGENCIA] / Art. 1220 CCCN (resolución imputable al locador) [VERIFICAR VIGENCIA] / Art. 1221 CCCN (rescisión anticipada por el locatario) [VERIFICAR VIGENCIA: 10% del saldo del canon futuro, texto post-DNU 70/2023]

Verificar que el mecanismo de resolución sea compatible con el régimen legal: intimación previa
con plazo razonable ante incumplimiento (art. 1088 CCCN), y liquidación de la rescisión
anticipada por el locatario conforme al criterio vigente a la fecha del contrato (10% del saldo
del canon futuro bajo el Régimen C; verificar criterio bajo Regímenes A y B si el contrato es
anterior).

Formas problemáticas:
- "El incumplimiento de cualquier obligación, por mínima que sea, dará derecho al locador a resolver el contrato de pleno derecho y de manera inmediata, sin intimación previa"
- "En caso de rescisión anticipada, el locatario deberá abonar la totalidad del alquiler pactado hasta el vencimiento del plazo contractual" (excede el criterio de indemnización del 10% bajo el Régimen C)
- Ausencia total de cláusula de liquidación de la rescisión anticipada, dejando el punto librado a interpretación judicial

Proponer: incluir la fórmula de liquidación de la rescisión anticipada con base de cómputo
expresa (valor del canon vigente al mes de la notificación, sin proyección de indexaciones
futuras), conforme al criterio recomendado en `argentina/contratos/CLAUDE.md`.

### 10. Requisitos de garantía/fiador desproporcionados o mal redactados

**Normas:** Art. 1225 CCCN (caducidad de la fianza. Renovación) [VERIFICAR VIGENCIA] / Arts. 985-989 CCCN (cláusulas abusivas en adhesión) [VERIFICAR VIGENCIA]

Distinto de la red flag 3 (nulidad absoluta): acá el riesgo no es que la garantía sea nula de
pleno derecho, sino que esté redactada de forma desproporcionada o ambigua respecto del alcance
temporal y de las defensas del garante.

Formas problemáticas:
- "El fiador renuncia a todo beneficio, excepción o defensa, incluidas las que pudiera oponer el locatario, y responde de manera solidaria, lisa y llana por cualquier concepto derivado del contrato, presente o futuro, sin límite temporal"
- Exigencia de garantía real (hipoteca) desproporcionada frente al valor del canon total del contrato, sin justificación

Proponer: acotar expresamente el alcance temporal de la fianza al plazo original del contrato,
con cláusula de ratificación expresa del garante ante cualquier renovación o continuación.

---

## Riesgo medio

Consignar en el informe. No bloquean el avance pero requieren atención del abogado.

### 11. Distribución de gastos y tributos

Verificar qué parte asume impuesto inmobiliario/ABL, tasas municipales, impuesto de sellos y
servicios. En Córdoba capital, el impuesto de sellos sobre la locación urbana alcanza el 0.5%
del monto total del contrato, con obligados solidarios (ambas partes) salvo pacto de gestión de
pago a cargo de una de ellas o del corredor `[VERIFICAR MONTO ACTUALIZADO: alícuota sellos
locación - Ley Impositiva Anual Córdoba vigente - rentascordoba.gob.ar]`. Si interviene corredor
matriculado, la comisión de corretaje en Córdoba tiene un arancel supletorio de referencia del
5% del monto total del contrato a cargo del locatario `[VERIFICAR MONTO ACTUALIZADO: arancel
supletorio CPI Córdoba vigente - cpicordoba.org.ar]`.

Formas problemáticas:
- "El locatario asumirá todos los impuestos, tasas y contribuciones presentes y futuros que graven el inmueble, cualquiera sea su naturaleza" (indeterminación sobre tributos futuros no identificados)
- Contrato que no especifica quién gestiona y paga el sellado dentro del plazo de 15 días hábiles desde la firma exigido en Córdoba

### 12. Estado del inmueble e inventario al inicio

La ausencia de un acta de entrega con descripción del estado del inmueble, inventario de
muebles y artefactos, y registro fotográfico, expone a disputas al finalizar el contrato sobre
qué deterioro corresponde al uso ordinario y cuál es imputable al locatario.

Formas problemáticas:
- Contrato sin anexo de inventario ni descripción del estado del inmueble al momento de la entrega
- Cláusula que presume que "el locatario recibe el inmueble en perfecto estado" sin acta ni fotografías que lo respalden

### 13. Régimen de expensas ordinarias

Verificar la cadena completa cuando el inmueble está bajo propiedad horizontal: existencia de
reglamento de copropiedad, distinción expresa entre expensas ordinarias (a cargo del locatario)
y extraordinarias (ver red flag 2), y mecanismo de acceso del locatario a la liquidación mensual
del consorcio.

Normas de referencia: arts. 2037-2072 CCCN (propiedad horizontal) [VERIFICAR VIGENCIA]; art. 2048
CCCN (gastos y contribuciones) [VERIFICAR VIGENCIA].

Formas problemáticas:
- "El locatario pagará las expensas" sin especificar si incluye solo las ordinarias
- Ausencia de mecanismo para que el locatario reciba copia del certificado o liquidación de expensas antes del vencimiento

### 14. Seguros

Verificar si el contrato exige seguro de incendio, responsabilidad civil o similar, quién lo
contrata y paga, y quién figura como beneficiario. En propiedades bajo PH o de valor relevante,
la ausencia de exigencia de seguro es una omisión a señalar.

Formas problemáticas:
- Ausencia total de cláusula de seguro en un inmueble de valor relevante o bajo régimen de PH
- Designación ambigua del beneficiario del seguro (debe distinguirse cobertura de la estructura, a favor del locador, de cobertura del contenido, a favor del locatario)

### 15. Cláusula penal por mora

**Normas:** Arts. 790-794 CCCN [VERIFICAR VIGENCIA]

Verificar que el monto de la cláusula penal por mora en el pago del canon sea proporcional al
daño potencial (art. 794 CCCN). Una penalidad diaria o mensual desproporcionada frente al monto
del alquiler es reducible judicialmente y puede además configurar abuso del derecho (art. 332
CCCN [VERIFICAR VIGENCIA]) si el locatario es consumidor.

Formas problemáticas:
- "La mora en el pago del canon generará una multa diaria equivalente al 5% del alquiler mensual, sin perjuicio de los intereses moratorios y punitorios aplicables"
- Interés punitorio pactado sin tope, acumulable indefinidamente sobre saldos impagos

### 16. Domicilios especiales y notificaciones

**Normas:** Art. 75 CCCN (domicilio especial) [VERIFICAR VIGENCIA]

La ausencia de domicilio especial constituido por cada parte dificulta las notificaciones
fehacientes (intimación de pago, intimación previa al desalojo). En Córdoba, la intimación
fehaciente previa al desalojo por falta de pago exige indicar el lugar de pago (art. 750 Ley
8465 CPCC Córdoba [VERIFICAR VIGENCIA]); un contrato sin domicilios claros complica ese paso.

Formas problemáticas:
- Contrato que no constituye domicilio especial para ninguna de las partes
- Cláusula de notificación que solo admite un medio no verificable (por ejemplo, mensaje de WhatsApp) como única vía fehaciente

---

## Notas de uso

Esta lista es un punto de partida para el análisis automatizado de contratos de locación
urbana, no un checklist exhaustivo. No reemplaza la revisión del abogado sobre el contrato
específico, el régimen aplicable a su fecha de celebración y el contexto de la negociación
entre las partes.

Los red flags marcan situaciones que requieren atención. La evaluación final sobre si una
cláusula es o no válida bajo el régimen vigente al momento del contrato, y sobre qué hacer al
respecto, es siempre responsabilidad del abogado. Ante cualquier duda sobre qué régimen (A, B o
C) rige el contrato analizado, determinarlo antes de aplicar cualquiera de estas red flags.

---

*Última actualización: julio 2026*
*Normativa base: CCCN (Ley 26.994) arts. 1187-1226 (locación, con arts. 1196, 1198, 1199, 1219,
1220 y 1221 reformados por DNU 70/2023 [VERIFICAR VIGENCIA: bloque civil DNU 70/2023]), arts.
2037-2072 y 2048 (propiedad horizontal), arts. 765-766 (moneda, reformados por DNU 70/2023),
arts. 790-794 (cláusula penal), art. 75 (domicilio especial), art. 12 (fraude a la ley), arts.
944-954 y 985-989 (renuncia y cláusulas abusivas). Ley 23.091 [VERIFICAR VIGENCIA] (Régimen A).
Ley 27.551 y Ley 27.737 [VERIFICAR VIGENCIA: DEROGADAS por DNU 70/2023 desde 30-dic-2023] (Régimen
B). LDC (Ley 24.240) [VERIFICAR VIGENCIA]. Capa Córdoba: CPCC Ley 8465 [VERIFICAR VIGENCIA],
Ley 9445 (corretaje), Código Tributario Ley 6006 t.o. + Ley Impositiva Anual vigente (sellos).
El régimen locativo argentino permanece en flujo normativo - no asumir ninguno de los tres
regímenes como definitivo sin verificar la fecha de celebración del contrato y el estado de
vigencia del DNU 70/2023 al momento del análisis.*
*Autor: Agustín López - basado en pattern de Dr. Cristian Aboitiz*
