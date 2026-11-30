README
 · MD


# Simulador de Sistemas Trifásicos
 
Herramienta web interactiva para analizar sistemas trifásicos, del curso **Circuitos Eléctricos II**.
 
🔗 **Demo en línea:** https://daycalderon05-beep.github.io/simulador_sistema_trifasico/
 
---
 
## Información del proyecto
 
| | |
|---|---|
| **Curso** | Circuitos Eléctricos II |
| **Proyecto** | Proyecto 2: Simulador de sistemas trifásicos |
| **Profesor** | Carlos López Campos |
| **Fecha** | 30 de noviembre de 2026 |
 
## Integrantes
 
- Dayana Calderón Ballestero
- Valery Delgado Delgado
- Ariana Monge Brenes
- Valentina Paredes León
---
 
## ¿Qué hace el simulador?
 
El simulador se divide en cuatro módulos:
 
### 1. Balance de fuentes trifásicas
- Permite elegir la secuencia de fases: **ABC (positiva)** o **ACB (negativa)**.
- Calcula y sincroniza los voltajes de fase (V<sub>F</sub>) y de línea (V<sub>L</sub> = √3 · V<sub>F</sub>) con sus desfases correspondientes.
- Dibuja los **diagramas fasoriales** de fase y de línea.
- Valor por defecto: 120 V ∠ 0°.
### 2. Transformación de cargas Δ ↔ Y
- Convierte entre carga en **estrella (Y)** y **delta (Δ)**.
- Acepta impedancias en forma **polar** (Z ∠ θ) o **rectangular** (R + jX).
- Muestra el resultado en ambas formas y maneja casos especiales (ramas abiertas, impedancias en cero).
Fórmulas utilizadas:
 
```
Y → Δ:   Z1 = (Za·Zb + Zb·Zc + Zc·Za) / Zb
         Z2 = (Za·Zb + Zb·Zc + Zc·Za) / Za
         Z3 = (Za·Zb + Zb·Zc + Zc·Za) / Zc
 
Δ → Y:   Za = (Z1·Z3) / (Z1 + Z2 + Z3)
         Zb = (Z2·Z3) / (Z1 + Z2 + Z3)
         Zc = (Z1·Z2) / (Z1 + Z2 + Z3)
```
 
### 3. Análisis de circuitos trifásicos
Soporta cuatro configuraciones:
 
| # | Configuración | Método |
|---|---|---|
| 1 | Fuente Y – Carga Δ | Voltajes de línea sobre cada rama; I<sub>A</sub> = I<sub>AB</sub> − I<sub>CA</sub>, etc. |
| 2 | Fuente Y – Carga Y desbalanceada, sin neutro |Se realiza trasformacion Y-Δ, se utiliza receta 1|
| 3 | Fuente Y – Carga Y balanceada (neutro virtual) | Análisis por fase; requiere fuente balanceada |
| 4 | Fuente Y – Carga Y con neutro (4 hilos) | Corrientes por fase y corriente de retorno I<sub>N</sub> = I<sub>A</sub> + I<sub>B</sub> + I<sub>C</sub> |
 
Para cada caso se obtienen:
- Corrientes de línea y de fase en forma polar y rectangular.
- **Potencia compleja** por rama: S = V · I\* (P en W, Q en VAR).
- Totales del sistema: **P, Q, |S| y factor de potencia** (indicando si es en atraso o en adelanto).
Además, se puede cargar directamente los voltajes del módulo 1 o auto-desfasar las fuentes a partir de V<sub>an</sub>.
 
### 4. Esquema eléctrico simulado
Genera un diagrama del circuito (fuente, líneas, cargas y neutro) con los valores calculados.

 
*Proyecto académico desarrollado para el curso Circuitos Eléctricos II.*
