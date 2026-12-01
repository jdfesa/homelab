# Storage Directory Structure

**Status:** Research only · **Updated:** 2026-12-01.

El [diagrama de referencia](images/README.md#storage) propone separar originales irremplazables, contenido reemplazable y descargas temporales. Esa separación puede servir para decidir qué respaldar primero, qué se puede limpiar y a qué carpetas darle acceso a cada aplicación. Que un archivo sea reemplazable no significa que deba ser público ni estar accesible para todas las apps.

## Options to Compare

- **Organizar por tipo** (`documents`, `photos`, `videos`): facilita buscar por formato, pero dispersa archivos relacionados.
- **Organizar por tema** (`trips`, `projects`): reúne fotos, documentos y videos de un mismo asunto, pero dificulta recorrer todos los archivos de un tipo.
- **Mantener el árbol actual y clasificar las carpetas existentes**: permite definir responsables, permisos y prioridad de backup sin renombrar ni mover datos.

## Local Constraints

- [DSM](../dsm/README.md) aún tiene pendiente documentar sus carpetas compartidas, permisos y backups. Para evaluar opciones, partir del inventario existente y de una restauración de muestra verificada antes de cualquier cambio de almacenamiento.
- [Media Server](../media-server/RUNBOOK.md) ya separa `/data/downloads` de `/data/media` y conserva ambos en el mismo filesystem para usar hardlinks. Esta idea no propone cambiar ese contrato ni mezclar los discos de ambos huéspedes.
