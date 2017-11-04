![logosenac](http://187.7.106.14:7963/uploads/grupo-projeto-de-desenvolvimento/app_buylist/b26773d2e2/logosenac.jpg)

## Título
### SGAE - Sistema de Gerenciamento de Associações Esportivas

#### Matheus Silva Victoria - matheussvictoria2@gmail.com

*********************************

## Orientador Informal
#### Prof. Me. Gladimir Ceroni Catarino
*********************************



## 1. Introdução
<p> A prática de esportes está cada vez mais presente na vida da população brasileira, com isso a indústria esportiva está crescendo e junto com ela os clubes e as associações que tem como objetivo disponibilizar locais para esta prática. </p>

<p> Junto com todo esse processo de desenvolvimento, as associações esportivas, muitas vezes, precisam de mais espaço, não somente para dar um maior conforto para seu público, como também trazer novas modalidades, o que é muito comum para poder atrair outros públicos. Junto a isso a expansão de território também acaba sendo importante. Por vezes é necessário ter mais de um centro de treinamento, na mesma cidade ou em outras, e nesse ponto começam as dificuldades com a organização de dados e as tomadas de decisões. </p>

<p> Centralizar esses dados torna-se fundamental para a continuidade do crescimento dessas organizações. Um sistema de informação que possa organizar, centralizar e agilizar essas informações é de grande ajuda nessa nova fase. Por isso se tem como objetivo desenvolver um sistema web que alcance tais necessidades. </p>

*********************************

## 2. Motivação / Justificativa

<p> Ciente de que nos dias atuais as associações esportivas, por vezes, possuem mais de um centro de treinamento, o que potencializa a dificuldade de reunir e organizar as informações referentes a estes centros, pensou-se em desenvolver uma aplicação visando facilitar o acesso a estas informações de forma organizada e centralizada. </p>

*********************************

## 3. Referencial Teórico

<p> A indústria esportiva tem tido um crescimento considerável nos últimos anos. O professor Istvan Karoly Kasnar, durante a reunião do Comitê da Cadeia Produtiva do Desporto, argumentou que "Prática esportiva representa 1,9% do Produto Interno Bruto (PIB) brasileiro" [FIESP 2013].</p>
<p> No ano de 2015 o IBGE (Instituto Brasileiro de Geografia e Estatística) fez uma pesquisa e observou que 61,3 milhões de pessoas de 15 anos ou mais de idade praticavam algum tipo de esporte ou atividade físicas. </p>

<p> Junto aos fatos que mostram o crescimento da prática esportiva e seus derivados, as associações esportivas, foco deste trabalho, precisam não somente para acompanhar esse desenvolvimento, mas para ter um melhor atendimento a esta demanda, expandir seus espaços, como por vezes abrir filiais em outras cidades, trazendo a necessidade da utilização de sistemas de informação para poder organizar seus dados agilizando as tomadas de decisão. </p> 

### 3.1 Análise de Sistemas Similares
<p> Para o desenvolvimento do sistema foram avaliados dois sistemas existentes no mercado.
O DojoWeb foi o primeiro software a ser analisado, apesar de suprir boa parte das necessidades, ele é um sistema baseado em assinaturas. O cliente precisa criar uma conta e pagar uma mensalidade para utilizar o serviço. A desvantagem encontrada é que o aplicativo acaba sendo muito genérico, deixando seus módulos enrijecidos para poder atender todo o tipo de cliente. Em comparação ao DojoWeb, o SGAE, sistema aqui proposto, traz a vantagem de ser focado em um cliente específico, podendo ser atualizado de acordo com as necessidades deste. </p>

<p> O segundo sistema analisado foi o IblackBelt. Assim como o primeiro ele também é um software web que trabalha através de assinaturas, tendo menos módulos que o DojoWeb, porém, ao fazer a assinatura, o sistema cria um site pré-definido permitindo ao cliente ter mais visibilidade na web. Em contrapartida, o site disponibilizado pelo SGAE é customizado para o cliente. </p>

### 3.2 Objetivos

####3.2.1 Objetivos Gerais
<p> Este projeto tem como objetivo geral desenvolver um sistema web que permita o gerenciamento e centralização das informações pertinentes da rotina da Associação Ippon Amigos do Judô (ASSIAJU), e também o desenvolvimento de uma área para a divulgação de eventos. </p>

####3.2.2 Objetivos Especificos 
<p> Para chegar ao resultado esperado, os seguintes objetivos específicos serão necessários:

+ Aprofundar os conhecimentos sobre a linguagem de programação PHP
+ Estudar o _Framework CodeIgniter_ 
+ Estudar o _Framework Bootstrap_ 
+ Estudar a API _GoogleMaps_ 
+ Entender as necessidades do cliente
+ Levantar os requisitos funcionais e não funcionais
+ Desenvolver o diagrama ER
+ Desenvolver a área de visitantes (site)
+ Desenvolver a área administrativa
+ Desenvolver o sistema de geração de relatórios
+ Desenvolver o sistema de geração de gráficos
+ Desenvolver o sistema de controle de acesso dos usuários
</p>

*********************************

## 4. Projeto do Sistema
<p> A proposta do projeto é desenvolver um sistema com o intuito de centralizar as informações pertinentes da rotina do cliente e uma área para a divulgação de eventos. </p>

### 4.1 Levantamento de Requisitos
<p> As técnicas usadas no levantamento de requisitos foram: </p>

+ Reunião com o cliente
+ Brainstorm
+ Análise de sistemas existentes

### 4.2 Requisitos Funcionais
<p> A seguir serão apresentados os requisitos funcionais: </p>

+ **[RF 001] Cadastrar alunos**
+ **[RF 002] Cadastrar professores**
+ **[RF 003] Cadastrar modalidade**
+ **[RF 004] Cadastrar usuários**
+ **[RF 005] Cadastrar tipo de usuários**
+ [RF 006] Controlar o acesso dos usuários
+ [RF 007] Gerar relatório de pagamento de todos os alunos
+ [RF 008] Gerar relatório de pagamento de alunos por professor
+ [RF 009] Gerar gráficos de pagamento por centro de treinamento
+ [RF 010] Gerar gráficos de pagamento mensal com todos os centros de treinamento
+ **[RF 011] Listar alunos**
+ [RF 012] Permitir pesquisas com filtro por pagamento
+ **[RF 013] Permitir pesquisa com filtro por graduação dos alunos**
+ **[RF 014] Permitir pesquisa com filtro por centro de treinamento**
+ [RF 015] Lançar o pagamento da mensalidade do aluno
+ **[RF 016] Registrar eventos participados**
+ **[RF 017] Lançar presença dos alunos**
+ **[RF 018] Registrar histórico de aulas**
+ **[RF 019] Registrar histórico médico dos alunos**

### 4.3 Requisitos não Funcionais
<p> A seguir serão apresentados os requisitos não funcionais: </p>

+ [RNF 001] O sistema deve salvar o log de cada usuário com data/hora e alteração feita
+ [RNF 002] O sistema deve ser Web
+ [RNF 003] O sistema deve rodar na versão mais recente dos navegadores mais populares
+ [RNF 004] O sistema deve ter layout responsivo
+ [RNF 005] O sistema deve permitir que as mensalidades sejam vistas somente pelos usuários autorizados de cada região.

### 4.4 Diagrama ER
<p> Na Figura 1 abaixo vemos o diagrama Entidade Relacionamento (ER), do banco de dados. Ele é composto por vinte e três tabelas. A seguir temos uma lista das principais tabelas com um resumo de seu funcionamento: </p>
 
+ **Mensalidade**: armazena a data de vencimento, data de pagamento e o valor da mensalidade. Através dela serão gerados relatórios de andamento dos pagamentos.
+ **Histórico de aula**: receberá um resumo da aula, gravando a data e a turma.
+ **Presença**: armazena o aluno, a turma e a data. O controle será feito pelo campo data, ou seja, sempre que houver um registro de data o sistema entenderá que o aluno esteve presente na aula.
+ **Histórico do aluno**: receberá uma breve descrição de alguma ocorrência, gravando o tipo de lesão.
+ **Log**: é nesta tabela que ficarão salvas todas as movimentações feitas pelo usuário, por exemplo a alteração no cadastro de um aluno.
+ **Permissão**: contém todos os tipos de permissões de cada tipo de usuário.
+ **Tipo**: recebera os tipos de usuário do sistema.

<p> As tabelas Patrocinador, Evento e Contato são exclusivas da área de visitantes (site), por isso não tem ligação com as tabelas que fazem parte do gerenciador. </p>
 
![](https://raw.githubusercontent.com/MatheusVictoria/imagens/master/Bd_tcc.png)
**Figura 1 – Diagrama ER**

### 4.5 Diagrama de Casos de Uso
<p> A seguir temos o diagrama de casos de uso, Figura 2, onde pode-se identificar quatro atores. O aluno tem somente a função de registrar a sua presença através de um cartão contendo um QRCode específico. O professor poderá fazer o registro de histórico de aula, registro de ocorrência de um aluno, caso haja a necessidade, e também registrar a presença do aluno caso ele não tenha seu código ainda. O administrador fará uso dos módulos de cadastro de aluno, cadastro de professores, cadastro de modalidades, cadastro de centro de treinamentos e gerar relatórios. O gerente, por sua vez, realizará todas as funções do administrador e será o responsável por cadastrar novos usuários e novos tipos de usuários. </p>

![](https://raw.githubusercontent.com/MatheusVictoria/imagens/9f6d1a731797f414d089052dea092d16306169d8/diagrama%20de%20casos%20de%20uso.jpg)

**Figura 2 – Diagrama de casos de uso**

### 4.6 Tecnologias Utilizadas

**PHP**
 <p> Criado inicialmente como uma ferramenta de uso pessoal por Ramus Lerdorf, o PHP (_Personal Home Page_) era apenas um interpretador de formulários HTML, tornando-se hoje uma das linguagens de programação para Web mais utilizada do mundo, Segundo [Niederauer 2013]. </p>
 
 > <p> A quantidade, diversidade e qualidade de seus recursos, assim como a facilidade de utilização, foram os principais fatores que alavancaram seu uso em grande escala. </p>
 <p>Pode-se encontrar a documentação na página oficial do PHP (http://php.net/docs.php). </p>

**_Framework CodeIgniter_**
 <p> O CodeIgniter é um framework PHP open source, mantido no momento pelo British Columbia Institute of Technology, desenvolvido sobre a arquitetura MVC (Model, View, Control), Segundo [Antunes 2017]. </p>

 > <p> Com o CI, é possível desenvolver sites, APIs e sistemas das mais diversas complexidades, tudo de forma otimizada, organizada e rápida. Suas bibliotecas nativas facilitam ainda mais o processo de desenvolvimento, e ainda permitem ser estendidas para que o funcionamento se adapte à necessidade de cada projeto. </p>
 <p> Devido ao seu código ser aberto além da instituição responsável, existem muitas comunidades ao redor do mundo que dão suporte ao CI, o que proporciona uma melhor manutenção e eficiência, e facilita a busca por informações junto com sua robusta documentação encontrada no site oficial do framework (https://codeigniter.com/user_guide). </p>  

**_Framework Bootstrap_**
 <p> Este framework CSS (Cascading Style Sheets), criado por Mark Otto e Jacob Thornto, foi lançado no evento Twitter Hackweek que ocorreu na semana de 22 a 29 de outubro de 2011, Conforme [Silva 2015]. </p> 

 > <p>O Bootstrap é o mais popular framework JavaScript, HTML e CSS para desenvolvimento de sites e aplicações web responsivas e alinhadas com a filosofia mobile first. Torna o desenvolvimento front-end muito mais rápido e fácil. Indicado para desenvolvedores de todos os níveis de conhecimento, dispositivos de todos os tipos e projetos de todos os tamanhos. </p>
 <p> Mais informações sobre o Bootstrap podem ser encontradas em seu site oficial em inglês (http://getbootstrap.com/). </p>
  
**MySQL**
 <p> O MySql é um Sistema Gerenciador de Banco de dados (SGBD) gratuito mantido atualmente pela Oracle, usando a linguagem SQL como interface. </p>

**API ViaCep (Consulta por CEP)**
 <p> Foi utilizada API ViaCep de consulta por cep, para facilitar o preenchimento de todos os cadastros que contem endereço. As informações referentes podem ser encontradas no endereço eletrônico (https://viacep.com.br/). </p>

**API _Google Maps_**
 <p> Conforme [Google 2017],
 
> as APIs do _Google Maps_ fornecem ao seu aplicativo um acesso total ao banco de dados mundial do _Google_ com mais de 100 milhões de listagens de negócios e pontos de interesse.</p>
 <p>Sendo utilizado no site para auxiliar o visitante na localização dos centros de treinamento mais próximo, outas informações no site (https://enterprise.google.com/intl/en_uk/maps). </p>

### 4.7 Funcionalidades do Sistema 

<p> Para exemplificar algumas das funcionalidades do sistema será apresentada a prototipagem das telas referentes a elas iniciando na Figura 3. Conforme à Figura 3, temos o cadastro de centro de treinamento onde são colocadas as principais informações sobre cada local. </p>

![](https://raw.githubusercontent.com/MatheusVictoria/imagens/master/Cadastro_Ct.png)
**Figura 3 – Tela de cadastro de treinamento**

<p> Na Figura 4 vemos a tela de graduações contendo uma tabela com a relação das graduações e um ícone que direciona para a tela de edição. </p>

![](https://raw.githubusercontent.com/MatheusVictoria/imagens/master/Lista_gradua%C3%A7%C3%A3o.png)
**Figura 4 – Tela de lista de graduações**

<p> Temos na Figura 5 o cadastro de usuários. Neste formulário poderão ser incluídos o nome e a senha para acesso ao sistema, o tipo de usuário que fará o controle de acesso, ou seja, é através dele que o sistema saberá com quais módulos o usuário poderá interagir, e o campo ativo que será responsável por verificar se o usuário está sendo ou não utilizado. </p>

![](https://raw.githubusercontent.com/MatheusVictoria/imagens/master/Cadastro_Usuario.png)
**Figura 5 – Tela de cadastro de usuários**

### 4.8 Cronograma
|                                                                  | Mar | Abr | Mai | Jun | Jul | Ago | Set | Out | Nov | Dez |
|------------------------------------------------------------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|:---:|
| Aprofundar os conhecimentos sobre a linguagem de programação PHP | R  | R    | R   | R   | R   | R | R |   A  |     |     |
| Estudar o Framework CodeIgniter                                   | R   | R   | R   | R   | R   |  R  | A   | X   |     |     |
| Estudar o Framework Bootstrap                                    | R   | R   | R    | R    |     |     |     |     |     |     |
| Estudar a API GoogleMaps                                         |     |     |   |    |    | R   |  R   |  A   |  X   |     |
| Entender as necessidades do cliente                              | R   |     |     |     |     |     |     |     |     |     |
| Levantar os requisitos funcionais e não funcionais               | R   | R   |     |     |     |     |     |     |     |     |
| Desenvolver o diagrama ER                                        | R   | R   | R   |     |     |     |     |     |     |     |
| Desenvolver o CRUD da área administrativa                        | R   | R   | R   |R   | R    |     |     |     |     |     |
| Desenvolver o sistema de controle de frequência                  |     |     |     |    |    |     |     |  X   | X    |     |
| Desenvolver sistema  de histórico de aula                        |     |     |     |    |    |  A   |  X   |     |     |     |
| Desenvolver área de histórico de alunos                          |     |     |     |    |    | A    |  X   |     |     |     |
| Desenvolver área de visitantes (site)                            |     |     |     |     |    |    |  X   |  X   |     |     |
| Desenvolver o sistema de geração de relatórios                   |     |     |     |     |    |    | X   |  X   |     |     |
| Desenvolver o sistema de geração de gráficos                     |     |     |     |     |    |    | X   |  X   |     |     |
| Desenvolver o sistema de controle de acesso dos usuários         |     |     |     |     |     |    |    | X   |  X   |     |
| Desenvolver o sistema de pagamento de mensalidade dos alunos         |     |     |     |     |     |    |    | X   |  X   |     |
| Escrever Relatório                                               |     |     | R   | R   |     |     |     |     |     |     |
| Escrever Artigo                                                  |     |     |     |     |     |     | A   | X   | X   |     |

##### Legenda
+ X – A fazer
+ R – Realizado
+ A – Andamento

*********************************

## 5. Considerações da Banca Anterior

A seguir temos a tabela contendo as considerações e status das ações tomadas.

| Professor |                       Sugestões                      |                            Status                            |
|:---------:|:----------------------------------------------------:|:------------------------------------------------------------:|
|  Angelo   |                Melhorar README             | Será realizado até o final do projeto |
|  Angelo   |                Colocar título do sistema na Wiki             | Realizado                                                        |
|   Angelo  |   Não encontrei os sistemas similares  | Durante o desenvolvimento artigo será melhorado a escrita sobre o assunto                                      |
|   Angelo  |             Motivação/Justificativa praticamente sem conteúdo            | Durante o desenvolvimento artigo será melhorado a escrita sobre o assunto                      |
|  Luzzardi   |       Integrantes do Grupo? (Wiki) | Realizado                                             |
|   Luzzardi  |                Separar Objetivo Geral dos Objetivos Específicos                | Durante o desenvolvimento artigo será melhorado a escrita sobre o assunto                                  |
|  Luzzardi | Texto deve ser impessoal (Temos deve ser Tem-se, ...)|                As correções de escrita serão feitas durante o desenvolvimento do artigo                      |
| Luzzardi  |  Reescrever a Motivação/Justificativa                                 |                       Durante o desenvolvimento artigo será melhorado a escrita sobre o assunto                                        |
| Luzzardi  | Considerações da Banca: "Ralizado" |              Realizado                                                |  
| Luzzardi  | Pequena correção nas referências |              Realizado                                                |  

| Luzzardi  | Botão para trocar o Captcha? |              Em processo de desenvolvimento                                                |  



*********************************


## 6. Referências

<p>ANTUNES, Jonathan L. CodeIgniter Produtividade na criação de aplicações web PHP. Casa do Código 2017 <p>

<p>Boostrap (2017). Disponível em: < http://getbootstrap.com/ >. Acesso em: 29/4/2017<p>

<p>CodeIgniter(2017). Disponível em: < https://www.codeigniter.com/ >. Acesso em: 10/03/2017<p>

<p>Fiesp (2017) Federação das Industrias do Estado de São Paulo Disponível em: < http://www.fiesp.com.br/noticias/pratica-esportiva-representa-19-do-pib-brasileiro-afirma-professor-da-fgv-durante-reuniao-da-comissao-da-cadeia-produtiva-do-desporto-da-fiesp/. Acesso em: 17/06/2017 ><p>

<p>GoogleMaps API (2017). Disponível em: < https://enterprise.google.com/intl/en_uk/maps/ >. Acesso em: 13/05/2017<p>

<p>IBGE(2017) Instituto Brasileiro de Geografia e Estatísticas. Disponível em : < http://www.ibge.gov.br/home/presidencia/noticias/imprensa/ppts/00000029561305112017134017762895.pdf >, Acesso em: 15/06/2017<p> 

<p>Mysql (2017). Disponível em: < https://www.mysql.com/ >. Acesso em: 02/04/2017<p>

<p>PHP (2017). Disponível em: < http://php.net/ >. Acesso em: 30/3/2017<p>

<p>Republica Virtual (2017). Disponível em: < http://www.republicavirtual.com.br/cep/index.php >. Acesso em: 23/06/2017<p>

<p>SILVA, Mauricio S.. Bootstrap 3.3.5 . Novatec 2015 <p>







