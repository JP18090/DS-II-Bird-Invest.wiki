## Diagrama de Componentes do Sistema

Problemática considerada:
* Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. Descreva o motivo de um componente estar conectado a outro.

---
![image](https://github.com/user-attachments/assets/82682e62-aae9-4d57-acd1-b76ab28a7f9b)

---

## 1. Autenticador

**Responsabilidade:**  
Gerencia o processo de login dos usuários. Valida credenciais no banco de dados e identifica o tipo de usuário (ex: administrador, usuário comum).

**Conexões:**
- **SGBD:** Para validação de credenciais e recuperação de informações de usuário.
- **Gerenciador de Contas:** Pode interagir para validar ou atualizar dados de conta.
- **Demais componentes:** Define permissões de acesso com base no tipo de usuário autenticado.

---

## 2. Gerenciador de Investimentos

**Responsabilidade:**  
Exibe os investimentos disponíveis e permite ações como filtragem, ordenação e recomendação.

**Conexões:**
- **SGBD:** Busca e atualiza dados de investimentos.
- **Simulador de Investimentos:** Envia dados para simulação de retorno.
- **Gerador de Relatórios:** Compartilha dados para geração de relatórios.

---

## 3. Gerenciador de Contas 

**Responsabilidade:**  
Gerencia as contas dos usuários, incluindo criação, edição e exclusão, além de definir o tipo de conta.

**Conexões:**
- **SGBD:** Armazena e recupera dados de usuários.
- **Autenticação:** Pode fornecer dados para o processo de login.
- **Pagamento:** Relaciona status da conta com situação de pagamento.

---

## 4. Gerenciador de Fundos

**Responsabilidade:**  
Exibe e organiza os diferentes tipos de fundos de investimento, com funcionalidades similares ao Gerenciador de Investimentos.

**Conexões:**
- **SGBD:** Acesso a informações dos fundos.
- **Simulador de Investimentos:** Permite simulação com base nos fundos exibidos.
- **Gerador de Relatórios:** Compartilha dados para relatórios específicos de fundos.

---

## 5. Simulador de Investimentos 

**Responsabilidade:**  
Permite ao usuário simular o retorno financeiro de um investimento em um determinado período.

**Conexões:**
- **Gerenciador de Fundos / Investimentos:** Recebe dados para simulação.
- **SGBD:** Pode acessar parâmetros e históricos para cálculo de simulação.
- **Gerador de Relatórios:** Permite gerar relatórios com os resultados da simulação.

---

## 6. Gerador de Relatórios

**Responsabilidade:**  
Gera relatórios personalizados com dados como histórico de investimentos, simulações e impostos a pagar.

**Conexões:**
- **Gerenciador de Investimentos / Fundos / Contas:** Coleta os dados necessários.
- **Simulador de Investimentos:** Para incluir resultados de simulações.
- **SGBD:** Para armazenar e buscar relatórios gerados.

---

## 7. Pagamento

**Responsabilidade:**  
Gerencia a inserção e validação de pagamentos, integrando-se com APIs de serviços de pagamento online.

**Conexões:**
- **SGBD:** Registra transações e atualiza status de pagamento.
- **Gerenciador de Contas:** Ativa contas mediante pagamento confirmado.
- **Autenticação:** Restringe funcionalidades com base no status de pagamento.

---

## 8. SGBD (Sistema de Gerenciamento de Banco de Dados)

**Responsabilidade:**  
Base central de dados do sistema. Armazena informações persistentes como contas, investimentos, relatórios e pagamentos.

**Conexões:**
- **Todos os componentes:** É utilizado por praticamente todos os módulos para leitura e escrita de dados.



