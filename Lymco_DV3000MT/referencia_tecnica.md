# Lymco DV-3000MT — Documentación Técnica y Referencia

Documentación guardada para diagnóstico, mantenimiento preventivo y resolución de problemas de la máquina **LYMCO DV-3000MT (Vertical Turning Center, SN: A001-0072)**.

## Archivos originales

- [Lymco_DV3000MT_Maintenance_Manual.pdf](manuales/Lymco_DV3000MT_Maintenance_Manual.pdf) — Manual de Mantenimiento (15 páginas, numeración interna C-1 a C-14).
- [Lymco_DV3000MT_Assembly_Manual_V2.1.pdf](manuales/Lymco_DV3000MT_Assembly_Manual_V2.1.pdf) — Manual de Ensamblaje V2.1 (14 páginas, planos e instrucciones paso a paso).

---

## 1. Resumen del Manual de Mantenimiento

### Seguridad y bloqueo eléctrico (Sección 1, C-1 a C-5)
- Realizar el mantenimiento con la máquina en **POWER OFF** y el disyuntor principal apagado siempre que no se requiera energía durante la tarea.
- Colocar señalización **"UNDER INSPECTION"** en el interruptor principal.
- No usar objetos metálicos (anillos, relojes, collares, gafas metálicas), usar calzado y guantes aislantes en área seca.
- Prohibido puentear fusibles/disyuntores, alterar protecciones de sobrecarga, sensores de proximidad, límites de carrera, dogs o circuitos de enclavamiento (`interlocks`).
- No operar la máquina si faltan cubiertas de seguridad o guardapolvos.
- Bloqueo de seguridad **D4NL-1DFA-B SAFETY**: se abre girando la llave (destornillador) en sentido horario (`CW`).
- Electricidad: verificar buena puesta a tierra; antes de cambiar fusibles apagar máquina y usar especificación correcta; ante corte de energía (`power failure`) apagar el disyuntor principal de inmediato; si se modifican parámetros eléctricos inevitablemente, anotar primero los valores originales.
- Rango de temperatura de almacenamiento/transporte del equipo eléctrico: `-25 °C` a `55 °C` (picos de hasta `+70 °C` por un máximo de 24 h).

### Mantenimiento periódico (Sección 6, C-7 a C-9)
- **Diario (6.1)**:
  - Filtro de aire: revisar nivel y drenar agua (también en conjunto de tres puntos).
  - Presión de aire: mantener **por encima de 6 bar (6 kg/cm²)**.
  - Niveles de aceite: guías (`sideway`), conjunto de tres puntos y lubricación del husillo (`spindle`).
  - Refrigerante (`coolant`): revisar nivel (el indicador corresponde a *durante operación*) y proporción correcta.
  - Bloqueos de seguridad (cerramiento, puerta, equipo eléctrico).
  - Fugas de fluido o aire.
  - Soplado de aire en cabezal del husillo presionando botón de desamarre **sin herramienta en el husillo**.
  - Limpieza: mesa y cubierta (con aceite de motor), brazo ATC, herramienta/cono/pull stud, interruptores límite/proximidad/dogs, virutas (con guantes).
- **Semanal (6.2)**:
  - Ruidos anormales en husillo (distintas velocidades), husillos de bolas (`ballscrews`) y rotación del ATC.
  - Estado de cables eléctricos externos y mangueras de aire.
  - Presión del filtro de aire (> 6 bar).
  - Suavidad de amarre/desamarre en barra de tiro (`tool draw bar`).
  - Funcionamiento del motor de refrigerante.
  - Limpieza del filtro de aire en intercambiador de calor o ventilador del gabinete eléctrico.
- **Mensual (6.3)**:
  - Lubricación en guías de ejes X, Y, Z.
  - Limpieza de alojamientos (`pots`) del almacén de herramientas.
  - Revisión de interruptores de límite, sensores de proximidad y dogs.
  - Limpieza/estado de etiquetas.
- **Cada 3 meses (6.4)**:
  - Limpiar filtro de aceite de bomba de lubricación y tanque de aceite.
  - Revisar cadena de soporte de contrapesos (`balance weights`); engrasar con brocha o reemplazar sosteniendo firmemente el contrapeso.
- **Semestral / Half-Yearly (6.5)**:
  - Cambiar aceite de lubricación en guías, sistema neumático y cabezal del husillo.
  - Revisar servomotores de ejes, motor del husillo, bomba de refrigerante y motor de extractor de virutas.
  - Revisar limpiadores de guías (`slide way wipers`).
  - Limpiar componentes eléctricos en gabinete (con circuito principal apagado) y revisar relés internos.
  - Revisar y ajustar nivelación de la máquina y regleta cónica (`taper gip`) de guías.
  - Revisar holgura (`backlash`) de ejes (**solo por distribuidor/dealer**).
  - Limpiar tanque de lubricación; revisar interruptores de límite de ejes y ATC, fuerza de tracción en `tool draw bar`, acción del cilindro del ATC, eslabón de contrapeso y lubricación de guías/husillos de bolas.
- **Anual (6.6)**:
  - Verificar precisión de la máquina y uniones del sistema de lubricación.

### Especificaciones de aceites y capacidades (Sección 6.7, C-10)

| # | Punto de lubricación | Período de revisión | Método | Capacidad | Aceite / Grado especificado (según manual) | Intervalo de cambio |
|---|---|---|---|---|---|---|
| 1 | Air regulator | Diario | Llenar hasta límite superior del indicador | 0.1 L | ISO VG10 / SAE 10: Mobil Velocite Oil No.6, Shell Tellus Oil C10, Castrol Hyspin AWS 10 | Según consumo |
| 2 | 2# Spindle oil cooler | Diario | Después de la operación de reemplazo | 18 L | ISO VG46 / SAE 20: Mobil DTE 25, Shell Tellus 46, Esso Nuto (Unto) H46, AWS 46 | 2000 h |
| 3 | ATC Mechanism | 90 días | Llenar hasta límite superior del indicador | 2 L | Mobil 632 | 2700 h |
| 4 | Automatic lubricating unit | Cuando suena alarma | Llenar hasta límite superior del indicador | 20 L | Mobil Vactra 2, Shell 68, Tonna (Tonnat) 68 | Según consumo |
| 5 | Cutting Coolant | Según necesidad | Aceite específico según material (acero, cobre, aleaciones, etc.) | 900 L | Mobil MET735/MET457, Shell Galia D/Macron 32, Esso DRT45/DRT44, Castrol Hysol GS / Soluble Oil | Según uso |
| 6 | Hydraulic tank | Diario | Llenar hasta límite superior del indicador | 265 L | ISO VG46 / SAE 20: Mobil DTE 25, Shell Tellus 46, Esso Nuto (Unto) H46, Castrol Hyspin AWS 46 | 2500 h |
| 7 | C.T.S unit | Diario | Llenar hasta límite superior del indicador | 900 L | Soluble Oil | Según uso |
| 8 | 1# Spindle oil cooler | Diario | Llenar hasta límite superior del indicador | 300 L | ISO VG46 / SAE 20: Mobil DTE 25, Shell Tellus 46, Esso Nuto (Unto) H46, AWS 46 | 2000 h |

*(Nota: En C-11 y C-12 se encuentran las tablas comparativas de viscosidad y equivalencias entre marcas Mobil, Shell, Esso, Caltex, BP y Sun).*

### Ajuste de aceite de guías (`Slide-Way Oil`, C-14)
- Rango de salida de la bomba de lubricación: `3~6 cc/ciclo`. **No ajustar por debajo de `4 cc/ciclo`**.
- Usar únicamente el lubricante indicado para guías (sin sustitutos).
- Limpiar el filtro de aceite (5) en el tanque cada 6 meses.

---

## 2. Resumen del Manual de Ensamblaje (V2.1)

- **Reglas generales (Pág. 2)**:
  - Verificar los pasadores de posicionamiento (`shot pin`) en cada superficie de unión; deben coincidir.
  - Mantener la nivelación en cada etapa del ensamblaje.
- **Secuencia y tolerancias clave**:
  1. **Base y mesa (Pág. 3)**: Dos niveles perpendiculares en el centro de la mesa; ajustar perno de cimentación `G` hasta que el **error combinado no supere `0.04 mm`** (lectura `0.02`). Luego apretar perno `H` del crossrail.
  2. **Columnas - Eje X (Pág. 4)**: Dos niveles magnéticos en caras exteriores (izq./der.) de ambas columnas; **tolerancia combinada de paralelismo: `0.04 mm`**.
  3. **Columnas - Eje Y (Pág. 5)**: Dos niveles magnéticos cuadrados en caras frontales de ambas columnas; **paralelismo y rectitud combinados: `0.04 mm`**.
  4. **Conector de columnas (Pág. 6)**: Unir entre columnas y montar regletas (`gib`) siguiendo la secuencia `1` y `2`.
  5. **Crossrail (Pág. 7)**: Montar sobre columnas y nivelar (`0.02` indicado). *Requiere personal capacitado en fábrica*.
  6. **Cubierta superior (Pág. 8)** y **Panel del operador (Pág. 9)**.
  7. **Gabinete eléctrico (Pág. 10)**: Precaución extrema con cables expuestos durante el montaje en la columna.
  8. **Almacén ATC (Pág. 11)**: Ubicar junto a la columna derecha (mirando de frente). **No atornillar al piso hasta verificar toda la geometría de la máquina**.
  9. **Chapado trasero (Pág. 12)**, **Chapado frontal de mesa (Pág. 13)** y **Transportador de virutas en parte inferior izquierda (Pág. 14)**.
