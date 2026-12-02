# 🤖 Esquema de Conexiones de Nordi (ESP32)

## 📺 Pantalla OLED (SSD1306 I2C)

| Pin de la Pantalla | Pin del ESP32 | Función |
| :--- | :--- | :--- |
| **GND** | **GND** | Tierra / Negativo |
| **VCC / VDD** | **3V3** | Alimentación 3.3V |
| **SDA** | **GPIO 21** | Datos I2C |
| **SCL** | **GPIO 22** | Reloj I2C |

## 🎤 Micrófono I2S (INMP441)

| Pin del Micrófono | Pin del ESP32 | Función |
| :--- | :--- | :--- |
| **GND** | **GND** | Tierra |
| **VDD** | **3V3** | Alimentación 3.3V |
| **L/R** | **GND** | Canal izquierdo |
| **WS** | **GPIO 25** | Selección de palabra |
| **SCK** | **GPIO 26** | Reloj de audio |
| **SD** | **GPIO 33** | Datos de entrada de voz |

## 🔊 Altavoz y Amplificador (MAX98357A)

| Pin del Amplificador | Pin del ESP32 | Función |
| :--- | :--- | :--- |
| **GND** | **GND** | Tierra |
| **VIN** | **5V / VIN** | Alimentación 5V |
| **DIN** | **GPIO 12** | Datos de salida de audio |
| **BCLK** | **GPIO 14** | Reloj de bits |
| **LRC** | **GPIO 27** | Reloj izquierdo/derecho |

## 🦾 Servomotor (SG90 / MG90S)

| Cable del Servo | Pin del ESP32 | Función |
| :--- | :--- | :--- |
| **Marrón / Negro** | **GND** | Tierra |
| **Rojo** | **5V / VIN** | Alimentación 5V |
| **Naranja / Amarillo** | **GPIO 13** | Señal PWM de ángulo (0°–180°) |

## 🌈 LED RGB Multicolor (Cátodo común)

| Patilla del LED | Pin del ESP32 | Función |
| :--- | :--- | :--- |
| **Patilla larga (-)** | **GND** | Tierra común |
| **Rojo (R)** | **GPIO 18** | Canal Rojo (con resistencia 220Ω) |
| **Verde (G)** | **GPIO 19** | Canal Verde (con resistencia 220Ω) |
| **Azul (B)** | **GPIO 23** | Canal Azul (con resistencia 220Ω) |

## 🔘 Botones y Extras

| Componente | Pin del ESP32 | Función |
| :--- | :--- | :--- |
| **LED integrado** | **GPIO 2** | Luz azul de estado de la placa |
| **Botón BOOT / Wi-Fi** | **GPIO 0** | Entrar en modo configuración / hablar |
| **Botón táctil** | **GPIO 4** | Mantener pulsado para hablar |
| **Botón activación** | **GPIO 5** | Despertar a Nordi |
| **Lámpara / Relé** | **GPIO 15** | Encender / apagar luz externa |

