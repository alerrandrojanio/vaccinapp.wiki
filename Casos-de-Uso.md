
- # Casos de uso Completos 

### Pegar informações - CDU042
- **Pré-Requisitos:** Ter conta no aplicativo
- **Ator Principal:** Sistema
- **Interessados:**
   *  Usuário que deseja ver o calendário para as próximas vacinas e marcar exames.
- **Garantia de Sucesso:**
   * O aplicativo recebeu a informação de uma nova vacina disponível ou marcação de exames disponível.
- **Fluxo Principal:**
   * Sistema recebe atualização de novas vacinas e marcações de novos exames.
   * O sistema manda um request ao servidor
   * O servidor do posto de saúde é contatado com o pedido de informação da vacina ou dos exames
   * O servidor do posto de saúde retorna a informação atualizada da vacina ou dos exames
   * O sistema atualiza a informação da vacina e dos exames na interface
- **Fluxo Alternativo:**
   * Servidores do posto de saúde não recebe o request da atualização
     * Novo request é realizado
   * Servidores do posto de saúde não consegue acessar a informação
     * Novo request é realizado
   * Servidores do posto de saúde não consegue ser contatado
     * Operação é cancelada

### Consulta de Vacina ou Marcação de Exames - CDU001 

- **Pré-Requisitos:** Conta no aplicativo
- **Ator Principal:** Usuário
- **Interessados:**
     * Usuário que deseja ver de vacinação ou marcar exames
- **Garantia de Sucesso:** A vacina está registrada no aplicativo e datas disponíveis para exames
- **Fluxo Principal:**
     * O usuário vai selecionar o dia prevista para sua vacina ou data prevista para marcar seu exame
     * A data será armazenada e criptografada, junto com as outras informações.
     * O usuário deve marcar a data e dar um nome
     * O aplicativo deve verificar a disponibilidade do número de vacinas para aquele dia, e números de exames que podem ser marcados.
     * A data será adicionado
- **Fluxo Alternativo:**
     * Usuário esqueceu de selecionar uma data ou marcar o exame
        * Uma mensagem informará que a marcação da data não foi feita ou nenhum exame foi adicionado.
     * Usuário esqueceu de colocar seu nome ou dados para marcar os exames
        * O registro da vacina não será possível
    * O aplicativa não estiver disponível
       * O registro não será possível

### Notificar - CDU002

- **Pré-Requisitos:** A data da vacina ou a marcação dos exames deve ter sido selecionada
- **Ator Principal:** Sistema
- **Interessados:**
     * Usuário deseja receber informações da sua vacinação ou exames sem ter que entrar no aplicativo.
- **Garantia de Sucesso:**  O aplicativo enviará informações de acordo com as datas selecionados.
- **Fluxo Principal:**
     * O aplicativo notifica que o dia já está próximo
         * informar quanto falta para chegar
         * informar também o local atual da vacina ou local onde serão feitos os exames.
     * O vacina não se encontra mais disponível no seu posto ou médico não poder comparecer no dia dos exames
         * informar qual posto de saúde está tendo a vacina
         * informar outro local em que pode mostrar seus exames.

### Configurar localização - CDU003

- **Pré-Requisitos:** Local precisa ter sido adicionado
- **Ator Principal:** Usuário
- **Interessados:**
     * Usuário quer mudar o local da sua vacina ou local da marcação dos seus exames
- **Garantia de Sucesso:**  O aplicativo passará a obedecer suas novas configurações
- **Fluxo Principal:**
     * Opção de área restrita
       * O usuário deve pré-definir uma área no qual o dia pode se mover.
       * Se o dia for cancelado, o usuário é notificado
     * Opção do posto de saúde pré-definido
       * O usuário deve marcar um local pelo qual ele vai tomar sua vacina ou marcação do seus exames.
       * Se for cancelado, o usuário será notificado
     * Opção de distância
       * O usuário deve determinar uma distância limite de um local fixo ou de si mesmo
       * Se a vacina não tiver no seu posto de saúde, será mostrado outro posto de saúde com uma distância mais próxima e o usuário será notificado
     * Armazenar localização
       * A cada requerimento da localização, a posição do posto de saúde é armazenada e interligada para formar um novo local.
       * A precisão da localização é determinada pela frequência do sinal

### Associar posto de saúde - CDU004

- **Pré-Requisitos:** O posto de saúde precisa ter o aplicativo
- **Ator Principal:** Usuário
- **Interessados:** 
     * Usuário quer ter maiores informações da sua vacina e do seus exames
     * Secretaria deseja oferecer maior suporte em relação a vacinação e marcação de exames
- **Garantia de Sucesso:**  A comunicação entre o usuário e o posto foi estabelecida e agora podem se comunicar
- **Fluxo Principal:**
     * O usuário manda uma solicitação de comunicação para o nick do posto de saúde
     * O posto de saúde aceita a solicitação
- **Fluxo Alternativo:**
     * O posto de saúde recusou a solicitação
     * Problema do posto de saúde com o aplicativo

- # Casos de uso Informais 
 
### Acesso a informações - CDU005 

Certas vezes, a pessoa que deseja receber informações de certos assuntos é normal que ela procure pessoas especificas que possam está lhe fornecendo essas informações , no nosso app tem essa possibilidade, basta que ela procure por o profissional que está cadastrado no App para tal ação, ou seja , enfermeiros, médicos ,agentes de saúde etc. Logo apos o usuário fazer login e ter seu cadastro com sucesso ele terá uma tela na qual ele pode adicionar interesses , acompanhar outros usuários, marcar consultas e acompanhar os processo . Suas devoluções são respostas de certas curiosidades, ou listas de esperas para consultas de interesse.


### Configurar Localização   - CDU006 

Para que o usuário possa fazer solicitação de uma marcação de atendimento ele necessita fornecer sua localização para que o sistema possa lhe repassar um posto mais perto ou com menos marcações para aquele dia que ele solicitou , assim evitando muitos atendimentos para um local , logo é retornado para o usuário que fez aquela solicitação a confirmação do local e data .

### Informações de Cadastro especial  - CDU007 

Caso seja cadastrado no sistema um usuário menor de idade , o responsável legal por aquele usuário que está sendo cadastrado necessita também fornecer seus dados pessoais , além dele estar presente nos dias do atendimentos solicitado, casos como esses são vistos para recém nascidos, crianças ou até mesmo idosos que necessitam de um acompanhamento especial, na qual é bem mais comum ser acompanhado de seus responsáveis. 

### Calendário de Consultas - CDU008 

É disponibilizado para os usuários um calendário mensal , na qual ele possa verificar datas importantes de seus interesses, médicos que estarão atendendo em certas datas, como também servidores de outras localidades possam ter certas estimativas de como será o fluxo de atendimentos e datas importantes naquele posto , UPA, ou hospital. 


- # Casos de uso Resumidos 

### Referentes ao Login - CDU009

 1- O tipo de login deve ser alterado para ‘Usuário’.

 2- O usuário com o app aberto em logar com sua conta GOV (a conta GOV é obrigatória).

 3- O aplicativo se comunica com o API do GOV e pega as informações do usuário.

 4- Com base no CPF sabe-se se é o primeiro login ou não do usuário, se for o primeiro a conta é criada no BD do app, se não o login é feito e os dados já existentes são carregados.

### Servidores e cadastros - CDU0010

1- Cada posto de saúde deve receber seu login e senha únicos.

2- O tipo de login deve ser alterado para ‘Posto de Saúde’.

3- Os dados são inseridos nos campos de login.

4- Com base no login, os dados são carregados do BD, junto com as informações dos usuário que pertencem àquele Posto de Saúde.


### Confirmação dos Dados- CDU0011

1- Após o usuário fazer o primeiro login, será aberta um tela de confirmação exibindo seus dados de endereço, cartão do SUS e seu posto de saúde.

2- Em caso do usuário confirmar dos dados, será feito seu apontamento para o posto de saúde especificado, e a partir disso, o usuário  receberá as informação deste posto de saúde.

3- Em caso de o usuário não confirmar os dados, será aberta a tela de edição onde ele poderá escolher seu endereço atual, e a partir disso será escolhido o posto de acordo com essa informação.

### Confirmação dos Dados em relação aos servidores - CDU0012


1- Após o servidor fazer o primeiro login, será aberta um tela de confirmação exibindo seus dados de endereço, cartão do SUS, funções e cargos atribuídos  e seu posto de saúde.

2- Em caso do servidor confirmar dos dados, será feito seu apontamento para o posto de saúde especificado, e a partir disso, o servidor receberá as informação deste posto de saúde, e das demais demandas de outros postos na qual ele pode atuar para o desenvolvimento de suas atividades.

3- Em caso de o servidor não confirmar os dados, será aberta a tela de edição onde ele poderá escolher seu endereço atual, e a partir disso será escolhido o posto de acordo com essa informação.

4- Após esses 3 passos citados acima o usuário e os servidores estarão com seu login e seus dados cadastrados, em seguida serão exibido as telas principais com espaços de informações de seus interesses, como datas, vacinas e exames etc. Na qual será preenchido conforme as utilizações futuras de acordo com suas necessidades ( usuário )  , já para os servidores terão acesso a mais informações, como contatos, históricos de usuários , dos postos de saúde, hospitais da cidade na qual ele presta serviço. 
- # Telas do Aplicativo
### Tela de Login
![Tela-de-login](https://github.com/alerrandrojanio/vaccinapp/assets/35842223/1c5163e3-a06f-4e40-81db-af8953430570)
### Tela Inicial
![Tela-inicial](https://github.com/alerrandrojanio/vaccinapp/assets/35842223/4dfa6311-f3ea-4ed1-b039-f494b3e1382c)
### Tela de Marcação de Vacinas
![Tela-vacinas](https://github.com/alerrandrojanio/vaccinapp/assets/35842223/c55d8876-2258-446b-9c22-7b050657cdb7)
### Tela de Marcação de Exames
![Tela-exames](https://github.com/alerrandrojanio/vaccinapp/assets/35842223/85aa2036-20c6-469e-b243-2808ca9ff4e4)

