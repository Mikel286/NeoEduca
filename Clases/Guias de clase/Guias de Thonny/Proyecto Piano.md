# Proyecto Piano

## 👋🏻 Presentación

Hola alumno del taller, esta es la guía para aprender con el proyecto **Piano** desarrollado por el profesor Mikel Ania.

Con el, aprenderas sobre la conexión y la programación tanto de motores como de componentes basicos a traves del IDE Thonny con el lenguaje de programación Python.

## 💡 Conociendo los componentes

### Que es un boton

Un switch es un componente electromecánico que permite abrir o cerrar un circuito eléctrico, controlando si la corriente puede circular o no. Es la forma más básica de que una persona interactúe con un circuito: con él decides cuándo algo se enciende, se apaga o comienza a funcionar.

Por dentro tiene dos o más contactos metálicos:

- Cerrado (ON): los contactos se tocan, el circuito se completa y la corriente circula.

- Abierto (OFF): los contactos se separan, el circuito se interrumpe y la corriente no pasa.

Al accionar el switch (mover una palanca, presionar un botón), esos contactos se unen o se separan.

Algunos de los tipos mas usados son los siguientes:


| Tipo | Comportamiento | Uso típico |
|---|---|---|
| **Deslizante o de palanca** | Mantiene su posición (ON/OFF) | Encender o apagar el robot |
| **Pulsador (botón)** | Conduce solo mientras se presiona | Iniciar un desafío, reiniciar |
| **Final de carrera** | Se activa por contacto físico | Detectar choques u obstáculos |

### Conexión de un boton

Para nuestra conexión en el microcontrolador, es importante conocer los siguientes aspectos:

- **GND -> Conexión directa con el boton.**
- **VCC -> Conexión directa con la resistencia**
- **PIN -> Conexión con boton y resistencia.**

Para entender esto mejor, vease la siguiente imagen.

![alt text](assets/Proyecto%20Piano%201.png)

### Probando botones

Para probar el funcionamiento de un boton, utilice el siguiente código:

```python
from machine import Pin
from time import sleep

switch = Pin(0, Pin.IN, Pin.PULL_UP)

while True:
    
    medicion = f"{switch.value()}"
    print(medicion)
    sleep(0.5)
```

### Que es un buzzer

Un buzzer, o zumbador, es un transductor electroacústico que convierte energía eléctrica en sonido, emitiendo un tono agudo continuo o intermitente al recibir corriente. Funciona como alarma o señal de confirmación en dispositivos como electrodomésticos, automóviles y proyectos de electrónica. Dentro de los buzzer, existen dos grandes tipos:

- **Activo**: Incorpora un oscilador interno, por lo que emite sonido automáticamente al aplicarle voltaje directo (DC).

- **Pasivo**:  No tiene oscilador interno; requiere una señal eléctrica de onda cuadrada (frecuencia) para generar diferentes tonos.

En los buzzers o zumbadores, la frecuencia es la magnitud que determina el tono del sonido que emiten.

### Conexión del boton

Para nuestra conexión en el microcontrolador, es importante conocer los siguientes aspectos:

- **GND (Buzzer) --> GND (Microcontrolador)**
- **VCC (Buzzer) --> Pin (Microcontrolador)**

### 💻 Librería `tone.py`

Para este proyecto es necesario que guardes en tu placa rasph berry pi pico el archivo `tone.py` que contiene el siguiente código:

```python

from machine import Pin, PWM
from time import sleep

class Buzzer:
    def __init__(self, pin: int) -> None:
        self.pin = Pin(pin)
        self.buzzer = PWM(self.pin)
    
    def on(self, frecuencia: int=440) -> None:
        self.buzzer.freq(frecuencia)
        self.buzzer.duty_u16(2**15)
        
    def off(self) -> None:
        self.buzzer.duty_u16(0)
        
    def tone(self, frecuencia: int, duracion: float, silencio: float = 0) -> None:
        """
        Reproduce un tono con la frecuencia especificada durante la duración dada,
        seguido de un silencio opcional.
        
        :param frecuencia: Frecuencia del tono en Hz.
        :param duracion: Duración del tono en segundos.
        :param silencio: Duración del silencio entre tonos (por defecto 0).
        """
        self.on(frecuencia)
        sleep(duracion)
        self.off()
        sleep(silencio)
```

### Probando 

Para probar el funcionamiento de un buzzer, utilice el siguiente código:

```python
from tone import Buzzer
from time import sleep

buzzer = Buzzer(5)

buzzer.on()
sleep(0.5)
buzzer.off()
```

## 💻 Código para empezar a probarlo

Una vez instalada la librería `tone.py` y realizada la conexión de los componentes, se empieza a probar el proyecto con el siguiente código:

```python
from tone import Buzzer
from machine import Pin
from time import sleep

buzzer = Buzzer(5)
switch1 = Pin(0, Pin.IN, Pin.PULL_UP)

while True:

    medicion = f"{switch.value()}"
    print(medicion)

    if medicion == "1":
        buzzer.off()
    elif medicion == "0":
        buzzer.on()
    sleep(0.1)
```

## 💻 Desafios del proyecto

Ahora que ya lo tienes todo para empezar es hora de que pongamos a prueba tu propio desempeño con los siguientes ejercicios:

### Ejercicio 1: Emitiendo notas con frecuencias al azar

Tendras que hacer un programa que cada vez que aprieta un boton, este emita sonidos con frecuencia distinta usando el zumbador. Si no sabes por donde empezar, no te preocupes porque te paso el siguiente código incompleto:

```python
from tone import Buzzer
from machine import Pin
from time import sleep
from random import randint

buzzer = Buzzer(5)
switch = Pin(0, Pin.IN, Pin.PULL_UP)

while True:

    medicion = f"{switch.value()}"
    print(medicion)

    if medicion == "1":
        buzzer.off()
    elif medicion == "0":
        frecuencia = # Tienes que colocar algo aqui 👋🏻
        buzzer.on(frecuencia)
        sleep(0.5)
    sleep(0.1)
```

### Ejercicio 2: Piano a dos teclas

Tendras que hacer un programa que permita utilizar dos botones, el cual, sea capaz de cumplir las siguientes condiciones:

- **Al apretar boton izquierdo:** Emitir una frecuencia con *440 (Hz)*.

- **Al apretar boton derecho:** Emitir una frecuencia con *200 (Hz)*.

- **Al apretar ambos botones:** Emitir una frecuencia con *800 (Hz)*.

Si no sabes por donde empezar, te dejo el siguiente código para que te guies:

```python
from tone import Buzzer
from machine import Pin
from time import sleep
from random import randint

buzzer = Buzzer(5)
switch1 = Pin(0, Pin.IN, Pin.PULL_UP)
switch2 = Pin(1, Pin.IN, Pin.PULL_UP)

while True:

    medicion = f"{switch1.value()}{switch2.value()}"
    print(medicion)

    if medicion == "11":
        buzzer.off()
    elif medicion == "10":
        # Tienes que colocar algo aqui 👋🏻
    elif medicion == "01":
        # Tienes que colocar algo aqui 👋🏻
    elif medicion == "00":
        # Tienes que colocar algo aqui 👋🏻
    sleep(0.1)
```