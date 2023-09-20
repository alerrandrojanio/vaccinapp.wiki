Nossos Casos de uso são inicialmente divididos em etapas simples, nosso primeiro exemplo se da pelo login do usuário e do posto de saúde (que seria os servidores).

## Completos 

### Pegar informações
- **Pré-Requisitos:** Ter conta no aplicativo
- **Ator Principal:** Sistema
- **Interessados:**
   *  Usuário que deseja ver o calendário para as próximas vacinas.
- **Garantia de Sucesso:**
   *  O aplicativo recebeu a informação de uma nova vacina disponível, informa que já está no posto de saúde.
- **Fluxo Principal:**
   * Sistema recebe atualização de novas vacinas
   * O sistema manda um request ao servidor
   * O servidor do posto de saúde contata o servidor da secretaria com o pedido de informação da vacina
   * O servidor da secretária manda um request pedindo a informação atual da vacina
   * O servidor da secretaria retorna a informação atualizada da vacina
   * O sistema atualiza a informação da vacina na interface
- **Fluxo Alternativo:**
   * Servidores da secretaria não recebe o request da atualização
     * Novo request é realizado
   * Servidores da secretaria não consegue acessar a informação
     * Novo request é realizado
   * Servidores do posto de saúde não consegue contatar servidor da secretaria
     * Operação é cancelada

### Adicionado Vacina

- **Pré-Requisitos:** Conta no aplicativo
- **Ator Principal:** Usuário
- **Interessados:**
     * Usuário que deseja ver a data da sua vacinação
- **Garantia de Sucesso:** A vacina está registrada no aplicativo
- **Fluxo Principal:**
     * O usuário vai selecionar a data prevista para sua vacina
     * A data será armazenada e criptografada, junto com as outras informações.
     * O usuário deve marcar a data e dar um nome
     * O aplicativo deve verificar a disponibilidade do número de vacinas para aquele dia.
     * A data será adicionado
- **Fluxo Alternativo:**
     * Usuário esqueceu de selecionar uma data
        * Uma mensagem informará que a marcação da data não foi feita
     * Usuário esqueceu de colocar seu nome
        * O registro da vacina não será possível
    * O aplicativa não estiver disponível
       * O registro não será possível

## Resumidos 

### Caso de Uso: Fazer login

- **Ator principal:** Usuário

- **Pré condições:** Estar com o aplicativo aberto, mas não está logado no sistema

- **Fluxo:**

 1- O tipo de login deve ser alterado para ‘Usuário’.

 2- O usuário com o app aberto em logar com sua conta GOV (a conta GOV é obrigatória).

 3- O aplicativo se comunica com o API do GOV e pega as informações do usuário.

 4- Com base no CPF sabe-se se é o primeiro login ou não do usuário, se for o primeiro a conta é criada no BD do app, se não o login é feito e os dados já existentes são carregados.


### **Caso de Uso:** Fazer login

- **Ator principal:** Posto de Saúde

- **Pré condições:** Estar com o aplicativo aberto, mas não estar logado no sistema

- **Fluxo:**

1- Cada posto de saúde deve receber seu login e senha únicos.

2- O tipo de logion deve ser alterado para ‘Posto de Saúde’.

3- Os dados são inseridos nos campos de login.

4- Com base no login, os dados são carregados do BD, junto com as informações dos usuário que pertencem àquele Posto de Saúde.


### Caso de Uso: Confirmação dos Dados

- **Ator principal:** Usuário

- **Pré condições:** Ter feito o primeiro login do app

- **Fluxo:**


1- Após o usuário fazer o primeiro login, será aberta um tela de confirmação exibindo seus dados de endereço, cartão do SUS e seu posto de saúde.

2- Em caso do usuário confimar dos dados, será feito seu apontamento para o posto de saúde especificado, e a partir disso, o suário receberá as informação deste posto de saúde.

3- Em caso de o usuário não confirmar os dados, será aberta a tela de edição onde ele poderá escolher seu endereço atual, e a partir disso será escolhido o posto de acordo com essa informação.

### **Caso de Uso:** Confirmação dos Dados

- **Ator principal:** Servidor 
 
- **Pré condições:** Ter feito o primeiro login do app / ser servidor 

- **Fluxo:**


1- Após o servidor fazer o primeiro login, será aberta um tela de confirmação exibindo seus dados de endereço, cartão do SUS, funções e cargos atribuídos  e seu posto de saúde.

2- Em caso do servidor confirmar dos dados, será feito seu apontamento para o posto de saúde especificado, e a partir disso, o servidor receberá as informação deste posto de saúde, e das demais demandas de outros postos na qual ele pode atuar para o desenvolvimento de suas atividades.

3- Em caso de o servidor não confirmar os dados, será aberta a tela de edição onde ele poderá escolher seu endereço atual, e a partir disso será escolhido o posto de acordo com essa informação.

4- Após esses 3 passos citados acima o usuário e os servidores estarão com seu login e seus dados cadastrados, em seguida serão exibido as telas principais com espaços de informações de seus interesses, como datas, vacinas e exames etc. Na qual será preenchido conforme as utilizações futuras de acordo com suas necessidades ( usuário )  , já para os servidores terão acesso a mais informações, como contatos, históricos de usuários , dos postos de saúde, hospitais da cidade na qual ele presta serviço. 

## Informais  

### **Caso de Uso:** Acesso a informações 

- **Ator principal:** Usuário 
 
- **Pré condições:**  Depois do login.

- **Fluxo:**

1- Logo apos o usuário fazer login e ter seu cadastro com sucesso ele terá uma tela na qual ele pode adicionar interesses , acompanhar outros usuários, marcar consultas e acompanhar os processo . Suas devoluções são respostas de certas curiosidades, ou listas de esperas para consultas de interesse.

### **Caso de Uso:** Acesso a informações 

- **Ator principal:** Servidor  
 
- **Pré condições:**  Depois do login.

- **Fluxo:**

1- Logo apos o servidor  fazer login e ter seu cadastro com sucesso ele terá uma tela na qual ele pode adicionar interesses , acompanhar outros usuários na qual fazem marcações de fixas ou esta no aguardo de respostas , marcar consultas e acompanhar os processo , inclusive acesso em outros setores de outras cidades para entender mais sobre as demandas e vagas . Suas devoluções são respostas de certas curiosidades, ou listas de esperas para consultas de interesse, previsões e lotações.


### **Caso de Uso:** Marcações de exames ou vacinas  

- **Ator principal:** Usuário 
 
- **Pré condições:**  Agendar com servidor ( enfermeiro, recepcionista).

- **Fluxo:**

1- Quando o usuário fizer uma marcação será mostrado em uma sobre tela  se ele deseja receber notificação sobre o agendamento, se ele marcar a notificação o app será responsável por notificar o andamento da marcação, além de mostrar possíveis alterações, horário previsto se for o caso próximas dozes de vacinas e locais de aplicação .


### **Caso de Uso:** Marcações de exames ou vacinas  

- **Ator principal:** Servidor 
 
- **Pré condições:** Fluxo de agendamentos 

- **Fluxo:**

1- Quando o servidor acessar a área de agendamentos  ele terá acesso das próximas marcações, fluxo, horários, datas, pacientes que solicitaram atendimento on-line, ou agendamento para tal dia , ele terá um ambiente na qual possa retornar mensagens para os usuários com respostas de possíveis duvidas, além de poder fazer acompanhamento a longa distancia se caso for necessário ou se for um agente de saúde por exemplo. Podendo também fazer solicitações para outros postos ou hospitais. 






 