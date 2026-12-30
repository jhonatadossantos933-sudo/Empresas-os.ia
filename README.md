# EMPRESA OS — v0.4.1

## Arquivos
- `index.html`: interface web.
- `style.css`: estilos.
- `script.js`: conversa e chamada ao backend.
- `api/chat.js`: função serverless que chama a OpenAI Responses API.
- `package.json`: SDK oficial da OpenAI.
- `.gitignore`: exclui segredos e arquivos locais.

## Publicação GitHub + Vercel
1. Envie o conteúdo desta pasta para a raiz do repositório.
2. Importe o repositório na Vercel. Framework Preset: Other; Root Directory: `./`.
3. Em Settings > Environment Variables, adicione `OPENAI_API_KEY` com a chave secreta.
4. Opcional: `OPENAI_MODEL` com um modelo habilitado na sua conta. Padrão: `gpt-6-luna`.
5. Faça Deploy. Se alterar variáveis, faça novo deploy.

## Segurança
- Nunca coloque a chave no HTML, `script.js`, GitHub ou conversa.
- Não crie `.env` com a chave para enviar ao repositório.
- O histórico fica somente no navegador. Ainda não existe banco de dados multiusuário.
- Esta versão não tem login nem limite de requisições. Não divulgue publicamente nem use com dados confidenciais antes de implementar esses controles.
- A API pode gerar cobrança separada da assinatura ChatGPT. Configure limites de uso no painel da OpenAI.
