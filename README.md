<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_English-current-1F6FEB?style=for-the-badge" alt="English (current)"/>
  <a href="README.pt-BR.md"><img src="https://img.shields.io/badge/Português-clique_para_ler_→-2EA043?style=for-the-badge" alt="Ler em português"/></a>
</p>

<div align="center">

<img width="100%" src="docs/img/cp_en_hero.svg" alt="Pallet Calculator"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Blanks+per+stack+in+real+time%3BHeights%2C+strapping+and+plastic%3BPallet+weight+in+kg%3BNo+spreadsheet+formulas+to+erase" alt=""/>
</p>


![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-68_tests-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-style-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)
![PyInstaller](https://img.shields.io/badge/PyInstaller-.exe-FFD43B?style=for-the-badge&logo=windows&logoColor=black)
![Claude Code](https://img.shields.io/badge/Claude_Code-AI-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Status](https://img.shields.io/badge/status-in_use_v1.0.1-43A047?style=for-the-badge)

**Desktop calculator for engineering to define the pallet of steel sheets and trapezoids:**
**blanks per stack, heights, strapping, plastic and wooden pallet weight — in real time, no spreadsheet.**

[🎯 Overview](#-overview) •
[📊 By the numbers](#-by-the-numbers) •
[📸 Screens](#-screens) •
[✨ Features](#-features) •
[🧮 How the calculations work](#-how-the-calculations-work) •
[🏗️ Architecture](#️-architecture) •
[🗂️ Data model](#️-data-model) •
[🛠️ How it was built](#️-how-it-was-built)

</div>

---

<img width="100%" src="docs/img/cp_en_sec_1.svg" alt=""/>

## 🎯 Overview

| ❌ Problem | 💡 Solution | ✅ Result |
|---|---|---|
| The calculations lived in a spreadsheet with input and result fields scattered around, mixed-up formulas and test cells | A program with one screen per type of calculation, showing only the fields that matter | Users type the measurements and see the results in real time, with no risk of erasing a formula |
| Reference values (densities, wood height, strapping allowance) hidden inside the formulas | Fixed values always visible on screen and editable in a dedicated menu | Everyone knows which values the calculation was made with |
| The spreadsheet gave "163.2 blanks per stack" and had two versions of the same strapping calculation | Rules gathered cell by cell with the user area; blanks rounded up | A single result that can actually be assembled in practice |
| A typing mistake (a letter instead of a zero) went unnoticed | Red warnings saying which field is wrong | No result is shown with wrong data |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
mindmap
  root((Cálculo de Paletes))
    Sheet
      Blanks per stack
      Stack height and total
      Transverse and longitudinal strapping
      Plastic
    Trapezoid
      Same outputs as the sheet
      Trapezoid area
    Pallet weight
      Up to 4 wood measurements
      Weight in kg
    Menu ☰ EDITAR
      Densities
      Wood measurements and notch
      Strapping allowance
      Applies to everyone
    Safety
      Red warnings
      Stable screen
      Invalid values rejected
```

### 🎯 Goals
- Replace the spreadsheet with a simple screen, with no formula to erase by accident.
- Show **only** what engineering uses: the inputs and the results that matter.
- Keep the reference values in view and easy to change, applying to everyone.
- Never show a result with wrong data.

---

<img width="100%" src="docs/img/cp_en_sec_2.svg" alt=""/>

## 📊 By the numbers

<table>
<tr><td width="25%"><img src="docs/img/cp_en_card_1.svg" alt="68 automated tests"/></td><td width="25%"><img src="docs/img/cp_en_card_2.svg" alt="~1,500 lines of code"/></td><td width="25%"><img src="docs/img/cp_en_card_3.svg" alt="6 pull requests"/></td><td width="25%"><img src="docs/img/cp_en_card_4.svg" alt="6 phases"/></td></tr>
<tr><td width="25%"><img src="docs/img/cp_en_card_5.svg" alt="1.0.1 version in use"/></td><td width="25%"><img src="docs/img/cp_en_card_6.svg" alt="4 recorded decisions"/></td><td width="25%"><img src="docs/img/cp_en_card_7.svg" alt="&lt;1 ms recalculation"/></td><td width="25%"><img src="docs/img/cp_en_card_8.svg" alt="~70 ms window built"/></td></tr>
</table>

<details>
<summary><b>📋 See all numbers with explanations</b></summary>

| | |
|---|---|
| 🧪 **Automated tests** | 68 on GitHub (formulas, window, EDITAR, configuration and launcher) + 3 local ones checking against the original spreadsheet |
| 📝 **Lines of code** | ~1,500 in the program and ~600 in the tests |
| 🔀 **Pull Requests** | 6, one per phase + one fix |
| 🗺️ **Phases** | 6 (0 to 5) |
| 🏷️ **Versions** | 0.1.0 → 0.2.0 → 0.3.0 → 1.0.0 (in use) → 1.0.1 |
| 📐 **Recorded decisions (ADRs)** | 4 |
| ⚡ **Recalculation on every keystroke** | under 1 ms (0.77 ms measured) |
| 🪟 **Window built** | ~70 ms |

</details>

---

<img width="100%" src="docs/img/cp_en_sec_3.svg" alt=""/>

## 📸 Screens

> [!NOTE]
> All photos use **fictitious numbers**, and the program appears without the company logo.



<p align="center">
  <img width="100%" src="docs/img/cp_en_tela_1.svg" alt="CHAPA tab with the calculated results"/><br/>
  <img width="100%" src="docs/telas/01_chapa.png" alt="CHAPA tab with the calculated results"/><br/>
  <sub><i>Tab CHAPA (sheet): measurements typed in, results with a green border and the fixed values used in the calculations.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cp_en_tela_2.svg" alt="TRAPÉZIO tab with a warning"/><br/>
  <img width="100%" src="docs/telas/02_trapezio_aviso.png" alt="TRAPÉZIO tab with a warning"/><br/>
  <sub><i>Letter "O" instead of zero: red warning naming the field</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cp_en_tela_3.svg" alt="PESO DO PALETE tab"/><br/>
  <img width="100%" src="docs/telas/03_peso_palete.png" alt="PESO DO PALETE tab"/><br/>
  <sub><i>Pallet weight: only the filled-in rows enter the calculation</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cp_en_tela_4.svg" alt="EDITAR with an invalid value"/><br/>
  <img width="100%" src="docs/telas/05_editar.png" alt="EDITAR with an invalid value"/><br/>
  <sub><i>EDITAR: an invalid value is rejected and nothing is saved</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cp_en_tela_5.svg" alt="Huge number"/><br/>
  <img width="100%" src="docs/telas/06_numero_enorme.png" alt="Huge number"/><br/>
  <sub><i>Huge number: the layout stays stable, "grande demais" (too large) appears</i></sub>
</p>




---

<img width="100%" src="docs/img/cp_en_sec_4.svg" alt=""/>

## ✨ Features

- 🟦 **Sheet (Chapa)** — from the thickness, width, length, quantity to produce, number of stacks and
  pallet measurements, calculates blanks per stack (rounded up), heights, strapping and plastic.
- 🔷 **Trapezoid (Trapézio)** — the same calculation for trapezoidal blanks (shorter base, longer base and height).
- 🪵 **Pallet weight (Peso do palete)** — up to 4 wood measurements with their quantities and the total pallet weight.
- ⚙️ **Editable fixed values** — steel and wood density, wood height and section, notch and
  strapping allowance, always visible and changeable through the menu ☰ → EDITAR (Save / Cancel), applying
  to everyone who uses the program.
- ⌨️ **Real-time calculations** — no calculate button: results are redone on every keystroke; Enter jumps
  to the next field.
- 🚨 **Clear warnings** — typing errors, zeroed values or a shorter base larger than the longer base appear
  in red, naming the field; the results stay at "—" until everything is right.
- 🧱 **Stable screen** — fields with at most 12 characters and results with fixed width; a huge
  number becomes "grande demais" (too large) in yellow, with the full value in the mouse tooltip.

<details>
<summary><b>🎨 Colors with meaning</b></summary>

| Color | Means |
|---|---|
| 🟢 Green | Calculated result (box border) |
| 🔴 Red | Error: the warning says which field to fix |
| 🟡 Yellow | Warning: number too large for the box |
| ⚪ Gray italic | Hint (e.g. "Fill in all fields to see the result") |

**Light** theme in this program (the other programs in the series use the dark theme); the meaning of the
colors is the same in all of them.
</details>

---

<img width="100%" src="docs/img/cp_en_sec_5.svg" alt=""/>

## 🧮 How the calculations work

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    A[Thickness × blank area × steel density] --> P[Blank weight]
    P --> B["Blanks per stack = kg ÷ weight ÷ stacks<br/>(rounded up)"]
    B --> H[Stack height = blanks × thickness]
    M["Pallet height = wood height × stacked woods"] --> T
    H --> T[Total height = stack + pallet]
    T --> FT["Transverse strapping = (total height + pallet width) × 2 + allowance"]
    H --> FL["Longitudinal strapping = (stack height + pallet length) × 2 + allowance"]
    H --> PL["Plastic: width = pallet width + stack height<br/>length = pallet length × 2 + stack height × 2"]
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class A cor0
    class P cor1
    class B cor2
    class H cor3
    class M cor4
    class T cor5
    class FT cor6
    class FL cor7
    class PL cor0
```

- **Blank area:** sheet = width × length; trapezoid = (shorter base + longer base) ÷ 2 × height.
- **Pallet weight:** sum of (wood section − notch) × measurement × quantity × wood density.
- The formulas follow the cells that engineering already used in the spreadsheet; the only deliberate change is
  **rounding blanks up** (there is no such thing as half a blank), and the stack height uses that
  rounded number.

---

<img width="100%" src="docs/img/cp_en_sec_6.svg" alt=""/>

## 🏗️ Architecture

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    I[🖥️ Interface<br/>PySide6] --> R[🧮 Rules<br/>pure formulas]
    I --> C[⚙️ Configuration<br/>fixed values]
    R --> C
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class I cor0
    class R cor1
    class C cor2
```

The formulas know nothing about the screen: they are pure functions, tested on their own with pytest. The window only reads the
fields, calls the rules and shows the results. The configuration is the only part that writes a file.

### 🌐 Network distribution

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    subgraph Rede["📁 Shared network folder"]
        L["Cálculo de Paletes.exe<br/>(launcher)"]
        PG["programa/ (hidden)"]
        D["dados/ (hidden)<br/>fixed values"]
    end
    subgraph PC["💻 Each computer"]
        CP["Copy of the program<br/>(once per version)"]
    end
    L -- "copies on first run" --> CP
    PG -.-> CP
    CP -- "reads and writes the fixed values" --> D
    classDef cor0 fill:#1f6feb,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor1 fill:#8957e5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor2 fill:#2ea043,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor3 fill:#db2777,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor4 fill:#0ea5a5,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor5 fill:#f59e0b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor6 fill:#ef4444,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    classDef cor7 fill:#64748b,stroke:#ffffff,stroke-width:1.5px,color:#ffffff
    class L cor0
    class PG cor1
    class D cor2
    class CP cor3
```

No server: the launcher copies the program to the PC once per version and opens the copy in 1–2 s; the
fixed values live only on the network, the same for everyone. Updating = replacing the `programa` folder.

| Technology | Use in the project |
|---|---|
| 🐍 Python 3.12+ | Language of the program and of the calculation rules |
| 🖼️ PySide6 (Qt) | Desktop interface in a light theme, always maximized, with calculations redone on every keystroke |
| 🧪 pytest | Automated tests of the formulas and the window (offscreen mode) |
| 🧹 Ruff | Style and common-error checking |
| 📦 PyInstaller | Packaging into an `.exe` with a launcher for the network folder |
| 🗃️ JSON | Edited fixed values, written safely to the network |
| 🤖 Claude Code | AI-assisted development, step by step |

---

<img width="100%" src="docs/img/cp_en_sec_7.svg" alt=""/>

## 🗂️ Data model

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
classDiagram
    class ValoresFixos {
        densidade_aco = 7.85 g/cm³
        densidade_madeira = 0.6 g/cm³
        altura_madeira = 65 mm
        quantidade_madeiras = 2
        folga_fita = 100 mm
        secao_madeira = 65 × 65 mm
        cava = 10 × 30 mm
        altura_palete()
        area_util_madeira()
    }
    class ResultadoPalete {
        peso_blank
        blanks_por_pilha
        altura_pilha
        altura_total
        fita_transversal
        fita_longitudinal
        largura_plastico
        comprimento_plastico
    }
    class PecaMadeira {
        medida
        quantidade
    }
    class Configuracao {
        carregar_fixos()
        salvar_fixos()
    }
    Configuracao --> ValoresFixos : writes to configuracao.json
    ValoresFixos --> ResultadoPalete : used in the calculations
    ValoresFixos --> PecaMadeira : pallet weight
```

There is no database: the program works only as a calculator. The only data written are the fixed values, in a
`configuracao.json` file in the network data folder.

---

<img width="100%" src="docs/img/cp_en_sec_8.svg" alt=""/>

## 🛠️ How it was built

- One phase at a time, each on a branch with a Pull Request and small commits in Portuguese.
- Business rules gathered with the user area from the original spreadsheet, checked cell by cell.
- Automated tests of the formulas before any screen; the weights checked against the numbers in the
  spreadsheet (local-only tests), while the published tests use fictitious numbers.
- Every visual change shown first in a preview photo, without altering the program.
- Architecture decisions recorded in ADRs (`docs/decisoes/`).

### 🗺️ Roadmap

- [x] **Phase 0** — Gathering the rules and project structure
- [x] **Phase 1** — Calculation rules (sheet, trapezoid, pallet weight) with tests
- [x] **Phase 2** — Window with the three tabs: real-time calculations, red warnings and a stable screen with huge numbers
- [x] **Phase 3** — Menu ☰ → EDITAR: editable fixed values, saved for everyone and with calculations redone in real time
- [x] **Phase 4** — Program packaged with a launcher (fast local copy) and in use on the network (version 1.0.0)
- [x] **Phase 5** — Portfolio: screen photos (fictitious data) and complete README

<details>
<summary><b>📜 Phase history</b></summary>

| Phase | Version | What was included |
|---|---|---|
| 0 | — | Reading the spreadsheet, rules agreed with the user area, project structure and company data kept out of Git |
| 1 | 0.1.0 | Formulas for sheet, trapezoid and pallet weight, with fixed values in one place and errors in Portuguese |
| 2 | 0.2.0 | Window with three tabs, light theme, large font, warnings and protection against huge numbers |
| 3 | 0.3.0 | Menu ☰ and EDITAR with Save/Cancel, writing the fixed values to the network (the password was tested and removed) |
| 4 | 1.0.0 | Launcher and `.exe`; first version in use at the company |
| 5 | 1.0.1 | Photos and portfolio README; fix for "grande demais" (too large) when the calculation was redone with the tab hidden |

</details>

<details>
<summary><b>📄 Before: the spreadsheet</b></summary>

Before the program, the calculations lived in an Excel spreadsheet with several tabs:

- **Sheet and trapezoid** — input and result fields scattered across the same tab, with more than one
  version of the same calculation (e.g. two strapping formulas) and test cells.
- **Wooden pallet cost** — pieces, weight, linear meter and cost, repeated in several blocks.
- **Other standalone calculations** — coil, line productivity and a one-off analysis.

The program kept only what engineering uses to define the pallet (sheet, trapezoid and pallet
weight); the rest stays out until requested. The spreadsheet is not part of this repository.
</details>

### 📁 Repository structure

```
CalculoPaletes/
├── src/calculo_paletes/
│   ├── regras/            # pure formulas and fixed values (no Qt)
│   ├── armazenamento/     # configuracao.json with the fixed values
│   ├── interface/         # window, tabs, menu ☰, EDITAR and style
│   ├── lancador.py        # network .exe: copies the program to the PC
│   └── __main__.py
├── tests/                 # 68 tests (fictitious numbers)
├── docs/
│   ├── decisoes/          # ADRs 0001–0004
│   └── telas/             # README photos
├── CLAUDE.md              # project rules
└── pyproject.toml
```

Kept out of Git (they stay only on the PC): the original spreadsheet, the tests with real numbers, the logo and the scripts
that generate the `.exe`.

---

<img width="100%" src="docs/img/cp_en_sec_9.svg" alt=""/>

## 🧠 Skills

`Python` · `PySide6` · `Automated testing` · `Layered architecture` · `Requirements gathering` ·
`Git/GitHub with PRs` · `Packaging and distribution` · `AI-assisted development`

---

<div align="center">

**From a messy spreadsheet to a clear, tested and easy-to-maintain calculator.**

</div>

<p align="center">
  <img width="100%" src="docs/img/cp_rodape.svg" alt=""/>
</p>
