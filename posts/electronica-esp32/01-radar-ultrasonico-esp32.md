---
title: "Laboratorio ESP32 #01: Radar ultrasónico y sensor de proximidad con HC-SR04"
date: "2026-12-05"
category: "Sistemas Embebidos y Hardware"
tags: ["ESP32", "Electrónica", "C++", "Sensores", "Prototipado"]
repo: "https://github.com/Carlespm/esp32-hardware-lab/tree/main/01-radar-ultrasonico"
---

# Laboratorio ESP32 #01: Radar ultrasónico y sensor de proximidad

Arranco una nueva serie práctica en la bitácora dedicada a los **sistemas embebidos y el prototipado electrónico** utilizando un **ESP32 DevKit V1 (30 pines)**. El objetivo no es solo montar circuitos aislados, sino afianzar conceptos de lectura de sensores, adaptación de señales y lógica de control que tienen traslado directo al mundo de la automatización industrial.

Para esta primera entrega he implementado un sistema de detección de distancia en tiempo real (estilo sensor de aparcamiento) utilizando un sensor ultrasónico **HC-SR04**, apoyado por señales acústicas y visuales.

## Lista de materiales (BOM)

* **Microcontrolador:** ESP32 DevKit V1 (30 pines)
* **Sensor:** Módulo ultrasónico HC-SR04
* **Actuadores:** 1× Buzzer activo (5V/3.3V) + 1× LED difuso (5 mm)
* **Componentes pasivos:** 
  * 1× Resistencia de $1\text{ k}\Omega$ y 1× Resistencia de $2\text{ k}\Omega$ (para el divisor de tensión)
  * 1× Resistencia de $220\ \Omega$ (protección del LED)
* **Auxiliar:** Protoboard y cables dupont

## Esquema de conexiones y adaptación de niveles

El punto más crítico de este montaje no es la programación, sino la **compatibilidad eléctrica**. Mientras que el sensor HC-SR04 trabaja con lógica TTL de **5V**, los pines GPIO del ESP32 operan a **3.3V** y no son tolerantes a 5V de forma nativa.

Inyectar los 5V de la señal `ECHO` del sensor directamente al ESP32 acabaría dañando el pin o el microcontrolador. Para solucionarlo, implementamos un **divisor de tensión resistivo** en la línea de retorno:

$$V_{out} = V_{in} \cdot \frac{R_2}{R_1 + R_2} = 5\text{V} \cdot \frac{2\text{ k}\Omega}{1\text{ k}\Omega + 2\text{ k}\Omega} \approx 3.33\text{V}$$

### Tabla de pines (Pinout)

| Componente | Pin del componente | Conexión en ESP32 / Protoboard | Notas técnicas |
| :--- | :--- | :--- | :--- |
| **HC-SR04** | `VCC` | `VIN` (5V) | Alimentación directa desde el bus USB |
| **HC-SR04** | `GND` | `GND` | Masa común |
| **HC-SR04** | `TRIG` | `GPIO 5` | Disparo (3.3V es suficiente para activar el pulso) |
| **HC-SR04** | `ECHO` | Nodo entre $R_1$ ($1\text{ k}\Omega$) y $R_2$ ($2\text{ k}\Omega$) → `GPIO 18` | $R_1$ va a `ECHO`, $R_2$ va a `GND` |
| **LED** | Ánodo (+) | `GPIO 19` (a través de $220\ \Omega$) | Indicador visual de proximidad |
| **Buzzer activo** | Positivo (+) | `GPIO 21` | Alerta acústica intermitente |

## Funcionamiento y lógica de control

El ciclo de trabajo sigue una secuencia determinista:

1. **Disparo:** Se envía un pulso en alto (`HIGH`) de $10\ \mu\text{s}$ por el pin `TRIG` para que el transductor emita una ráfaga de 8 ciclos de ultrasonidos a $40\text{ kHz}$.
2. **Lectura del eco:** Mediante la función `pulseIn()`, medimos el tiempo en microsegundos que tarda en volver la onda reflejada al pin `ECHO`.
3. **Cálculo de distancia:** Sabiendo que la velocidad del sonido en el aire ronda los $343\text{ m/s}$ ($0.0343\text{ cm}/\mu\text{s}$) y que la onda recorre el trayecto de ida y vuelta, aplicamos:

$$\text{Distancia (cm)} = \frac{\text{Tiempo}(\mu\text{s}) \times 0.0343}{2}$$

4. **Respuesta proporcional:** En función de la distancia medida (por debajo de un umbral de seguridad, por ejemplo $30\text{ cm}$), el sistema modula dinámicamente el intervalo de parpadeo del LED y los pitidos del buzzer: cuanto más cerca está el obstáculo, mayor es la frecuencia de aviso.

## Código fuente

El código completo en C++ (Framework Arduino) junto con el diagrama de conexiones detallado se encuentra alojado en mi repositorio de laboratorio:

* 👉 **[Ver código en GitHub: `01-radar-ultrasonico`](https://github.com/Carlespm/esp32-hardware-lab/tree/main/01-radar-ultrasonico)**

## Conclusiones y aprendizajes

* **Protección de entradas digitales:** Antes de conectar cualquier periférico legado o sensor estándar de 5V a un microcontrolador moderno de 3.3V, es obligatorio verificar hojas de datos y acondicionar la señal.
* **Ruido en lecturas:** En distancias muy cortas ($< 2\text{ cm}$) o superficies blandas que absorben el sonido, el HC-SR04 puede devolver lecturas erráticas o tiempos muertos (`timeout`). En futuras iteraciones conviene aplicar un filtro de media móvil o descartar valores fuera de rango.

---
*Próxima parada: control de iluminación direccionable mediante anillo NeoPixel WS2812B y lectura analógica.*