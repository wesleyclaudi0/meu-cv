# Gerador de Currículo

Gerador de currículo em **uma coluna**, otimizado para ATS (Gupy, Kenoby etc.).
Preencha o formulário, veja o currículo ao vivo e baixe em PDF.

- Currículo de uma coluna, sem tabelas nem imagens, com texto selecionável no PDF
- Importar e salvar JSON (aceita também o JSON do gerador original)
- Idiomas com nível
- Nota ATS (estimativa por regras) e compatibilidade com a descrição de uma vaga

Tudo roda no navegador: seus dados ficam só no seu computador (localStorage).

Para usar localmente, abra o `index.html`.

## Análise com IA (opcional)

A pasta `worker/` é um servidor Cloudflare Workers que consulta a Anthropic (Claude Haiku 5.5). A chave fica só no Cloudflare, nunca no site nem no repositório.

Publicar:

    cd worker
    npm install
    npx wrangler login
    npx wrangler deploy
    npx wrangler secret put ANTHROPIC_API_KEY

Depois, coloque o endereço mostrado pelo `deploy` em `URL_IA`, no `index.html`.

Limites diários (em `worker/wrangler.toml`): 5 análises por pessoa e 50 no total.
