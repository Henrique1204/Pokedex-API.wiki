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

## Passo 3: Configurando banco de dados NoSQL.

Iremos utilizar o mongodb como a base de dados NoSQL, ao escolher essa opção vamos assumir que você já tenha o `Mongodb` e o `Mongo Compass` instalados na sua máquina, além de ter uma experiência com o `MongoDB Atlas`.

#### Passo 3.1: Acessar MongoDB Atlas.

1. Acesse o [site do MongoDB Atlas](https://www.mongodb.com/atlas/database) e clique em "Start Free".

2. Crie uma conta ou logue em uma que já existente.

#### Passo 3.3: Criando projeto.

1.  Na home do Atlas, caso não esteja lá, clique no logo para voltar, vá em `Projects` e clique em `New Project`.

2. Preencha os campos como preferir.

#### Passo 3.2: Criando database e cluster.

1. Dentro do painel de `Data Services`, acesse a opção `Deployment > Database` na barra lateral esquerda.

2. Clique em `Build a database`.

3. Preencha os campos até chegar a parte de autenticação.

4. Preencha o username e senha para garantir a autenticação do seu banco e prossiga.

5. Ao chegar na parte de conexão, copie a string de conexão e prossiga até a conclusão.

#### Passo 3.3: Importando dados.

1. Abra o Mongo Compass.

2. Crie uma nova conexão utilizando a string de conexão obtida dentro do do `Passo 3.2`.

3. Crie um novo banco chamado `Pokedex` e uma coleção chamada `Pokemon`.

4. Acesse a coleção e clique em `ADD DATA`, depois escolha a opção `import JSON or CSV file`.

5. Selecione o arquivo `pokedexDatabase.json` presente na raiz do projeto clonado e prossiga.

## Passo 4: Criação dos environments.

Crie um arquivo `.env` dentro da raiz do projeto clonado e preencha da seguinte forma:

```
DATABASE_URL_POSTGRES=postgres://<usuário para acesso ao banco>:@<host>:<porta>/pokedex/pokemon
DATABASE_URL_MONGODB=<string de conexão gerada dentro de `PASSO 3.2`>
DATABASE_HOSTNAME=<host>
DATABASE_USERNAME=<usuário para acesso ao banco>
DATABASE_PASSWORD=<senha para acesso ao banco>
DATABASE_NAME=pokedex
```