# Implementar conocimiento de negocio en una base de datos: un caso de uso en minería de litio

*Borrador de Marcelo con correcciones aplicadas (13/12). Sugerencias abiertas: comentarios al margen.*

Conectaste la IA a tu base de datos de química. Le preguntás "cuánto es el litio promedio del campo en 2025, en mg/L", sabés que el número anda por 350, pero el agente te dice que el promedio es 100. ¿Qué pasó? La respuesta más probable: no le diste el contexto adecuado para entender cómo funciona tu tabla: cuáles son las reglas, qué tiene que filtrar, y qué es lo que vos pretendés que diga el número.

En este artículo mostramos un ejemplo práctico y aplicado a la industria: cómo usar un agente para responder preguntas sobre datos estructurados, y cómo mejorar la calidad de respuesta con reglas de negocio que solo conoce quien genera el dato.

## El producto: cómo funciona el PoC

El producto que armamos sirve para consultar datos de subsuelo mediante lenguaje natural. El usuario pide un número o una tabla, la IA genera la query (SQL), la query se usa para obtener los datos a partir de una base de datos. Para este PoC partimos de una arquitectura donde **la IA y los datos NO se comunican**. Hacemos esto por dos razones:

1- En un diseño preliminar, el agente no lee los datos, lo que evita conflictos de gobernanza

2- En producción, escribir la consulta y analizar el resultado son pasos separados: el agente que arma la query no necesita cargar datos en su contexto.

Tiene tres componentes:

- **Visor HTML autónomo**, alojado localmente y con base de datos local (DuckDB leyendo archivos parquet), funciona como front y back end.
- La IA usa la metadata de las tablas, que se entrega junto con las instrucciones del agente, en un proyecto / agente.
- **IA agnóstica**: en este esquema el agente puede usar cualquier modelo en cualquier entorno (ChatGPT, Gemini, Claude, Copilot, etc. personal o corporativo). La IA solo genera la query sobre la base de la metadata de las tablas. Ningún dato se comparte.

La metadata se construye con archivos de texto (.yaml) para cada tabla. La estructura no sigue un estándar formal (como ODCS), sino un contrato propio y simplificado, que se carga por niveles según la consulta:

*\[IMAGEN: tabla de niveles\]*

| Nivel | Campos | Uso |
| --- | --- | --- |
| 1 | Nombre de tabla, descripción resumida, grano | Siempre |
| 2 | Columnas, reglas (uniques, not nulls, FKs, etc.), caveats, hallazgos del agente | Solo tablas relevantes según el prompt |
| 3 | Estadísticas de la tabla (forma, máx/mín, conteos, etc.) | Solo consultas específicas (ej. “qué fechas cubre la tabla X”) |
| 4 | Auditoría y procedencia | Nunca |

Como las tablas se generan con un ETL basado en YAML, la metadata se escribe mayormente en el mismo YAML de origen. Un proceso posterior identifica las tablas públicas, extrae su metadata y deja tablas, metadata y un archivo de pre-prompt en una carpeta pública. Los datos se actualizan regularmente, pero la carga de metadata y pre-prompt en la IA se hace una sola vez, salvo que haya tablas nuevas o cambios.

El flujo de una consulta:

1- El usuario pide un dato

2- El agente lee el pre-prompt y el nivel 1 (índice) de todas las tablas, que contiene nombre y descripción.

3- El agente elige las tablas (potencialmente) relevantes a la query por semántica, y lee su nivel 2 (columnas, reglas y caveats)

4- El agente arma y devuelve la query (código) junto con los supuestos y advertencias.

5- El usuario ejecuta la query en el visor (en producción, el mismo agente lo hace)

*\[FIGURA: diagrama de flujo de consulta\]*

La arquitectura hasta acá no tiene nada de especial. El valor real se empieza a ver cuando el agente entiende las reglas semánticas de negocio (caveats, table rules). Muchas de estas reglas no son obvias, y definitivamente no son conocidas por un agente agnóstico.

Ilustramos con un caso simple. Le hicimos la misma pregunta a un agente de IA dos veces: “mostrame el contenido de litio promedio del campo en 2025”. En la primera, el agente tenía acceso a las advertencias (caveats) de las tablas. En la segunda, le indicamos que las ignorara.

*\[IMAGEN 1: query con caveats\]*

*\[IMAGEN 2: query sin caveats\]*

Junto con la query, el agente con caveats devolvió estas notas:

> Uso fluid\_type = ‘BR’ para seleccionar solo muestras de salmuera, y excluyo las muestras de QA/QC.
>
> Promedio primero por pozo y después entre pozos, para que un pozo muy muestreado no pese más. Te dejo también el promedio simple de muestras como segunda columna.
>
> Hay tablas de laboratorio interno (TBL\_WELL\_CHEMISTRY) y externo (TBL\_WELL\_CHEMISTRY\_EXT). Uso solo el interno. Si querés unirlas, hay que tener en cuenta el sesgo entre laboratorios.

La diferencia se ve enseguida: con las reglas de negocio el agente entiende sutilezas como "descartar muestras de QA/QC" o "elegir pozos con tipo de fluido salmuera". Las sutilezas pueden cambiar el número de manera grosera. Para el caso "naive", el problema no es el modelo: la query es correcta para lo que el agente sabía.&#32;

Otros ejemplos:

- El contenido de sulfato en salmuera se puede obtener por titulación (SO4) o por ICP. Los valores difieren por interferencias del método, y uno u otro puede ser más adecuado según la muestra y el propósito.
- El nivel de agua de un pozo depende de la unidad hidrogeológica en la que está su intervalo filtrante. La instrucción "analizar el nivel piezométrico" no tiene sentido si no está asociado a una unidad hidrogeológica particular
- La porosidad puede estimarse por distintos métodos (perfilaje, laboratorio, bibliografía), no necesariamente son comparables.
- La conductividad de la salmuera se informa en mS/cm y la del agua dulce en µS/cm, en columnas separadas: promediarlas juntas da cualquier cosa.

## Conclusión

Gran parte de lo que hace que un sistema de IA brille o falle es el contexto. El ejemplo deja algo más interesante que una query bien escrita. El agente con contexto no solo responde mejor, sino que además da información relevante que no está explícita en la pregunta (en el ejemplo, que existen dos fuentes de datos). Esa nota viene de la persona responsable de generar el dato, que conoce las reglas de negocio, qué significa cada dato y de dónde sale. La IA la repitió porque alguien se la había contado antes.&#32;

Esto cambia la manera en la que tratamos la información: además de las políticas de siempre (calidad, seguridad, estructura), también necesitamos pensar en cómo hacemos que un agente pueda entender los datos, las reglas y los cuidados, para responder como nos sirve.

Si querés revisar el código, te dejo el link: [mstainoh/parquet-meta-poc-public](https://github.com/mstainoh/parquet-meta-poc-public)

¿Qué detalles de tu información son invisibles al modelo?
