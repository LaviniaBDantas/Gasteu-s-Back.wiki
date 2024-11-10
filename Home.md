# Uma implementação real de um software para o Restaurante Gusteau’s do filme Ratatouille

  
## Introdução 
  Este sistema foi projetado para suportar transações robustas e seguras para um restaurante, como a reserva de mesas, o cadastro dos clientes, o cadastro dos funcionários, o registro de pedidos de pratos e bebidas, a avaliação de pratos por críticos, e o acompanhamento de estoque de ingredientes com monitoramento de validade, visando otimizar e facilitar o funcionamento do negócio.

  A implementação deste sistema para o restaurante fictício Gusteau’s, inspirado no filme Ratatouille, visa modelar e gerenciar as operações essenciais de um restaurante de alta gastronomia. Este projeto representa um sistema de gerenciamento de dados para atender às necessidades de um restaurante real, com funcionalidades que abrangem desde o controle de reservas e pedidos até a gestão de funcionários e estoque de ingredientes.


![image](https://github.com/user-attachments/assets/e1ed4840-e09a-4914-b12e-9e69b1d6cc46)


## Padrões de projeto
Ao desenvolver este sistema gerenciador para um restaurante com Backend em Java, utilizamos princípios e padrões de projeto para garantir que o software seja robusto, escalável e de fácil manutenção. Veja a seguir os padrões utilizados no desenvolvimento do nosso projeto. 

#### 1. Factory
* Contexto de utilização:
* Snippet:

#### 2. Template
* Contexto de utilização:
* Snippet:

#### 3. DTO
* Contexto de utilização:
* Snippet:

#### 4. Facade
* Contexto de utilização:
* Snippet:

#### 5. Adapter
* Contexto de utilização: o uso desse padrão foi pensado para adaptar as classes de AutenticacaoClienteService e AutenticacaoFuncionarioService para algo mais unificado, tendo em vista que ambas as classes implementam UserDetailsService, mas têm métodos diferentes para buscar informações do usuário no repositório (AutenticacaoClienteService usa o CPF do cliente e AutenticacaoFuncionarioService usa o número da carteira). O objetivo seria criar uma classe Adapter que unifica a forma como a autenticação é tratada, independentemente se é um cliente ou funcionário. A Adapter traduzirá as chamadas de autenticação para as classes correspondentes, dependendo do contexto.

Interface AutenticacaoService: Define um método autenticar que unifica o processo de autenticação.

Classe AutenticacaoAdapter: Implementa AutenticacaoService e faz a ponte entre AutenticacaoClienteService e AutenticacaoFuncionarioService. Tenta primeiro autenticar como cliente e, se falhar, tenta como funcionário.


* Snippet: 



## Princípios de projeto
A utilização dos princípios nos ajudou a criar um sistema mais claro e bem estruturado, o que facilitou sua manutenção e evolução, além de tornar o trabalho em equipe mais simples e colaborativo. Com um design organizado, cada parte do sistema se torna mais fácil de entender e adaptar, promovendo um desenvolvimento fluido e eficaz. Veja a seguir os princípios que utilizamos em nosso projeto.

#### 1. Princípio da Responsabilidade Única
* Contexto de utilização:
* Snippet:

#### 2. Princípio Aberto/Fechado
* Contexto de utilização: Com a introdução do Adapter, o sistema de autenticação pode ser facilmente estendido para suportar novos tipos de usuários (como _chefs_ de cozinha ou gerentes, por exemplo) sem a necessidade de modificar o código existente. Basta criar novos serviços de autenticação específicos e, se necessário, ajustá-los no Adapter.
* Snippet:

#### 3. Princípio 
* Contexto de utilização:
* Snippet:


## Framework 
O framework utilizado para o desenvolvimento do sistema foi o Spring Data em conjunto com o Spring Boot para a conexão e interação com o banco de dados, além da persistência das informações.

A decisão de utilizar o Spring foi motivada por sua capacidade de simplificar e padronizar a conexão com o banco de dados, oferecendo funcionalidades avançadas para gerenciar persistência de dados com Spring Data JPA, além disso, também escolhemos o SSpring por ser um dos frameworks mais populares no desenvolvimento de aplicações Java, que oferece um ecossistema robusto para criação de aplicações de forma modular e eficiente.

#### Exemplo de utilização (Snippet):

### Vantagens: 
* O Spring possui uma excelente documentação disponível, o que facilita a resolução de dúvidas e problemas durante o desenvolvimento.
* O uso do Spring Data JPA simplifica a persistência de dados com repositórios prontos, oferecendo suporte a consultas dinâmicas e abstração do acesso ao banco de dados.

### Desvantagens: 
* As aplicações do Spring Boot, especialmente aquelas com muitas dependências, podem consumir mais memória e ser um pouco mais pesadas em relação a soluções mais minimalistas.
* O Spring Boot deixa a configuração inicial mais simplificada, mas quando precisamos personalizar algo mais específico, os comportamentos podem ficar mais complexos, exigindo um entendimento mais profundo do framework e uma extensão no tempo de desenvolvimento.


## Conclusão
Uma das principais lições aprendidas nesse trabalho foi a importância da implementação de boas práticas em projetos de software para o desenvolvimento do sistema, além disso a importância de projetar o código com foco na modularidade e manutenibilidade, para que os próprios membros da nossa equipe conseguissem entender e modificar os códigos com clareza.

* Dificuldades encontradas: 

## Autores

* Camilly Cruvinel [Github](https://github.com/camillyml)
* Lavínia Dantas   [Github](https://github.com/LaviniaBDantas)
* Nicolly Ribeiro  [Github](https://github.com/nini1504)

