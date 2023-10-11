 **OPERAÇÃO:** Cadastra usuário //CRIAÇÃO, REMOÇÃO, ATUALIZAÇÃO

 **REFERÊNCIA CRUZADA:**  Adicionar usuário - CDU0011

**PRÉ-CONDIÇÕES:** Cadastro em andamento

**PÓS-CONDIÇÕES:** Nome do usuário  cadastrado (criação)
______________________________________________________________

  **OPERAÇÃO:** Consulta de Vacina ou Marcação de Exames

 **REFERÊNCIA CRUZADA:** Associar posto de saúde - CDU004

**PRÉ-CONDIÇÕES:**

* Ser usuário do sistema

* Usuário precisa de informações do servidor de saúde 

**PÓS-CONDIÇÕES:** Request criada no banco do sistema  (criação)

__________________________________________________________________________

**OPERAÇÃO:** Acesso a informações 

**REFERÊNCIA CRUZADA:** Calendário de Consultas - CDU008

** PRÉ-CONDIÇÕES:**

* A data pode ser adicionado pelo servidor

* A data precisa ser selecionada 

 **PÓS-CONDIÇÕES:**

* Mudança na data do calendário da consulta  (modificação)

* Criação de data demarcada no calendário (criação)

___________________________________________________________________________________________________-

** OPERAÇÃO:** Determinar Localidade

** REFERÊNCIA CRUZADA:**  Configurar localização - CDU003

**PRÉ-CONDIÇÕES:**

* Usuário tem sua localização ligadas para proximidade do serviço de saúde 

* Usuário quer mudar o local da sua vacina ou local da marcação dos seus exames

 **PÓS-CONDIÇÕES:**

* Atendimento alterado para atender o usuário (atualização) 

* demanda de atendimentos divididos por localidades 



