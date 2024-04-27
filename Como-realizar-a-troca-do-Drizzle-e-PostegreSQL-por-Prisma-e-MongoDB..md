## Instalando Prisma e Iniciando o Prisma.

Para instalar o `Prisma`, utilize os seguintes comandos:

```bash
yarn add -D prisma
```

```bash
npm i prisma --save-dev
```

Após a instalação, execute os comandos para inicialização do `Prisma`:

```bash
npx prisma
```

```bash
npx prisma init
```

## Configurando e Criando o Schema.

No arquivo `prisma/schema.prisma`, substitua o conteúdo pelo seguinte:

```prisma
model Pokemon {
  id             String   @id @default(auto()) @map("_id") @db.ObjectId
  name           String   @unique
  pokedex_number Int      @unique
  types          String[]
}

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "mongodb"
  url      = env("DATABASE_URL_MONGODB")
}
```

Não esqueça de adicionar a URL do MongoDB dentro do arquivo `.env` na chave `DATABASE_URL_MONGODB`.

## Criando PrismaService

Para criar a classe `PrismaService`, primeiro é necessário gerar o client do Prisma com o seguinte comando:


```bash
npx prisma generate
```

Em seguida, crie o arquivo `src/database/connections/mongodb.service.ts` com o seguinte conteúdo

```ts
import { Injectable, OnModuleInit } from '@nestjs/common';
import { PrismaClient } from '@prisma/client';

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }
}
```

Este é o serviço que deverá ser usado para injeção de dependências quando for ser utilizado o Prisma para acessar o banco de dados.

## Exemplo de uso

No exemplo, utilizamos repositories para implementar o código bruto do `Prisma` para controle do banco de dados.

Precisamos apenas importar o `PrismaService` e o nosso `PokedexMongodbRepositorie` e inseri-los dentro do `providers`, no arquivo `src/controllers/pokedex.module.ts`:

```ts
import { Module } from '@nestjs/common';

import { PokedexRepositorie } from 'src/models/repositories/pokedex.model';

import { PrismaService } from 'src/database/connections/mongodb.service';

import { PokedexMongodbRepositorie } from 'src/repositories/pokedex/mongodb.service';

import { PokedexController } from './pokedex.controller';
import { PokedexService } from './pokedex.service';

@Module({
  imports: [],
  controllers: [PokedexController],
  providers: [
    PokedexService,
    PrismaService,
    { provide: PokedexRepositorie, useClass: PokedexMongodbRepositorie },
  ],
})
export class PokedexModule {}
```

Utilizaremos o repositório efetivamente dentro do arquivo `src/controllers/pokedex.service.ts` da seguinte forma:

```ts
import { Injectable } from '@nestjs/common';
import { PokemonInsertData } from 'src/models/entity/pokemon.model';

import {
  PokedexRepositorie,
  LimitControl,
  PaginationControl,
} from 'src/models/repositories/pokedex.model';

@Injectable()
export class PokedexService {
  constructor(private pokedexRepositorie: PokedexRepositorie) {}

  ...
}
```

E, por fim, o nosso repositório está criado da seguinte forma:

```ts
import { Injectable } from '@nestjs/common';

import { PokedexRepositorie } from 'src/models/repositories/pokedex.model';
import * as PokemonEntity from 'src/models/entity/pokemon.model';

import { PrismaService } from 'src/database/connections/mongodb.service';

@Injectable()
export class PokedexMongodbRepositorie extends PokedexRepositorie {
  private readonly DEFAULT_PAGE: number = 1;
  private readonly DEFAULT_LIMIT: number = 10;

  constructor(private readonly prisma: PrismaService) {
    super();
  }

  ...
}
```