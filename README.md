# Conexión Ambato — APE 4 · Fase 2

Red social dinámica implementada como **multilista** con nodos propios, sin `HashMap`, `HashSet`, `ArrayList` ni `LinkedList`.

**Asignatura:** Estructura de Datos — Universidad Técnica de Ambato (FISEI), Ingeniería en Software, Tercero B
**Docente:** Ing. José Rubén Caiza Caizabuano, PhD.
**Autor:** Andres Llamuca

## Descripción

La Fase 1 definió una red de 6 usuarios y 5 amistades. La Fase 2 conserva esa red como estado inicial y agrega operaciones de actualización y relaciones dirigidas de seguimiento.

- **Vértices:** `P01` Lucas, `P02` Sofía, `P03` Mateo, `P04` Valeria, `P05` Daniel, `P06` Camila.
- **AMISTAD:** recíproca, se guarda como dos aristas (una en cada vértice).
- **SEGUIR:** dirigida, se guarda como una sola arista desde quien sigue hacia el seguido.
- No se permiten lazos ni relaciones duplicadas del mismo tipo.

## Estructura

```
src/
├── modelo/
│   ├── TipoRelacion.java   # enum AMISTAD, SEGUIR
│   ├── Persona.java        # usuario y nombre
│   ├── Vertice.java        # nodo de la lista de personas (con su lista de aristas)
│   └── Arista.java         # nodo de la lista de relaciones
├── negocio/
│   └── RedSocial.java      # operaciones y validaciones
└── app/
    └── Main.java           # demostración de la secuencia de comprobación y menú (-i)
test/
└── pruebas/
    └── PruebasRedSocial.java   # pruebas automatizadas (55 verificaciones)
.github/workflows/ci.yml        # compila y ejecuta las pruebas en cada push
```

## Requisitos

JDK 11 o superior (probado con Java 21; el flujo de GitHub usa Java 17).

## Compilar y ejecutar

**Linux / macOS**
```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src test -name "*.java")
java -cp out app.Main                      # demostración
java -cp out app.Main -i                   # además abre el menú interactivo
java -cp out pruebas.PruebasRedSocial      # pruebas automatizadas
```

**Windows (PowerShell)**
```powershell
mkdir out
javac -encoding UTF-8 -d out (Get-ChildItem -Recurse src,test -Filter *.java).FullName
java -cp out app.Main
java -cp out pruebas.PruebasRedSocial
```

> Si en consola salen mal las tildes: `java -Dfile.encoding=UTF-8 -cp out app.Main`

## Operaciones de `RedSocial`

| Operación | Resultado | Regla principal |
|---|---|---|
| `registrarPersona(u, n)` | `true/false` | Rechaza usuario vacío, repetido, con espacios o comas |
| `eliminarPersona(u)` | `true/false` | Elimina el vértice y todas las aristas entrantes |
| `agregarAmistad(a, b)` | `true/false` | Dos aristas AMISTAD; sin lazos ni duplicados |
| `seguir(a, b)` | `true/false` | Una arista dirigida SEGUIR |
| `eliminarAmistad(a, b)` | `true/false` | Quita ambas aristas AMISTAD |
| `dejarDeSeguir(a, b)` | `true/false` | Quita solo la arista SEGUIR |
| `listarAmigos` / `listarSeguidos` / `listarSeguidores` | texto o `null` | `null` si el usuario no existe |
| `contarAmigos(u)` | entero | `-1` si el usuario no existe |
| `mostrarRed()` | texto | Todos los vértices con sus aristas |

El identificador se normaliza a minúsculas: `P01` y `p01` son la misma cuenta.

## Complejidad

`V` es el número de personas y `A` el de aristas almacenadas (cada amistad aporta dos).

| Operación | Costo |
|---|---|
| buscar / registrar | O(V) |
| agregarAmistad, seguir, eliminarAmistad, dejarDeSeguir, listarAmigos, listarSeguidos, contarAmigos | O(V + grado) |
| eliminarPersona, listarSeguidores, mostrarRed | O(V + A) |

## Resultado esperado de la demostración

```
registrarPersona(P01, Lucas) -> true
...
Personas: 6 | Amistades: 5 | Aristas internas: 10
Grados (P01..P06): 3, 2, 2, 2, 1, 0
listarAmigos(P01) -> Valeria, Mateo, Sofía
listarSeguidores(P01) -> Camila, Mateo
eliminarPersona(P01) -> true
registrarPersona(P02, otro nombre) -> false
agregarAmistad(P03, P03) -> false
```

Como cada arista se inserta al comienzo de su lista, los listados muestran primero las relaciones más recientes.

# Diagrama de clases - Simulador de capa fisica y de enlace

Todas las clases de logica son de utilidad: solo tienen metodos `public static` y
constructor privado, por eso no se crean objetos de ellas. Las unicas clases que
se instancian son `CamposTrama` y `ResultadoHamming`, que solo guardan datos.

```mermaid
classDiagram
    direction TB

    class Main {
        <<utility>>
        +main(String[] args) void$
        -enviar(Scanner in, boolean conErrores) void$
        -pedirPosiciones(Scanner in, int cantidadNiveles) int[]$
    }
    class ConversorBits {
        <<utility>>
        +textoABits(String texto) int[]$
        +bitsATexto(int[] bits) String$
    }
    class Trama {
        <<utility>>
        +armar(int[] datos) int[]$
        +leer(int[] trama) CamposTrama$
    }
    class Manchester {
        <<utility>>
        +codificar(int[] trama) int[]$
        +decodificar(int[] senal) int[]$
    }
    class Canal {
        <<utility>>
        +alterar(int[] senal, int[] posiciones) int[]$
    }
    class Receptor {
        <<utility>>
        +recibir(int[] senal) void$
    }
    class Hamming {
        <<utility>>
        +longitudPalabra(int nDatos) int$
        +codificar(int[] datos) int[]$
        +decodificar(int[] palabra) ResultadoHamming$
        +extraerDatos(int[] palabra) int[]$
    }
    class Checksum {
        <<utility>>
        +calcular(int[] datos) int[]$
        +verificar(int[] datos, int[] checksum) boolean$
    }
    class CRC {
        <<utility>>
        +calcular(int[] datos) int[]$
        +verificar(int[] datos, int[] crc) boolean$
    }
    class CamposTrama {
        +boolean valida
        +String motivo
        +int longitudCaracteres
        +int[] cabecera
        +int[] palabraHamming
        +int[] checksum
        +int[] crc
        +CamposTrama(int, int[], int[], int[], int[])
        +invalida(String motivo) CamposTrama$
    }
    class ResultadoHamming {
        +int SIN_ERROR$
        +int CORREGIDO$
        +int DOBLE_ERROR$
        +int[] datos
        +int estado
        +int posicionError
        +ResultadoHamming(int[], int, int)
    }
    class Bits {
        <<utility>>
        +concatenar(int[]... partes) int[]$
        +subarreglo(int[] bits, int desde, int hasta) int[]$
        +aTexto(int[] bits) String$
        +aEntero(int[] bits) int$
        +deEntero(int valor, int cantidadBits) int[]$
    }
    class Constantes {
        <<utility>>
        +int MAX_CARACTERES$
        +int BITS_POR_CARACTER$
        +int MAX_BITS_DATOS$
        +int[] BANDERA$
        +int BITS_BANDERA$
        +int BITS_SENTIDO$
        +int SENTIDO_ENVIO$
        +int SENTIDO_RECEPCION$
        +int BITS_LONGITUD$
        +int BITS_CABECERA$
        +int BITS_CHECKSUM$
        +int[] GENERADOR_CRC$
        +int BITS_CRC$
    }

    Main "1" ..> "1" ConversorBits : textoABits
    Main "1" ..> "1" Trama : armar
    Main "1" ..> "1" Manchester : codificar
    Main "1" ..> "1" Canal : alterar
    Main "1" ..> "1" Receptor : recibir

    Receptor "1" ..> "1" Manchester : decodificar
    Receptor "1" ..> "1" Trama : leer
    Receptor "1" ..> "1" ConversorBits : bitsATexto
    Receptor "1" ..> "1" Hamming : extraerDatos, decodificar
    Receptor "1" ..> "1" Checksum : verificar
    Receptor "1" ..> "1" CRC : verificar
    Receptor "1" ..> "1" CamposTrama : lee
    Receptor "1" ..> "1" ResultadoHamming : lee

    Trama "1" ..> "1" Hamming : codificar, longitudPalabra
    Trama "1" ..> "1" Checksum : calcular
    Trama "1" ..> "1" CRC : calcular
    Trama "1" --> "0..1" CamposTrama : crea
    Hamming "1" --> "1" ResultadoHamming : crea

    Main ..> Bits
    Receptor ..> Bits
    Trama ..> Bits
    Checksum ..> Bits
    CRC ..> Bits

    Main ..> Constantes
    ConversorBits ..> Constantes
    Trama ..> Constantes
    Hamming ..> Constantes
    Checksum ..> Constantes
    CRC ..> Constantes
```

## Cardinalidades y notas

| Relacion | Cardinalidad | Explicacion |
|---|---|---|
| Main -> Receptor, Trama, etc. | 1 a 1 | Main llama una vez a cada clase por mensaje enviado |
| Trama -> CamposTrama | 1 a 0..1 | `Trama.leer` devuelve un `CamposTrama`; si la trama esta danada devuelve uno "invalida" (con `valida = false`) |
| Hamming -> ResultadoHamming | 1 a 1 | `Hamming.decodificar` devuelve siempre un `ResultadoHamming` |
| Receptor -> CamposTrama / ResultadoHamming | 1 a 1 | Los lee, no los crea |

Tamanos de los arreglos de `CamposTrama`:

| Campo | Cantidad de bits |
|---|---|
| `cabecera` | 13 (`BITS_CABECERA`: bandera 8 + sentido 1 + longitud 4) |
| `palabraHamming` | `Hamming.longitudPalabra(n)`, n = 7 a 70 bits de datos (de 12 a 78 bits) |
| `checksum` | 16 (`BITS_CHECKSUM`) |
| `crc` | 16 (`BITS_CRC`) |

`longitudCaracteres` va de 1 a 10 (`MAX_CARACTERES`).

## Reparto de clases

| Persona | Clases |
|---|---|
| 1 - Jeremy Torosina | `ConversorBits`, `Hamming` |
| 2 - Andres Llamuca | `Constantes`, `Checksum`, `CRC`, `Trama`, `Main` |
| 3 - Joseph Romo | `Manchester`, `Canal`, `Receptor` |
| Compartidas | `Bits`, `CamposTrama`, `ResultadoHamming` |
