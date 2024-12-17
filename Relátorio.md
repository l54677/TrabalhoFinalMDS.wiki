# **Introdução**
O sistema "The Hotel" foi desenvolvido para otimizar a gestão de hotéis, centralizando operações essenciais como a regularização de quartos, manutenções, reservas e registros de informações dos hóspedes. Este permite que os gestores criem, editem e removam quartos, definindo características detalhadas, além de acompanhar reservas e manutenções.

Os funcionários podem gerenciar as manutenções necessárias, enquanto os hóspedes realizam reservas, registram ocorrências e fornecem avaliações. O sistema também sugere quartos com base em critérios específicos, como número de hóspedes e datas de estadia, garantindo eficiência e organização. Suportado por diagramas de casos de uso, sequência, atividades e classes.

O objetivo deste projeto é desenvolver um sistema de backend para gestão de hotéis, abordando aspectos críticos como:

Gestão de quartos, com suas características detalhadas;
Controle de manutenções realizadas nos quartos;
Gestão das estadias e reservas, incluindo ocorrências associadas aos hóspedes;
Registro e validação de avaliações após as estadias.
O sistema tem como objetivo otimizar as operações do hotel ao automatizar processos administrativos, fornecendo funcionalidades específicas para gestores, funcionários e hóspedes.

# **Desenvolvimento**
O desenvolvimento do sistema "The Hotel" foi baseado em uma abordagem estruturada, utilizando diagramas que garantem uma visão clara das funcionalidades, interações e estrutura de dados. O objetivo central foi criar uma solução que integrasse as principais operações do hotel, facilitando a vida dos gestores, funcionários e hóspedes. A seguir, detalham-se as principais funcionalidades e como o sistema foi organizado.

## **Gestão de Quartos**
Uma das principais funcionalidades do sistema é a gestão completa dos quartos. Apenas o gestor pode criar, editar ou remover quartos, permitindo especificar características detalhadas, como:

1. Capacidade máxima de hóspedes
2. Número de camas
3. Tipo de vista (mar, serra, etc.)
4. Presença de cozinha
5. Número de casas de banho
6. Presença de varanda
O sistema possibilita que qualquer uma dessas propriedades seja alterada a qualquer momento, oferecendo flexibilidade para adaptar os quartos conforme as necessidades do hotel. Além disso, os gestores têm acesso a informações sobre a ocupação dos quartos, garantindo um controle preciso e organizado.

## **Gestão de Manutenção**
A gestão da manutenção é uma funcionalidade essencial que permite ao gestor e aos funcionários monitorar e registrar os serviços necessários nos quartos. Por meio do sistema, é possível:

1. Identificar quartos que necessitam de manutenção.
2. Especificar o tipo de manutenção (limpeza, reparo elétrico, troca de lâmpadas, etc.).
3. Registrar a manutenção realizada e atualizar o status do quarto.
 Essas informações permitem um acompanhamento constante do estado dos quartos, garantindo que estejam sempre em condições adequadas para receber hóspedes.

## **Gestão de Reservas**
O sistema inclui um módulo completo para a gestão de reservas, possibilitando que gestores, funcionários e hóspedes interajam com ele. As principais funcionalidades são:

1. Registrar reservas: Os hóspedes podem realizar reservas diretamente no sistema, mas estas devem ser confirmadas pelo gestor ou funcionário.
2. Sugerir quartos: O sistema pode sugerir automaticamente quartos com base em critérios como número de hóspedes, datas de estadia e tipologia dos quartos, garantindo uma alocação eficiente.
3. Confirmar reservas: Após a sugestão, as reservas podem ser aceitas e confirmadas no sistema, atualizando automaticamente o status de ocupação dos quartos.
Essa funcionalidade proporciona uma visão clara da disponibilidade dos quartos e otimiza a utilização do espaço, evitando conflitos ou sobreposições de reservas.

## **Registo de Ocorrências**
Durante a estadia, podem surgir problemas ou comportamentos inadequados por parte dos hóspedes. O sistema possibilita o registro dessas ocorrências, que ficam associadas ao histórico de cada hóspede. As ocorrências podem ser registradas tanto pelo gestor quanto pelos funcionários. Isso permite:

1. Monitorar o comportamento dos hóspedes.
2. Consultar o histórico de ocorrências associado a cada cliente.
3. Manter um controle sobre situações que possam impactar a reputação ou o funcionamento do hotel.

## **Registo de Avaliações**
Após o término da estadia, os hóspedes têm até 1 mês para registrar uma avaliação, incluindo comentários e uma nota. Essa funcionalidade é essencial para medir a satisfação dos clientes e identificar possíveis melhorias nos serviços oferecidos pelo hotel.



## **Requisitos do Sistema**
[Requisitos do Sistema](Requisitos-do-Sistema) 

## **Requisitos de Utilizador**
[Requisitos de Utilizador](Requisitos-de-Utilizador) 

## **Diagrama de Use Cases**
O diagrama de casos de uso representa as interações entre os atores (utilizadores do sistema) e as funcionalidades do sistema. Este ilustra o que o sistema faz do ponto de vista do utilizador e ajuda a identificar os requisitos funcionais.

[Diagrama de Use Cases](Diagrama-de-Use-Cases)

## **Diagrama de Sequência**

O diagrama de sequência ilustra o fluxo de mensagens entre os atores e as partes do sistema ao longo do tempo. Este mostra como as ações acontecem e em qual ordem, ajudando a visualizar o comportamen1. to dinâmico do sistema.

No diagrama de sequência, observa-se o fluxo de operações para realizar uma reserva:

1. Hóspede inicia o processo com a ação realizarReserva.
2. O Gestor confirma a reserva com a ação confirmarReserva.
3. O sistema envia uma sugestão de quarto ao Quarto com o método sugerirQuarto.
4. O objeto Quarto atualiza as informações através da operação setDetalhes.
5. O sistema retorna os detalhes do quarto com a operação getDetalhes.
6. O status da reserva é confirmado e devolvido ao hóspede.


[Diagrama de Sequência](Diagrama-de-Sequência)

## **Diagrama de Classes**
O diagrama de classes representa a estrutura estática do sistema, mostrando as classes, os atributos, os métodos e os relacionamentos entre elas. Este define a arquitetura do sistema, facilitando a organização dos dados e funcionalidades, servindo como base para o desenvolvimento de software orientado a objetos.

[Diagrama de Classes](Diagrama-de-Classes)

## **Diagrama de Atividades**
O diagrama de atividades apresenta a hipótese de o cliente querer avaliar a sua estadia no hotel. O processo começa quando o cliente sai do hotel e realiza o checkout, se o cliente deseja avaliar responde a 3 questões tendo depois a hipótese de um comentário sobre o custo-benefício ao hotel e posteriormente deixar algum tipo de sugestão.

O diagrama organiza e simplifica o processo de coleta de feedback dos clientes. Assegura que todas as áreas principais do hotel (atendimento, limpeza, conforto) sejam avaliadas, enquanto dá a oportunidade de deixar comentários e sugestões adicionais.

[Diagrama de Atividades](Diagrama-de-Atividades)

# **Conclusão**

O sistema "The Hotel" foi projetado para otimizar a gestão de hotéis, oferecendo funcionalidades robustas para a administração de quartos, manutenções, reservas e ocorrências dos hóspedes. Através de uma arquitetura explicita e um fluxo claro de operações, o sistema atende às necessidades de gestores, funcionários e hóspedes, garantindo eficiência e organização.

Os diagramas fornecidos (use cases, sequência, classes e atividades) foram fundamentais para estruturar o desenvolvimento, facilitando a implementação e validação das funcionalidades. O resultado é um sistema completo, capaz de auxiliar a gestão hoteleira e proporcionar uma melhor experiência aos hóspedes.











