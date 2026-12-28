<img src="rynk-logo.png" alt="Logo de RYNK" width="160">
# RYNK

RYNK es un lenguaje de programación propio, con sintaxis sencilla inspirada en Python, pensado para principiantes. **No es Python.** Los archivos usan la extensión `.rk`. Versión documentada: **0.3.0**.

Permite escribir programas de consola, aplicaciones web y de escritorio (en el navegador) y juegos 2D. Necesita Node.js 20 o superior.

## Instalación (Windows)
1. Descarga y extrae el proyecto completo.
2. Haz doble clic en `INSTALAR-RYNK.bat`.
3. Abre una terminal nueva y ejecuta `rynk doctor`.

## Comandos
| Comando | Qué hace |
|---|---|
| `rynk run [archivo.rk]` | Ejecuta |
| `rynk check [archivo.rk]` | Busca errores sin ejecutar |
| `rynk build archivo.rk [-o salida]` | Genera JavaScript o una aplicación |
| `rynk build --target js/web/desktop` | Elige el destino |
| `rynk create nombre --template console/desktop/web/game` | Crea un proyecto |
| `rynk dev` | Servidor local con recarga |
| `rynk package` | Comprime lo compilado |
| `rynk doctor` | Comprueba la instalación |

## Lo básico
Los comentarios empiezan con `#`. Los bloques se abren con `:` y sangría, o con `{ }`.

```rynk
name = "Ana"
age = 12
active = true
nothing = null
show "Hola", name, age + 1
show "Tengo " + age + " años"   # texto + número está permitido
```

Operadores: `+ - * / %`, `== != < <= > >=`, `in`, `and or not`, `= += -= *= /=`.

## Condiciones y bucles
```rynk
score = 7
if score >= 9:
    show "Sobresaliente"
elif score >= 5:
    show "Aprobado"
else:
    show "Suspenso"

repeat 3:
    show "otra vez"

i = 0
while i < 5:
    i += 1
    if i == 2: continue
    if i == 4: break
    show i

for n in range(1, 4):
    show n
```

## Listas y diccionarios
```rynk
items = [1, 2, 3]
append(items, 4)
show items[0], items[-1], len(items)
show [x * 2 for x in items if x % 2 == 0]

person = {"name": "Ana", "age": 12}
person["city"] = "Vigo"
person.age += 1
for k in keys(person):
    show k, person[k]
```

## Funciones
```rynk
function greet(name, greeting = "Hola"):
    return greeting + " " + name

show greet("Ana")
show greet(name = "Luis", greeting = "Buenas")

double = function(x) => x * 2
show double(5)

total = 0
function add(n):
    total += n        # cambia la variable de fuera
    local temp = n    # variable propia de la función
add(5)
show total
```

## Clases y herencia
`self` es siempre el primer parámetro de un método. El constructor se llama `init`. No existe `super`: se llama al método del padre con `Padre.metodo(self)`.

```rynk
class Animal:
    function init(self, name):
        self.name = name
    function speak(self):
        return "..."

class Dog(Animal):
    function speak(self):
        return "guau " + Animal.speak(self)

d = Dog("Toby")
show d.name, d.speak()
```

## Constantes y enumeraciones
```rynk
const MAX = 10
enum Color: RED, GREEN, BLUE
show MAX, Color.RED
```
`const` impide reasignar el nombre, pero no congela listas ni diccionarios.

## Errores
```rynk
try:
    error("algo ha fallado")
catch problem:
    show problem
```

## Módulos
Archivo `mates.rk`:
```rynk
# mates.rk
PI = 3.14
function area(r): return PI * r * r
```
Programa principal, en la misma carpeta:
```rynk
import mates
show mates.area(2)
```
También: `import "carpeta/archivo.rk" as nombre`. Los nombres que empiezan por `_` son privados.

## Funciones integradas
| Función | Descripción |
|---|---|
| `len(valor)` | Cuántos elementos tiene un texto, lista o diccionario. |
| `to_text(valor)` | Convierte cualquier valor en texto. |
| `number(valor)` | Convierte un texto en número. |
| `type_of(valor)` | Devuelve el tipo: número, texto, booleano, lista, diccionario, función, módulo o null. |
| `error(mensaje)` | Provoca un error que se puede capturar con try/catch. |
| `ask(pregunta)` | Pide un texto al usuario. |
| `ask_number(pregunta)` | Pide un número y repite la pregunta hasta que lo sea. |
| `range(fin) · range(inicio, fin) · range(inicio, fin, paso)` | Lista de números; el final no se incluye. |
| `append(lista, valor)` | Añade un valor al final de la lista. |
| `insert(lista, posicion, valor)` | Inserta un valor en una posición. |
| `pop(lista)` | Saca y devuelve el último elemento. |
| `remove_at(lista, posicion)` | Saca y devuelve el elemento de esa posición. |
| `remove(lista, valor)` | Quita la primera aparición del valor; devuelve true si estaba. |
| `contains(donde, valor)` | Indica si un texto, lista o diccionario contiene el valor. |
| `index_of(donde, valor)` | Posición del valor, o -1 si no está. |
| `sort(lista)` | Devuelve una copia ordenada (solo números o solo textos). |
| `reverse(valor)` | Devuelve una lista o texto al revés. |
| `slice(valor, inicio, fin)` | Devuelve un trozo de una lista o texto. |
| `sum(lista)` | Suma una lista de números. |
| `join(lista, separador)` | Une los elementos en un texto. |
| `split(texto, separador)` | Parte un texto en una lista. |
| `upper(texto)` | Pasa a mayúsculas. |
| `lower(texto)` | Pasa a minúsculas. |
| `trim(texto)` | Quita los espacios del principio y del final. |
| `replace(texto, buscar, nuevo)` | Cambia todas las apariciones. |
| `starts_with(texto, inicio)` | Indica si el texto empieza así. |
| `ends_with(texto, final)` | Indica si el texto termina así. |
| `keys(diccionario)` | Lista de claves. |
| `values(diccionario)` | Lista de valores. |
| `has_key(diccionario, clave)` | Indica si existe la clave. |
| `get(diccionario, clave, si_no_existe)` | Lee una clave sin error si falta. |
| `delete_key(diccionario, clave)` | Borra una clave. |
| `abs(n)` | Valor absoluto. |
| `round(n, decimales)` | Redondea. |
| `floor(n)` | Redondea hacia abajo. |
| `ceil(n)` | Redondea hacia arriba. |
| `sqrt(n)` | Raíz cuadrada. |
| `pow(base, exponente)` | Potencia. |
| `min(a, b, ...) · min(lista)` | El menor. |
| `max(a, b, ...) · max(lista)` | El mayor. |
| `random()` | Número al azar entre 0 y 1. |
| `random_int(min, max)` | Entero al azar, ambos incluidos. |
| `read_file(ruta)` | Lee un archivo completo como texto. |
| `read_lines(ruta)` | Lee un archivo como lista de líneas. |
| `write_file(ruta, texto)` | Crea o reemplaza un archivo. |
| `append_file(ruta, texto)` | Añade texto al final de un archivo. |
| `file_exists(ruta)` | Indica si existe el archivo. |
| `to_json(valor)` | Convierte listas y diccionarios en texto JSON. |
| `from_json(texto)` | Convierte texto JSON en valores RYNK. |

## Aplicaciones web y de escritorio
Un programa que usa funciones de interfaz se convierte en una página HTML. "Escritorio" significa esa página en una ventana de Edge; no son controles nativos.

```rynk
app = window("Contador", 400, 300)
count = 0
title("Contador")
label = text("0")
button("Sumar", add)

function add():
    count += 1
    label.set(count)

app.show()
```

```rynk
app = web_app("Mi web")
navbar({"Inicio": "/", "Contacto": "/contacto"})
page("/", "Inicio")
title("Inicio")
page("/contacto", "Contacto")
name = input("Tu nombre")
button("Saludar", function() => toast("Hola " + name.get()))
app.start()
```

| Grupo | Funciones |
|---|---|
| Aplicación | `window(título, ancho, alto)`, `web_app(título)`, `.show()`, `.start()`, `theme("claro" o "oscuro", color)` |
| Páginas | `page(ruta, nombre, contenido)`, `go(ruta)`, `navbar(dicc)`, `sidebar(dicc)`, `tabs(dicc)` |
| Componentes | `title`, `subtitle`, `text`, `button(texto, función)`, `input(pista, función)`, `textarea`, `checkbox(texto, función)`, `select(opciones, función)`, `slider(min, max, función)`, `progress(valor)`, `image(ruta, alt)`, `list_view(lista)`, `table(cabeceras, filas)` |
| Distribución | `card(función)`, `row(función)`, `column(función)`, `modal(título, función)` |
| Avisos | `alert`, `confirm`, `toast` |
| Datos | `store(nombre, valor)`, `load(nombre, defecto)`, `http_get(url, función)`, `http_post(url, datos, función)` |
| Tiempo | `every(segundos, función)`, `after(segundos, función)` |

Cada componente tiene `get()`, `set(v)`, `show()`, `hide()`, `style(propiedad, valor)` y `remove()`.

## Juegos 2D
```rynk
game = create_game("Ejemplo", 640, 420)
player = sprite("#3b82f6", 300, 100, 40, 40)
player.gravity = true

function update():
    if key("left"): player.move(-5)
    if key("right"): player.move(5)
    if key("space") and player.on_ground: player.vy = -13
    game.text("x = " + player.x, 14, 30)

game.start()
```

- Juego: `start()`, `stop()`, `background(color)`, `set_gravity(n)`, `camera(x, y)`, `text(texto, x, y, color, tamaño)`, `particles(x, y, color, cantidad)`, `width`, `height`, `mouse_x`, `mouse_y`, `mouse_down`.
- `sprite(color o imagen, x, y, ancho, alto)`: `x`, `y`, `vx`, `vy`, `gravity`, `on_ground`, `visible`, `frames`, `move(dx, dy)`, `collides(otro)`, `remove()`.
- `key(tecla)`, `beep(frecuencia, ms)`, `play_sound(archivo, repetir)`.
- `update()` se ejecuta 60 veces por segundo. Las imágenes van en `assets/`.

## Limitaciones actuales
No hay generación de `.exe`, gestor de paquetes, depurador, tuplas, conjuntos, tipado, funciones asíncronas, cadenas tipo f-string ni múltiples ventanas. No se ha probado en Windows real. Ver [ESTADO.md](ESTADO.md).

## Guía para asistentes de IA
Al escribir RYNK usa solo lo descrito aquí. No uses `print`, `def __init__`, `super()`, `lambda`, `None`, `True`, f-strings ni módulos de Python. Usa `show`, `function init(self)`, `function(x) => ...`, `null` y `true`.
