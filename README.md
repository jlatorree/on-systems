# on-systems

Skill de [Claude Code](https://claude.com/claude-code) que actúa como socio de pensamiento sistémico. Co-construye con el usuario, en español y una decisión a la vez, el análisis y la intervención en un sistema complejo, combinando el repertorio de métodos de Christian Baron (*Methods for Systems Thinking*), la dinámica de Donella Meadows (*Thinking in Systems*) y los arquetipos y modelos mentales de Peter Senge (*The Fifth Discipline*).

Sirve para el problema que vuelve. Ese que ya se intentó resolver dos o tres veces, que mejora un rato y reaparece, y donde la sensación es que cada arreglo genera el siguiente problema.

## Cómo procede el skill

**Propone, el usuario decide.** En cada elección: explica en lenguaje llano qué se decide y por qué importa, pregunta lo que solo el usuario sabe, propone opciones con su razonamiento y una recomendación, espera la decisión, y recién entonces la registra y avanza.

**Nunca propone un framework sin explicar por qué ese.** Es una guía, no un dispensador de plantillas. Cada método viene con la razón por la que se propone ese y no otro, y las siglas van siempre desplegadas la primera vez.

Toda sesión arranca con un **Paso 0 obligatorio**: diagnóstico de la situación y una ruta de trabajo acordada explícitamente antes de tocar cualquier framework.

Y una diferencia importante con otros skills de marco: **este dominio no es una secuencia obligatoria**. Baron organiza sus métodos para que uno entre por donde su situación lo pide y se mueva hacia adelante y hacia atrás. El Paso 0 diagnostica y propone un punto de entrada, no un temario. Los bloques que la ruta no toca quedan marcados como fuera de alcance, con su razón registrada, y no bloquean la compilación del documento final.

## Qué frameworks maneja

**De Christian Baron**, como columna vertebral operativa:

- **La estructura 5M**: Motivate, Meet, Map, Make, Manage. Cinco categorías de trabajo con un criterio de selección, no un proceso lineal.
- **Los cinco criterios de selección de método**: tipo de problema (relojes y nubes, de Popper), propósito, personas, recursos y evidencia.
- **El catálogo de 65+ métodos**, distinguiendo los que el skill puede conducir en conversación de los que necesitan una sala y un grupo.

**De Donella Meadows**, como núcleo dinámico:

- **Stocks y flujos**, ciclos de retroalimentación reforzadores y balanceadores, retrasos, no linealidad, dominancia cambiante.
- **Resiliencia, autoorganización y jerarquía**, y por qué las tres se sacrifican sin darse cuenta.
- **Racionalidad acotada**: por qué cambiar a la persona en una posición casi nunca cambia el resultado.
- **Los doce puntos de apalancamiento**, con el razonamiento de por qué cada uno está donde está, y las advertencias sobre dirección y resistencia.

**De Peter Senge**, acotado a tres aportes:

- **Los diez arquetipos de sistemas**, cada uno con su síntoma de alerta temprana y dónde está el apalancamiento, reconciliados con las ocho trampas de Meadows.
- **Los tres niveles de explicación**: eventos, patrones y estructura, y la postura que produce cada uno.
- **Las cuatro herramientas de modelos mentales**: teoría declarada frente a teoría en uso, saltos de abstracción, la columna izquierda, y el equilibrio entre indagación y alegato.

**De la tradición crítica**, incrustado donde corresponde en vez de como sección aparte: la crítica de frontera de Ulrich y Midgley y las doce preguntas de Critical Systems Heuristics (CSH) en el bloque de frontera; CATWOE de Checkland en el de actores.

El skill usa las **versiones vigentes** de los marcos, no las publicadas primero. Cynefin va con el dominio aporético y las zonas liminales que Snowden incorporó desde 2021, no con los cinco dominios clásicos. La matriz de Stacey se usa solo como aparato de conversación, porque Stacey mismo la repudió. Y los puntos de apalancamiento incluyen el agrupamiento en cuatro dominios de Abson y colegas (2017), atribuido a ellos y no a Meadows.

## Estructura del proyecto

```
on-systems/
├── SKILL.md                          proceso, Paso 0, bloques, cierre y verificación
└── references/
    ├── conceptos.md                  el núcleo dinámico
    ├── arquetipos.md                 los diez patrones que se repiten
    ├── apalancamiento.md             los doce puntos y dónde intervenir
    ├── metodos.md                    el catálogo 5M y cómo elegir
    ├── frontera-y-perspectivas.md    frontera, actores y modelos mentales
    ├── investigacion.md              protocolo de evidencia y deep research
    └── entregable.md                 arquitectura del entregable modular
```

`SKILL.md` mantiene el proceso liviano y apunta a la referencia que corresponde a cada bloque. Ningún archivo copia contenido de los libros fuente: son síntesis y reformulación propia, con citas puntuales atribuidas.

## Cómo estructura el entregable

En vez de un documento monolítico que crece sin control, el skill construye el análisis en secciones separadas dentro de la carpeta de trabajo del usuario, una por cada módulo que hay que decidir. Estos son los doce, con lo que contiene cada uno:

- **Propósito de la intervención: por qué y para qué.** Por qué intervenir ahora, qué pasa si no se hace nada, **quién se beneficia del statu quo**, y qué se busca lograr. La pregunta incómoda del principio existe porque muchos sistemas persisten a pesar de ser dañinos precisamente porque le sirven a alguien.

- **Frontera del sistema y juicios de frontera.** Qué queda dentro y qué fuera, qué entra y qué sale, y sobre todo la crítica: quién se beneficia de que la frontera esté donde está, a quién margina ese encuadre, y cómo cambiaría el análisis si se corriera. Va temprano porque quien define la frontera define qué cuenta como relevante.

- **Actores, poder y perspectivas.** Quiénes son, cuánto poder tienen, qué postura tienen frente al cambio, y cómo se ve el sistema desde donde está cada uno: qué problema creen que hay, qué los premian por hacer, qué información les llega y cuándo. La prueba de calidad es si alguien puede leer la sección y entender por qué el actor más "problemático" del sistema se comporta razonablemente desde su posición.

- **Comportamiento del sistema en el tiempo.** Qué viene pasando, con datos donde los haya: las curvas, los puntos donde cambiaron de dirección, y qué se intentó antes y qué pasó después de cada intento. Va antes de teorizar la estructura, porque la memoria de la gente sobre el comportamiento pasado es sistemáticamente poco confiable.

- **Estructura del sistema: stocks, flujos, ciclos y retrasos.** El mapa de causa y efecto con sus ciclos etiquetados como reforzadores o balanceadores y sus retrasos marcados, más la historia que ese mapa cuenta. Cada flecha va marcada como observada, inferida o supuesta, porque una relación causal afirmada sin respaldo no queda contenida: se propaga hasta la intervención.

- **Modelos mentales y supuestos que sostienen el sistema.** Qué se da por sentado, qué no se puede decir en voz alta, qué teorías declaradas contradicen las teorías en uso. Un modelo mental bien escrito incomoda un poco a quien lo lee y le suena cierto igual.

- **Puntos de apalancamiento.** Los candidatos ubicados en la lista de los doce con su número y su nivel, la dirección explícita en la que se empuja y por qué no la contraria, qué se intentó antes y en qué nivel caía, y la elección con su renuncia declarada. El hallazgo más común de este módulo es descubrir que todos los intentos previos fueron ajustes de parámetro.

- **Intervenciones y experimentos.** Qué se prueba, a qué escala, quién lo hace, en qué plazo, y qué se espera observar si funciona. En un sistema complejo se sondea antes de decidir, así que una intervención que no se puede probar en pequeño necesita justificar por qué.

- **Consecuencias no deseadas y riesgos.** Efectos de segundo y tercer orden, quién resulta afectado de formas no buscadas, qué se rompe bajo escenarios adversos, y qué arquetipo podría estar reproduciendo la propia intervención. Este módulo tiene que haber matado o modificado al menos una intervención, o no se hizo en serio.

- **Indicadores, señales y protocolo de adaptación.** Qué se mira, con qué frecuencia y quién, separando señales tempranas de indicadores de resultado. Y qué observación gatillaría revisar qué sección.

- **Métodos aplicados** *(anexo)*. Qué método se usó en cada bloque, por qué ese, qué produjo, y qué habría hecho falta para usar el que no se pudo. Incluye los talleres corridos y lo que volvió de ellos.

- **Arquetipos identificados** *(anexo)*. Cada arquetipo con su razonamiento completo: qué evidencia lo sostiene, qué predicción se hizo y si se cumplió, y dónde señaló el apalancamiento. Es el archivo que responde, dentro de un año, por qué se concluyó lo que se concluyó.

Esos doce módulos viven junto a un índice y a tres registros transversales:

```
[carpeta de trabajo]/
├── index.md                     mapa de estado y dependencias entre secciones
├── inbox/                       para dejar contexto o resultados de talleres, se procesa y se vacía
├── secciones/                   los doce módulos, cada uno con su frontmatter de estado
├── evidencia.md                 cada dato marcado como verificado o como supuesto
├── bitacora-de-decisiones.md    registro cronológico, append-only
├── lecciones.md                 correcciones del usuario convertidas en reglas
└── intervencion-sistemica.md    el documento final, compilado solo al cerrar
```

Cada sección lleva un frontmatter (`estado`, `depende_de`, `afecta_a`) que arma un grafo de dependencias. Antes de escribir cualquier sección, el skill relee de qué depende y qué depende de ella para detectar contradicciones y alertarlas **antes** de escribir.

### Las cuatro flechas de retorno

El grafo no es una cadena sino un ciclo. Cuatro dependencias corren hacia atrás, cada una con un disparador concreto:

1. **De apalancamiento hacia frontera.** Si el punto de mayor fuerza queda fuera de la frontera dibujada, la frontera estaba mal trazada.
2. **De modelos mentales hacia propósito.** Si el propósito que el comportamiento revela no es el declarado, hay que volver al principio. Es la flecha que más incomoda y la que más valor produce.
3. **De riesgos hacia intervenciones.** El módulo de consecuencias existe para matar intervenciones antes de correrlas.
4. **De indicadores hacia comportamiento.** El sistema sigue moviéndose mientras actúas. Esta flecha es la que separa un diagnóstico de una intervención viva.

### Los métodos que necesitan una sala

Buena parte del repertorio de Baron son dinámicas presenciales que un skill de conversación no puede conducir. El circuito es de ida y vuelta: el skill recomienda el taller con su brief, dice qué tiene que volver y en qué forma, y procesa el resultado por el `inbox/`. Y **nunca bloquea**: si no hay tiempo o equipo, co-construye el bloque con lo que el usuario sí sabe, marcando esa parte como supuesto y no como dato verificado.

## Instalación

**A nivel de proyecto** (disponible solo en el repo donde lo instalas):

```bash
git clone https://github.com/jlatorree/on-systems.git .claude/skills/on-systems
```

**A nivel global** (disponible en cualquier proyecto):

```bash
git clone https://github.com/jlatorree/on-systems.git ~/.claude/skills/on-systems
```

Para actualizar a la última versión, entra a la carpeta del skill instalado y corre `git pull`.

## Uso

El skill dispara cuando el usuario quiere entender por qué un problema se repite pese a los intentos de resolverlo; mapear un sistema, sus actores y sus dinámicas; decidir dónde intervenir para que el cambio dure; anticipar consecuencias no deseadas; diagnosticar por qué una solución no pega o genera resistencia; o hacer seguimiento y adaptar una intervención en curso. Aplica aunque no mencione "sistema", "pensamiento sistémico" ni ningún framework.

## Fuentes

- Christian Baron, *Methods for Systems Thinking: 65+ Practical Approaches for Exploring Systems, Perspectives, and Complexity* (Routledge, 2026).
- Donella H. Meadows, *Thinking in Systems: A Primer*, editado por Diana Wright (Chelsea Green, 2008).
- Peter M. Senge, *The Fifth Discipline: The Art and Practice of the Learning Organization*, edición revisada (Currency, 2006).

Y para las versiones vigentes de los marcos que los libros presentan en versiones anteriores:

- David J. Abson et al., ["Leverage points for sustainability transformation"](https://link.springer.com/article/10.1007/s13280-016-0800-y) (*Ambio*, 2017), para el agrupamiento de los doce puntos en cuatro dominios.
- Gerald Midgley, ["The Systemic Intervention Approach"](https://www.scienceopen.com/hosted-document?doi=10.54120/jost.000050) (*Journal of Systems Thinking*, 2023), para la crítica de frontera como punto de partida.
- Dave Snowden, [Cynefin St David's Day 2021](https://thecynefin.co/cynefin-st-davids-day-2021-1-of-3/), para el dominio aporético y las zonas liminales.
- Peter Senge, Hal Hamilton y John Kania, ["The Dawn of System Leadership"](https://ssir.org/pdf/Winter_2015_The_Dawn_of_System_Leadership.pdf) (*Stanford Social Innovation Review*, 2015), para la versión condensada del marco de Senge posterior a la edición de 2006.

Este repositorio no incluye los libros fuente ni reproduce su texto: contiene una síntesis y reformulación original con fines de referencia operativa.
