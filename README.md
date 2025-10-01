# Redes Neurais Recorrentes (RNN) — Mestrado SAEG (IFF)

Este repositório contém o trabalho desenvolvido para a disciplina de **Inteligência Artificial** do Mestrado **SAEG** da instituição **IFF (Instituto Federal Fluminense)**.  
O foco é a implementação e análise de **Redes Neurais Recorrentes (RNNs)** aplicadas a dados textuais.

---

## 🎯 Objetivo
Explorar o uso de **RNNs** (e variantes como **LSTM** e **GRU**) para tarefas de **Processamento de Linguagem Natural (PLN)** utilizando um conjunto de tweets públicos de **Elon Musk**. O estudo cobre desde a preparação dos dados até o treinamento, avaliação e discussão de resultados.

---

## 📂 Estrutura dos Arquivos
- **`Redes Neurais Recorrentes.ipynb`** — Notebook Jupyter com todo o pipeline (ETL, modelagem e avaliação).
- **`elon_musk_tweets.csv`** — Base de dados em CSV usada pelo notebook.
- **`requirements.txt`** — Lista de dependências mínimas para executar o notebook.

> Observação: o `keras` é fornecido dentro do **TensorFlow 2.x**. Módulos como `os`, `re` e `random` pertencem à biblioteca padrão do Python e não precisam ser instalados.

---

## 🛠️ Requisitos e Ambiente
- **Python** 3.x
- **Jupyter Notebook** (ou JupyterLab)
- Dependências mínimas (já listadas em `requirements.txt`):
  ```txt
  numpy
  pandas
  tensorflow
  ```

### Instalação
Crie um ambiente virtual (recomendado) e instale as dependências:
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
```

> **Extras opcionais** (não obrigatórios, mas úteis em trabalhos acadêmicos):  
> `matplotlib`, `scikit-learn`, `nltk`  
> Instale com: `pip install matplotlib scikit-learn nltk`

---

## 🚀 Como Executar
1. Garanta que os três arquivos estejam na mesma pasta:
   - `Redes Neurais Recorrentes.ipynb`
   - `elon_musk_tweets.csv`
   - `requirements.txt`
2. Ative o ambiente virtual e instale as dependências (`pip install -r requirements.txt`).
3. Abra o notebook:
   ```bash
   jupyter notebook "Redes Neurais Recorrentes.ipynb"
   ```
4. Execute as células **na ordem** (de cima para baixo) para reproduzir os resultados.

---

## 🧠 Visão Geral do Modelo
O notebook implementa modelos baseados em **RNN**, incluindo variações com **LSTM** e/ou **GRU**, usando **TensorFlow/Keras**. O pipeline inclui:
- Limpeza e normalização de texto (remoção de URLs, menções, emojis, etc.).
- Tokenização e transformação em sequências.
- Divisão de dados em treino/validação/teste.
- Definição da arquitetura (embedding + RNN/LSTM/GRU + camadas densas).
- Treinamento e avaliação com métricas apropriadas.

---

## 🗺️ Fluxo Visual (Mermaid)
O diagrama abaixo resume como os componentes interagem e o **passo a passo** do pipeline.  
> Observação: Para compatibilidade com o renderer do GitHub, os rótulos usam aspas e não utilizam tags HTML como `<br/>`.

```mermaid
flowchart TD
    A["Início"] --> B["Carregar CSV: elon_musk_tweets.csv"]
    B --> C["Análise exploratória e limpeza (remover links, menções, emojis)"]
    C --> D["Pré-processamento: tokenização e sequências"]
    D --> E["Dividir dados: treino / validação / teste"]
    E --> F["Construir modelo (TensorFlow/Keras): Embedding + RNN/LSTM/GRU"]
    F --> G["Treinar (épocas, batch size, callbacks)"]
    G --> H["Avaliar (métricas e curvas de aprendizado)"]
    H --> I["Interpretar e discutir resultados"]
    I --> J["Fim"]

    subgraph Arquivos
      X1["Notebook: Redes Neurais Recorrentes.ipynb"]
      X2["Dados: elon_musk_tweets.csv"]
      X3["Dependências: requirements.txt"]
    end

    X1 -. lê .-> X2
    X1 -. usa .-> X3
    X3 --> K["Instala pacotes: numpy, pandas, tensorflow"]
```

---

## 🔎 Reprodutibilidade
- Defina `random_state`/seeds quando disponível para garantir reprodutibilidade parcial.
- Registre as versões das bibliotecas (ex.: `pip freeze > freeze.txt`) caso necessite replicar os resultados em outro ambiente.

---

## 📌 Notas Metodológicas
- Trabalhos com texto são sensíveis a **pré-processamento** (limpeza e tokenização); pequenas mudanças podem afetar métricas.
- **Balanceamento de classes** e **tamanho do vocabulário** influenciam diretamente a qualidade do modelo.
- Compare arquiteturas (RNN vs LSTM vs GRU) e **regularização** (dropout/recorrente) para evitar overfitting.

---

## 👨‍🏫 Contexto Acadêmico
Este projeto integra a disciplina de **Inteligência Artificial** do Mestrado **SAEG/IFF**.  
Sinta-se à vontade para adaptar seções de resultados e discussões conforme a evolução do experimento.

---

## 📄 Licença e Uso
Projeto para fins educacionais/acadêmicos. Verifique direitos de uso do dataset público e cite as fontes quando pertinente.
