**Español** · [English](en/LITHICA_CLOUD_SYNC.md)

<p><img src="../assets/logos/cloud-sync-color.png" width="88" height="88" alt="Logo de Lithica Cloud Sync"></p>

# Lithica Cloud Sync

<img src="../assets/showcase/cloud-sync-card.es.webp" width="100%" alt="Lithica Cloud Sync: tus datos de campo en QGIS">

**Del respaldo de campo a QGIS.** Encuentra y abre en QGIS las copias de proyectos que Explorer y Mapper han guardado en tu Google Drive.

## Qué puedes hacer

- Selección de cuenta Google mediante autorización OAuth de escritorio.
- Inventario agrupado de respaldos y búsqueda local después de actualizar la lista.
- Descarga y validación del proyecto seleccionado.
- Carga de capas y tablas GeoPackage para consulta en QGIS.
- Copias locales que abren sin conexión y aviso de versiones nuevas en Drive.
- Fotos, videos y audios ordenados por estación, junto a los datos tomados en el punto.
- Interfaz en español o inglés; en Windows la sesión de Google se conserva.

## Primeros pasos

1. Descarga el ZIP publicado e instálalo en QGIS: Complementos, Administrar e instalar complementos, Instalar a partir de ZIP.
2. Abre el panel, pulsa Conectar y autoriza tu cuenta de Google Drive.
3. Pulsa Actualizar lista y elige un proyecto.
4. Pulsa Descargar y abrir; las capas quedan agrupadas por aplicación.
5. Sin conexión, cambia el origen a En esta computadora.

## Uso y disponibilidad

Requiere QGIS 3.34 o posterior. El acceso a Drive es de solo lectura: los cambios realizados en QGIS no regresan automáticamente a Explorer o Mapper. Conserva respaldos independientes de tus campañas.

**Estado:** Plugin QGIS · v2.1.0.

[Repositorio público y licencia](https://github.com/jordan-zav/Lithica-Cloud-Sync).

[Descargar ZIP 2.1.0](https://github.com/jordan-zav/Lithica-Cloud-Sync/releases/download/v2.1.0/Lithica.Cloud.Sync-2.1.0.zip). El permiso OAuth del plugin es de solo lectura, drive.readonly.

[Más información en GisGeo Dev](https://gisgeo.dev/es/portfolio/lithica-cloud-sync/).

<a href="https://github.com/jordan-zav/Lithica-Cloud-Sync/releases/download/v2.1.0/Lithica.Cloud.Sync-2.1.0.zip"><img src="../assets/badges/qgis-es.svg" width="260" alt="Download Cloud Sync"></a>

[Descargas y acceso](../RELEASES.md) · [Todas las herramientas](../README.es.md).
