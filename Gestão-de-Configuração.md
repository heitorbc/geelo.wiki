## Metodologia

Para controlar as alterações que serão feitas no código, utilizaremos o git mesclando as dinâmicas de Gitflow e Branch de funcionalidade que serão descritas abaixo:

Existirá uma branch “master” que será responsável por conter o código do sistema que está funcionando;
Existirá a branch “desenvolvimento” que será responsável por conter o código do sistema que será testado antes de se unir a branch master;
Será criada uma branch para cada sprint;
No fim do desenvolvimento de cada requisito, a branch do sprint criada se unirá com a branch de desenvolvimento. Serão feitos testes para verificar se após o merge a integridade da build não foi afetada;
Caso tudo esteja funcionando corretamente, a branch de desenvolvimento se unirá com a master;
Quando for feito o commit na branch master, o ambiente de integração contínua (TravisCI) verificará se todos os testes estão passando e em seguida fará o deploy do novo código para o ambiente de testes;
Será utilizada a IDE de desenvolvimento em nuvem Cloud9, permitindo assim o desenvolvimento simultâneo de uma mesma funcionalidade e hospedagem para realização de deploy.

 
## Arquitetura da Integração Contínua e Entrega Contínua
A arquitetura de ferramentas que serão utilizadas na gestão de configuração são apresentadas conforme abaixo:

![](http://i66.tinypic.com/10wo65j.jpg)

A gestão de projeto se dará utilizando as técnicas de projetos Ágeis. O modelo escolhido para a utilização é o Scrum. A ferramenta de gestão a ser utilizada será a ferramenta Taiga, por permitir o controle sobre o backlog de histórias de usuário, gerar rastreabilidade dos requisitos e sua implementação. Além disso, há a possibilidade do acompanhamento de progresso da equipe através de gráfico Burndown, sendo gerado em tempo real. Os sprints terão durações variadas de acordo com as entregas, onde no final de cada ciclo será feita uma apresentação das funcionalidades desenvolvidas ao cliente. 

A ferramenta de comunicação escolhida pela equipe foi o Slack. Esta ferramenta recebe notificações de alteração da ferramenta Github na alteração de código e do Taiga quando acontece alguma alteração no estado das atividades que estão sendo desenvolvidas no Sprint. Além disso permite que a equipe troque mensagens em tempo real disponibilizando chats públicos e privados.

Para o versionamento de código é utilizado sistema git. A ferramenta escolhida é o GitHub, sendo enviado o código desenvolvido para esta ferramenta a cada commit em sua respectiva branch. A ferramenta TravisCI faz a integração automática nos commits da branch master, estando assim rotineiramente o build da aplicação. Além disso, a cada nova modificação no repositório, uma notificação é enviada ao Slack para que a equipe saiba quem realizou as últimas modificações no código e em qual branch ocorreu a mesma.  

O TravisCI é uma ferramenta que se integra com o GitHub para prover um ambiente de integração contínua. Ele é responsável por receber as modificações feitas no repositório, testá-las, enviá-las para o SonarQube. Caso ocorra algum erro nos testes ou de comunicação é disparado um e-mail para todos do projeto informando que a última modificação quebrou o build do sistema.

A ferramenta SonarQube foi escolhida para realizar a medição da qualidade do código do sistema. Analisando o projeto com métricas de qualidade pré-definidas, o Sonar auxilia na gestão das métricas de qualidade definidas pela equipe.

O Cloud9 foi o servidor remoto escolhido pela equipe. Ele é responsável por disponibilizar um ambiente de desenvolvimento em nuvem, onde possa ser realizado os testes das funcionalidades desenvolvidas pela equipe.
 
Para a Entrega contínua, foi configurado um ambiente no Cloud9, onde o cliente pode testar a aplicação assim que uma nova funcionalidade é implementada. No final de um sprint, um membro da equipe integra a branch do sprint a branch  de desenvolvimento, a partir daí a ferramenta TravisCI, cria um ambiente virtual simulando a implantação do sistema em um ambiente de desenvolvimento onde são realizados os testes de comportamento (BDD) e caso tudo esteja funcionando corretamente é exibida uma mensagem de sucesso. Dessa maneira tem-se a garantia de que a nova funcionalidade não afetou o funcionamento do sistema. Em seguida é feita a integração da branch de desenvolvimento com a branch master (principal). O TravisCI realiza os mesmos testes feitos na branch desenvolvimento e em caso de sucesso, envia o código para o SonarQube e por fim realiza o deploy do sistema no Cloud9. Caso o TravisCI não tenha sucesso com os testes, é enviado um alerta ao Slack.
