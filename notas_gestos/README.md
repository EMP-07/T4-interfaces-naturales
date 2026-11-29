# Actividad 2 · Agitar para deshacer

App Flutter de notas: al agitar el móvil se recupera la última nota borrada. El gesto se puede desactivar y siempre hay un botón «Deshacer».

![Captura de la app](captura_actividad2.png)

## Reflexión

### 1. Umbrales de 10, 15 y 25 m/s²

He probado los tres umbrales cambiando el valor de `DetectorAgitado(umbral: ...)` en `main.dart`. Como no tenía el móvil conectado, lo he probado en el emulador con *Virtual sensors → Device Pose*: moviendo los deslizadores despacio para simular caminar y rápido para simular una sacudida.

| Umbral | ¿Se activa sin querer al caminar? | ¿Detecta bien una sacudida? |
|--------|-----------------------------------|-----------------------------|
| 10     | No                                | Sí, agitando fuerte         |
| 15     | No                                | Sí, agitando fuerte         |
| 25     | No                                | Sí, agitando fuerte         |

En el emulador los tres umbrales se comportan igual, porque al mover los deslizadores con el ratón solo se generan movimientos muy suaves o muy bruscos, sin término medio como al caminar de verdad.

**Elijo 15 m/s² porque** es el punto medio. Con 10, en un móvil real, el movimiento normal al caminar con el móvil en la mano podría activar el gesto sin querer. Con 25 habría que agitar con mucha fuerza, lo que es incómodo y más difícil para algunas personas. 15 evita las activaciones accidentales sin obligar a hacer un gesto exagerado.

### 2. ¿Por qué userAccelerometerEventStream y no accelerometerEventStream?

`accelerometerEventStream` incluye la **gravedad**: con el móvil quieto mide unos 9,8 m/s² en el eje que apunta hacia el suelo. En cambio, `userAccelerometerEventStream` **quita la gravedad** y solo mide el movimiento que hace el usuario: con el móvil quieto da casi 0 en los tres ejes.

Si usara `accelerometerEventStream`, con el móvil **en reposo** el módulo siempre valdría unos 9,8 m/s² aunque nadie lo moviera. Con un umbral de 10 casi cualquier movimiento pequeño lo superaría y la app recuperaría notas sin querer. Usando `userAccelerometerEventStream`, el reposo es 0 y el umbral mide solo la fuerza del gesto.

### 3. Condiciones de WCAG 2.5.4 (Activación mediante movimiento) que cumple la app

1. **Hay una alternativa en la interfaz:** lo que se hace agitando (recuperar la nota borrada) también se puede hacer con el botón **«Deshacer»** del aviso que aparece al borrar.
2. **El gesto se puede desactivar:** el interruptor **«Agitar para deshacer»** apaga el sensor para evitar activaciones sin querer, y el icono de la barra superior indica si está activo.