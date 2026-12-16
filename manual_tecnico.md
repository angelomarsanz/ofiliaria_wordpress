# Manual técnico

Este manual reúne información técnica de los cambios realizados en el plugin Ofiliaria y en el resto de la aplicación.

## Documentación del proyecto

- [Directrices de desarrollo](.github/copilot-instructions.md): instrucciones aplicables al trabajo en el proyecto.
- [Registro de desarrollo](log_desarrollo.md): historial cronológico de los trabajos realizados.
- [Inventario de archivos](inventario_archivos.md): archivos agregados o modificados, agrupados por componente y ruta.

El inventario distingue el plugin Ofiliaria, `backend_ofiliaria`, el resto de WordPress y los demás archivos del proyecto. Se actualiza al agregar o modificar archivos; no pretende enumerar todos los archivos existentes.

## Pruebas y despliegue

Este entorno se utiliza como repositorio, no para realizar pruebas. Los cambios se suben mediante [subir.sh](subir.sh) y se prueban en el servidor Vesta.

El script carga [lista_archivos.sh](lista_archivos.sh): `ARCHIVOS_WORDPRESS` contiene los archivos de WordPress y `ARCHIVOS_LARAVEL` los del backend. La lista se reemplaza en cada solicitud por los archivos agregados o modificados en ella; los archivos que no corresponden a ninguno de esos destinos se registran como comentarios y no se despliegan. Los arreglos vacíos indican que no hay archivos para subir en el destino correspondiente.

## Respaldo de la base de datos de WordPress

Antes de realizar tareas relacionadas con el plugin ubicado en `redetron/wp-content/plugins/ofiliaria`, se debe comprobar que exista en `documentacion/BDs/` un archivo `ofilya_pRtlinm-AAAAMMDD-HHMM.sql` cuya fecha y hora sean válidas, no estén en el futuro y tengan como máximo 24 horas de antigüedad. Si no existe un respaldo vigente, se debe detener la tarea y solicitar uno antes de continuar.

## URL del XML de Infocasas

Tras guardar el XML en S3, `InfocasasController::guardarXml` obtiene la URL mediante el disco `s3` de Laravel, la registra con el ID de usuario y el ambiente y la devuelve en `url`, conservando `ruta` como clave relativa. La URL depende de la configuración del disco, incluido `AWS_URL` cuando está configurado; no garantiza que el objeto sea accesible públicamente ni que contenga propiedades.

`Ofiliaria_Public::crear_xml_infocasas` transmite esa URL al navegador como `data.url_xml_s3`, y el módulo de integraciones la muestra en la consola junto al ID de usuario después de cada subida exitosa. Si Laravel no devuelve la URL, WordPress registra el problema y la consola muestra una advertencia. La respuesta sigue incluyendo el mensaje de éxito de la subida.

Para activar los cambios de JavaScript después del despliegue, compilar el módulo de integraciones en Vesta con `redetron/wp-content/plugins/ofiliaria/public/js_ofiliaria/compilar-integraciones.sh`; WordPress carga el archivo generado en `dist/js_ofiliaria-main-script.js`.