# BLOCKFORGE

Launcher de escritorio para Windows 10/11 con Electron.

- Inicio de sesión oficial Microsoft para Minecraft Java.
- Descarga e inicio de versiones Vanilla.
- Memoria configurable.
- Búsqueda de mods en Modrinth y descarga a la carpeta local.
- Interfaz en español, oscura y morada.

## Desarrollo
Requiere Node.js 20 o superior.

```bash
npm install
npm start
```

## Crear instalador
```bash
npm run build:win
```

GitHub Actions compila el instalador para Windows y lo publica como artefacto de la ejecución.

**Requisito:** cuenta Microsoft con licencia/acceso válido a Minecraft Java. No se omite la autenticación oficial. La versión inicial instala Vanilla; los mods se descargan a la carpeta mods, pero la instalación automática de cargadores Fabric/Forge/NeoForge queda pendiente.