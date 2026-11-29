# AI Cluster Simulation (EntrenadOS)

Simulación de un sistema operativo distribuido, escrita en C, que administra un cluster dedicado al entrenamiento de modelos de inteligencia artificial.

Es un trabajo práctico grupal de la materia Sistemas Operativos (UTN FRBA, segundo cuatrimestre de 2026). Yo trabajé en el módulo Planificador junto a un compañero.

## El problema

Los usuarios envían trabajos de entrenamiento, llamados **Jobs**, que esperan en cola hasta que el cluster tiene recursos para ejecutarlos. Un Job es un programa que repite un ciclo: trae un lote de datos, lo procesa hacia adelante, calcula las correcciones hacia atrás y actualiza el modelo.

Esto plantea tres desafíos:

- Hay más Jobs que unidades de ejecución, así que hay que **planificarlos**.
- Los Jobs pueden usar más memoria que la disponible, así que hace falta **memoria virtual**.
- Un entrenamiento puede durar días, así que su avance tiene que poder **guardarse y recuperarse**.

## Arquitectura

El sistema se compone de cuatro módulos independientes, que corren como procesos separados (incluso en distintas máquinas) y se comunican por sockets TCP.

```mermaid
graph LR
    Core -->|dispatch / interrupt| Planificador
    Core --> Placa
    Planificador --> Placa
    Planificador --> Storage
```

| Módulo | Qué hace | Equivale en un sistema operativo a |
|---|---|---|
| **Planificador** | Administra los Jobs y decide cuál ejecuta | Kernel |
| **Core** | Ejecuta las instrucciones de los Jobs | CPU y MMU |
| **Placa** | Administra la memoria | Memoria principal y swap |
| **Storage** | Guarda los checkpoints | File system |

La carpeta `utils` contiene el código compartido de conexión y serialización.

## Cómo funciona

### Recorrido de un Job

1. El Planificador crea el Job y lo deja en **NEW**. La Placa carga sus instrucciones.
2. Cuando el grado de multiprogramación lo permite, pasa a **READY**.
3. Cuando hay un Core libre, el algoritmo de planificación lo elige y pasa a **EXEC**.
4. El Core pide cada instrucción a la Placa, la ejecuta y revisa si llegó una interrupción.
5. El Job deja el Core si pide una operación que lo bloquea, si le falta una página en memoria, si se le termina el quantum o si finaliza.
6. Si se bloqueó, vuelve a **READY** cuando termina la operación.
7. Al terminar pasa a **EXIT**, se libera su memoria y se informan sus estadísticas.

### Planificador

Maneja un modelo de cinco estados. El planificador de largo plazo controla el ingreso de Jobs y el de corto plazo asigna los Cores con uno de tres algoritmos, elegido por configuración:

- **FIFO:** ejecuta en orden de llegada, sin desalojo.
- **Round Robin:** cada Job ejecuta durante un quantum y vuelve a la cola si no terminó.
- **HRRN:** elige el Job con mayor tasa de respuesta, calculada con el tiempo de espera y la duración estimada de la próxima ráfaga.

También atiende las syscalls y ofrece tres servicios de entrada/salida, cada uno con su propia cola:

- **Loader:** carga datos desde un archivo a la memoria del Job.
- **Labeler:** carga en memoria caracteres ingresados por teclado.
- **Logger:** escribe contenido de la memoria en un archivo de reportes.

Si un Core se desconecta, el Job que estaba ejecutando vuelve a READY.

### Core

Ejecuta el ciclo de instrucción: **fetch, decode, execute y check interrupt**. Soporta instrucciones aritméticas, saltos, operaciones de entrenamiento (`FORWARD`, `BACKWARD` y `UPDATE`, representadas con aritmética de enteros) y syscalls. Su MMU traduce las direcciones lógicas del Job a direcciones físicas.

### Placa

Administra la memoria con **paginación bajo demanda**: una página se carga en un marco recién cuando se usa. Si no hay marcos libres, elige una víctima con **LRU** o **Clock Modificado** y, si fue modificada, la guarda en el **Offload**, que funciona como área de swap. Las páginas en uso se bloquean (*page locking*) para que no puedan ser reemplazadas.

### Storage

Implementa un file system de tipo **FAT** sobre un archivo, con superbloque, tabla de asignación, directorio y bloques de datos. Permite guardar, cargar y eliminar **checkpoints**, que son copias con nombre de la memoria de un Job. Usa **journaling** de tipo redo para recuperarse de caídas.

## Conceptos aplicados

Planificación de procesos, hilos, sincronización con mutex y semáforos, productor-consumidor, interrupciones, syscalls, memoria virtual, algoritmos de reemplazo, file systems y comunicación por red.

## Cómo ejecutarlo

Requiere Linux, `gcc`, `make`, la biblioteca `readline` y [so-commons-library](https://github.com/sisoputnfrba/so-commons-library) instalada.

Compilar desde la raíz del repositorio:

```bash
for module in storage placa planificador core; do make -C "$module"; done
```

Antes de ejecutar, revisar las IPs, los puertos y las rutas de los archivos `.config`.

Iniciar cada módulo en una terminal distinta, en este orden y partiendo de la raíz:

```bash
cd storage && ./bin/storage storage.config
```

```bash
cd placa && ./bin/placa placa_prueba_planificacion.config
```

```bash
cd planificador && ./bin/planificador planificador_prueba_planificacion1.config job_inicial.txt
```

```bash
cd core && ./bin/core core.config 1
```

Los Jobs de ejemplo están en la carpeta `scripts`.
