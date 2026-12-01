# Assistente de Minutas

Painel web e serviço de integração para um assistente que ajuda a redigir minutas de decisões judiciais. O usuário abre um caso, escolhe um modelo (decisão interlocutória, recurso, sentença) e edita a minuta; o atendimento também pode chegar pelo WhatsApp.

> Projeto em andamento. Os dados das telas são fictícios e a integração com os serviços de IA ainda está sendo ligada.

## Arquitetura

```mermaid
flowchart LR
  subgraph Web["web/ (React 19 + Vite)"]
    Pages["Páginas<br/>Início · Casos · Minuta · Modelos<br/>Usuários · Treinamento · Uso · Configurações"]
    Lib["lib/ (regras sem React)<br/>minuta.js · perfis.js"]
    Pages --> Lib
  end

  WA[WhatsApp<br/>Evolution API] -->|"POST /webhook/whatsapp/{segredo}"| Server
  subgraph Backend["src/ (Node 20, sem framework)"]
    Server[server.js<br/>webhook HTTP]
    Channel["channels/whatsapp.js<br/>parse + envio"]
    Clients["clients/<br/>http.js · service.js"]
    Config[config.js<br/>env obrigatório, segredos mascarados]
    Server --> Channel
    Channel -->|responder injetado| AI[(Serviços de IA na VPS)]
    Clients -->|Basic Auth + timeout| AI
    Config --> Clients
  end

  Web -. "API (próxima etapa)" .-> Backend
```

## Decisões de projeto

- **Regras de negócio fora dos componentes.** `web/src/lib/minuta.js` (status, texto inicial, inserção do pedido antes do dispositivo) e `perfis.js` (quem vê qual tela) são funções puras, testadas sem montar React.
- **Permissão no menu não é segurança.** `perfis.js` só organiza a navegação; o próprio código registra que a API precisa checar o perfil em cada chamada.
- **Dependências injetadas.** `fetch` e a função que gera a resposta (`responder`) entram por parâmetro. Os testes do backend rodam sem rede, com conexão simulada.
- **Segredos só por ambiente.** `config.js` falha cedo com o nome da variável que falta, nunca com o valor; o log da configuração mostra senhas como `***`; nada de senha em URL.
- **Webhook com segredo no caminho.** Requisição com segredo errado recebe 404, não 401, para não confirmar que a rota existe.
- **Filtro de mensagens.** Só conversa individual, de outra pessoa e com texto vira resposta. Grupos, mensagens do próprio número e eventos sem texto são ignorados.
- **Timeouts em toda chamada externa** com `AbortController`.
- **Deploy em dois estágios.** O Dockerfile builda o painel com Node e serve o estático com nginx (com fallback de SPA). O build não precisa de segredo.

## Stack

Node.js 20 (ESM, `node:test`) · React 19 · Vite · Vitest + Testing Library · oxlint · Docker · nginx · Evolution API (WhatsApp)

## Como rodar

```bash
# backend: checagem de configuração e conectividade
cp .env.example .env   # preencha as variáveis
npm start
npm test               # não acessa a rede

# painel
cd web
npm install
npm run dev
npm test

# painel em container
docker build -t assistente-minutas .
docker run -p 8080:80 assistente-minutas
```

## Status

- Pronto: painel com perfis (administrador e usuário), editor de minuta com modelos, webhook do WhatsApp com testes, cliente HTTP dos serviços com checagem de conexão.
- Próximo: ligar o painel à API, confirmar as rotas de conversa dos serviços de IA e validar o evento do webhook numa instância real.

> A Evolution API é licenciada sob Apache 2.0 com condições: uso comercial é permitido desde que o sistema avise que ela está em uso.

---

Criado por Elder Marx
