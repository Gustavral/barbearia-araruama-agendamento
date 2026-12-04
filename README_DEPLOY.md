# Barbearia Araruama — Deploy do site no Render (link limpo)

Site da amostra gratuita da Barbearia Araruama, versão atual:
visual refeito com cara profissional, fotos da galeria sem corte,
Vinicius Roberto e Ryan, terça a sábado 9h–19h, e botão
"Enviar agendamento no WhatsApp" para o número de Gustavo
+55 (22) 98154-8592.

Arquivo principal: `index.html` (850 KB, único arquivo, com as
7 imagens embutidas). Não depende de servidor, banco de dados
ou variável de ambiente. Só usa Google Fonts (Oswald e Archivo)
e links para wa.me e Google Maps.

Objetivo: um link limpo tipo `https://barbearia-araruama-agendamento.onrender.com`
que abre direto no WhatsApp e no Instagram, sem pedir cadastro
ou login e sem precisar abrir no navegador externo.

---

## Opção A — pelo painel do Render (recomendada, mais simples)

É o mesmo caminho que o Gustavo já usou para o bot, só que
aqui é Static Site, não Web Service.

### 1. Criar o repositório no GitHub
1. No GitHub, clique em **New repository**.
2. Nome sugerido: `barbearia-araruama-agendamento`
3. Deixe **Public** (o Render precisa ler o repositório).
4. Clique em **Create repository**.
5. Na página do repositório novo, clique em **uploading an existing file**.
6. Envie os 3 arquivos desta pasta:
   - `index.html`
   - `render.yaml`
   - `README_DEPLOY.md` (opcional)
7. Clique em **Commit changes**.

### 2. Criar o Static Site no Render
1. Entre em https://dashboard.render.com (mesma conta do bot).
2. Clique em **New +** > **Static Site**.
3. Conecte / selecione o repositório `barbearia-araruama-agendamento`.
4. Preencha:
   - **Name:** `barbearia-araruama-agendamento`
   - **Branch:** `main`
   - **Build Command:** deixe em branco (ou `echo "site estatico - sem build"`)
   - **Publish Directory:** `.` (um ponto — a raiz, onde está o `index.html`)
5. Clique em **Create Static Site**.
6. Aguarde o deploy ficar **Live**.

### 3. Pegar o link final
- O Render mostra o link no topo da página do serviço.
- Ele será algo como:
  `https://barbearia-araruama-agendamento.onrender.com`
- **Não invente o link antes de criar o serviço**: o Render pode
  acrescentar um sufixo se o nome já estiver em uso. Use exatamente
  o link que o Render mostrar depois do deploy.
- Teste o link:
  1. Abra no Chrome do celular.
  2. Mande para você mesmo no WhatsApp e toque no link
     (tem que abrir dentro do WhatsApp, sem pedir cadastro).
  3. Faça um agendamento de teste e toque em
     "Enviar agendamento no WhatsApp" — tem que abrir o WhatsApp
     com a mensagem pronta para +55 (22) 98154-8592.

## Opção B — pelo Blueprint (como foi feito com o bot)

1. Suba os mesmos arquivos no GitHub (passo 1 acima).
2. No Render: **New +** > **Blueprint**.
3. Selecione o repositório e o arquivo `render.yaml`.
4. Clique em **Deploy Blueprint** (o botão se chama Deploy Blueprint,
   não "Apply").
5. Aguarde ficar **Live** e copie o link mostrado pelo Render.

## Observações importantes

- **O site estático não dorme.** Diferente do bot, que é um serviço web e dorme no plano gratuito após ~15 min sem acesso, o site estático no Render fica 100% ativo e abre rápido, sem aqueles 30 a 50 segundos de espera. Quem dorme é só o bot — o site, não.
- **O agendamento não é 100% automático nesta versão.** O site é
  estático: ao confirmar, aparece o botão verde
  "Enviar agendamento no WhatsApp" e quem agenda precisa tocar
  nele e apertar enviar. O envio totalmente automático exigiria
  o bot / API da Meta conectado, que está travado na verificação
  da empresa.
- **Não use o link muse.ai para o cliente.** O link público do Muse
  (`muse.ai/s/...`) abre com banner "Cadastre-se" e, dentro do
  WhatsApp/Instagram, a página ficava preta sem carregar.
  O link do Render não tem esse banner.
- Para atualizar o site depois: edite o `index.html` no GitHub
  (ou suba um novo export) e o Render faz o redeploy sozinho.
