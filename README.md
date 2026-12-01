<p align="center">
  <img src=".github/capa.svg" width="100%" alt="Jarvis: assistente de voz para o desktop, em Python" />
</p>

<p align="center">
  <a href="https://github.com/matheuscassiano07/jarvis/actions/workflows/verificar.yml"><img src="https://github.com/matheuscassiano07/jarvis/actions/workflows/verificar.yml/badge.svg" alt="Verificar" /></a>
  <img src="https://img.shields.io/badge/Python-000000?style=for-the-badge&logo=python&logoColor=white&labelColor=000000" alt="Python" />
  <img src="https://img.shields.io/badge/Groq-000000?style=for-the-badge&labelColor=000000" alt="Groq" />
  <img src="https://img.shields.io/badge/Llama%203.3-000000?style=for-the-badge&logo=meta&logoColor=white&labelColor=000000" alt="Llama 3.3" />
  <img src="https://img.shields.io/badge/Tesseract%20OCR-000000?style=for-the-badge&labelColor=000000" alt="Tesseract OCR" />
  <img src="https://img.shields.io/badge/Windows-000000?style=for-the-badge&logo=windows&logoColor=white&labelColor=000000" alt="Windows" />
</p>

## Sobre
Assistente pessoal controlado por voz, em português do Brasil, que roda no Windows. Ele fica ouvindo o microfone, responde falando e executa comandos no computador, como tocar música no YouTube, ajustar o volume e ler o que está na tela. Inspirado no J.A.R.V.I.S. dos filmes do Homem de Ferro, o projeto é um estudo de integração entre reconhecimento de voz, LLM, OCR e automação do desktop.

## O que ele faz
- Fica em escuta contínua e só reage quando ouve o nome "Jarvis" (a lista de variações aceita erros comuns do reconhecimento de fala)
- Responde com voz sintetizada (`edge-tts`, voz `pt-BR-AntonioNeural`) e usa áudios pré-gravados para respostas fixas, como saudações e confirmações
- Conversa com o modelo `llama-3.3-70b-versatile` pela API da Groq, com uma persona definida em system prompt e respostas curtas
- Busca informações atuais na internet (API Tavily) quando a pergunta tem palavras como "notícia", "preço" ou "clima", e passa o resultado ao modelo
- Toca músicas no YouTube por comando de voz, fechando antes a aba anterior do YouTube
- Controla o volume do sistema (nível numérico, máximo e mudo) e fecha a aba do navegador
- Lê a tela com OCR (Tesseract), pergunta ao modelo sobre o texto capturado e, se o usuário confirmar, copia uma versão corrigida de um código para a área de transferência
- Modo "pergunta" com escuta estendida para perguntas mais longas
- Desliga o computador por comando de voz

## Como funciona
```mermaid
flowchart LR
  A[Microfone] --> B[SpeechRecognition<br/>Google, pt-BR]
  B --> C{Ouviu Jarvis?}
  C -->|comando local| D[PyAutoGUI / PyWhatKit<br/>áudios fixos]
  C -->|pergunta| E[Tavily, se precisar<br/>de dados atuais]
  E --> F[Groq / Llama 3.3]
  C -->|ler a tela| G[Captura + Tesseract OCR] --> F
  F --> H[edge-tts] --> I[Alto-falante]
```

## Limitações conhecidas
- O comando de agendar compromisso toca o áudio de confirmação e imprime uma mensagem de integração com n8n, mas o envio para um webhook ainda não está implementado no código.
- A "visão" atual é OCR de texto na tela. Existe uma função de captura de tela em base64, mas ela não é usada, e o comando "debugar visualmente" ainda é um esqueleto.
- Feito para Windows: usa o caminho padrão do Tesseract (`C:\Program Files\Tesseract-OCR\tesseract.exe`) e o comando `shutdown`.

## Tecnologias
| Camada | Ferramentas |
| --- | --- |
| Linguagem | Python (asyncio) |
| IA | Groq API, Llama 3.3 70B |
| Voz | SpeechRecognition (entrada), edge-tts (saída), pygame (áudio) |
| Visão | Pillow, pytesseract (Tesseract OCR) |
| Automação | PyAutoGUI, PyGetWindow, PyWhatKit |
| Busca na web | Tavily API |

## Como rodar
Pré-requisitos: Windows, Python, [Tesseract OCR](https://github.com/UB-Mannheim/tesseract/wiki) instalado no caminho padrão e um microfone.

```bash
git clone https://github.com/matheuscassiano07/jarvis.git
cd jarvis
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Copie o `.env.example` para `.env` e preencha as suas chaves (obrigatórias, o programa encerra sem elas):

```env
GROQ_API_KEY=sua_chave
TAVILY_API_KEY=sua_chave
```

Depois execute:

```bash
python agent.py
```

O `requirements.txt` é um `pip freeze` completo do ambiente do autor, com bibliotecas que o `agent.py` não usa. Se a instalação der conflito, instale só o que o código importa: `requests SpeechRecognition pywhatkit pyautogui edge-tts pygame groq python-dotenv pillow pytesseract opencv-python numpy pygetwindow pywebview PyAudio`.

## Estrutura
```
jarvis/
├── agent.py           # loop principal, comandos, voz, OCR e chamadas à API
├── assets/            # áudios fixos das respostas (mp3)
└── requirements.txt
```

---
<sub>Feito por <a href="https://github.com/matheuscassiano07">Matheus Cassiano</a> · <a href="https://linkedin.com/in/matheus-cassiano-">LinkedIn</a></sub>
