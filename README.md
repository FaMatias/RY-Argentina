# RY-Argentina

## Historia del proyecto

Este sí es un proyecto mío, de enero-febrero de 2023. Era el back en Spring Boot de una idea para pedir remis por la web.

El problema: en la cuenta vieja solo quedó guardada la carpeta compilada `target/`, sin el código fuente. Lo que hay acá son los `.class`, el `.jar` y las plantillas, tal cual quedaron.

En diciembre de 2026 lo rescaté a mi cuenta actual como archivo histórico, para que no se pierda del todo. No se puede recompilar sin las fuentes, pero queda como registro de lo que estaba construyendo en esa época.

Una aclaración: entre los archivos compilados hay valores de configuración de desarrollo local de aquella época. Son de ejemplo, de mi máquina de entonces, y no deben reutilizarse en ningún lado.

## Revivida (diciembre de 2026)

Probé si se podía revivir y sí, desde lo que sobrevivió. En la carpeta [`revivida/`](revivida/) está la demo funcional: las pantallas de EmprenRed que quedaron en las plantillas (inicio, contactos, catálogo y registro con provincias argentinas) y el flujo productos → carrito → venta que tenía el back, funcionando sin servidor y sin guardar datos.

Lo que no se pudo: ejecutar el `.jar` original tal cual ni recompilar, porque no quedaron las fuentes y el back dependía de su base de datos y configuración de entonces. El compilado original queda intacto acá arriba, como archivo histórico.
