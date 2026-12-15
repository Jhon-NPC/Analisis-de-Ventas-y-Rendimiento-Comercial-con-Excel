# Análisis de ventas y rendimiento comercial en Excel

## Descripción del proyecto

Este proyecto consiste en analizar información de ventas de una empresa comercial utilizando Microsoft Excel. El objetivo es conocer el rendimiento de las ventas, identificar las categorías y tiendas con mejores resultados y observar cómo se comportan las ventas a lo largo del año.

Para desarrollar el análisis se utilizaron herramientas como Power Query, Power Pivot, tablas dinámicas y gráficos interactivos.

**Nota:** Se trabajó con un conjunto de datos ficticio de 800 registros correspondientes al año 2025.

## Dashboard comercial

Se creó un dashboard interactivo para visualizar los principales indicadores y comparar los resultados por categoría, tienda, vendedor y mes.

Los segmentadores permiten filtrar la información y observar los cambios en los gráficos e indicadores.

![Dashboard Comercial](Imagen.png)

## Herramientas utilizadas

- Microsoft Excel
- Power Query
- Power Pivot
- Tablas dinámicas
- Medidas DAX
- Segmentadores de datos

## Proceso realizado

1. **Revisión de datos:** Se identificaron valores vacíos, registros duplicados, fechas incorrectas y otros datos que requerían validación.
2. **Transformación de datos:** Se organizaron y prepararon las tablas utilizando Power Query.
3. **Modelo de datos:** Se relacionaron las tablas de ventas, clientes, productos y tiendas mediante Power Pivot.
4. **Cálculo de indicadores:** Se crearon medidas para obtener las ventas, costos, utilidad, margen y otros indicadores.
5. **Análisis y visualización:** Se elaboraron tablas dinámicas y gráficos para facilitar la interpretación de los resultados.

## Indicadores principales

| Indicador | Resultado |
|---|---:|
| Ventas netas | S/ 950,754.85 |
| Utilidad total | S/ 233,183.85 |
| Margen de utilidad | 24.53% |
| Unidades vendidas | 1,677 |
| Registros analizados | 800 |

## Principales resultados

- La categoría **Computación** obtuvo las mayores ventas netas y utilidad.
- La tienda de **Arequipa** registró las mayores ventas netas.
- La tienda de **Lima Centro** obtuvo el mayor margen de utilidad.
- **Carla Torres** registró las mayores ventas netas entre los vendedores.
- **Luis Mendoza** obtuvo el mayor margen de utilidad entre los vendedores identificados.
- Julio fue el mes con mayores ventas netas, mientras que septiembre registró la mayor utilidad.

## Calidad de los datos

Durante la revisión se encontraron registros con valores inconsistentes o incompletos. Estos se conservaron para evitar modificaciones o eliminaciones sin contar con información que las justifique.

En particular, los registros sin una fecha interpretable se mantuvieron en el modelo de datos sin asignarles un mes.

## Archivo del proyecto

El archivo de [Excel](<Análisis de ventas y rendimiento comercial.xlsx>) contiene el análisis comercial y el dashboard interactivo.

**Herramienta principal:** Microsoft Excel.
