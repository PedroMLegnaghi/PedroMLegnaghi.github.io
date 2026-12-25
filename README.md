# Nossa viagem ao Rio

Site do roteiro, em um único arquivo (`index.html`).

## Publicar no GitHub Pages

1. Envie `index.html`, `robots.txt`, `.nojekyll` e a pasta `fotos` para a raiz do repositório.
2. Abra Settings > Pages.
3. Em Source, escolha "Deploy from a branch". Selecione `main` e a pasta `/ (root)` e salve.
4. O endereço aparece na mesma tela depois de alguns minutos.

## Ajustes, no começo do script de `index.html`

- `ENDERECO`: vazio de propósito. O que for escrito ali fica visível para qualquer pessoa se o repositório ou o site for público.
- `CHAVE_MAPS`: opcional, para usar a Maps Embed API oficial do Google.
- `CREDITOS`: autor e licença das fotos colocadas na pasta `fotos`.

## Fotos

O site procura primeiro em `fotos/`. Se o arquivo não existir, usa a foto principal do artigo da Wikipédia, com autor e licença. Se isso falhar, mostra a ilustração.
