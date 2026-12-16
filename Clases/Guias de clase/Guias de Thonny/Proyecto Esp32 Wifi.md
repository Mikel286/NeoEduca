# Proyecto Esp32Wifi

## 👋🏻 Presentación

Hola alumno del taller, esta es la guía para aprender con el proyecto **Esp32 Wifi** desarrollado por el profesor Mikel Ania.

Con el, aprenderas sobre la conexión y la programación del microcontrolador Esp32 y su modulo Wifi incorporado a traves del IDE Thonny con el lenguaje de programación Python.

## 💡 Conociendo los componentes

### Que es un microcontrolador

un programa para leer entradas, tomar decisiones y controlar salidas. Está diseñado para tareas específicas, como encender un LED, leer un sensor o mover un motor.

Qué contiene en un solo chip:

CPU (procesador): ejecuta las instrucciones del programa.
Memoria: guarda el programa (Flash) y los datos mientras funciona (RAM).
Pines de entrada/salida (GPIO): conectan sensores, botones, LEDs, buzzers y motores.
Periféricos integrados: temporizadores, conversores analógico-digital (ADC), PWM, comunicación serial (UART, I2C, SPI) y, en algunos modelos, WiFi y Bluetooth.

Diferencia con un computador: un computador es de propósito general y corre un sistema operativo. Un microcontrolador ejecuta un único programa, consume muy poca energía y es barato.

Algunos de los microcontroladores mas utilizados actualmente son los siguientes:

- ESP32
- Raspberry Pi Pico
- ATmega328P

### Modulo Wifi Esp32

Es el bloque de comunicación inalámbrica integrado en el chip del ESP32. Le permite conectarse a una red WiFi (o crear una propia) para enviar y recibir datos, sin necesidad de un módulo externo. Cumple el estándar IEEE 802.11 b/g/n y trabaja en la banda de 2,4 GHz. No es compatible con redes de 5 GHz.

El modulo wifi esta constituido por los siguientes componentes:

- **Radio (transceptor):** transmite y recibe las señales por la antena.
- **Controlador WiFi (MAC y banda base):** maneja el protocolo 802.11, la autenticación y el cifrado (WPA/WPA2/WPA3).
- **Pila TCP/IP:** se encarga de las direcciones IP y de los protocolos (TCP, UDP, HTTP) que usan los *sockets*.

Los modos de funcionamiento del modulo son los siguientes:

| Modo | Constante en MicroPython | Qué hace |
|---|---|---|
| **Station (STA)** | `network.STA_IF` | El ESP32 se conecta a un router, como un celular. |
| **Access Point (AP)** | `network.AP_IF` | El ESP32 crea su propia red y otros dispositivos se conectan a él. |
| **STA + AP** | Ambas interfaces activas | Funciona como cliente y como punto de acceso a la vez. |

De entre los distintos modos de funcionamiento, usaremos el STA que sigue los siguientes pasos en su funcionamiento:

1. **Activar la interfaz:** se enciende la radio.
2. **Buscar la red:** el ESP32 localiza el SSID indicado.
3. **Autenticarse y asociarse:** envía la clave y negocia el cifrado con el router.
4. **Obtener una IP:** el router le asigna una dirección mediante DHCP.
5. **Comunicarse:** con la IP ya puede abrir *sockets* y atender solicitudes.

### Probando la ESP32

Para probar el funcionamiento de nuestra Esp32 en Thonny, debemos utilizar la siguiente configuración, la cual, instalaremos dentro de la placa:

![alt text](assets/Proyecto%20Esp32%20Wifi%201.png)

Junto a esta configuración, usaremos el siguiente código que nos mostrará si funciona adecuademante:

```python
from machine import Pin
from time import sleep

led = Pin(2, Pin.OUT)  # GPIO2: LED integrado en muchas placas

while True:
    print("Cambiando estado")
    led.value(not led.value())  # invierte el estado
    sleep(0.5)
```

### Probando la conexión Wifi

Para probar el funcionamiento de conexión wifi del modulo incorporado en la Esp32, utiliza el siguiente código:

```python
import network
from time import sleep

SSID = "NOMBRE_DE_TU_RED"
PASSWORD = "TU_CLAVE"

wlan = network.WLAN(network.STA_IF)  # modo estación
wlan.active(True)                    # enciende la interfaz WiFi
wlan.connect(SSID, PASSWORD)         # inicia la conexión

intentos = 0
while not wlan.isconnected() and intentos < 20:
    print("Conectando...")
    sleep(1)
    intentos += 1

if wlan.isconnected():
    print("Conectado. IP:", wlan.ifconfig()[0])
else:
    print("No se pudo conectar")
```

En este código, es importante cambiar el SSID por el nombre de la red y la PASSWORD por la contraseña de la red.

## 💻 Código para empezar a probarlo

Una vez comprobado el correcto funcionamiento del microcontrolador, se procede con el el código del proyecto, el cual, se separa en los siguientes archivos:

- **Archivo Python (`servidor_wifi.py`)** que contiene la clase para realizar la conexión web.

- **Archivo HTML (`index.html`)** que contiene el sitio web.

- **Archivo CSS (`style.css`)** que contiene el estilo de la pagina.

### Código `servidor_wifi.py`

```python
import network, socket
from time import sleep
from machine import Pin

class Esp32Wifi:
    """Clase base: WiFi + servidor + rutas generales."""

    def __init__(self, ssid, password, puerto=80):
        self.ssid = ssid
        self.password = password
        self.puerto = puerto
        self.wlan = network.WLAN(network.STA_IF)
        self.servidor = None

        # Solo rutas generales; las hijas agregan las suyas
        self.rutas = {
            "/": self.pagina_inicio,
            "/style.css": self.estilos,
        }

    def conectar(self, intentos=20):
        self.wlan.active(False)
        sleep(1)
        self.wlan.active(True)
        sleep(1)
        self.wlan.disconnect()
        self.wlan.connect(self.ssid, self.password)

        while not self.wlan.isconnected() and intentos > 0:
            sleep(1)
            intentos -= 1

        if not self.wlan.isconnected():
            raise OSError("No se pudo conectar a la red")
        print("IP:", self.wlan.ifconfig()[0])

    def _leer(self, archivo):
        with open(archivo) as f:
            return f.read()

    def _responder(self, cliente, contenido, tipo="text/html", estado="200 OK"):
        cliente.send("HTTP/1.1 " + estado + "\r\nContent-Type: " + tipo + "\r\n\r\n")
        cliente.send(contenido)

    def pagina_inicio(self, cliente):
        self._responder(cliente, self._leer("index.html"))

    def estilos(self, cliente):
        self._responder(cliente, self._leer("style.css"), "text/css")

    def _atender(self, cliente):
        peticion = cliente.recv(1024).decode()
        partes = peticion.split(" ")
        ruta = partes[1] if len(partes) > 1 else "/"

        accion = self.rutas.get(ruta)
        if accion:
            accion(cliente)
        else:
            self._responder(cliente, "No encontrado", estado="404 Not Found")

    def iniciar_servidor(self):
        self.servidor = socket.socket()
        self.servidor.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
        self.servidor.bind(("", self.puerto))
        self.servidor.listen(1)

        while True:
            cliente, _ = self.servidor.accept()
            try:
                self._atender(cliente)
            finally:
                cliente.close()

class ControladorLeds(Esp32Wifi):

    def __init__(self, ssid, password, puerto=80):
        super().__init__(ssid, password, puerto)   
        
        self.led_izq = Pin(2, Pin.OUT)
        self.led_cen = Pin(4, Pin.OUT)
        self.led_der = Pin(5, Pin.OUT)
        
        self.rutas.update({
            "/on-ledIzq":  lambda cliente: self.cambiar_led(cliente, self.led_izq, 1),
            "/on-ledCen":  lambda cliente: self.cambiar_led(cliente, self.led_cen, 1),
            "/on-ledDer":  lambda cliente: self.cambiar_led(cliente, self.led_der, 1),
            "/off-ledIzq": lambda cliente: self.cambiar_led(cliente, self.led_izq, 0),
            "/off-ledCen": lambda cliente: self.cambiar_led(cliente, self.led_cen, 0),
            "/off-ledDer": lambda cliente: self.cambiar_led(cliente, self.led_der, 0),
        })

    def cambiar_led(self, cliente, led, valor):
        led.value(valor)
        self.pagina_inicio(cliente)
```

### Código `index.html`

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <meta name="description" content="Panel de control de LEDs para ESP32">
    <title>ESP32 Controller</title>
    <link rel="stylesheet" href="/style.css">
</head>
<body>
    <main>
        <h1>ESP32 Controller</h1>

        <section class="vbox">
            <h2>Control de LEDs</h2>

            <div class="hbox">
                <a class="btn" href="/on-ledIzq">Encender izquierdo</a>
                <a class="btn" href="/on-ledCen">Encender central</a>
                <a class="btn" href="/on-ledDer">Encender derecho</a>
            </div>

            <div class="hbox">
                <a class="btn btn-off" href="/off-ledIzq">Apagar izquierdo</a>
                <a class="btn btn-off" href="/off-ledCen">Apagar central</a>
                <a class="btn btn-off" href="/off-ledDer">Apagar derecho</a>
            </div>
        </section>
    </main>
</body>
</html>
```

### Código `style.css`

```css
:root {
    --fondo: #fafafa;
    --texto: #1a1a1a;
    --tarjeta: #ffffff;
    --borde: #e2e2e2;
    --acento: #1a1a1a;
}

@media (prefers-color-scheme: dark) {
    :root {
        --fondo: #121212;
        --texto: #eeeeee;
        --tarjeta: #1c1c1c;
        --borde: #333333;
        --acento: #eeeeee;
    }
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 2rem 1rem;
    font-family: system-ui, sans-serif;
    background: var(--fondo);
    color: var(--texto);
}

main {
    max-width: 640px;
    margin: 0 auto;
}

h1 {
    font-size: 1.5rem;
    font-weight: 600;
    text-align: center;
    margin-bottom: 2rem;
}

h2 {
    font-size: 1rem;
    font-weight: 500;
    margin: 0 0 1rem;
}

.vbox {
    background: var(--tarjeta);
    border: 1px solid var(--borde);
    border-radius: 12px;
    padding: 1.5rem;
}

.hbox {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin-bottom: 0.75rem;
}

.btn {
    flex: 1 1 150px;
    padding: 0.75rem 1rem;
    text-align: center;
    text-decoration: none;
    font-size: 0.9rem;
    color: var(--fondo);
    background: var(--acento);
    border: 1px solid var(--acento);
    border-radius: 8px;
    transition: opacity 0.15s;
}

.btn:hover {
    opacity: 0.8;
}

.btn-off {
    color: var(--texto);
    background: transparent;
    border-color: var(--borde);
}
```