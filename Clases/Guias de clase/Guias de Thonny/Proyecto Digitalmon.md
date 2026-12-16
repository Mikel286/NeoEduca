# Proyecto Digitalmon

## Códigos del proyecto

### Clase `Digitalmon`

```python
import pyttsx3

class Voice():

    def __init__(self):
        self.motor = pyttsx3.init()
        self.motor.setProperty("rate", 150)

    def speak(self, text):
        self.motor.say(text)
        self.motor.runAndWait()

class Digitalmon:

    vitalidad_base = 10000
    energia_base = 5000
    bonus_por_nivel = 0.1  # +10% por cada nivel sobre el 1

    def __init__(self, nombre):
        self.nombre = nombre
        self.nivel = 1                      # primero el nivel: los máximos dependen de él
        self.vitalidad = self.vitalidad_maxima
        self.energia = self.energia_maxima
        self.voice = Voice()

    # ---------- Máximos (se calculan según el nivel) ----------
    @property
    def vitalidad_maxima(self):
        return int(self.vitalidad_base * (1 + self.bonus_por_nivel * (self.nivel - 1)))

    @property
    def energia_maxima(self):
        return int(self.energia_base * (1 + self.bonus_por_nivel * (self.nivel - 1)))

    # ---------- Getters ----------
    @property
    def vitalidad(self):
        return self.__vitalidad

    @property
    def energia(self):
        return self.__energia

    @property
    def nivel(self):
        return self.__nivel

    # ---------- Setters ----------
    @vitalidad.setter
    def vitalidad(self, vitalidad):
        if vitalidad > self.vitalidad_maxima:
            self.__vitalidad = self.vitalidad_maxima
        elif vitalidad < 0:
            self.__vitalidad = 0
        else:
            self.__vitalidad = vitalidad

    @energia.setter
    def energia(self, energia):
        if energia > self.energia_maxima:
            self.__energia = self.energia_maxima
        elif energia < 0:
            self.__energia = 0
        else:
            self.__energia = energia

    @nivel.setter
    def nivel(self, nivel):
        if nivel < 1:
            self.__nivel = 1
        else:
            self.__nivel = int(nivel)

    def __str__(self):
        return f"Hola soy {self.nombre}, tu nuevo compañero digitalmon"
```

### Clase `Controlador`

```python

class Controlador:

    def __init__(self, digitalmon):

        self.digitalmon = digitalmon
        self.acciones = {}

    def desplegar_opciones(self):

        print("\n ________[LISTADO DE ACCIONES]________")
        for llave, accion in self.acciones.items():
            print(f"[{llave}] {accion}")

    def presentar_digitalmon(self):
        self.digitalmon.voice.speak(str(self.digitalmon))

    def iniciar_controlador(self):

        self.presentar_digitalmon()

        while True:
            self.desplegar_opciones()
            try:
                opcion = int(input("\n Seleccione el numero de la accion a realizar: "))
                if opcion == 0:
                    return
                if opcion in self.acciones.keys():
                    self.acciones[opcion]()
            except ValueError:
                print("La opcion debe ser un numero entero")
            
```

### Código archivo `main.py`

```python
from config.controlador import Controlador
from config.digitalmon import Digitalmon

digitalmon = Digitalmon("Leyades")
controlador = Controlador(digitalmon)

controlador.iniciar_controlador()
```