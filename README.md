# Sistema de Inicialización con Variables CSS

## Descripción
Este proyecto implementa una pantalla de carga estilo "Iniciando Windows" con texto que se va acumulando progresivamente. Las frases del texto de inicialización ahora se pueden editar desde un solo lugar usando variables CSS personalizadas.

## Cómo Editar las Frases

### Ubicación de las Variables
Todas las frases se encuentran en el archivo `style.css` en la sección `:root` al inicio del archivo:

```css
:root {
  --phrase-1: "Iniciando Windows . . .";
  --phrase-2: "Arrancando Steam . . .";
  --phrase-3: "Iniciando el OBS . . .";
  --phrase-4: "Pillando un refresco . . .";
  --phrase-5: "Reproduciendo El Danubio Azul de Johan Strauss . . .";
  --phrase-6: "Iniciando el juego . . .";
  --phrase-7: "Acomodándome en la silla gaming . . .";
  --phrase-8: "Comprobando niveles de audio . . .";
  --phrase-9: "Abriendo el OBS . . .";
  --phrase-10: "Arrancando el directo . . .";
}
```

### Cómo Modificar
1. **Editar una frase existente**: Simplemente cambia el texto entre comillas en la variable correspondiente
2. **Agregar una nueva frase**: Añade una nueva variable (ej: `--phrase-11: "Tu nueva frase aquí";`)
3. **Eliminar una frase**: Comenta o elimina la variable correspondiente

### Ejemplo de Modificación
```css
:root {
  --phrase-1: "Iniciando mi PC . . .";  /* Cambié "Windows" por "mi PC" */
  --phrase-2: "Abriendo Discord . . ."; /* Cambié "Steam" por "Discord" */
  --phrase-3: "Iniciando el OBS . . .";
  /* ... resto de frases ... */
}

## Notas Técnicas
- Las variables CSS se definen en `:root` para acceso global
- El carácter `\a` representa un salto de línea en CSS
- La animación dura 600 segundos (10 minutos)
- El texto se acumula progresivamente mostrando más frases a medida que avanza el tiempo
