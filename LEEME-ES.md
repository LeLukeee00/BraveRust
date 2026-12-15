# BraveRust en español

Se ha añadido el idioma español a la interfaz, conservando inglés y árabe. Las nuevas instalaciones usan español por defecto. Si ya tienes un perfil, abre brave://settings y cambia el idioma en Apariencia.

## Compilar en Windows
Instala Rust desde https://rustup.rs/ y las herramientas de compilación de Visual Studio con la carga de trabajo Desarrollo para el escritorio con C++, además del SDK de Windows. Necesitas también WebView2 Runtime.

Abre PowerShell en esta carpeta y ejecuta:

```powershell
cargo build --release
.\target\release\brave-rust.exe
```

Se ha comprobado la sintaxis JavaScript de las páginas internas. No se ha compilado ni probado el ejecutable en Windows. Algunos mensajes técnicos de dependencias y listas de filtros pueden permanecer en inglés.

## Revisión multilingüe
- El idioma seleccionado se aplica directamente a la barra de herramientas de todas las ventanas y se sincroniza con el estado del navegador.
- Las páginas internas abiertas se recargan al cambiar de idioma; las webs externas no se recargan.
- Se conserva el idioma guardado en el perfil y se valida la selección (es, en, ar).
- Se localiza el título de las ventanas privadas. Los diálogos nativos de Windows/WebView2 y las webs externas pueden usar su propio idioma.
- Compilación Windows: usar el workflow incluido. No se ha compilado ni probado la interfaz en Windows en este entorno.
