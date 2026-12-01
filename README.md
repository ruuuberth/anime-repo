# Extensiones de Aniyomi de Ruuberth

Repositorio de extensiones publicado para **Aniyomi / Anikku / Animiru**.

- Código fuente: https://github.com/ruuuberth/anime-extensions
- Añade este repositorio en la aplicación con:
  `https://raw.githubusercontent.com/ruuuberth/anime-repo/repo/index.min.json`

| Archivo | Finalidad |
|---|---|
| `repo.json` | Metadatos del repositorio y huella de la clave de firma (`index_v2` apunta al índice protobuf) |
| `index.min.json` | Índice JSON heredado (una entrada por extensión) |
| `index.json` | Índice protobuf en formato JSON |
| `index.pb` | Índice protobuf (comprimido con gzip) |
| `apk/` | APK de las extensiones |
| `icon/` | Iconos de las extensiones |

La rama `repo` se actualiza mediante el trabajo `publish` del flujo de trabajo de
[anime-extensions](https://github.com/ruuuberth/anime-extensions).
