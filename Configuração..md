# Configuração do projeto

Para executar este projeto, é necessário ter o Node.js, NPM ou Yarn instalados em seu computador, bem como ter clonado o projeto anteriormente. Não abordaremos como instalar o Node.js nem como clonar repositórios do GitHub aqui.

Além disso, será necessário ter o PostgreSQL ou o MongoDB instalados para servir como banco de dados

## Passo 1: Instalar Dependências.

Execute no seu terminal, dentro da pasta do projeto:

```bash
npm install
```

ou

```bash
yarn add
```

## Passo 2: Configurando banco de dados SQL.

#### Passo 2.1: Instalar o pgAdmin.

Se você ainda não tiver o pgAdmin instalado, você pode baixá-lo e instalá-lo a partir do
[site oficial do pgAdmin](https://www.pgadmin.org/).

Após a instalação, abra o pgAdmin e conecte-se ao seu servidor PostgreSQL.

#### Passo 2.2: Criar um Banco de Dados (opcional).

Se você ainda não tiver um banco de dados criado, você pode criar um no pgAdmin.

1. No painel de navegação do pgAdmin, clique com o botão direito do mouse em "Databases" e selecione "Create > Database".

2. Na janela de criação de banco de dados, insira o nome do banco de dados e clique em "Save".

#### Passo 2.3: Subir o Dump.

Agora, vamos subir o arquivo de dump no banco de dados usando o pgAdmin.

1. No painel de navegação do pgAdmin, clique com o botão direito do mouse no banco de dados em que você deseja carregar o dump e selecione "Restore...".

2. Na janela de restauração, selecione a opção "Filename" e clique em "..." .

3. Selecione o arquivo `pokedexDatabase.sql` dentro do projeto clonado.

4. Certifique-se de que a seção "Options" esteja configurada corretamente. Normalmente, você não precisará ajustar nada aqui.

5. Clique em "Restore" para iniciar o processo de restauração.

6. Se necessário, insira a senha do usuário PostgreSQL e clique em "OK".
 


#### Passo 2.4: Verificar os Dados.

Após a conclusão do processo, você pode verificar se os dados foram carregados corretamente.

1. Abra uma consulta SQL no pgAdmin clicando com o botão direito do mouse no banco de dados e selecionando "Query Tool".

2. Execute consultas SQL para verificar se os dados foram carregados corretamente.