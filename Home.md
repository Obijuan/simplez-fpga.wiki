# Procesador SIMPLEZ F

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-II-01.png)

# Repositorio

[Acceso al repositorio](https://github.com/Obijuan/simplez-fpga)

# Contenido

* [Resumen](#resumen)
* [Introducción](#introducci%C3%B3n)
* [Características de Símplez](#caracter%C3%ADsticas-de-simplez)
  * [Simplez F](#simplez-f)
* [FPGA y herramientas libres](#fpga-y-herramientas-libres)
* [Materiales](#materiales)
* [Descripción de Simplez-F](#descripci%C3%B3n-de-simplez-f)
  * [Los pines](#los-pines)
  * [Simplez en la placa Alhambra-II](#simplez-en-la-placa-alhambra-ii)
  * [Formato de instrucción](#formato-de-instrucci%C3%B3n)  
  * [Repertorio de Instrucciones](#repertorio-de-instrucciones)
  * [Periféricos](#perif%C3%A9ricos)
  * [Directivas del ensamblador](#directivas-del-ensamblador)  
* [Ejemplos "Hola mundo" de programación](#ejemplos-hola-mundo-de-programaci%C3%B3n)  
  * [leds_on.asm: Encender todos los leds](#leds_onasm-encender-todos-los-leds)
  * [sec.asm: Secuencia de 2 estados por los LEDs](#secasm-secuencia-de-2-estados-por-los-leds)
  * [eco.asm: Sacar por la pantalla todo lo enviado por el teclado](#ecoasm-sacar-por-la-pantalla-todo-lo-enviado-por-el-teclado)  
* [Manual de uso](#manual-de-uso)  
  * [Instalación de las herramientas](#instalaci%C3%B3n-de-las-herramientas)  
    * [Herramientas de síntesis](#herramientas-de-s%C3%ADntesis)  
      * [Paso 1: Instalación de Icestudio](#paso-1-instalaci%C3%B3n-de-icestudio)
      * [Paso opcional: Instalación de APIO](#paso-opcional-instalaci%C3%B3n-de-apio)
    * [Paso 2: Instalación de la Toolchain de Simplez](#paso-2-instalaci%C3%B3n-de-la-toolchain-de-simplez)  
    * [Paso 3: Descargar la carpeta de trabajo de Simplez-FPGA](#paso-3-descargar-la-carpeta-de-trabajo-de-simplez-fpga)  
    * [Opcional: Herramienta de Simulación](#opcional-herramienta-de-simulaci%C3%B3n)  
      * [Sistemas Linux](#sistemas-linux)
      * [Windows](#windows)
      * [MAC](#mac)
  * [Probando ejemplos en Simplez](#probando-ejemplos-en-simplez)
    * [Ensamblando programas](https://github.com/Obijuan/simplez-fpga/wiki#ensamblando-programas)
    * [Sintetizando el procesador con el programa en memoria](#sintetizando-el-procesador-con-el-programa-en-memoria)  
    * [Hacer reset y arrancar el programa](#hacer-reset-y-arrancar-el-programa)
  * [Simulando ejemplos en el PC con ssim](#simulando-ejemplos-en-el-pc-con-ssim)  
    * [Simplez1.asm: Simulando la suma de dos números](#simplez1asm-simulando-la-suma-de-dos-n%C3%BAmeros)  
    * [Simulación paso a paso](#simulaci%C3%B3n-paso-a-paso)  
  * [Más ejemplos de programación de Simplez](#m%C3%A1s-ejemplos-de-programaci%C3%B3n-de-simplez)  
* [Bootloader y cargador sboot](#bootloader-y-cargador-sboot)  
  * [Grabando el bootloader](#grabando-el-bootloader)  
  * [Ejemplo: boot_02_sec1.asm](#ejemplo-boot_02_sec1asm)  
    * [Cargando el ejemplo con sboot](#cargando-el-ejemplo-con-sboot)  
  * [Más ejemplos](#m%C3%A1s-ejemplos)  
  * [Sboot en modo test](#sboot-en-modo-test)  
  * [Sboot en modo interactivo](#sboot-en-modo-interactivo)  
* [Inicializando un programa](#inicializando-un-programa)  
* [Simulación Hardware](#simulaci%C3%B3n-hardware)
* [Implementación](#implementaci%C3%B3n)  
  * [Entidad símplez](#entidad-s%C3%ADmplez)  
    * [Parámetros](#par%C3%A1metros)  
    * [Pines](#pines)  
  * [Diagrama de bloques](#diagrama-de-bloques)  
  * [Recursos](https://github.com/Obijuan/simplez-fpga/wiki#recursos)
  * [Análisis de tiempos](https://github.com/Obijuan/simplez-fpga/wiki#an%C3%A1lisis-de-tiempo)
* [Autor](https://github.com/Obijuan/simplez-fpga/wiki#author)
* [Créditos](https://github.com/Obijuan/simplez-fpga/wiki#cr%C3%A9ditos)
* [Licencia](https://github.com/Obijuan/simplez-fpga/wiki#licencia)
* [Referencias](https://github.com/Obijuan/simplez-fpga/wiki#referencias)
* [Enlaces](https://github.com/Obijuan/simplez-fpga/wiki#enlaces)

# Resumen

Implementación del **procesador simplez en Verilog**, y sintetizado en la **FPGA** de la tarjeta [Alhambra-II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki). Además se ha creado la [Toolchain-Simplez](https://pypi.python.org/pypi/toolchain-simplez/0.0.12), que contiene un **ensamblador** (SASM), para traducir los ficheros en ensamblador de simplez a su código máquina, un **simulador en consola** (SSIM), que permite comprobar si un programa ha funcionado correctamente y un **cargador** (SBOOT), para subir programas a Simplez desde el PC

Todas las herramientas son **libres y multiplataforma**, por lo que se podría usar **desde cualquier sistema operativo**. Los pantallazos de esta documentación están hechos para el **sistema operativo GNU/Linux Ubuntu 22.04 LTS**, que es el que tiene instalado el autor

# Introducción

**Simplez** es un _ordenador ficticio_ creado por el profesor **Gregorio Fernández** para explicar los **principios básicos** de la arquitectura de los ordenadores [1]. Se trata de un **ordenador mínimo** que sirve de punto de partida, al que ir incorporando complejidad. Su objetivo es la docencia.

**Simplez F** es su implementación en una **FPGA**, de manera que Simplez pasa de ser un procesador ficticio a uno que podemos tocar físicamente. Como si lo hubiésemos comprado en una tienda. Está listo para programarlo.

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-II-02.jpg)

Muchos estudiantes de ingeniería tienen ese **gen maker** que les hace [aprender construyendo](https://www.youtube.com/watch?v=94_uaafCR0w). **Necesitan construir** para llegar a comprender en su totalidad los conceptos. O dicho de otra manera, si no pueden construir cosas con los conceptos que se les enseñan, entonces pierden el interés.

Ese era mi caso. Y aunque la asignatura de **Fundamentos de computadores**, donde aprendí Simplez, me enamoró, siempre se me quedó la espina clavada de no poder construir un Símplez real, para usarlo en proyectos reales, añadirle periféricos, ampliarlo, evolulcionarlo...

Por eso ha nacido **Simplez F**, una implementación de **Simplez en FPGA**, usando además **herramientas libres**. 

# Características de Simplez

Simplez es un **procesador educacional mínimo**, que tiene las siguientes caracterísiticas:

|   | Descripción  
|---|----
| **Tipo de arquitectura**  | CISC
| **Instrucciones** | Sólo 8: ST, LD, ADD, BR, BZ, CLR, DEC, HALT
| **Memoria RAM**   | 512 palabras de 12 bits
| **Registros**     | Sólo uno de 12 bits: Registro A 
| **Modos de direccionamiento** | Sólo uno: direccionamiento directo
| **Periféricos**:  | Teclado y pantalla, cada uno con dos registros (estado y datos), mapeados en memoria 

## Simplez-F

Simplez-F es su **implementación en FPGA** y tiene algunas cosas que difieren del simplez original:

* **Microcontrolador**: En vez de una cpu aislada, **Simplez-F es un microcontrolador** que incorpora una cpu de simplez, la memoria y los periféricos todo dentro del mismo chip (que es la FPGA). Hacia el exterior NO salen buses de datos ni direcciones, ya que todo está dentro (SoC)
* **Compatibilidad**: 100% compatible hacia atrás con Simplez: Todos los programas escritos para simplez funcionan en simplez-F sin hacer modificaciones
* **Instrucciones**: Todas las de simplez más una nueva: **WAIT**, que realiza una pausa de 200ms (aunque es un parámetro que se puede modificar al sintetizar). 
* **Periféricos**: Los mismos que simplez más un puerto de 8 bits conectado a 8 leds. Esto permite que los programan envíen notificaciones por los leds. La programación se hace más amena con leds :-)
* **Modo depuración**: Se configura en la síntesis. Permite conectar el registro A directamente al puerto de los leds, de forma que los 8 bits menos significativos se muestren en los leds. Muy útil para depurar
* **Velocidad de comunicación configurable**: La comunicación la pantalla y teclado se hace a la velocidad de 115200 baudios, pero es configurable mediante un parámetro en la síntesis
* **Pines**: El chip tiene los siguietes pines: clk, rstn, rx, tx, leds(8 bits), stop
* **Frecuencia**: Nominal: 12Mhz (reloj en la icezum Alhambra). Es la velocidad de funcionamiento normal
* **Frecuencia máxima**: 80Mhz

# FPGA y herramientas libres

Simplez-F está descrito en [lenguaje Verilog](https://es.wikipedia.org/wiki/Verilog) y se sintetiza en la [FPGA](https://es.wikipedia.org/wiki/Field_Programmable_Gate_Array) de la familia **iCE40** de Lattice, usando **sólo herramientas libres**: [Apio](https://github.com/FPGAwars/apio), [Apio IDE](https://github.com/FPGAwars/apio-ide) y [Icestudio](https://github.com/FPGAwars/icestudio). Todas estas herramientas están basadas en el proyecto [icestorm](http://www.clifford.at/icestorm/), creado por **Clifford Wolf**. Con estas herramientas se genera el fichero de configuración (bitstream) **simplez.bin** y se carga en la FPGA para que se "convierta" en el procesador Simplez.

Para la **simulación del hardware** también se usan exclusivamente **herramientas libres**, basadas en los proyectos [icarus verilog](http://iverilog.icarus.com/) y [gtkwave](http://gtkwave.sourceforge.net/)

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/tutorial-fpga-logo.png)

Al ser herramientas libres, **pertenecen al patrinomio tecnológico de la humanidad**. Son de todos nosotros. **El conocimiento** de cómo están creadas está disponible para que cualquiera de nosotros las pueda usar, estudiar, modificar, mejorar. Nos hace **independientes de los caprichos** de los fabricantes. Nos permiten hacer cosas con las FPGAs que **no habían sido previstas por los fabricantes**. Y lo más importante, nos permiten que su desarrollo se haga dentro de la **comunidad**, evolucionándolo entre todos.

Simplez es un **procesador educativo**, cuya finalidad es **transmitir conocimientos de arquitectura de ordenadores**. Este conocimiento es **universal**, y tiene todo el sentido del mundo transmitirlo usando **herramientas de nuestro patrimonio tecnológico**, que también nos pertenecen a todos.

# Materiales

Para **materializar a Simplez-F** sólo se necesita disponer de una placa con una **FPGA libre**, de la **familia ICE40** de Lattice, y un ordenador con cualquier sistema operativo (GNU/Linux, Mac, Windows). [En este tutorial se describen varias de estas placas con FPGAs](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/wiki/V%C3%ADdeo-3:-La-Icezum-Alhambra-y-otras-placas-con-FPGAs-libres), donde se podría meter Simplez-F

En esta documentación se está usando la placa [Alhambra II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki), que se puede conseguir a través de [AlhambraBits](https://alhambrabits.com/buy/)

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-II-03.jpg)

En versiones anteriores se utilizó la placa Icestick y la Icezum Alhambra:
* [Version 1.3: Icezum Alhambra](https://github.com/Obijuan/simplez-fpga/wiki/Simplez-F.-Version-1.3-Icezum-Alhambra-(Obsoleta))  
* [Versión 1.2: Icestick](https://github.com/Obijuan/simplez-fpga/wiki/Simplez-F.-Version-1.2-Icestick-(Obsoleta))  

# Descripción de Simplez-F

**Breve descripción** del procesador **Simplez-F**

## Los pines

Los **pines** que conectan el "chip" simplez F con el exterior se muestran en la siguiente figura:

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/simplez-f-pinout.png)

Se resumen en esta tabla:

| Nombre Pin  | Tipo       | bits| Descripción
|-------------|------------|------|-------
| **clk**     |  Entrada   |  1   | Reloj
| **rstn**    |  Entrada   |  1   | Reset (activo a nivel bajo) 
| **rx**      |  Entrada   |  1   | Recepción de datos serie (Teclado)
| **tx**      |  Salida    |  1   | Envío de datos serie (Pantalla)
| **stop**    |  Salida    |  1   | Indica que Simplez ha ejecutado la instrucción HALT
| **leds**    |  Salida    |  8   | Puerto de salida de 8 bits

## Simplez en la placa Alhambra-II

El chip simplez-F se sintetiza en la FPGA de la [Alhambra-II](https://github.com/FPGAwars/Alhambra-II-FPGA/wiki)  

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/simplez-alhambra-ii-blocks.svg)

En ella se encuentran el **resto de componentes** usados:
* **Reloj de 12Mhz**, que se introduce por el pin de `clk` de Simplez-F
* El **pin de stop** se saca al exterior de la placa, por el pin **D13** (para conectar un LED externo)
* Los **8 leds verdes** conectados a los pines de salida LEDs
* Un **conversor USB-serie** del que se conecta la señal DTR al pin de reset. Esto permite realizar el reset de simplez desde el ordenador externo. También se conectan los pines `tx` y `rx` para realizar la comunicación con el PC

La **Alhambra-II** se conecta al ordenador externo por el **usb**, a través de un **cable USB - microUSB** (como el de los móviles). Esto nos permite utilizar el teclado para enviar datos a simplez y la pantalla para recibirlos

## Formato de instrucción

En simplez, cada instrucción se almacena en **una única posición de memoria**. Por ello, las instrucciones son de **12 bits**, el mismo tamaño que las palabras de memoria

El **formato** es el siguiente:

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/simplez-instr-format.png)

Cada instrucción tiene **2 campos**:
* **CO**: Código de operación. Es un valor de **3 bits** que indica el **tipo de instrucción**
* **CD**: Campo de dirección. Valor de **9 bits** para **acceder** a cualquiera de las **512 posiciones de la memoria**

## Repertorio de instrucciones

| Código (CO) | Nemónico | Usa CD | Descripción 
|-------------|----------|--------|-------------
| 0           | ST       | si     | Almacenar el registro A en la posicion de memoria indicada en el campo CD
| 1           | LD       | si     | Cargar en el registro A el dato de la posición de memoria indicada en el campo CD
| 2           | ADD      | si     | Sumar al registro A el dato de la posición de memoria indicada en el campo CD
| 3           | BR       | si     | Bifurcación incondicional. La siguiente instrucción a ejecutar será la que se encuentre en la direccion cD
| 4           | BZ       | si     | Bifurcación condicional. Si la última operación realizada ha dado como resultado 0, la siguiente instrucción a ejecutar será la que se encuentre en la dirección CD. En caso contrario se ejecuta la que esté a continuación
| 5           | CLR      | no     | Poner a 0 el registro A
| 6           | DEC      | no     | Decrementar el registro A en una unidad
| 7           | ---      | ---    | Se trata de una Instrucción extendida: consultar la tabla de instrucciones extendidas

Si los 3 bits de CO están a 1, significa que se trata de una **instrucción extendida**. En ese caso, se tiene también en cuenta el siguiente bit, de forma que se tiene un **código de operación extendida** (COE) de 4 bits

| COE   |  Nemónico  | Descripción
|-------|------------|------------
| 0xE   |  HALT      | Parar la ejecución de instrucciones. Activar el pin stop
| 0xF   |  WAIT      | Realizar una pausa de 200ms

## Periféricos

Los **periféricos** se encuentra **mapeados** en las **últimas posiciones de la memoria**. El acceso a ellos es exactamente igual que el acceso a las posiciones de memoria. Con LD se hace una lectura y con ST una escritura

| Dirección  | Tipo    | Periférico | Descripción
|------------|---------|------------|--------------
| 507        |  Salida | 8 LEDs | Puerto de salida de 8 bits (los 8 menos significativos), conectados a los 8 LEDs de la tarjeta Icezum Alhambra. Permite que nuestros programas puedan encenderlos y apagarlos
| 508        | Entrada | Estado Pantalla | Registro de estado de la pantalla. Si vale 1, significa que está lista para recibir datos
| 509        | Salida  | Datos pantalla  | Registro de la pantalla. Una escritura en este puerto envía el dato a la pantalla (sólo los 8 bits menos significativos del registro A)
| 510        | Entrada | Estado teclado  | Registro de estado del teclado. Si vale 1, significa que hay un carácter esperando a ser leido
| 511        | Entrada | Datos teclado   | Registro de datos del teclado. Se lee el dato recibido (sólo 8 bits)

## Directivas del ensamblador

Las **directivas del ensamblador** que están implementadas en el **SASM** (_Simplez Assembler_), desarrollado en este proyecto son:

|  Directiva   | Descripción
|--------------|------------
|  ORG dir     | Establecer la dirección donde situar el siguiente dato / instrucción. El parámetro _dir_ es un número de entre 0 y 511 (9 bits)
|  DATA val    | Situar un dato de valor _val_ en la posición actual de memoria. El parámetro _val_ es un número entre 0 y 4095 (12 bits)
|  RES num     | Reservar el numero de palabras de memoria indicadas
| etiq EQU val | Definir una etiqueta con nombre _etiq_ y cuyo valor es _val_

# Ejemplos hola mundo de programación

En la carpeta **asm** del proyecto hay más ejemplos. Aquí se muestran algunos muy sencillos para hacerse una idea. Estos ejemplos se han hecho para **cargarse a partir de la dirección 0**, al inicio.  En una mejora posterior, se ha añadido un **bootloader** a Simplez de forma que se pueden cargar los programas muy fácilmente usando la herramienta **sboot** (ver apartado _Bootloader y Cargador sboot_). En estos casos los programas deben comenzar en la dirección `h'40`  (org h'40)

## leds_on.asm: Encender todos los leds

El programa "**hola mundo**" es el más sencillo: **encender todos los leds**. Para ello se escribe el valor hexadecimal `H'FF` en la dirección **507**, donde están mapeados los LEDs, y se ejecuta la instrucción HALT para terminar (esto hace que se encienda active la señal stop, conectada al pin D13, indicando que el procesador está parado. Si hemos conectado un LED externo en D13, se encenderá)

```asm
;-- Programas de ejemplo para Simplez
;-- leds_on.asm: Encender todos los leds

    LD /val    ; Cargar en A valor a enviar al puerto de los leds
    ST /LEDS   ; Escribir valor en el puerto de leds
    HALT       ; Terminar

;-- Datos
val  DATA H'FF   ;-- Valor a sacar por los leds

;------ PERIFERICO: puerto de leds ------------------
          ORG 507
LEDS      DATA    0  ;-- Todo lo escrito aqui se saca por los leds
```

## sec.asm: Secuencia de 2 estados por los leds

Este ejemplo envía **2 valores diferentes** al puerto de los **leds**. Cada valor hace que se enciendan 2 leds. Los valores se van alternando uno a continuación del otro. Se usa la **instrucción WAIT** para hacer una pausa de 200ms

```asm
;-- Programas de ejemplo para Simplez
;-- sec.asm: Sacar una secuencia de 2 estados por los leds

loop
    LD /val1   ;-- Sacar valor 1 por los leds
    ST /LEDS
    WAIT       ; Pausa
    LD /val2   ;-- Sacar valor 2 por los leds
    ST /LEDS
    WAIT
    BR /loop   ;-- Repetir


;-- Datos
val1  DATA H'AA   ;-- Valor 1 de la secuencia
val2  DATA H'55   ;-- Valor 2 de la secuencia


;------ PERIFERICO: puerto de leds ------------------

          ORG 507

LEDS      DATA    0  ;-- Todo lo escrito aqui se saca por los leds
```

## eco.asm: Sacar por la pantalla todo lo enviado por el teclado

Este es un programa más largo, que lee todo lo **recibido** por el **teclado** y lo **saca** por la **pantalla**. Además, todo lo recibido se saca también por los **leds**

Se usa la **instrucción WAIT** al principio para emitir una ráfaga para indicar que el programa ha comenzado

```asm
;-- Programas de ejemplo para Simplez
;-- eco.asm: Se hace eco de lo recibido por el puerto serie y ademas se saca por los leds

;-- Lanzar una rafaga por los leds, para indicar que arranca el programa
        LD /cval1
        ST /LEDS
        WAIT
        CLR
        ST /LEDS

;-- Bucle principal: Incrementar contador cada vez que se recibe un caracter
main

       ;-- Esperar a que llegue un caracter
       LD /RXSTATUS
       BZ /main

       ;-- Leer caracter
       LD /RXDATA

       ;-- Sacarlo por los leds
       ST /LEDS

       ;-- Alcacenar caracter recibido
       ST /car

       ;-- Enviarlo de vuelta

txloop ;-- Esperar a que pantalla lista
       LD /TXSTATUS
       BZ /txloop

       ;-- Sacarlo por pantalla
       LD /car
       ST /TXDATA

       BR /main

;-- Variables y constantes
cval1  DATA  H'0F   ;-- Valor constante
car    DATA  0      ;-- Caracter recibido
;------ PERIFERICOS ------------------
          ORG 507
;-- LEDS
LEDS      DATA    0  ;-- 507: Escritura en leds

;--- PANTALLA
TXSTATUS  DATA    0  ;-- 508:  Registro de estado
TXDATA    DATA    0  ;-- 509:  Registro de datos

;-- Direcciones de acceso al teclado
RXSTATUS  DATA    0  ;-- 510:  Registro de estado
RXDATA    DATA    0  ;-- 511:  Registro de datos
```

# Manual de uso

En esta sección se muestran los **pasos necesarios** para poder crear nuestros **programas en Simplez** y ejecutarlos en la máquina física real

## Instalación de las herramientas

Usaremos dos tipos de herramientas, unas para la **síntesis** de Simplez-F en la FPGA y otras para **realizar la programación** (_toolchain de simplez_)

### Herramientas de Síntesis

La herramienta principal es [Icestudio](https://github.com/FPGAwars/icestudio), que es un entorno gráfico para hacer circuitos digitales

#### Paso 1: Instalación de Icestudio

Icestudio es una herramienta multiplataforma (Linux, Windows, Mac). [Seguir las instrucciones de instalación en la wiki de Icestudio](https://github.com/FPGAwars/icestudio/wiki/Installation)

Con esta herramienta podremos **sintetizar Simplez** con unos **pocos clicks** de ratón, desde el entorno gráfico. Es muy cómodo y fácil

#### Paso opcional: Instalación de APIO

[Apio](https://github.com/FPGAwars/apio) es una herramienta que nos permite sintetizar Simplez desde la **Consola** (y por eso, es la herramienta preferida de los desarrolladores/hackers). Está escrita en Python y se instala muy fácilmente con la herramienta pip, disponible con python

[Las instrucciones de instalación de apio están aquí](https://github.com/FPGAwars/apio/wiki/Installation)

Una vez instalado, abrimos una consola. Primero ejecutamos este comando para comprobar que está correctamente instalado: `apio --version`

```bash
obijuan@Hoth:~
$ apio --version
apio, version 0.9.5
```

Simplemente nos indica la versión. Ahora ejecutamos este otro para **instalar el resto de dependencias de apio**: `apio install -a`

```bash
obijuan@Hoth:~
$ apio install -a$ apio install -a
```

Por último, ejecutamos este otro comando para **habilitar el Driver** de la Alhambra-II: `apio drivers --enable`

```bash
obijuan@Hoth:~
$ apio drivers --enable
```

Tanto en Linux como mac nos pedirá **permisos de administración** para activar el driver. En windows debemos ser el administrador

### Paso 2: Instalación de la Toolchain de Simplez

Todas las herramientas para simplez están programadas en **python3**. Para instalarlas hay que ejecutar el comando: `sudo pip3 install toolchain-simplez`  

```bash
obijuan@Hoth:~
$ sudo pip3 install toolchain-simplez
```

También es posible instalarso **sin privilegios de root**. En ese caso hay que ejecutar: `pip3 install --user toolchain-simplez`

```bash
obijuan@Hoth:~
$ pip3 install --user toolchain-simplez
```

Para comprobar que se han instalado correctamente ejecutamos esto en la consola: `sasm -h`

```bash
obijuan@Hoth:~
$ sasm -h
usage: sasm [-h] [-verbose] [-o output] asmfile

Simplez assembler. The prog.list file with the machine code is generated as
output

positional arguments:
  asmfile     Simplez asembly file (.asm)

options:
  -h, --help  show this help message and exit
  -verbose    Verbose mode on
  -o output   Specify the output filename
```

### Paso 3: Descargar la carpeta de trabajo de Simplez-FPGA

* Nos **bajamos** este archivo **.zip** con todo el proyecto: [simplez-fpga-master.zip](https://github.com/Obijuan/simplez-fpga/archive/master.zip) y lo **descomprimimos**

* Opcionalmente, en vez de bajar el .zip, podemos clonar el respositorio (opción para desarrolladores): `git clone https://github.com/Obijuan/simplez-fpga`

```bash
obijuan@Hoth:~/Develop
$ git clone https://github.com/Obijuan/simplez-fpga
```

### Opcional: Herramienta de simulación

Opcionalmente, para los desarrolladores o personas interesadas en el funcionamiento interno de Simplez, se puede realizar una simulación usando la herramienta [GTKWave](http://gtkwave.sourceforge.net/)

#### Sistemas Linux

Se puede instalar directamente desde su página principal: [GTKWave](http://gtkwave.sourceforge.net/). En las distrubuciones de ubuntu/Debian se puede instalar directamente con:

```
sudo apt-get install gtkwave
```

#### Windows

Desde Windows se puede instalar muy fácilmente si ya tenemos instalado Apio. Sólo hay que ejecutar el siguiente comando:

```
  apio install gtkwave
```

#### MAC

Instalar directamente desde la página oficial de [GTKWave](http://gtkwave.sourceforge.net/)

## Probando ejemplos en Simplez

Para programar y ejecutar nuestros **programas en simplez** seguiremos los siguientes pasos:

### Ensamblando programas

1. **Editar/crear el programa en ensamblador**: Usamos cualquier **editor de texto** para crear el archivo con el programa de simplez en **lenguaje ensamblador**. En estos pasos usaremos el programa de ejemplo **leds_on.asm**, presentado en los apartados anteriores
 
2. **Ensamblar el programa**: Siempmre lo haremos desde el directorio `simplez-fpga/src`, que es donde se encuentran los ficheros de Simplez. **Desde este directorio** ensamblamos con el comando **sasm** (que es parte de las **toolchain-simplez**). Se nos generará el fichero **prog.list** con el código máquina (y el código ensamblador en los comentarios). Este fichero está en formato de memoria de verilog, de forma que en la síntesis se lee y se usa para inicializar la memoria. Los pasos son los siguientes:

Primero **ensamblamos** el ejemplo **leds_on.asm**: `sasm ../asm/leds_on.asm`
 
```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sasm ../asm/leds_on.asm
Assembler for the SIMPLEZ microprocessor (Version: v1.3)
Released under the GPL license

OK! Machine code for SIMPLEZ generated

File: prog.list
Size:   4 words
Code:   3 words
Data:   1 words
```
 
Podemos **visualizar** el fichero **prog.list** para comprobar que se ha generado el código máquina. Bien abriéndolo con un editor de texto, o en la propia consola (en línux):
 
 ```bash
$ cat prog.list
203   //-- [000]       LD /VAL ;-- VAL = H'003 
1FB   //-- [001]       ST /LEDS ;-- LEDS = H'1FB 
E00   //-- [002]       HALT
00F   //-- [003][VAL]  DATA H'00F

@1FB  //--             ORG 0x1FB
000   //-- [1FB][LEDS] DATA H'000
 ```
El ensamblador también nos informa del tamaño del programa en palabras, y cuales son código y cuales datos

Aquí se muestra un **pantallazo** en el terminal de **mi máquina**:

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/simplez-sasm-3.png)

### Sintetizando el procesador con el programa en memoria
 
3. **Realizar la síntesis**:  Se genera un bitstream con simplez con la memoria inicializada con el programa prog.list. Para ello hay que **arrancar Icestudio** y **abrir** el fichero **simplez-top.ice**
 
![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/simplez-icestudio-01.png)

Conectar la **Alhambra-II** al USB y pinchamos en el icono de **Descargar**, en la parte inferior derecha. Comienza la síntesis y se cargua el circuito en la FPGA

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/simplez-icestudio-02.png)  

Al cabo de **unos segundos** ya tendremos la **FPGA configurada**, y nos aparecerá una **notificación verde** en la parte inferior derecha

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/simplez-icestudio-03.png)
 
### Hacer reset y arrancar el programa

Para arrancar el programa hay que hacer un **reset de la placa**. Debido a un **bug** pendiente en la implementación de Simplez, la inicialización a veces falla. Para asegurarse de que arranca bien la **secuencia a ejecutar** es la siguiente:

1. **Apretar el pulsador de reset** situado en el extremo inferior derecho de la Alhambra-II

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-II-03-2.jpg)

2. **Apretar el pulsador SW2**, situado en la parte superior izquierda, para hacer un **reset de simplez**. 

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-II-04.jpg)

Esto hace que el **procesador arranque**, y que empiece a leer la insrucción que se encuentra en la **dirección 0**. En nuestro caso, como hemos cargado en la memoria el programa **leds_on**, que **enciende todos los leds**, lo que veremos en la placa será esto:

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-II-05.jpg)

Además, el reset de simplez está conectado a la **señal DTR** del puerto serie, de forma que **desde el ordenador podemos reiniciar a simplez** siempre que queramos. Ejecutando el programa **sreset** hacemos un reset de Simplez, por lo que el programa empezará a funcionar: `sreset`

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sreset
```

Opcionalmente, podemos **conectar** un LED a la **salida D13**, que se encenderá simepre que simplez ejecute la instrucción **HALT** y se pare. Puedes encontrar más información sobre cómo conectar LEDs a la Alhambra II en el **Cuaderno ténico 16 de FPGAs Libres**: [CT.16: Conexión de LEDs en la Alhambra II. Placa AP‐LED8‐THT](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.16:-Conexi%C3%B3n-de-LEDs-en-la-Alhambra-II.-Placa-AP%E2%80%90LED8%E2%80%90THT)  

En nuestro ejemplo del **led_on**, se encederán todos los LEDs verdes y luego el de HALT:

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-II-06.jpg)

## Simulando ejemplos en el PC con ssim

El **simulador ssim** es una **clase python** que nos permite **cargar un programa en código máquina**, ejecutarlo y observar el resultado. También es posible ejecutar las **instrucciones paso a paso**. Todo se hace en la línea de comandos, usando el intérprete de python en **modo interactivo**. Toda la simulación se hace en el ordenador. Nos permite detectar errores en nuestros programas en simplez, o verificar si funcionan correctamente

### Simplez1.asm: Simulando la suma de dos números

Es el primer ejemplo de programación de simplez que se encuentra en el libro [1], en el apartado 2.2 del capítulo 2:

```asm
        ld /num1
        add /num2
        st /suma
        HALT

num1    DATA H'7
num2    DATA H'8
suma    DATA 0
```

Simularemos el programa y comprobaremos que efectivamente se obtiene el resultado 15 y se almacena en la variable suma.

Seguimos los siguientes pasos:
1. **Ensamblar el programa**, obteniendo el código máquina en el fichero **prog.list**: `sasm ../asm/simplez1.asm`
 
 ```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sasm ../asm/simplez1.asm
Assembler for the SIMPLEZ microprocessor (Version: v1.3)
Released under the GPL license

OK! Machine code for SIMPLEZ generated

File: prog.list
Size:   7 words
Code:   4 words
Data:   3 words
 ```

2. **Arrancar el simulador**. El programa se encuentra en el directorio **toolchain-simplez**. Usamos el **intérprete de python en modo interactivo**: `python3 -i ../toolchain-simplez/ssim.py`  
También se puede usar el intérprete avanzado: **ipython3**: `ipython3 -i ../toolchain-simplez/ssim.py` (Es el que voy a usar en esta documentación)
 
```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ ipython3 -i ../toolchain-simplez/ssim.py
Python 3.10.12 (main, Mar 22 2024, 16:50:05) [GCC 11.4.0]
Type 'copyright', 'credits' or 'license' for more information
IPython 7.31.1 -- An enhanced Interactive Python. Type '?' for help.

prog.list loaded into memory!

In [1]:
```

Se carga el programa **prog.list** en memoria y nos aparece el prompt de python para introducir comandos
 

3. **Ver el programa cargado**. Ejecutamos el siguiente comando para comprobar las primeras posiciones de memoria:
 
 ```python
In [1]: s.list()
[000] LD /H'004;  [004]=007
[001] ADD /H'005;  [005]=008
[002] ST /H'006;  [006]=000
[003] HALT
[004] ST /H'007;  [007]=000
[005] ST /H'008;  [008]=000
[006] ST /H'000;  [000]=204
[007] ST /H'000;  [000]=204
[008] ST /H'000;  [000]=204
[009] ST /H'000;  [000]=204
 ```

En la izquierda, entre corchetes aparecen las **direcciones de memoria**. En la siguiente columna la **instrucción en ensamblador** correspondiente al código encontrado (interpretándolo como instrucción, aunque puede ser un dato). Como comentarios aparece el contenido de las posicones de memoria a las que se hace referencia en la instrucción. Así, por ejemplo, en la primera instrucción se carga en el contenido de la dirección 4 en el registro A. En la dirección 4 está almacenado el valor 7 (Se indica como [004]=007)

 4. **Ver las variables en memoria**. Después de la instrucción HALT se encuentran definidas las variables, cuyas posiciones son 4, 5 y 6. Podemos comprobar sus valores iniciales con el comando `s.mem(1)`  (Siendo 1 el número de bloques de 16 palabras a mostrar):
 ```python
In [2]: s.mem(1)
       0   1   2   3   4   5   6   7   8   9   A   B   C   D   E   F
[000] 204 405 006 E00 007 008 000 000 000 000 000 000 000 000 000 000 

In [3]: 
```

Vemos que los valores iniciales de estas variables, efectivamente son 7, 8 y 0

5. **Ejecutar el programa**. Tecleamos el comando `s.run()` para ejecutar el programa hasta que termine:

```python
In [3]: s.run()
Initial state:
PC = H'000
A = H'000
Z = 0
Next: [000] LD /H'004;  [004]=007

Executing: [000] LD /H'004;  [004]=007
Executing: [001] ADD /H'005;  [005]=008
Executing: [002] ST /H'006;  [006]=000
Executing: [003] HALT
HALT. xopcode: 14
PC = H'004
A = H'00F
Z = 0
Micro stopped! Halt executed

In [4]:
```

Al final se muestra el valor de los registros al terminar. El registro A contiene la suma de los dos (15), y el contador de programa (PC) apunta a la dirección 4
 
6. **Comprobar las variables**. Por último comprobamos las variables otra vez, para ver si se ha almacenado el resultado correctamente: `s.mem(1)`

```python3
In [4]: s.mem(1)
       0   1   2   3   4   5   6   7   8   9   A   B   C   D   E   F
[000] 204 405 006 E00 007 008 00F 000 000 000 000 000 000 000 000 000 

In [5]:
```

En la dirección 6 se ha guardado correctamente la suma

**Salimos del intérprete** de python **pulsando ctrl-d**

### Simulación paso a paso

Volvemos a cargar el mismo programa del apartado anterior: 

1. **Arrancamos el simulador**: igual que antes: `ipython3 -i ../toolchain-simplez/ssim.py`
 ```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ ipython3 -i ../toolchain-simplez/ssim.py
Python 3.10.12 (main, Mar 22 2024, 16:50:05) [GCC 11.4.0]
Type 'copyright', 'credits' or 'license' for more information
IPython 7.31.1 -- An enhanced Interactive Python. Type '?' for help.

prog.list loaded into memory!

In [1]:
```
 
2. **Ejecutando la primera instrucción**. Con el comando `s.step()` se ejecuta sólo la primera instrucción y se vuelve a la línea de comandos

```python
In [1]: s.step()
Initial state:
PC = H'000
A = H'000
Z = 0
Next: [000] LD /H'004;  [004]=007

Executing: [000] LD /H'004;  [004]=007
PC = H'001
A = H'007
Z = 0
Next: [001] ADD /H'005;  [005]=008

In [2]: 
```

Vemos el estado inicial de los registros y la instrucción que se va a ejecutar. Luego se ejecuta y se muestra el estado final de los registros. El contador de programa vale 1 (apuntando a la siguiente instrucción). En el registro A se ha cargado el valor 7, que es el que se ha leido de la posición 4

3. **Ejecución de la siguiente instrucción**. Repetimos:

```python
In [2]: s.step()
Executing: [001] ADD /H'005;  [005]=008
PC = H'002
A = H'00F
Z = 0
Next: [002] ST /H'006;  [006]=000

In [3]:
```

Se ejecuta la instrucción de la línea 1, que suma el valor de la posición 5 (que es 8) al registro A, por lo que pasa a valer 15 (0xF)

4. **Ejecución del resto de instrucciones**. Podemos seguir ejecutando paso a paso o podemos directamente ejecutar `s.run()` para que se ejecuten las instrucción desde la actual hasta el final:

```python
In [3]: s.run()
Executing: [002] ST /H'006;  [006]=000
Executing: [003] HALT
HALT. xopcode: 14
PC = H'004
A = H'00F
Z = 0
Micro stopped! Halt executed

In [4]: 
```

## Más ejemplos de programación de simplez

Los **5 ejemplos** de programación de simplez presentados en el **capítulo 2 del libro de referencia** [1] se han implementado y probado en Simplez-F. Se encuentran en el directorio `verilog/asm`:

|Fichero| Descripción
|--------------|------------
| [simplez1.asm](https://github.com/Obijuan/simplez-fpga/blob/master/verilog/asm/simplez1.asm) | Ejemplo 1: Suma de dos números
| [simplez2.asm](https://github.com/Obijuan/simplez-fpga/blob/master/verilog/asm/simplez2.asm) | Ejemplo 2: Suma de los diez primeros terminos de la sucesion de Fibonacci
| [simplez3.asm](https://github.com/Obijuan/simplez-fpga/raw/master/verilog/asm/simplez3.asm) | Ejemplo 3: Suma de cien números almacenados en la memoria (desde la 100 a la 149)
| [simplez4.asm](https://github.com/Obijuan/simplez-fpga/raw/master/verilog/asm/simplez4.asm) | Ejemplo 4: Intercambio de dos zonas de memoria: (Bloque 100-150 con bloque 200-250)
| [simplez5.asm](https://github.com/Obijuan/simplez-fpga/raw/master/verilog/asm/simplez5.asm) | Ejemplo 5: Subrutina. Resta de dos numeros

# Bootloader y Cargador sboot

Para **facilitar la carga de programas** en simplez, y sobre todo, para  **comprender mejor** cómo funcionan los **microcontroladores reales**, se ha creado un **Bootloader** en simplez. Está programado en ensamblador de simplez y se almacena a partir de la **dirección 0**. Ocupa 60 palabras de memoria

Una vez cargado, al arrancar simplez se ejecuta este bootloader, que envía un dato al PC por el puerto serie para indicar que está listo. Desde el PC, con el programa **sboot** (parte de toolchain-simplez), se envía el programa en código máquina que se quiere cargar en simplez. Es muy importante que este  programa **empiece a partir de la dirección h'40** (porque antes se encuentra el propio bootloader). El bootloader recibe las palabras del programa y las almacena en memoria. Al terminar le pasa el control al nuevo programa cargado.

Este proceso es muy rápido, lo que nos permite cargar y ejecutar programas en simplez, todas las veces que queramos

## Grabando el bootloader

Para utilizarlo, el primer paso es cargarlo en la FPGA de la manera que ya conocemos. Nos situamos en el directorio `simplez-fpga/src`

* **Ensamblar el bootloader**: `sasm ../asm/boot/boot.asm -o boot.list`

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sasm ../asm/boot/boot.asm -o boot.list
Assembler for the SIMPLEZ microprocessor (Version: v1.3)
Released under the GPL license

OK! Machine code for SIMPLEZ generated

File: boot.list
Size:   63 words
Code:   54 words
Data:   9 words
```

* **Sintetizar**:

Abrimos el fichero **simplez-top.ice** desde Icestudio e introducimos *"boot.list"* en el bloque amarillo donde pone **File**, conectado al parámetro ROMFILE de Simplez (en su parte superior). ¡Es importante no olvidarse de las comillas! El fichero `boot.list` es el que contiene el bootloader a grabar en la memoria de simplez

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/simplez-icestudio-04.png)

Y pinchamos en el icono de **upload**. Comienza la síntesis y posteriormente la carga en la placa Alhambra-II

Ya tenemos un Símplez con el **bootloader grabado** en la memoria de Simplez. El sistema se queda listo para cargar programas a través de **sboot**

## Ejemplo: boot_02_sec1.asm

Este es un ejemplo de programa que se puede cargar con `sboot`, y que genera una secuencia de dos estados en los LEDs. **¡¡Importante!!** el programa debe comenzar a partir de la **dirección h'40**

```asm
;-- Acceso a los perifericos
leds    EQU 507

;-- Comienzo del programa:
;-- Direccion h'40: para cargarlo con el bootloader
        org h'40

loop    LD /val1    ;-- Valor secuencia 1
        ST /leds
        Wait
        ld /val2    ;-- Valor secuencia 2
        st /leds
        wait
        BR /loop

val1     DATA h'C3
val2     DATA h'3C

END
```

Se ensambla normalmente. En vez de grabarlo en el fichero prog.list lo haremos en **sec1.list**: `sasm ../asm/boot_02_sec1.asm -o sec1.list`  

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sasm ../asm/boot_02_sec1.asm -o sec1.list
Assembler for the SIMPLEZ microprocessor (Version: v1.3)
Released under the GPL license

OK! Machine code for SIMPLEZ generated

File: sec1.list
Size:   9 words
Code:   7 words
Data:   2 words
```

### Cargando el ejemplo con sboot 

Para cargar el ejemplo anterior en simplez ejecutamos:

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sboot sec1.list
File: sec1.list
Size: 9 words
Initial address: H'040
Bootloader ready!!!!
EXECUTING!!!
```

En menos de **1 segundo** tenemos el programa cargado y veremos cómo parpadean los leds

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-sec1-anim.gif)

Si no hubiésemos grabado el bootloader, obtendríamos el siguiente **mensaje de error**:

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sboot sec1.list
File: sec1.list
Size: 9 words
Initial address: H'040
ERROR: NO bootloader
```

## Más ejemplos

En el directorio `simplez-fpga/asm` hay más ejemplos. Comienzan por el prefijo `boot_`  
Además, en el directorio `simplez-fpga/list` hay programas de ejemplo **ya compilados** que podemos cargar directamente, para hacer pruebas. Probar:

* Secuencia 1: `sboot list/sec1.list`
```bash
obijuan@Hoth:~/Develop/simplez-fpga
$ sboot list/sec1.list 
File: list/sec1.list
Size: 9 words
Initial address: H'040
Bootloader ready!!!!
EXECUTING!!!
```

* Secuencia 2: `sboot list/sec2.list`  
```bash
obijuan@Hoth:~/Develop/simplez-fpga
$ sboot list/sec2.list
File: list/sec2.list
Size: 9 words
Initial address: H'040
Bootloader ready!!!!
EXECUTING!!!
```

* Contador binario: `sboot list/count.list`  
```bash
obijuan@Hoth:~/Develop/simplez-fpga
$ sboot list/count.list
File: list/count.list
Size: 8 words
Initial address: H'040
Bootloader ready!!!!
EXECUTING!!!
```

## sboot en modo test

El programa sboot tiene un **modo de test**, en el que se carga un programa que hace rotar una luz por los LEDs, sin cargarlo de ningún fichero y sin necesidad de tener que ensamblar

Para probarlo hay que poner:

```bash
obijuan@Hoth:~/Develop/simplez-fpga
$ sboot -t 1
Test!
Bootloader ready!!!!
EXECUTING!!!
```

Esta es la **secuencia generada**, de 4 estados:

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/Alhambra-sec2-anim.gif)

## sboot en modo interactivo

Para probar programas en simplez que se comunican con el PC (que usan el teclado y la pantalla de simplez), utilizamos el **modo interactivo** de sboot.  En este modo, sboot carga el programa en la RAM de simplez y se convierte en un **terminal**: todo lo que escribamos se enviará a simplez y todo lo recibido de simplez se mostrará en pantalla

Como ejemplo probaremos el **programa de eco**. Primero lo ensamblamos:

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sasm ../asm/boot_06_echo.asm -o eco.list
Assembler for the SIMPLEZ microprocessor (Version: v1.3)
Released under the GPL license

OK! Machine code for SIMPLEZ generated

File: eco.list
Size:   17 words
Code:   15 words
Data:   2 words
```

y ahora lo cargamos en **modo interactivo**. Usamos la **opción -i**: `sboot -i eco.list`

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sboot -i eco.list
File: eco.list
Size: 17 words
Initial address: H'040
Bootloader ready!!!!
EXECUTING!!!
Entering the interactive mode...
Press CTRL-D to exit

Hola como estas... :-)
```

# Inicializando un programa

Mediante la utilidad `sreset` hacemos un reset de simplez y se vuelve a ejecutar el programa que estuviese cargado:

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sreset
```

Si lo que tenemos es el programa bootloader cargado, al hacer reset se vuelve a ejecutar. Si al cabo de 0.5 segundos no ha recibido ningún carácter (esto quiere decir que sboot no se ha ejecutado) entonces salta a la dirección h'40, donde está el programa previamente cargado

El **pulsador SW2** es equivalente: realiza la misma inicialización

# Simulación hardware

La **simulación hardware** de simplez nos sirve para ver su funcionamiento interno, y comprobar si todas las señales digitales se están generando correctamente. Tiene interés si se están haciendo modificaciones a simplez, como por ejemplo añadiendo nuevos periféricos

Seguimos los siguientes pasos:

1. **Ensamblamos el  programa a simular**. Pero en este caso no haremos una simulación funcional, sino ver qué señales se generan en el interior de simplez al ejecutar ese programa.  Usaremos el ejemplo **leds_on.asm**. Nos metemos en el **directorio src**

```
obijuan@Hoth:~/Develop/simplez-fpga/src
$ sasm ../asm/leds_on.asm
Assembler for the SIMPLEZ microprocessor (Version: v1.3)
Released under the GPL license

OK! Machine code for SIMPLEZ generated

File: prog.list
Size:   4 words
Code:   3 words
Data:   1 words
```
 

2. **Lanzamos la simulación**: Ejecutando el siguiente comando: `apio sim`

```bash
$ apio sim
iverilog -B "/home/obijuan/.apio/packages/tools-oss-cad-suite/lib/ivl" -o simplez_tb.out -D VCD_OUTPUT=simplez_tb -D INTERACTIVE_SIM -D NO_ICE40_DEFAULT_ASSIGNMENTS "/home/obijuan/.apio/packages/tools-oss-cad-suite/share/yosys/ice40/cells_sim.v" baudgen_rx.v baudgen_tx.v dividerp1.v genram.v simplez-top.v simplez.v uart_rx.v uart_tx.v simplez_tb.v
vvp -M "/home/obijuan/.apio/packages/tools-oss-cad-suite/lib/ivl" simplez_tb.out
VCD info: dumpfile simplez_tb.vcd opened for output.
FIN de la simulacion
simplez_tb.v:50: $finish called at 162 (1ps)
gtkwave --rcvar "splash_disable on" --rcvar "do_initial_zoom_fit 1" simplez_tb.vcd simplez_tb.gtkw
Gtk-Message: 17:54:16.262: Failed to load module "canberra-gtk-module"
GTKWave Analyzer v3.3.104 (w)1999-2020 BSI
RCVAR   | 'splash_disable on' FOUND
RCVAR   | 'do_initial_zoom_fit 1' FOUND
[0] start time.
[162] end time.
```

Se nos lanza la simulación y aparece el resultado en el programa **gtkwave**:

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/simplez-gtkwave-01.png)

En la **simulación hardware** se pueden añadir/quitar señales, para dejar sólo las que nos interesen. En este ejemplo vemos cómo el **contador de programa** (`cp[8:0]`) toma los valores 0, 1 y 2, ejecutando las 3 instrucciones el programa. También podemos ver cómo en la señal `leds[7:0]` aparece el valor **FF** (que es el que se ha escrito) y cómo `stop` se pone **1** al final, para indicar que el micro ha ejecutado la instrucción **halt**

# Implementación

Aunque **simplez-F** es 100% compatible con el **simplez original**, su implementación es muy distinta a las mostradas en el libro de texto [1]. Las principales diferencias son:

* Simplez-F es un **microcontrolador**: toda la memoria y los periféricos están dentro del chip
* **Memoria RAM**: Tiene una entrada para datos y otra salida diferente. Por tanto el bus de datos está separado
* Registro Ai no existe en Simplez-F: no es necesario
* Acceso de datos a la alu a través de un multiplexor: dependiendo de donde provengan: memoria o periféricos
* Los nombres de las microórdenes son diferentes
* **NO** se usan **puertas triestado**

## Entidad símplez

La **entidad simplez** se declara de la siguiente forma en **verilog**:

```verilog
module simplez  #(
           parameter BAUD = `B115200,        //-- Velocidad de comunicacion de la pantalla / Teclado
           parameter WAIT_DELAY = `T_200ms,  //-- Tiempo de espera para la instruccion WAIT (Debug)
           parameter ROMFILE = "",  //-- Fichero con el contenido de la RAM a cargar
           parameter DEBUG_LEDS = 0          //-- Uso de los leds para depuracion
)(
           input wire clk,          //-- Reloj del sistema
           input wire rstn_ini,     //-- Reset
           output wire [7:0] leds,  //-- leds
           output wire stop,        //-- Indicador de stop
           output wire tx,          //-- Salida serie para la pantalla
           input wire rx            //-- Entrada serie del teclado
);
```

### Parámetros:

Los parámetros que tiene son:

| Parámetro  | Valor por defecto |Descripción
|------------|-------------------|-----------
|BAUD        | 115200 baudios    | Velocidad para la comunicación serie con el teclado / pantalla
|WAIT_DELAY  | 200ms             | Tiempo de espera para la instrucción WAIT
|ROMFILE     | prog.list         | Nombre del fichero con el código máquina para iniciar la memoria RAM
|DEBUG_LEDS  | 0                 | Usar los leds como un puerto de salida normal (0) o bien conectarlos directamente al registro A

### Pines

Son los descritos en el apartado [Descripción / pines](#los-pines)  

## Diagrama de bloques

El diagrama de bloques del circuito se muestra a continuación:

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/simplez-F-block-diagram.png)

Es una transcripción tal cual del código en **verilog**. Siempre es más intuitivo el esquema que el código

## Recursos y frecuencia máxima

Los recursos de la FPGA consumidos por Símplez, así como la frecuencia máxima de funcionamiento, se pueden ver activando la opción **View/FPGA Resources** de Icestudio:

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/simplez-icestudio-05.png)  

Nos aparece información en la parte inferior, pero si no hemos sintetizado antes el diseño estará en blanco. En ese caso pinchamos en el icono de **Build** para realizar la síntesis y obtener los recursos

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/simplez-icestudio-06.png)  

Una vez finalizada la síntesis ya veremos tanto los **recursos consumidos** como la **frecuencia máxima de funcionamiento**: 

![](https://github.com/Obijuan/simplez-fpga/blob/master/doc/images/simplez-icestudio-07.png)  

En esta tabla están resumidos los recursos y la frecuencia máxina:

| Recurso | Cantidad | Total | %   | Descripción |
|---------|----------|-------|-----|-------------|
|  LC     |   331    |  7680 | 4.3 | Bloques lógicos (Logic Cells) |
|  RAM    |   2      |  32   | 6.3 | Bloques de memoria RAM |
|  IO     |   14     | 256   | 5.5 | Pines de entrada salida |
|  MaxFreq|   80.48 Mhz  |  --   | --  | Frecuencia máxima  | 

La frecuencia real es de 12Mhz, ya que es el reloj del sistema de la Alhambra-II 

También es posible obtener la **frecuencia máxima** directamente desde la línea de comandos, ejecutando el comando `apio time`

```bash
obijuan@Hoth:~/Develop/simplez-fpga/src
$ apio time
[Tue Jul 16 18:56:49 2024] Processing icezum
--------------------------------------------------------------------------------
icetime -d hx1k -P tq144 -C "/home/obijuan/.apio/packages/tools-oss-cad-suite/share/icebox/chipdb-1k.txt" -mtr hardware.rpt hardware.asc
// Reading input .asc file..
// Reading 1k chipdb file..
// Creating timing netlist..
// Timing estimate: 12.29 ns (81.37 MHz)
============== [SUCCESS] Took 0.33 seconds ==============
```

Se genera el fichero **hardware.rpt** con el **informe de tiempos** y caminos críticos

# Author
[Juan González Gómez](http://obijuan.github.io/) (Obijuan)

# Créditos
* Gregorio Fernández Fernández es el creador del procesador Simplez, publicado en su libro [1]

* [Juan Manuel Rico](https://github.com/juanmard) ha hecho mejoras en las toolchain-simplez y añadido nuevos programas de ejemplo

* Creadores de las herramientas libres usadas para sintetizar a Simplez F:
  * [Proyecto icestorm](http://www.clifford.at/icestorm/), por Clifford Wolf and Mathias Lasser
  * [Arachne-pnr](https://github.com/cseed/arachne-pnr), por Cotton Seed
  * [Icestudio](https://github.com/FPGAwars/icestudio), por Jesús Arroyo
  * [Apio](https://github.com/FPGAwars/apio), por Jesús Arroyo
  
* Herramientas para la simulación hardware de SIMPLEZ F:
  * **Simulador de Verilog**: [ícarus Verilog](http://iverilog.icarus.com/)
  * **Visualizador de señales**: [Gtkwave](http://gtkwave.sourceforge.net/)

* Tarjeta [Icezum Alhambra v1.1](https://github.com/FPGAwars/icezum/wiki), por Eladio Delagado

* BQ esponsorizó este proyecto desde el 2015-11-20 hasta el 2016-01-24 (1 mes) ¡Gracias!

# Licencia

* All the code is licensed under a LGPL v3 license
* Images, text and others are Licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

# Referencias
**[1]** Libro: "Curso de ordenadores : conceptos básicos de arquitectura y sistemas operativos". Ed. ETS Ingenieros Telecomunicaciones, UPM. 2005. Madrid. ISBN: 9788474023121

# Enlaces
* [Tutorial Verilog: Diseño Digital para FPGAs, con herramientas libres](https://github.com/Obijuan/open-fpga-verilog-tutorial/wiki). Aprende a hacer diseños digitales en verilog y sintetizarlos en FPGA usando herramientas libres
* [FPGA-WARS: explorando el lado libre](https://groups.google.com/forum/#!forum/fpga-wars-explorando-el-lado-libre): Grupo / lista de correo para conocer las últimas noticias, preguntar, compartir y colaborar en el desarrollo de hardware libre reconfigurable
* [Tarjeta icestick](http://www.latticesemi.com/icestick). Tarjeta entrenadora con FPGA, que funciona con las herramientas libres
* [Paquete simplez-asm](https://atom.io/packages/simplez-asm) para Atom
* [Simulador simplez/Algoritmez](http://dit.upm.es/~gfer/ffoo/simuladores.html). Simulador en JAVA
* [Materiales didácticos](http://dit.upm.es/~gfer/ffoo/materiales.html). Página del DIT, ETSIT, UPM Madrid.
* [Micro simplez en VHDL](http://opencores.com/project,usimplez). Implementación de micro-simplez en lenguaje VHDL
* [Descripción de Simplez](http://papa.det.uvigo.es/~theiere/cursos/ppold/Dagra/Simplez/simplezDS.html). Universidad de Vigo
* [CT.16: Conexión de LEDs en la Alhambra II. Placa AP‐LED8‐THT](https://github.com/Obijuan/Cuadernos-tecnicos-FPGAs-libres/wiki/CT.16:-Conexi%C3%B3n-de-LEDs-en-la-Alhambra-II.-Placa-AP%E2%80%90LED8%E2%80%90THT). Cuaderno Ténico de FPGAs Libres, Número 16  
