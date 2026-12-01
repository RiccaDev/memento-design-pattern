# Memento — Padrões de Desenvolvimento

**Aluno:** Ricardo Steinmetz Scherdien  
**Disciplina:** Engenharia de Software II  
**Instituição:** UniSenac — Campus Pelotas  
**Data:** 01/12/2026

## Sobre o trabalho

O Memento é um padrão de projeto comportamental que permite capturar e restaurar o estado anterior de um objeto sem violar seu encapsulamento. Para demonstrar seu funcionamento, este trabalho utiliza uma história original sobre uma oficina de preparação automotiva.

## História: a oficina de Rafael

### 1. Personagem e cenário

Rafael é um preparador automotivo que trabalha em uma oficina especializada em carros de pista. Um cliente leva seu Nissan GT-R até a oficina para melhorar o desempenho em uma competição amadora. O objetivo é encontrar uma configuração que permita ao carro completar as voltas com mais rapidez e estabilidade.

### 2. O problema

Rafael começa a testar diferentes regulagens de suspensão, motor e outros componentes ajustáveis. Algumas mudanças melhoram o desempenho, mas, depois de várias tentativas, uma combinação de ajustes deixa o carro menos estável e piora o tempo de volta.

Ele percebe que uma configuração anterior funcionava melhor, mas já não se lembra de todos os valores utilizados naquele momento.

### 3. A tentativa ingênua

Rafael tenta reconstruir a configuração anterior de memória, consultando anotações soltas e fazendo novos testes. Como os ajustes dependem uns dos outros, ele acaba misturando valores de momentos diferentes. O retrabalho aumenta e não há garantia de recuperar exatamente o acerto anterior.

### 4. A virada

Rafael decide estabelecer um novo método. Depois de encontrar novamente uma configuração estável, passa a registrar todos os valores necessários para reproduzi-la antes de realizar novos ajustes.

Cada registro representa uma configuração completa dos parâmetros que ele está testando, e não apenas uma lista das alterações realizadas. Rafael guarda a ficha dentro de um envelope lacrado e entrega o envelope ao responsável pelo arquivo da oficina, que organiza as versões sem precisar conhecer ou modificar o conteúdo.

Quando uma nova configuração não apresenta um bom resultado, Rafael solicita o envelope correspondente ao acerto anterior, abre a ficha e reaplica os valores registrados. Assim, consegue recuperar aquela configuração e continuar os testes sem depender da memória.

### 5. A revelação

Essa solução representa o padrão Memento. O conjunto formado por Rafael e seu sistema de regulagem representa o originador: ele conhece a configuração, cria o registro e consegue restaurá-la. A ficha protegida no envelope representa o Memento. O responsável pelo arquivo representa o cuidador, que guarda e devolve os registros sem alterar seus detalhes internos.

O padrão armazena o estado, e não a ação executada. Na história, restaurar um acerto significa recuperar as regulagens registradas, não repetir todas as operações feitas anteriormente.

### 6. A moral

Em software, essa ideia pode ser aplicada à função de desfazer em um editor de imagens. Antes de alterar uma imagem, o editor pode guardar um registro dos dados necessários para restaurar seu estado. Caso o usuário não goste do resultado, o editor recupera a versão anterior.

O padrão é útil quando o histórico e a possibilidade de desfazer alterações são importantes. Entretanto, guardar muitas versões pode consumir memória e aumentar a complexidade do sistema. Quando não existe necessidade de restauração, o padrão pode ser desnecessário.

## Correspondência entre a história e o padrão

| Elemento da história | Elemento do padrão | Responsabilidade |
| --- | --- | --- |
| Rafael e o sistema de regulagem | Originator (originador) | Conhece o estado, cria os registros e restaura as configurações. |
| Regulagens atuais do carro | Estado interno | Conjunto de valores que representa a configuração em determinado momento. |
| Ficha de configuração dentro do envelope lacrado | Memento | Armazena uma cópia dos dados necessários para recuperar o estado. |
| Responsável pelo arquivo da oficina | Caretaker (cuidador) | Guarda, organiza e devolve os Mementos sem modificar seu conteúdo. |
| Reaplicação dos valores da ficha | Restauração | Recupera o estado registrado anteriormente. |
| Tentativa de reconstruir os ajustes de memória | Solução sem o padrão | Depende de informações incompletas e pode gerar retrabalho. |

## Pontos fortes

- Permite restaurar estados anteriores com maior confiabilidade.
- Facilita a implementação de históricos e funções de desfazer.
- Preserva o encapsulamento, pois o cuidador não precisa acessar os detalhes internos do estado.
- Separa a responsabilidade de criar e restaurar estados da responsabilidade de armazená-los.

## Pontos fracos

- Pode consumir muita memória ou espaço de armazenamento quando existem muitos estados salvos.
- Pode aumentar a complexidade do sistema e exigir controle sobre a quantidade de versões armazenadas.
- Criar e restaurar registros de estados grandes pode ter custo de processamento.
- Não desfaz automaticamente consequências externas, como operações realizadas em outros sistemas.

## Quando utilizar

Quando um objeto sofre alterações frequentes e é necessário recuperar estados anteriores, como em editores de imagens, editores de documentos ou sistemas com pontos de restauração.

Não é necessário utilizar o padrão quando o sistema não precisa de histórico, quando os estados não podem ser restaurados de maneira útil ou quando uma solução mais simples atende à necessidade.

## Fontes das imagens

As imagens da apresentação foram geradas com inteligência artificial por meio do ChatGPT (OpenAI), especificamente para ilustrar a narrativa deste trabalho. As cenas e os personagens são fictícios.

## Referências

- Refactoring Guru. [Memento](https://refactoring.guru/pt-br/design-patterns/memento).
- GAMMA, Erich; HELM, Richard; JOHNSON, Ralph; VLISSIDES, John. *Design Patterns: Elements of Reusable Object-Oriented Software*. Addison-Wesley, 1994.
