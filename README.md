# DeclaroBolsa Free — descargas

Binarios gratis de **DeclaroBolsa Free**: genera las tablas de la Renta (casillas 0327, 0328 y 0331) a partir del export de Interactive Brokers, con FIFO, tipos oficiales del BCE y la regla de los dos meses. Hasta 75 operaciones del ejercicio, acciones y ETF. Todo se procesa en tu ordenador.

**No es asesoramiento fiscal.** Calcula tablas para que las revises antes de presentar tu declaración.

<p align="center">
  <a href="https://github.com/agarnung/declarobolsa-community/releases/latest"><img src="https://img.shields.io/badge/Descargar-gratis-16A34A?style=for-the-badge&logo=github&logoColor=white" alt="Descargar gratis" height="32"></a>
  &nbsp;
  <a href="https://declarobolsa.agarnung.com/?ref=declarobolsa-community"><img src="https://img.shields.io/badge/Web-declarobolsa.agarnung.com-0EA5E9?style=for-the-badge&logoColor=white" alt="Web de DeclaroBolsa" height="32"></a>
  &nbsp;
  <a href="https://www.buymeacoffee.com/agarnung"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-agarnung-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy me a coffee" height="32"></a>
</p>

<p align="center"><img src="assets/screenshots/02_resultados.png" alt="DeclaroBolsa Free: tabla de acciones con las casillas 0327, 0328 y 0331 (datos inventados)" width="800"></p>

Este repositorio **solo contiene binarios, sumas de comprobación y textos legales**. No hay código fuente.

## Descarga

Web: [declarobolsa.agarnung.com](https://declarobolsa.agarnung.com/?ref=declarobolsa-community). Última versión: [Releases](https://github.com/agarnung/declarobolsa-community/releases/latest).

| Sistema | Ventana (recomendada) | Consola |
|---|---|---|
| Windows 10 u 11 de 64 bits | [`DeclaroBolsaFreeGUI-windows.zip`](https://github.com/agarnung/declarobolsa-community/releases/latest/download/DeclaroBolsaFreeGUI-windows.zip) | [`DeclaroBolsaFree-windows.zip`](https://github.com/agarnung/declarobolsa-community/releases/latest/download/DeclaroBolsaFree-windows.zip) |
| Linux x86-64 con glibc 2.39 o posterior (Ubuntu 24.04, Debian 13…) | [`DeclaroBolsaFreeGUI-linux.tar.gz`](https://github.com/agarnung/declarobolsa-community/releases/latest/download/DeclaroBolsaFreeGUI-linux.tar.gz) | [`DeclaroBolsaFree-linux.tar.gz`](https://github.com/agarnung/declarobolsa-community/releases/latest/download/DeclaroBolsaFree-linux.tar.gz) |
| macOS | Próximamente | Próximamente |

La app está en español.

## Comprobar la descarga

Cada release trae [`SHA256SUMS.txt`](https://github.com/agarnung/declarobolsa-community/releases/latest/download/SHA256SUMS.txt):

```bash
sha256sum -c --ignore-missing SHA256SUMS.txt          # Linux
```

```powershell
Get-FileHash .\DeclaroBolsaFreeGUI-windows.zip -Algorithm SHA256   # Windows: compara con SHA256SUMS.txt
```

## Instalar

- **Windows:** clic derecho en el zip → **Extraer todo** y abre `DeclaroBolsaFreeGUI.exe` dentro de la carpeta (no desde el zip). El binario no está firmado: si sale «Windows protegió su PC», **Más información → Ejecutar de todas formas**.
- **Linux:** `tar -xzf DeclaroBolsaFreeGUI-linux.tar.gz` y ejecuta `DeclaroBolsaFreeGUI/DeclaroBolsaFreeGUI`.

Cómo exportar la Flex Query de IBKR: [guía paso a paso](https://declarobolsa.agarnung.com/legal/guia-ibkr.html). Qué calcula y qué no: [«Cómo calculamos»](https://declarobolsa.agarnung.com/legal/como-calculamos.html).

## ¿Más de 75 operaciones, opciones, cortos o dividendos?

Eso es **DeclaroBolsa Pro**: [declarobolsa.agarnung.com](https://declarobolsa.agarnung.com/?ref=declarobolsa-community#precio).

## ¿Te resulta útil?

DeclaroBolsa Free es gratis. Si te ahorra tiempo, puedes invitarme a un café:

<a href="https://www.buymeacoffee.com/agarnung"><img src="https://img.shields.io/badge/Buy%20me%20a%20coffee-agarnung-FFDD00?style=for-the-badge&logo=buy-me-a-coffee&logoColor=black" alt="Buy me a coffee" height="28"></a>

## Legal

- Términos de uso: [`TERMS.md`](TERMS.md) · Privacidad: [`PRIVACY.md`](PRIVACY.md) · Licencia: [`LICENSE`](LICENSE) · Avisos de terceros: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) y [`LICENSES/`](LICENSES/).
- Titular: Alejandro Garnung Menéndez ([aviso legal](https://declarobolsa.agarnung.com/legal/aviso-legal.html)).
- Soporte: declarobolsa@agarnung.com.
- Proyecto independiente: no está afiliado a Interactive Brokers, la AEAT ni Renta Web.
