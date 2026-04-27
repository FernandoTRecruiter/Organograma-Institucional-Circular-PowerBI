# 🏢 Organograma Institucional — Power BI HTML Content

> Visualização interativa de organograma gerada por medida DAX e renderizada pelo visual **HTML Content** do Power BI — sem dependências externas, sem plugins pagos.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

---

## 📌 O que é este projeto?

Uma medida DAX que gera um HTML/CSS/JS completo e autocontido diretamente dentro do Power BI. Ao arrastar a medida para um visual **HTML Content**, você obtém um organograma institucional totalmente interativo — com três modos de visualização, filtros em cascata, animação orbital, fotos, modal de detalhes e detecção de aniversariantes do dia.

**Tudo em uma única medida. Zero dependências externas.**

---

## 🎯 Visualizações disponíveis

| Modo | Descrição |
|------|-----------|
| **Split (Visão Geral)** | Grid de cards por faixa de carreira + círculo orbital animado lado a lado |
| **Cards** | Grid de cards em tela cheia |
| **Círculo** | Canvas orbital animado em tela cheia |

---

## ✨ Recursos principais

- 🔍 **Filtros em cascata com busca** — Setor › Área › Gestor › Profissional › Célula (extensível)
- 🏷️ **Pills** de faixa de carreira e tempo de casa em cada card
- 🌀 **Círculo orbital animado** — dots por faixa, rotação suave, anéis alternados
- 📷 **Fotos nos dots** quando ≤ 80 profissionais (iniciais como fallback automático)
- 🎂 **Detecção automática de aniversariantes do dia**
- 🚫 **BLACKLIST** — ocultar profissionais ou grupos inteiros por qualquer campo
- 🔀 **AGREGADOR** — profissional transversal aparece em múltiplas áreas
- 🖱️ **Modal de detalhes** ao clicar em card ou dot
- 🌙 **Tema claro/escuro** com persistência
- 📱 **Redistribuição automática** dos dots ao filtrar

---

## 🗂️ Estrutura do repositório

```
📁 organograma-powerbi/
├── 📄 README.md                        ← você está aqui
├── 📄 organograma_TEMPLATE.dax         ← medida DAX completa (copie e cole no Power BI, claro, siga a documentação para poder incluir e editar os valores que precisa.)
├── 📄 organograma_preview.html         ← preview estático para visualizar no navegador
└── 📄 documentacao_organograma.docx    ← documentação técnica completa
```

---

## 🚀 Como usar

### Pré-requisitos

- Power BI Desktop ou Service (Pro, Premium ou Fabric)
- Visual **HTML Content** instalado ([disponível no AppSource](https://appsource.microsoft.com/))
- Tabela de dados com as colunas descritas na documentação

### Instalação em 3 passos

**1. Instalar o visual HTML Content**
> No Power BI Desktop → "Obter mais visuais" (ícone ⋯ no painel Visualizações) → pesquise "HTML Content" → Adicionar

**2. Criar a medida DAX**
> Faixa "Modelagem" → "Nova medida" → nomeie exatamente `OrganogramaHTML` → cole o conteúdo de `organograma_TEMPLATE.dax`

**3. Adicionar ao canvas**
> Arraste o ícone HTML Content para o canvas → arraste `OrganogramaHTML` para o campo "Values" → redimensione para tela cheia

---

## 🔧 Adaptando para sua empresa

Abra o arquivo `.dax` e localize os pontos de edição abaixo:

| O que mudar | Onde no DAX |
|-------------|-------------|
| Nome da tabela de dados | `_src` — substituir `'Banco de Dados'` |
| Nomes das colunas | `_src` (SUMMARIZE) e `_dados` (CONCATENATEX) |
| Cores das faixas de carreira | `_h4` — `COR_MAP` |
| Ordem dos grupos nos cards | `_h4` — `ORDER_CARDS` |
| Nome da empresa na topbar | `_h3` — tag `<span class="brand-name">` |
| Ocultar profissionais/grupos | `_h3` — `BLACKLIST` |
| Profissional em múltiplas áreas | `_h3` — `AGREGADOR` |
| Novos filtros | `_h3` — `FILTROS_EXTRAS` |

> 📖 Consulte a **documentação completa** (`documentacao_organograma.docx`) para o guia de migração passo a passo e referência de todos os parâmetros.

---

## 📐 Estrutura técnica da medida

O DAX divide o HTML em 5 variáveis para contornar o limite de ~32.000 caracteres por variável:

```
_src    → ADDCOLUMNS/SUMMARIZE — lê a tabela e calcula AnoEntrada
_dados  → CONCATENATEX — serializa cada profissional como objeto JSON
_h1     → HTML + CSS completo (reset, topbar, cards, modal, dark mode)
_h2     → CSS continuação (árvore, animações, card de aniversariante)
_h3     → HTML body + CONFIG (BLACKLIST, AGREGADOR, FILTROS_EXTRAS)
_h4     → JS: estado, filtros, dropdowns, renderCards()
_h5     → JS: renderTree(), modal, drawRing(), tema, init()
_html   → Concatenação de _h1 a _h5
_final  → SUBSTITUTE(_html, "__DADOS__", _dados) — injeta o JSON real
```

---

## 🗃️ Colunas esperadas na tabela

| Campo JSON | Coluna na tabela | Obrigatório? |
|------------|------------------|:---:|
| `nome` | Profissional | ✅ |
| `faixaCarreira` | Plano de Carreira | ✅ |
| `setor` | Setor | ✅ |
| `area` | Área | — |
| `gestor` | Gestor | — |
| `url` | URL (foto pública) | — |
| `sigla` | Sigla | — |
| `email` | E-mail Corporativo | — |
| `anoEntrada` | Calculado: `YEAR(Admissão)` | — |
| `nascimento` | `FORMAT(Nascimento, "DD/MM")` | — |
| `catSistema` | Categoria Sistema | — |
| `celula` | Célula | — |

---

## 🖼️ Preview

Abra o arquivo `organograma_preview.html` diretamente no seu navegador para ver uma demonstração estática do visual antes de configurar no Power BI.

---

## 📄 Licença

Este projeto é disponibilizado para uso livre, adaptação e distribuição. Créditos são obrigatórios.


# ENGLISH ---

## 📌 What is this project?
 
A DAX measure that generates a complete, self-contained HTML/CSS/JS structure directly inside Power BI. By adding the measure into an **HTML Content** visual, you get a fully interactive institutional org chart — featuring three visualization modes, cascading filters, orbital animation, profile photos, a detail modal, and birthday detection.
 
**All in a single measure. Zero external dependencies.**
 
---
 
## 🎯 Available Views
 
| Mode | Description |
|------|-------------|
| **Split (Overview)** | Card grid by career level + animated orbital circle side by side |
| **Cards** | Full-screen card grid |
| **Circle** | Full-screen animated orbital canvas |
 
---
 
## ✨ Key Features
 
- 🔍 **Cascading filters with search** — Department › Area › Manager › Employee › Cell (extensible)
- 🏷️ **Career level and tenure pills** on each card
- 🌀 **Animated orbital circle** — dots grouped by level, smooth rotation, alternating rings
- 📷 **Photos on dots** when ≤ 80 employees (initials as automatic fallback)
- 🎂 **Automatic birthday detection**
- 🚫 **BLACKLIST** — hide employees or entire groups by any field
- 🔀 **AGGREGATOR** — allows one employee to appear across multiple areas
- 🖱️ **Detail modal** on card or dot click
- 🌙 **Light/Dark theme** with persistence
- 📱 **Automatic dot redistribution** when filtering
---
 
## 🗂️ Repository Structure
 
```
📁 organograma-powerbi/
├── 📄 README.md                        ← you are here
├── 📄 organograma_TEMPLATE.dax         ← complete DAX measure (copy and paste into Power BI — follow the documentation to include and edit the values you need)
├── 📄 organograma_preview.html         ← static preview to view in your browser
└── 📄 documentacao_organograma.docx    ← full technical documentation
```
 
---
 
## 🚀 How to Use
 
### Prerequisites
 
- Power BI Desktop or Service (Pro, Premium, or Fabric)
- **HTML Content** visual installed ([available on AppSource](https://appsource.microsoft.com/))
- Data table with the columns described in the documentation
### Installation in 3 Steps
 
**1. Install the HTML Content visual**
> In Power BI Desktop → "Get more visuals" (⋯ icon in the Visualizations pane) → search for "HTML Content" → Add
 
**2. Create the DAX measure**
> "Modeling" ribbon → "New measure" → name it exactly `OrganogramaHTML` → paste the contents of `organograma_TEMPLATE.dax`
 
**3. Add to the canvas**
> Drag the HTML Content icon onto the canvas → drag `OrganogramaHTML` into the "Values" field → resize to full screen
 
---
 
## 🔧 Adapting to Your Company
 
Open the `.dax` file and locate the edit points below:
 
| What to change | Where in the DAX |
|----------------|------------------|
| Data table name | `_src` — replace `'Banco de Dados'` |
| Column names | `_src` (SUMMARIZE) and `_dados` (CONCATENATEX) |
| Career level colors | `_h4` — `COR_MAP` |
| Card group order | `_h4` — `ORDER_CARDS` |
| Company name in the top bar | `_h3` — `<span class="brand-name">` tag |
| Hide employees/groups | `_h3` — `BLACKLIST` |
| Employee across multiple areas | `_h3` — `AGREGADOR` |
| New filters | `_h3` — `FILTROS_EXTRAS` |
 
> 📖 See the **full documentation** (`documentacao_organograma.docx`) for the step-by-step migration guide and reference for all parameters.
 
---
 
## 📐 Technical Structure of the Measure
 
The DAX splits the HTML into 5 variables to work around the ~32,000-character per variable limit:
 
```
_src    → ADDCOLUMNS/SUMMARIZE — reads the table and calculates AnoEntrada
_dados  → CONCATENATEX — serializes each employee as a JSON object
_h1     → Full HTML + CSS (reset, topbar, cards, modal, dark mode)
_h2     → CSS continuation (tree, animations, birthday card)
_h3     → HTML body + CONFIG (BLACKLIST, AGREGADOR, FILTROS_EXTRAS)
_h4     → JS: state, filters, dropdowns, renderCards()
_h5     → JS: renderTree(), modal, drawRing(), theme, init()
_html   → Concatenation of _h1 through _h5
_final  → SUBSTITUTE(_html, "__DADOS__", _dados) — injects the real JSON
```
 
---
 
## 🗃️ Expected Table Columns
 
| JSON Field | Table Column | Required? |
|------------|--------------|:---------:|
| `nome` | Professional | ✅ |
| `faixaCarreira` | Career Level | ✅ |
| `setor` | Department | ✅ |
| `area` | Area | — |
| `gestor` | Manager | — |
| `url` | URL (public photo) | — |
| `sigla` | Initials | — |
| `email` | Corporate Email | — |
| `anoEntrada` | Calculated: `YEAR(Admission)` | — |
| `nascimento` | `FORMAT(Birthday, "DD/MM")` | — |
| `catSistema` | System Category | — |
| `celula` | Cell | — |
 
---
 
## 🖼️ Preview
 
Open the `organograma_preview.html` file directly in your browser to see a static demo of the visual before setting it up in Power BI.
 
---
 
## 📄 License
 
This project is available for free use, adaptation, and distribution. Credit is required.
 
---
