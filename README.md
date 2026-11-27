# 🍲 Cardápio Online • Dona Marmita (Astro + Tailwind CSS)

Cardápio digital ultra-rápido (< 0.3s), 100% responsivo para smartphones e otimizado para link da Bio do Instagram e envio direto no WhatsApp.

## 🚀 Características Técnicas
- **Tecnologia:** Astro + Tailwind CSS.
- **Arquitetura:** Geração Estática (*Zero-JS overhead*) — o celular do cliente não baixa bibliotecas pesadas, abrindo de forma instantânea.
- **Custo:** **R$ 0,00** (GitHub Pages ou Cloudflare Pages).
- **Integração:** Banco de dados SQLite oficial (`dona_marmita.db`).
- **Ações Rápidas:**
  - Busca instantânea de itens em tempo real.
  - Abas deslizantes de categorias com contagem de itens.
  - Botão de pedido direto para o WhatsApp com mensagem formatada do prato escolhido.
  - Botão de retorno suave ao topo e indicador de status "Aberto".

---

## 🛠️ Como Atualizar o Cardápio

Quando alterar qualquer preço, prato ou categoria no sistema do restaurante, basta rodar:

```bash
python sincronizar_cardapio_astro.py
```

Esse comando lê o banco de dados oficial, atualiza o arquivo `cardapio.json` e recompila a página em `dist/index.html`.

---

## 🌐 Como Publicar Gratuitamente no GitHub Pages

1. Crie um repositório no seu GitHub (exemplo: `cardapio-dona-marmita`).
2. Suba o conteúdo desta pasta.
3. No GitHub, vá em **Settings** -> **Pages** -> **Source**: escolha **GitHub Actions**.
4. O GitHub Actions irá publicar seu cardápio automaticamente no link:
   `https://seu-usuario.github.io/cardapio-dona-marmita/`
5. Adicione este link na **Bio do Instagram** e nas **Mensagens Automáticas do WhatsApp**!
