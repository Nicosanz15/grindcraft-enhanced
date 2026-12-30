# Grindcraft Enhanced 1.3.1

Correção de carregamento das imagens para a versão multilíngue 1.3.

## O que mudou
- Todos os sprites foram incorporados ao `index.html` como dados locais.
- As ferramentas, a árvore, o portal, os itens e os mobs não dependem mais de caminhos relativos para a pasta `assets`.
- A troca de idioma continua funcionando sem recarregar a página.
- A chave de salvamento `grindcraft-enhanced-save-v1` e a preferência de idioma foram mantidas.

## Publicar no GitHub Pages
1. Extraia o ZIP.
2. Envie `index.html` para a raiz do repositório.
3. Pode manter também a pasta `assets` do pacote, mas as imagens exibidas pelo jogo agora estão embutidas no HTML.
4. Em Settings → Pages, selecione Deploy from a branch, `main` e `/(root)`.

## Teste local
Abra `index.html` em um navegador moderno.

GitHub Pages deployment test
