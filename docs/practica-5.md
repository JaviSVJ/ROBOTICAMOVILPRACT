# Práctica 5: Laser Mapping

## 1 Objetivo de la práctica
El objetivo de esta práctica es programar un robot móvil diferencial equipado con un sensor láser 2D y odometría/localización para que explore de forma **100% autónoma** un almacén cerrado con pasillos y estanterías en Unibotics. A medida que navega sin colisionar, el robot debe construir en tiempo real su **mapa de ocupación 2D (Occupancy Grid Map)** de `970 x 1500` píxeles y publicarlo en la interfaz web (`WebGUI.setUserMap()`).

## 2 Decisiones de Diseño y Arquitectura

Modelo Probabilístico de Rejilla de Ocupación (Log-Odds) :  En lugar de trabajar directamente con probabilidades multiplicativas (que saturan las celdas en `0.0` y bloquean su actualización futura), cada píxel almacena su probabilidad en formato **Log-Odds** ($l = \log\frac{p}{1-p}$), inicializado a `0.0` ($p = 0.5$, color gris `128`).

* **Celdas libres (`LOG_LIBRE = -0.35`):** Se traza cada rayo láser hasta el `95%` de su longitud para restar evidencia de ocupación y pintar el suelo transitado en blanco (`255`).
* **Impactos reales (`LOG_OCUPADO = +1.45`):** Solo los rayos con impacto real (`dist < RANGO_MAX_LASER`) suman evidencia positiva, aumentando a 4-vecinos para que las paredes exteriores y estanterías formen bordes negros (`0`) continuos y sin huecos.

Exploración Autónoma Orientada a Zonas Grises : Para evitar que el robot repita siempre el mismo circuito cerrado alrededor de una sala, el controlador reactivo analiza sectores angulares estrechos en el frontal porqye sino se quedaba sin pasar por los pasillos y evalúa periódicamente en qué lateral queda mayor proporción de **territorio sin explorar (`128`)**, priorizando los giros hacia las zonas desconocidas del almacén.


## 3 Implementación del Código
He utilizado un núcleo vectorizado en NumPy encargado de integrar cada barrido láser sobre la rejilla Log-Odds y transformar las probabilidades al formato `uint8` que espera la interfaz web.

## 4 Problemas Encontrados y Soluciones

Deformación geométrica del mapa al girar el robot : Al integrar barridos láser mientras el robot pivotaba sobre sí mismo, cualquier desfase angular provocaba que las paredes rectas del almacén se curvaran formando manchas ovaladas.
Solución: Se restringió la actualización de rejilla_log únicamente a los tramos de avance estable (not girando) cada 0.35 m recorridos, y se calibró la transformación afín directamente con tres puntos de referencia de WebGUI.poseToMap().

Bloqueo de celdas en 0.0 y bucle repetitivo en la misma sala : Al usar probabilidades multiplicativas, los píxeles que alcanzaban 0.0 quedaban bloqueados de forma permanente y no podían volver a marcarse como obstáculo; además, un cono frontal demasiado ancho impedía que el robot entrase por los pasillos estrechos entre estanterías.
Solución: Se sustituyó el producto de probabilidades por Log-Odds aditivos acotados entre [-3.0, 4.5], se estrechó el cono de seguridad frontal (±26°) y se añadió un evaluador de celdas grises laterales (contar_gris_lateral()) para forzar desvíos hacia las zonas aún sin cartografiar.

## 5 Vídeo del funcionamiento

https://youtube.com/shorts/wPelEZZxqoI

## 6 Conclusión

La combinación de un modelo probabilístico Log-Odds vectorizado con una navegación reactiva orientada a zonas desconocidas permite reconstruir mapas 2D precisos sin comprometer la frecuencia de control de 50 Hz. La separación entre el filtrado de giros y el trazo de rayos elimina la deriva geométrica y garantiza bordes nítidos tanto en muros exteriores como en pasillos interiores.

