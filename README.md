# Carl Tênis — página da loja

Página de vendas da **Carl Tênis**: tênis masculino, feminino e infantil à pronta entrega.
Qualidade, Estilo e o Melhor Preço!

O cliente escolhe o modelo e o tamanho, monta a lista em "Minha escolha", escolhe
entrega ou retirada, preenche o nome (e o endereço, na entrega) e envia em dois
passos: **1 · Enviar pedido** abre direto na conversa do WhatsApp da Carl Tênis
(92 98421-8076) com o texto pronto — código destacado, marca, tamanho, quantidade,
forma de recebimento, total, nome e endereço; **2 · Enviar a foto do tênis**
compartilha a foto do modelo escolhido para ele mandar na mesma conversa em
seguida. Se o compartilhamento com foto não estiver disponível no navegador
(ex.: navegador embutido do Instagram), a página avisa e oferece baixar a foto
para anexar na conversa.

- Dinheiro ou Pix: R$ 80,00 · Cartão até 2x sem juros: R$ 85,00
- Entrega: taxa fixa de R$ 10,00 por pedido · Retirada: sem taxa
- Pedidos: [WhatsApp 92 98421-8076](https://wa.me/5592984218076)
- [Grupo oficial no WhatsApp](https://chat.whatsapp.com/IaRVTFDFyW8C4aBhVfEp5R)

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `index.html` | A página inteira (visual e funcionamento) |
| `dados.js` | Catálogo: código, categoria, marca, modelo e tamanhos de cada tênis |
| `imagens-01.js` a `imagens-09.js` | Fotos dos modelos e logo embutidas em base64 (divididas em partes) |

É um site estático (HTML/CSS/JS puro), sem dependências: basta abrir o `index.html`
no navegador.

## Como atualizar

- **Estoque / tamanhos**: em `dados.js`, ajuste a lista `tamanhos` do modelo
  (ex.: vendeu o 41 do M-01 → tire o `41` da lista dele). Para tirar um modelo
  da página, apague o bloco dele.
- **Preços e taxa de entrega**: no começo do script em `index.html`, nas linhas
  `PRECO_PIX`, `PRECO_CARTAO` e `TAXA_ENTREGA` (e nos textos de preço do topo).
- **Foto nova**: substitua a foto do modelo no arquivo `imagens-*.js` correspondente por outra imagem em
  base64 (data URI), mantendo o código do modelo como chave.

Depois de editar, faça commit e push para a branch `main` — o GitHub Pages
atualiza a página publicada automaticamente.

## Como ativar o GitHub Pages

1. Abra o repositório no GitHub e vá em **Settings** (Configurações).
2. No menu lateral, clique em **Pages**.
3. Em **Build and deployment → Source**, escolha **Deploy from a branch**.
4. Em **Branch**, selecione **`main`** e a pasta **`/ (root)`**, e clique em **Save**.
5. Aguarde alguns minutos: a página fica no ar em
   `https://carlosezequielsouzasilva25-wq.github.io/carl-tenis/`
