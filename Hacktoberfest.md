# Hacktoberfest

## Recursos útiles

* [Documentación API](https://www.cartociudad.es/recursos/Documentacion_tecnica/CARTOCIUDAD_ServiciosWeb.pdf). Servicios REST a partir de página 42.
* [Paquete R](https://github.com/rOpenSpain/caRtociudad/pull/5/files/f70df785eebf0009a4fa8e41314333ec5c4debe1). Lleva un tiempo sin actualizarse, puede que no tenga implementado algún cambio reciente de la API.

## Propuesta

### Organización

* Estilo código, linters, ... (¿black, flake8, ...?)
* Gestión dependencias (¿Pipfile, requirements.txt?)
* Creación estructura del proyecto, sabiendo que se va a paquetizar

### Features

Básicas:

* Geocoding de una dirección
* Reverse geocoding de una posición
* Extraer información de una posición (ref. catastral, sección censal). Servidor WMS! (es hardcore)
* Rutas entre dos puntos
* Áreas de influencia (opcional)

Avanzadas:

* Funciones básicas, pero "masivas" (pasar dataframe para hacer geocoding / extracción de info). ¿Paralelización, caché, gestión errores?
* ¿Plot en mapas?

### Otros

* Documentación (readthedocs?)
* Testing (en varias versiones de python, tox?)
* Paquetización del proyecto
* Añadir LICENSE, CONTRIBUTING, ...
* Publicación en PyPI
* Automatización de pipelines (p.e. correr tests al pushear, quizás autopublicar en PyPI al pushear en master, ...)
