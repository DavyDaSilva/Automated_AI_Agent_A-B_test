# Automação de Análise de Testes A/B com IA (n8n + Gemini flash 2.5 + Google Sheets)

## Visão Geral

Este projeto implementa um **pipeline automatizado de análise de testes A/B**, integrando dados, estatística e inteligência artificial para tomada de decisão.

O sistema:

* Coleta dados via Google Sheets
* Calcula métricas de performance (conversão, lift)
* Realiza análise estatística
* Gera insights com IA
* Envia relatórios automaticamente por email

👉 Simula um **sistema real utilizado por times de dados**

📌 (Aqui uma imagem do Pipeline Automatizado de Análise A/B)

<p align="center">
  <img src="img_ai_agent/WorkFlow_AI_agent.png" width="90%" />
</p>


## ⚙️ Arquitetura

```
Schedule Trigger → Google Sheets → AI Agent (Gemini flash 2.5) → Gmail
```

---

## Solução

Automatizar todo o fluxo:

* Entrada de dados → análise → decisão → comunicação
* Sem intervenção manual
* Com base em dados e estatística

---

## Dataset Utilizado
* Dados da Airbnb

| Variante | Pageviews  | Clicks    | Reservas  |
| -------- | ---------- | --------- | --------- |
| Control  | 15.783.705 | 2.460.802 | 1.276.911 |
| Test_1   | 18.844.774 | 2.948.830 | 1.279.197 |
| Test_2   | 18.168.733 | 2.841.471 | 1.567.186 |

---

## 📈 Metodologia de Análise

### 1. Taxa de Conversão (CR)

Fórmula:

CR = Reservas / Pageviews

Resultados:

* **Control:** 1.276.911 / 15.783.705 = **8,09%**
* **Test_1:** 1.279.197 / 18.844.774 = **6,79%**
* **Test_2:** 1.567.186 / 18.168.733 = **8,62%**

---

### 2. Comparação de Performance

* **Test_1**

  * Mais tráfego, mas conversão menor
  * Indica perda de eficiência

* **Test_2**

  * Maior número de reservas: **1.567.186**
  * Melhor taxa de conversão: **8,62%**

---

### 3. Lift (Ganho Percentual)

Fórmula:

Lift = (CR_teste - CR_controle) / CR_controle

Resultados:

* **Test_2 vs Control:**
  (8,62% - 8,09%) / 8,09% = **+6,55%**

* **Test_1 vs Control:**
  (6,79% - 8,09%) / 8,09% = **-16,07%**

---

### 4. Significância Estatística (95%)

Teste utilizado:

* Teste de diferença de proporções (Z-test)

Interpretação:

* Diferenças entre **Test_2 e Control são estatisticamente significativas**
* Test_2 apresenta melhoria real, não aleatória
* Test_1 apresenta piora relevante

---

## 🏆 Resultado Final

👉 **Variante vencedora: TEST_2**

---

## 📌 Conclusão
### Justificativa baseada em dados

A escolha da variante vencedora não é baseada em opinião, mas em dados:

* **+290.275 reservas a mais que o control**
* **Maior taxa de conversão (8,62%)**
* **Lift positivo de +6,55%**
* **Resultado estatisticamente significativo**

---

## 🧠Insights de Negócio

* Aumentar tráfego (**Test_1**) não garante resultado
* Eficiência de conversão é o fator crítico
* Pequenas melhorias na conversão geram grande impacto absoluto

---

## Tech Stack (Tecnologias)

* n8n
* Google Sheets
* Google Gemini flash 2.5
* Gmail API
