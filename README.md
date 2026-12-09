<br/>
<br/>
<div align="center">
<h1>Pokemon Service</h1>

<div>
  <img src="assets/pokemon-service-img.jpeg" alt="pokemon-service" height="200" style="border-radius: 16px">
</div>
<br/><br/>
<p align="justify" > 
- 'Pokemon Service' é uma aplicação Angular que consome a 'PokéAPI' para buscar dados de Pokémon pelo nome ou pelo id. Usa `HttpClient` para fazer requisição ao servidor que retorna um JSON com nome, tipo de poder e imagem do Pokemon. A URL definida em `environment.pokeApi`, retorna um `Observable<PokemonData>`, enquanto o `CardComponent` assina esse observable e exibe os dados em um Card. O usuário digita nome ou um número na campo de busca para carregar o Pokémon em tempo real — demonstrando, na prática, o uso de serviços, injeção de dependências, consumo de API Rest e data binding.</p>

</div>

<br/>

<div align="center">
  <img src="assets/app-template.png" alt="Aplicação" width=355 style="border-radius: 26px">
</div>

<br/>

<table>
    <thead>
      <tr>
        <th>Method</th>
        <th>Endpoint</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>GET</td>
        <td>/pokemon/{name}</td>
        <tr>
        <td>GET</td>
        <td>/pokemon/{id}</td>
      </tr>
      </tr>
    </tbody>
  </table>


#### Tecnologias
- TypeScript [4.7.2]
- Angular [14.1.2]
- RxJS [7.5.0]
- HTML / CSS
- PokéAPI (https://pokeapi.co/api/v2/pokemon/)
- Karma / Jasmine (testes)


#### Como usar

```bash
# Instala e seleciona a versão do Node usada no projeto
nvm install 16.10.0
nvm use 16.10.0

# Instala as dependências do projeto
npm install

# Instala o Angular CLI na versão do projeto
npm install -g @angular/cli@14.1.2

# Sobe o servidor de desenvolvimento
ng serve
```

Acesse em: http://localhost:4200/


#### Autor: Me [LinkedIn](https://www.linkedin.com/in/andrp)
