# **Especificação de Requisitos – Sistema de Investimentos Imobiliários BIRD**  

### Histórico de Revisões
<img src="https://github.com/user-attachments/assets/15853d34-143f-46e6-8bc2-977bb6ee6000"/>
 
---
## **1. Introdução**  
Este documento é o repositório de todos os requisitos funcionais, não funcionais e regras de negócio para o desenvolvimento do sistema de investimentos imobiliários BIRD.  

## **2. Requisitos Funcionais**  

##PRIORIDADE: ALTA
RF01 (Criar Conta) | PRIORIDADE: ALTA
O usuário preenche os dados necessários (nome, e-mail, senha, cpf). O sistema valida as informações. O usuário confirma a criação da conta. O sistema registra o usuário, gera um identificador e envia uma confirmação.

RF02 (Apagar Conta) | PRIORIDADE: ALTA
O usuário solicita a exclusão da conta. O sistema verifica a identidade do usuário e possíveis pendências. O usuário confirma a exclusão. O sistema remove os dados e confirma a exclusão ao usuário.

RF03 (Aplicar) | PRIORIDADE: ALTA
O investidor seleciona um fundo para aplicar. O sistema verifica saldo disponível e condições do fundo. O investidor insere o valor e confirma a aplicação. O sistema atualiza o saldo e aloca o investimento. O sistema gera um comprovante da aplicação.

RF04 (Retirar Aplicação) | PRIORIDADE: ALTA
O investidor seleciona um fundo para venda. O sistema valida. O investidor insere o valor a resgatar e confirma a transação. O sistema atualiza o saldo e transfere o valor para a conta escolhida. O sistema gera um comprovante.

RF16 (Simular Investimento) | PRIORIDADE: ALTA
O investidor escolhe a opção de simular investimento. O sistema solicita qual investimento será simulado. O investidor informa. O sistema verifica as informações. O sistema realiza a simulação.

RF17 (Acompanhar Rentabilidade) | PRIORIDADE: ALTA
O investidor escolhe a opção de acompanhar a rentabilidade. O sistema verifica o cadastro do investidor. O sistema retorna os dados da rentabilidade.

RF19 (Consultar Fundos - Investidor) | PRIORIDADE: ALTA
O investidor solicita a consulta de fundos. O sistema verifica o cadastro. O sistema apresenta os fundos disponíveis ao investidor.

##PRIORIDADE: MÉDIA
RF05 (Abrir Fundo) | PRIORIDADE: MÉDIA
O administrador seleciona uma opção para criar um novo fundo de investimento. O sistema solicita as informações do fundo (nome, categoria, regras de aplicação, taxas, etc.). O administrador preenche os dados e confirma a criação. O sistema valida as informações e registra o fundo. O sistema disponibiliza o fundo para investimentos. O sistema gera uma confirmação de abertura do fundo.

RF06 (Fechar Fundo) | PRIORIDADE: MÉDIA
O administrador seleciona um fundo para fechar. O sistema verifica se há investidores ativos e notifica sobre o encerramento. O administrador confirma o fechamento do fundo. O sistema processa o resgate automático de investimentos ativos. O sistema atualiza os saldos dos investidores e transfere os valores correspondentes. O sistema registra o fechamento e remove o fundo da lista de investimentos disponíveis. O sistema gera um comprovante de encerramento do fundo.

RF07 (Consultar Fundos - Envolvido) | PRIORIDADE: MÉDIA
O sistema solicita os dados do envolvido. O envolvido entra com os dados. O envolvido vai até a seção de fundos. O sistema mostra a lista de fundos disponíveis. O envolvido seleciona um fundo específico para ver detalhes. O sistema exibe informações do fundo.

RF08 (Receber Relatórios - Envolvido) | PRIORIDADE: MÉDIA
O envolvido loga no sistema. O envolvido acessa o monitoramento dos relatórios. O sistema mostra quais relatórios estão disponíveis. O envolvido escolhe um relatório para ver. O sistema mostra o relatório selecionado.

RF09 (Receber Notificações) | PRIORIDADE: MÉDIA
O sistema identifica e verifica se há algum evento ou atualização importante para o usuário. O sistema envia uma notificação. O usuário recebe e visualiza a notificação.

RF11 (Gerar Relatórios) | PRIORIDADE: MÉDIA
O administrador de fundos seleciona a opção gerar relatórios. O sistema solicita código de acesso do administrador. O administrador entra com seu código. O sistema solicita informações do cliente possuidor da carteira de investimentos. O administrador fornece os dados. O sistema gera o relatório.

RF12 (Gerenciar Fundos) | PRIORIDADE: MÉDIA
O administrador seleciona a opção de gerenciar fundos. O sistema solicita código de acesso. O administrador fornece o código. O sistema exibe as funcionalidades de gerenciamento. O administrador escolhe a opção desejada. O sistema apresenta os dados necessários.

RF13 (Atualizar Carteira de Investimentos) | PRIORIDADE: MÉDIA
O administrador seleciona a opção atualizar carteira. O sistema solicita código de acesso. O administrador fornece o código. O sistema solicita informações do cliente. O administrador fornece os dados. O sistema exibe as funções de atualização. O administrador escolhe a ação desejada. O sistema apresenta os dados necessários.

RF15 (Validar Pagamentos) | PRIORIDADE: MÉDIA
O administrador seleciona a opção de validar pagamentos. O sistema solicita o código de acesso. O administrador fornece o código. O sistema exibe as opções. O administrador escolhe a desejada. O sistema apresenta os dados.

RF18 (Receber Relatórios - Investidor) | PRIORIDADE: MÉDIA
O investidor solicita a geração de relatório. O sistema verifica o cadastro. O sistema solicita o período. O investidor informa o período. O sistema gera e retorna o relatório.

RF20 (Gerenciar Segurança) | PRIORIDADE: MÉDIA
Administrador de fundos seleciona a opção gerenciar fundos. O sistema solicita código de acesso do Administrador de fundos. Administrador de fundos entra com seu código de acesso. O sistema exibe as funções de gerenciar segurança. Administrador de fundos escolhe a opção que deseja. O sistema apresenta os dados necessários.

##PRIORIDADE: BAIXA
RF10 (Solicitar Informações) | PRIORIDADE: BAIXA
O envolvido se loga. O envolvido vai até a seção de suporte. O envolvido preenche um formulário. O sistema envia a solicitação para a equipe de suporte. A equipe atende ao chamado.

RF14 (Acompanhar Cliente) | PRIORIDADE: BAIXA
O administrador seleciona a opção acompanhar cliente. O sistema solicita o código de acesso. O administrador fornece o código. O sistema cria votações.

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