# Portfólio pessoal

O portfólio em português abre em `index.html`. O currículo em inglês está em `en/index.html`. As duas páginas usam Bootstrap.

## Rodar localmente

Use Node.js 20.19 ou superior na série 20, ou Node.js 22.12 ou superior. Abra o terminal na raiz da pasta `Portifolio-pessoal` e rode:

```powershell
npm ci
npm run dev
```

Use `npm ci` na primeira vez ou quando as dependências mudarem. Nas próximas vezes, rode `npm run dev`.

- [localhost:5173](http://localhost:5173/) abre o portfólio em português.
- [localhost:5173/en/](http://localhost:5173/en/) abre o currículo em inglês.

Se a porta estiver ocupada, use o endereço mostrado no terminal. Pressione Ctrl+C para encerrar o servidor. O Bootstrap e os ícones carregam pela internet.

## Atualizar os currículos

Substitua os PDFs em `assets/curriculos/` mantendo os nomes `curriculo-pt-br.pdf` e `curriculo-en.pdf`. O botão de cada página baixa o PDF correspondente.
