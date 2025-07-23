## Diagrama de flujo sobre las diferentes tareas que realiza el proyecto
<img width="356" height="800" alt="Diagrama de tareas drawio" src="https://github.com/user-attachments/assets/c23693e1-60fd-428f-9eeb-e103d848b2d5" />

## Código sobre las diferentes pruebas unitarias
### Ultrasonido
Sensor Ultrasónico HC-SR04 - Prueba Simple
MicroPython ESP32

Conexiones:
HC-SR04    ESP32

VCC     -> 3.3V o 5V

GND     -> GND

Trig    -> GPIO 5

Echo    -> GPIO 18
      
```python
from machine import Pin, time_pulse_us

import time

# Configurar pines
trig = Pin(5, Pin.OUT)
echo = Pin(18, Pin.IN)

def medir_distancia():
    # Pulso trigger
     
trig.off()
time.sleep_us(2)
trig.on()
time.sleep_us(10)
trig.off()
    # Medir tiempo echo

    try:
        duration = time_pulse_us(echo, 1, 30000)
        if duration > 0:
            distance = (duration * 0.034) / 2
            return distance
        else:
            return None
    except:
        return None

print("=== SENSOR ULTRASONICO HC-SR04 ===")
print("Midiendo distancia continuamente...")
print("Presiona Ctrl+C para salir\n")

try:
    while True:
        distancia = medir_distancia()
        if distancia is not None:
            print(f"Distancia: {distancia:.1f} cm")
        else:
            print("ERROR: Sin lectura")
         
        time.sleep(0.5)
         
except KeyboardInterrupt:
    print("\nMedición terminada")
```

Código extraído de internet el cual realiza mediciones constantes de la distancia utilizando el sensor de ultrasonido y las imprime en la consola del intérprete, se hace necesario afectar las mediciones del sensor y revisar que el código detecte estos cambios. 	El código finaliza al interrumpir con el teclado.

### Buzzer
Buzzer Pasivo - Prueba Simple

MicroPython ESP32

Conexiones:
Buzzer     ESP32

GND   -> GND  

Signal  -> GPIO 4

```python
from machine import Pin, PWM
import time

# Configurar buzzer
buzzer = PWM(Pin(4))

def tocar_tono(frecuencia, duracion):
    buzzer.freq(frecuencia)
    buzzer.duty_u16(32768)  # 50% duty cycle
    time.sleep(duracion)
    buzzer.duty_u16(0)      # Apagar

print("=== BUZZER PASIVO ===")
print("Tocando tonos de prueba...")

# Tocar 3 tonos diferentes
tonos = [500, 1000, 1500]  # Hz

for i, freq in enumerate(tonos):
    print(f"Tono {i+1}: {freq} Hz")
    tocar_tono(freq, 1)
    time.sleep(0.5)

print("Prueba completada")
buzzer.deinit()

"""
INTERPRETACIÓN DE RESULTADOS:

Buzzer:
✓ Funciona: Escuchas 3 tonos diferentes
✗ No funciona: Silencio total"""
```
Código extraído de internet que emite 3 pulsos sonoros a través de un buzzer pasivo que nos permiten identificar su correcto funcionamiento.

### Otras pruebas
Para las pruebas de los demás componentes no fue necesario el uso de código pues para el motor, transistores, regulador y pulsador no es necesario la implementación de código para comprobar su funcionamiento.
## Código explicado sobre el cómo interactúa con otras interfaces
```python
from machine import Pin, PWM, time_pulse_us
import time
from time import sleep  
# Pines
TRIG = Pin(32, Pin.OUT)
ECHO = Pin(33, Pin.IN)
BUZZER = PWM(Pin(13), freq=1000, duty=0)
MOTOR = PWM(Pin(27), freq=1000, duty=0)
BUTTON = Pin(5, Pin.IN, Pin.PULL_UP)
# Estado del sistema
sistema_encendido = False 
# Función para medir la distancia
def medir_distancia():
    """Mide la distancia en cm"""
    # Pulso de trigger
    TRIG.off()
    time.sleep_us(2)
    TRIG.on()
    time.sleep_us(10)
    TRIG.off()
    
    # Medir tiempo de respuesta
    try:
        duration = time_pulse_us(ECHO, 1, 30000)
        if duration < 0:
            return None  # Timeout
        
        # Calcular distancia (velocidad sonido = 343 m/s)
        distance = (duration * 0.034) / 2
        return distance
    except:
        return None
# Función para leer el botón con debounce
def leer_boton():
    """Lee el estado del botón y cambia el estado del sistema"""
    global sistema_encendido
    
    # Si el botón está presionado (valor 0 porque usa PULL_UP)
    if BUTTON.value() == 0:
        if not sistema_encendido:
            sistema_encendido = True
            print("=== Sistema ACTIVADO ===")
        sleep(0.05)  # Debounce simple
    else:
        if sistema_encendido:
            sistema_encendido = False
            print("=== Sistema DESACTIVADO ===")
            # Apagar salidas cuando se desactiva
            BUZZER.duty(0)
            MOTOR.duty(0)
def actualizar_salida(distancia):

    if distancia is None:
        print("Error: Lectura de sensor inválida")
        BUZZER.duty(0)
        MOTOR.duty(0)
        return
    
    if distancia < 50:  # Cerquita
        BUZZER.duty(512)
        BUZZER.freq(2000)  # Frecuencia alta
        MOTOR.duty(800)    # Vibración fuerte
    elif distancia < 130:  # Medio- medio
        BUZZER.duty(256)
        BUZZER.freq(1000)  # Frecuencia media
        MOTOR.duty(400)    # Vibración media
    else:  # Muy lejos
        BUZZER.duty(0)
        MOTOR.duty(0)    # Vibración suave
# Bucle principal
while True:
    # Leer el estado del botón
    leer_boton()
    
    if sistema_encendido:
        distancia = medir_distancia()
        print("Distancia: ", distancia)
        actualizar_salida(distancia)
    else:
        # Asegurar que las salidas estén apagadas cuando el sistema está inactivo
        BUZZER.duty(0)
        MOTOR.duty(0)
    
    sleep(0.1)
```

En el código se asignan los pines con los que la tarjeta se conecta con los componentes por medio de la placa, además, hay 3 funciones que se encuentran `resaltadas `y las cuales son las diferentes formas en las que el sistema interactúa con las interfases
* `medir_distancia():` Esta función utiliza el sensor de ultrasonido para medir la distancia enviando pulsos de sonido y contando el tiempo de regreso, utilizando la velocidad del sonido para calcular y devolver la distancia.
* `leer_boton():` Esta función detecta la pulsación del botón y devuelve un booleano que permite saber cuando el usuario necesita que se realice el proceso de medición y alerta.
* `actualizar_salida(distancia):` Esta función toma la distancia detectada y actualiza las salidas de acuerdo a esta, indicando así en qué rango de distancia se encuentra el objeto detectado.



