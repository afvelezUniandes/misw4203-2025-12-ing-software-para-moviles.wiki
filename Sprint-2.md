# 🔄 Retrospectiva de la iteración 1

## 📊 Burn Down Chart

<img width="1124" alt="image" src="https://github.com/user-attachments/assets/b3f276f0-7b64-4824-a763-d1bad1eabb42" />

## 📈 Análisis del Burn Down Chart

Como se puede observar en el Burn Down Chart, el equipo mantuvo un ritmo constante de desarrollo durante la iteración. Completamos las 2 historias de usuario principales (HU01 y HU02) y sus respectivas pruebas automatizadas, alcanzando los 8 puntos estimados para esta iteración. La línea de progreso real muestra cómo fuimos completando el trabajo de manera gradual, con un ligero retraso inicial que fue compensado en la última parte de la iteración.

## 🔍 Texto Retrospectivo de la Iteración 1

### ✅ Logros

Durante la iteración 1, nuestro equipo logró implementar completamente las historias de usuario HU01 (Consultar catálogo de álbumes) y HU02 (Consultar la información detallada de un álbum), cumpliendo con todos los objetivos planteados inicialmente. Entre los principales logros destacan:

1. **🚀 Implementación completa de las funcionalidades**: Se desarrollaron exitosamente las dos historias de usuario planificadas, permitiendo a los usuarios visualizar el catálogo de álbumes y consultar información detallada de cada álbum.

2. **🏗️ Aplicación de patrones arquitectónicos**: Se implementó correctamente el patrón MVVM junto con Repository y Service Adapter, estableciendo una base sólida para el desarrollo futuro.

3. **📝 Documentación exhaustiva**: Se actualizó el README con instrucciones detalladas para la instalación y configuración local, y se documentó el diseño arquitectónico en la wiki.

4. **🧪 Pruebas automatizadas**: Se implementaron pruebas E2E con Espresso que verificaron el correcto funcionamiento de las historias de usuario, como se evidencia en los resultados de la estrategia de pruebas.

5. **🔧 Gestión efectiva del repositorio**: Se configuró correctamente GitFlow y se generó el APK para facilitar la instalación en dispositivos físicos.

### 🔄 Oportunidades de mejora

A pesar de los logros, identificamos algunas áreas de mejora para las próximas iteraciones:

1. **⏱️ Estimación de tareas**: Hubo cierta subestimación inicial del esfuerzo requerido para implementar las pruebas automatizadas, lo que generó una ligera presión en la última semana de la iteración.

2. **💬 Comunicación**: Aunque utilizamos WhatsApp como medio principal de comunicación, en ocasiones la respuesta no fue tan rápida como se esperaba, especialmente durante los fines de semana.

### 🎯 Acciones para la Iteración 2

Para mejorar nuestro desempeño en la próxima iteración, proponemos:

1. **📏 Mejorar la precisión de las estimaciones**: Dedicar más tiempo a la planificación inicial y considerar la complejidad de las pruebas automatizadas.

2. **📱 Optimizar la comunicación**: Establecer horarios específicos para actualizar el estado de las tareas y responder mensajes importantes dentro del equipo.

# Evidencias de reunión
[Acta 05](https://drive.google.com/file/d/138aUpYkeR4j4hMW8LSDEHhhSLgstW1QP/view)

[Acta 06](https://drive.google.com/file/d/1vYlIMTSVcHR0LsCUbnRJCmaRUhSnd-Mc/view)

# Diseño arquitectónico y estrategia de pruebas

A manera general se tiene la siguiente arquitectura.

![ArquitecturaGeneral](https://github.com/user-attachments/assets/e06f303f-289f-4dd8-af0b-e2736063b237)

El diseño arquitectónico con sus diferentes diagramas y la estrategia está disponible en:

- [Arquitectura y estrategia](https://uniandes-my.sharepoint.com/:b:/g/personal/jd_garciaa1_uniandes_edu_co/EdVR8vFLqEVIiHJEHn-SQcMBL28aeDGNFlLzPmqSGdMCTg?e=dhMgbd)

Para la estrategia de pruebas se definieron casos de prueba de extremo a extremo haciendo uso de Espresso en Android Studio. A continuación se evidencia su funcionamiento y en el siguiente video:

- [Video a Youtube](https://youtu.be/KksxJDNbE24)

También se evidencia su correcta ejecución por consola:

![image](https://github.com/user-attachments/assets/dcb38d28-b3d1-46a2-ac4f-b9175d0ae19b)

No se evidencian issues en el desarrollo de la HU03, HU04 Y HU05.