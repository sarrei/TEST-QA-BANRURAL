# Plan de ataque - Prueba técnica QA

## Objetivo

Validar el funcionamiento del juego "Adivina tu número" de acuerdo con los requerimientos definidos en el README.md, identificar los errores existentes, aplicar las correcciones necesarias y verificar que el flujo completo funcione correctamente.

## Estrategia de prueba

Para realizar la validación se revisaron primero los requerimientos funcionales definidos para el juego.

Se realizaron pruebas manuales directamente desde el navegador, validando:

- Generación del número aleatorio.
- Ingreso de números válidos.
- Ingreso de datos inválidos.
- Comparación entre el número ingresado y el número a adivinar.
- Control de intentos.
- Condición de victoria.
- Condición de derrota.
- Reinicio de la partida.
- Comportamiento después de finalizar el juego.
- Mensajes mostrados al usuario.

También se utilizó la consola del navegador para identificar posibles errores de JavaScript durante la ejecución.

---

## Errores encontrados y soluciones

### 1. Generación incorrecta del número a adivinar

**Error encontrado:**  
La generación del número aleatorio no garantizaba correctamente un número entero dentro del rango requerido de 1 a 100.

**Solución:**  
Se corrigió la generación del número utilizando una operación que garantiza un valor entero dentro del rango establecido.

**Resultado esperado:**  
El número secreto siempre debe ser un entero entre 1 y 100.

---

### 2. Validación incorrecta de datos ingresados

**Error encontrado:**  
El juego permitía procesar entradas que no correspondían a números enteros válidos.

Entre los casos evaluados se encontraron:

- Campo vacío.
- Texto.
- Números decimales.
- Valores menores a 1.
- Valores mayores a 100.

**Solución:**  
Se agregó una validación antes de procesar el intento para asegurar que el valor ingresado sea un número entero entre 1 y 100.

Las entradas inválidas no incrementan el número de intentos.

**Resultado esperado:**  
Solamente los valores enteros válidos entre 1 y 100 deben ser considerados como intentos.

---

### 3. Control incorrecto de intentos

**Error encontrado:**  
El contador de intentos no respetaba correctamente el límite máximo establecido.

**Solución:**  
Se ajustó la lógica para contabilizar únicamente intentos válidos y limitar la partida a un máximo de 10 intentos.

**Resultado esperado:**  
El usuario dispone de un máximo de 10 intentos válidos para adivinar el número.

---

### 4. Comparación incorrecta entre números

**Error encontrado:**  
La aplicación no mostraba correctamente el mensaje correspondiente al comparar el número ingresado con el número secreto.

**Solución:**  
Se corrigió la condición de comparación para determinar correctamente si el número ingresado es mayor o menor que el número a adivinar.

**Resultado esperado:**

Si el número ingresado es mayor:

`Incorrecto! El número es mayor!`

Si el número ingresado es menor:

`Incorrecto! El número es menor!`

---

### 5. Condición de victoria

**Error encontrado:**  
El flujo de la aplicación no controlaba correctamente el escenario en el que el usuario adivinaba el número.

**Solución:**  
Se corrigió la condición de victoria para finalizar la partida cuando el usuario ingresa el número correcto.

**Resultado esperado:**  
Debe mostrarse el mensaje:

`Felicitaciones! adivinaste el número!`

El mensaje se presenta en color verde y la partida finaliza.

---

### 6. Condición de derrota

**Error encontrado:**  
La aplicación no controlaba correctamente la finalización del juego después de utilizar los 10 intentos permitidos.

**Solución:**  
Se ajustó el flujo para finalizar la partida después del décimo intento válido cuando el usuario no ha adivinado el número.

**Resultado esperado:**  
Debe mostrarse el mensaje:

`!!!Pérdistes!!!`

El mensaje se presenta en color rojo.

---

### 7. El juego permitía continuar después de finalizar

**Error encontrado:**  
Después de ganar o perder una partida era posible continuar interactuando con el juego.

**Solución:**  
Se bloqueó el ingreso de nuevos intentos una vez alcanzado un estado final de victoria o derrota.

**Resultado esperado:**  
Después de finalizar la partida no deben procesarse nuevos intentos hasta iniciar un nuevo juego.

---

### 8. Reinicio de la partida

**Error encontrado:**  
El estado del juego no se restablecía completamente al iniciar una nueva partida.

**Solución:**  
Se ajustó el proceso de reinicio para:

- Generar un nuevo número secreto.
- Restablecer los intentos.
- Limpiar los números ingresados.
- Limpiar los mensajes anteriores.
- Habilitar nuevamente el ingreso de datos.

**Resultado esperado:**  
El usuario debe poder iniciar una nueva partida desde un estado limpio.

---

## Mejoras de usabilidad realizadas

Además de las correcciones funcionales se realizaron algunos ajustes de experiencia de usuario sin modificar las reglas del juego:

- Se agregó la posibilidad de enviar un intento presionando la tecla Enter.
- Se mejoró la presentación del historial de números ingresados, separándolos por comas.
- Se mejoró la visualización de los mensajes dentro de la interfaz.
- Se mejoró la distribución visual del formulario.
- Se integró el botón para iniciar una nueva partida dentro del contenedor principal.
- Se mejoró la visualización responsive para diferentes tamaños de pantalla.
- Se devuelve el foco al campo de entrada para facilitar intentos consecutivos.

Estas mejoras no modifican la lógica de negocio definida en los requerimientos.

---

## Casos de prueba ejecutados

| Caso | Entrada / Acción | Resultado esperado | Resultado |
|---|---|---|---|
| CP-01 | Campo vacío | No procesa el intento | Correcto |
| CP-02 | Texto | No procesa el intento | Correcto |
| CP-03 | Número decimal | No procesa el intento | Correcto |
| CP-04 | Número 0 | No procesa el intento | Correcto |
| CP-05 | Número 101 | No procesa el intento | Correcto |
| CP-06 | Número 1 | Procesa el intento | Correcto |
| CP-07 | Número 100 | Procesa el intento | Correcto |
| CP-08 | Número menor al secreto | Muestra mensaje de número menor | Correcto |
| CP-09 | Número mayor al secreto | Muestra mensaje de número mayor | Correcto |
| CP-10 | Número correcto | Muestra mensaje de victoria en verde | Correcto |
| CP-11 | 10 intentos incorrectos | Muestra mensaje de derrota en rojo | Correcto |
| CP-12 | Acierto en el último intento | Finaliza con victoria | Correcto |
| CP-13 | Intentar después de ganar | No procesa nuevos intentos | Correcto |
| CP-14 | Intentar después de perder | No procesa nuevos intentos | Correcto |
| CP-15 | Reiniciar partida | Restablece correctamente el juego | Correcto |
| CP-16 | Presionar Enter | Procesa el intento correctamente | Correcto |

---

## Prueba de regresión

Después de aplicar las correcciones se volvió a ejecutar el flujo completo del juego para verificar que los cambios no afectaran otras funcionalidades.

Se validó nuevamente:

- Ingreso mediante botón.
- Ingreso mediante tecla Enter.
- Validaciones.
- Conteo de intentos.
- Comparación de números.
- Victoria.
- Derrota.
- Historial de números.
- Reinicio del juego.

No se identificaron errores de JavaScript durante la validación final en el navegador.

## Resultado final

Después de realizar las correcciones y las pruebas correspondientes, el juego cumple con la lógica funcional solicitada para la prueba técnica y permite completar correctamente una partida desde su inicio hasta los escenarios de victoria o derrota.