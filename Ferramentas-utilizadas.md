## Tutorial de instalação das ferramentas para o backend de PS1

### Instalar Node - v11

Para SO baseado em debian instalador [aqui](https://github.com/nodesource/distributions) e para [outros](https://nodejs.org/en/download/package-manager).<br>
P.s.: Para Windows, recomenda-se o Chocolatey

Depois de instalar verificar a versão: `$ node -v` (saída será algo como `v11.12.0`)

### Instalar Yarn - v1.13

Para Linux instruções no site oficial [aqui](https://yarnpkg.com/pt-BR/docs/install#debian-stable)

Para Windows instruções com o Chocolatey [aqui](https://chocolatey.org/packages/yarn)

### Instalar o Git

Instruções no site oficial [linux](https://git-scm.com/download/linux) [windows](https://git-scm.com/download/win)

### Instalar VsCode

Como editor de texto, sugere-se o Visual Studio Code, além de simples e leve permite configurar o eslint e o prettier, que juntos trabalham com a sintaxe do código e outras configurações, por exemplo: definir o charset padrão (Windows usa um diferente se não me engano), tipo de endline, padrão de tab, aspas simples ou duplas, etc.. Ao salvar o código, os plugins fazem toda as alterações para deixar no padrão, evitando problemas com compatibilidade de diferentes SO's padronizando o código. O prettier também diz quando estamos usando uma sintaxe errada facilitando encontrar alguns erros.

Instalação: https://code.visualstudio.com/

## Client Rest

Para testar as rotas da aplicação são enviadas requisições para nossa API usando o [Insomnia](https://insomnia.rest/download/)

## Adonis

Como no nosso projeto utilizaremos o Adonisjs como framework, precisamos instalá-lo de forma global para que tenhamos acesso aos comandos pelo terminal.

```
npm i -g @adonisjs/cli
```

Obs: Talvez precise permissão.

## Configurações do Visual Studio Code

### EditorConfig

Instalaremos primeiro o EditorConfig para isso basta irmos nas extensões do vscode apertando `ctrl + shift + x` e buscar por Editor Config deve ser o primeiro, com a cara de um ratinho.

```
root = true

[*]
indent_style = space
indent_size = 2
charset = utf-8
trim_trailing_whitespace = true
insert_final_newline = true
```

### ESLint e Prettier

Mesma coisa, ir nas extensões e buscar por ESLint e por Prettier, instalar e reiniciar o Vscode

Sugestão de edição nas configurações do Vscode:

Abrir as configurações com o atalho `ctrl + ,` no canto superior direito vai ter {}, clicar sobre pra abrir as configurações no modo JSON

```
{
  "editor.fontSize": 16,
  "editor.lineHeight": 24,
  "editor.fontFamily": "'Fira code', 'monospace', monospace, 'Droid Sans Fallback'",
  "editor.fontLigatures": true,
  "workbench.iconTheme": "material-icon-theme",
  "editor.formatOnSave": true,
  "editor.rulers": [80, 120],
  "editor.tabSize": 2,
  "editor.renderLineHighlight": "gutter",
  "terminal.integrated.fontSize": 14,
  "emmet.syntaxProfiles": {
    "javascript": "jsx"
  },
  "emmet.includeLanguages": {
    "javascript": "javascripreact"
  },
  "javascript.updateImportsOnFileMove.enabled": "never",
  "breadcrumbs.enabled": true,
  "editor.parameterHints.enabled": false,
  "prettier.eslintIntegration": true,
  "window.zoomLevel": 0,
  "files.associations": {
    "*.html": "html"
  },
  "editor.suggestSelection": "first",
  "vsintellicode.modify.editor.suggestSelection": "automaticallyOverrodeDefaultValue"
}
```

Sugestão de fonte (font fira code com font ligatures): https://github.com/tonsky/FiraCode/wiki

Depois do projeto iniciado
instalar o ESLint no projeto
``npm install -D eslint```
npx eslint --init
selecionar check , find and enforce code style
use a popular style guide
standart
JSON

.eslintRC.json
automaticamente criado

```
{
  "extends: "standard",
  "globals": {
    "use": true
  }
}
```