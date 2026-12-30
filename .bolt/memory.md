# Project memory

## Product intent & audience

- **Refrescaê**: loja virtual de açaí (delivery), importada do GitHub.
- Funcionalidades principais (protegidas): catálogo com fotos, complementos do açaí, carrinho, checkout e envio de pedidos via WhatsApp.
- Catálogo inclui açaí (em tamanhos), limonadas e chá.
- Usuário se comunica em português (Brasil).

## Brand personality & voice

- Identidade visual: preto, branco e verde-limão; deve ser preservada sem alterações.

## Visual design & UX direction

- Aplicação estática em HTML/CSS/JS puro: todo o código (estilos, produtos, carrinho, checkout, integração WhatsApp) em um único `index.html` na raiz.
- Imagens de produtos em `public/` (caminhos corrigidos; antes apontavam para `assets/` inexistente).
- Personalização do açaí: modal aberto ao tocar em "Adicionar" — tamanho, complementos grátis e pagos, total em tempo real, opções bloqueadas ao atingir limite; botão "Editar" reabre com escolhas marcadas.

## Decisions, constraints & rationale

- Regras rígidas: não recriar a loja, não apagar arquivos, não alterar layout/identidade/funcionalidades, não mudar preços ou taxas de entrega; apenas correções mínimas.
- Projeto permanece HTML/CSS/JS estático — não converter para framework. `package.json` criado com Vite apenas para pré-visualização (faltava originalmente; só havia `package-lock.json` vazio, causa do `npm error enoent`).
- Complementos: 6 grátis (leite em pó, disquete, cereal ball, paçoca, granulado preto, creme de ninho), máximo 3 grátis; adicional pago creme de avelã R$ 1,00 (já cadastrado, não inventar opções); item entra no carrinho só após confirmar; complementos aparecem no carrinho, resumo e WhatsApp.
- Taxa de entrega (implementada nesta sessão): existia apenas como texto informativo (até 3 km R$ 3,00; 5–8 km R$ 5,00) sem cálculo. Adicionado campo "Distância de entrega (km)" no checkout; carrinho exibe subtotal, taxa em linha separada e total (subtotal + adicionais + taxa), sem duplicação em re-render/finalização. Retirada = isenta. Distância fora das faixas ou não informada = "a combinar" e finalização bloqueada. WhatsApp inclui taxa com distância e total. Validação: 17 testes automatizados (mocks no teste, não no código) cobrindo faixas, isenção, bloqueio e mensagem — todos aprovados; moeda usa espaço não separável (normalizar em testes).
- Não é possível interagir com a pré-visualização diretamente — validação de UI depende de confirmação do usuário.

## Open questions & assumptions

- Número do WhatsApp possivelmente fixo/hardcodado no `index.html` — confirmar antes de qualquer mudança.
- Deploy em produção não abordado; projeto deliberadamente não publicado (instrução do usuário).
- Usuário ainda não confirmou visualmente o modal de complementos nem o novo fluxo de taxa de entrega na pré-visualização.