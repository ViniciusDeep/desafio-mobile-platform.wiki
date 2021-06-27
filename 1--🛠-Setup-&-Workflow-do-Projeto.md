### Setup

Para rodar o projeto é bem simples é uma das premissas na solução do desafio, para rodar basta acessar o desafio.xcodeproj e rodar o comando CMD + R

### Workflow

O projeto conta com um workflow de git que consiste na qual todo artefato que deve ser publicado em master, deve passar pela esteira de integração e rodar os testes para garantir maior integridade no projeto.

Todo PR criado será automatizado no Project do Github, e passará pelas esteiras de In Progress até chegar em Done

<img width="352" alt="Captura de Tela 2021-06-27 às 14 53 28" src="https://user-images.githubusercontent.com/32227073/123554672-703b6780-d757-11eb-8b5d-9db149012523.png">


### CI + Fastlane + Code Climate = 💜 

Como CI utilizamos o Github Action rodando uma pipe de teste em todo PR aberto para master em busca de maior integridade.

<img width="903" alt="Captura de Tela 2021-06-27 às 00 49 22" src="https://user-images.githubusercontent.com/32227073/123532185-84dd1880-d6e1-11eb-89d5-b48954e9f8b3.png">

O Code Climate entra como uma ferramenta que gera alguns métricas do nosso código como testes, manutenabilidade, code smells e também é um dos nossos revisores:

<a href="https://codeclimate.com/github/ViniciusDeep/desafio-mobile-platform/maintainability"><img src="https://api.codeclimate.com/v1/badges/63c71574fd97656ca0df/maintainability" /></a>

<img width="368" alt="Captura de Tela 2021-06-27 às 00 51 34" src="https://user-images.githubusercontent.com/32227073/123532223-d4234900-d6e1-11eb-989c-ccad153a5e2b.png">

