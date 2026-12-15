# Painel de controle — Alianças de Moedas Antigas

Painel para alterar **qualquer informação da landing page** pelo celular, sem mexer em código: textos, WhatsApp, preços, modelos e fotos.

## Como funciona (resumo)

- O site passou a ler as informações de um arquivo chamado **`dados.json`** (textos, WhatsApp e os 116 modelos).
- O **`admin.html`** é a tela do painel. Ele mostra esses dados em formulários simples.
- Ao tocar em **“Salvar e publicar”**, o painel grava o `dados.json` atualizado no GitHub (repositório `Damacena13/aliancas-moedas-antigas`) e o **Render republica o site sozinho em poucos minutos**.
- Se o `dados.json` falhar por algum motivo, a página usa uma cópia dos dados embutida nela mesma — o site nunca quebra por causa do painel.

Arquivos que vão para a **raiz do repositório** (junto do `index.html` atual):

| Arquivo | O que é |
|---|---|
| `index.html` | Landing page atualizada (lê o `dados.json`) |
| `dados.json` | Todas as informações editáveis |
| `admin.html` | O painel de controle |

Depois de publicados, o painel fica em: `https://aliancas-moedas-antigas.onrender.com/admin.html`
Salve esse endereço nos favoritos do celular.

## A chave de acesso (token) — criar uma vez só

Para **salvar** alterações, o painel precisa de uma chave do GitHub criada por você. Sem a chave, qualquer pessoa pode abrir a página do painel, mas **ninguém consegue salvar nada** — é a chave que protege o site. A chave fica guardada **só no seu aparelho** (no navegador do celular) e só é enviada para o GitHub.

Passo a passo:

1. Entre no GitHub com a sua conta (Damacena13) e abra **github.com/settings/tokens**
2. Toque em **Generate new token** → **Fine-grained token**.
3. **Token name:** `painel-aliancas`. **Expiration:** a maior validade que aparecer.
4. Em **Repository access**, escolha **Only select repositories** e selecione só **aliancas-moedas-antigas**.
5. Em **Permissions → Repository permissions**, ache **Contents** e escolha **Read and write**. Não mexa em mais nada.
6. Toque em **Generate token** e **copie a chave** (ela só aparece uma vez).
7. Abra o painel, cole a chave no campo da seção 1 e toque em **“Guardar chave neste aparelho”**.
8. Toque em **“Carregar dados do GitHub”** para confirmar que a chave funciona.

Guarde a chave como uma senha: não mande para ninguém. Se trocar de celular, é só colar a chave de novo no aparelho novo (ou criar outra). Para remover do aparelho, use o botão **“Apagar chave”** no painel. Para cancelar a chave de vez, apague-a em github.com/settings/tokens.

## Como usar no dia a dia

1. Abra o painel no celular.
2. Altere o que quiser:
   - **Informações gerais:** WhatsApp, títulos, textos das seções, benefícios, passos e perguntas frequentes.
   - **Modelos e preços:** busque pelo código (ex.: MA-82), mude nome, preço, largura, categoria e selo “Novo”. Preço **0** = “Sob consulta”. Largura **0** = “larguras variadas”.
   - **Foto nova:** no modelo, escolha a imagem da galeria. Ela é enviada para a pasta `assets` com o nome do código (ex.: `assets/MA-82.jpg`).
   - **Modelo novo:** botão “+ Adicionar modelo novo”. **Excluir:** botão “Excluir modelo” (pede confirmação).
3. Toque no botão dourado **“Salvar e publicar”**.
4. Aguarde alguns minutos e abra o site para conferir. Se não mudar, feche e abra a página de novo (o navegador pode guardar a versão antiga por um tempo).

Atenção: os textos que citam a quantidade de modelos (selo “116 modelos…”, título do catálogo etc.) são textos editáveis na seção 2. Se você adicionar ou excluir modelos, ajuste esses números lá também.

## Se der erro

- **“A chave não foi aceita”** — a chave venceu ou foi copiada incompleta. Crie uma nova (passos acima) e cole de novo.
- **“O GitHub recusou / sem permissão”** — a chave foi criada sem acesso a este repositório ou sem **Contents: Read and write**. Crie outra seguindo os passos.
- **“Os dados foram alterados em outro lugar”** — alguém salvou enquanto você editava. O painel recarrega a versão mais nova para não sobrescrever nada; refaça sua alteração e salve de novo.
- **Foto não envia** — tente uma foto JPG ou PNG da galeria; alguns formatos (como HEIC de iPhone) podem não abrir em todos os aparelhos.
- **Salvou, mas o site não mudou** — espere 2–5 minutos (tempo do Render republicar) e recarregue a página do site. Persistindo, confira no painel do Render se a publicação terminou sem erro.

Em qualquer erro ao salvar, **nada é alterado no site** — a versão anterior continua no ar.
