## Arquitetura:

A arquitetura do projeto é visada pensando em garantir maior manutenabilidade do código, com código desacoplado que nos possibilita realizar testes de maneira mais exata, para isso decidimos por usar o [Clean Swift (VIP)](https://clean-swift.com/handbook/)

Nossas camadas consistem em:

Scene: É a feature englobada no contexto que está sendo aplicada
View: Apresenta e representa o contexto de apresentação
Interactor: Representa nossa lógica de negócio referente ao contexto da Scene
Presenter: Responsável pela lógica de apresentação


![](https://zonneveld.dev/wp-content/uploads/2019/05/VIP-CleanSwift-cycle.png)

## Módulos:

A modularização foi definida nos seguintes módulos:

- OUIKit: Módulo com componentes de UI e segmentações de UI
- ONetwork: Módulo com a camada de network.
- Desafio: Módulo principal do app com as seguintes scenes
