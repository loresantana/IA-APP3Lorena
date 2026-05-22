Lorena Santana de Andrade 3°C

# Animal Project - Java Inheritance Study

Nessa atividade eu aprendi a criar enums e classes em Java usando orientação a objetos.

O enum FurColor foi criado para representar cores fixas de pelagem do gato. Cada constante possui um código e um nome de exibição. Também implementei o método fromCode para encontrar uma cor através do código.

A classe Cat foi criada herdando da classe Animal. Nela implementei atributos específicos do gato, como número de vidas, frequência de ronronar e se é um gato doméstico.

Também utilizei:
- Herança com extends
- Override para sobrescrever métodos da classe Animal
- Overload para criar versões diferentes do método move
- Encapsulamento com atributos privados e getters

------------------------------------------------------------

Decisões tomadas

Utilizei o enum FurColor para evitar o uso de Strings soltas para cores, deixando o código mais organizado e seguro.

No método fromCode utilizei um for percorrendo values() para encontrar a constante correspondente ao código informado.

Na classe Cat utilizei:
- override nos métodos makeSound, sleep e displayInfo
- overload no método move
- o atributo lives iniciado com 7 conforme pedido na atividade

Também usei getDisplayName() no displayInfo para mostrar o nome amigável da cor do pelo.
