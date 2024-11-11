# Uma implementação real de um software para o Restaurante Gusteau’s do filme Ratatouille

  
## Introdução 
Este sistema foi projetado para suportar transações robustas e seguras para um restaurante, nesse caso, o fictício restaurante "Gusteau’s".
O projeto representa um sistema que atende algumas das necessidades de um restaurante real, como a reserva de mesas, cadastro dos clientes, cadastro e login dos funcionários, visualização de pratos disponíveis e suas notas, dadas por críticos. Tudo isso visando facilitar o funcionamento do Gusteau’s. 
Decidimos implementar este software com o objetivo de integrar e aplicar os conhecimentos adquiridos até o momento, abrangendo as áreas de Front-End, Back-End e Banco de Dados e padrões de projeto, para colocar em prática toda a teoria estudada e consolidar nossas habilidades de desenvolvimento.

<br><br>
![image](https://github.com/user-attachments/assets/e1ed4840-e09a-4914-b12e-9e69b1d6cc46)


## Padrões de projeto
Ao desenvolver este sistema gerenciador para um restaurante com Backend em Java, utilizamos princípios e padrões de projeto para garantir que o software seja robusto, escalável e de fácil manutenção. Veja a seguir os padrões utilizados no desenvolvimento do nosso projeto. 

### 1. Factory
* **Contexto de utilização**: O Factory foi utilizado para a criação de objetos Cliente e Funcionario. Isso centralizou a lógica de criação e facilita a manutenção, caso novas regras ou tipos de usuários sejam adicionados.

* Antes do Factory, toda a lógica de criação estava nos controllers de Cliente e Funcionário, é possível verificar isso no trecho de código comentado desses dois controllers.

#### Benefícios da aplicação do padrão Factory:

1. **Centralização da lógica de criação**: A lógica de criação de instâncias de `Cliente` e `Funcionario` agora está encapsulada em um único lugar (nas classes `ClienteFactory` e `FuncionarioFactory`). Isso facilita a manutenção.
2. **Facilidade de extensão**: Se no futuro for necessário criar novos tipos de usuários (por exemplo, `ClienteVIP`, `FuncionarioTemporario`, etc.), facilmente será possível estender as factories para lidar com essas novas classes, sem precisar modificar a lógica dos controladores.
3. **Redução de acoplamento**: Os controladores não precisam mais saber como criar os objetos `Cliente` ou `Funcionario` detalhadamente. Eles apenas delegam essa responsabilidade à factory, o que reduz o acoplamento entre os controladores e as classes de modelo.
* Snippet:
<img width="605" alt="Captura de tela 2024-11-10 224638" src="https://github.com/user-attachments/assets/d8933390-1e1f-4bb9-a002-89d6745c9385">
<img width="605" alt="image" src="https://github.com/user-attachments/assets/d89ce2cb-ec2b-4ee1-9b05-ede24df0ef6e">

Veja o exemplo do controller para cadastro cliente, antes (trecho comentado) e depois do Factory. Para funcionário foi similar:

<img width="605" alt="image" src="https://github.com/user-attachments/assets/572c6bdc-c062-44f0-9682-496d8cd7baea">



### 2. Template
* **Contexto de utilização:** As classes `FuncionarioFactory` e `ClienteFactory` repetiam alguns passos para criação de seus objetos, variando em alguns detalhes, como a definição da Role e alguns campos de cadastro distintos. Para evitar essa duplicidade de código e fortaceler a responsabilidade única, criamos uma classe abstrata `FactoryTemplate`, que define o esqueleto do processo de criação de usuários, deixando para as subclasses a responsabilidade de fornecer os detalhes específicos, como o tipo de Role, o tipo de usuário a ser instanciado e como processar os dados adicionais (como a foto de perfil ou o currículo). 

* **ClienteFactory** e **FuncionarioFactory** passaram a extender de FactoryTemplate. Cada uma dessas classes utiliza suas próprias classes de dados (`DadosCadastroCliente` e `DadosCadastroFuncionario`, respectivamente). Elas implementam métodos específicos para criar a instância do seu tipo de usuário, atribuir a `Role` e processar os dados adicionais (foto de perfil no caso de `Cliente` e currículo no caso de `Funcionario`). Como as classes usam tipos genéricos, o casting é feito nos métodos abstratos, mas de forma controlada, garantindo que cada factory lide apenas com seu tipo específico de dados.

#### Benefícios da aplicação do padrão Template:


1. **Reutilização de Lógica Comum**:
    - A lógica comum de criação de usuários (como a busca pela `Role` e o processo geral de atribuição de dados) é centralizada na classe `UsuarioFactory`. Isso evita duplicação de código em `ClienteFactory` e `FuncionarioFactory`, promovendo reutilização.
2. **Flexibilidade**:
    - Esse design permite que você adicione facilmente novas fábricas no futuro (por exemplo, `GerenteFactory` ou `EstagiarioFactory`) sem alterar a estrutura existente. Basta criar uma nova subclasse de `UsuarioFactory`, implementar os métodos abstratos e a lógica específica para esse novo tipo de usuário.
3. **Separação de Responsabilidades**:
    - Cada classe de fábrica (`ClienteFactory`, `FuncionarioFactory`) é responsável por manipular somente as informações pertinentes ao seu tipo de usuário. Isso melhora a clareza do código e facilita a manutenção.
4. **Evita acoplamento desnecessário**:
    - Como não há mais a necessidade de uma interface comum para os dados de cadastro, as classes de dados (`DadosCadastroCliente` e `DadosCadastroFuncionario`) permanecem simples e focadas em suas responsabilidades específicas, sem serem forçadas a compartilhar uma interface ou classe base que pode não ser relevante para ambas.
* Snippet:
<img width="605" alt="Captura de tela 2024-11-10 224442" src="https://github.com/user-attachments/assets/1d5cafeb-779e-480a-aef3-e0557d851434">
<br>
<img width="605" alt="Captura de tela 2024-11-10 224638" src="https://github.com/user-attachments/assets/d8933390-1e1f-4bb9-a002-89d6745c9385">
<img width="605" alt="image" src="https://github.com/user-attachments/assets/d89ce2cb-ec2b-4ee1-9b05-ede24df0ef6e">



### 3. DTO
* **Contexto de utilização:** O objetivo principal desses `DTOs` é oferecer uma maneira prática e organizada de transferir os dados de clientes e funcionários, sem revelar diretamente os detalhes dos modelos de domínio (como `Cliente` e `Funcionario`). Ao utilizar `DTOs`, conseguimos separar a lógica de negócios da camada de apresentação, garantindo que apenas as informações essenciais sejam enviadas para o cliente ou a interface do usuário. Isso torna o sistema mais seguro, eficiente e fácil de manter, já que mudanças nos modelos de domínio podem ser feitas sem impactar a comunicação entre as camadas da aplicação.

* Snippet:
<img width="605" alt="Captura de tela 2024-11-10 224638" src="https://github.com/user-attachments/assets/7cd5f651-0018-43bd-a9bc-e63abd41109a">
<img width="605" alt="image" src="https://github.com/user-attachments/assets/782264af-b0c6-4416-bc5e-f05822f12359">

### Benefícios da aplicação do padrão DTO:
1. **Redução da transferência de dados:** A quantidade de dados transferidos entre as camadas da aplicação é reduzida, incluindo apenas as informações relevantes para a operação ou a visualização.
2. **Segurança:** Ao impedir a exposição de dados sensíveis que possam existir nos modelos de domínio, como senhas ou informações confidenciais, o código fica mais seguro.
3. **Manutenibilidade e escalabilidade:** Melhoria na manutenibilidade e escalabilidade do código, pois mudanças nos modelos de domínio podem ser feitas sem impactar diretamente a API ou a camada de apresentação.



### 4. Proxy
* **Contexto de utilização:** O Proxy neste cenário atua como uma camada adicional entre o controlador e o objeto de domínio `Cliente`, permitindo que validações ou outras operações de controle sejam feitas antes da execução da operação desejada. Ele ajuda a separar responsabilidades, tornar o código mais modular e facilitar a manutenção e a escalabilidade. Com o proxy, a lógica de negócios associada ao cliente (como a atualização de atributos como o telefone) fica separada do controlador, o que facilita a modificação e manutenção dessa lógica sem impactar outras partes do sistema. 

* O `ClienteProxy` encapsula o objeto real `Cliente` e oferece um método adicional, `atualizarTelefone`, que faz a validação do novo telefone antes de realizar a alteração no banco de dados. Agora, a validação do telefone é feita dentro do proxy, o que permite centralizar o controle e a lógica de validação, mantendo a classe `ControllerCliente` mais limpa e com responsabilidades menores. Caso o telefone seja inválido (nulo ou vazio), a função retorna um erro com a resposta `badRequest`. Se o telefone for válido, a função atualiza o cliente e salva no banco de dados, retornando uma resposta bem-sucedida.

* Snippet:
<img width="605" alt="Captura de tela 2024-11-10 224442" src="https://github.com/user-attachments/assets/f48d7e60-f56d-4ad9-afe3-1df0ab01bda0">
<br> 
<img width="605" alt="image" src="https://github.com/user-attachments/assets/13c856dc-832f-4949-ac54-6549b23813de">
<br>


### Benefícios da aplicação do padrão Proxy:

1. **Centralização de Lógica:** Em vez de espalhar a lógica de validação em várias partes do código (por exemplo, diretamente em cada controlador), o proxy centraliza essa lógica e facilita futuras modificações.
2. **Manutenibilidade:** Caso a lógica de validação de telefone mude no futuro (como adicionar mais validações ou alterar a forma como a validação é feita), você só precisaria atualizar o proxy, e todas as interações com a atualização do telefone no sistema estariam automaticamente ajustadas.
3. **Segurança e Controle:** O proxy pode ser útil para controle de acesso ou segurança, já que ele pode ser colocado entre o cliente e o banco de dados, interceptando as operações para validar ou aplicar regras específicas antes de permitir que o código real seja executado.



### 5. Adapter
* **Contexto de utilização:** o uso desse padrão foi pensado para adaptar as classes de AutenticacaoClienteService e AutenticacaoFuncionarioService para algo mais unificado, tendo em vista que ambas as classes implementam UserDetailsService, mas têm métodos diferentes para buscar informações do usuário no repositório (AutenticacaoClienteService usa o CPF do cliente e AutenticacaoFuncionarioService usa o número da carteira). 

* O objetivo seria criar uma classe Adapter que unifica a forma como a autenticação é tratada, independentemente se é um cliente ou funcionário. A Adapter traduzirá as chamadas de autenticação para as classes correspondentes, dependendo do contexto.

#### Benefícios da aplicação do padrão Adapter:

1. **Simplicidade**: Não é preciso refatorar ou modificar as classes originais.
2. **Extensibilidade**: Se houver a necessidade de adicionar outro tipo de serviço de autenticação no futuro, facilmente o Adapter pode ser estendido.  
3. **Separação de Responsabilidades**: Cada classe continua com uma responsabilidade clara, o que facilita a manutenção e a compreensão do código.


* Snippet: 

Interface AutenticacaoService: Define um método autenticar que unifica o processo de autenticação:


<img width="605" alt="Captura de tela 2024-11-10 202804.png" src="https://github.com/camillyml/poo2questoes-lab2/blob/829741e8d83a52a5bad5f88e1dbb9913bd30ab60/Captura%20de%20tela%202024-11-10%20202804.png"><br>


Classe AutenticacaoAdapter: Implementa AutenticacaoService e faz a ponte entre AutenticacaoClienteService e AutenticacaoFuncionarioService. Tenta primeiro autenticar como cliente e, se falhar, tenta como funcionário:

<img width="605" alt="Captura de tela 2024-11-10 202804.png" src="https://github.com/camillyml/poo2questoes-lab2/blob/main/Captura%20de%20tela%202024-11-10%20202744.png">



## Princípios de projeto
A utilização dos princípios nos ajudou a criar um sistema mais claro e bem estruturado, o que facilitou sua manutenção e evolução, além de tornar o trabalho em equipe mais simples e colaborativo. Com um design organizado, cada parte do sistema se torna mais fácil de entender e adaptar, promovendo um desenvolvimento fluido e eficaz. Veja a seguir os princípios que utilizamos em nosso projeto.

#### 1. Princípio da Responsabilidade Única
* Contexto de utilização: O princípio da responsabilidade única pode ser observado na classe `ClienteRepository` que é um repositório, uma camada responsável pela persistência de dados. Especificamente, essa interface estende `JpaRepository`, que já fornece uma série de métodos padrão para manipulação de dados, como salvar, atualizar, deletar e buscar entidades. A responsabilidade do repositório é unicamente interagir com o banco de dados, realizando operações de leitura e escrita, e não envolve lógica de negócios. A implementação das operações de banco de dados é delegada ao framework Spring Data JPA, que gera automaticamente a implementação para os métodos definidos na interface. Esse princípio também é aplicado nos outros repositórios, `FuncionarioRepository`, `PratoRepository`, `ReservaRepository` e `RoleRepository`.

* Snippet:

<img width="605" alt="Captura de tela 2024-11-10 224442" src="https://github.com/user-attachments/assets/bfcef50e-0232-4d91-b3bd-c6fafda1546c">

#### 2. Princípio Aberto/Fechado
* Contexto de utilização: Com a introdução do Adapter, o sistema de autenticação pode ser facilmente estendido para suportar novos tipos de usuários (como _chefs_ de cozinha ou gerentes, por exemplo) sem a necessidade de modificar o código existente. Basta criar novos serviços de autenticação específicos e, se necessário, ajustá-los no Adapter.

* Snippet:
<img width="605" alt="Captura de tela 2024-11-10 224442" src="https://github.com/user-attachments/assets/a4b4c802-ece9-4e44-8898-9e9a49e8f4fc">

#### 3. Princípio Prefira Composição à Herança
* Contexto de utilização: O princípio Prefira Composição à Herança pode ser observado na classe `ClienteFactory`, que está compondo um objeto Cliente com as informações fornecidas, ao inves de usar herança. Ou seja, ao invés de criar subclasses de `Cliente`, para diferentes tipos de clientes, a classe `ClienteFactory` cria um cliente comum e preenche suas informações conforme necessário. Esse princípio facilita a manutenção e extensibilidade do sistema, pois novos tipos de cliente podem ser criados simplesmente modificando o processo de criação sem alterar as classes existentes.

* Snippet:

<img width="605" alt="Captura de tela 2024-11-10 224442" src="https://github.com/user-attachments/assets/1d5cafeb-779e-480a-aef3-e0557d851434">
<br>
<img width="605" alt="Captura de tela 2024-11-10 224638" src="https://github.com/user-attachments/assets/d8933390-1e1f-4bb9-a002-89d6745c9385">

## Framework 
* O framework utilizado para o desenvolvimento do sistema foi o Spring Data em conjunto com o Spring Boot para a conexão e interação com o banco de dados, além da persistência das informações utilizando a JPA (Java Persistence API). Além disso, utilizamos também, o framework Hibernate para facilitar a interação entre a aplicação Java e um banco de dados relacional, e o padrão JWT para a criptografia de senhas e geração de tokens.

* A decisão de utilizar esses frameworks foi motivada por sua capacidade de simplificar e padronizar a conexão com o banco de dados, oferecendo funcionalidades avançadas para gerenciar persistência de dados com Spring Data JPA, além disso, também escolhemos o SSpring por ser um dos frameworks mais populares no desenvolvimento de aplicações Java, que oferece um ecossistema robusto para criação de aplicações de forma modular e eficiente.

* Veja um exemplo da utilização do Framework Spring, onde utilizamos a anotação `@Autowired` que é um mecanismo usado para realizar a injeção de dependência automaticamente. Ela permite que o Spring forneça (ou "injete") a instância de um objeto necessário (uma dependência) em uma classe, sem que o desenvolvedor precise criar a instância manualmente.

#### Snippet: 

<img width="563" alt="image" src="https://github.com/user-attachments/assets/d0768168-1d73-4ecd-95ae-8aeeca48819f">
<br>
<img width="563" alt="image" src="https://github.com/user-attachments/assets/9e1add8c-fc11-4846-b3a0-6a79f295e8a2">
<br>
<img width="563" alt="image" src="https://github.com/user-attachments/assets/a6ed6e0e-8af5-4dc0-a00a-c36c889ab9ed">
<br>
<img width="563" alt="image" src="https://github.com/user-attachments/assets/ff1c6247-ab34-4c81-a083-1621f6cfa195">




### Vantagens: 
* O Spring possui uma excelente documentação disponível, o que facilita a resolução de dúvidas e problemas durante o desenvolvimento.
* O uso do Spring Data JPA simplifica a persistência de dados com repositórios prontos, oferecendo suporte a consultas dinâmicas e abstração do acesso ao banco de dados.

### Desvantagens: 
* As aplicações do Spring Boot, especialmente aquelas com muitas dependências, podem consumir mais memória e ser um pouco mais pesadas em relação a soluções mais minimalistas.
* O Spring Boot deixa a configuração inicial mais simplificada, mas quando precisamos personalizar algo mais específico, os comportamentos podem ficar mais complexos, exigindo um entendimento mais profundo do framework e uma extensão no tempo de desenvolvimento.


## Conclusão
Uma das principais lições aprendidas nesse trabalho foi a importância da implementação de boas práticas em projetos de software para o desenvolvimento do sistema, além disso a importância de projetar o código com foco na modularidade e manutenibilidade, para que os próprios membros da nossa equipe conseguissem entender e modificar os códigos com clareza. 

* Dificuldades encontradas: As principais dificuldades encontradas foram, a integração com a interface e a autenticação dos usuários utilizando JWT, uma vez que isso influenciava em diferentes tipos de acessos no site.

## Autores

* Camilly Cruvinel [Github](https://github.com/camillyml)
* Lavínia Dantas   [Github](https://github.com/LaviniaBDantas)
* Nicolly Ribeiro  [Github](https://github.com/nini1504)

