# Avisos de terceros

DeclaroBolsa Free se distribuye con la licencia de uso gratuito de `LICENSE`. El binario incluye estos componentes de terceros, con sus propias licencias:

| Componente | Versión | Licencia | Fuente |
|---|---|---|---|
| pandas | 3.0.6 | BSD-3-Clause | https://github.com/pandas-dev/pandas |
| numpy | 2.5.x | BSD-3-Clause y licencias de terceros | https://github.com/numpy/numpy |
| PySide6-Essentials / shiboken6 | 6.12.0 | LGPL-3.0-only (o GPL-2.0/3.0) | https://download.qt.io/official_releases/QtForPython/ |
| Qt | 6.12.0 | LGPL-3.0-only (o GPL/comercial) | https://www.qt.io/ |
| PyInstaller | 6.22.3 | GPL-2.0-or-later con excepción de bootloader | https://pyinstaller.org/ |
| Python | 3.11 en CI | PSF-2.0 | https://www.python.org/ |

## Cumplimiento LGPL de Qt/PySide6

- El binario gráfico se distribuye como **onedir**, con las bibliotecas Qt/PySide6-Essentials como archivos compartidos separados y sin modificar.
- Se incluye el texto de la LGPL-3.0 en `LICENSES/LGPL-3.0.txt`.
- El código fuente de PySide6/Qt está disponible en los enlaces anteriores. Para sustituir las bibliotecas por una versión compatible, usa los archivos de `dist/DeclaroBolsaFreeGUI/` y conserva la misma estructura.
- Si prefieres un único ejecutable autocontenido, revisa la licencia comercial de Qt antes de distribuir un `onefile`.
- Este aviso no es asesoramiento legal; para uso comercial conviene revisar la LGPL con un profesional.

## Pendiente antes de vender

- Los textos de licencia de Qt 6.12.0 están incluidos en `LICENSES/Qt/`.
- La build usa PySide6-Essentials; no incluye QtPdf, QtVirtualKeyboard ni QtWebEngine.
- Revisar la LGPL con un profesional y conservar la oferta de código fuente/relinkado.
- Firmar y notarizar los binarios de Windows/macOS.

## Datos

Los tipos BCE son públicos. Los CSV de IBKR los aporta el usuario y no se suben a ningún servidor.
