# Directrices de Codificación para el Proyecto

## Estilo de Código General
- Los comentarios deben estar en español.
- Usar nombres de variables descriptivos en español

## Registro de desarrollo
- Antes de atender cada solicitud, revisar `log_desarrollo.md` para conocer los trabajos realizados anteriormente.
- Registrar en `log_desarrollo.md` todos los trabajos realizados, indicando la fecha y una descripción concisa de cada trabajo.

## Manual técnico
- Mantener actualizado `manual_tecnico.md` con los aspectos técnicos de los cambios realizados tanto en el plugin Ofiliaria como en el resto de la aplicación.
- Documentar la información necesaria para que otros desarrolladores o IA comprendan los cambios y su funcionamiento.

## Inventario de archivos
- Registrar en `inventario_archivos.md` los archivos que se agreguen o modifiquen, organizados por bloques de ruta.
- Mantener grupos separados para el plugin Ofiliaria, `backend_ofiliaria`, WordPress y los demás archivos del proyecto.

## Pruebas y despliegue
- Este entorno es solo un repositorio: no realizar pruebas aquí. Los cambios se suben y prueban en el servidor Vesta mediante `subir.sh`.
- Actualizar `lista_archivos.sh` en cada solicitud para que contenga únicamente los archivos agregados o modificados en esa solicitud, separados entre WordPress y backend.
- Incluir en los arreglos de despliegue solo los archivos que correspondan a WordPress o al backend. Registrar los demás archivos modificados como comentarios, sin incluirlos en esos arreglos.

## PHP Específico (Backend)
- Para la conexión a base de datos, usa la librería `PDO`. Nunca uses funciones antiguas como `mysql_*`.
- Para ejecutar comandos php, usar phpact en lugar de php

## Respaldo de la base de datos de Ofiliaria
- Antes de realizar cualquier tarea relacionada con el plugin `redetron/wp-content/plugins/ofiliaria`, verificar que en `documentacion/BDs/` exista al menos un respaldo de la base de datos de WordPress llamado `ofilya_pRtlinm-AAAAMMDD-HHMM.sql`.
- Comprobar la vigencia a partir de la fecha y hora del nombre del archivo: debe ser válida, no estar en el futuro y tener como máximo 24 horas de antigüedad.
- Si no existe un respaldo que cumpla estas condiciones, detener la tarea y solicitar al usuario que haga un respaldo antes de continuar.

## JavaScript Específico (Frontend)
- Utiliza la sintaxis moderna de ES6+ (`const`, `let`, funciones flecha).

## Estilos CSS
- En este proyecto
    En el tema de Wordpress se usa Bootstrap 3
    En el plugin Ofiliara que contiene un módulo desarrollado en React se usa Material UI
