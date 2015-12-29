![Simplez F, con su carcasa impresa en 3D :-)](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/icestick-simplez-2.png)

[Acceso al repositorio](https://github.com/Obijuan/simplez-fpga)

# Introducción

**Simplez** es un _ordenador ficticio_ creado por el profesor **Gregorio Fernández** para explicar los **principios básicos** de la arquitectura de los ordenadores [1]. Se trata de un **ordenador mínimo** que sirve de punto de partida, al que ir incorporando complejidad. Su objetivo es la docencia.

**Simplez F** es su implementación en una **FPGA**, de manera que Simplez pasa de ser un procesador ficticio a uno que podemos tocar físicamente. Como si lo hubiésemos comprado en una tienda. Está listo para programarlo.

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/icestick-simplez-1.png)

Muchos estudiantes de ingeniería tienen ese **gen maker** que les hace [aprender construyendo](https://www.youtube.com/watch?v=94_uaafCR0w). **Necesitan construir** para llegar a comprender en su totalidad los conceptos. O dicho de otra manera, si no pueden construir cosas con los conceptos que se les enseñan, entonces pierden el interés.

Ese era mi caso. Y aunque la asignatura de **Fundamentos de computadores**, donde aprendí Simplez, me enamoró, siempre se me quedó la espina clavada de no poder construir un Símplez real, para usarlo en proyectos reales, añadirle periféricos, ampliarlo, evolulcionarlo...

Por eso ha nacido **Simplez F**, una implementación de **Simplez en FPGA**, usando además **herramientas libres**. 

# Características de Simplez
Simplez es un procesador educacional mínimo, que tiene las siguientes caracterísiticas:

* **Tipo de arquitectura**: CISC
* **Instrucciones**: sólo 8: ST, LD, ADD, BR, BZ, CLR, DEC, HALT
* **Memoria RAM**: 512 palabras de 12 bits
* **Registros**: Sólo uno de 12 bits: Registro A 
* **Modos de direccionamiento**: Sólo uno: direccionamiento directo
* **Periféricos**: Teclado y pantalla, cada uno con dos registros (estado y datos), mapeados en memoria 

# FPGA y herramientas libres

Simplez-F está descrito en [lenguaje Verilog](https://es.wikipedia.org/wiki/Verilog) y se sintetiza en la [FPGA](https://es.wikipedia.org/wiki/Field_Programmable_Gate_Array) modelo **iCE40HX1K** de Lattice, usando **sólo herramientas libres**: [icestorm](http://www.clifford.at/icestorm/), [yosys](http://www.clifford.at/yosys/) y [arachne-pnr](https://github.com/cseed/arachne-pnr). Con ellas se genera el fichero de configuración simplez.bin y se carga en la FPGA para que se "convierta" en el procesador Simplez.

Para la **simulación del hardware** también se usan exclusivamente **herramientas libres**: [icarus verilog](http://iverilog.icarus.com/) y [gtkwave](http://gtkwave.sourceforge.net/)

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/tutorial-fpga-logo.png)

Al ser herramientas libres, **pertenecen al patrinomio tecnológico de la humanidad**. Son de todos nosotros. **El conocimiento** de cómo están creadas está disponible para que cualquiera de nosotros las pueda usar, estudiar, modificar, mejorar. Nos hace **independientes de los caprichos** de los fabricantes. Nos permiten hacer cosas con las FPGAs que **no habían sido previstas por los fabricantes**. Y lo más importante, nos permiten que su desarrollo se haga dentro de la **comunidad**, evolucionándolo entre todos.

Simplez es un **procesador educativo**, cuya finalidad es **transmitir conocimientos de arquitectura de ordenadores**. Este conocimiento es **universal**, y tiene todo el sentido del mundo transmitirlo usando **herramientas de nuestro patrimonio tecnológico**, que también nos pertenecen a todos.

# Hardware

## Diagrama de bloques

![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/simplez-F-block-diagram.png)

# Author
[Juan González Gómez](http://obijuan.github.io/) (Obijuan)

# Créditos
* Gregorio Fernández Fernández es el creador del procesador Simplez, publicado en su libro [1]

* Creadores de las herramientas libres usadas para sintetizar a Simplez F:
  * [Proyecto icestorm](http://www.clifford.at/icestorm/), por Clifford Wolf and Mathias Lasser
  * [Arachne-pnr](https://github.com/cseed/arachne-pnr), por Cotton Seed
  
* Herramientas para la simulación hardware de SIMPLEZ F:
  * **Simulador de Verilog**: [ícarus Verilog](http://iverilog.icarus.com/)
  * **Visualizador de señales**: [Gtkwave](http://gtkwave.sourceforge.net/)

# Licencia
![](https://github.com/Obijuan/simplez-fpga/raw/master/doc/images/bq-logo-cc-sa-small-150px.png)

Licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)

# Referencias
**[1]** Libro: "Curso de ordenadores : conceptos básicos de arquitectura y sistemas operativos". Ed. ETS Ingenieros Telecomunicaciones, UPM. 2005. Madrid. ISBN: 9788474023121

# Recopilación de enlaces:

* http://www.gsi.dit.upm.es/~gfer/ffoo/simuladores.html
* http://www.gsi.dit.upm.es/~gfer/ffoo/
* http://www.gsi.dit.upm.es/~gfer/ffoo/materiales.html
* microsimplez en VHDL: http://opencores.com/project,usimplez

Descripción de Simplez:
* http://papa.det.uvigo.es/~theiere/cursos/ppold/Dagra/Simplez/simplezDS.html
