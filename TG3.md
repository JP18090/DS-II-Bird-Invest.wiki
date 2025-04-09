# **Especificação de Requisitos – Sistema de Investimentos Imobiliários BIRD**  

### Histórico de Revisões
<img src="https://github.com/user-attachments/assets/15853d34-143f-46e6-8bc2-977bb6ee6000"/>
 
---
## **1. Introdução**  
Este documento é o repositório de todos os requisitos funcionais, não funcionais e regras de negócio para o desenvolvimento do sistema de investimentos imobiliários BIRD.  

## **2. Requisitos Funcionais**  

- Criar Conta: O usuário preenche os dados necessários (nome, e-mail, senha, cpf). O sistema valida as informações. O usuário confirma a criação da conta. O sistema registra o usuário, gera um identificador e envia uma confirmação.

- Apagar Conta: O usuário solicita a exclusão da conta. O sistema verifica a identidade do usuário e possíveis pendências. O usuário confirma a exclusão. O sistema remove os dados e confirma a exclusão ao usuário.

- Aplicar: O investidor seleciona um fundo para aplicar. O sistema verifica saldo disponível e condições do fundo. O investidor insere o valor e confirma a aplicação. O sistema atualiza o saldo e aloca o investimento. O sistema gera um comprovante da aplicação.

- Retirar Aplicação: O investidor seleciona um fundo para venda. O sistema valida. O investidor insere o valor a resgatar e confirma a transação. O sistema atualiza o saldo e transfere o valor para a conta escolhida. O sistema gera um comprovante.

- Abrir Fundo: O administrador seleciona uma opção para criar um novo fundo de investimento. O sistema solicita as informações do fundo (nome, categoria, regras de aplicação, taxas, etc.). O administrador preenche os dados e confirma a criação. O sistema valida as informações e registra o fundo. O sistema disponibiliza o fundo para investimentos. O sistema gera uma confirmação de abertura do fundo.

- Fechar Fundo: O administrador seleciona um fundo para fechar. O sistema verifica se há investidores ativos e notifica sobre o encerramento. O administrador confirma o fechamento do fundo. O sistema processa o resgate automático de investimentos ativos. O sistema atualiza os saldos dos investidores e transfere os valores correspondentes. O sistema registra o fechamento e remove o fundo da lista de investimentos disponíveis. O sistema gera um comprovante de encerramento do fundo.

- Consultar Fundos: O Sistema solicita os dados do envolvido. O envolvido entra com os dados. O envolvido vai até a seção de fundos. O sistema mostra a lista fundos disponíveis. O envolvido seleciona um fundo específico para ver detalhes. O sistema exibe informações do fundo.

- Receber Relatórios: O envolvido loga no sistema. O envolvido acessa o monitoramento dos relatórios. O sistema mostra quais relatórios estão disponíveis . O envolvido escolhe um relatório para ver. O sistema mostra o relatório selecionado.

- Receber Notificações: O sistema identifica e verifica se há algum evento ou atualização importante para o usuário. O sistema envia uma notificação. O usuário recebe e visualiza a notificação.

- Solicitar Informações: O envolvido se loga. O envolvido vai até a seção de suporte. O envolvido preenche um formulário. O sistema envia a solicitação para a equipe de suporte. A equipe atende ao chamado.

- Gerar Relatórios:Administrador de fundos seleciona a opção gerar relatórios. Sistema solicita código de acesso do Administrador de fundos. Administrador de fundos entra com seu código de acesso. O Sistema solicita informações do cliente possuidor da carteira de investimentos. Administrador de fundos entra com as informações. O Sistema gera relatório dos investimentos.

- Gerenciar Fundos:Administrador de fundos seleciona a opção gerenciar fundos de investimentos. O Sistema solicita código de acesso do Administrador de fundos. Administrador de fundos entra com seu código de acesso. O Sistema exibe as funções de gerenciamento de fundos de investimento. Administrador de fundos escolhe a opção que deseja. O Sistema apresenta os dados necessários.

- Atualizar Carteira de Investimentos: Administrador de fundos seleciona a opção atualizar carteira de investimento. O Sistema solicita código de acesso do Administrador de fundos. Administrador de fundos entra com seu código de acesso. O Sistema solicita informações do cliente possuidor da carteira de investimentos. Administrador de fundos entra com as informações. O Sistema exibe as funções de atualizar carteira de investimentos. Administrador de fundos escolhe a opção que deseja. O Sistema apresenta os dados necessários.

- Gerenciar Segurança: Administrador de fundos seleciona a opção gerenciar fundos. O Sistema solicita código de acesso do Administrador de fundos. Administrador de fundos entra com seu código de acesso. O Sistema exibe as funções de gerenciar segurança. Administrador de fundos escolhe a opção que deseja. O Sistema apresenta os dados necessários.

- Acompanhar Cliente: Administrador de fundos seleciona a opção acompanhar Cliente. O Sistema solicita código de acesso do Administrador de fundos. Administrador de fundos entra com seu código de acesso. O Sistema cria votações

- Validar Pagamentos: Administrador de fundos seleciona a opção gerenciar pagamentos. O Sistema solicita código de acesso do Administrador de fundos. Administrador de fundos entra com seu código de acesso. O Sistema exibe as funções de gerenciamento pagamentos. Administrador de fundos escolhe a opção que deseja. O Sistema apresenta os dados necessários.

- Simular Investimento :O investidor escolhe a opção de simular seu investimento. O sistema solicita qual investimento vai ser simulado. O investidor indica o investimento de sua escolha. O sistema verifica as informações do investimento. O sistema faz a simulação.

- Acompanhar Rentabilidade: O investidor solicita a opção de acompanhar sua rentabilidade. O sistema verifica se o investidor é cadastrado. O sistema devolve ao investidor sua rentabilidade.

- Receber Relatórios: O investidor solicita a opção de gerar relatórios. O sistema verifica se o investidor é cadastrado. O sistema pergunta ao investidor qual o período para gerar o relatório. O investidor escolhe o período. O sistema devolve um relatório da atividade da conta nesse período.

- Consultar Fundos :O investidor solicita a opção de consultar fundos. O sistema verifica se o investidor é cadastrado. O sistema devolve ao investidor seus fundos.

## **3. Requisitos Não Funcionais**  

Os requisitos não funcionais descrevem restrições e características do sistema.  

### **3.1. Desempenho e Escalabilidade**  
- O sistema deve processar pelo menos 100 transações simultâneas sem degradação.  
- O tempo de resposta para operações comuns deve ser de no máximo 2 segundos.  
- O sistema deve ser escalável para suportar um aumento de 50% no número de usuários por ano.  

### **3.2. Segurança**  
- Implementação de autenticação em dois fatores para administradores.  
- Todas as comunicações devem ser criptografadas.  
- Os dados dos usuários devem ser armazenados de forma segura e sigilosa.  
- Deve haver um sistema de logs e auditoria para rastrear alterações críticas.  

### **3.3. Usabilidade e Acessibilidade**  
- O sistema deve seguir diretrizes de UX/UI para fácil navegação.  
- Interface responsiva para dispositivos móveis e desktops.  
- Suporte para modo noturno e opções de acessibilidade para usuários com deficiência visual.  
- O sistema deve possuir um design (modo) para ajustes de cores para daltonismo.  

### **3.4. Confiabilidade e Disponibilidade**  
- Backup automático diário para evitar perda de dados.  
- O sistema deve funcionar 99,9% do tempo sem falhas.  
- Implementação de recuperação automática em caso de falha.  

### **3.5. Compatibilidade e Integração**  
- Compatibilidade com os principais navegadores (Chrome, Firefox, Edge, Safari).  
- Integração com APIs bancárias para consulta de saldo e transações.  
- Estrutura para suportar integração futura com inteligência artificial para análise de investimentos.  

---

## **4. Regras de Negócio**  

### **4.1. Notificações e Relatórios**  
- Investidores devem ser notificados sempre que houver alteração relevante nos fundos.  
- Relatórios financeiros são gerados mensalmente e disponibilizados aos usuários.  

### **4.2. Administração de Fundos**  
- Apenas administradores cadastrados podem criar, editar e excluir fundos.  
- A atualização de dados de um fundo deve ser registrada no histórico do sistema.