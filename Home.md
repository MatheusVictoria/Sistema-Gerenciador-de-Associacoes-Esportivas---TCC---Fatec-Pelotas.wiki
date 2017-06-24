![logosenac](http://187.7.106.14:7963/uploads/grupo-projeto-de-desenvolvimento/app_buylist/b26773d2e2/logosenac.jpg)

## Integrantes do Projeto

#### Matheus Silva Victoria - matheussvictoria2@gmail.com


*********************************

## Orientador Informal
#### Prof. Me. Gladimir Ceroni Catarino
*********************************

## Título
#### Sistema de Gerenciamento de Associações Esportivas

*********************************

## 1 Motivação / Justificativa

Ciente de que nos dias atuais as associações esportivas, por vezes, possuem mais de um centro de treinamento, o que potencializa a dificuldade de reunir e organizar as informações referentes a estes centros, pensou-se em desenvolver uma aplicação visando facilitar o acesso a estas informações de forma organizada e centralizada.

*********************************

## Objetivos

### 2.1 Objetivos Gerais

Desenvolver um sistema web que permita o gerenciamento e divulgação de eventos com intuito de auxiliar o controle de pagamentos dos alunos.

###  2.2 Objetivos Específicos

 Para chegar ao resultado esperado, os seguintes objetivos específicos serão necessários.

+ Aprofundar os conhecimentos sobre a linguagem de programação PHP
+ Estudar o Framework Codigniter
+ Estudar o Framework Bootstrap
+ Estudar a API GoogleMaps 
+ Entender as necessidades do cliente
+ Levantar os requisitos funcionais e não funcionais
+ Desenvolver o diagrama ER
+ Desenvolver a área de visitantes (site)
+ Desenvolver a área administrativa
+ Desenvolver o sistema de geração de relatórios
+ Desenvolver o sistema de geração de gráficos
+ Desenvolver o sistema de controle de acesso dos usuários

*********************************

## 3 Levantamento de Requisitos
As técnicas usadas no levantamento de requisitos foram:
+ Reunião com o cliente
+ Brainstorm
+ Análise de sistemas existentes

### 3.1 Requisitos Funcionais
A seguir serão apresentados os requisitos funcionais:
+ [RF 001] Cadastrar Alunos
+ [RF 002] Cadastrar Professores
+ [RF 003] Cadastrar Modalidade
+ [RF 004] Controlar o acesso dos usuários
+ [RF 005] Gerar relatório de pagamento de todos os alunos
+ [RF 006] Gerar relatório de pagamento de alunos por professor
+ [RF 007] Gerar gráficos de pagamento por centro de treinamento
+ [RF 008] Gerar gráficos de pagamento mensal com todos os centros de treinamento
+ [RF 009] Listar alunos 
+ [RF 010] Permitir pesquisas com filtro por pagamento 
+ [RF 011] Permitir pesquisa com filtro por graduação dos alunos
+ [RF 012] Permitir pesquisa com filtro por centro de treinamento
+ [RF 013] Lançar o pagamento da mensalidade do aluno
+ [RF 014] Registrar eventos participados
+ [RF 015] Lançar presença dos alunos
+ [RF 016] Registrar histórico de aulas
+ [RF 017] Registrar histórico médico dos alunos

### 3.2 Requisitos não Funcionais
A seguir serão apresentados os requisitos não funcionais:
+ [RNF 001] O sistema deve salvar o log de cada usuário com data/hora e alteração feita
+ [RNF 002] O sistema deve ser Web
+ [RNF 003] O sistema deve rodar na versão mais recente dos navegadores mais populares
+ [RNF 004] O sistema deve ter layout responsivo
+ [RNF 005] O sistema deve permitir que as mensalidades sejam vistas somente pelos usuários autorizados de cada região.

*********************************
## 4 Referencial Teórico

### 4.1 Analise de Sistemas Similares
Para o desenvolvimento do sistema foram avaliados dois sistemas existentes no mercado.

O DojoWeb foi o primeiro software a ser analisado, apesar de suprir boa parte das necessidades, ele é um sistema baseado em assinaturas, onde o cliente cria uma conta e paga uma mensalidade para utilizar o serviço. A desvantagem encontrada é que o aplicativo acaba sendo muito genérico, deixando seus módulos enrijecidos para poder atender todo o tipo de cliente. A vantagem do SGAE é que ele é focado em um cliente especifico, podendo ser atualizado de acordo com as necessidades deste.

O segundo sistema analisado foi o IblackBelt, assim como o primeiro ele também é um software web que trabalha através de assinaturas, tendo manos módulos que o DojoWeb, porem ao fazer a assinatura sistema cria um site pré-definido permitindo ao cliente ter mais visibilidade na web. O site disponibilizado pelo SGAE é totalmente customizado para o cliente.

*********************************

## 5 Projeto do Sistema
A proposta do projeto é desenvolver um sistema com o intuito de centralizar as informações pertinentes da rotina do cliente.  

### 5.1 Diagrama ER

<p>Na Figura 1 abaixo vemos o diagrama Entidade Relacionamento (ER), do banco de dados. Ele é composto por vinte e três tabelas, a seguir temos uma lista das principais tabelas com um resumo de seu funcionamento.
Mensalidade : armazena a data de vencimento, data de pagamento e o valor da mensalidade, através dela será gerado relatórios de andamento dos pagamento.
Histórico de aula: recebera um resumo da aula, gravando a data e a turma.
Presença: armazena o aluno, a turma e a data, sendo que o controle será feito pelo campo data, a partir de que aja registro de data o sistema entendera que o aluno estava presente.
Histórico do aluno: recebera uma breve descrição de alguma ocorrência , gravando o tipo de lesão.
Log: é nesta tabela que ficarão salvas todas as movimentações feitas pelo usuário, por exemplo a alteração no cadastro de um aluno.
Permissão: contem todos os tipos de permissões de cada tipo de usuário.
Tipo: recebera os tipos de usuário do sistema.
As tabelas patrocinador, evento e contato são exclusivas da área de visitantes (site), por isso não tem ligação com as tabelas que fazem parte do gerenciador.<p>
  
![](https://raw.githubusercontent.com/MatheusVictoria/imagens/master/Bd_tcc.png)
**Figura 1 - Diagrama ER**

### 5.2 Funcionalidades do Sistema 

<p>
Para exemplificar algumas das funcionalidades do sistema será apresentado a prototipagem das telas referentes a elas iniciando na Figura 2.
<p>

![]()
Figura 2
### Tecnologias Utilizadas

* PHP : 
  <p>Criado inicialmente como uma ferramenta de uso pessoal por Ramus Lerdorf, o PHP (Personal Home Page) era apenas um interpretador de formulários HTML, tornando-se hoje uma das linguagens de programação para Web mais utilizada do mundo. Segundo [Niederauer 2013] a quantidade, diversidade e qualidade de seus recursos, assim como a facilidade de utilização, foram os principais fatores que alavancaram seu uso em grande escala. Pode-se encontrar a documentação na pagina oficial do PHP (http://php.net/docs.php).<p>

* Framework CodeIgniter : 
  <p>O CodeIgniter é um framework PHP open source, mantido no momento pelo _British Columbia Institute of Technology, desenvolvido sobre a arquitetura MVC (Model, View, Control).
  Segundo [Lamin 2017] com o CI, é possível desenvolver sites, APIs e sistemas das mais diversas complexidades, tudo de forma otimizada, organizada e rápida. Suas bibliotecas nativas facilitam ainda mais o processo de desenvolvimento, e ainda permitem ser estendidas	para que o funcionamento se adapte à necessidade de cada projeto.
  Devido ao seu código ser aberto além da instituição responsável, existem muitas comunidades ao redor do mundo que dão suporte ao CI, o que proporciona uma melhor manutenção e eficiência, e facilitando a busca por informações junto com sua robusta documentação encontrada no site oficial do framework(https://codeigniter.com/user_guide).<p>  

* Framework Bootstrap :
  <p>Este framework CSS(Cascading Style Sheets), criado por Mark Otto e Jacob Thornto, foi lançado na Twitter Hackweek que ocorreu na semana de 22 a 29 de outubro de 2011. Conforme [Silva 2015] o Bootstrap é o mais popular framework JavaScript, HTML e CSS para desenvolvimento de sites e aplicações web responsivas e alinhadas com a filosofia mobile first. Torna o desenvolvimento front-end muito mais rápido e fácil. Indicado para desenvolvedores de todos os níveis de conhecimento, dispositivos de todos os tipos e projetos de todos os tamanhos. Mais informações sobre o Bootstrap podem ser encontradas em seu site oficial em inglês (http://getbootstrap.com/)<p>
  
* MySQL:
  <p>O MySql é um Sistema Gerenciador de Banco de dados (SGBD) gratuito mantido atualmente pela Oracle, usando a linguagem Sql como interface.<p>

* API The Postmon (Consulta por CEP):
  <p>Foi utilizada API The Postmon  de consulta por cep, para facilitar o preenchimento de todos os cadastros que contem endereço. As informações referentes podem ser encontradas no endereço eletrônico http://postmon.com.br/. <p>

* API Google Maps:
  <p> Conforme [Google 2017] as APIs do Google Maps fornecem ao seu aplicativo um acesso total ao banco de dados mundial do Google com mais de 100 milhões de listagens de negócios e pontos de interesse. Sendo utilizado no site para auxiliar o visitante na localização dos centros de treinamento mais próximo, mais informações no site https://enterprise.google.com/intl/en_uk/maps/.<p>

*********************************

## Considerações da Banca Anterior

A seguir temos a tabela contendo as considerações e status das ações tomadas.

| **Professor** |                                                **Considerações**                                                |                                        **Status**                                       |
|:---------:|:-------------------------------------------------------------------------------------------------------:|:-----------------------------------------------------------------------------------:|
|  Angelo   |                                        Criar nome para o Sistema                                        | Criado um nome provisório                                                           |
|  Angelo   |                                              vai implantar?                                             | Em análise                                                                          |
|   Angelo  |                           Como assim "O Professor vê as mensalidades"? RNF 005                          | Em análise (cogitando não focar somente no professor mas no centro de treinamento)  |
|   Angelo  |                                      Onde estão os eventos nos RF?                                      | Feito                                                                               |
|   Angelo  |                                    Cronograma depois das tecnologias?                                   | Feito                                                                               |
|   Angelo  |                                         Quem serão os usuários?                                         | Professores e  funcionários, dependendo da estrutura da associação                  |
|   Angelo  |                                        Onde está a complexidade?                                        | Buscando novos recursos (Controle de frequência, Histórico médico dos aluno e etc.) |
|   Angelo  |                                         Controle de frequência.                                         | Feito                                                                               |
|   Carlos  | Ver como exemplo sistema e o que existe na Gracie Academy (Universidade - Kids - Diet - WomanEmpowered) | Em análise                                                  

*********************************
## Cronograma
|                                                                  | Mar | Abr | Mai | Jun | Jul | Ago | Set | Out | Nov | Dez |
|------------------------------------------------------------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|:---:|
| Aprofundar os conhecimentos sobre a linguagem de programação PHP | R  | R    | A   | X   | X   | X   |     |     |     |     |
| Estudar o Framework Codigniter                                   | R   | R   | A   | X   | X   | X   | X   | X   |     |     |
| Estudar o Framework Bootstrap                                    | R   | A   |     |     |     |     |     |     |     |     |
| Estudar a API GoogleMaps                                         |     |     | A   | X   | X   | X   |     |     |     |     |
| Entender as necessidades do cliente                              | R   |     |     |     |     |     |     |     |     |     |
| Levantar os requisitos funcionais e não funcionais               | R   | A   |     |     |     |     |     |     |     |     |
| Desenvolver o diagrama ER                                        | R   | R   | A   |     |     |     |     |     |     |     |
| Desenvolver o CRUD da área administrativa                        | A   | A   | A   | X   | X    |     |     |     |     |     |
| Desenvolver o sistema de controle de frequência                  |     |     |     | X   | X   |     |     |     |     |     |
| Desenvolver sistema  de histórico de aula                        |     |     |     | X   | X   |     |     |     |     |     |
| Desenvolver área de histórico de alunos                          |     |     |     | X   | X   |     |     |     |     |     |
| Desenvolver área de visitantes (site)                            |     |     |     |     | X   | X   |     |     |     |     |
| Desenvolver o sistema de geração de relatórios                   |     |     |     |     | X   | X   | X   |     |     |     |
| Desenvolver o sistema de geração de gráficos                     |     |     |     |     | X   | X   | X   |     |     |     |
| Desenvolver o sistema de controle de acesso dos usuários         |     |     |     |     |     | X   | X   | X   |     |     |
| Escrever Relatório                                               |     |     | X   | X   |     |     |     |     |     |     |
| Escrever Artigo                                                  |     |     |     |     |     |     | X   | X   | X   |     |

### Legenda
+ X - A fazer
+ R - Realizado
+ A - Andamento

*********************************

## Projeto
* [Proposta](https://github.com/MatheusVictoria/Trabalho-de-Conclusao-de-Curso-Fatec-Pelotas/wiki/Proposta)
* [Requisitos](https://github.com/MatheusVictoria/Trabalho-de-Conclusao-de-Curso-Fatec-Pelotas/wiki/Requisitos)
* [Diagrama ER](https://github.com/MatheusVictoria/Trabalho-de-Conclusao-de-Curso-Fatec-Pelotas/wiki/Driagrama-ER)
* [Cronograma](https://github.com/MatheusVictoria/Trabalho-de-Conclusao-de-Curso-Fatec-Pelotas/wiki/Cronograma)
* [Tecnologias Utilizadas](https://github.com/MatheusVictoria/Trabalho-de-Conclusao-de-Curso-Fatec-Pelotas/wiki/Tecnologias-utilizadas)
