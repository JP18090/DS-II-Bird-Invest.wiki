# Diagrama de Pacotes do Sistema
Problemática Considerada:
* Utilizar o diagrama de pacotes para representar a arquitetura do sistema do projeto.
* Utilizar como base uma das arquiteturas apresentadas (camadas, limpa, microsserviços, etc).

---
![image](https://github.com/user-attachments/assets/ec067583-a377-4bb9-bf9a-d36f7d9ce72f)
---

## Introdução
Para a realização desse diagrama foram usados algumas partes presentes nos diagramas de Componentes e Sequência já desenvolvidos anteriormente. A base do diagrama usa a arquitetura de camadas para dividir o sistema de forma organizada, fazendo com que cada camada contenha os pacotes de suas funções.
## 1. Camada de Apresentação
Responsável por fornecer as interfaces com as quais o usuário interage diretamente. Cada pacote representa uma funcionalidade específica acessível ao investidor.
* **CriarConta**: Interface para o investidor criar uma nova conta no sistema.


* **ApagarConta**: Interface para exclusão da conta do investidor.


* **Aplicar**: Interface que permite ao investidor aplicar em um fundo imobiliário (criar uma aplicação).


* **Investimento**: Interface que exibe os dados de uma aplicação que já foi feita anteriormente — nesse estágio, a aplicação é tratada como um investimento.


## 2. Camada de Aplicação
Contém os controladores responsáveis por orquestrar os casos de uso da aplicação. Esses componentes recebem as ações das interfaces da camada de apresentação e delegam a lógica para a camada de negócio.
* **ControllerConta**: Gerencia os casos de uso relacionados à conta do cliente, como criação e remoção de conta, alteração de dados pessoais, etc.


* **ControllerInvestimento**: Controla os casos de uso ligados ao investimento, incluindo a criação de uma nova aplicação, consulta de fundos disponíveis para a aplicação e consulta de investimentos já existentes.



## 3. Camada de Negócio
Agrupa os elementos centrais da lógica de negócio, representando os conceitos fundamentais do sistema. Cada pacote representa uma entidade principal envolvida nas operações.
* **Investidor**: Contém as entidades e lógica associadas ao investidor (cliente), como seus dados, ações possíveis (criar/apagar conta), e validações associadas.


* **Aplicacao**: Representa uma aplicação feita pelo investidor, armazenando seus dados essenciais (valor aplicado, fundo escolhido, data, etc.) e regras de negócio pertinentes.

* **Fundos**: Representa os fundos armazenados no banco de dados que estão disponíveis para o investidor realizar sua aplicação.



## 4. Camada de Persistência
Responsável pelo armazenamento e recuperação de dados. Centraliza o acesso ao banco de dados e abstrai as operações de leitura/escrita.
* **SGBD**: Pacote que representa o sistema gerenciador de banco de dados. Armazena os dados do sistema como contas, aplicações e investidores. É a interface entre o domínio e a base de dados real (por exemplo, um banco SQL).



