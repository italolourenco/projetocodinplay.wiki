## Projeto detalhado

## Exemplificação da Solução

![](https://1.bp.blogspot.com/-nVc_iMBkV9U/WB4UWIGiMlI/AAAAAAAAAXk/KrJIGM31XLgeavfvO8IZrxpVKsXS_0FNgCLcB/s1600/Diagrama%2Bde%2BSolucao%2BCardinalidade.png)

## Personas

![](https://2.bp.blogspot.com/-zXbBHCQUdGk/V_AUkuX0kkI/AAAAAAAAAU8/lyR7bgIK5DYaese8gvc7KhMWEdh1RAMmACLcB/s1600/personas.png)

## Definição da arquitetura de software

Para a implementação deste trabalho vamos utilizar a arquitetura em camadas. O padrão de arquitetura em três camadas separa as funcionalidades de uma aplicação visando tornar o sistema mais flexível, possibilitando a alteração de forma independente em cada uma das camadas, sendo elas:
* Camada de apresentação: Essa é uma das camadas mais importantes das aplicações. É nela onde serão produzidas e enviadas todas as requisições à lógica Java. Nela também se concentram o gerenciamento de sessões, preferências salvas (cookies), eventos e efeitos gráficos. Nessa camada vamos utilizar o framework JSF.
* Camada de negócio: Essa camada representa o intermédio das demais na aplicação. é ela quem liga tudo que acontece na tela ao banco de dados, e além disso tem o papel de fazer validações, conversões e tratamento de exceções.
* Camada de persistência: Essa camada é responsável pela manipulação da estrutura de armazenamento de dados - executando inclusões, remoções, atualização e consultas. Isola o resto do sistema do mecanismo de persistência utilizado.

A arquitetura em camadas foi escolhida pela capacidade que ela oferece em dividir a aplicação em módulos o mais independente possível, por reduzir o custo de manutenção da aplicação e por permitir que funcionalidades sejam acrescentadas sem impactar nas já existentes.

![](http://image.prntscr.com/image/9b0cd26be776425f8a9f27dbf362b95f.png)

## Descrição da tecnologia Utilizada

![](https://2.bp.blogspot.com/-EPUSyKYiryc/V_AgjtEbXuI/AAAAAAAAAWo/l6sDMcf3l5E-MvJkneh6ZsUq2fsFKi7LgCLcB/s1600/tecnologiascolor.png)

## Descrição dos padrões de projeto Utilizados

**Front Controller:** O objetivo do Front Controller é centralizar o processamento de requisições em uma única fachada. Front Controller permite criar uma interface genérica para processamento de comandos.O Padrão front controller vai ser usado para centralizar o processamento de todas as requisições recebidas pela camada de apresentação para controlar a navegação entre os objetos de visão.

**Padrão Command:** O padrão Command separa o mecanismo que trata a solicitação (request) do serviço que realiza a tarefa a ser executada.  Vai ser implementado para definir qual lógica de negócio será utilizada de acordo com a solicitação do usuário.

**Padrão Singleton:** Esse padrão tem como objetivo criar apenas uma única instância do seu próprio tipo. Ele será utilizado junto com o padrão Front Controller para que existe apenas uma fachada para o processamento de requisições

**Padrão MVC:** O MVC é um padrão arquitetural que existe para facilitar a manutenção, a adição de funcionalidades e testabilidade da aplicação. Com ele vamos separar a logica de negócios (Model) da interface com o usuário(View) e o fluxo da aplicação (Control).

### Tela 01 - Acesso ao site / Login

![](https://3.bp.blogspot.com/-YEnoHlaNQfc/V_AXqxAyf7I/AAAAAAAAAVw/avWj9iKpRM8eOpwD0wp2rX1o9pJSF4NYgCLcB/s1600/login-print.PNG)

Essa é a tela inicial da plataforma CodinPlay. Através dela o usuário poderá acessar a sua conta ou criar uma nova. O usuário ou administrador do sistema deve fornecer seus dados de login e senha, o sistema por sua vez, deve verificar se o usuário ou administrador existe e se os dados são válidos. Se os dados fornecidos estiverem corretos, o usuário será encaminhado para a “Tela 03 - Principal / Home Usuário”. Caso ocorra algum problema, o usuário deve ser notificado com o respectivo motivo. Já o administrador será redirecionado para a tela Tela 12 - Principal / Home Administrador.

### Tela 02 - Cadastro

![](https://4.bp.blogspot.com/-k1wH2CSlkiQ/V_AXqJQxUZI/AAAAAAAAAVY/3lAfIB6ujCgf-diKTRI27b1O-O_Urh19wCLcB/s1600/cadastro-print.PNG)

Caso seja um novo usuário no sistema, ele irá selecionar a opção “Registrar-se” e será direcionado para a tela de cadastro. Nesta tela o usuário deve informar todos os campos solicitados, o sistema por sua vez deve validar os dados inseridos e verificar se já existe um usuário com os mesmos dados. Com os dados validados e verificados o sistema deve gerar uma mensagem de sucesso informando que a sua conta foi criada com sucesso e o usuário será encaminhado para a “Tela 01 - Acesso ao site / Login”. Se algum erro for encontrado o sistema deve notificar o usuário o motivo de não criar a conta.

###Fluxo de processo autenticação

![](https://1.bp.blogspot.com/-97A37r2Sj00/V_Agi_vq-2I/AAAAAAAAAWY/IwjvLRLK0x0B_aoEAEkMSudczKfDARIkgCLcB/s1600/Capturar.PNG)

### Tela 03 - Principal / Home Usuário

![](https://3.bp.blogspot.com/-Hja-2AkdwwU/V_AXrAT1Q3I/AAAAAAAAAV4/W3MEVw3XJ288PsDXXsl_waSRm2MQbrLHwCLcB/s1600/principalprint.png)

Essa é a tela principal no sistema CodinPlay. Nela, o usuário possui todas as informações necessárias para utilizar o sistema. O usuário pode visualizar seus dados como, nome, instituto, sua patente dentro do sistema e seu nível. Nesta tela, ele também possui um menu de navegação para o acesso de todos os recursos do sistema, além das opções de “Editar Perfil”, “Desafio Semanal”.

### Tela 04 - Resolução do Desafio Semanal

![](https://3.bp.blogspot.com/-uaxSvlkyrg8/V_AXp3TizeI/AAAAAAAAAVU/YRZqbnoOQnc3aU9hJQHIyCo0f5Nd55UrwCLcB/s1600/ResDesSemanalPrint.png)

Na “Tela 03 - Principal / Home Usuário”, caso o usuário selecione a opção “Iniciar” na sessão “Desafio Semanal” ele será direcionado para a “Tela 04 - Resolução Desafio Semanal”. Nesta tela, o usuário encontrará informações mais detalhadas sobre o desafio, como o seu nome, nível e pontuação. Ele também poderá visualizar a descrição do problema do desafio e enviar uma resposta. 

### Tela 05 - Progressão do Usuário

![](https://2.bp.blogspot.com/-uzMHvwnDbsk/V_AXrejeROI/AAAAAAAAAV8/epAHuhLt56ou3-p2Nenx2nUJkno-FA29gCLcB/s1600/progressaousuario-print.PNG)

Na “Tela 03 - Principal / Home Usuário”, o usuário poderá selecionar a opção “Jogar”. Caso essa opção seja selecionada, o usuário será direcionado para a “Tela 05 - Progressão do Usuário”. Nesta tela o usuário terá acesso às informações sobre a sua progressão dentro da plataforma. No protótipo a progressão e ilustrada com os “Nível 1”, “Nível 2” e “Nível 3” esses são nomes iniciais e serão melhorados ao logo do projeto. Caso o usuário selecione algum desses níveis ele será direcionado ao menu do nível. Nesse protótipo, está exemplificado a seleção do nível 2, logo o usuário será direcionado para “Tela 06 - Informações sobre o nível selecionado”.

### Tela 06 - Informações sobre o nível selecionado

![](https://4.bp.blogspot.com/-1VsaUYQ2pl8/V_AXrIYZqxI/AAAAAAAAAV0/AWEkB3IQMv8X4f5Ce-MlvTVAjgYwsaT1wCLcB/s1600/menunivel-print.PNG)

Nesta tela o usuário poderá visualizar informações sobre o nível selecionado. Como por exemplo, os tópicos que o nível abordará, a sua progressão dentro no nível e o bônus de XP que ele irá receber ao concluir essa etapa. O usuário poderá selecionar alguma atividade para realizar, no protótipo está exemplificado a escolha da Atividade 2. Dessa maneira, quando o usuário seleciona uma atividade ele será redirecionado para a “Tela 07 - Resolução de Atividade”.

### Tela 07 - Resolução de Atividade

![](https://3.bp.blogspot.com/-TN8XjmnAqcc/V_AXrvJ640I/AAAAAAAAAWA/C1TD6BAo51AACspi0bwR3yIXGaz870JdQCLcB/s1600/resatividadeprint.PNG)

Nesta tela, o usuário tem acesso a descrição da atividade. Ele poderá enviar a resposta do problema.

### Tela 08 - Sobre

![](https://3.bp.blogspot.com/-x7X0orHRbtU/V_AXrkXXSTI/AAAAAAAAAWE/rUDz0GPmQpoSzM6dUz8dMy4SPXlD_E6MQCLcB/s1600/sobreprint.PNG)

Na “Tela 08 - Sobre”, o usuário poderá ler o sobre da CodinPlay.

### Tela 09 - Ranking

![](https://3.bp.blogspot.com/-4OEmrsDK3w8/V_AXsEvK1GI/AAAAAAAAAWI/BsqI6grIm2UwRaxd2SIfryL12LBAIn_xwCLcB/s1600/rankingprint.PNG)

Na “Tela 09 - Ranking”, o usuário poderá selecionar os filtros e listar através das consultas o ranking.

### Tela 10 - Contato

![](https://1.bp.blogspot.com/-gTt2rwjAZCk/V_AXqdklyqI/AAAAAAAAAVk/F0D-OaauDXYDnu1d-eqKLNFaZirfoW91wCLcB/s1600/contatoprint.PNG)

Na “Tela 10 - Contato”, o usuário poderá entrar em contato com a CodinPlay

### Tela 11 - Editar Perfil

![](https://4.bp.blogspot.com/-ZTBFcxseGcs/V_AXqv4p3AI/AAAAAAAAAVs/5Nt3ARPcyyIeqIohimXvQiatshmKCANgwCLcB/s1600/editarprint.PNG)

Na “Tela 11 - Editar Perfil”, o usuário poderá editar seus dados.

###Fluxo de telas na visão do usuário

![](https://3.bp.blogspot.com/-T9vGv-OmdfU/V_AgjfVli1I/AAAAAAAAAWk/BMCTgAxW2jkiGMAplb-Tl_ZEvCrLR7I4QCLcB/s1600/usuarioprocesso.PNG)

### Tela 12 - Principal / Home Administrador

![](https://1.bp.blogspot.com/-2uahBdmbmRg/V_AXqor0AsI/AAAAAAAAAVo/HrtO8uRYpkQfEA53tn19bLJxFjygy68kACLcB/s1600/homeadmprint.PNG)

Essa é a tela principal no sistema CodinPlay para o administrador. Nela, ele encontrará todas as informações necessárias para utilizar o sistema. O usuário pode visualizar seus dados e o menu de navegação para o acesso de todos os recursos do sistema.

### Tela 13 - Nova Tarefa

![](https://4.bp.blogspot.com/-Wpq9j5zbWBs/V_AXqVhnqyI/AAAAAAAAAVg/TF52HRmJRUwl5T61YL0I3y7XwIqedtvegCLcB/s1600/cadastrotarefa-print.PNG)

Na “Tela 12 - Principal / Home Administrador”, caso o usuário selecione a opção “Nova Tarefa” ele será direcionado para a “Tela 13 - Nova Tarefa”. Nesta tela, o administrador poderá criar uma nova atividade, informando seu tipo, sua descrição, nível, suas respostas e selecionando qual está correta.

### Tela 14 - Nova Instituição

![](https://2.bp.blogspot.com/-E5QwqLL9UTg/V_AXqfSj7iI/AAAAAAAAAVc/kvifMd6kfJ4dn457YwPFzYKxdG3q0lsYwCLcB/s1600/cadastroinstituicaoprint.PNG)

Na “Tela 12 - Principal / Home Administrador”, caso o usuário selecione a opção “Nova Tarefa” ele será direcionado para a “Tela 14 - Nova Instituição”. Nesta tela, o administrador poderá criar uma nova instituição, informando seu nome, abreviação, cidade, estado, telefone e site.

### Tela 15 - Ranking Administrador

![](https://4.bp.blogspot.com/-zLpjyZX0V8Y/V_AXp7MD1lI/AAAAAAAAAVQ/3uabMkm1QQExt8iR99PrpPFlRZEKnQn8QCLcB/s1600/Ranking%2BAdmin%2Bprint.png)

Na “Tela 12 - Principal / Home Administrador”, caso o usuário selecione a opção “Nova Tarefa” ele será direcionado para a “Tela 15 - Ranking Administrador”. Nesta tela, o administrador poderá selecionar os filtros e listar através das consultas o ranking.

###Fluxo de telas na visão do administrador

![](https://1.bp.blogspot.com/-8KA_0ZDtX3s/V_Agi1pMfHI/AAAAAAAAAWc/fgtJYlrcXwsKDvzRI_nRJW7_Pj97XmIHACLcB/s1600/administradorprocesso.PNG)

