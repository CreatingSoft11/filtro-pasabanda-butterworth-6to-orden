# Filtro Activo Pasabanda Butterworth de 6.º Orden (300 Hz – 3400 Hz)

Diseño, simulación, fabricación en PCB y caracterización experimental de un filtro analógico pasabanda Butterworth de sexto orden con sintonía escalonada, implementado con topología de **Realimentación Múltiple (MFB)** y un único circuito integrado **TL074**.

Proyecto desarrollado para la asignatura *Teoría de Circuitos 2* — Ingeniería Electrónica, Universidad Nacional de Moreno (UNM).

---

## Especificaciones de Diseño

| Parámetro | Especificación |
| :--- | :--- |
| **Aproximación / Orden** | Butterworth, pasabanda de 6.º orden |
| **Frecuencia de corte inferior ($f_{cL}$)** | 300 Hz |
| **Frecuencia de corte superior ($f_{cH}$)** | 3400 Hz |
| **Frecuencia central geométrica ($f_0$)** | 1010 Hz |
| **Ancho de banda ($BW$)** | 3100 Hz |
| **Alimentación** | $\pm 12\text{ V}$ |
| **Tensión máxima (Entrada / Salida)** | $1\text{ V}_{pp}$ / $10\text{ V}_{pp}$ |
| **Tolerancias objetivo** | $\pm 1\text{ dB}$ en amplitud · $\pm 2\%$ en frecuencia |
| **Dimensiones PCB** | FR4, $8\text{ cm} \times 4\text{ cm}$, conector normalizado de 8 pines |

---

## Arquitectura del Circuito

El filtro se sintetizó a partir de un prototipo pasabajos Butterworth de 3.º orden mediante transformación pasabanda, factorizando la transferencia en **tres celdas activas de 2.º orden en cascada** (sintonía escalonada) más una cuarta etapa compensadora/inversora, integradas en un único encapsulado **TL074 (DIP-14)**:

| Etapa | Función | $f_{0i}$ teórica | Factor $Q_i$ | Ganancia $K_i$ |
| :---: | :--- | :---: | :---: | :---: |
| **1** | Sintonía inferior (MFB) | 310,4 Hz | 1,160 | 2,00 |
| **2** | Sintonía central (MFB) | 1010,0 Hz | 0,326 | 0,15 |
| **3** | Sintonía superior (MFB) | 3285,6 Hz | 1,160 | 2,00 |

Se eligió la topología **MFB** por sobre Sallen-Key debido a su menor sensibilidad paramétrica frente a tolerancias comerciales, su facilidad de ajuste independiente de $f_0$ y su estabilidad en cascada.

![Esquema del circuito en LTspice](docs/images/esquema_ltspice.png)

---

## Simulaciones en LTspice

En la carpeta `simulations/` se incluyen dos modelos ejecutables en **LTspice**:
1. **`filtro_mfb_ac_nominal.asc`**: Barrido en frecuencia AC (`10 Hz` a `100 kHz`, 1000 puntos/década) con valores normalizados y resistencias de sintonía.
2. **`filtro_mfb_montecarlo_tran.asc`**: Simulación transitoria con análisis de tolerancias **Monte Carlo** ($\pm 1\%$ en resistores, $\pm 5\%$ en capacitores), impedancia de fuente de $50\ \Omega$ y carga equivalente de sonda de osciloscopio ($1\text{ M}\Omega \parallel 150\text{ pF}$).

---

## Implementación en PCB y Calibración

La placa fue diseñada en **KiCad** priorizando un plano de masa en la capa inferior, capacitores de desacoplamiento junto a los pines de alimentación del TL074, separación física entre pistas de entrada y salida, y acceso vertical limpio a los presets multivuelta.

![Montaje físico e identificación de etapas](docs/images/pcb_etapas.png)

Durante el ensayo en banco de pruebas, la dispersión real de los capacitores desplazó inicialmente las frecuencias de corte ($960\text{ mV}_{pp}$ en 300 Hz y $860\text{ mV}_{pp}$ en 3400 Hz). Se aplicó una calibración empírica modificando resistencias fijas en las ramas de derivación a masa y ajustando iterativamente los presets hasta nivelar ambos cortes en $-3\text{ dB}$ ($704\text{ mV}_{pp}$ para $V_{in} = 1\text{ V}_{pp}$).

---

## Resultados Experimentales

**Instrumental utilizado:** Fuente simétrica Protomax HY3003D-3 ($\pm 12\text{ V}$), generador de funciones GW INSTEK SFG-1013 y osciloscopio GW INSTEK GDS-1052-U.

| Parámetro | Objetivo | Medido | Error | Estado |
| :--- | :---: | :---: | :---: | :---: |
| **$f_{cL}$ (-3 dB)** | 300 Hz | 306 Hz | 2,0% | Cumple |
| **$f_{cH}$ (-3 dB)** | 3400 Hz | 3400 Hz | 0,0% | Cumple |
| **Desvío máx. en banda de paso** | $\le 1,00\text{ dB}$ | $+0,91\text{ dB}$ | — | Cumple |

![Comparativa respuesta en frecuencia teórica vs. experimental](docs/images/bode_experimental.png)

El desarrollo analítico completo, tablas de mediciones y capturas de osciloscopio se encuentran en [`docs/Informe_Final_TC2.pdf`](docs/Informe_Final_TC2.pdf).

---

## Autores

* **Agustín Lautaro García**
* Nehuén Castro
* Nicolás Paredes