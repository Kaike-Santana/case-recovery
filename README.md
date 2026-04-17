# 📊 Case Técnico — Diagnóstico de Performance em Recuperação de Crédito

> **Processo Seletivo · Analista de BI (Analytics) · Recovery**  
> Kaike Natanse de Souza Santana

---

## 🎯 Objetivo

Diagnóstico analítico da carteira de cobrança para responder:

- A queda de performance é real ou explicada por mudanças no perfil da carteira?
- Quais são os principais drivers da variação?
- Que ações podem ser tomadas para melhorar os resultados?

---

## 📁 Estrutura do Repositório

```
Case_Recovery/
│
├── index.html          ← Apresentação completa (abrir no navegador)
├── README.md           ← Este arquivo
└── dados/
    ├── clientes.csv    ← 3.000 clientes (faixa de renda + score de risco)
    ├── contratos.csv   ← 8.000 contratos (produto, dívida, atraso, data)
    └── pagamentos.csv  ← 4.838 registros de pagamentos
```

---

## 🚀 Como Visualizar

### Opção 1 — Abrir localmente
1. Clone ou baixe este repositório
2. Abra o arquivo `index.html` em qualquer navegador moderno
3. ⚠️ **Requer conexão à internet** para carregar fontes e gráficos (Google Fonts + Chart.js via CDN)

### Opção 2 — GitHub Pages
Caso o repositório esteja publicado:
```
https://<seu-usuario>.github.io/<nome-do-repo>/
```

---

## 📐 Abordagem Analítica

| Etapa | Descrição |
|-------|-----------|
| **01 · Baseline** | Taxa de recuperação geral e evolução mês a mês |
| **02 · Decomposição** | Segmentação por produto, atraso, score e faixa de renda |
| **03 · Teste de perfil** | Análise contrafactual — mudança de carteira explica a queda? |
| **04 · Recomendações** | Alavancas segmentadas e priorizadas |

---

## 🔍 Principais Insights

- **Taxa de recuperação caiu ~42%** entre Fevereiro e Junho/2025 (de 27,5% → 14,6%)
- **Causa principal identificada:** aumento abrupto dos dias de atraso na entrada da carteira — de ~44 dias (Jan–Mar) para ~119 dias (Abr–Jun)
- **Score de risco não discrimina** a taxa de recuperação entre faixas — oportunidade de melhor uso do modelo
- **Mix de produto e faixa de renda** permaneceu estável — descartados como causa da queda
- **Potencial de recuperação estimado:** +11pp com priorização correta da carteira

---

## 🛠️ Stack Técnica

| Tecnologia | Uso |
|------------|-----|
| Python + Pandas | Análise exploratória dos dados |
| Chart.js 4.4.1 | Visualizações interativas |
| HTML/CSS/JS | Apresentação single-file |
| Google Fonts (Fraunces, Manrope, JetBrains Mono) | Tipografia |
| T-SQL / SQL | Queries de suporte à análise |

---

## 📦 Dependências Externas

A apresentação `index.html` consome recursos via CDN:

```
https://fonts.googleapis.com  ← Fontes
https://cdn.jsdelivr.net      ← Chart.js 4.4.1
```

> Para visualização **offline**, substitua os links CDN por versões locais dos arquivos.

---

## 📋 Estrutura dos Dados

### `clientes.csv`
| Campo | Descrição |
|-------|-----------|
| `id_cliente` | Identificador único |
| `faixa_renda` | baixa / média / alta |
| `score_risco` | Score interno (maior = menor risco) |

### `contratos.csv`
| Campo | Descrição |
|-------|-----------|
| `id_contrato` | Identificador do contrato |
| `id_cliente` | Cliente associado |
| `produto` | cartão / empréstimo / financiamento |
| `valor_divida` | Valor total da dívida na entrada |
| `dias_atraso` | Dias em atraso na entrada na cobrança |
| `data_entrada` | Data de entrada na carteira |

### `pagamentos.csv`
| Campo | Descrição |
|-------|-----------|
| `id_pagamento` | Identificador do pagamento |
| `id_contrato` | Contrato associado |
| `valor_pago` | Valor pago |
| `data_pagamento` | Data do pagamento |

> Delimitador: `;` · Separador decimal: `,`

---

*Case desenvolvido para processo seletivo — Analista de BI SR · Recovery · 2025*
