# API Fast Ollama

Este aplicativo é uma API desenvolvida com FastAPI que serve como uma ponte para interagir com modelos de linguagem baseados em Ollama. O objetivo é fornecer uma interface simples e rápida para enviar solicitações e receber respostas de modelos de IA, facilitando a integração com outros sistemas e aplicações.

## Conceito
O projeto foi criado para simplificar o acesso a modelos de linguagem, permitindo que desenvolvedores e aplicações possam consumir respostas de IA de forma eficiente, utilizando endpoints HTTP. A API pode ser utilizada para prototipagem, automação de tarefas, chatbots, análise de texto e outras aplicações que se beneficiam de processamento de linguagem natural.

## Como usar
1. Instale as dependências listadas em `requirements.txt`.
2. Execute o servidor FastAPI (por exemplo, com `uvicorn`).
3. Utilize os endpoints disponíveis para enviar perguntas ou comandos ao modelo Ollama.

## Estrutura do Projeto
- `app.py`: Código principal da API FastAPI.
- `send_request.py`: Script para enviar requisições à API.
- `demo_script.py`: Exemplo de uso da API.

## Requisitos
Consulte o arquivo `requirements.txt` para as dependências necessárias.

## Licença
Este projeto está sob a licença MIT.