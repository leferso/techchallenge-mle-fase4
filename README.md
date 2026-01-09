# Tech Challenge - Fase 4: Machine Learning Engineering (FIAP Pos Tech)

Este projeto compõe a solução para o Tech Challenge da Fase 4 do curso de Machine Learning Engineering da FIAP Pos Tech.

O objetivo principal é desenvolver uma aplicação interativa que consome uma API de Machine Learning para treinamento de modelos LSTM (Long Short-Term Memory) e previsão de preços de ações.

## 📋 Funcionalidades

A aplicação, desenvolvida em **Streamlit**, atua como um frontend interativo e oferece as seguintes funcionalidades:

1.  **Status do Treinamento**:
    *   Consulta o status de jobs de treinamento em andamento utilizando um *Job ID*.
    *   Exibe feedback visual (em fila, rodando, finalizado, falha).

2.  **Treinamento de Modelo**:
    *   Permite configurar hiperparâmetros para o treinamento de novos modelos:
        *   Símbolo do ativo (ex: AAPL, GOOGL).
        *   Data inicial e final para coleta de dados.
        *   Epochs, Batch Size e Learning Rate.
    *   Envia a solicitação para a API backend e retorna um *Job ID* para acompanhamento.

3.  **Previsão de Preços**:
    *   **Modo Automático**: Realiza previsões baseadas no símbolo do ativo e api externa.
    *   **Modo Manual**: Permite inserir manualmente os últimos 60 preços de fechamento para realizar a previsão.
    *   Exibe o preço previsto e métricas associadas.

## 🛠️ Tecnologias Utilizadas

*   **Frontend**: [Streamlit](https://streamlit.io/)
*   **Comunicação API**: [Requests](https://pypi.org/project/requests/)
*   **Gerenciamento de Ambiente**: [Python Dotenv](https://pypi.org/project/python-dotenv/)
*   **Backend (API)**: FastAPI (serviço externo consumido por este app)

## 🚀 Como Rodar o Projeto

1.  **Clone o repositório**:
    ```bash
    git clone https://github.com/leferso/techchallenge-mle-fase4.git
    cd techchallenge-mle-fase4
    ```

2.  **Instale as dependências**:
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configuração de Ambiente (.env)**:
    Crie um arquivo `.env` na raiz do projeto (opcional, caso queira sobrescrever padrões):
    ```env
    API_BASE_URL=https://fase-1-hkv8.onrender.com/api
    ENVIRONMENT=production
    ```
    *Se não configurado, o app usará a URL padrão da API definida no código.*

4.  **Execute a aplicação**:
    ```bash
    streamlit run streamlit_app.py
    ```

## 📂 Estrutura de Arquivos

*   `streamlit_app.py`: Script principal da aplicação Streamlit.
*   `requirements.txt`: Lista de dependências do projeto.
*   `README.md`: Documentação do projeto.

---

## 🤝 Desenvolvedores

Este projeto foi desenvolvido com a colaboração dos seguintes membros da turma **5MLET**:

| Nome | RM | GitHub |
|------|-----|--------|
| Antônio Teixeira Santana Neto | RM364480 | [@antonioteixeirasn](https://github.com/antonioteixeirasn) |
| Erik Douglas Alves Gomes | RM364379 | [@Erik-DAG](https://github.com/Erik-DAG) |
| Gabriela Moreno Rocha dos Santos | RM364538 | [@gabrielaMSantos](https://github.com/gabrielaMSantos) |
| Leonardo Fernandes Soares | RM364648 | [@leferso](https://github.com/leferso) |
| Lucas Felipe de Jesus Machado | RM364306 | [@lfjmachado](https://github.com/lfjmachado) |

---
