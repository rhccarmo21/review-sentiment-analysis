# Review Sentiment Analysis

## Project overview

Proposed sentiment classification of reviews.

## Research or development question

How accurately can sentiment labels be predicted across review sources?

## Objectives and proposed methodology

Compare text baselines with held-out evaluation and label-quality checks.

## Data and evidence

Source versions, access conditions, variable definitions and provenance must be recorded before analytical claims are made.

## Repository structure

The local laboratory baseline reserves `data/`, `src/`, `notebooks/`, `scripts/`, `tests/`, `docs/` and `reports/`. Existing project-specific directories may coexist. Empty directories may not appear in Git.

## Reproducibility and limitations

Execution instructions, dependencies, data availability and validation results require confirmation against the selected code revision. No new results or verified execution are claimed by this documentation update.

## Project status

Proposed scope — reconstructed from the project name; subject to confirmation.

## Licensing

Consult the applicable repository license and third-party data terms; this README grants no additional rights.

---

## Historical project documentation

The following material reproduces the previously published README in its original language. It records historical project descriptions, methods, reported results and execution instructions, not a new validation. Where it conflicts with the current overview, the discrepancy remains open for project-level review. Historical claims, links, commands and dependencies have not been independently verified.


# 📊 Análise de Sentimento em Avaliações

[![Licença MIT](https://img.shields.io/badge/Licença-MIT-green)](https://pt.wikipedia.org/wiki/Licen%C3%A7a_MIT)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue)](https://www.python.org/downloads/)
[![Hugging Face](https://img.shields.io/badge/Hugging%20Face-Models-yellow)](https://huggingface.co/models)
[![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/review-sentiment-analysis)

## 📌 Índice
1. [Visão Geral](#-visão-geral)
2. [Metodologia](#-metodologia)
3. [Modelos Implementados](#-modelos-implementados)
4. [Instalação](#-instalação)
5. [Uso](#-uso)
6. [Exemplos](#-exemplos)
7. [Estrutura do Projeto](#-estrutura-do-projeto)
8. [Contribuição](#-contribuição)
9. [Licença](#-licença)

---

## 🌐 Visão Geral

Pipeline completo para análise de sentimentos em avaliações textuais com:

- ✨ **Pré-processamento avançado** para textos em português
- 🤖 **Modelos customizáveis** (BERT, LSTM, SVM)
- 📊 **Métricas detalhadas** por domínio (e-commerce, serviços, etc)
- 🚀 **API pronta para produção**

**Aplicações:**
- Monitoramento de satisfação do cliente
- Análise de concorrentes
- Pesquisa de mercado automatizada
- Sistema de alerta para crises

---

## 🧠 Metodologia

### Fluxo de Processamento
```mermaid
graph TD
    A[Texto Bruto] --> B[Limpeza]
    B --> C[Tokenização]
    C --> D[Embeddings]
    D --> E[Classificação]
    E --> F[Pós-processamento]
```

### Técnicas-Chave:
- **Pré-processamento**: Lemmatização, tratamento de negações
- **Representação**: Word2Vec, BERTimbau, FastText
- **Modelagem**: Fine-tuning de modelos Transformer
- **Avaliação**: Matriz de confusão por categoria

---

## 🤖 Modelos Implementados

| Modelo | Acurácia | Melhor Para |
|--------|----------|-------------|
| BERTimbau Base | 92% | Textos formais |
| LSTM com GloVe | 88% | Redes sociais |
| SVM + TF-IDF | 85% | Datasets pequenos |

```python
from sentiment_analysis import load_model

# Carregar modelo pré-treinado
classifier = load_model('bertimbau-financeiro')
result = classifier.predict("O atendimento foi péssimo")
# {'sentimento': 'negativo', 'confiança': 0.92}
```

---

## ⚙️ Instalação

### Requisitos
- Python 3.9+
- GPU recomendada para BERT
- 8GB RAM (16GB para datasets grandes)

### Instalação via pip
```bash
pip install sentiment-analysis-ptbr
```

### Desenvolvimento
```bash
git clone https://github.com/seu-usuario/review-sentiment-analysis.git
cd review-sentiment-analysis
pip install -e ".[dev]"
```

---

## 🚀 Uso

### 1. Classificação Simples
```python
from sentiment_analysis import AnalisadorSentimentos

analisador = AnalisadorSentimentos(modelo='bert')
resultado = analisador.analisar("Produto veio com defeito")
print(resultado.sentimento)
```

### 2. Batch Processing
```python
df['sentimento'] = analisador.processar_lote(df['reviews'])
```

### 3. API REST
```bash
uvicorn sentiment_api:app --reload
```

---

## 📊 Exemplos

### Caso 1: E-commerce
```python
avaliacoes = [
    "Demorou mas chegou bem embalado",
    "Péssima qualidade, não compraria novamente"
]
resultados = analisador.analisar_lote(avaliacoes)
```

**Saída:**
| Texto | Sentimento | Confiança |
|-------|------------|-----------|
| Demorou mas... | Neutro | 0.76 |
| Péssima qualidade... | Negativo | 0.98 |

### Caso 2: Análise Temporal
```python
series = analisador.series_temporais(
    dados=df_historico,
    coluna_texto='feedback',
    coluna_data='data'
)
series.plot_evolucao()
```

---

## 🗂️ Estrutura do Projeto

```
review-sentiment-analysis/
├── data/
│   ├── raw/              # Datasets brutos
│   └── processed/        # Textos pré-processados
├── models/
│   ├── bert/             # Modelos Transformer
│   └── classical/        # SVM, Random Forest
├── notebooks/
│   ├── exploration.ipynb # Análises
├── sentiment_analysis/
│   ├── preprocess/       # Limpeza de texto
│   ├── train/            # Scripts de treino
│   └── api/              # FastAPI
├── requirements.txt
└── README.md
```

---

## 🤝 Contribuição

1. **Reporte Problemas** via [issues](https://github.com/seu-usuario/review-sentiment-analysis/issues)
2. **Padrões de Código**:
   ```python
   def preprocess_text(text: str) -> str:
       """Documente todas as transformações
       
       Args:
           text: Texto cru em português
           
       Returns:
           Texto pré-processado
       """
       return cleaned_text
   ```
3. **Fluxo Recomendado**:
   ```bash
   git checkout -b feature/novo-preprocessador
   git commit -m "Adiciona tratamento de gírias"
   git push origin feature/novo-preprocessador
   ```

---

## 📜 Licença

```text
Copyright 2023 Análise de Sentimento em Avaliações

Permissão é concedida, gratuitamente...
```

---

## 📧 Contato

**Equipe de NLP**  
[nlp@sentimentanalysis.com.br](mailto:nlp@sentimentanalysis.com.br)  

**Suporte Técnico**  
[suporte@sentimentanalysis.com.br](mailto:suporte@sentimentanalysis.com.br)  

**Demonstração Ao Vivo**  
[![Streamlit](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://share.streamlit.io/seu-usuario/sentiment-app)

---

💡 **Dica para Pesquisadores:** Use nosso notebook no Colab para experimentação rápida:
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/seu-usuario/review-sentiment-analysis/blob/main/notebooks/demo.ipynb)
```

### Destaques:

1. **Foco em Português**: Modelos otimizados para linguagem natural brasileira
2. **Pipeline Completo**: Da limpeza de texto à classificação
3. **Multiplataforma**: Uso via API, linha de comando ou biblioteca
4. **Casos Reais**: Exemplos aplicados a domínios específicos
5. **Pronto para Produção**: Modelos containerizados

### Para Implementação:

1. Para domínios específicos (ex: jurídico), faça fine-tuning com dados do setor
2. Adicione tratamento para regionalismos no pré-processamento
3. Monitore drift de conceito em produção
4. Para alta escala, considere deploy com Triton Inference Server
