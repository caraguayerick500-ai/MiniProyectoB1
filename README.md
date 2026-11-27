# MiniProyectoB1
# *Higher Order Functions* en Criptografía
 
| | |
|---|---|
| **Universidad** | Universidad Técnica Particular de Loja (UTPL) |
| **Carrera** | Computación |
| **Asignatura** | Programación Funcional y Reactiva |
| **Estudiante** | Erick Xavier Caraguay Banegas |
| **Docente** | Ing. Luis Santiago Quiñones Cuenca |
| **Fecha de entrega** | Semana 8 |
 
---
 
## Objetivos
 
- Aplicar los conocimientos sobre **funciones de orden superior** (*Higher Order Functions*).
- Utilizar **funciones como parámetros** para definir estrategias de cifrado dinámicas.
- Implementar operaciones de transformación sobre **colecciones inmutables** (`map`).
- Implementar un **manejo adecuado de excepciones** y validación de datos.
---
 
## Descripción del trabajo
 
Se construyó un **motor de cifrado** en Scala: una función que recibe como parámetro **otra función** (la estrategia de cifrado) y la aplica a cada carácter de un mensaje. El motor no sabe *cómo* se cifra; solo sabe *recorrer* el mensaje y *aplicar* la función recibida.
 
```
procesarMensaje(mensaje, clave, funcionCifrado)
                                └── cesar  o  xor
```
 
Se implementaron dos estrategias:
 
| Método | Fórmula | Tipo |
|---|---|---|
| **César** (desplazamiento) | `E(x, k) = (pos(x) + k) mod 26` | Sustitución alfabética |
| **XOR** (lógico) | `E(x, k) = ASCII(x) ⊕ k` | Operación a nivel de bits |
 
Además, se validan los siguientes errores:
 
- Cadenas de texto **vacías o nulas**.
- **Claves inválidas** (fuera de rango).
- **Caracteres no soportados** por cada método.
---
 
## Marco teórico
 
### Función de orden superior (HOF)
Es una función que **recibe otra función como parámetro** y/o **devuelve una función** como resultado. En Scala las funciones son *ciudadanos de primera clase*: se pueden guardar en variables, pasar como argumentos y retornar.
 
```scala
// El tercer parámetro es una FUNCIÓN que recibe (Char, Int) y devuelve Char
def procesarMensaje(mensaje: String, clave: Int, cifrado: (Char, Int) => Char): Try[String]
```
 
### `map` sobre colecciones inmutables
`map` aplica una función a **cada elemento** de una colección y devuelve una **nueva** colección, sin modificar la original. Un `String` en Scala se comporta como una colección de `Char`:
 
```scala
"AD".map(c => (c + 1).toChar)   // "BE"
```
 
### `Try`, `Success` y `Failure`
`Try[T]` representa un cálculo que puede salir bien (`Success(valor)`) o fallar (`Failure(excepción)`). Así los errores se manejan como **valores**, sin interrumpir el programa:
 
```scala
Try(10 / 0) match {
  case Success(v) => println(v)
  case Failure(e) => println(s"Error: ${e.getMessage}")
}
```
 
### Operador XOR (`^`)
Compara dos números bit a bit: el resultado es `1` si los bits son **distintos** y `0` si son **iguales**.
 
| A | B | A ⊕ B |
|:-:|:-:|:-:|
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 0 |

---
 
## Actividad 1: Implementación de funciones
 
### 1.1 Función de orden superior `procesarMensaje`
 
```scala
import scala.util.{Try, Success, Failure}
 
def procesarMensaje(mensaje: String, clave: Int, cifrado: (Char, Int) => Char): Try[String] =
  Try {
    if (mensaje == null || mensaje.isEmpty)
      throw new IllegalArgumentException("El mensaje no puede ser nulo ni vacio")
    mensaje.map(c => cifrado(c, clave))
  }
```
 
**Explicación:**
 
| Elemento | Función |
|---|---|
| `mensaje: String` | Texto a cifrar o descifrar |
| `clave: Int` | Valor numérico de la clave |
| `cifrado: (Char, Int) => Char` | **Función recibida como parámetro** (estrategia) |
| `mensaje.map(...)` | Aplica la estrategia a **cada carácter** y genera un nuevo `String` |
| `Try { ... }` | Captura cualquier excepción lanzada dentro (validaciones del mensaje **y** de la estrategia) |
| `Try[String]` | El resultado es `Success(texto)` o `Failure(error)` |
 
### 1.2 Estrategia César
 
```scala
val cesar: (Char, Int) => Char = (c, k) => {
  if (k < -25 || k > 25)
    throw new IllegalArgumentException(s"Clave Cesar invalida ($k). Debe estar entre -25 y 25")
  if (c < 'A' || c > 'Z')
    throw new IllegalArgumentException(s"Caracter no soportado por Cesar: '$c'. Solo se permiten letras A-Z")
  val pos      = c - 'A'                    // A=0, B=1, ..., Z=25
  val nuevaPos = ((pos + k) % 26 + 26) % 26 // +26 evita residuos negativos al descifrar
  (nuevaPos + 'A').toChar
}
```
 
- `c - 'A'` convierte la letra en su posición (A=0 … Z=25).
- Se aplica `(pos + k) mod 26`. Se suma `26` y se vuelve a aplicar `% 26` porque en Scala `%` puede devolver negativos (por ejemplo `-2 % 26 = -2`), lo que pasaría al descifrar con `k = -3`.
- `+ 'A'` regresa la posición a letra.
### 1.3 Estrategia XOR
 
```scala
val xor: (Char, Int) => Char = (c, k) => {
  if (k < 0 || k > 127)
    throw new IllegalArgumentException(s"Clave XOR invalida ($k). Debe estar entre 0 y 127")
  if (c < 32 || c > 126)
    throw new IllegalArgumentException(s"Caracter no soportado por XOR: '$c' (codigo ${c.toInt})")
  val resultado = c ^ k                     // operador ^ = XOR bit a bit
  if (resultado < 32 || resultado > 126)
    throw new IllegalArgumentException(s"'$c' ^ $k = $resultado no es un caracter imprimible")
  resultado.toChar
}
```
 
- Se usa el operador **`^`** dentro de la función lambda, como pide el enunciado.
- Solo se aceptan caracteres **ASCII imprimibles** (32–126) para que el texto cifrado se pueda mostrar y volver a descifrar.
### 1.4 Reglas de validación definidas
 
| Validación | César | XOR |
|---|---|---|
| Mensaje vacío o nulo |  Error |  Error |
| Rango de clave válido | `-25` a `25` | `0` a `127` |
| Caracteres permitidos | Letras mayúsculas `A–Z` | ASCII imprimible (32–126) |
| Resultado permitido | Siempre `A–Z` | Debe ser ASCII imprimible |
 
### 1.5 Función para mostrar resultados
 
```scala
def mostrar(descripcion: String, resultado: Try[String]): Unit = resultado match {
  case Success(texto) => println(s"[OK]    $descripcion -> $texto")
  case Failure(error) => println(s"[ERROR] $descripcion -> ${error.getMessage}")
}
```
 
---
 
## Actividad 2: Pruebas de cifrado y descifrado
 
### Ejemplo del enunciado: "AD" con k = 1
 
| Letra | Posición | (pos + 1) mod 26 | Resultado |
|:-:|:-:|:-:|:-:|
| A | 0 | (0 + 1) mod 26 = 1 | **B** |
| D | 3 | (3 + 1) mod 26 = 4 | **E** |
 
**Resultado:** `"BE"` 
 
### 2.1 Caso César
 
```scala
val cesarCifrado    = procesarMensaje("FUNCIONAL", 3, cesar)
val cesarDescifrado = cesarCifrado.flatMap(texto => procesarMensaje(texto, -3, cesar))
mostrar("Cifrar \"FUNCIONAL\" con k = 3", cesarCifrado)
mostrar("Descifrar con k = -3", cesarDescifrado)
```
 
> Se usa `flatMap` para encadenar: el descifrado solo se ejecuta si el cifrado fue `Success`.
 
**Cifrado (k = 3):**
 
| Letra | pos(x) | (pos + 3) mod 26 | Cifrado |
|:-:|:-:|:-:|:-:|
| F | 5 | 8 | **I** |
| U | 20 | 23 | **X** |
| N | 13 | 16 | **Q** |
| C | 2 | 5 | **F** |
| I | 8 | 11 | **L** |
| O | 14 | 17 | **R** |
| N | 13 | 16 | **Q** |
| A | 0 | 3 | **D** |
| L | 11 | 14 | **O** |
 
**Resultado:** `"FUNCIONAL"` → `"IXQFLRQDO"`
 
**Descifrado (k = −3):**
 
| Letra | pos(x) | (pos − 3) mod 26 | Descifrado |
|:-:|:-:|:-:|:-:|
| I | 8 | 5 | **F** |
| X | 23 | 20 | **U** |
| Q | 16 | 13 | **N** |
| F | 5 | 2 | **C** |
| L | 11 | 8 | **I** |
| R | 17 | 14 | **O** |
| Q | 16 | 13 | **N** |
| D | 3 | 0 | **A** |
| O | 14 | 11 | **L** |
 
**Resultado:** `"IXQFLRQDO"` → `"FUNCIONAL"`  Se recupera el mensaje original.
 
### 2.2 Caso XOR
 
```scala
val xorCifrado    = procesarMensaje("scala", 5, xor)
val xorDescifrado = xorCifrado.flatMap(texto => procesarMensaje(texto, 5, xor))
mostrar("Cifrar \"scala\" con k = 5", xorCifrado)
mostrar("Volver a aplicar XOR con k = 5", xorDescifrado)
```
 
**Paso detallado para la letra `'s'`:**
 
```
's'  = 115 = 0111 0011
 5   =   5 = 0000 0101
             ─────────  XOR
             0111 0110 = 118 = 'v'
```
 
**Cifrado (k = 5):**
 
| Carácter | ASCII | Cálculo | Res. ASCII | Cifrado |
|:-:|:-:|:-:|:-:|:-:|
| s | 115 | 115 ⊕ 5 | 118 | **v** |
| c | 99 | 99 ⊕ 5 | 102 | **f** |
| a | 97 | 97 ⊕ 5 | 100 | **d** |
| l | 108 | 108 ⊕ 5 | 105 | **i** |
| a | 97 | 97 ⊕ 5 | 100 | **d** |
 
**Resultado:** `"scala"` → `"vfdid"`
 
**Volver a aplicar XOR con la misma clave (k = 5):**
 
| Carácter | ASCII | Cálculo | Res. ASCII | Resultado |
|:-:|:-:|:-:|:-:|:-:|
| v | 118 | 118 ⊕ 5 | 115 | **s** |
| f | 102 | 102 ⊕ 5 | 99 | **c** |
| d | 100 | 100 ⊕ 5 | 97 | **a** |
| i | 105 | 105 ⊕ 5 | 108 | **l** |
| d | 100 | 100 ⊕ 5 | 97 | **a** |
 
**Resultado:** `"vfdid"` → `"scala"` Se recupera el mensaje usando **la misma función y la misma clave**.
 
---
 
## Actividad 3: Manejo de errores
 
Se forzaron fallos para demostrar que el programa **no se detiene**: cada error queda capturado dentro de un `Failure` y se muestra un mensaje claro.
 
```scala
mostrar("Mensaje vacio", procesarMensaje("", 3, cesar))
mostrar("Mensaje nulo", procesarMensaje(null, 3, cesar))
mostrar("Cesar con clave muy grande (k = 30)", procesarMensaje("FUNCIONAL", 30, cesar))
mostrar("Cesar con caracter especial", procesarMensaje("HOLA@", 3, cesar))
mostrar("XOR con clave excesivamente grande (k = 500)", procesarMensaje("scala", 500, xor))
mostrar("XOR con caracter no ASCII", procesarMensaje("cafeé", 5, xor))
mostrar("XOR con resultado no imprimible (k = 100)", procesarMensaje("scala", 100, xor))
```
 
| # | Prueba | Tipo de error | Mensaje capturado |
|:-:|---|---|---|
| 1 | `""` | Cadena vacía | El mensaje no puede ser nulo ni vacio |
| 2 | `null` | Cadena nula | El mensaje no puede ser nulo ni vacio |
| 3 | César, `k = 30` | Clave inválida | Clave Cesar invalida (30). Debe estar entre -25 y 25 |
| 4 | César, `"HOLA@"` | Carácter no soportado | Caracter no soportado por Cesar: '@' |
| 5 | XOR, `k = 500` | Clave excesivamente grande | Clave XOR invalida (500). Debe estar entre 0 y 127 |
| 6 | XOR, `"cafeé"` | Carácter no soportado | Caracter no soportado por XOR: 'é' (codigo 233) |
| 7 | XOR, `k = 100` | Resultado no imprimible | 's' ^ 100 = 23 no es un caracter imprimible |
 
---
 
## Resultados de la ejecución
 
Salida obtenida en consola:
 
```
===== EJEMPLO DEL ENUNCIADO =====
[OK]    Cesar "AD" con k = 1 -> BE
 
===== CASO CESAR =====
[OK]    Cifrar "FUNCIONAL" con k = 3 -> IXQFLRQDO
[OK]    Descifrar con k = -3 -> FUNCIONAL
 
===== CASO XOR =====
[OK]    Cifrar "scala" con k = 5 -> vfdid
[OK]    Volver a aplicar XOR con k = 5 -> scala
 
===== MANEJO DE ERRORES =====
[ERROR] Mensaje vacio -> El mensaje no puede ser nulo ni vacio
[ERROR] Mensaje nulo -> El mensaje no puede ser nulo ni vacio
[ERROR] Cesar con clave muy grande (k = 30) -> Clave Cesar invalida (30). Debe estar entre -25 y 25
[ERROR] Cesar con caracter especial -> Caracter no soportado por Cesar: '@'. Solo se permiten letras A-Z
[ERROR] XOR con clave excesivamente grande (k = 500) -> Clave XOR invalida (500). Debe estar entre 0 y 127
[ERROR] XOR con caracter no ASCII -> Caracter no soportado por XOR: 'é' (codigo 233)
[ERROR] XOR con resultado no imprimible (k = 100) -> 's' ^ 100 = 23 no es un caracter imprimible
```
 
📸 **Captura de la ejecución:**
 
<!-- Reemplaza con tu captura real: guarda la imagen en la carpeta img/ -->
![Ejecución del programa](img/ejecucion.png)
 
**Resumen:**
 
| Caso | Entrada | Clave | Salida | Estado |
|---|---|:-:|---|:-:|
| Ejemplo | `AD` | 1 | `BE` | ✅ |
| César – cifrar | `FUNCIONAL` | 3 | `IXQFLRQDO` | ✅ |
| César – descifrar | `IXQFLRQDO` | −3 | `FUNCIONAL` | ✅ |
| XOR – cifrar | `scala` | 5 | `vfdid` | ✅ |
| XOR – descifrar | `vfdid` | 5 | `scala` | ✅ |
| Errores (7 pruebas) | — | — | Capturados con `Failure` | ✅ |
 
---
 
## 💭 Preguntas para reflexionar
 
### 1. ¿Por qué el método XOR es su propia función inversa utilizando el mismo operador `^`, mientras que el César requiere invertir el signo de la clave?
 
Por las **propiedades del operador XOR**:
 
- `a ⊕ a = 0` (un número XOR consigo mismo da cero)
- `a ⊕ 0 = a` (XOR con cero no cambia nada)
- Es **asociativo**
Entonces, al aplicar XOR dos veces con la misma clave:
 
```
(x ⊕ k) ⊕ k = x ⊕ (k ⊕ k) = x ⊕ 0 = x
```
 
A nivel de bits, XOR **invierte** los bits donde la clave tiene `1`; aplicarlo otra vez los vuelve a invertir y quedan como al inicio. Por eso la misma función sirve para cifrar y descifrar:
 
```scala
procesarMensaje("scala", 5, xor)   // Success("vfdid")
procesarMensaje("vfdid", 5, xor)   // Success("scala")
```
 
En cambio, el César usa una **suma**: `(pos + k) mod 26`. Sumar dos veces la misma clave **no** regresa al original, sino que desplaza aún más (`pos + 2k`). La operación inversa de la suma es la **resta**, por eso se necesita `-k`:
 
```
((pos + k) − k) mod 26 = pos
```
 
```scala
procesarMensaje("FUNCIONAL", 3, cesar)   // Success("IXQFLRQDO")
procesarMensaje("IXQFLRQDO", 3, cesar)   // Success("LATIOUTGR")  ✗ se desplaza más
procesarMensaje("IXQFLRQDO", -3, cesar)  // Success("FUNCIONAL")  ✓
```
 
### 2. ¿Qué ventajas ofrece el uso de `map` sobre un bucle `for` tradicional en este contexto?
 
| `map` (funcional) | `for` tradicional (imperativo) |
|---|---|
| Expresa **qué** se hace: “transformar cada carácter” | Expresa **cómo**: índices, contador, acumulador |
| **No modifica** el mensaje original (inmutabilidad) | Suele usar variables mutables (`var`, `StringBuilder`) |
| Una sola línea, menos código | Más líneas y más propenso a errores (índices fuera de rango) |
| Combina directamente con HOF: recibe la función de cifrado | Hay que llamar a la función manualmente dentro del bucle |
| Encaja con `Try`: si un carácter falla, falla todo el cálculo | Requiere controlar el error a mano dentro del bucle |
 
Comparación en Scala:
 
```scala
// Con map (usado en el proyecto)
mensaje.map(c => cifrado(c, clave))
 
// Con bucle tradicional
val sb = new StringBuilder
for (i <- 0 until mensaje.length) {
  sb.append(cifrado(mensaje.charAt(i), clave))
}
sb.toString
```
 
Con `map` el código es más corto, más legible y no tiene estado mutable, lo que lo hace más fácil de probar y razonar.
 
### 3. ¿Cómo ayuda el tipado estático a prevenir errores al pasar funciones como argumentos?
 
En Scala el parámetro de la HOF tiene un **tipo exacto**: `(Char, Int) => Char`. El compilador verifica **antes de ejecutar** que cualquier función que se pase cumpla ese contrato:
 
```scala
procesarMensaje("scala", 5, xor)                        // ✓ compila: (Char, Int) => Char
 
val malo: (String, Int) => String = (s, k) => s * k
procesarMensaje("scala", 5, malo)                       // ✗ error de compilación: tipo incorrecto
 
procesarMensaje("scala", 5, (c: Char) => c)             // ✗ error: le falta el parámetro Int
 
procesarMensaje("scala", 5, (c, k) => c ^ k)            // ✗ error: devuelve Int, no Char
procesarMensaje("scala", 5, (c, k) => (c ^ k).toChar)   // ✓ compila
```
 
Ventajas:
 
- **Detecta errores en compilación**, no cuando el programa ya está corriendo.
- Sirve como **documentación**: con solo ver la firma se sabe qué función se espera.
- **Inferencia de tipos**: en `(c, k) => ...` no hay que escribir los tipos, Scala sabe que `c` es `Char` y `k` es `Int`.
- Garantiza que cualquier nueva estrategia de cifrado sea **compatible** con el motor.
---
 
## Conclusiones
 
- Las **funciones de orden superior** permiten separar el *motor* (recorrer el mensaje) de la *estrategia* (cómo cifrar). Con una sola función `procesarMensaje` se aplicaron dos cifrados distintos, y se podrían agregar más sin modificarla.
- `map` permitió transformar el mensaje carácter por carácter de forma **inmutable**, clara y en una sola línea.
- El uso de `Try`, `Success` y `Failure` hizo que los errores (mensaje vacío o nulo, claves inválidas, caracteres no soportados) se manejen como **valores**, sin detener el programa.
- Se comprobó que **XOR es su propia inversa** (`"scala" → "vfdid" → "scala"` con `k = 5`), mientras que **César requiere la clave negativa** (`"FUNCIONAL" → "IXQFLRQDO" → "FUNCIONAL"` con `k = 3` y `k = −3`).
- El **tipado estático** de Scala garantiza en tiempo de compilación que las funciones pasadas como argumento tengan la firma correcta.
---
 
## Cómo ejecutar el proyecto
 
**Requisitos:** JDK 11 o superior y [sbt](https://www.scala-sbt.org/) (o IntelliJ IDEA con el plugin de Scala).
 
```bash
git clone https://github.com/TU_USUARIO/hof-criptografia-scala.git
cd hof-criptografia-scala
sbt run
```
 
También se puede ejecutar con [Scala CLI](https://scala-cli.virtuslab.org/):
 
```bash
scala-cli run src/main/scala/Main.scala
```
 
---
 
## 📖 Referencias
 
- Scala Documentation. *Higher-Order Functions*. https://docs.scala-lang.org/tour/higher-order-functions.html
- Chiusano, P., & Bjarnason, R. (2014). *Functional Programming in Scala*. Manning Publications.
- 
 
