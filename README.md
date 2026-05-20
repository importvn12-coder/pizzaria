# Bella Pizza - GitHub Pages

Esta pasta contém a versão estática do site Bella Pizza para publicar no GitHub Pages.

## Arquivo principal

```txt
index.html
```

## Como publicar

1. Crie um repositório no GitHub.
2. Envie o arquivo `index.html` desta pasta para o repositório.
3. No GitHub, vá em `Settings > Pages`.
4. Em `Build and deployment`, selecione:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. Salve e aguarde o GitHub gerar o link.

O link ficará parecido com:

```txt
https://seu-usuario.github.io/nome-do-repositorio/
```

## Observação

GitHub Pages não roda backend Node.js. Por isso esta versão é estática: cardápio, carrinho e WhatsApp funcionam no navegador. O painel admin real com API protegida continua na versão completa em `frontend/` e `backend/`.
