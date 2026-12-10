# VidFlow

O VidFlow é uma plataforma de compartilhamento de vídeos desenvolvida para praticar o consumo de APIs e organizar uma interface responsiva.

![Captura de tela do Vidflow.](./vidflow.png)

## Sobre o projeto

Esta versão do VidFlow reúne uma interface pronta e a integração com uma API local de vídeos. A partir daqui, o projeto será evoluído com novas funcionalidades e melhorias de estrutura e qualidade de código.

## Funcionalidades

- Listagem de vídeos
- Busca por título
- Consumo de dados por API
- Estrutura preparada para evolução do front-end

## Tecnologias

- HTML
- CSS
- JavaScript
- Node.js
- npm
- JSON Server
- ESLint
- Prettier

## Interface

O protótipo original está disponível no [Figma](https://www.figma.com/file/a0crwitCtGmNIQW0RVIs5H/VidFlow-%7C-Curso-Js---Consumindo-dados-de-uma-API?node-id=0%3A1&mode=dev).

## Como executar

Pré-requisitos:

- [Node.js](https://nodejs.org/)
- [JSON Server](https://www.npmjs.com/package/json-server)

Instale o JSON Server:

```bash
npm install -g json-server@0.17.4
```

Inicie a API local:

```bash
json-server --watch backend/videos.json
```

Abra o arquivo `index.html` no navegador para acessar o projeto.

## Próximos passos

- Migrar a aplicação para o Vite
- Adicionar Axios para as requisições
- Melhorar a organização dos componentes e módulos
- Evoluir os testes e a qualidade do código
