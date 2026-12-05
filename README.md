[README.md](https://github.com/user-attachments/files/35900912/README.md)
# UHD Optimizer

**Un proyecto de optimización y diagnóstico para Geometry Dash, enfocado
en equipos con gráficos integrados Intel UHD.**

-   **Autor:** Keilher
-   **ID del mod:** `keilher.uhd-optimizer`
-   **Versión del proyecto:** `v0.2.0`
-   **Geometry Dash objetivo:** `2.2091`
-   **Geode objetivo:** `6.1.0`
-   **Sistema objetivo:** Windows x64
-   **GPU de referencia:** Intel UHD Graphics 630

## Descripción

UHD Optimizer es un proyecto cuyo objetivo es investigar y desarrollar
herramientas que ayuden a mejorar la estabilidad y el rendimiento de
Geometry Dash en equipos con gráficos integrados, especialmente Intel
UHD 630.

La meta es reducir tirones y mejorar la estabilidad de los FPS sin
prometer mejoras que todavía no hayan sido comprobadas mediante pruebas.

## Estado actual

Esta versión es un **prototipo de diagnóstico**.

Actualmente, la configuración del perfil (`balanced`, `low` o
`compatibility`) guarda una preferencia del usuario. La opción de
detección OpenCL está pensada para comprobar si Windows expone un
dispositivo compatible.

**Importante:** el prototipo no reemplaza el sistema de renderizado de
Geometry Dash ni acelera actualmente sus gráficos. La detección de
OpenCL, por sí sola, no significa que el juego esté usando la GPU
mediante OpenCL.

## Objetivos del proyecto

-   Detectar información útil de la GPU disponible.
-   Investigar compatibilidad con OpenCL cuando esté disponible.
-   Crear perfiles de configuración claros.
-   Investigar posibles mejoras de estabilidad y reducción de tirones.
-   Medir los cambios con pruebas reproducibles antes de afirmar que
    existe una mejora.
-   Mantener compatibilidad con las versiones objetivo de Geometry Dash
    y Geode.

## Equipo de referencia

El desarrollo toma como referencia un equipo con estas características:

  -----------------------------------------------------------------------
  Componente                          Especificación
  ----------------------------------- -----------------------------------
  PC                                  HP ProDesk 400 G5 SFF

  Procesador                          Intel Core i5 de 8.ª generación
                                      (modelo exacto por confirmar)

  Memoria RAM                         8 GB

  Gráficos                            Intel UHD Graphics 630

  Sistema                             Windows 11 de 64 bits
  -----------------------------------------------------------------------

Los resultados pueden variar según el equipo, los controladores, la
versión del juego y los mods instalados.

## Configuración disponible

  -----------------------------------------------------------------------
  Opción                              Descripción
  ----------------------------------- -----------------------------------
  `profile`                           Preferencia guardada: `balanced`,
                                      `low` o `compatibility`.

  `detect_opencl_gpu`                 Activa o desactiva la comprobación
                                      de dispositivos OpenCL al iniciar.
  -----------------------------------------------------------------------

En el prototipo, estas opciones no modifican todavía el renderizado del
juego.

## Instalación y desarrollo

El archivo fuente del proyecto no es un mod instalable por sí mismo.
Para probarlo dentro de Geode, primero debe compilarse con el SDK y las
herramientas de desarrollo compatibles.

Requisitos previstos:

-   Geode SDK compatible con Geode `6.1.0`.
-   Geode CLI compatible.
-   Herramientas de compilación de C++ para Windows.
-   Código fuente del proyecto y sus archivos de configuración.

Después de compilar correctamente, se generará un archivo `.geode` que
podrá instalarse desde Geode.

## Pruebas de rendimiento

Antes de publicar una versión que afirme mejorar el rendimiento, se
deben comparar pruebas con las mismas condiciones:

1.  Usar la misma versión de Geometry Dash.
2.  Mantener iguales los ajustes gráficos y el nivel de prueba.
3.  Comparar el juego con el mod desactivado y activado.
4.  Registrar FPS, estabilidad y tirones.
5.  Repetir las pruebas y documentar los resultados.

No se deben anunciar porcentajes de mejora sin mediciones verificables.

## Licencia

Este proyecto está pensado para publicarse bajo la **MIT License**.
Antes de distribuirlo, incluye el archivo `LICENSE` con el texto oficial
de esa licencia.

Si se incorpora código de otros proyectos, primero hay que revisar sus
licencias y cumplir sus condiciones. No se debe asumir que el código de
terceros puede relicenciarse bajo MIT.

## Aviso

UHD Optimizer es un proyecto independiente y no está afiliado
oficialmente con RobTop Games, Geometry Dash ni Geode. No se garantiza
que mejore el rendimiento en todos los equipos.

------------------------------------------------------------------------

**Desarrollado por Keilher.**
