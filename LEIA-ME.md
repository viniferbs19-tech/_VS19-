# VS19 como app instalável (PWA) — passo a passo

## O que tem nesta pasta
- `index.html` — o app (versão limpa, sem dívidas nem dados pessoais)
- `manifest.webmanifest` — nome, cores e ícones do app
- `sw.js` — faz o app abrir mesmo sem internet
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` — ícones com o seu V

O app que você já usa **não é alterado**. Esta é uma cópia separada.

## 1) Antes de tudo: faça o backup do app atual
1. Abra o app atual, vá ao **Painel** e toque em **Gerar backup**.
2. Copie todo o texto e cole numa nota (por exemplo, mande para você mesmo no WhatsApp).
   - Se o visionboard tiver fotos, o texto fica bem grande. É normal.

## 2) Colocar no ar de graça (GitHub Pages, pelo celular)
1. Crie uma conta grátis em github.com.
2. Toque em **+** > **New repository**. Nome: `vs19`. Marque **Public**. Toque em **Create repository**.
3. Descompacte o ZIP no celular. No repositório, toque em **Add file** > **Upload files** e envie os 6 arquivos. Toque em **Commit changes**.
4. Vá em **Settings** > **Pages**. Em *Build and deployment*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e toque em **Save**.
5. Espere de 1 a 3 minutos. O endereço aparece no topo da página, parecido com `https://SEUUSUARIO.github.io/vs19/`.
6. Abra esse endereço no Chrome. No menu (⋮) escolha **Instalar app** ou **Adicionar à tela inicial**.
   - No iPhone (Safari): botão de compartilhar > **Adicionar à Tela de Início**.

## 3) Trazer os seus dados
1. Abra o app novo e vá ao **Painel**.
2. Cole o texto do backup na caixa e toque em **Restaurar**.

## Privacidade
- Esta versão é **limpa**: não tem dívidas, nomes, ficha nem metas pessoais.
- O que você escreve fica **só no seu aparelho**. Nada vai para o GitHub.
- Qualquer pessoa que tiver o link vê o app **vazio**. Não divulgue o endereço se não quiser.
- Se você limpar os dados do navegador ou desinstalar o app, os dados somem. Faça o backup de vez em quando.

## Atualizações futuras
Quando eu fizer uma versão nova, é só enviar o novo `index.html` (mesmo nome) pelo **Add file** > **Upload files**, e o GitHub substitui o antigo. Depois recarregue o app.

## Se der problema
- **Página 404:** espere alguns minutos e confira se o arquivo se chama exatamente `index.html`, em minúsculas, na raiz do repositório.
- **Não aparece "Instalar app":** abra o endereço pelo Chrome (https) e recarregue a página uma vez.
- **Ícone antigo:** desinstale e instale de novo.

## Alternativas (mais fáceis no computador)
Netlify Drop e Cloudflare Pages também publicam de graça: basta arrastar a pasta com os arquivos.
