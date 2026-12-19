---
title: POSRE - Proceso de Adquirencia
summary: Describe el propósito, el flujo diario, el cálculo de la liquidación y los programas que forman POSRE, el proceso que recibe, valida y contabiliza las transacciones de los puntos de venta.
category: Documentación técnica
tags: [posre, adquirencia, pos, comercios, liquidacion, partidas-contables, rpgle, ibm-i]
featured: false
---

# POSRE - Proceso de Adquirencia

Este documento describe el propósito, el funcionamiento y los programas que componen **POSRE**, el proceso diario de adquirencia del banco. Está pensado como una guía de consulta para entender cómo viaja una transacción desde el archivo recibido hasta su acreditación y liquidación.

## ¿Qué es POSRE?

**POSRE** es el proceso diario que recibe, valida y contabiliza las transacciones de los puntos de venta (POS) de los comercios afiliados al banco. Cada día, el sistema **Banet** envía un archivo con las compras, devoluciones y anulaciones realizadas. Ese archivo se carga, se valida y se transforma en un **lote de posteo al núcleo bancario** que liquida las transacciones por marca y reconoce al comercio el neto que le corresponde. Además, el proceso genera los reportes de liquidación y las notas de crédito.

El proceso corre sobre IBM i (AS/400) y está construido con programas RPGLE y CL, y con pantallas y reportes en GeneXus. El núcleo bancario es Cyberbank/ICBS.

### Objetivos del proceso

- Recibir y validar el archivo diario de transacciones de Banet.
- Calcular el neto de depósito de cada transacción y los totales por lote, terminal y comercio.
- Generar el lote de posteo que liquida las transacciones por marca (VISA y Master).
- Acreditar al comercio el mismo día de su corte mediante un servicio web (API).
- Producir los reportes de liquidación y las notas de crédito.

## Formatos de archivo

Dos formatos de archivo conviven en producción. Comparten el flujo general, pero generan reportes separados.

| | Archivo viejo | Archivo nuevo (POSRE) |
|---|---|---|
| Uso | Terminales virtuales (e-commerce) | Terminales POS físicas |
| Formato | Campos posicionales de ancho fijo | Campos separados por `│` (pipe), 33 campos por registro |
| Marcador | `TipReg` de 2 posiciones (posiciones 8 y 9) | Registros que empiezan con `#A10` |
| Entidad (`FIID`) | `H021` | `VISA` o `MAST` |
| Programa que lo arma | `ADQRE050` | `ADQRE0501` (llamado desde `ADQRE050`) |

> [!NOTE]
> Más adelante, `ADQRE080` distingue ambos formatos con una sola regla: si la entidad del archivo es distinta de `H021`, se trata del archivo nuevo (POSRE).

## Conceptos de la liquidación

Para entender los cálculos del proceso conviene conocer los conceptos que viajan en cada transacción:

| Concepto | Campo | Descripción |
|---|---|---|
| Importe de la transacción | `A10IMTR` | Valor de la compra |
| Impuesto (15 %) | `A10TOTISV` en el archivo, `A13MIMP` en `ADQ13IMP` | Impuesto aplicado al importe de la compra |
| Comisión de descuento | `A10ICDE` | Comisión que paga el comercio según su tasa |
| Retención (ISR) | `A10IVCD` | 10 % del impuesto |
| Devolución del 8 % | `A10IGCI` | 8 % del impuesto |
| Neto de depósito | `A10NETD` | Valor que corresponde al comercio una vez aplicados el impuesto, la comisión, la retención y la devolución |

## Visión general del flujo

```mermaid
flowchart LR
    Banet["Banet"] --> Archivo["Archivo diario"]
    Archivo --> Carga["Carga y validación"]
    Carga --> Tablas["Tablas de adquirencia"]
    Tablas --> Proceso["Procesamiento por marca"]
    Proceso --> Lote["Lote de posteo"]
    Lote --> Core["Núcleo bancario"]
    Proceso --> Reportes["Reportes de liquidación y notas de crédito"]
    API["Servicio web de acreditación inmediata"] --> Core
```

El flujo se divide en tres etapas:

1. **Carga:** el archivo se recibe, se identifica su formato y se descompone en las tablas de adquirencia.
2. **Procesamiento:** se genera el lote de posteo por marca con todas las partidas contables.
3. **Reportes:** se emiten el reporte de liquidación y la nota de crédito.

De forma paralela, la **acreditación inmediata** (API) acredita al comercio en el momento de su corte.

## Etapa 1: Carga del archivo

El archivo de Banet llega a una carpeta de recepción y se carga desde la pantalla de control de adquirencia (menú `WADQ002`, opción 200, que abre `WADQ200`). El operador presiona F6, indica el nombre del archivo y confirma con Enter.

```mermaid
flowchart TD
    WADQ200["WADQ200 - Pantalla de control"] --> ADQRCVCL["ADQRCVCL"]
    ADQRCVCL --> ADQRCVLO["ADQRCVLO"]
    ADQRCVLO --> SSH["RCVSSHCL - Recibe el archivo por SSH"]
    ADQRCVLO --> R050["ADQRE050 - Identifica el formato"]
    R050 --> R0501["ADQRE0501 - Procesa archivo nuevo"]
    ADQRCVLO --> R055["ADQRE055 - Calcula netos y totales"]
```

Pasos de la carga:

1. `RCVSSHCL` recibe el archivo y lo deja en un archivo de trabajo llamado `ZZ` + fecha.
2. `ADQRE050` lee el archivo registro por registro y decide si es formato viejo o nuevo.
3. Si el registro es del formato nuevo (`#A10`), `ADQRE050` delega en `ADQRE0501`.
4. Al volver, `ADQRCVLO` llama a `ADQRE055`, que calcula los netos y los totales.

Una vez cargado, el archivo queda con estatus **Pendiente** en la pantalla «Control de archivos recibidos adquirencia». Desde esa pantalla se puede consultar cada archivo:

| Opción | Acción |
|---|---|
| `V` | Ver cabecera |
| `L` | Ver lote |
| `8` | Ver entidades |
| `R` | Reporte de liquidación |
| `N` | Notas de crédito |
| `4` | Eliminar |
| `P` | Procesar |

## Etapa 2: Procesamiento y generación del lote

Al elegir **P** (procesar), el sistema valida que no haya otra carga o ejecución en curso y envía el trabajo a segundo plano.

```mermaid
flowchart TD
    P["Opción P - Procesar"] --> ADQPRCL["ADQPRCL - Bloqueo de ejecución"]
    ADQPRCL --> WADQ278["WADQ278 - Confirmación"]
    WADQ278 --> ADQPROCL["ADQPROCL - Somete el trabajo"]
    ADQPROCL --> ADQPROLO["ADQPROLO - Director de orquesta"]
    ADQPROLO --> RADQ803["RADQ803"]
    RADQ803 --> V80["ADQRE080 - VISA"]
    V80 --> V815["PPD0815"]
    V815 --> V95["ADQRE095"]
    V95 --> M80["ADQRE080 - Master"]
    M80 --> M815["PPD0815"]
    M815 --> M95["ADQRE095"]
    M95 --> R030["ADQRE030 - Marca Procesado"]
    R030 --> R805["ADQ805CL - Reportes"]
    R805 --> HOLD["ADQHOLDCL"]
```

`ADQPROLO` coordina la ejecución en este orden:

1. Ejecuta el reporte `RADQ803`.
2. Corre `ADQRE080` para **VISA**, entrega el lote con `PPD0815` y ajusta fechas con `ADQRE095`.
3. Repite el mismo ciclo para **Master**.
4. Marca el archivo como Procesado con `ADQRE030`.
5. Genera los reportes con `ADQ805CL`.
6. Ejecuta `ADQHOLDCL`, que congela el valor de los comercios con límites.

> [!TIP]
> `ADQRE080` se ejecuta **dos veces por archivo**, una por cada marca. Cada ejecución produce su propio lote de posteo.

## Acreditación inmediata (API)

POSRE acredita al comercio **el mismo día, en el momento de su corte**, y no al día siguiente. Un servicio web (API) debita la cuenta técnica del banco y acredita al comercio. Por la noche, el lote de `ADQRE080` **compensa** ese movimiento y liquida por marca (ver la sección de partidas contables).

```mermaid
flowchart LR
    WS["Servicio web"] --> INTLOTESC["INTLOTESC - CL"]
    INTLOTESC --> INT_LOTES["INT_LOTES - RPG"]
    INT_LOTES --> INTEG["INTLOTECL - CL"]
    INTEG --> TD["TD0733"]
    INTEG --> SEQ["SEQLOTE"]
    INTEG --> PPD0715["PPD0715 - Entrega el lote"]
```

> [!WARNING]
> Es indispensable identificar cada transacción de forma única para que la acreditación inmediata no se duplique con el lote nocturno.

## Etapa 3: Reportes

| Reporte | Programa | Descripción |
|---|---|---|
| Liquidación | `RADQ805` (vía `ADQ805CL`) | Reporte de liquidación por comercio |
| Nota de crédito | `RADQ806` (vía `ADQNOTACL`) | Nota de crédito generada por el proceso |
| Control previo | `RADQ803` | Se ejecuta al inicio de `ADQPROLO` |
| Prueba | `RADQTEST` (vía `ADQTESTCL`) | Reporte de prueba, accesible desde `WADQ200` |

Los reportes `RADQ803`, `RADQ805` y `RADQ806` están hechos en GeneXus.

## Programas del proceso

### Programas de control del flujo

| Programa | Tipo | Función |
|---|---|---|
| `ADQRCVLO` | CL | Prepara bibliotecas y el archivo de trabajo `ZZ` + fecha, recibe el archivo, cuenta registros y llama a `ADQRE050` y `ADQRE055`. Si el archivo está vacío, avisa al operador del sistema |
| `ADQPRCL` | CL | Bloquea de forma exclusiva el data area `ADQCTL` para impedir cargas o ejecuciones simultáneas y llama a la confirmación `WADQ278` |
| `ADQPROCL` | CL | Somete `ADQPROLO` a segundo plano como el job `ADQUIRENCI` |
| `ADQPROLO` | CL | Coordina todo el procesamiento: reportes, `ADQRE080` por marca, entrega de lotes y marca de Procesado |
| `ADQRE030` | RPG | Actualiza el estatus del archivo (Pendiente o Procesado) en el log `IADQLOG` |

### Programas de carga

| Programa | Tipo | Función |
|---|---|---|
| `ADQRE050` | RPGLE | Despachador. Identifica el formato del registro y lo guarda en el archivo de salida correspondiente |
| `ADQRE0501` | RPGLE | Procesa el archivo nuevo (33 campos separados por pipe) |
| `ADQRE055` | RPGLE | Calcula el neto de cada transacción y los totales por lote, terminal y comercio |

### Programas de procesamiento y posteo

| Programa | Tipo | Función |
|---|---|---|
| `ADQRE080` | RPGLE | Genera el lote de posteo por marca (VISA y Master) con las partidas contables de compensación y liquidación |
| `PPD0815` | — | Entrega el lote de comercios a Transserver |
| `ADQRE095` | — | Establece la fecha real y la fecha de ICBS del proceso |
| `ADQHOLDCL` | CL | Congela el valor de los comercios con límites |

### Programas de acreditación inmediata

| Programa | Tipo | Función |
|---|---|---|
| `INTLOTESC` | CL | Punto de entrada del servicio web (43 parámetros) |
| `INT_LOTES` | RPG | Arma el lote de la acreditación inmediata |
| `INTLOTECL` | CL | Integra el lote en el núcleo, genera la secuencia (`SEQLOTE`) y llama a `PPD0715` |

## Detalle de los programas de carga

### ADQRE050: despachador

`ADQRE050` lee el archivo de trabajo registro por registro:

- Si el registro empieza con `#A10`, es formato nuevo y llama a `ADQRE0501`.
- En caso contrario, toma el tipo de registro (`TipReg`, posiciones 8 y 9) y lo escribe en uno de **14 archivos** de salida.

Para los registros de detalle (10) e impuestos (13), separa la retención del IVA en dos componentes (10 % y 90 %), y ajusta con ello el neto del detalle y el total del comercio.

**Tipos de registro del archivo viejo:**

| TipReg | Contenido | Archivo |
|---|---|---|
| 00 | Encabezado de archivo | `ADQ00ARC` |
| 01 | Entidad | `ADQ01ENT` |
| 02 | Comercio | `ADQ02COM` |
| 03 | Terminal | `ADQ03TER` |
| 04 | Lote | `ADQ04LOT` |
| 10 | Detalle de transacción | `ADQ10DET` |
| 11 | Agencias de viajes | `ADQ11DET` |
| 12 | Peaje | `ADQ12DET` |
| 13 | Impuestos | `ADQ13IMP` |
| 90 | Total de lote | `ADQ90LOT` |
| 91 | Total de terminal | `ADQ91TER` |
| 92 | Total de comercio | `ADQ92COM` |
| 93 | Total de entidad | `ADQ93ENT` |
| 94 | Total de archivo | `ADQ94ARC` |

### ADQRE0501: archivo nuevo

`ADQRE0501` lee los 33 campos de cada registro `#A10` y escribe el detalle (`ADQ10DET`), los impuestos (`ADQ13IMP`) y los totales.

**Mapa de campos del archivo nuevo:**

| N.º | Campo | Descripción |
|---|---|---|
| 1 | `A10SECU` | Identificador de la transacción |
| 2 | `A10TIPR` | Tipo de registro: `C` compra, `A` anulación |
| 3 | `A10COME` | Comercio |
| 4 | `A10TERM` | Terminal |
| 5 | `A10NCTA` | Tarjeta (enmascarada) |
| 6 | `A10FIDT` | Marca (`VISA` o `MASTERCARD`) |
| 7 | `A10IMTR` | Importe de la transacción |
| 8 | `A10IMCO` | Importe del comercio |
| 9 | `A10IVCD` | Retención (10 % del impuesto) |
| 10 | `A10ISV` | Tasa del impuesto |
| 11 | `A10TOTISV` | Impuesto (15 %) |
| 12 | `A10IGCI` | Devolución (8 % del impuesto) |
| 13 | `A10TIMO` | Moneda (`340` es lempiras) |
| 14 a 16 | `A10HOCO`, `A10AUTO`, `A10POSE` | Hora, autorización y modo de entrada |
| 17 | `A10VCDE` | Tasa de comisión |
| 18 | `A10ICDE` | Comisión de descuento |
| 19 | `A10VCIN` | Tasa de intercambio |
| 20 | `A10ICIE` | Comisión de intercambio (informativo) |
| 21 | `A10NETD` | Neto de depósito (se guarda también como `A13MOTO`) |
| 22 y 23 | `A10CTPO`, `A10CTRE` | Cuenta posteada y cuenta de rechazo |
| 24 | `A10GICO` | Giro del comercio (MCC) |
| 25 | `A10STAT` | Estatus |
| 26 a 27 | `A10RTN`, `A10MODTRAN` | RTN y modalidad de la transacción (POS) |
| 28 a 30 | `A10FETRAN`, `A10NUMREF`, `A10TIPOTRAN` | Fecha, referencia y tipo de transacción |
| 31 a 33 | `A10NUMCORTE`, `A10RSPCODE`, `A10CLAT` | Número de corte, código de respuesta y clasificación |

El archivo nuevo ya trae el neto calculado, y `ADQRE0501` lo conserva tal como llega.

**Anulaciones.** Cuando una transacción llega como anulación, se guarda en `ADQANULA` con estatus `ANULADA`. Al final, el programa ubica la compra original por su llave (con ayuda del archivo lógico `ADQANULF`) y la elimina del detalle y de los impuestos.

**Referencias duplicadas.** Si dos compras distintas traen la misma referencia, el programa las diferencia agregando un sufijo (`REP1`, `REP2`, etc.) y deja constancia en `ADQREPE`.

### ADQRE055: netos y totales

`ADQRE055` corre durante la carga, justo después de `ADQRE050`. Recorre el archivo en este orden: archivo, lote, terminal y comercio.

**Neto de la transacción.** Para el archivo viejo, recalcula el neto de cada transacción a partir del importe, el impuesto, la comisión, la retención y la devolución del 8 %. El archivo nuevo (entidades `VISA` y `MAST`) **conserva el neto que envía el origen** y no se recalcula.

**Totales.** Acumula el neto en tres cubetas según la clasificación de la transacción y, al cerrar cada nivel, escribe el total: las ventas y los avances suman, y las devoluciones restan.

| Clasificación (`A10CLAT`) | Tipo de transacción | Cubeta de total |
|---|---|---|
| 01 | Ventas | Ventas |
| 02 | Avance de efectivo y disposiciones | Avance |
| 21 | Devoluciones | Devoluciones |
| 20 | Pagos | Sin cálculo explícito |
| 22 | Prepropina y pospropina | Sin cálculo explícito |
| 23 | Check in y check out | Sin cálculo explícito |

## ADQRE080: generación del lote de ventas y devoluciones

`ADQRE080` es el programa más grande del proceso y el que **mueve el dinero**. Recorre toda la información cargada, calcula los montos de la marca (neto, impuesto, retención, devolución del 8 % y afiliación) y genera las **partidas contables** del lote de posteo que se entrega al núcleo bancario.

> [!DANGER]
> Cualquier cambio en `ADQRE080` o `ADQRE055` afecta montos reales (netos, totales y partidas). Toda modificación debe probarse en ambiente de pruebas con VISA, Master y un archivo del formato viejo.

### Parámetros

`ADQPROLO` llama al programa una vez por marca con estos parámetros:

| Parámetro | Descripción |
|---|---|
| Archivo | Nombre del archivo cargado (17 caracteres) |
| Perfil | Perfil del lote de posteo (`ADQ_INTERFAZ`) |
| Número de lote | Secuencia del lote |
| Usuario | Usuario que ejecuta el proceso |
| `MARCA1` y `MARCA2` | Marcas que se procesan en la corrida (`VISA` en la corrida de VISA; `BNET` y `MCD` en la de Master) |
| `TIPO` | `VI` para VISA o `MA` para Master. Es la llave de los controles contables en `IADQCTL` |

### Recorrido de los datos

```mermaid
flowchart TD
    Inicio["Obtiene fecha real y fecha del núcleo"] --> Perfil["Valida el perfil del lote"]
    Perfil --> Cabecera["Crea la cabecera del lote"]
    Cabecera --> Recorre["Recorre archivo, entidad, comercio, terminal, lote y detalle"]
    Recorre --> Filtra["Selecciona las transacciones de la marca"]
    Filtra --> Acumula["Acumula montos por clasificación"]
    Acumula --> Partidas["Genera las partidas contables"]
    Partidas --> Cierra["Actualiza los totales de la cabecera"]
```

En cada nivel de la jerarquía ocurre lo siguiente:

| Nivel | Qué hace el programa |
|---|---|
| Entidad | Define si el archivo es viejo o nuevo según la entidad (`H021` o distinta) |
| Comercio | Carga las cuentas de control, reinicia los acumuladores del comercio y recupera su total desde `ADQ92COM` |
| Terminal | Si el identificador empieza con `E`, es una terminal virtual (e-commerce) y se evalúa el cobro de membresía |
| Detalle | Si la marca de la transacción coincide con la corrida, acumula sus montos y la marca como procesada (`Genera_Lot`) |

### Cuentas que intervienen

El programa no tiene cuentas fijas: las lee del control contable (`IADQCTL`) según el `TIPO` de la corrida. Estas son las cuentas que usa:

| Cuenta | Función |
|---|---|
| Cuenta técnica | Cuenta del banco que adelanta el dinero al comercio mediante el servicio web |
| Cuenta puente | Cuenta intermedia que enlaza la compensación con la liquidación |
| Cuenta de liquidación de la marca | Cuenta parametrizada para VISA y para Master contra la que se liquida |
| Cuentas de control del neto liquidado | Reflejan el neto de la liquidación (`Net.Liq2` y `Net.Liq3`) |
| Cuentas de ISR, devolución del 8 % y afiliación | Reciben cada uno de esos conceptos |

### Partidas contables

El flujo de dinero entre las cuentas se completa en tres partidas. Las flechas van de la cuenta debitada a la cuenta acreditada:

```mermaid
flowchart LR
    LIQ["Cuenta de liquidación de la marca"] -->|"Partida 3 - lote nocturno"| PUE["Cuenta puente"]
    PUE -->|"Partida 2 - lote nocturno"| TEC["Cuenta técnica"]
    TEC -->|"Partida 1 - API, durante el día"| COM["Cuenta del comercio"]
```

1. **Partida 1: acreditación inmediata.** Ocurre en tiempo real mediante el servicio web y **no** forma parte de `ADQRE080`. Debita la cuenta técnica y acredita al comercio.
2. **Partida 2: compensación.** Devuelve a la cuenta técnica los fondos que adelantó el servicio web, a cargo de la cuenta puente. Replica el neto de compras menos devoluciones y la devolución del 8 %.
3. **Partida 3: liquidación por marca.** Compensa la cuenta puente con un único débito a la cuenta de liquidación de la marca (VISA o Master).

Después de las tres partidas, el programa distribuye el neto liquidado entre las cuentas correspondientes. El lote de posteo del archivo nuevo queda con estos movimientos:

| Grupo | Movimiento | Cuenta | Monto |
|---|---|---|---|
| Compensación | Crédito | Cuenta técnica | Neto de la marca (ventas menos devoluciones) |
| Compensación | Débito | Cuenta puente | Neto de la marca |
| Compensación | Crédito | Cuenta técnica | Devolución del 8 % |
| Compensación | Débito | Cuenta puente | Devolución del 8 % |
| Liquidación por marca | Crédito | Cuenta puente | Neto de la marca |
| Liquidación por marca | Crédito | Cuenta puente | Devolución del 8 % |
| Liquidación por marca | Débito | Cuenta de liquidación de la marca | Monto de liquidación de la marca |
| Neto liquidado | Crédito | Control del neto liquidado (`Net.Liq2`) | Neto de la marca |
| Neto liquidado | Débito | Control del neto liquidado (`Net.Liq3`) | Neto de la marca |
| Distribución | Crédito | ISR | Retención del 10 % |
| Distribución | Débito | Devolución del 8 % | Devolución del 8 % |
| Distribución | Crédito | Afiliación propia | Comisión de tarjetas del banco |
| Distribución | Crédito | Afiliación otros bancos | Comisión de tarjetas de otros bancos |

**Monto de liquidación de la marca.** El débito único a la cuenta de la marca se calcula con los totales acumulados de **toda la corrida** (todos los comercios de la marca), considerando solo las ventas (clasificación 01).

> [!NOTE]
> Un lote cuadra cuando la suma de los créditos es igual a la suma de los débitos.

**Códigos de transacción.** Los movimientos usan los códigos `0783` (crédito) y `0784` (débito), y `CCAD` para los créditos a cuentas de cliente. Los códigos específicos de cada concepto se leen del control contable.

### Reglas de negocio

- **Afiliación propia o ajena.** El programa toma los 6 primeros dígitos de la tarjeta (BIN) y los busca en `BINACE`. Si existe, la comisión es del banco (afiliación propia); si no, es de otros bancos.
- **Centro de costo del comercio.** Se toma del catálogo de comercios (`IADQCOM`). Si no es numérico, se usa el centro de costo por defecto `999`.
- **Validación de la cuenta del comercio.** La cuenta debe existir en `TAP002CT` y tener estatus `1` o `6`. De lo contrario, el comercio se marca como inválido.
- **Avance de efectivo.** Se contabiliza con débito y crédito propios al cerrar cada comercio.
- **Débito o crédito.** El sentido de cada movimiento se determina con la tabla `CFP753`: un valor mayor a 5 es débito y 5 o menos es crédito.
- **Validación de totales.** El total registrado del comercio (`ADQ92COM`) se compara contra lo acumulado del detalle antes de cerrar el lote.

### Membresía única de e-commerce

Para las terminales virtuales (identificador que empieza con `E`), el programa cobra la **membresía única** cuando el comercio tiene un cobro en estatus `PENDIENTE` en `ADQCOBRO`.

1. Convierte el monto en dólares a moneda local con la tasa de compra del día (`GLC002`).
2. Valida que la cuenta del comercio exista y esté activa.
3. Aplica el débito y el crédito correspondientes.
4. Cambia el cobro a `PAGADO` y guarda la auditoría en `ADQMEMH` (comercio, terminal, lote, referencia, monto, fecha, usuario y tasa).

### Subrutinas principales

| Subrutina | Función |
|---|---|
| `Credito` y `Debito` | Arman y escriben un movimiento del lote; las usan casi todas las partidas |
| `CrCliVta` y `DbCliVta` | Postean directamente a la cuenta del cliente o comercio |
| `Controles` | Lee `IADQCTL` por `TIPO` y carga las cuentas, centros de costo y códigos de transacción |
| `Totalize` | Acumula montos por clasificación (ventas, avance y devoluciones) |
| `Ver_Cta` | Valida la cuenta del comercio y su estatus |
| `VerFileTrn` y `Acumula` | Clasifican el movimiento como débito o crédito |
| `NuevoLote` y `UpdHdrLote` | Crean y actualizan la cabecera del lote (`POP801`) |
| `VerCcCome` | Obtiene el centro de costo del comercio |
| `VerFecha` y `FecReal` | Obtienen la fecha del núcleo y la fecha real del sistema |
| `CobrosTerminalVrt` y `CobroMemUnicaEcom` | Cobro de membresía única de e-commerce |
| `GuardaLogDeErrores` | Registra errores del programa en `ADQERRLOG` |

Cada movimiento del lote se arma en `POP802`: banco, perfil, número de lote, secuencia, fecha del núcleo, cuenta, centro de costo, código de transacción y monto. **Solo se escribe si el monto es mayor a cero.**

### Archivo viejo

Cuando el archivo es del formato viejo (`H021`), el programa sigue una rama distinta: al cerrar cada comercio compara y debita la afiliación, acredita al comercio y contabiliza los netos de liquidación. Al final de la corrida cobra las membresías únicas de e-commerce pendientes.

## Resultado: los lotes de posteo

Cada archivo procesado genera **dos lotes** con el perfil `ADQ_INTERFAZ`: normalmente el lote 1 corresponde a VISA y el lote 2 a Master.

| Ubicación | Biblioteca | Cabecera | Movimientos |
|---|---|---|---|
| Diario | `BNKPRD01` | `POP801` | `POP802` |
| Histórico | `BNKPRDHI` | `POP801HI` | `POP802HI` |

El lote se crea primero en el diario y más adelante pasa al histórico. Desde la pantalla de control, la opción **L** muestra el lote del archivo: si todavía está en el diario, abre el «Diario de transacción de T/S»; si ya pasó al histórico, muestra el histórico de lotes.

> [!TIP]
> La fecha del lote está en formato juliano (`AAAADDD`) en las cabeceras y en formato `AAAAMMDD` en los movimientos. El log `IADQLOG` guarda la fecha juliana del lote en `AQLFICJ`, que sirve para relacionar el archivo con su lote.

## Modelo de datos

La información del archivo se organiza de forma jerárquica:

```mermaid
flowchart TD
    A["Archivo (00)"] --> E["Entidad (01)"]
    E --> C["Comercio (02)"]
    C --> T["Terminal (03)"]
    T --> L["Lote (04)"]
    L --> D["Detalle (10)"]
    L --> I["Impuestos (13)"]
```

El detalle (`ADQ10DET`) y los impuestos (`ADQ13IMP`) comparten la llave `FILE + FIID + COME + TERM + LOTE + NUMR`, donde `NUMR` es la referencia de la transacción. Todos los archivos están en la biblioteca `BCAH96DTA`.

### Campos principales

| Campo | Archivo | Tamaño | Significado |
|---|---|---|---|
| `A10IMTR` | `ADQ10DET` | 13,2 | Importe de la transacción |
| `A10ICDE` | `ADQ10DET` | 8,2 | Comisión de descuento que paga el comercio |
| `A10IVCD` | `ADQ10DET` | 8,2 | Retención del 10 % del impuesto (ISR) |
| `A10IGCI` | `ADQ10DET` | 8,2 | Devolución del 8 % del impuesto |
| `A10NETD` | `ADQ10DET` | 9,2 | Neto de depósito |
| `A10VCDE`, `A10VCIN`, `A10VCST` | `ADQ10DET` | 4,2 | Tasas (por ejemplo, `0900` equivale a 9 %) |
| `A13IMVE` | `ADQ13IMP` | 12,2 | Importe de venta |
| `A13MIMP` | `ADQ13IMP` | 12,2 | Monto de impuesto (15 %) |
| `A13MOTO` | `ADQ13IMP` | 12,2 | Monto total de liquidación |
| `A13MRIM` | `ADQ13IMP` | 10,2 | Monto de retención de impuestos |

### Otros campos del detalle

| Campo | Significado |
|---|---|
| `A10FIDT` | Entidad emisora (marca del producto) |
| `A10CLAT` | Clasificación de la transacción |
| `A10NCTA` | Cuenta o tarjeta (los 6 primeros dígitos son el BIN) |
| `A10CTPO` | Cuenta posteada |
| `A10CTRE` | Cuenta de rechazo |
| `A10CATC` | Familia del comercio |
| `A10GICO` | Giro o código de categoría del comercio (MCC) |
| `A10STAT` | Estatus de la transacción (`Genera_Lot` cuando ya fue incluida en un lote) |

### Archivos y tablas clave

| Archivo | Contenido |
|---|---|
| `ADQTEMPO` | Entrada plana del archivo recibido (un solo campo) |
| `IADQLOG` | Log de lotes y su estatus (Pendiente o Procesado) |
| `IADQCTL` / `ADQECTL` | Control contable: cuentas, centros de costo y códigos de transacción por concepto (`ADQECTL` con llave `*EC*` para e-commerce) |
| `IADQCOM` | Catálogo de comercios (cuenta de depósito, estatus, centro de costo) |
| `ADQCOBRO` / `ADQMEMH` | Cobros pendientes de membresía única e histórico de auditoría |
| `BINACE` | BIN de tarjetas (afiliación propia frente a otros bancos) |
| `GLC002` | Tasas de cambio |
| `ADQERRLOG` | Log de errores del proceso |
| `ADQANULA` | Transacciones anuladas |
| `ADQREPE` | Transacciones con referencia repetida |
| `TAP001` | Fecha del sistema del núcleo |
| `TAP002CT` | Cuentas de clientes del núcleo |
| `CFP753` | Código de transacción y su naturaleza (débito o crédito) |
| `POP801` / `POP802` | Posteo al núcleo: cabecera de lote y movimientos |
| `POP701` / `POP702` | Archivos donde se integra el lote de la acreditación inmediata |

> [!TIP]
> El estatus de un archivo (Pendiente o Procesado) se consulta en la pantalla de control de adquirencia, que lee el log `IADQLOG`.

