# Project memory

## Product intent & audience

- **Refrescaê**: loja virtual de açaí (delivery), importada do GitHub.
- Funcionalidades principais (protegidas): catálogo de produtos com fotos, complementos do açaí, carrinho, checkout e envio de pedidos via WhatsApp.
- Usuário se comunica em português (Brasil).

## Brand personality & voice

- Identidade visual existente não detalhada; usuário exige que layout e identidade sejam preservados sem alterações.

## Visual design & UX direction

- Aplicação estática em HTML/CSS/JS puro: todo o código (estilos, produtos, carrinho, checkout, integração WhatsApp) vive em um único `index.html` na raiz.
- Imagens de produtos (5 fotos) originalmente na raiz; movidas para `public/` com caminhos no código corrigidos (antes apontavam para `assets/` inexistente).

## Decisions, constraints & rationale

- Regras do usuário (rígidas): não recriar a loja, não apagar arquivos, não alterar layout/identidade/funcionalidades, não mudar preços ou taxas de entrega; apenas correções mínimas para rodar.
- Projeto deve permanecer HTML/CSS/JS estático — não converter para framework.
- `npm error enoent` original: faltava `package.json` (só havia `package-lock.json` vazio).
- Correções feitas: criado `package.json` com Vite apenas como servidor de arquivos estáticos para a pré-visualização; corrigidos os caminhos das imagens; fotos organizadas em `public/` para inclusão no build.
- Build de teste validado com sucesso (imagens incluídas, sem erros).

## Open questions & assumptions

- Não se sabe se a integração WhatsApp usa número fixo hardcodado no `index.html` — confirmar com usuário antes de qualquer mudança.
- Deploy em produção ainda não abordado (Vite configurado apenas para pré-visualização).