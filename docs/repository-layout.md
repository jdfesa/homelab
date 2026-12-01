# Repository Layout

**Status:** Workload ownership rules applied · **Updated:** 2026-12-01.

## Reference and Scope

**Un único servidor físico Proxmox y un único repositorio `homelab`, confirmado por el usuario.** Cada VM o LXC se documenta en un módulo autocontenido con README propio. No crear repositorios separados para los huéspedes de este mismo laboratorio. La raíz sólo indexa; aquí no se dispersan recetas de una VM entre documentos generales. Crear módulos de trabajo reales, no carpetas vacías por anticipado.

## Directory Roles

| Path | Role | Versioned |
| --- | --- | --- |
| `README.md` | Entrada pública y resumen del estado real, en inglés | Sí |
| `images/` | Arte revisado para el README raíz; las ilustraciones generadas no son evidencia de configuración | Sí |
| `docs/` | Inventario del host, políticas y convenciones realmente compartidas; README índice | Sí |
| `scripts/` | Inventario transversal y runner local de pruebas; README índice | Sí |
| `tests/` | Pruebas comunes de inventario/privacidad/estructura; README índice | Sí |
| `resources/` | Referencias compartidas, sin convertirlas en instrucciones; README índice | Revisar antes de publicar material de terceros |
| `ideas/` | Ideas por explorar, preguntas abiertas y referencias de inspiración; no es un módulo ni un plan de despliegue | Sí, sólo material revisado |
| `<workload>/` | VM/LXC con README, roadmap, guías, scripts y pruebas propios | Sí, sin runtime ni secretos |
| `<workload>/.local/` | Evidencia privada, valores del sitio y notas de esa VM/LXC | No |
| `.local/` | Inventarios privados del host y notas compartidas de acceso | No |
| `tmp/` | Archivos temporales de trabajo | No |
| `backups/`, `exports/`, `private/` | Reservados para material privado si se usa | No |

`tmp/` existe localmente y está completamente ignorado. Git no conserva carpetas vacías; no agregar un `.gitkeep` dentro para forzar su publicación. Scripts que lo necesiten deben crearlo si falta en un clon futuro.

## Writing Conventions

- `README.md` en inglés.
- Resto de documentos: cuerpo en español; títulos y encabezados en inglés.
- Nombres de archivos y directorios en inglés y `kebab-case`: minúsculas y palabras separadas por guiones, como `media-server/` y `hardware-inventory.md`.
- Conservar los nombres convencionales del repo, como `README.md`, `AGENTS.md`, `TODO.md`, `NOT-PLANNED.md`, `ROADMAP.md`, `RUNBOOK.md` y `LICENSE`, y los nombres o patrones exigidos por herramientas y formatos, como `.gitignore`, `compose.yaml`, `.env.example` y `test_*.py`.
- Los identificadores técnicos y nombres oficiales conservan su forma original.
- Usar Markdown como fuente; generar PDF/Word solo si se necesita, sin reemplazar el archivo editable.
- En cada documento cambiante, indicar fecha, alcance y estado: observed, proposed, pending o completed.
- No presentar una app candidata como installed ni inferir capacidades de una VM solo por su nombre.

## Workload Module Contract

### Purpose and Placement

Cada VM o LXC tiene una función concreta, un alcance explícito y un módulo propio. La ubicación de un servicio se decide por su responsabilidad, no por encontrar un huésped encendido o con recursos libres.

- **Agrupación coherente:** varios servicios pueden compartir huésped si forman parte de la misma función. Por ejemplo, adquisición, organización, subtítulos y reproducción pertenecen al módulo multimedia. Compartir Debian o Docker no basta para justificar una agrupación.
- **Límites funcionales:** un servicio transversal al homelab, como un portal global, no pertenece al módulo multimedia sólo porque enlace sus aplicaciones. Debe tener un huésped dedicado o integrarse en uno de infraestructura con servicios relacionados y propósito definido, no en un contenedor genérico de aplicaciones sin relación.
- **Alcance documentado:** antes de añadir un servicio, el README del módulo debe permitir entender su propósito, qué incluye y excluye, sus dependencias y sus límites de mantenimiento y recuperación. Un huésped multipropósito requiere una relación funcional explícita entre sus servicios.
- **Recursos sin mezclar responsabilidades:** elegir VM o LXC y dimensionar recursos según requisitos y aislamiento. El ahorro de RAM no justifica alojar servicios ajenos al propósito del huésped.
- **Unidad de modularidad:** el módulo raíz representa al huésped VM/LXC, no obliga a crear una VM por cada aplicación Docker. Los servicios relacionados mantienen sus configuraciones dentro del módulo que los ejecuta.
- **Estado real:** definir una propuesta no autoriza su despliegue ni crea un módulo instalado. Añadir una carpeta cuando haya trabajo concreto que mantener y distinguir siempre lo propuesto de lo comprobado.

### Module Structure

Cada VM/LXC tiene su propio directorio. `media-server/` aplica esta estructura; añadir subdirectorios sólo cuando contienen material útil:

```text
<workload>/
├── README.md             # Entrada, estado real, orden de lectura y comandos seguros
├── ROADMAP.md            # Objetivo, fases, pendientes y aceptación
├── docs/                 # Instalación, operaciones y decisiones específicas; README
├── scripts/              # Automatización específica revisada; README
├── tests/                # Pruebas específicas; README
├── images/               # Capturas propias revisadas, si aportan evidencia
├── compose/              # Sólo al incorporar servicios reales
├── .env.example          # Plantilla sin valores privados
├── .gitignore            # Guardas del runtime del módulo
└── .local/               # Datos del sitio y evidencia privada, ignorados
```

El módulo [DSM](../dsm/README.md) registra sólo lo observado y lo que falta; no inventa una instalación interna. El mapa principal incluye huéspedes comprobados: DSM, media-server y el LXC Homepage con aplicación nativa instalada, healthcheck interno verificado y render desde navegador LAN confirmado. La VM experimental permanece excluida.

El README de una VM debe permitir a otra persona entender qué está comprobado, qué falta, qué scripts son destructivos y desde dónde se ejecutan. Un cambio específico se documenta en ese módulo; el índice global sólo necesita actualización cuando cambian ownership, recursos o navegación. No duplicar versiones, cronologías y pasos operativos en varios índices.

### Diagram Levels

El Mermaid del README raíz es un mapa de despliegue: host físico, VM/LXC y grupos de servicios incorporados. Las flechas indican qué ejecuta cada capa, no tráfico entre aplicaciones. No incluir puertos, rutas de archivos, condiciones de limpieza ni conexiones API internas.

Cada módulo conserva los diagramas de su operación: entradas del usuario, servicios, almacenamiento y automatizaciones con su función y límites. Separar vistas de contenido y mantenimiento cuando ayude a leerlas; enlazar la receta canónica en lugar de repetirla. Distinguir flujo configurado de resultados realmente verificados. Los instaladores y ayudantes privados de una intervención no se dibujan como procesos periódicos.

En runtime, `.env`, volúmenes y bases de datos quedan fuera de Git. Compose irá en `<workload>/compose/<service>/`, con `compose.yaml`, `.env.example` y guía/README de ese servicio; nada de manifests vacíos o una segunda copia en un `docker/` global. Ver [Stack Guide](stack-guide.md).

### Media Server Module

El módulo [media-server](../media-server/README.md) contiene sus guías/decisiones en `docs/`, scripts y pruebas propios. `vm-config.json` es referencia, no export nativo ni provisionador. Su evidencia privada vive en `media-server/.local/`; la regla `.local/` de Git protege también futuros módulos. Las claves privadas de autenticación siguen fuera del repositorio.

## Validation

Desde el módulo: `python3 -m unittest discover -s tests -v`. Desde homelab: `sh scripts/run-tests.sh` ejecuta pruebas comunes y las suites de módulos con README. El runner no conecta a servidores ni realiza aprovisionamiento; prueba guardas y rutas de rechazo sin `--apply`, no acciones reales. Las pruebas comunes comprueban enlaces públicos, READMEs y ubicación de pruebas por módulo; ignoran evidencia privada/runtime.

## Growth Rules

Crear `proxmox/`, automatización o módulos adicionales cuando haya configuración revisada que mantener, no como decoración. No exportar `/etc/pve` completo para poblar el repo: puede incluir claves, tokens y otros secretos.

Evitar generar un repo grande de ejemplos nunca probados. Para cada carpeta nueva debe existir contenido útil y un motivo; documentar también qué todavía no sabemos.

## Publication Ownership

Las reglas comunes de `.gitignore` se heredan a cualquier nivel; añadir ignores de módulo sólo para runtime/formats específicos, no por cantidad de carpetas. Conservar plantillas y locks útiles. Ver [Public Repository Guide](publication-guide.md) y ejecutar el preflight local antes de publicar. La excepción pública qBit está documentada ahí; el resto de secretos/runtime siguen privados. El [LICENSE](../LICENSE) cubre contenido propio, no material de terceros.
