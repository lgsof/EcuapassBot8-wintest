📄 [English version](README.en.md)

# 🧾 EcuapassBot v8 – Automatización inteligente de documentos para ECUAPASS

**EcuapassBot** es una aplicación desarrollada por la empresa **FronterIA Software** y diseñada para **automatizar la creación y transmisión de documentos aduaneros** exigidos por el sistema **ECUAPASS** del Ecuador, especialmente en el contexto del **transporte terrestre internacional de carga**.

Está orientada a **empresas transportistas**, **agentes de aduana** y **operadores logísticos**, y permite generar y transmitir automáticamente documentos como:

- 📝 **Cartas de porte**
- 📦 **Manifiestos de carga**
- 📄 **Declaraciones de Tránsito**

Gracias a su capacidad de extracción de datos desde los documentos PDF o desde el portal web donde se elaboran, EcuapassBot **minimiza errores de digitación**, **reduce tiempos de operación** y **mejora la eficiencia del proceso logístico y aduanero**.

---

## ⚙️ Características técnicas

EcuapassBot es una solución híbrida y modular compuesta por:

- ✅ **Frontend en Java (Swing)**: interfaz de usuario moderna y ligera, compatible con Windows.
- ✅ **Backend en Python**: empaquetado como ejecutable independiente con PyInstaller.
- ✅ **Extracción inteligente de datos**: 
  - Desde PDFs (mediante OCR y parsing estructurado)
  - Desde sitios web generadores de documentos (ej. Codebini o Sitios web de las empresas)
- ✅ **Robot de software avanzado**: 
  - Simula interacciones con el sistema ECUAPASS
  - Transmite documentos sin intervención manual
- ✅ **Actualización automática**: descarga y aplica parches desde GitHub sin sobrescribir archivos personalizados.
- ✅ **IA embebida (en desarrollo)**: autocompletado de campos basado en el historial de documentos.

---

## 🛠️ Tecnologías utilizadas

- `Java 21+` (Swing)
- `Python 3.12+` + `PyInstaller`
- `pdfminer`, `pytesseract` (OCR y parsing de texto)
- `xdelta3` (parcheo binario)
- `Git` (para actualizaciones)
- [Ollama](https://ollama.com) (para IA local, en desarrollo)

---

## 💼 Licenciamiento

EcuapassBot se licencia por país y empresa. Cada licencia incluye instalación en hasta **tres dispositivos**.

🔗 Más información comercial:  
👉 [**Sitio Empresa Fronteria:** https://www.fronteria.co/](https://www.fronteria.co/)

👉 [**Sitio Producto EcuapassBot:** https://www.fronteria.co/productos/ecuapassbot/](https://www.fronteria.co/productos/ecuapassbot/)

👉 [**Sitio Producto EcuapassDocs:** https://www.fronteria.co/productos/ecuapassdocs/](https://www.fronteria.co/productos/ecuapassdocs/)

---

## LOG
2026/Dic/12 v8.3.20: Testing update exe in SLGST avirus

2026/Dic/12 v8.3.19: Precintos using copy-paste. Improved geSubjectInfo (nombre with suffixes)

2026/Dic/06 v8.3.18: Checking BSOTO errors: Improves Client Name in CPI (S.A.)

2026/Dic/02 v8.3.17: Added SLGISTCA-PRVSCNO check and message.

2026/Dic/02 v8.3.16: Marcas+Embalaje for CPI (same as MCI).

2026/Dic/02 v8.3.15: Second SLGSTCA update: larger PDF header. Convert values button (java).

2026/Dic/01 v8.3.14: First update for SLGSTCA (Info clases)

2026/Nov/30 v8.3.13: Improved TSP MCI emblj+mrca

Nov/26/2026 v8.3.12: Added AGCMX+TST support + rwrt sttngs

Nov/26/2026 v8.3.11: Added AGCMX+TST support

Nov/20/2026 v8.3.10: Updated names for BTRSTO Info clases.
Nov/20/2026 v8.3.9: Moved ecupdf to API dir (repo EcuapassBot-api)

Nov/20/2026 v8.3.8: Added CDBNI LETTER

Nov/12/2026 v8.3.61: Improving picker tool

Nov/12/2026 v8.3.6: Fixed getTipoProc. Improved getInitialEcudocs. Improved getCiudadPais.

Nov/12/2026 v8.3.5: Reverting base class for TSP info (CPI info)

Nov/12/2026 v8.3.3: Tmp branch. getPaisFromDocumento for CDBN. ECUDOCS is a own document type (Coords, info)

Nov/05/2026 v8.3.0: Testing new CDBN format

Oct/30/2026 v8.2.1: Added Input in File Chooser

Oct/30/2026 v8.2.0: Added quota for empresa and installation (GRATIS plan, TCMI case). BD, backend, frontend.

Oct/15 v8.1.5: TCMI Fixes 02: CHASIS Extraction
Oct/15 v8.1.4: TCMI Fixes: PO Enabled

Sep/29 v8.1.3: New Installer v8.1.3 (TCMI support)

Sep/28 v8.1.2: Added TCMI support using API

Sep/26 v8.1.1: Starting to add TCMI

Sep/26 v8.1.0: Added API processing (gui, back).

Sep/25 v8.0.9: Added Ecudocs connection. Restore bsc prms chk

Jul/10 v8.0.6: Improved Empresa Search Docs access by Web (Cdbni) 
Jul/10 v8.0.5: Improved Docs access by Web (Cdbni) 

Jul/08 v8.0.4: Fixed Web doc load.
Jul/04 v8.0.3: Fixing win behind
Jul/03 v8.0.2: Fixed "Actualizar" button.
Feb/23 v8.0.1: Prefix 8 for dir and icon.
Feb/22 v8.0.0: Uploaded to releases. Added to web page. Tested Simple Installer. Using cloud DB. 

