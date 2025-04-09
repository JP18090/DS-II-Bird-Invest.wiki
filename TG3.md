# **Especificação de Requisitos – Sistema de Investimentos Imobiliários BIRD**  

### Histórico de Revisões
<img src="https://github.com/user-attachments/assets/15853d34-143f-46e6-8bc2-977bb6ee6000"/>
 
---
## **1. Introdução**  
Este documento é o repositório de todos os requisitos funcionais, não funcionais e regras de negócio para o desenvolvimento do sistema de investimentos imobiliários BIRD.  

## **2. Requisitos Funcionais**  
Requisitos funcionais descrevem as funcionalidades e comportamentos que o sistema deve executar, como ações, processos e interações com os usuários ou outros sistemas.

# PRIORIDADE: ALTA

**RF01 (Criar Conta)**  
O usuário preenche os dados necessários (nome, e-mail, senha, cpf). O sistema valida as informações. O usuário confirma a criação da conta. O sistema registra o usuário, gera um identificador e envia uma confirmação.

**RF02 (Apagar Conta)**  
O usuário solicita a exclusão da conta. O sistema verifica a identidade do usuário e possíveis pendências. O usuário confirma a exclusão. O sistema remove os dados e confirma a exclusão ao usuário.

**RF03 (Aplicar)**  
O investidor seleciona um fundo para aplicar. O sistema verifica saldo disponível e condições do fundo. O investidor insere o valor e confirma a aplicação. O sistema atualiza o saldo e aloca o investimento. O sistema gera um comprovante da aplicação.

**RF04 (Retirar Aplicação)**  
O investidor seleciona um fundo para venda. O sistema valida. O investidor insere o valor a resgatar e confirma a transação. O sistema atualiza o saldo e transfere o valor para a conta escolhida. O sistema gera um comprovante.

**RF16 (Simular Investimento)**  
O investidor escolhe a opção de simular investimento. O sistema solicita qual investimento será simulado. O investidor informa. O sistema verifica as informações. O sistema realiza a simulação.

**RF17 (Acompanhar Rentabilidade)**  
O investidor escolhe a opção de acompanhar a rentabilidade. O sistema verifica o cadastro do investidor. O sistema retorna os dados da rentabilidade.

**RF19 (Consultar Fundos - Investidor)**  
O investidor solicita a consulta de fundos. O sistema verifica o cadastro. O sistema apresenta os fundos disponíveis ao investidor.

---

# PRIORIDADE: MÉDIA

**RF05 (Abrir Fundo)**  
O administrador seleciona uma opção para criar um novo fundo de investimento. O sistema solicita as informações do fundo (nome, categoria, regras de aplicação, taxas, etc.). O administrador preenche os dados e confirma a criação. O sistema valida as informações e registra o fundo. O sistema disponibiliza o fundo para investimentos. O sistema gera uma confirmação de abertura do fundo.

**RF06 (Fechar Fundo)**  
O administrador seleciona um fundo para fechar. O sistema verifica se há investidores ativos e notifica sobre o encerramento. O administrador confirma o fechamento do fundo. O sistema processa o resgate automático de investimentos ativos. O sistema atualiza os saldos dos investidores e transfere os valores correspondentes. O sistema registra o fechamento e remove o fundo da lista de investimentos disponíveis. O sistema gera um comprovante de encerramento do fundo.

**RF07 (Consultar Fundos - Envolvido)**  
O sistema solicita os dados do envolvido. O envolvido entra com os dados. O envolvido vai até a seção de fundos. O sistema mostra a lista de fundos disponíveis. O envolvido seleciona um fundo específico para ver detalhes. O sistema exibe informações do fundo.

**RF08 (Receber Relatórios - Envolvido)**  
O envolvido loga no sistema. O envolvido acessa o monitoramento dos relatórios. O sistema mostra quais relatórios estão disponíveis. O envolvido escolhe um relatório para ver. O sistema mostra o relatório selecionado.

**RF09 (Receber Notificações)**  
O sistema identifica e verifica se há algum evento ou atualização importante para o usuário. O sistema envia uma notificação. O usuário recebe e visualiza a notificação.

**RF11 (Gerar Relatórios)**  
O administrador de fundos seleciona a opção gerar relatórios. O sistema solicita código de acesso do administrador. O administrador entra com seu código. O sistema solicita informações do cliente possuidor da carteira de investimentos. O administrador fornece os dados. O sistema gera o relatório.

**RF12 (Gerenciar Fundos)**  
O administrador seleciona a opção de gerenciar fundos. O sistema solicita código de acesso. O administrador fornece o código. O sistema exibe as funcionalidades de gerenciamento. O administrador escolhe a opção desejada. O sistema apresenta os dados necessários.

**RF13 (Atualizar Carteira de Investimentos)**  
O administrador seleciona a opção atualizar carteira. O sistema solicita código de acesso. O administrador fornece o código. O sistema solicita informações do cliente. O administrador fornece os dados. O sistema exibe as funções de atualização. O administrador escolhe a ação desejada. O sistema apresenta os dados necessários.

**RF15 (Validar Pagamentos)**  
O administrador seleciona a opção de validar pagamentos. O sistema solicita o código de acesso. O administrador fornece o código. O sistema exibe as opções. O administrador escolhe a desejada. O sistema apresenta os dados.

**RF18 (Receber Relatórios - Investidor)**  
O investidor solicita a geração de relatório. O sistema verifica o cadastro. O sistema solicita o período. O investidor informa o período. O sistema gera e retorna o relatório.

---

# PRIORIDADE: BAIXA

**RF10 (Solicitar Informações)**  
O envolvido se loga. O envolvido vai até a seção de suporte. O envolvido preenche um formulário. O sistema envia a solicitação para a equipe de suporte. A equipe atende ao chamado.

**RF14 (Acompanhar Cliente)**  
O administrador seleciona a opção acompanhar cliente. O sistema solicita o código de acesso. O administrador fornece o código. O sistema cria votações.



## **3. Requisitos Não Funcionais**  

Os requisitos não funcionais descrevem restrições e características do sistema.  

# PRIORIDADE: ALTA

**RNF01 (Desempenho - Transações Simultâneas)**  
O sistema deve processar pelo menos 100 transações simultâneas sem degradação.

**RNF02 (Desempenho - Tempo de Resposta)**  
O tempo de resposta para operações comuns deve ser de no máximo 2 segundos.

**RNF03 (Escalabilidade)**  
O sistema deve ser escalável para suportar um aumento de 50% no número de usuários por ano.

**RNF04 (Autenticação de Administradores)**  
Implementação de autenticação em dois fatores para administradores.

**RNF05 (Criptografia de Comunicações)**  
Todas as comunicações devem ser criptografadas.

**RNF06 (Armazenamento Seguro de Dados)**  
Os dados dos usuários devem ser armazenados de forma segura e sigilosa.

**RNF07 (Logs e Auditoria)**  
Deve haver um sistema de logs e auditoria para rastrear alterações críticas.

**RNF08 (Backup Diário)**  
Backup automático diário para evitar perda de dados.

**RNF09 (Alta Disponibilidade)**  
O sistema deve funcionar 99,9% do tempo sem falhas.

**RNF10 (Recuperação de Falhas)**  
Implementação de recuperação automática em caso de falha.

---

# PRIORIDADE: MÉDIA

**RNF11 (Usabilidade - Navegação Intuitiva)**  
O sistema deve seguir diretrizes de UX/UI para fácil navegação.

**RNF12 (Responsividade)**  
Interface responsiva para dispositivos móveis e desktops.

**RNF13 (Acessibilidade Visual)**  
Suporte para modo noturno e opções de acessibilidade para usuários com deficiência visual.

**RNF14 (Ajustes para Daltonismo)**  
O sistema deve possuir um design (modo) para ajustes de cores para daltonismo.

**RNF15 (Compatibilidade com Navegadores)**  
Compatibilidade com os principais navegadores (Chrome, Firefox, Edge, Safari).

**RNF16 (Integração com APIs Bancárias)**  
Integração com APIs bancárias para consulta de saldo e transações.

**RNF17 (Integração com IA - Futuro)**  
Estrutura para suportar integração futura com inteligência artificial para análise de investimentos.

---

## **4. Regras de Negócio**  

### **4.1. Notificações e Relatórios**  
- Investidores devem ser notificados sempre que houver alteração relevante nos fundos.  
- Relatórios financeiros são gerados mensalmente e disponibilizados aos usuários.  

### **4.2. Administração de Fundos**  
- Apenas administradores cadastrados podem criar, editar e excluir fundos.  
- A atualização de dados de um fundo deve ser registrada no histórico do sistema.