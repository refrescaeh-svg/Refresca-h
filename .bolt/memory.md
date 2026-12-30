# Project memory

## Product intent & audience

- **Refrescaê**: loja virtual de açaí (delivery), importada do GitHub.
- Funcionalidades principais (protegidas): catálogo de produtos com fotos, complementos do açaí, carrinho, checkout e envio de pedidos via WhatsApp.
- Catálogo inclui açaí (em tamanhos), limonadas e chá.
- Usuário se comunica em português (Brasil).

## Brand personality & voice

- Identidade visual: preto, branco e verde-limão; deve ser preservada sem alterações.

## Visual design & UX direction

- Aplicação estática em HTML/CSS/JS puro: todo o código (estilos, produtos, carrinho, checkout, integração WhatsApp) vive em um único `index.html` na raiz.
- Imagens de produtos (5 fotos) em `public/` com caminhos no código corrigidos (antes apontavam para `assets/` inexistente).
- Personalização do açaí: modal/janela de personalização aberta ao tocar em "Adicionar", mostrando tamanho escolhido, complementos grátis e pagos, com total atualizando em tempo real e opções visualmente bloqueadas ao atingir o limite.

## Decisions, constraints & rationale

- Regras do usuário (rígidas): não recriar a loja, não apagar arquivos, não alterar layout/identidade/funcionalidades de outros produtos, não mudar preços ou taxas de entrega; apenas correções mínimas.
- Projeto deve permanecer HTML/CSS/JS estático — não converter para framework.
- `npm error enoent` original: faltava `package.json` (só havia `package-lock.json` vazio). Criado `package.json` com Vite apenas como servidor estático para pré-visualização.
- Correções feitas: caminhos das imagens corrigidos; fotos em `public/` para inclusão no build. Build de teste validado.
- Funcionalidade de complementos do açaí corrigida: modal de personalização ao "Adicionar"; 6 complementos grátis (leite em pó, disquete, cereal ball, paçoca, granulado preto, creme de ninho), máximo 3 grátis (seleção de extras bloqueada ao atingir limite); adicional pago mantido conforme já cadastrado no projeto (creme de avelã) por R$ 1,00, sem inventar opções; item só entra no carrinho após confirmar personalização; complementos exibidos no carrinho, resumo e mensagem do WhatsApp; botão "Editar" por item reabre o modal com escolhas marcadas.
- Não é possível interagir com a pré-visualização diretamente — validação de UI depende de confirmação do usuário.

## Open questions & assumptions

- Integração WhatsApp: número fixo possivelmente hardcodado no `index.html` — confirmar com usuário antes de qualquer mudança.
- Deploy em produção ainda não abordado (Vite configurado apenas para pré-visualização).
- Usuário ainda não confirmou visualmente o funcionamento do modal de complementos na pré-visualização.