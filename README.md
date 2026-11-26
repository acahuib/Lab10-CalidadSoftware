
# Laboratorio 10 – Implementación de Modelo de Calidad de Software

## Datos del estudiante
- Nombre: Anthony Ronaldo Cahui Benegas
- Curso: Calidad de Software

## Objetivo del piloto
Implementar y validar un proceso de calidad de software en un caso piloto, desde el diagnóstico inicial hasta la corrección de defectos, verificación y decisión de liberación.

## Caso de estudio
Una tienda aplica un descuento de S/ 10 a las compras de S/ 100 o más. La función recibe montos enteros en soles, rechaza montos negativos y debe calcular correctamente el total de la compra.

## Diagnóstico inicial

### Brechas identificadas
1. La regla de aplicación del descuento presenta un defecto en el límite de S/ 100.
2. Se requiere establecer un proceso de control que permita registrar requisitos, cambios, pruebas y evidencias de manera trazable.

## Alcance
- Definición de requisitos y criterios de aceptación.
- Control de versiones mediante Git.
- Gestión de tareas mediante un tablero Kanban.
- Verificación automatizada con unittest.
- Análisis estático con Ruff.
- Registro de defectos y cambios correctivos.
- Evaluación de indicadores y decisión de liberación.


## P1 – Ficha del proceso de calidad

### Identificación
- Versión del proceso: 1.0
- Objetivo: verificar la calidad funcional del piloto mediante un proceso controlado de requisitos, pruebas, análisis y corrección.
- Alcance: función de cálculo de descuentos de una tienda.
- Responsable: estudiante encargado del desarrollo y verificación.

### Diagnóstico inicial
- Brecha 1: defecto en la condición límite de aplicación del descuento.
- Brecha 2: falta de un proceso documentado para gestionar requisitos, cambios, defectos y evidencias.

### Entradas
- Caso de estudio y reglas de negocio.
- Código fuente inicial.
- Requisitos funcionales.
- Casos de prueba.
- Herramientas de control y análisis.

### Secuencia de actividades

| Actividad | Responsable | Salida |
|---|---|---|
| Definir requisitos y criterios de aceptación | Estudiante | Requisitos documentados |
| Crear línea base del código inicial | Estudiante | Versión inicial identificada |
| Ejecutar pruebas y análisis estático | Estudiante | Resultados de controles |
| Registrar los defectos encontrados | Estudiante | Incidencias documentadas |
| Aplicar correcciones | Estudiante | Código corregido |
| Repetir las pruebas y controles | Estudiante | Resultados de segunda ejecución |
| Evaluar indicadores y liberación | Estudiante | Acta de revisión y decisión |

### Criterios de aceptación
- Los cuatro casos de prueba deben aprobar.
- Los tres requisitos deben contar con trazabilidad y evidencia.
- No deben existir defectos de severidad alta abiertos.
- Ruff debe finalizar sin hallazgos.
- Las evidencias deben corresponder a la versión evaluada.

### Adaptación del proceso
Se empleará un proceso individual e incremental debido al alcance reducido del piloto y al tiempo disponible en el laboratorio. Se utilizará GitHub para repositorio y evidencias, una tabla Kanban en el README para gestionar las tareas, unittest para las pruebas automatizadas y Ruff para el análisis estático. Esta adaptación conserva las actividades esenciales de control, verificación, trazabilidad y revisión.

## Requisitos funcionales

| ID | Requisito | Criterio de aceptación |
|---|---|---|
| RQ-01 | Sin descuento | Un monto de S/ 99 debe devolver S/ 99. |
| RQ-02 | Aplicación del descuento | Un monto de S/ 100 debe devolver S/ 90 y S/ 101 debe devolver S/ 91. |
| RQ-03 | Rechazo de monto negativo | Un monto de -1 debe generar una excepción ValueError. |


## P2 – Tablero Kanban del piloto

| ID | Actividad | Estado | Criterio de cierre |
|---|---|---|---|
| T01 | Crear repositorio y preparar documentación inicial | Terminado | Repositorio creado y README inicial registrado |
| T02 | Definir proceso de calidad y requisitos | Terminado | Ficha P1 y requisitos documentados |
| T03 | Implementar la versión inicial del programa | Pendiente | Código inicial creado |
| T04 | Diseñar y ejecutar pruebas automatizadas | Pendiente | Casos de prueba ejecutados y resultados registrados |
| T05 | Realizar análisis estático con Ruff | Pendiente | Análisis ejecutado y hallazgos registrados |
| T06 | Identificar y documentar defectos | Pendiente | Defectos registrados y clasificados |
| T07 | Corregir los defectos identificados | Pendiente | Código corregido y cambios registrados |
| T08 | Ejecutar pruebas de regresión | Pendiente | Pruebas repetidas sobre la versión corregida |
| T09 | Calcular indicadores de calidad | Pendiente | Indicadores calculados con resultados reales |
| T10 | Realizar revisión final y decisión de liberación | Pendiente | Decisión documentada y evidencias completas |

### Estados del tablero
- Pendiente: actividad todavía no iniciada.
- En proceso: actividad que se está ejecutando actualmente.
- Terminado: actividad completada y con evidencia verificable.


## P3 – Registro de incidencia

### INC-01 – Error en el límite de aplicación del descuento

| Campo | Descripción |
|---|---|
| ID | INC-01 |
| Requisito asociado | RQ-02 |
| Prueba asociada | test_umbral |
| Versión | Inicial |
| Entrada | S/ 100 |
| Resultado esperado | S/ 90 |
| Resultado observado | S/ 100 |
| Severidad | Alta |
| Estado | Abierta |
| Causa identificada | La condición utiliza monto > 100 en lugar de incluir el límite de S/ 100. |

### Pasos para reproducir
1. Ejecutar la función total(100).
2. Comprobar el resultado devuelto.
3. Comparar el resultado observado con el esperado.

### Cambio correctivo propuesto
Modificar la condición de aplicación del descuento para incluir las compras de S/ 100 o más, utilizando `monto >= 100`.

### Repetición de pruebas
Pendiente de ejecutar después de aplicar la corrección.

## P4 – Matriz de trazabilidad de requisitos

La matriz de trazabilidad permite relacionar los requisitos funcionales del piloto con sus respectivos casos de prueba y resultados de ejecución. De esta manera, se comprueba que cada requisito tenga una verificación asociada.

| Requisito | Descripción | Caso de prueba | Resultado esperado | Resultado final |
|---|---|---|---|---|
| RQ-01 | No aplicar descuento a compras menores de S/ 100. | test_menor | 99 → 99 | Aprobado |
| RQ-02 | Aplicar descuento de S/ 10 a compras de S/ 100 o más. | test_umbral y test_mayor | 100 → 90 y 101 → 91 | Aprobado |
| RQ-03 | Rechazar montos negativos. | test_negativo | -1 → ValueError | Aprobado |

### Verificación de trazabilidad

- Requisitos funcionales identificados: 3.
- Requisitos con pruebas asociadas: 3.
- Requisitos validados: 3.
- Porcentaje de trazabilidad: 100 %.

La incidencia INC-01, relacionada con el requisito RQ-02, fue corregida modificando la condición del descuento para incluir el monto límite de S/ 100. Posteriormente, se repitieron las pruebas para verificar el comportamiento esperado.

## P5 – Tablero de indicadores de calidad

Se establecieron indicadores para medir el estado del software antes y después de aplicar la corrección. Estos permiten evaluar el cumplimiento de los requisitos, la trazabilidad, los defectos pendientes y los resultados del análisis estático.

| Indicador | Línea base | Valor final | Meta | Evidencia |
|---|---:|---:|---:|---|
| Pruebas aprobadas | 3/4 = 75 % | 4/4 = 100 % | 100 % | Ejecuciones de unittest |
| Trazabilidad validada | 2/3 = 66,7 % | 3/3 = 100 % | 100 % | Matriz P4 |
| Defectos altos abiertos | 1 | 0 | 0 | Incidencia INC-01 |
| Hallazgos de Ruff | 0 | 0 | 0 | Ejecuciones de Ruff |

### Evaluación de los indicadores

La comparación evidencia una mejora entre la versión inicial y la versión corregida. El porcentaje de pruebas aprobadas pasó de 75 % a 100 %, mientras que la trazabilidad de requisitos aumentó de 66,7 % a 100 %.

Asimismo, la incidencia de severidad alta identificada durante la ejecución inicial fue corregida y verificada. El análisis estático mantuvo cero hallazgos en ambas versiones.

Los resultados permiten comprobar el cumplimiento de las metas técnicas establecidas para el piloto, siempre que las evidencias correspondan a la misma versión final evaluada.

## P6 – Acta de revisión y mejora

### Datos de la revisión

| Campo | Descripción |
|---|---|
| Proyecto | Lab10 – Calidad de Software |
| Versión revisada | Versión corregida |
| Responsable | Anthony Ronaldo Cahui Benegas |
| Tipo de revisión | Revisión de preparación para la liberación |

### Evaluación de criterios

| Criterio | Estado | Evidencia |
|---|---|---|
| Proceso definido | Cumple | Ficha P1 y tablero Kanban P2 |
| Aplicación demostrada | Cumple | Incidencia INC-01, corrección y segunda ejecución |
| Evidencia coherente | Cumple | Matriz P4 y tablero de indicadores P5 |
| Preparación organizacional | Parcial | Se requiere demostrar el uso sostenido del proceso en otros proyectos, formación y revisión independiente |

### Hallazgos identificados

Durante la revisión se identificó que la versión inicial presentaba un defecto en la aplicación del descuento para compras de S/ 100. Este problema fue registrado como INC-01 y corregido mediante la modificación de la condición correspondiente.

También se identificó que, aunque el piloto cuenta con evidencias técnicas de verificación y seguimiento, todavía se requieren evidencias organizacionales adicionales para demostrar la adopción sostenida del proceso.

### Acción de mejora

| Acción | Responsable | Plazo |
|---|---|---|
| Aplicar el proceso definido en nuevos proyectos y conservar sus evidencias. | Responsable del proceso | Próximo ciclo de trabajo |
| Realizar revisiones independientes y fortalecer la formación sobre calidad de software. | Equipo del proyecto | Próxima revisión |

### Decisión de liberación

La liberación del piloto quedará condicionada a la verificación de las cuatro metas establecidas: 100 % de pruebas aprobadas, 100 % de trazabilidad validada, cero defectos altos abiertos y cero hallazgos de Ruff. Las evidencias deben corresponder a la misma versión final evaluada.

La preparación organizacional se considera parcial, debido a que el ejercicio corresponde a un piloto individual y no demuestra todavía la institucionalización del proceso en otros proyectos.

## Registro de evidencias de la versión final

| Evidencia | Identificador o enlace |
|---|---|
| Repositorio del proyecto | https://github.com/acahuib/Lab10-CalidadSoftware |
| Commit de la versión evaluada | `7af61d3` |
| Ejecución de GitHub Actions | https://github.com/acahuib/Lab10-CalidadSoftware/actions/runs/45846087938 |
| Flujo ejecutado | Calidad |
| Rama evaluada | main |
| Estado de GitHub Actions | Exitoso |

Las evidencias permiten identificar la versión del proyecto evaluada y consultar la ejecución del flujo automatizado de calidad.
