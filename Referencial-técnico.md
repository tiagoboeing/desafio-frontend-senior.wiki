## Rotas

O arquivo responsável pelas rotas da aplicação é `app.routes.ts` e encontra-se em `src/app/`

### Estrutura de rotas
- / - `ListagemComponent`
    - /listagem `ListagemComponent`
    - /cadastro `CadastroComponent`
    - /editar/:id `CadastroComponent`
    - /personalizacao `PersonalizacaoComponent`
- ** `NotFoundComponent`

## Dependências

- **[JSON-Server](https://github.com/typicode/json-server)**: fake API para devs frontend, fornece todos os recursos convencionais (GET, POST, PUT, DELETE, etc)
- **[Concurrently](https://www.npmjs.com/package/concurrently)**: automatizar tarefas localmente, evitando diversos terminais. 
- **[Ngx-Currency](https://github.com/nbfontana/ngx-currency)**: máscara para campo monetário, padrão brasileiro 
- **[TextMask](https://github.com/text-mask/text-mask)**: máscaras personalizáveis 

## Concurrently
Automatiza o processo de subir a aplicação localmente, executando vários comandos em um único terminal. Neste caso Concurrently está subindo JSON-Server e posteriormente o servidor de desenvolvimento do Angular. Com apenas um comando: `npm start`

![](http://g.recordit.co/MllvDp8UcY.gif)