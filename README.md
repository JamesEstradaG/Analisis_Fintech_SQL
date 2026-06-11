# Análisis de Transacciones Fintech con SQL

Este es el cuarto proyecto de mi portafolio profesional. En este repositorio aplico lógica relacional para el análisis de transacciones financieras.

## Objetivo del Proyecto
El objetivo principal fue diseñar una consulta eficiente en SQL capaz de aislar transferencias bancarias válidas y detectar automáticamente aquellas operaciones que superan el promedio global de la plataforma.

## Herramientas y Técnicas Utilizadas
* **Lenguaje:** SQL.
* **CTEs:** Utilizadas para crear tablas temporales en la memoria, limpiar el código, aislar las transacciones exitosas y mejorar la legibilidad del script.
* **Subconsultas:** Implementadas dentro de la cláusula `WHERE` para calcular el promedio global de los montos y usarlo como filtro de comparación en la consulta principal.

## Lógica de Negocio Aplicada
1. **Limpieza en Memoria:** En lugar de consultar directamente la tabla cruda, se generó la expresión `TransaccionesValidas` para descartar previamente cualquier operación fallida, cancelada o en proceso. Esto optimiza el rendimiento.
2. **Cálculo Dinámico:** La subconsulta calcula el promedio, permitiendo que el reporte sea automático. Si el promedio de la app sube mañana, el código no necesita ser modificado, se ajusta solo.

---
*Proyecto diseñado para demostrar dominio en la estructuración de consultas, legibilidad de código y enfoque a resultados de negocio en el ecosistema financiero.*
