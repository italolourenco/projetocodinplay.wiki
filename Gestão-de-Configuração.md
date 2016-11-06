
***

O controle de configuração é o processo de garantia de que versões de sistemas e componentes sejam registradas e mantidas para que as mudanças possam ser gerenciadas e todas as versões de componentes sejam identificadas e armazenadas.
Utilizamos a gestão configuração para atender as inevitáveis mudanças que ocorrem ao decorrer do projeto. Com um conjunto de procedimentos que permite a absorção ordenada das mudanças inerentes ao desenvolvimento do CodinPlay, mantendo a integridade e estabilidade durante todo o seu projeto.

## Gerenciamento de mudanças

Manter o acompanhamento das solicitações do cliente e desenvolvedores por mudanças no software, definir o impacto de fazer tais mudanças utilizando a matriz de rastreabilidade de requisitos, bem como decidir se e quando as mudanças devem ser implementadas pelo backlog.

![](http://image.prntscr.com/image/ea98e88f613c495a8af699fc632f87e2.png)

O processo de mudança tem início com a atividade de necessidade de mudança que pode ser um desejo de alteração de alguma funcionalidade por parte do cliente ou algo que precisam ser melhor especificadas ou pensadas por parte da equipe de desenvolvimento. Na atividade seguinte, documentar necessidade, a necessidade de mudança é adicionada em uma lista de pendências. A lista de pendências, será utilizada na reunião de sprint, onde cada mudança será analisada e o cálculo de impacto será feito através da matriz de rastreabilidade, a equipe de desenvolvimento e o product owner deve chegar a um acordo para aceitar ou não a mudança. Caso a mudança seja aprovada o plano do projeto (backlog e sprints) para atender a nova necessidade. Assim, com a definição do processo de gerenciamento de mudanças estamos atingindo os seguintes resultados esperados pela gerência de requisitos da MPS-BR:

* GRE 1. O entendimento dos requisitos é obtido junto aos fornecedores de requisitos; 
* GRE 2. Os requisitos são avaliados com base em critérios objetivos e um comprometimento da equipe técnica com estes requisitos é obtido; 
* GRE 3. A rastreabilidade bidirecional entre os requisitos e os produtos de trabalho é estabelecida e mantida; 
* GRE 4. Revisões em planos e produtos de trabalho do projeto são realizadas visando identificar e corrigir inconsistências em relação aos requisitos;
* GRE 5. Mudanças nos requisitos são gerenciadas ao longo do projeto

## Gerenciamento de versões

Manter o acompanhamento de várias versões  de componentes do sistema e assegurar que as mudanças nos componentes, realizadas por diferentes membros do time de desenvolvedores, não interferem uma nas outras.

### Politica de Gestão de Código

A equipe de desenvolvimento do projeto Codinplay e composta por duas pessoas com um alto nível de comunicação e dinâmica de trabalho. Por tanto, optamos por realizar o controle do código através do **Forking** em conjunto com o **Pull Request**. Assim cada contribuidor terá o seu repositório através do Forking e as alterações serão integradas usando o Pull Request.

Vamos utilizar a ferramenta **Slack** para que toda a comunicação de desenvolvimento esteja centralizada em apenas um canal. No Slack integramos o **Travis**, **GitHub**, **Sonar** e **Taiga**.

## Verificação da Integridade do Sistema

A integração será realizada através de scripts que automatizam a construção de testes, a ferramenta que utilizaremos será o Travis que acompanha o controle de versão do projeto.


***
