# 🟢 Módulo 5 — Node.js

JavaScript no servidor: módulos, npm, arquivos, servidor HTTP e uma API REST com Express e Sequelize.

| Aula | Tema | Arquivos |
|---|---|---|
| 1 | Introdução ao Node.js, módulos e npm; servidor HTTP e leitura de arquivos | [Aula 1.md](Aula%201.md) · [http.js](AULA%201/http.js) · [arquivos.js](AULA%201/arquivos.js) |
| 2 | API REST de livros com Express + Sequelize + PostgreSQL | [livros/](Aula%202/livros) |

A API de livros segue a organização em camadas usada também no [MyFinance](../../Projetos/MyFinance):

```
src/
├── config/        conexão com o banco
├── models/        tabelas do banco (Sequelize)
├── routes/        rotas / URLs
├── controllers/   lógica de cada operação
└── server.js      inicia o servidor
```

[⬅️ Voltar para o início](../../README.md)
