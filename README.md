# EMPRESA OS — Protótipo 0.2

## O que esta versão faz
- Interface web responsiva.
- Envia as últimas mensagens para `/api/chat`.
- Usa a OpenAI Responses API no backend.
- Mantém um histórico local no navegador.

## Estrutura
- `index.html`, `style.css`, `script.js`: interface.
- `api/chat.js`: função backend que chama a OpenAI.
- `package.json`: dependência do SDK oficial.

## Publicação
1. Crie um repositório GitHub e envie todos os arquivos desta pasta.
2. Importe o repositório na Vercel.
3. Em Project Settings > Environment Variables, crie:
   - `OPENAI_API_KEY`: sua chave secreta da OpenAI.
   - `OPENAI_MODEL`: modelo habilitado no seu projeto da OpenAI (opcional).
4. Faça um novo deploy após salvar as variáveis.

## Segurança
- Nunca coloque a chave em `script.js`, `index.html`, no GitHub ou em mensagens públicas.
- Não envie a chave ao ChatGPT.
- Antes de disponibilizar a aplicação publicamente, implemente autenticação, limitação de requisições e controles de uso. Esta versão ainda não tem proteção contra abuso de endpoint.
- Histórico atual fica somente no navegador e não é um banco de dados empresarial.

## Observação sobre modelo
O valor padrão está configurado como `gpt-6.3-astra`. Se esse modelo não estiver habilitado para sua conta de API, defina `OPENAI_MODEL` na Vercel para um modelo ao qual seu projeto tenha acesso.
