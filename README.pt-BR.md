<p align="center">
  <b>🌐 Choose your language · Escolha o idioma</b><br/><br/>
  <img src="https://img.shields.io/badge/✓_Português-atual-1F6FEB?style=for-the-badge" alt="Português (atual)"/>
  <a href="README.md"><img src="https://img.shields.io/badge/English-read_in_English_→-2EA043?style=for-the-badge" alt="Read in English"/></a>
</p>

<div align="center">

<img width="100%" src="docs/img/cp_pt_hero.svg" alt="Cálculo de Paletes"/>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1200&color=58A6FF&center=true&vCenter=true&width=820&lines=Pe%C3%A7as+por+pilha+em+tempo+real%3BAlturas%2C+arqueamento+e+pl%C3%A1stico%3BPeso+do+palete+em+kg%3BSem+f%C3%B3rmula+de+planilha+para+apagar" alt=""/>
</p>


![Python](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-Qt-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-68_testes-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Ruff](https://img.shields.io/badge/Ruff-estilo-D7FF64?style=for-the-badge&logo=ruff&logoColor=black)
![PyInstaller](https://img.shields.io/badge/PyInstaller-.exe-FFD43B?style=for-the-badge&logo=windows&logoColor=black)
![Claude Code](https://img.shields.io/badge/Claude_Code-IA-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![Status](https://img.shields.io/badge/status-em_uso_v1.0.1-43A047?style=for-the-badge)

**Calculadora desktop para a engenharia definir o palete de chapas e trapézios de aço:**
**blanks por pilha, alturas, fita de arquear, plástico e peso do palete de madeira — em tempo real, sem planilha.**

[🎯 Visão Geral](#-visão-geral) •
[📊 Em números](#-em-números) •
[📸 Telas](#-telas) •
[✨ Funcionalidades](#-funcionalidades) •
[🧮 Como as contas funcionam](#-como-as-contas-funcionam) •
[🏗️ Arquitetura](#️-arquitetura) •
[🗂️ Modelo de dados](#️-modelo-de-dados) •
[🛠️ Como foi desenvolvido](#️-como-foi-desenvolvido)

</div>

---

<img width="100%" src="docs/img/cp_pt_sec_1.svg" alt=""/>

## 🎯 Visão Geral

| ❌ Problema | 💡 Solução | ✅ Resultado |
|---|---|---|
| Os cálculos ficavam numa planilha com campos de entrada e de resultado espalhados, fórmulas misturadas e células de teste | Um programa com uma tela por tipo de cálculo, só com os campos que importam | Quem usa digita as medidas e vê os resultados em tempo real, sem risco de apagar uma fórmula |
| Valores de referência (densidades, altura da madeira, folga da fita) escondidos dentro das fórmulas | Valores fixos sempre visíveis na tela e editáveis num menu próprio | Todo mundo sabe com quais valores a conta foi feita |
| A planilha dava "163,2 blanks por pilha" e tinha duas versões da mesma conta de fita | Regras levantadas célula por célula com a área usuária; blanks arredondados para cima | Um resultado só, que pode ser montado na prática |
| Erro de digitação (uma letra no lugar de um zero) passava despercebido | Avisos em vermelho dizendo qual campo está errado | Nenhum resultado aparece com dado errado |

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
mindmap
  root((Cálculo de Paletes))
    Chapa
      Blanks por pilha
      Altura da pilha e total
      Fita transversal e longitudinal
      Plástico
    Trapézio
      Mesmas saídas da chapa
      Área do trapézio
    Peso do palete
      Até 4 medidas de madeira
      Peso em kg
    Menu ☰ EDITAR
      Densidades
      Medidas da madeira e cava
      Folga da fita
      Vale para todos
    Segurança
      Avisos em vermelho
      Tela estável
      Valores inválidos recusados
```

### 🎯 Objetivos
- Substituir a planilha por uma tela simples, sem fórmula para apagar sem querer.
- Mostrar **só** o que a engenharia usa: as entradas e os resultados que importam.
- Deixar os valores de referência à vista e fáceis de mudar, valendo para todos.
- Nunca mostrar um resultado com dado errado.

---

<img width="100%" src="docs/img/cp_pt_sec_2.svg" alt=""/>

## 📊 Em números

<table>
<tr><td width="25%"><img src="docs/img/cp_pt_card_1.svg" alt="68 testes automáticos"/></td><td width="25%"><img src="docs/img/cp_pt_card_2.svg" alt="~1.500 linhas de código"/></td><td width="25%"><img src="docs/img/cp_pt_card_3.svg" alt="6 pull requests"/></td><td width="25%"><img src="docs/img/cp_pt_card_4.svg" alt="6 fases"/></td></tr>
<tr><td width="25%"><img src="docs/img/cp_pt_card_5.svg" alt="1.0.1 versão em uso"/></td><td width="25%"><img src="docs/img/cp_pt_card_6.svg" alt="4 decisões registradas"/></td><td width="25%"><img src="docs/img/cp_pt_card_7.svg" alt="&lt;1 ms recálculo"/></td><td width="25%"><img src="docs/img/cp_pt_card_8.svg" alt="~70 ms janela pronta"/></td></tr>
</table>

<details>
<summary><b>📋 Ver todos os números com explicação</b></summary>

| | |
|---|---|
| 🧪 **Testes automáticos** | 68 no GitHub (fórmulas, janela, EDITAR, configuração e lançador) + 3 locais conferindo com a planilha original |
| 📝 **Linhas de código** | ~1.500 no programa e ~600 nos testes |
| 🔀 **Pull Requests** | 6, um por fase + uma correção |
| 🗺️ **Fases** | 6 (0 a 5) |
| 🏷️ **Versões** | 0.1.0 → 0.2.0 → 0.3.0 → 1.0.0 (em uso) → 1.0.1 |
| 📐 **Decisões registradas (ADRs)** | 4 |
| ⚡ **Recálculo a cada tecla** | menos de 1 ms (0,77 ms medido) |
| 🪟 **Janela montada** | ~70 ms |

</details>

---

<img width="100%" src="docs/img/cp_pt_sec_3.svg" alt=""/>

## 📸 Telas

> [!NOTE]
> Todas as fotos usam **números fictícios**, e o programa aparece sem o logo da empresa.



<p align="center">
  <img width="100%" src="docs/img/cp_pt_tela_1.svg" alt="Aba CHAPA com os resultados calculados"/><br/>
  <img width="100%" src="docs/telas/01_chapa.png" alt="Aba CHAPA com os resultados calculados"/><br/>
  <sub><i>Aba CHAPA: medidas digitadas, resultados com borda verde e os valores fixos usados nas contas.</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cp_pt_tela_2.svg" alt="Aba TRAPÉZIO com aviso"/><br/>
  <img width="100%" src="docs/telas/02_trapezio_aviso.png" alt="Aba TRAPÉZIO com aviso"/><br/>
  <sub><i>Letra "O" no lugar do zero: aviso em vermelho dizendo o campo</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cp_pt_tela_3.svg" alt="Aba PESO DO PALETE"/><br/>
  <img width="100%" src="docs/telas/03_peso_palete.png" alt="Aba PESO DO PALETE"/><br/>
  <sub><i>Peso do palete: só as linhas preenchidas entram na conta</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cp_pt_tela_4.svg" alt="EDITAR com valor inválido"/><br/>
  <img width="100%" src="docs/telas/05_editar.png" alt="EDITAR com valor inválido"/><br/>
  <sub><i>EDITAR: valor inválido é recusado e nada é salvo</i></sub>
</p>

<p align="center">
  <img width="100%" src="docs/img/cp_pt_tela_5.svg" alt="Número enorme"/><br/>
  <img width="100%" src="docs/telas/06_numero_enorme.png" alt="Número enorme"/><br/>
  <sub><i>Número enorme: o layout permanece estável, aparece "grande demais"</i></sub>
</p>




---

<img width="100%" src="docs/img/cp_pt_sec_4.svg" alt=""/>

## ✨ Funcionalidades

- 🟦 **Chapa** — a partir da espessura, largura, comprimento, quantidade a produzir, número de pilhas e
  medidas do palete, calcula blanks por pilha (arredondado para cima), alturas, fitas e plástico.
- 🔷 **Trapézio** — o mesmo cálculo para blanks trapezoidais (base menor, base maior e altura).
- 🪵 **Peso do palete** — até 4 medidas de madeira com suas quantidades e o peso total do palete.
- ⚙️ **Valores fixos editáveis** — densidade do aço e da madeira, altura e seção da madeira, cava e
  folga da fita, sempre visíveis e alteráveis pelo menu ☰ → EDITAR (Salvar / Cancelar), valendo
  para todos que usam o programa.
- ⌨️ **Contas em tempo real** — sem botão de calcular: os resultados se refazem a cada tecla; Enter pula
  para o próximo campo.
- 🚨 **Avisos claros** — erro de digitação, valor zerado ou base menor maior que a base maior aparecem
  em vermelho, dizendo o campo; os resultados ficam em "—" até tudo estar certo.
- 🧱 **Tela estável** — campos com no máximo 12 caracteres e resultados com largura fixa; um
  número enorme vira "grande demais" em amarelo, com o valor inteiro na dica do mouse.

<details>
<summary><b>🎨 Cores com significado</b></summary>

| Cor | Significa |
|---|---|
| 🟢 Verde | Resultado calculado (borda da caixa) |
| 🔴 Vermelho | Erro: o aviso diz qual campo corrigir |
| 🟡 Amarelo | Aviso: número grande demais para a caixa |
| ⚪ Cinza itálico | Dica (ex.: "Preencha todos os campos para ver o resultado") |

Tema **claro** neste programa (os outros programas da série usam o tema escuro); o significado das
cores é o mesmo em todos.
</details>

---

<img width="100%" src="docs/img/cp_pt_sec_5.svg" alt=""/>

## 🧮 Como as contas funcionam

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart TD
    A[Espessura × área do blank × densidade do aço] --> P[Peso do blank]
    P --> B["Blanks por pilha = kg ÷ peso ÷ pilhas<br/>(arredondado para cima)"]
    B --> H[Altura da pilha = blanks × espessura]
    M["Altura do palete = altura da madeira × madeiras empilhadas"] --> T
    H --> T[Altura total = pilha + palete]
    T --> FT["Fita transversal = (altura total + largura do palete) × 2 + folga"]
    H --> FL["Fita longitudinal = (altura da pilha + comprimento do palete) × 2 + folga"]
    H --> PL["Plástico: largura = largura do palete + altura da pilha<br/>comprimento = comprimento do palete × 2 + altura da pilha × 2"]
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

- **Área do blank:** chapa = largura × comprimento; trapézio = (base menor + base maior) ÷ 2 × altura.
- **Peso do palete:** soma de (seção da madeira − cava) × medida × quantidade × densidade da madeira.
- As fórmulas seguem as células que a engenharia já usava na planilha; a única mudança de propósito é
  o **arredondamento dos blanks para cima** (não existe meio blank), e a altura da pilha usa esse
  número arredondado.

---

<img width="100%" src="docs/img/cp_pt_sec_6.svg" alt=""/>

## 🏗️ Arquitetura

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    I[🖥️ Interface<br/>PySide6] --> R[🧮 Regras<br/>fórmulas puras]
    I --> C[⚙️ Configuração<br/>valores fixos]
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

As fórmulas não conhecem a tela: são funções puras, testadas sozinhas com pytest. A janela só lê os
campos, chama as regras e mostra os resultados. A configuração é a única parte que grava arquivo.

### 🌐 Distribuição na rede

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
flowchart LR
    subgraph Rede["📁 Pasta comum da rede"]
        L["Cálculo de Paletes.exe<br/>(lançador)"]
        PG["programa/ (oculta)"]
        D["dados/ (oculta)<br/>valores fixos"]
    end
    subgraph PC["💻 Cada computador"]
        CP["Cópia do programa<br/>(uma vez por versão)"]
    end
    L -- "copia na 1ª vez" --> CP
    PG -.-> CP
    CP -- "lê e grava os valores fixos" --> D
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

Sem servidor: o lançador copia o programa para o PC uma vez por versão e abre a cópia em 1–2 s; os
valores fixos ficam só na rede, iguais para todos. Atualizar = trocar a pasta `programa`.

| Tecnologia | Aplicação no projeto |
|---|---|
| 🐍 Python 3.12+ | Linguagem do programa e das regras de cálculo |
| 🖼️ PySide6 (Qt) | Interface desktop em tema claro, sempre maximizada, com as contas refeitas a cada tecla |
| 🧪 pytest | Testes automáticos das fórmulas e da janela (modo offscreen) |
| 🧹 Ruff | Verificação de estilo e de erros comuns |
| 📦 PyInstaller | Empacotamento em `.exe` com lançador para a pasta da rede |
| 🗃️ JSON | Valores fixos editados, gravados de forma segura na rede |
| 🤖 Claude Code | Desenvolvimento assistido por IA, passo a passo |

---

<img width="100%" src="docs/img/cp_pt_sec_7.svg" alt=""/>

## 🗂️ Modelo de dados

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#1f6feb','primaryTextColor':'#ffffff','primaryBorderColor':'#ffffff','lineColor':'#d4a373','secondaryColor':'#8957e5','tertiaryColor':'#2ea043','fontSize':'15px','cScale0':'#1f6feb','cScale1':'#8957e5','cScale2':'#2ea043','cScale3':'#db2777','cScale4':'#0ea5a5','cScale5':'#f59e0b','cScale6':'#ef4444','cScale7':'#64748b','cScaleLabel0':'#fff','cScaleLabel1':'#fff','cScaleLabel2':'#fff','cScaleLabel3':'#fff','cScaleLabel4':'#fff','cScaleLabel5':'#fff','cScaleLabel6':'#fff','cScaleLabel7':'#fff'}}}%%
classDiagram
    class ValoresFixos {
        densidade_aco = 7,85 g/cm³
        densidade_madeira = 0,6 g/cm³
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
    Configuracao --> ValoresFixos : grava em configuracao.json
    ValoresFixos --> ResultadoPalete : usado nas contas
    ValoresFixos --> PecaMadeira : peso do palete
```

Não há banco de dados: o programa funciona apenas como calculadora. Os únicos dados gravados são os valores fixos, num
arquivo `configuracao.json` na pasta de dados da rede.

---

<img width="100%" src="docs/img/cp_pt_sec_8.svg" alt=""/>

## 🛠️ Como foi desenvolvido

- Uma fase por vez, cada uma numa branch com Pull Request e commits pequenos em português.
- Regras de negócio levantadas com a área usuária a partir da planilha original, conferindo célula por célula.
- Testes automáticos das fórmulas antes de qualquer tela; os pesos conferidos com os números da
  planilha (testes só locais) e os testes publicados usam números fictícios.
- Cada mudança de visual mostrada primeiro numa foto de prévia, sem alterar o programa.
- Decisões de arquitetura registradas em ADRs (`docs/decisoes/`).

### 🗺️ Roteiro

- [x] **Fase 0** — Levantamento das regras e estrutura do projeto
- [x] **Fase 1** — Regras de cálculo (chapa, trapézio, peso do palete) com testes
- [x] **Fase 2** — Janela com as três abas: contas em tempo real, avisos em vermelho e tela estável com números enormes
- [x] **Fase 3** — Menu ☰ → EDITAR: valores fixos editáveis, gravados para todos e com as contas refeitas em tempo real
- [x] **Fase 4** — Programa empacotado com lançador (cópia local rápida) e em uso na rede (versão 1.0.0)
- [x] **Fase 5** — Portfólio: fotos das telas (dados fictícios) e README completo

<details>
<summary><b>📜 História das fases</b></summary>

| Fase | Versão | O que entrou |
|---|---|---|
| 0 | — | Leitura da planilha, regras combinadas com a área usuária, estrutura do projeto e dados da empresa fora do Git |
| 1 | 0.1.0 | Fórmulas de chapa, trapézio e peso do palete, com valores fixos num lugar só e erros em português |
| 2 | 0.2.0 | Janela com três abas, tema claro, fonte grande, avisos e proteção contra números enormes |
| 3 | 0.3.0 | Menu ☰ e EDITAR com Salvar/Cancelar, gravando os valores fixos na rede (a senha foi testada e retirada) |
| 4 | 1.0.0 | Lançador e `.exe`; primeira versão em uso na empresa |
| 5 | 1.0.1 | Fotos e README de portfólio; correção do "grande demais" quando a conta era refeita com a aba escondida |

</details>

<details>
<summary><b>📄 Antes: a planilha</b></summary>

Antes do programa, as contas ficavam numa planilha do Excel com várias abas:

- **Chapa e trapézio** — campos de entrada e de resultado espalhados pela mesma aba, com mais de uma
  versão da mesma conta (ex.: duas fórmulas de fita) e células de teste.
- **Custo do palete de madeira** — peças, peso, metro linear e custo, repetido em vários blocos.
- **Outras contas avulsas** — bobina, produtividade da linha e uma análise pontual.

O programa ficou só com o que a engenharia usa para definir o palete (chapa, trapézio e peso do
palete); o resto continua fora, até ser pedido. A planilha não faz parte deste repositório.
</details>

### 📁 Estrutura do repositório

```
CalculoPaletes/
├── src/calculo_paletes/
│   ├── regras/            # fórmulas puras e valores fixos (sem Qt)
│   ├── armazenamento/     # configuracao.json dos valores fixos
│   ├── interface/         # janela, abas, menu ☰, EDITAR e estilo
│   ├── lancador.py        # .exe da rede: copia o programa para o PC
│   └── __main__.py
├── tests/                 # 68 testes (números fictícios)
├── docs/
│   ├── decisoes/          # ADRs 0001–0004
│   └── telas/             # fotos do README
├── CLAUDE.md              # regras do projeto
└── pyproject.toml
```

Fora do Git (ficam só no PC): a planilha original, os testes com números reais, o logo e os scripts
de gerar o `.exe`.

---

<img width="100%" src="docs/img/cp_pt_sec_9.svg" alt=""/>

## 🧠 Competências

`Python` · `PySide6` · `Testes automatizados` · `Arquitetura em camadas` · `Levantamento de requisitos` ·
`Git/GitHub com PRs` · `Empacotamento e distribuição` · `Desenvolvimento assistido por IA`

---

<div align="center">

**Da planilha desorganizada para uma calculadora clara, testada e fácil de manter.**

</div>

<p align="center">
  <img width="100%" src="docs/img/cp_rodape.svg" alt=""/>
</p>
