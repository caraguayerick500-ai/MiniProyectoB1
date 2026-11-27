```scala
import scala.util.{Try, Success, Failure}

def procesarMensaje(mensaje: String, clave: Int, cifrado: (Char, Int) => Char): Try[String] = {
  if (mensaje == null || mensaje.isEmpty) {
    Failure(new IllegalArgumentException("El mensaje no puede ser nulo ni vacio"))
  } else {
    Try(mensaje.map(c => cifrado(c, clave))) // captura errores lanzados por la estrategia
  }
}


//METODO CESAR
val cesar: (Char, Int) => Char = (c, k) => {
  if (k < -25 || k > 25)
    throw new IllegalArgumentException(s"Clave Cesar invalida ($k). Debe estar entre -25 y 25")
  if (c < 'A' || c > 'Z')
    throw new IllegalArgumentException(s"Caracter no soportado por Cesar: '$c'. Solo se permiten letras A-Z")
  val pos      = c - 'A'                    // A=0, B=1, ..., Z=25
  val nuevaPos = ((pos + k) % 26 + 26) % 26 // +26 evita residuos negativos al descifrar
  (nuevaPos + 'A').toChar
}

procesarMensaje("AD",1,cesar)
val cesarCifrado = procesarMensaje("FUNCIONAL", 3, cesar)
val cesarDescifrado = cesarCifrado.flatMap(texto => procesarMensaje(texto, -3, cesar))


//METODO XOR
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

procesarMensaje("scala",5,xor)
val xorCifrado    = procesarMensaje("scala", 5, xor)
val xorDescifrado = xorCifrado.flatMap(texto => procesarMensaje(texto, 5, xor))


//MANEJO DE EXCEPCIONES
procesarMensaje("", 3, cesar)
procesarMensaje(null, 3, cesar)
procesarMensaje("FUNCIONAL", 30, cesar)
procesarMensaje("HOLA@", 3, cesar)

procesarMensaje("scala", 500, xor)
procesarMensaje("cafeé", 5, xor)
procesarMensaje("scala", 100, xor)
```
