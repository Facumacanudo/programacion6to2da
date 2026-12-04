<div align="center">

# Sistema de Turnos

**Aplicación de consola en Java para registrar personas, asignar turnos y atender por orden de llegada.**<br>
Profesora: Dolores Bengochea 6to2da G1


![Java](https://img.shields.io/badge/Java-8%2B-orange?logo=openjdk&logoColor=white)
![Tipo](https://img.shields.io/badge/Aplicaci%C3%B3n-de%20consola-blue)
![Dependencias](https://img.shields.io/badge/Dependencias-ninguna-brightgreen)
![QA](https://img.shields.io/badge/QA-aprobado-success)

</div>

---

##  Contenido

- [Sobre el proyecto](#-sobre-el-proyecto)
- [Funcionalidades](#-funcionalidades)
- [Ejecución](#-ejecución)
- [Ejemplo de uso](#-ejemplo-de-uso)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Estructuras de datos](#-estructuras-de-datos)
- [Validaciones](#-validaciones)
- [Pruebas](#-pruebas)
- [Limitaciones y mejoras](#-limitaciones-y-mejoras)
- [Pregunstas Frecuentes](#-FAQs)
- [Autor](#-autor)

---

## Sobre el proyecto

Permite registrar personas, asignarles turnos, **atender siempre al siguiente por orden de llegada**, ver los turnos pendientes y cancelarlos.

Trabajo práctico de Programación que integra **programación estructurada**, **POO** (clases, constructores, encapsulamiento) y una **estructura dinámica**: una **cola FIFO**.

##  Funcionalidades

| Opción | Función | Descripción |
|:---:|---|---|
| `1` | Registrar persona | Guarda nombre y apellido, DNI y teléfono. No permite DNI repetido. |
| `2` | Mostrar personas registradas | Lista todas las personas cargadas en una tabla. |
| `3` | Asignar turno | Asigna un turno a una persona registrada y lo ubica al final de la cola. |
| `4` | Atender siguiente | Atiende al primero de la cola y muestra quién sigue. |
| `5` | Ver turnos pendientes | Muestra la cola completa en orden de llegada. |
| `6` | Cancelar turno | Cancela un turno pendiente por su número, previa confirmación. |
| `0` | Salir | Termina el programa. |

##  Ejecución

**Requisitos:** Java 8 o superior. No usa librerías externas.

Desde la terminal, dentro de la carpeta del proyecto:

```bash
javac *.java
java Main
```

También se puede abrir la carpeta en un IDE (IntelliJ, Eclipse, NetBeans o VS Code) y ejecutar la clase `Main`.

## Ejemplo de uso

```text
  +========================================+
  |           SISTEMA DE TURNOS            |
  +========================================+
  |  1. Registrar persona                  |
  |  2. Mostrar personas registradas       |
  |  3. Asignar turno                      |
  |  4. Atender siguiente                  |
  |  5. Ver turnos pendientes              |
  |  6. Cancelar turno                     |
  |  0. Salir                              |
  +----------------------------------------+
  |  Turnos en espera: 2                   |
  +----------------------------------------+
  Elija una opcion: 4

  >> ATENDER SIGUIENTE
  [OK] Atendiendo ahora:
      Turno nro : 1
      Persona   : Fran Foglia (DNI 30123456)
      Motivo    : Control general
  Quedan 1 en espera. Sigue: Benja Wendt (turno 2)
```

## Estructura del proyecto

```text
SistemaTurnos/
├── Main.java        → Arranca el programa y repite el menú hasta salir
├── Pantallas.java   → Todo lo que ve y escribe el usuario (menú y las 6 opciones)
├── Functions.java   → Lógica del sistema; es el único que habla con Database
├── Database.java    → Guarda los datos: lista de personas y cola de turnos
├── Persona.java     → Modelo de persona y sus validaciones
└── Turno.java       → Modelo de turno y sus validaciones
```

### Responsabilidades

| Clase | Qué hace |
|---|---|
| **Main** | Crea los objetos y los conecta entre sí. No tiene lógica. |
| **Pantallas** | Pide datos, llama a `Functions` y muestra los resultados. No valida reglas de negocio. |
| **Functions** | Aplica las reglas del sistema (DNI único, un turno pendiente por persona, etc.). |
| **Database** | Almacena los datos y devuelve copias, para que nadie modifique las estructuras sin pasar por el sistema. |
| **Persona** y **Turno** | Representan los datos y validan sus propios campos. |

### Diagrama de clases

```mermaid
classDiagram
    class Main {
        +main(args)$
    }
    class Pantallas {
        -Functions functions
        +mostrarMenu()
        +registrarPersona()
        +mostrarPersonas()
        +asignarTurno()
        +atenderSiguiente()
        +verPendientes()
        +cancelarTurno()
    }
    class Functions {
        -Database db
        +registrarPersona() Persona
        +asignarTurno() Turno
        +atenderSiguiente() Turno
        +cancelarTurno() boolean
    }
    class Database {
        -ArrayList~Persona~ personas
        -Queue~Turno~ pendientes
        -int proximoNumero
        +encolar(turno)
        +desencolar() Turno
        +verProximo() Turno
    }
    class Persona {
        -String nombre
        -String dni
        -String telefono
    }
    class Turno {
        -int numero
        -Persona persona
        -String motivo
    }

    Main --> Database : Modifica
    Main --> Functions : Utiliza
    Main --> Pantallas : Utiliza
    Pantallas --> Functions : Utiliza
    Functions --> Database : Utiliza
    Database o-- Persona : Modifica
    Database o-- Turno : Modifica
    Turno --> Persona : pertenece a
```

## Estructuras de datos

| Estructura | Dónde | Por qué |
|---|---|---|
| **Cola FIFO** (`Queue` con `LinkedList`) | Turnos pendientes | Los turnos se atienden por orden de llegada: sale primero quien entró primero. |
| **Lista** (`ArrayList`) | Personas registradas | Hay que agregar, recorrer y buscar por DNI. |

**Operaciones de la cola:**

| Operación | Método | Uso en el sistema |
|---|---|---|
| enqueue | `offer` | Asignar turno |
| dequeue | `poll` | Atender siguiente |
| peek | `peek` | Ver quién sigue |
| quitar uno | `remove` | Cancelar turno |

##  Validaciones

| Dato | Regla | Mensaje si falla |
|---|---|---|
| Nombre y apellido | No vacío, máximo 25 caracteres | El nombre no puede estar vacío / no puede superar los 25 caracteres |
| DNI | Solo números, 7 u 8 dígitos, no repetido | El DNI debe tener 7 u 8 números / El DNI ya está registrado a nombre de: ... |
| Teléfono | Solo números, entre 6 y 15 dígitos | El teléfono debe tener entre 6 y 15 números |
| Motivo del turno | No vacío, máximo 67 caracteres | El motivo no puede estar vacío / no puede superar los 67 caracteres |
| Asignar turno | La persona debe estar registrada y no tener otro turno pendiente | No hay ninguna persona registrada con ese DNI / Esa persona ya tiene un turno pendiente |
| Atender, ver o cancelar | Si no hay datos, se avisa sin cerrar el programa | No hay turnos pendientes / No hay un turno pendiente con ese número |
| Menú | Solo se aceptan números del 0 al 6 | Opción inválida. Elija de 0 a 6 |

##  Pruebas

### Prueba de escritorio

Seguimiento de la cola con tres turnos:

| Paso | Operación | Cola (frente → final) |
|:---:|---|---|
| 1 | Asignar turno a Ana | `[T1-Ana]` |
| 2 | Asignar turno a Luis | `[T1-Ana, T2-Luis]` |
| 3 | Asignar turno a Mia | `[T1-Ana, T2-Luis, T3-Mia]` |
| 4 | Atender siguiente | `[T2-Luis, T3-Mia]` (sale Ana) |
| 5 | Atender siguiente | `[T3-Mia]` (sale Luis) |

<details>
<summary><b>Pruebas funcionales (17 casos)</b></summary>

<br>

| Caso | Resultado |
|---|---|
| Registrar persona con datos válidos | ✅ Correcto |
| Nombre vacío | ✅ Se rechaza |
| Nombre mayor a 25 caracteres | ✅ Se rechaza |
| DNI con letras | ✅ Se rechaza |
| DNI con 6 o 9 caracteres | ✅ Se rechaza |
| DNI duplicado | ✅ Se rechaza e informa el nombre de la persona registrada |
| Teléfono con letras | ✅ Se rechaza |
| Teléfono fuera de 6 a 15 dígitos | ✅ Se rechaza |
| Motivo vacío | ✅ Se rechaza |
| Asignar turno a persona inexistente | ✅ Se rechaza |
| Segundo turno pendiente para la misma persona | ✅ Se rechaza |
| Atender con cola vacía | ✅ Muestra aviso |
| Atención por orden de llegada (FIFO) | ✅ Correcta |
| Cancelación confirmada | ✅ Correcta |
| Cancelación de turno inexistente | ✅ Muestra aviso |
| Opción inválida en el menú | ✅ Muestra error y vuelve al menú |
| Listas vacías | ✅ Muestran aviso |

</details>

> **Resultado de QA:** aprobado con observaciones menores. El proyecto compila y los flujos principales funcionan.

##   FAQs

## 1. ¿Diferencia entre clase y objeto?
La clase es el molde y el objeto es una copia concreta hecha con ese molde. Persona es la clase: define que toda persona tiene nombre, DNI y teléfono. new Persona("Fran Foglia", "30123456", "2257123456") es un objeto. En el programa hay muchos objetos de Persona y de Turno.

## 2. ¿Qué datos guarda cada clase y qué responsabilidad tiene?

Persona: nombre, DNI y teléfono. Representa a la persona y valida sus datos.
Turno: número, persona y motivo. Representa un turno y valida el motivo.
Database: la lista de personas, la cola de turnos y el próximo número. Solo guarda y entrega datos.
Functions: guarda la Database. Aplica las reglas (DNI único, atender al siguiente, cancelar).
Pantallas: guarda Functions y el Scanner. Habla con el usuario: pide datos y muestra resultados.
Main: no guarda datos. Crea los objetos y repite el menú.

## 3. ¿Para qué sirve el constructor?
Para crear el objeto ya con sus datos y validarlos en ese momento. En Persona, si el DNI no tiene 7 u 8 números, el constructor lanza un error y la persona no se crea. Así no puede existir una persona con datos inválidos.

## 4. ¿Qué estructuras de control usaron y por qué?

do-while: repite el menú hasta que se elige 0. Se usa do-while porque el menú tiene que mostrarse al menos una vez.
switch: elige qué pantalla ejecutar según la opción.
if: valida los datos y los casos especiales (estructura vacía, DNI repetido).
for y for-each: recorren la lista y la cola, por ejemplo en buscarPersona y en esSoloDigitos.
try-catch: captura los errores de validación y muestra el mensaje sin cerrar el programa.

## 5. ¿Por qué una cola? ¿Qué se ejecuta primero?
Porque los turnos se atienden por orden de llegada: el primero que llega es el primero que sale (FIFO). Una pila atendería primero al último en llegar, lo cual sería injusto.

Entra por el final con offer (al asignar turno).
Sale por el frente con poll (al atender).
peek muestra quién sigue sin sacarlo.

Sale primero el turno de menor número. Para las personas usamos una lista porque solo hay que agregar, recorrer y buscar por DNI, y no importa el orden de salida.

## 6. ¿Qué pasa si no hay elementos o el dato es inválido?

Cola vacía: poll devuelve null, el programa lo detecta y muestra "No hay turnos pendientes".
Lista vacía: muestra un aviso en lugar de una tabla vacía.
Dato inválido: el constructor o el setter lanza una excepción, Pantallas la captura y muestra [ERROR] con el motivo. No se guarda nada y el programa sigue.
Letras en el menú: leerEntero devuelve -1, el switch cae en default y avisa "Opción inválida".

## 7. ¿Qué pruebas hicieron?

Una prueba de escritorio de la cola paso a paso: se asignan 3 turnos y se atiende, mostrando cómo cambia la cola en cada paso.
17 pruebas funcionales ejecutando el programa: datos válidos, DNI con letras o largo incorrecto, DNI repetido, teléfono inválido, motivo vacío, atender con la cola vacía, el orden FIFO, cancelar un turno que existe y uno que no, y opciones inválidas del menú. Todas dieron el resultado esperado.

## Autor

**Facundo Lopez Mendoza**
Programación · 6to 2da · G1
