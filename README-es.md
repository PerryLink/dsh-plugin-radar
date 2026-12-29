<!-- README:layout:v2 -->

# DSH Plugin Radar

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README-zh-TW.md">繁體中文</a> ·
  <a href="README-en.md">English</a> ·
  <a href="README-fr.md">Français</a> ·
  <a href="README-ru.md">Русский</a> ·
  <strong>Español</strong> ·
  <a href="README-pt.md">Português</a> ·
  <a href="README-de.md">Deutsch</a> ·
  <a href="README-ja.md">日本語</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/banner-radar.jpg" width="720" alt="DSH Plugin Radar: descubre, verifica y sigue el ecosistema de plugins">
</p>

**Descubre plugins de DSH, consulta registros de compatibilidad e integra los datos del ecosistema en tus herramientas.**

DSH Plugin Radar recopila de forma continua plugins candidatos, consolida los registros de compatibilidad y publica un catálogo navegable junto con datos legibles por máquina. Úsalo para encontrar plugins o para alimentar tu propio marketplace, herramienta o directorio comunitario.

**[Explorar plugins](https://adamplatin123.github.io/dsh-plugin-radar/)** · **[Integrar datos](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md)** · **[Registrar un plugin](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md)**

## Elige tu punto de entrada

| Qué quieres hacer | Por dónde empezar |
|---|---|
| Encontrar el plugin adecuado | [Sitio Radar](https://adamplatin123.github.io/dsh-plugin-radar/) con navegación, filtros, destacados y paquetes |
| Ver destacados y paquetes | [Catálogo de destacados y paquetes](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/catalog-highlights.md), curado manualmente |
| Leer los registros completos en GitHub | [Catálogo completo](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS-ALL.md) y [catálogo por categoría](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/catalog/all) |
| Integrar datos de compatibilidad | [API de datos y definiciones](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) |
| Enviar un plugin o corregir un registro | [Registro comunitario](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md) e [Issues](https://github.com/AdamPlatin123/dsh-plugin-radar/issues) |
| Entender o mantener Radar | [Motor público](https://github.com/AdamPlatin123/dsh-plugin-radar/tree/main/engine) y [guía de arquitectura](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) |

## Estado de los datos

<!-- AUTO:summary:START -->

Instantánea: `20261105T070000Z` · Fecha de instantánea: 2026-11-05 15:00:02 UTC+8. Este resumen se genera automáticamente a partir de los resultados agregados de las instantáneas fusionadas.

| Catálogo localizado y deduplicado por repositorio | Cantidad |
|---|---:|
| Total de registros | 13,663 |
| Compatibles | 8,636 |
| Incompatibles | 3,479 |
| Pendientes | 1,482 |
| Sin probar | 66 |

La suma de las cuatro categorías equivale al total del catálogo. Los contadores de monitoreo (repositorios desaparecidos o ubicaciones ambiguas) se registran aparte en el [endpoint de estado](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json). La evidencia detallada de pruebas por versión aún no se publica por completo.

<!-- AUTO:summary:END -->

## Cómo interpretar los registros de compatibilidad

El catálogo público combina múltiples rondas históricas; los estados son señales de filtrado y deben leerse junto con las instrucciones de instalación del plugin y su versión actual.

| Estado | Cómo interpretarlo |
|---|---|
| Compatible | Los registros consolidados muestran un resultado funcional en ejecución; revisa la evidencia correspondiente para versiones y condiciones concretas |
| Incompatible | Los registros consolidados muestran un fallo en ejecución; puede cambiar tras actualizaciones del autor o del entorno |
| Pendiente | Aún no hay un veredicto concluyente; puede deberse a problemas del entorno de pruebas o conflictos entre registros |
| Sin probar | Sin cobertura de pruebas en tiempo de ejecución |

El catálogo plano público todavía no incluye para cada registro el commit completo del plugin, la versión probada, la marca de tiempo ni los registros de ejecución. Los punteros globales de versión no sustituyen esa evidencia individual, y un veredicto histórico de «compatible» no garantiza que esté verificado en la última versión de DSH.

Lee primero las instrucciones de instalación, permisos y desinstalación del repositorio original, realiza una verificación mínima en un entorno de pruebas y conserva un plan de reversión. Un veredicto de ejecución no equivale a una auditoría completa de funcionalidad, rendimiento o seguridad.

## Cómo funciona

Radar combina registros de pruebas de producción, líneas base históricas y registros comunitarios en un único modelo de agregación, del cual genera catálogos, API JSON y el sitio web. Los destacados curados, los paquetes y los metadatos enriquecidos complementan la presentación; las entradas comunitarias sin pruebas entran como «sin probar».

```mermaid
flowchart TB
    subgraph Production["Pipeline de producción · Repo de organización"]
        direction LR
        Discover["Descubrir candidatos<br/>GitHub + npm"]
        Test["Instalación aislada y verificación<br/>Motor de pruebas cerrado"]
        Snapshot["Instantáneas por ronda"]
        Discover --> Test --> Snapshot
    end

        History["Instantáneas espejo<br/>Línea base histórica"]
        Register["Registro PR comunitario"]
        Identity["Mapeo y resolución<br/>Renombres · Auditoría de enlaces<br/>Actualización de estrellas"]
        Canonical["Motor de agregación público<br/>Normalización · Deduplicación<br/>Arbitraje de conflictos"]
        History --> Canonical
        Register -->|"Entradas sin cobertura → sin probar"| Canonical
        Identity --> Canonical

        Catalog["Catálogo Markdown<br/>Lista completa<br/>Por categoría"]
        Export["JSON público<br/>Estadísticas 4 grupos<br/>Conciliación detallada"]
        Curated["Enriquecimiento visual<br/>Destacados · Paquetes<br/>Metadatos"]
        Bake["Compilación del sitio<br/>Detalles completos<br/>Filtro compatible por defecto"]
        Export --> Bake
        Curated --> Bake

    Production -->|"Sincronizar: Org → Este repo"| History
    Production ~~~ Register
    Production ~~~ Identity
    Canonical --> Catalog
    Canonical --> Export
    Canonical -->|"Categorías y monitoreo"| Bake
    Catalog --> Readers["Usuarios<br/>Colaboradores"]
    Bake -->|"Sitio Pages"| Readers
    Catalog ~~~ Bake
    Bake ~~~ Consumers
    Export --> Consumers["Marketplaces<br/>Herramientas externas"]

    classDef source fill:#eff6ff,stroke:#7aa7e3,color:#163a65
    classDef private fill:#fff3ed,stroke:#da916e,color:#743d24
    classDef core fill:#e8f8f8,stroke:#29a4aa,color:#12535b,stroke-width:2px
    classDef output fill:#f0f4ff,stroke:#879cda,color:#24396d
    classDef audience fill:#f5f6f8,stroke:#a3adbc,color:#334155
    class Discover,Snapshot,History,Register,Identity,Curated source
    class Test private
    class Canonical core
    class Catalog,Export,Bake output
    class Readers,Consumers audience
```

Los motores de descubrimiento, agregación, renderizado y distribución son de código abierto. El motor de pruebas de ejecución en producción aún no es abierto, por lo que la reproducción completa depende de la infraestructura de producción.

División actual en dos repositorios: el [repositorio del pipeline de organización](https://github.com/Zhidao-Lab-OSS/awesome-dsh-plugins) produce las instantáneas, y [este repositorio](https://github.com/AdamPlatin123/dsh-plugin-radar) aloja el registro comunitario, el motor público, los espejos de datos y el sitio.

Más información: [Resumen y hoja de ruta](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/overview.md) · [Arquitectura](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/architecture.md) · [Contratos de datos](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/radar/data-contracts.md)

## Integración de datos del ecosistema

Los endpoints JSON estáticos públicos no requieren claves API; se recomienda caché del lado del consumidor y la disponibilidad depende del alojamiento en GitHub.

- [Estado de datos: puntero de instantánea y estadísticas](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/latest.json)
- [Detalle de plugins: repositorio, veredicto, estrellas y descripción](https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json)

Para integraciones continuas, recomendamos:

- **Caché centralizada**: actualiza en segundo plano a partir de cada 15 minutos con dispersión aleatoria; utiliza peticiones condicionales HTTP `ETag` cuando estén disponibles.
- **Reintentos acotados**: fija tiempos de espera y retroceso exponencial ante fallos transitorios, límites o errores del servidor (hasta 3 intentos); respeta la cabecera `Retry-After`.
- **Conservar datos válidos**: reemplaza la caché solo tras validar los nuevos datos; si falla la actualización, mantén los últimos datos válidos indicando la fecha y el estado.
- **Distribución a escala**: en integraciones de alto tráfico, sirve las peticiones desde tu propia caché o espejo.

El siguiente fragmento solo muestra una lectura puntual con tiempo de espera; una integración continua debe añadir las políticas de caché y respaldo anteriores.

```python
import json
from urllib.request import urlopen

url = "https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/data/plugins-all.json"
with urlopen(url, timeout=20) as response:
    records = json.load(response)["plugins"]
verdict_by_repo = {record["repo"].lower(): record["verdict"] for record in records}
```

Consulta primero el pequeño endpoint de estado para detectar cambios; valida el detalle de forma independiente sin asumir que el mismo ID de instantánea implique bytes idénticos. Si necesitas consistencia entre archivos, fija ambos al mismo SHA completo de commit Git y concilia las cifras por categoría. Los espejos pueden tener retraso, así que verifica la fecha de los datos al cambiar de origen.

Estas prácticas reducen peticiones repetidas y mitigan fallos breves, pero no protegen frente a todo tipo de ataques. Los datos del sitio Radar se empaquetan al compilar, por lo que una indisponibilidad temporal del JSON público no suele afectar a la navegación desplegada.

Consulta la [documentación completa de la API](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/api.md) para campos, caché, respaldo y atribución.

## Contribución y mantenimiento

- **Registrar un plugin**: añade el topic `dsh-plugin` a tu repositorio público o envía un PR al [registro comunitario](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/PLUGINS.md).
- **Corregir un veredicto**: abre un [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) con la URL del repositorio, versión del plugin, versión de DSH y registros reproducibles.
- **Mantener el motor**: consulta la [guía del motor](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/engine/README.md).
- **Mantener el catálogo o el sitio**: lee las [reglas de catalogación](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/CATALOGING.md), la [guía del sitio](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/site.md) y el [manual operativo](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/docs/RUNBOOK.md).

## Comunidad

[dshfind.com](https://dshfind.com) ofrece recursos de aprendizaje de DSH, marketplace de plugins y comunidad.

Autores, mantenedores y usuarios pueden unirse al grupo de WeChat «DSH-Plugins Community Group 3»:

<a href="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png"><img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/community-discussion-20261016.png" width="330" alt="Código QR de WeChat del grupo DSH-Plugins Community Group 3, actualizado el 2026-10-16, válido hasta el 2026-10-23"></a>

Actualizado el **2026-10-16**. La imagen indica validez hasta el **2026-10-23**; si expiró, contacta al administrador del grupo. Haz clic en la imagen para ver el tamaño completo.

## Licencia y agradecimientos

El código y los datos utilizan la [licencia MIT](https://github.com/AdamPlatin123/dsh-plugin-radar/blob/main/LICENSE). Al citar los datos, se recomienda mencionar DSH Plugin Radar y el identificador de instantánea correspondiente.

Este es un proyecto comunitario sin afiliación oficial con DeepSeek; los registros y recomendaciones no constituyen un respaldo oficial. Gracias a los autores de plugins, colaboradores y a la comunidad DSH.

Un agradecimiento especial a quienes participaron en la beta cerrada de DSH compartiendo comentarios, pruebas de plugins y reportes de errores.

<p align="center">
  <img src="https://raw.githubusercontent.com/AdamPlatin123/dsh-plugin-radar/main/assets/dsh-miji-heying.png" width="720" alt="Foto grupal de miembros de la beta cerrada de DSH (lista parcial)">
</p>

*Foto grupal de miembros de la beta cerrada de DSH · Incluye solo una parte de los participantes y no es una lista completa de colaboradores.*

Si deseas añadir una mención pública o corregir los agradecimientos, avísanos mediante un [Issue](https://github.com/AdamPlatin123/dsh-plugin-radar/issues/new) o PR.
