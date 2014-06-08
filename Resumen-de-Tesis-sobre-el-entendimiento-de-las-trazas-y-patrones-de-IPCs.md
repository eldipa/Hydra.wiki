
# TECHNIQUES TO FACILITATE THE UNDERSTANDING OF INTER-PROCESS COMMUNICATION TRACES

LU’AY ALAWNEH

CONCORDIA UNIVERSITY
MONTRÉAL, QUÉBEC, CANADA

APRIL 2012

https://www.google.com.ar/url?sa=t&rct=j&q=&esrc=s&source=web&cd=4&cad=rja&ved=0CEQQFjAD&url=http%3A%2F%2Fspectrum.library.concordia.ca%2F973783%2F1%2FPhDThesisLuayAlawnehFinalSubmission-12April12.pdf&ei=EjiAUsviFNPesATM5oHoBw&usg=AFQjCNHx6j5Sj2h0qhrJLjxseIT92cdccg

## Resumen de la tesis (las ideas claves)

 - Un nuevo formato para almacenar los traces (MTF), mas eficiente en terminos de espacio (ya que los logs pueden ser enormes)
 - Deteccion de patrones de comunicacion
 - Deteccion de fases (inicializacion, ejecucion de la tarea, output, .. etc)
 - Algunas menciones a otros softwares, y algunos ejemplos de posibles visualizaciones (como los diagramas Grantt)

### Contexto de la tesis

En aplicaciones HPC (High Performance Computing) se utiliza fuertemente el paralelizmo de tareas. La colaboracion entre estas se da principalmente usando shared memories o intercambio de mensajes distribuidos.
La tesis se concentra en el paradigma de mensajes distribuidos, en particular en MPI (Message Passing Interface).

El analisis de una aplicacion HPC se basa en una analisis estatico del codigo o bien en un analisis dinamico. La tesis se enfoca en el segundo.

### Contribuciones de la tesis

Propone un formato de intercambio que representa los traces de la ejecucion llamado MTF (MPI Trace Format).
Extraccion de patrones de comunicacion. Basandose en los traces, se puede reconocer patrones repetitivos y determinar si un patron en particular ha sucedido.

## Trace abstractions

 - Sampling: En vez de guardar absolutamente todo, solo se conserva el log de las instrucciones elegidas al azar, o las multiplo de n reduciendo asi el enorme espacio requerido para un log completo.
 - Filtering: El log es filtrado basandose en que objetos son usados, el tiempo, el call trace, etc.
 - Grouping: Agrupa procesos o eventos segun algun criterio tratando de obtener asi una vision mas simplificada.

### Otros softwares

#### ScalaTrace

Noeth et al. presented ScalaTrace. The compression takes place at two stages: intra-process compression
followed by inter-process compression. At the process level, they represent the identical
sequences of MPI events caused from loops using one regular section descriptor (RSD)
which specifies how many times the sequence is repeated. The intra-process compression
is then followed by an inter-process compression using a binary tree where similar RSDs
with matching counts are merged. 
The main advantage of their approach is that the
compression preserves the temporal ordering of events.

#### Complete Call Graph

Knüpfer et al. proposed the usage of compressed Complete Call Graphs
(cCCG) in order to represent traces of single and parallel process programs. In parallel
process programs, each process trace will have its own cCCG. The cCCG is a directed
acyclic graph as in their approach they tend to combine regular patterns into common
sub-trees. 
They search for compatible trees by
comparing the sub-trees’ top nodes only and assuming that if all the references of the
child nodes of the two compared root nodes are pointing to the same sub-tree then the
two sub-trees are considered to be compatible. 
They represent the timing
information as delta times (duration) instead of the timestamps that are gathered at
execution time. In order to recover the original timestamp, the traversal of the graph from
the root node to the designated node is required. Two sub-trees are considered similar
when the delta times in both the sub-trees’ nodes deviate within a specified bound.
Therefore, when considering a small deviation bound, the number of similar sub-trees
will be very low which will result in a lower compression ratio.

#### ScalaExtrap

Wu et al. presented an approach for the extrapolation of an application's
communication traces and their execution times from small traces in order to simulate
traces at larger scale. The extrapolation method is based on the communication topology
identification at smaller numbers of processes. 

### Visualization Techniques for Inter-process Communication Traces

Visualization techniques for traces generated from parallel applications can be divided
into three main types; behavioural, structural and statistical. 

#### ATEMPT

An event graph consists of a horizontal line for each
process, vertices that represent the event and directed edges between the events which
represent the process communication or the sequential program flow.


#### ParaGraph

It is a post-mortem tool that displays execution traces pictorially
in an animated manner. 

#### JumpShot

((Ver su screenshot)), Grantt chart

#### Otros

Pajé Visualization Tool, Vampir, ParaProf.


## Communication Patterns

An inter-process communication pattern describes the way several program processes
interact to accomplish a specific task.
((Ver los diagramas))

### Pattern detection

#### Idea

Dados n traces Ti, una para cada proceso i. Se filtra cada Ti dejando solo las call referidas al proceso de comunicacion, descartando ademas el size, type, etc de esas calls.
Se remueven los patrones repetitivos contiguos (un for de sends a un mismo target es equivalente a un unico send. ((Ver paginas 119-124)) )

Let consider p1 as the start position of Substring S1, p2 the start position of
substring S2, and l is their length):
1. Tandem (contiguous) Repeats: repeats that are directly adjacent to each other. Given
a string S of length n, a Tandem repeat in S is a tuple (p1, p2, l) such that
```
     ∃S[p1 .. p1 + l – 1] = S[p2 .. p2 + l – 1] and p2 > p1 and S[p2 - 1] = S[p1 + l – 1].
```
1. Maximal (interspersed) Repeat: a repeat that cannot be extended to the left and to the
right. Given a string S of length n, a maximal repeat in S is a tuple (p1, p2, l) such that
```
     ∃S[p1 .. p1 + l – 1] = S[p2 .. p2 + l – 1] and p2 > p1 and S[p1 + l] ≠ S[p1 + l] and S[p1 - 1] ≠ S[p2 - 1]
```
1. Super Maximal Repeat: a maximal repeat that does not occur in any other maximal repeat.

#### Mejor idea

The pattern detection algorithm uses the concept of n-grams found in statistical natural
language processing.
We used bi-
grams (length = 2) as the minimum length of a pattern. The pattern length increases
whenever a new occurrence is detected. This is borrowed from the LZW data
compression algorithm (Welch|84), where whenever a sequence already exists in the
pattern database, the algorithm appends the next character in the text to the end of the
sequence.

Dos variantes, Reverse Pattern Lookup Algorithm y Reverse-Forward Pattern Lookup algorithm
((Ver paginas 98-112))

### Communication Pattern Matching

This algorithm finds similar patterns on each
process trace separately. The degree of similarity between the
patterns is determined by the number of shared events between them.
We use the Edit-Distance (Levenshtein|66) (also known as Levenshtein Distance)

In order to
determine the areas in the trace that could potentially match the input pattern, we use the
Lemma proposed by Jokinen and Ukkonen for our filtration process:
> Let a string S1 of length m with at most k edit distance from another string S2 of
> length m, then at least m+1– kn+n of the n-grams in S1 occur in S2.

The process of determining similar patterns consists of two steps. The first step is the
filtration process which uses the above lemma, and the second step is the edit-distance
function. We slide a window of length m, which is the length of the input pattern on a
process trace until there is a potential match (window shares at least m + 1 – kn + n with
the pattern). A window that is identified as a potential match is verified using the edit-
distance function.

((Ver paginas 115-118))


El algoritmo final (compuesto por la deteccion de patrones y la remocion de patrones consecutivos) se describe en ((Ver paginas 124-129))

## Execution Phases in MPI Traces

Programs are designed to have several execution phases where each phase is meant to
represent a specific behaviour in the program such as its initialization, computations, and
outputting the results. A phase can also be comprised of several sub-phases. Locating the
phases in the execution trace can be utilized for different purposes such as program
comprehension, reducing simulation time, system reconfiguration and adaptive
optimizations
For example, a trace that is generated from a compiler
should contain events that represent the various compiler’s computational phases
including initialization of variables, parsing, preprocessing, lexical analysis, semantic
analysis, and so on. Knowing where each of these phases occurs in the trace is usually a
challenging task since there is no support at the programming language level of how to
explicitly indicate the beginning and end of each phase.
The recovery of computational phases (and their
sub-phases) can reduce considerably the time and effort spent by software engineers on
understanding what goes on in a trace.

La deteccion de las fases (habiendo detectado los patrones de comunicacion previos) consists of an approach for
automatically grouping the extracted patterns into dense homogenous clusters that
indicate the presence of computational phases. We achieve the second step using
information theory concepts such as Shannon entropy and the Jensen-Shannon
Divergence measure.

((Ver paginas 152-159))