# Aprendiendo Fundamentos Web Esp32

## Todo sobre html

Para la construcción de la estructura del sitio web, usaremos un archivo `index.html` que definira cada uno de los elementos del sitio web.

### Construcción de un `index.html`

Para empezar con la construcción de un `index.html`, podemos usar el siguiente código generado en vscode a traves del comando `html:5`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    
</body>
</html>
```

### Definición de elementos `<a>`

Los elementos mas básicos a traves de los cuales se le puede dar intrucciones a la esp32 es la etiqueta `<a>`, un elemento que nos direcciona a una nueva ruta web que nosotros de definamos previamente. La implementación de este elemento se hace de la siguiente manera:

```html
<a href="/led-on">Encender led</a>
```

Dentro del `<body>` el elemento queda de la siguiente manera:

```html
<body>
    <a href="/led-on">Encender led</a>
    <a href="/led-off">Apagar led</a>
</body>
```

### Definición de formularios `<form>`

En caso de querer un control mas detallado de las acciones de un componente, se recomienda el uso de `<form>` que ayudará en la emisión de información detallada de la acción. Este formulario se compone de varias partes:

- Definición de formulario, donde `action` actua como la ruta a la que apuntaremos y `method` como el método HTTP con el que se envían los datos del formulario.

    ```html
    <form class="vbox" action="/led" method="get">
    </form>
    ```

- Componentes que entragarán información, como por ejemplo una casilla de selección `selection` o una barra `input`. Estos elementos se explican mas adelante, lo importante de esta sección es entender las propiedades `name` y `value` que serviran llave y elemento de un diccionario que enviaremos por medio del proximo elemento.

    ```html
    <label>LED:
        <select name="id">
            <option value="izq">Izquierdo</option>
            <option value="cen">Central</option>
            <option value="der">Derecho</option>
        </select>
    </label>

    <label>Brillo:
        <input type="range" name="brillo" min="0" max="100" value="50">
    </label>
    ```
- Botones que actuan como gatillantes del envio de la información.

    ```html
    <div class="hbox">
        <button class="btn" name="estado" value="on">Encender</button>
        <button class="btn btn-off" name="estado" value="off">Apagar</button>
    </div>
    ```

El código completo queda de la siguiente manera:

```html
<form class="vbox" action="/led" method="get">
    <h2>Control con argumentos</h2>

    <label>LED:
        <select name="id">
            <option value="izq">Izquierdo</option>
            <option value="cen">Central</option>
            <option value="der">Derecho</option>
        </select>
    </label>

    <label>Brillo:
        <input type="range" name="brillo" min="0" max="100" value="50">
    </label>

    <div class="hbox">
        <button class="btn" name="estado" value="on">Encender</button>
        <button class="btn btn-off" name="estado" value="off">Apagar</button>
    </div>
</form>
```

