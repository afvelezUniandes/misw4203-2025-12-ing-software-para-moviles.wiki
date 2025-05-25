# 🔄 Retrospectiva de la iteración 2

## 📊 Burn Down Chart

![burndownchart - it2](https://github.com/user-attachments/assets/7622aa03-e29c-4f78-9b58-fd6debba8904)


## 📈 Análisis del Burn Down Chart

Como se puede observar en el Burn Down Chart, el equipo mantuvo un ritmo de desarrollo diferente al ideal durante la iteración 2. Completamos las 3 historias de usuario planificadas (HU03, HU04 y HU05) junto con las optimizaciones y pruebas requeridas, alcanzando los 15 puntos estimados para esta iteración.

La línea de progreso real muestra que durante los primeros días nos mantuvimos en los 15 puntos iniciales, dedicando tiempo a la investigación y configuración de las optimizaciones. A partir del día 7, comenzamos a avanzar con mayor velocidad, completando el trabajo de manera constante hasta finalizar todas las tareas justo al término de la iteración

## 🔍 Texto Retrospectivo de la Iteración 2

### ✅ Logros

Durante la iteración 2, nuestro equipo logró implementar completamente las historias de usuario HU03 (Consultar el listado de artistas), HU04 (Consultar la información detallada de un artista) y HU05 (Consultar listado de coleccionistas), cumpliendo con todos los objetivos planteados inicialmente. Entre los principales logros destacan:

🚀 Implementación completa de funcionalidades: Se desarrollaron exitosamente las tres historias de usuario planificadas, ampliando significativamente las capacidades de la aplicación.

⚡ Optimización de rendimiento: Se aplicaron micro-optimizaciones utilizando Lint de Android y se implementaron hilos/co-rutinas para evitar ANRs, mejorando notablemente el desempeño de la aplicación.

🧪 Pruebas automatizadas robustas: Se implementaron pruebas E2E con Espresso para todas las funcionalidades, garantizando la calidad del software.

🔄 Oportunidades de mejora
A pesar de los logros, identificamos algunas áreas de mejora para la próxima iteración:

⏱️ Distribución del trabajo: La carga de trabajo no fue completamente uniforme a lo largo de la iteración, con una concentración mayor de esfuerzo después del día 7.

📄 Documentación de optimizaciones: Aunque realizamos las micro-optimizaciones requeridas, no documentamos adecuadamente estos cambios en la wiki del proyecto, lo que dificulta el seguimiento y la aplicación de estas mejoras en futuras iteraciones.

🎯 Acciones para la Iteración 3
Para mejorar nuestro desempeño en la próxima iteración, proponemos:

📝 Priorizar la documentación técnica: Asignar tiempo específico para documentar en la wiki todas las optimizaciones y decisiones técnicas importantes inmediatamente después de implementarlas.

♿ Enfoque en accesibilidad: Dedicar tiempo específico a investigar y aplicar buenas prácticas de accesibilidad en todas las funcionalidades existentes y nuevas.

# Evidencias de reunión

[Acta 07](https://drive.google.com/file/d/1Njnp6pmlnwPtqq_YVuzBsvidgZfWRxxX/view)

[Acta 08](https://drive.google.com/file/d/1gHAYdcfn-WY1UnP0eXraWuGwgXqz3Bdz/view)

# Diseño arquitectónico y estrategia de pruebas

A manera general se tiene la siguiente arquitectura.

![ArquitecturaGeneral](https://github.com/user-attachments/assets/e06f303f-289f-4dd8-af0b-e2736063b237)

El diseño arquitectónico con sus diferentes diagramas y la estrategia está disponible en:

- [Arquitectura y estrategia](https://uniandes-my.sharepoint.com/:b:/g/personal/jd_garciaa1_uniandes_edu_co/EWSe0q6EgmdIvn-sN8ZyBcABTumZ_MzNvhvwddvMFSZT6g?e=yf5FfZ)

Para la estrategia de pruebas se definieron casos de prueba de extremo a extremo haciendo uso de Espresso en Android Studio. A continuación se evidencia su funcionamiento y en el siguiente video:

- [Video a Youtube](https://www.youtube.com/watch?v=abB_vHjlE34)

También se evidencia su correcta ejecución por consola:

![image](https://github.com/user-attachments/assets/e6427046-2c78-4d5d-a301-7d40d5a06fca)

No se evidencian issues en el desarrollo de la HU06, HU07 Y HU08.

# Analisis de accesibilidad

El analisis de accesibilidad realizado se puede encontrar en el siguiente enlace:

- [Analisis de accesibilidad](https://uniandes-my.sharepoint.com/:b:/g/personal/jd_garciaa1_uniandes_edu_co/EbN3JoY5BRZEpUgV4ToS_3cBQ72p4jne6b5orPZoVLw7KQ?e=e4cFaQ)

Los archivos o analisis realizados con la aplicación de accesibilidad de google se pueden encontrar en el siguiente zip:
- [zip con el analisis de la app de Google](https://uniandes-my.sharepoint.com/:u:/g/personal/jd_garciaa1_uniandes_edu_co/EZinC4xZvrlCmPMYWpuwj70BXz5bVkXLwE6SHkcktw8Tuw?e=uhsaBZ)

# 📱 Buenas Prácticas Implementadas en VinylWave

## 🧠 Optimización de Memoria

- **Lazy Loading**: Implementación de carga perezosa para componentes UI solo cuando son visibles en pantalla.
- **Gestión eficiente de imágenes**: Uso de Coil con configuración de cache y redimensionado automático.
- **ViewModels con alcance adecuado**: Asociados al ciclo de vida correcto para evitar fugas de memoria.
- **Colecciones eficientes**: Uso de estructuras de datos inmutables y optimizadas para Compose.
- **Dispose de recursos**: Liberación sistemática de recursos cuando no se necesitan.

## ⚡ Prevención de ANRs

- **Corrutinas para operaciones asíncronas**: Todas las operaciones de red y base de datos ejecutadas fuera del hilo principal.
- **Estados UI gestionados eficientemente**: Implementación de StateFlow y SharedFlow para propagación de cambios.
- **Throttling y debouncing**: En eventos de usuario como búsquedas o scrolling.
- **Operaciones batch**: Agrupación de operaciones similares para reducir sobrecarga.
- **Cancelación apropiada**: Todas las operaciones de larga duración son cancelables.

## ♿ Mejoras de Accesibilidad

- **Etiquetas semánticas**: Uso consistente de semantics y testTags en componentes Compose.
- **ContentDescription detallado**: Para todas las imágenes y elementos visuales.
- **Soporte de TalkBack**: Navegación completa de la aplicación mediante TalkBack.
- **Tamaños de texto adaptables**: Compatibilidad con configuraciones de fuente grande del sistema.
- **Contraste adecuado**: Verificación de ratio de contraste en todos los textos según pautas WCAG.
- **Estados de error claros**: Mensajes descriptivos y acciones correctivas visibles.

## 🧪 Testing Robusto

- **Tests instrumentados**: Validación exhaustiva de flujos de usuario con Compose Testing.
- **Patrones de espera**: Implementación de waitUntil para elementos asíncronos.
- **Verificación de estados**: Comprobación de estados de UI en diferentes condiciones.
- **Cobertura de casos extremos**: Tests para condiciones de red deficiente y memoria baja.