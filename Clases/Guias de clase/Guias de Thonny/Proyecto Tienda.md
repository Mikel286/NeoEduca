# Proyecto Tienda

En esta guía construirás una tienda que funciona por consola. Aprenderás Programación Orientada a Objetos (OOP) en Python creando items, registrándolos, editándolos y comprándolos.

## Entendiendo OOP

Antes de programar, revisemos los conceptos que usarás en el proyecto.

### ¿Qué es OOP?

Es una forma de programar que organiza el código en **objetos**. Cada objeto agrupa datos y las acciones que trabajan con esos datos. En nuestra tienda, cada producto será un objeto.

### ¿Qué es una clase?

Es el **molde** a partir del cual se crean objetos. La clase `Item` define cómo es un producto, y cada producto creado con ella es un objeto (o instancia).

```python
manzana = Item("Manzana", 100, 10)
pera = Item("Pera", 150, 5)
```

### ¿Qué es el constructor de una clase?

Es el método `__init__`. Se ejecuta automáticamente al crear un objeto y sirve para darle sus valores iniciales.

### ¿Qué son los atributos y métodos de una clase?

* **Atributos:** son los datos del objeto, como `nombre`, `precio` y `stock`.
* **Métodos:** son las funciones definidas dentro de la clase, es decir, lo que el objeto puede hacer.

Los atributos definidos fuera del constructor, como `precio_max`, son **atributos de clase**: todos los objetos los comparten.

### ¿Qué es `self` en una clase?

Representa al objeto específico que se está usando. Gracias a `self`, `manzana.precio` y `pera.precio` pueden tener valores distintos.

## Construyendo el proyecto

Escribe cada bloque en tu archivo en el mismo orden en que aparece.

### Clase `Item`

Fíjate en tres ideas:

* El doble guion bajo (`self.__precio`) indica que el atributo es privado y no debe modificarse desde fuera de la clase.
* `@property` permite **leer** un atributo como si fuera una variable.
* `@atributo.setter` permite **validar** un valor antes de guardarlo.

```python
class Item:

    generador_codigo = 1
    precio_max = 1000
    stock_max = 100

    def __init__(self, nombre, precio, stock):

        self.__codigo = None

        self.codigo = Item.generador_codigo
        self.nombre = nombre
        self.precio = precio
        self.stock = stock

        Item.generador_codigo += 1

    @property
    def nombre(self):
        return self.__nombre

    @property
    def codigo(self):
        return self.__codigo

    @property
    def precio(self):
        return self.__precio

    @property
    def stock(self):
        return self.__stock

    @nombre.setter
    def nombre(self, nombre):
        self.__nombre = nombre

    @codigo.setter
    def codigo(self, codigo):
        if self.codigo is None:
            self.__codigo = codigo
        else:
            print("Una vez definido, el código no se puede cambiar...")

    @precio.setter
    def precio(self, precio):
        if isinstance(precio, int):
            if precio > self.precio_max or precio < 0:
                raise ValueError(f"El precio debe ir dentro del rango [0,{self.precio_max}]")
            else:
                self.__precio = precio
        else:
            raise TypeError("El precio debe ser un número entero...")

    @stock.setter
    def stock(self, stock):
        if isinstance(stock, int):
            if stock > self.stock_max or stock < 0:
                raise ValueError(f"El stock debe ir dentro del rango [0,{self.stock_max}]")
            else:
                self.__stock = stock
        else:
            raise TypeError("El stock debe ser un número entero...")
```

### Registro de items en la tienda

La lista `items` guarda los productos. La conversión con `int()` va dentro del `try`, para que el programa no se cierre si el usuario escribe letras.

```python
items = []

def registrar_item():
    try:
        nombre = input("Ingrese el nombre del item: ")
        precio = int(input("Ingrese el precio del item: "))
        stock = int(input("Ingrese el stock del item: "))

        item = Item(nombre, precio, stock)
        items.append(item)
        print(f"Item {item.codigo} {item.nombre} registrado con éxito")
    except (ValueError, TypeError) as e:
        print(f"Error: {e}")
```

### Función de opciones de tienda

Recibe un diccionario donde la **llave** es el número de la opción y el **valor** es la función a ejecutar. `__name__` obtiene el nombre de esa función.

```python
def desplegar_opciones(opciones):
    print("\n_____[MENÚ DE OPCIONES]_____")
    print("[0] Salir")
    for llave, opcion in opciones.items():
        print(f"[{llave}] {opcion.__name__}")
```

### Ciclo de iniciación del menú

El ciclo `while True` repite el menú hasta que el usuario elige `0`. La instrucción `opciones[opcion]()` busca la función y la ejecuta.

```python
def menu(opciones):
    while True:
        desplegar_opciones(opciones)
        opcion = input("Ingrese el número de la opción a realizar: ")

        if opcion == "0":
            return
        elif opcion in opciones:
            opciones[opcion]()
        else:
            print(f"La opción {opcion} no es válida...")
```

## Probando el proyecto

Agrega este código **al final** del archivo, ya que las funciones deben estar definidas antes de usarlas.

```python
opciones = {"1": registrar_item}
menu(opciones)
```

Registra un par de items y prueba ingresar datos incorrectos, como un precio negativo o una palabra.

## Ejercicios del proyecto

Escribe tus funciones **antes** del diccionario `opciones` y agrégalas a él, por ejemplo: `"2": listar_items`. Reemplaza cada `...` por tu código.

**Importante:** el usuario ve las posiciones desde `1`, pero las listas de Python comienzan en `0`.

### Ejercicio 1: Desplegando objetos registrados

Construye una función llamada `listar_items()` que muestre la información de todos los items registrados, de la siguiente forma:

```text
[1] Nombre del item (Precio: $120 | Stock: 34)
[2] Nombre del item (Precio: $320 | Stock: 11)
```

Código de apoyo:

```python
def listar_items():
    print("_____[LISTA DE ITEMS]_____")
    index = 1
    for item in items:
        print(f"[{...}] {...}")  # Completar código
        index += 1
```

### Ejercicio 2: Eliminando items registrados

Construye una función llamada `eliminar_item()` que elimine un item de la lista según su posición.

```python
def eliminar_item():
    try:
        posicion = ...  # Coloca tu código aquí
        if 1 <= posicion <= len(items):
            item = items.pop(posicion - 1)
            print(f"El item {item.nombre} fue eliminado con éxito del registro...")
        else:
            print("No existe un item en esa posición")
    except ValueError:
        print("Error: la posición debe ser un número entero...")
```

### Ejercicio 3: Editando propiedades del item

Construye las funciones `editar_stock()` y `editar_precio()`. Observa que los *setters* validan los nuevos valores por ti.

```python
def editar_stock():
    try:
        posicion = ...     # Coloca tu código aquí
        nuevo_stock = ...  # Coloca tu código aquí
        if 1 <= posicion <= len(items):
            items[posicion - 1].stock = nuevo_stock
        else:
            print("No existe un item en esa posición")
    except (ValueError, TypeError) as e:
        print(f"Error: {e}")
```

```python
def editar_precio():
    try:
        posicion = ...      # Coloca tu código aquí
        nuevo_precio = ...  # Coloca tu código aquí
        if 1 <= posicion <= len(items):
            items[posicion - 1].precio = nuevo_precio
        else:
            print("No existe un item en esa posición")
    except (ValueError, TypeError) as e:
        print(f"Error: {e}")
```

### Ejercicio 4: Comprando items de la tienda

Construye una función llamada `comprar_item()`. Si la compra es exitosa, debe guardar el item en la lista `items_comprados` y reducir su stock en 1.

```python
items_comprados = []

def comprar_item():
    try:
        posicion = ...  # Coloca tu código aquí
        if 1 <= posicion <= len(items) and items[posicion - 1].stock > 0:
            item = ...  # Coloca tu código aquí
            item.stock -= 1
            items_comprados.append(item)
            print(...)  # Completar código
        else:
            print("El item no pudo ser comprado")
    except (ValueError, TypeError) as e:
        print(f"Error: {e}")
```

### Ejercicio 5 (desafío): Pagando con dinero

Ahora la compra tiene un costo. El cliente comienza con `$1500` y solo puede comprar si le alcanza.

Construye una función llamada `pagar_item()` que:

1. Pida la posición del item y verifique que exista.
2. Verifique que tenga stock.
3. Verifique que el dinero sea suficiente para pagar su precio.
4. Si todo se cumple, descuente el dinero, reduzca el stock, guarde el item en `items_comprados` y muestre el saldo.
5. Si algo falla, explique el motivo **sin modificar** el dinero ni el stock.

Ejemplos de salida:

```text
Compraste Teclado por $800. Saldo disponible: $700
Fondos insuficientes: te faltan $100
```

Código de apoyo:

```python
dinero = 1500

def pagar_item():
    global dinero  # Permite modificar la variable definida fuera de la función
    try:
        posicion = ...  # Coloca tu código aquí
        # Completa las validaciones y el pago
    except ValueError:
        print("Error: la posición debe ser un número entero...")
```

**Desafío extra:** crea `recargar_dinero()`, que solo acepte montos positivos, y `ver_compras()`, que muestre los items comprados y el total gastado. Piensa qué pasaría con ese total si el precio de un item cambia después de comprarlo.