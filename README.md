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

---

## 🙋 Sobre

Desenvolvido por uma profissional de **Recrutamento & Seleção** que prova que, com curiosidade, vontade de aprender e um pouco de IA, dá pra ir muito além do esperado. 🚀

Se este projeto te ajudou, deixa uma ⭐ no repositório!
