# Apoio AV · Salas

Checklist de abertura e fechamento de salas (Apoio Audiovisual · Cruzeiro do Sul).
App de arquivo único (`index.html`), instalável como PWA e com funcionamento offline.

## Publicar no GitHub Pages
Settings → Pages → Source: *Deploy from a branch* → `main` / `(root)`.
Endereço: `https://pierceagartha.github.io/apoio-av/`

## Instalar no celular
- **Android (Chrome):** menu ⋮ → *Instalar app* / *Adicionar à tela inicial*.
- **iPhone (Safari):** Compartilhar → *Adicionar à Tela de Início*.

## Dados
Contas e histórico ficam salvos **no próprio aparelho** (localStorage). Para trocar de celular, use
*Histórico → Exportar JSON* no aparelho antigo e *Importar JSON* no novo.

## Atualizar o app
Depois de alterar o `index.html`, aumente o número em `const V = "apoio-av-v1"` no `sw.js`
(v2, v3…) para o celular baixar a versão nova.
