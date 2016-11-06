
A qualidade de software é um segmento dos fundamentos da engenharia de software que tem como função de assegurar a qualidade do software através da definição e normatização de processos de desenvolvimento. Com isso o gerenciamento de qualidade de software visa garantir que o software tenha um pequeno número de defeitos e que se adeque aos padrões de manutenibilidade, confiabilidade, portabilidade, ect. em vigor. Inclui a definição de padrões para produtos e processos e o estabelecimento de processos para verificar se tais padrões foram seguidos. 


A MPS.BR define algumas métricas de qualidade para o nível F e os resultados esperados são:

* GQA 1. A aderência dos produtos de trabalho aos padrões, procedimentos e requisitos aplicáveis é avaliada objetivamente, antes dos produtos serem entregues e em marcos predefinidos ao longo do ciclo de vida do projeto;
* GQA 2. A aderência dos processos executados às descrições de processo, padrões e procedimentos é avaliada objetivamente;
* GQA 3. Os problemas e as não-conformidades são identificados, registrados e comunicados;
* GQA 4. Ações corretivas para as não-conformidades são estabelecidas e acompanhadas até as suas efetivas conclusões. Quando necessário, o escalamento das ações corretivas para níveis superiores é realizado, de forma a garantir sua solução;

## O Gerenciamento de Qualidade

Assim, para atingir os resultados esperados para gestão de qualidade da MPS.BR alguns padrões foram definidos:

 * Para o código, vamos utilizar alguns padrões de projeto para o JAVA. Também utilizaremos o **Sonar** para analisar o resultado de cada novo push para o GitHub e de acordo com o resultado será avaliada a necessidade de refatoração do código. Tambem foi defino a utilização do BDD durante o desenvolvimento do projeto.

###Desenvolvimento orientado a comportamento (BDD) com Cucumber

O BDD - Behavior Driven Development ( Desenvolvimento Guiado por Comportamento) é uma técnica de desenvolvimento Ágil que encoraja colaboração entre desenvolvedores, setores de qualidade e pessoas não-técnicas ou de negócios num projeto de software. Portanto é uma forma de auto nível para representar os testes do seus sistema, facilitando a participação entre desenvolvedores e stakeholders.
O funcionamento do BDD a equipe de desenvolvedores trabalha juntamente com os usuários e stakeholders para definir as histórias e cenários que os usuários esperam da funcionalidade. Então os usuários ajudam a definir uma gama de exemplos reais e concretos que demostram o que a funcionalidade deve fornecer. Os exemplos são descritos usando uma linguagem simples e que é capaz de ser naturalmente entendido pelos seus usuários e equipe de desenvolvedores, em geral utiliza Cenário (Scenario), Dado (Given), Quando (When) e Então (Then). A figura abaixo mostra os passos do BDD utilizado pela equipe para especificação de uma funcionalidade.

![](https://1.bp.blogspot.com/-6rXR4G4kLLc/WB5TuZTY5FI/AAAAAAAAAX4/ZwFzv5-XI40ifscJ5A2JippvtubSYpFNACLcB/s1600/processoqualidade.png)

###Utilizando o Cucumber

Seguimos os passos do Cucumber que são:

1. Descreva um comportamento em um texto simples;
2. Escreva uma definição dos passos na linguagem Java;
3. Execute e veja os passos falhar;
4. Escreva o código para fazer os passos passar;
5. Se necessário, refatorar o código ou o comportamento descrito;

### Exemplo BDD

Na figura abaixo, temos um exemplo de BDD para validar o RQ001 - "Cadastro de Usuário"

![](http://image.prntscr.com/image/1cfac2c44d5044f682027b20e1a06823.png)

[Imagem Ampliada](http://image.prntscr.com/image/1cfac2c44d5044f682027b20e1a06823.png)


* Para os problemas e não conformidades, será utilizado o **Travis** para analisar as alterações de cada novo pull e ele só permitira que uma atualização seja integrada ao projeto se estiver correta.

* A revisão e inspeção sera realizada na reunião de Sprint, assim cada integrante da equipe explica para o outro o que foi feito. Assim um membro pode inspecionar o código do outro a procura de erros, bugs ou não conformidades.

Assim, com a definição do processo de gerenciamento de qualidade estamos atingindo os seguintes resultados esperados pela gerência de qualidade da MPS-BR. Que tem como o propósito do processo Garantia da Qualidade é assegurar que os produtos de trabalho e a execução dos processos estejam em conformidade com os planos, procedimentos e padrões estabelecidos.