# Avisos de terceros

DeclaroBolsa Free se distribuye con la licencia de uso gratuito de `LICENSE`. Incluye estos componentes de terceros, cada uno con su propia licencia; sus textos están en la carpeta `LICENSES/`:

| Componente | Versión | Licencia | Fuente |
|---|---|---|---|
| pandas | 3.0.6 | BSD-3-Clause | https://github.com/pandas-dev/pandas |
| numpy | 2.6 | BSD-3-Clause y licencias de terceros incluidas en el paquete | https://github.com/numpy/numpy |
| python-dateutil | la que instala pandas | BSD-3-Clause | https://github.com/dateutil/dateutil |
| tzdata | la que instala pandas | Apache-2.0 | https://github.com/python/tzdata |
| certifi | 2026.11.20 | MPL-2.0 | https://github.com/certifi/python-certifi |
| PySide6-Essentials / shiboken6 (solo la versión con ventana) | 6.12.0 | LGPL-3.0-only (o GPL-2.0/3.0) | https://download.qt.io/official_releases/QtForPython/ |
| Qt (solo la versión con ventana) | 6.12.0 | LGPL-3.0-only (o GPL/comercial) | https://www.qt.io/ |
| PyInstaller | 6.22.3 | GPL-2.0-or-later con excepción de bootloader | https://pyinstaller.org/ |
| setuptools (lo incluye PyInstaller) | la del build | MIT | https://github.com/pypa/setuptools |
| Python | 3.12 | PSF-2.0 | https://www.python.org/ |

## Qt y PySide6 (LGPL-3.0)

- La versión con ventana se distribuye como una carpeta, no como un único ejecutable: las bibliotecas de Qt y PySide6 van como archivos separados y sin modificar.
- El texto de la LGPL-3.0 está en `LICENSES/LGPL-3.0.txt` y los 38 textos de licencia que distribuye Qt 6.12, en `LICENSES/Qt/`.
- El código fuente de Qt y PySide6 está en los enlaces de la tabla. Puedes sustituir esas bibliotecas por otra versión compatible dentro de la carpeta `DeclaroBolsaFreeGUI`, manteniendo su estructura.
- Se usa PySide6-Essentials: no incluye QtPdf, QtVirtualKeyboard ni QtWebEngine.

## Datos

Los tipos de cambio del BCE son públicos. Los CSV de Interactive Brokers los aportas tú y no se suben a ningún servidor.
