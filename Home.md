# WIKI FIBA: Estación de Monitoreo Ambiental

## Introducción

La estación de monitoreo ambiental **FIBA** es una solución tecnológica basada en el sistema en chip **ESP32** para la supervisión de la calidad del aire en tiempo real. Este dispositivo integra una pantalla TFT para la visualización local de datos y utiliza dos sensores de alta precisión:

*   **SPS30 de Sensirion:** Sensor óptico que emplea tecnología láser para la medición precisa de material particulado (**PM₂.₅** y **PM₁₀**), parámetro crítico para la evaluación de la contaminación física del aire.
*   **BME688 de Bosch:** Sensor ambiental integrado con capacidades de inteligencia artificial. Permite la medición de temperatura, humedad relativa, presión barométrica y la detección de Compuestos Orgánicos Volátiles (**VOCs**), proporcionando un análisis integral de las condiciones atmosféricas.

El sistema es gestionado por un microcontrolador **ESP32**, el cual se encarga de la adquisición, procesamiento y transmisión de datos. Además de la interfaz local, el dispositivo cuenta con conectividad WiFi para el envío telemétrico de datos a plataformas IoT (como **Firebase**), facilitando el almacenamiento histórico y el análisis remoto.

> **Nota:** La documentación técnica detallada, esquemas de conexión y el código fuente se encuentran disponibles en este repositorio. La carpeta `fiba` contiene la versión final y estable del firmware.

## Palabras Claves
- Estación de monitoreo
- Calidad del aire
- Sensores de bajo costo
- IoT Ambiental
- ESP32
- PM2.5 / PM10 / VOCs

## Poster
![Poster del Proyecto](https://github.com/josalcedog-cpu/FIBA/blob/main/Copia%20de%20Poster_TPI.pptx.png)

---

## Documentación Técnica y Puesta en Marcha

### Requerimientos del Sistema

#### Hardware
*   **Microcontrolador:** ESP32 (Dev Kit V1 o compatible).
*   **Pantalla:** TFT LCD SPI (Driver **ST7789**, resolución 240x320).
*   **Sensor de Partículas:** Sensirion **SPS30**.
*   **Sensor Ambiental:** Bosch **BME688**.
*   **Actuador:** Zumbador (Buzzer).

#### Software y Librerías
*   **IDE:** Arduino IDE.
*   **Librerías Requeridas:**
    *   `Adafruit_GFX`
    *   `Adafruit_ST7789`
    *   `SensirionI2cSps30`
    *   `Adafruit_BME680`
    *   `Adafruit Unified Sensor`
    *   `Firebase Arduino Client Library for ESP8266 and ESP32`
*   **Procesamiento de Datos:** Python (Opcional).
    *   *Importante:* El archivo de autenticación JSON (`serviceAccountKey.json`) para Firebase debe ubicarse en la carpeta `dataFIBA`.

### Guía de Inicio Rápido: Conexiones

La siguiente tabla detalla el esquema de conexión entre el microcontrolador y los periféricos:

| Componente | Pin Sensor | Pin ESP32 | Función |
| :--- | :--- | :--- | :--- |
| **I2C Bus** | SDA | GPIO 21 | Datos (SPS30 & BME688) |
| | SCL | GPIO 22 | Reloj (SPS30 & BME688) |
| **TFT (SPI)** | MOSI | GPIO 23 | Datos Pantalla |
| | SCLK | GPIO 18 | Reloj Pantalla |
| | CS | GPIO 5 | Chip Select |
| | DC | GPIO 2 | Data/Command |
| | RST | GPIO 15 | Reset |
| **Otros** | Buzzer | GPIO 4 | Alerta Sonora |

---

## Banner
*(Espacio reservado para Banner)*

## Video de Youtube
[Monitor Fiba](https://youtu.be/s9JaFywYBdY)
