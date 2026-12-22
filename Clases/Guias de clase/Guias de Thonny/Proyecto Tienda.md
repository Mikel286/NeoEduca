# Proyecto Tienda

## Entendiendo OOP

### Que es OOP

### Que es una clase

### Que es el constructor de una clase

### Que son los atributos y metodos de una clase

### Que es `self` en una clase

## Construyendo el proyecto

### Clase `Item`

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
            raise TypeError("El precio debe ser un numero entero...")

    @stock.setter
    def stock(self, stock):

        if isinstance(stock, int):
            if stock > self.stock_max or stock < 0:
                raise ValueError(f"El stock debe ir dentro del rango [0,{self.stock_max}]")
            else:
                self.__stock = stock
        else:
            raise TypeError("El stock debe ser un numero entero...")     
```

### Registro de items en la tienda

```python

items = []

def registrar_item():

    nombre = input("Ingrese el nombre del item: ")
    precio = int(input("Ingrese el precio del item: "))
    stock = int(input("Ingrese el stock del item: "))

    try:
        item = Item(nombre, precio, stock)
        items.append(item)
        print(f"Item {item.codigo} {item.nombre} registrado con exito")
    except(ValueError, TypeError) as e:
        print(f"Error: {e}")

```

### Función de opciones de tienda

```python
def desplegar_opciones(opciones):

    print("\n_____[MENU DE OPCIONES]_____")
    for llave, opcion in opciones.items():
        print(f"[{llave}] {opcion.__name__}")

opciones = {}
desplegar_opciones()
```

### Ciclo de iniciación del menu

```python
def menu(opciones):

    while True:
        desplegar_opciones(opciones)
        opcion = input("Ingrese el numero de la opcion a realizar: ")

        if opcion == "0":
            return
        elif opcion in opciones.keys():
            opciones[opcion]()
        else:
            print(f"Opcion {opcion} no es valida...")
```

## Ejercicios del proyecto

### Ejericicio 1: Desplegando objetos registrados

Construye una funcion llamada `listar_items()` que permita mostrar una lista con la informacion detallada de todos los items registrados en la tienda de la siguiente forma:

```text
[1] Nombre del item (Precio: 120$ | Stock: 34)
[2] Nombre del item (Precio: 320$ | Stock: 11)
```

Si no sabes por donde empezar, te dejo el siguiente código para guiarte:

```python
def listar_items():
    print("_____[LISTA DE ITEMS]_____")
    index = 0
    for item in items:
        print(f"[{}] {}") # Completar código
        index += 1
```

### Ejercicio 2: Eliminando items registrados

Construye una funcion llamada `eliminar_item()` que permita eliminar un item registrado en la lista de items. Si no sabes por donde empezar, te dejo el siguiente código para guiarte:

```python
def eliminar_item():
    try:
        index = # Coloca código aquí
        if index > 0 and index <= len(items) - 1:
            item = items.pop(index)
            print(f"El {item.nombre} fue eliminado con exito del registro...")
    except:
        print("Erro: El valor de posicion que ingreses debe ser un numero entero...")
```

### Ejercicio 3: Editando propiedades del item

Construye funciones llamadas `editar_stock()` y `editar_precio()` que permitan editar las propiedades del item. Si no sabes por donde empezar, te dejo el siguiente código para que te guies:

```python
def editar_stock():
    try:
        index = # Coloca código aquí
        nuevo_stock = # Coloca código aquí
        if index > 0 and index <= len(items) - 1:
            items[index].stock = nuevo_stock
    except(ValueError, TypeError) as e:
        print(f"Error: {e}") 
```

```python
def editar_precio():
    try:
        index = # Coloca código aquí
        nuevo_precio = # Coloca código aquí
        if index > 0 and index <= len(items) - 1:
            items[index].stock = nuevo_precio
    except(ValueError, TypeError) as e:
        print(f"Error: {e}") 
```

### Ejercicio 4: Comprando items de la tienda

Construye una funcion llamada `comprar_item()` que permita la compra de items, guardando los items comprados en una lista llamada `items_comprados` y que reduzca en 1 en caso de una compra exitosa. Si no sabes por donde empezar, te dejo el siguiente código para guiarte:

```python
items_comprados

def comprar_item():
    try:
        index = # Coloca el código aquí
        if (index > 0 and index <= len(items) - 1) and (items[index].stock > 0):
            item = # Coloca código aquí
            items[index].stock -= 1
            print("") # Completar código
        else:
            print("El item no pudo ser comprado")
    
    except(ValueError, TypeError) as e:
        print(f"Error: {e}")
```
