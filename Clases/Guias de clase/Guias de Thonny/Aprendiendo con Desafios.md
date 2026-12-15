# Aprendiendo con Desafíos

*Guía de refuerzo para los talleres de robótica*

## 👋🏻 Presentación

¡Hola! Esta guía sirve para reforzar todo lo que has aprendido en los talleres. A través de tres retos, pondrás a prueba los contenidos desde otro ángulo: tendrás que combinar motores, LEDs, buzzer y sensores, y decidir tú mismo cómo resolver cada problema.

**Antes de empezar, recuerda:**

- Probar el código en pequeños pasos. Es mejor verificar un movimiento a la vez que escribir todo y buscar el error después.
- Anotar los tiempos que funcionan (por ejemplo, cuántos segundos necesita tu robot para avanzar 30 cm).
- Que equivocarse es parte del reto. Cada ajuste te enseña algo sobre tu robot.

## Resumen de los desafíos

| Desafío | Tema | Componentes | Programación |
| --- | --- | --- | --- |
| 1. Tablero | Ejercicio de memoria | Servomotores, LEDs, buzzer | Funciones y ciclos (opcional) |
| 2. Rampa | Tracción y diseño | Servomotores, diseño 3D | No requiere |
| 3. Seguidor de líneas | Ejercicio de contador | Servomotores, sensor QTI, LEDs, buzzer | Condicionales, variables y ciclos |

---

## Desafío 1: Tablero (ejercicio de memoria)

### Contenidos del desafío

- **Componentes de robótica:** servomotores, LEDs y buzzer.
- **Programación:** funciones y ciclos (opcionales, pero muy recomendados).

### Objetivo

Hacer que tu robot recorra el tablero de un punto A a un punto B **de memoria**, es decir, siguiendo una secuencia de instrucciones que tú programaste de antemano.

### Reglas

1. No se puede usar ningún tipo de sensor.
2. Los movimientos deben ser en línea recta.

### ¿Qué significa "de memoria"?

Tu robot no "ve" el tablero: solo repite una lista de acciones que tú le diste. Por eso, si el robot se desvía un poco, el error se acumula. Una buena estrategia es dividir el recorrido en tramos cortos y medir cuánto dura cada uno.

### Pista 1: solo servomotores

Tienes que ir de un punto a otro y luego volver por el mismo camino, usando únicamente movimientos rectos.

![Imagen del ejercicio](assets/Proyecto%20Tablero%201.png)`

Te recomendamos partir con un código como este, que usa los servomotores a través de una función:

```python
from motores import carro
from time import sleep

auto = carro(15, 14)
auto.setvelocidad(180, 0)

# Códigos de movimiento (así no hay que recordar qué significa cada número)
ADELANTE = 1
IZQUIERDA = 2
DERECHA = 3
ATRAS = 4

def accion(movimiento, tiempo):
    if movimiento == ADELANTE:
        auto.moveadelante()
    elif movimiento == IZQUIERDA:
        auto.moveizquierda()
    elif movimiento == DERECHA:
        auto.movederacha()
    elif movimiento == ATRAS:
        auto.moveatras()
    else:
        print("El movimiento ingresado es inválido...")

    sleep(tiempo)      # el robot sigue moviéndose durante este tiempo
    auto.movedetener() # luego se detiene

accion(ADELANTE, 0.7)
accion(DERECHA, 0.5)
```

**¿Cómo funciona?**

- `accion` recibe qué movimiento hacer y por cuánto tiempo.
- `sleep(tiempo)` deja al robot moviéndose ese tiempo. Si cambias el número, cambia la distancia recorrida.
- Las constantes (`ADELANTE`, `DERECHA`...) hacen que `accion(ADELANTE, 0.7)` se lea casi como una frase.

### Pista 2: agrega LEDs

Ahora, además de moverte, tendrás que **encender y apagar el LED que se te indique** en cada punto de la pista.

![Imagen del ejercicio](assets/Proyecto%20Tablero%202.png)`

Para resolver este ejercicio, te recomendamos usar el siguiente código de ayuda:

```python
from motores import carro
from machine import Pin
from time import sleep

led_izq = Pin(2, Pin.OUT)
led_cen = Pin(3, Pin.OUT)
led_der = Pin(4, Pin.OUT)

auto = carro(15, 14)
auto.setvelocidad(180, 0)

ADELANTE = 1
IZQUIERDA = 2
DERECHA = 3
ATRAS = 4

def comportamiento_motores(movimiento):
    if movimiento == ADELANTE:
        auto.moveadelante()
    elif movimiento == IZQUIERDA:
        auto.moveizquierda()
    elif movimiento == DERECHA:
        auto.movederacha()
    elif movimiento == ATRAS:
        auto.moveatras()
    else:
        print("El movimiento ingresado es inválido...")

def comportamiento_leds(estado_izq, estado_cen, estado_der):
    led_izq.value(estado_izq)
    led_cen.value(estado_cen)
    led_der.value(estado_der)

def apagar_leds():
    led_izq.off()
    led_cen.off()
    led_der.off()

def accion(movimiento, estado_izq, estado_cen, estado_der, tiempo):
    comportamiento_leds(estado_izq, estado_cen, estado_der)  # 1) enciende los LEDs
    comportamiento_motores(movimiento)                       # 2) empieza a moverse
    sleep(tiempo)                                            # 3) avanza ese tiempo
    auto.movedetener()                                       # 4) se detiene
    apagar_leds()                                            # 5) apaga los LEDs

accion(ADELANTE, 1, 0, 0, 0.7)
accion(DERECHA, 0, 1, 1, 0.5)
```

**Detalle importante:** en esta versión los LEDs se encienden *mientras* el robot se mueve. Si los enciendes después de `movedetener()`, se verán solo cuando el robot ya esté quieto.

**Para pensar:** ¿qué cambiaría si quisieras que los LEDs parpadeen en lugar de quedarse fijos? Pista: necesitarás un ciclo.

### Pista 3: agrega el buzzer

En esta pista, el robot debe **emitir un sonido con una frecuencia distinta** cada vez que se te indique, en cada punto de la pista.

![Imagen del ejercicio](assets/Proyecto%20Tablero%203.png)`

La resolución es parecida a las anteriores: crea una nueva función para el sonido y llámala desde `accion`. En el buzzer, la **frecuencia** (en Hz) determina qué tan agudo o grave suena: mientras más alta, más agudo.

```python
from tone import Buzzer
from time import sleep

buzzer = Buzzer(5)   # cambia el número por el pin de tu buzzer

def sonar(frecuencia, duracion):
    buzzer.on(frecuencia)   # enciende el sonido a esa frecuencia (en Hz)
    sleep(duracion)
    buzzer.off()            # silencio

sonar(440, 0.3)   # tono medio
sonar(880, 0.3)   # tono más agudo
```

Cuando funcione por separado, agrégalo a `accion` con un parámetro nuevo (`frecuencia`) y decide en qué momento debe sonar.

### Consejos para el Desafío 1

- **Calibra primero:** mide cuánto avanza tu robot con `0.5` segundos y úsalo como referencia.
- **Revisa la batería:** con poca carga el robot avanza menos que antes y todo el recorrido se desfasa.
- **Usa siempre la misma superficie** para probar.
- **Guarda tu secuencia:** una lista de tuplas como `[(ADELANTE, 0.7), (DERECHA, 0.5)]` recorrida con un ciclo `for` hace tu código más corto y ordenado.

### Para evaluarte

- [ ] El robot llega al punto B sin salirse de la pista.
- [ ] Todos los movimientos son en línea recta.
- [ ] No usaste ningún sensor.
- [ ] Los LEDs y el buzzer se activan en los puntos indicados.
- [ ] Tu código usa funciones para no repetir instrucciones.

---

## Desafío 2: Rampa

### Contenidos del desafío

- **Componentes de robótica:** servomotores y diseño 3D.

### Objetivo

Hacer que tu robot pase por distintos tipos de rampa, cada una con inclinación y obstáculos diferentes.

### Regla

- Ninguna parte del robot puede salirse de la rampa en ningún momento.

El sistema de rampa se verá de forma similar a la siguiente imagen:

![Imagen del ejercicio](assets/Aprendiendo%20Desafios%202.png)`

### ¿Por qué es difícil?

En una rampa actúan tres cosas a la vez: la **gravedad** (que quiere hacer bajar al robot), la **fricción** (que lo mantiene pegado a la superficie) y la **distribución del peso**. Si las ruedas patinan, el robot no sube. Si el peso está muy atrás o muy alto, puede volcar.

### Material de apoyo

Te recomendamos usar **gomas de rueda** que generen más fricción con el suelo que las ruedas comunes. Para ello, diseña ruedas con neumático (goma) en 3D, como las del siguiente video:

- [🛞 Video de ruedas de caucho](https://youtu.be/GvWlYoa504A)

Junto con el video, encontrarás imágenes de referencia del estilo de diseño 3D que debes crear.

![Imagen del ejercicio](assets/Aprendiendo%20Desafios%201.png)`

### Consejos de diseño

- **Material flexible:** si tu impresora lo permite, imprime el neumático en un filamento flexible (como TPU) para ganar agarre.
- **Dibujo en la banda:** las ranuras o dientes en la superficie de la goma ayudan a "morder" el suelo.
- **Centro de gravedad bajo:** coloca la batería y los componentes más pesados lo más abajo y lo más cerca de las ruedas motrices que puedas.
- **Ruedas más anchas:** aumentan la superficie de contacto y la estabilidad.
- **Velocidad adecuada:** más rápido no siempre es mejor; a veces un avance más lento evita que las ruedas patinen.

### Para evaluarte

- [ ] El robot sube y baja todas las rampas sin patinar.
- [ ] Ninguna parte se sale de la rampa.
- [ ] Las ruedas no se sueltan ni se deforman durante el recorrido.

---

## Desafío 3: Seguidor de líneas (ejercicio de contador)

### Contenidos del desafío

- **Componentes de robótica:** servomotores, sensores QTI (digitales), LEDs y buzzer.
- **Programación:** variables (contador), condicionales (`if`/`elif`), ciclos (`while` y `for`) y funciones.

### Objetivo

Hacer que tu robot recorra una pista de seguidor de líneas y realice una serie de acciones según dos cosas:

1. La **condición `NNNN`**: cuando los cuatro sensores QTI detectan negro al mismo tiempo (por ejemplo, en una intersección o en una marca de la pista).
2. El valor de la variable **`contador`**, que indica cuántas veces ha ocurrido esa condición.

### Reglas

1. Debes usar los sensores QTI para seguir la línea.
2. El robot debe mantenerse sobre la pista durante todo el recorrido.
3. Las acciones (LED, buzzer y giro) deben ejecutarse según el valor de `contador`.

### Conceptos clave

**¿Cómo se lee `NNNN`?** Cada letra representa un sensor QTI, de izquierda a derecha: `N` si detecta negro y `B` si detecta blanco. Por ejemplo, `BNNB` significa que los dos sensores del centro ven la línea y los de los extremos ven blanco.

**¿Cómo lo lee el código?** Cada sensor entrega un número: en este código, `0` es negro (`N`) y `1` es blanco (`B`). Por eso `NNNN` llega como el texto `"0000"` y `BNNB` como `"1001"`. Si tu sensor entrega los valores al revés, invierte los números de cada caso.

**¿Qué es `contador`?** Es una variable que parte en `0` y aumenta en `1` cada vez que el robot pasa por un `NNNN`. Sirve para que el robot "sepa" en qué marca de la pista está.

### Pista 1: de un punto a otro

Para empezar, tendrás que ir de un punto a otro en una pista de seguidor de líneas con una forma similar a la de la siguiente imagen:

![Imagen del ejercicio](assets/Aprendiendo%20Desafios%203.png)`

El robot lee los sensores una y otra vez y, según lo que lee, decide si avanza, gira a la izquierda o gira a la derecha. Te dejamos un código de ayuda. Los pines pueden variar según tu montaje, así que verifícalos antes:

```python
from motores import carro
from machine import Pin
from time import sleep

auto = carro(15, 14)
auto.setvelocidad(180, 0)

# Cuatro sensores QTI, de izquierda a derecha
xtr_izq = Pin(7, Pin.IN, Pin.PULL_UP)
izq = Pin(8, Pin.IN, Pin.PULL_UP)
der = Pin(10, Pin.IN, Pin.PULL_UP)
xtr_der = Pin(11, Pin.IN, Pin.PULL_UP)

ADELANTE = 1
IZQUIERDA = 2
DERECHA = 3

def medir():
    # Devuelve un texto como "1001" (0 = negro, 1 = blanco)
    return f"{xtr_izq.value()}{izq.value()}{der.value()}{xtr_der.value()}"

def movimiento(id_movimiento, time_step=0.05):
    if id_movimiento == ADELANTE:
        auto.moveadelante()
    elif id_movimiento == IZQUIERDA:
        auto.moveizquierda()
    elif id_movimiento == DERECHA:
        auto.movederacha()
    sleep(time_step)

def condiciones(medicion):
    if medicion == "0000":      # NNNN
        movimiento(ADELANTE, 2)
    elif medicion == "0001":    # NNNB
        movimiento(IZQUIERDA)
    elif medicion == "0010":    # NNBN
        movimiento(ADELANTE)
    elif medicion == "0011":    # NNBB
        movimiento(ADELANTE)
    elif medicion == "0100":    # NBNN
        movimiento(ADELANTE)
    elif medicion == "0101":    # NBNB
        movimiento(ADELANTE)
    elif medicion == "0110":    # NBBN
        movimiento(ADELANTE)
    elif medicion == "0111":    # NBBB
        movimiento(IZQUIERDA)
    elif medicion == "1000":    # BNNN
        movimiento(DERECHA)
    elif medicion == "1001":    # BNNB
        movimiento(ADELANTE)
    elif medicion == "1010":    # BNBN
        movimiento(ADELANTE)
    elif medicion == "1011":    # BNBB
        movimiento(IZQUIERDA)
    elif medicion == "1100":    # BBNN
        movimiento(DERECHA)
    elif medicion == "1101":    # BBNB
        movimiento(DERECHA)
    elif medicion == "1110":    # BBBN
        movimiento(DERECHA)
    elif medicion == "1111":    # BBBB
        movimiento(ADELANTE)

while True:
    medicion = medir()
    condiciones(medicion)
```

**¿Cómo funciona?**

- `medir()` lee los cuatro sensores y los junta en un texto, por ejemplo `"1001"`.
- `condiciones()` compara ese texto con cada caso posible (son 16) y elige un movimiento.
- `movimiento(id_movimiento, time_step)` mueve el robot durante `time_step` segundos. Con `NNNN` avanza 2 segundos para cruzar la marca.
- `while True` repite todo sin parar.

**Para pensar:** son 16 `elif` seguidos. ¿Podrías acortarlos? Pista: un diccionario que relacione cada texto con un movimiento (por ejemplo, `"0000": ADELANTE`) deja el código mucho más corto.

### Pista 2: contando los `NNNN`

La siguiente etapa consiste en registrar cuántas veces pasa el robot por un `NNNN` mientras recorre la pista una y otra vez. Para este ejercicio tendrás que construir una pista como la de esta imagen:

![Imagen del ejercicio](assets/Aprendiendo%20Desafios%204.png)`

### Función de contar

Al código del ejercicio anterior tienes que agregarle la siguiente función, que lleva la cuenta de las veces que el robot pasa por un `NNNN`:

```python
contador = 0

def contar():
    global contador
    movimiento(ADELANTE, 0.6)   # avanza para dejar atrás la marca
    contador += 1
    print(f"Contador: {contador}")
    if contador % 5 == 0:
        movimiento(IZQUIERDA, 2)   # cada 5 marcas, gira a la izquierda
```

Luego, en `condiciones()`, cambia el caso `"0000"` para que llame a la función en lugar de avanzar directamente:

```python
    if medicion == "0000":      # NNNN
        contar()
```

**¿Cómo funciona?**

- `global contador` permite modificar la variable que está fuera de la función.
- `contador % 5 == 0` es verdadero cuando el contador es múltiplo de 5 (5, 10, 15...). `%` entrega el resto de la división.

### Pista 3: actuadores según el contador

Para esta parte tendrás que agregar un LED y el buzzer, que se activarán al leer `NNNN` siguiendo estas reglas:

- **Cuando el contador sea par:** el LED se enciende y apaga una cantidad de veces igual al valor del contador.
- **Cuando el contador sea impar:** el buzzer emite un sonido una cantidad de veces igual al valor del contador.

Cuando el contador es múltiplo de 5, el robot gira en lugar de activar los actuadores.

### Modificación de la función contar

Modifica `contar()` incorporando ciclos para cumplir las reglas. `Pin` y `sleep` ya los importaste en el código anterior:

```python
from tone import Buzzer

led = Pin(2, Pin.OUT)
buzzer = Buzzer(5)

contador = 0

def secuencia_led():
    auto.movedetener()   # el robot se detiene mientras parpadea
    led.on()
    sleep(0.1)
    led.off()
    sleep(0.1)

def secuencia_buzzer():
    auto.movedetener()   # el robot se detiene mientras suena
    buzzer.on(440)
    sleep(0.1)
    buzzer.off()
    sleep(0.1)

def contar():
    global contador
    movimiento(ADELANTE, 0.6)
    contador += 1
    print(f"Contador: {contador}")
    if contador % 5 == 0:
        movimiento(IZQUIERDA, 2)
    else:
        for _ in range(contador):
            if contador % 2 == 0:
                secuencia_led()
            else:
                secuencia_buzzer()
```

**¿Cómo funciona?**

- `for _ in range(contador)` repite la secuencia tantas veces como indique el contador. El guion bajo `_` se usa cuando no necesitas el número de cada vuelta.
- `contador % 2 == 0` es verdadero cuando el contador es par, y entonces parpadea el LED. Si no, suena el buzzer.

### Consejos para el Desafío 3

- **Primero prueba los sensores solos:** imprime `medir()` y mueve el robot a mano sobre la pista para comprobar que lee lo que esperas (por ejemplo, `"0000"` sobre la marca).
- **Después, el seguimiento de línea:** verifica que el robot corrija su rumbo hacia el lado donde ve la línea.
- **Luego agrega el contador** y, por último, el LED y el buzzer.
- **Ajusta `time_step`:** si el robot va muy rápido, puede pasar la marca sin detectarla.
- **Usa `print`:** mostrar `medicion` y `contador` en la consola te ayuda a encontrar errores.

### Para evaluarte

- [ ] El robot sigue la línea sin salirse de la pista.
- [ ] `contador` aumenta una sola vez por cada marca `NNNN`.
- [ ] Con contador par, el LED parpadea tantas veces como indica el contador.
- [ ] Con contador impar, el buzzer suena tantas veces como indica el contador.
- [ ] Cada 5 marcas, el robot gira a la izquierda.

---

## ¡Buena suerte!

Recuerda que no hay una única forma de resolver estos desafíos. Si algo no funciona, revisa paso a paso: conexiones, pines, tiempos y lógica. ¡Cada intento te acerca a la solución!