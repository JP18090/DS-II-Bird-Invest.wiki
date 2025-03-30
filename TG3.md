# **Especificação de Requisitos – Sistema de Investimentos Imobiliários BIRD**  

### Histórico de Revisões
<img src="https://github.com/user-attachments/assets/15853d34-143f-46e6-8bc2-977bb6ee6000"/>
 
---
## **1. Introdução**  
Este documento é o repositório de todos os requisitos funcionais, não funcionais e regras de negócio para o desenvolvimento do sistema de investimentos imobiliários BIRD.  

## **2. Requisitos Funcionais**  

### **2.1. Cadastro e Autenticação**  
- Criar conta de usuário (Investidor).  
- Apagar conta de usuário (Investidor).  
- Fazer login de forma segura.  
- Recuperar senha através de e-mail ou SMS.  

### **2.2. Gestão de Investimentos (Investidor)**  
- Aplicar em fundos imobiliários.  
- Retirar aplicação dos fundos.  
- Simular investimentos e rentabilidade futura.  
- Consultar fundos disponíveis para investimento.  
- Acompanhar a renda gerada pelos investimentos.  
- Receber e visualizar relatórios financeiros.  

### **2.3. Administração de Fundos (Administrador)**  
- Fechar fundos para novas aplicações.  
- Abrir novos fundos imobiliários para investimento.  
- Atualizar carteira de ativos dos fundos imobiliários.  
- Validar pagamentos e aplicações realizadas pelos investidores.  
- Acompanhar clientes e suas movimentações dentro dos fundos.  
- Gerar relatórios detalhados sobre os fundos e investidores.  

### **2.4. Notificações e Alertas**  
- Enviar notificações sobre rendimento, movimentações e status do fundo.  
- Configurar preferências de notificações do usuário.  

### **2.5. Integrações**  
- Conectar com corretoras para movimentação de investimentos.  
- Importar/exportar dados financeiros.  

---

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

### **4.1. Investimentos**  
- O usuário só pode investir se tiver saldo disponível na conta.  
- Resgates só podem ser feitos após o prazo mínimo do investimento.  
- Fundos imobiliários podem ter valores mínimos de aplicação definidos pelo administrador.  
- O rendimento dos fundos será distribuído proporcionalmente ao valor investido.  
- A autorização de compra do imóvel deve ser realizada em menos de um minuto, em 90% das vezes.  
- O cliente somente poderá investir no imóvel caso possua o valor integral, no mínimo, em bens. Caso contrário, deverá ser redirecionado para imóveis com possibilidade de investir de forma tokenizada.  

### **4.2. Cadastro e Segurança**  
- Apenas usuários verificados podem realizar investimentos.  
- Senhas devem ter pelo menos 8 caracteres, incluindo números e símbolos.  
- Qualquer transação requer a autenticação de dois fatores pelo usuário.  
- Antes de anunciar um imóvel, deve-se coletar os dados legais deste bem.  
- Login obrigatório para todos os administradores sempre que acessarem o serviço.  

### **4.3. Notificações e Relatórios**  
- Investidores devem ser notificados sempre que houver alteração relevante nos fundos.  
- Relatórios financeiros são gerados mensalmente e disponibilizados aos usuários.  

### **4.4. Administração de Fundos**  
- Apenas administradores cadastrados podem criar, editar e excluir fundos.  
- A atualização de dados de um fundo deve ser registrada no histórico do sistema.