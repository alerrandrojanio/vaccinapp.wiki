Nossos Casos de uso são inicialmente divididos em etapas simples, nosso primeiro exemplo se da pelo login do usuário e do posto de saúde (que seria os servidores).

**Caso de Uso:**  Fazer login

 **Ator principal:** Usuário

 **Pré condições:** Estar com o aplicativo aberto, mas não está logado no sistema

 **Fluxo:**

* O tipo de login deve ser alterado para ‘Usuário’.
* O usuário com o app aberto em logar com sua conta GOV (a conta GOV é obrigatória).
* O aplicativo se comunica com o API do GOV e pega as informações do usuário.
* Com base no CPF sabe-se se é o primeiro login ou não do usuário, se for o primeiro a conta é criada no BD do app, se não o login é feito e os dados já existentes são carregados.


**Caso de Uso:** Fazer login

 **Ator principal:** Posto de Saúde

 **Pré condições:** Estar com o aplicativo aberto, mas não estar logado no sistema

**Fluxo:**

* Cada posto de saúde deve receber seu login e senha únicos.
* O tipo de logion deve ser alteardo para ‘Posto de Saúde’.
* Os dados são inseridos nos campos de login
* Com base no login, os dados são carregados do BD, junto com as informações dos usuário que pertencem àquele Posto de Saúde.


**Caso de Uso:** Confirmação dos Dados

 **Ator principal:** Usuário

 **Pré condições:** Ter feito o primeiro login do app

 **Fluxo:**


* Após o usuário fazer o primeiro login, será aberta um tela de confirmação exibindo seus dados de endereço, cartão do SUS e seu posto de saúde.
* Em caso do usuário confimar dos dados, será feito seu apontamento para o posto de saúde especificado, e a partir disso, o suário receberá as informação deste posto de saúde.
* Em caso de o usuário não confirmar os dados, será aberta a tela de edição onde ele poderá escolher seu endereço atual, e a partir disso será escolhido o posto de acordo com essa informação.

Após esses 3 passos citados acima o usuário e os servidores estarão com seu login e seus dados cadastrados, em seguida serão exibido as telas principais com espaços de informações de seus interesses, como datas, vacinas e exames etc. Na qual será preenchido conforme as utilizações futuras de acordo com suas necessidades ( usuário )  , já para os servidores terão acesso a mais informações, como contatos, históricos de usuários , dos postos de saúde, hospitais da cidade na qual ele presta serviço.  




 





 