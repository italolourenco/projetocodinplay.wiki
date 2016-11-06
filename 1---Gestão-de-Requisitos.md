## Descrição do Problema

A programação é uma das matérias mais importantes de um curso de computação, com ela o aluno pode propor soluções para os mais variados tipos de problemas. Mas aprendizagem de programação pode ser um processo complicado e custoso. Falta de raciocínio lógico e matemático, motivação, pouco interesse de estudo por parte dos alunos, são alguns fatores que dificultam o aprendizado. Aulas pouco atrativas, ensino tradicional e dificuldade em perceber as dúvidas individuais de cada aluno são os pontos que atrapalham o ensino de programação por parte dos professores.

Em cenários desse tipo, muito se tem discutido sobre o uso de outras estratégias pedagógicas como, por exemplo, a gamificação. Sendo assim, visando tornar o processo de aprendizagem de programação mais simples, dinâmico, divertido e menos estressante estamos propondo a implementação da plataforma Codinplay.

O Codinplay é uma plataforma online e para ter acesso aos recursos do sistema os usuários deverão realizar um cadastro informando seus dados pessoais como, nome, email, e instituição. Os usuários poderão realizar atividades de programação dentro da plataforma para conquistar pontos e avançar sua patente e nível de atividades dentro do sistema. As atividades estão agrupadas de acordo com a sua dificuldade e tema. Esses grupos de atividades estão definidos como tarefas e cada tarefa pertence a um nível. Inicialmente a plataforma é composta por 3 níveis: Newbie, Veterano e Lenda. Cada nível contém um nome, pontuação total, descrição dos temas abordados e 3 tarefas. Uma tarefa possui um nome, uma descrição, pontuação máxima e várias atividades. Cada atividade possui a definição do problema, as alternativas de resposta, a resposta certa e pontuação.

Para obter pontuação extra o usuário poderá realizar os desafios semanais. Um desafio semanal e composto por uma descrição do problema, pontuação, alternativas de resposta, resposta certa e um status. Um desafio semanal está associado a uma tarefa. A plataforma também conta com um sistema de ranking onde o usuário poderá visualizar a pontuação de outros usuários e avaliar seu desempenho. Além disso, o usuário poderá entrar em contato com os administradores do sistema enviando alguma mensagem de reclamação, dúvida ou sugestão.

O Codinplay também conta com uma interface para os administradores do sistema, um administrador possui nome, email e senha. O administrador poderá realizar o cadastro de instituições, atividades e desafios semanais. O administrador também tem a possibilidade de visualizar o ranking com informações mais detalhadas.

## Apresentação da necessidade do projeto

Para demonstrar a necessidade do projeto vamos utilizar o Value-proposition:

![](http://image.prntscr.com/image/60fd036c39af4eb58f340e237659a2ec.png)

Primeiro, vamos analisar o lado direito, o perfil do cliente:

O bloco tarefas do cliente tem como finalidade descrever tudo o que os possíveis usuários do sistema precisam realizar, como solucionar problemas, estudar programação e interagir com outros estudantes.

O bloco das dores descreve os medos e riscos relativos às tarefas do usuário. Analisando o público alvo percebemos que os seus medos são relacionados a: Não acompanhar o ritmo da turma que muitas vezes está associado a não conseguir entender a matéria da forma que o professor explica em sala. Dificuldades para encontrar material de estudo de fácil uso e qualidade, não aprender programação e ser visto como um aluno ou programador ruim. Gerando assim um alto nível de estresse e tensão fazendo com que o contato dele com a programação seja muito difícil e problemático.

O bloco de ganhos aborda os resultados que os usuários querem alcançar, ou seja, os nossos possíveis usuários estão em busca de satisfação com o curso que ele escolheu, bem estar, ter bons momentos de estudo e ser visto como um bom aluno e programador.

Agora, vamos analisar o lado esquerdo, o mapa de valor:

O bloco analgésicos tem como finalidade mostrar como o produto aliviam as dores do cliente. Por tanto o Codinplay pode atacar as dores do cliente com: Gamificação, criando um ambiente mais estimulante e dinâmico, com uma interface amigável e de fácil uso e com tarefas interessantes e niveladas de acordo com o seu nível e interesse.

O bloco criadores de ganhos descreve como o produto cria ganhos para o cliente. O Codinplay gera para o usuário, a possibilidade de aprender ou melhorar suas habilidades de programação de uma maneira mais simples e agradável.

O bloco produtos e serviços lista todos os produtos e serviços em torno dos quais uma proposta de valor é construída. Em nosso caso, estamos definindo a proposta de valor para a plataforma CodinPlay.

## Especificação dos Requisitos

Para o levantamento de requisitos vamos utilizar histórias de usuário. Uma história de usuário e caracterizada como uma curta e simples descrição da necessidade de um usuário. Neste trabalho uma história e formada por um identificador único, um nome e o corpo da história.

![](http://image.prntscr.com/image/3c769d8ebf0e484196eaaba40eff7c0e.png)

## Exemplificação do Domínio

Para exemplificar o domínio do problema, vamos utilizar o diagrama de classes. No diagrama abaixo podemos verificar as principais entidades e relacionamentos da plataforma Codinplay. 

![](https://4.bp.blogspot.com/--DYa4b0NygQ/WB4UWLv61NI/AAAAAAAAAXo/Gg9pFsgfHvE8VVJETeY5K3ocpHhKRZGbwCLcB/s1600/Diagrama%2BProblema%2BCardinalidade.png)

## Rastreabilidade de requisitos

Utilizando a matriz de rastreabilidade, podemos compreender todo o impacto das mudanças e alterações no projeto e com isso podemos tomar decisões corretas, por já possuir uma análise de impacto completa e confiável. Com a matriz, facilmente conseguimos identificar quantos e quais requisitos são afetados por qualquer alteração no sistema, e assim tornamos nossa avaliação de impacto muito mais eficaz.

![](http://image.prntscr.com/image/96f4e68235d64a5186a5290ce7758044.png)

### Mapa de Histórias

Com o mapa de histórias podemos descrever a relação de precedência entra as histórias de usuário, assim fica mais claro e objetivo analisar qual história deve ser executada antes da outra facilitando o planejamento do projeto. A figura abaixo apresenta o Mapa de Histórias do projeto Codinplay, a seta indica a relação de dependência entre as histórias de usuário. Por exemplo, a história "RQ - 012 - Atualizar Perfil" só poderá ser executada depois que a historia "RF - 001 - Cadastro de usuário" for concluída. 
![](http://image.prntscr.com/image/b36e4752760e4e3b9ea4de83c96b8e08.png)

