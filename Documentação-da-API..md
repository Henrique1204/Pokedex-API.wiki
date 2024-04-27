## Endpoint: [GET] `www.myApi/api/pokedex`:

Este endpoint retorna uma lista paginada de Pokémon da Pokédex.

#### Parâmetros
- `page` (opcional): Número da página desejada. Padrão é 1.
- `limit` (opcional): Número máximo de resultados por página. Padrão é 10.

#### Response

```json
{
  "next": 2,
  "prev": null,
  "totalPages": 10,
  "result": [
    {
      "id": 1,
      "name": "bulbasaur",
      "pokedexNumber": 1,
      "types": ["Grass", "Poison"],
      "sprite": "https://img.pokemondb.net/artwork/bulbasaur.jpg"
    },
    {
      "id": 2,
      "name": "ivysaur",
      "pokedexNumber": 2,
      "types": ["Grass", "Poison"],
      "sprite": "https://img.pokemondb.net/artwork/ivysaur.jpg"
    },
    ...
  ]
}
```
- `next`: Número da próxima página, se houver. Null se for a última página.
- `prev`: Número da página anterior, se houver. Null se for a primeira página.
- `totalPages`: Número total de páginas disponíveis.
- `result`: Array de objetos representando cada Pokémon. Cada objeto tem as seguintes propriedades:
  - `id`: ID do Pokémon.
  - `name`: Nome do Pokémon.
  - `pokedexNumber`: Número na Pokédex do Pokémon.
  - `types`: Array com os tipos do Pokémon.
  -  `sprite`: URL da imagem do Pokémon.

## Endpoint: [GET] `www.myApi/api/pokemon/:pokedexNumberOrName`:

Este endpoint retorna informações sobre um Pokémon específico com base no número na Pokédex ou no nome.

#### Parâmetros

`pokedexNumberOrName`: Número ou nome do Pokémon desejado.

#### Response

```json
{
  "id": 25,
  "name": "pikachu",
  "pokedexNumber": 25,
  "types": ["Electric"],
  "sprite": "https://img.pokemondb.net/artwork/pikachu.jpg"
}
```
- `id`: ID do Pokémon.
- `name`: Nome do Pokémon.
- `pokedexNumber`: Número na Pokédex do Pokémon.
- `types`: Array com os tipos do Pokémon.
- `sprite`: URL da imagem do Pokémon.
