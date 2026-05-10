# 🛡️ Detecção de Fraude — IEEE‑CIS + Fluxo Antifraude de Fintech

Este projeto combina **machine learning** (dataset IEEE‑CIS Fraud Detection) com um **fluxo antifraude completo**, inspirado em práticas reais de fintechs.  
O objetivo é criar um sistema capaz de identificar comportamentos suspeitos, classificar risco e apoiar decisões automatizadas.

---

## 🧠 Visão Geral — IEEE‑CIS Fraud Detection

O dataset **IEEE‑CIS Fraud Detection** é um dos maiores e mais completos conjuntos públicos para detecção de fraude em transações online.

O objetivo deste projeto é:

- identificar transações potencialmente fraudulentas,
- analisar padrões comportamentais,
- gerar um score de risco,
- e integrar isso a um fluxo antifraude realista.

### 🔍 Sobre o Dataset
O dataset contém:

- informações transacionais,  
- variáveis comportamentais,  
- dados de dispositivos,  
- dados de identidade,  
- e rótulos indicando fraude ou não fraude.

---

## 🔐 Fluxo Antifraude — Motor de Risco Comportamental

Este projeto integra um fluxo antifraude completo, inspirado em práticas reais de fintechs.  
O objetivo é combinar **machine learning** com **regras comportamentais** e **análise manual**.

### 🧩 Sinais Monitorados
- [Movimentações de baixo valor em excesso](ca://s?q=Explicar_movimentacoes_baixo_valor)
- [Transações em intervalos muito curtos](ca://s?q=Explicar_intervalos_curto_periodo)
- [Movimentações circulares](ca://s?q=Explicar_movimentacoes_circulares)
- [Reincidência entre contas origem/destino](ca://s?q=Explicar_reincidencia_contas)
- [Grandes valores em contas semi-inativas](ca://s?q=Explicar_contas_semi_inativas)

### 🧮 Classificação de Risco
| Nível | Critério |
|------|----------|
| Muito Baixo | 1 sinal isolado |
| Baixo | 1 sinal de cada grupo |
| Médio | 2 sinais fortes |
| Alto | 3 sinais fortes ou movimentação robusta em conta inativa |
| Muito Alto | Todos os sinais combinados |

### 🚦 Ações por Nível
- **Muito Baixo:** monitoramento leve  
- **Baixo:** solicitação de documentos  
- **Médio:** monitoramento por 90 dias  
- **Alto:** bloqueio total + análise manual  
- **Muito Alto:** bloqueio total + revisão manual prioritária  

### 🕵️ Análise Manual
- **Conta legítima:** liberação parcial + retorno ao risco médio  
- **Conta fraudulenta:** bloqueio total + encerramento + comunicação às autoridades  

---

## 🗺️ Fluxograma (compacto)
INÍCIO
↓
DETECÇÃO → Sinais? → Não → FIM
↓ Sim
CLASSIFICAÇÃO → Muito Baixo → Monitorar → FIM
Baixo → Solicitar docs → FIM
Médio → Monitorar 90 dias
↓
Persistiu?
↓ Não → FIM
↓ Sim
Bloqueio parcial + Solicitar docs
↓
Cliente respondeu?
↓ Não → Bloqueio total + Análise manual
↓ Sim → Liberação parcial + Risco Médio
↓
Persistência?
↓ Sim → Análise manual
↓ Não → FIM
Alto → Bloqueio total + Docs + Análise manual
Muito Alto → Bloqueio total + Revisão manual
↓
Resultado da análise:
Legítima → Liberação parcial + Risco Médio
Fraude → Encerramento + Autoridades


---

## 📈 Integração com o Modelo

O modelo de machine learning alimenta:

- probabilidades de fraude,  
- scores de risco,  
- features comportamentais,  
- e sinais temporais.

Esses outputs são integrados ao fluxo para:

- priorizar casos,  
- reduzir falsos positivos,  
- e automatizar decisões.

---

## 🎯 Conclusão

Este projeto demonstra:

- domínio de lógica antifraude,  
- entendimento de comportamento transacional,  
- capacidade de estruturar fluxos complexos,  
- e visão prática de como fintechs operam.

É um case completo que combina **dados**, **produto** e **gestão de risco**.
