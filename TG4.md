# Diagrama de Sequência do Sistema
Problemática considerada:

• Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.

• Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.

• Descreva como os padrões foram aplicados e o motivo de sua utilização.

# CASO DE USO PRINCIPAL DO SISTEMA: Aplicar (Investir)
Caso de Uso: Aplicar

Ator: Investidor

Descrição: Permite ao investidor realizar uma aplicação financeira. Pré-condição: O investidor deve ter saldo disponível na conta.

Fluxo Principal: O investidor acessa a opção "Aplicar". O sistema exibe os fundos disponíveis para investimento. O investidor escolhe um fundo e informa o valor. O sistema valida o saldo e processa a aplicação. O sistema confirma a aplicação e exibe os detalhes.

Fluxo Alternativo: Se o saldo for insuficiente, o sistema informa o erro e sugere um novo valor. Exceções: Erro no processamento, falha de conexão.

Pós-condição: Aplicação realizada com sucesso.

---
![image](https://github.com/user-attachments/assets/81ae563b-5824-4fc4-9f49-10fbbdae9fdf)


---

# COMO OS PADRÕES GRASP FORAM APLICADOS E O MOTIVO DA SUA UTILIZAÇÃO

## 1. **Controller**:
No diagrama, o princípio Controller está bem representado por ctlInvestimento, que assume a responsabilidade de coordenar a lógica do sistema em resposta às ações iniciadas pela interface gráfica (TelaBirdInvest). O ctlInvestimento se encarrega de todo o fluxo relacionado ao processo de investimento, como a busca de fundos disponíveis, criação e execução da aplicação de investimento. Essa separação de responsabilidades entre controlador segue o GRASP ao garantir que os objetos de controle encapsulem a lógica de coordenação de maneira coesa.

## 2. **Criador**:
Com relação ao princípio Creator, a responsabilidade de criar a aplicação de investimento foi atribuída ao ctlInvestimento. Isso está em conformidade com o GRASP, pois esse controlador é quem possui os dados necessários para gerar o objeto, ele já recebeu o fundo escolhido, o valor e as informações do investidor. Além disso, ele será o responsável por manipular essa aplicação posteriormente, confirmando e registrando-a. Ou seja, como ctlInvestimento está intimamente ligado à criação e uso do objeto, faz sentido que ele assuma a responsabilidade de criá-lo.

## 3. **Especialista da Informação**:
O princípio Especialista da Informação também foi respeitado no diagrama, uma vez que os dados são buscados diretamente pelas classes que os detêm. Por exemplo, Fundos fornece os dados sobre os investimentos disponíveis. Isso significa que cada classe é consultada apenas sobre aquilo que ela sabe, o que evita dependências desnecessárias e mantém a responsabilidade dos objetos bem delimitada.

## 4. **Baixo Acoplamento**:
O sistema demonstra um bom nível de baixo acoplamento, principalmente na forma como a interface TelaBirdInvest interage apenas com o controlador, sem acessar diretamente a entidade  Fundos. Essa separação entre a interface e a lógica de negócio reduz a dependência entre os componentes e facilita a manutenção e evolução do sistema.

## 5. **Alta Coesão**:
A alta coesão está presente na organização das responsabilidades de cada classe. A interface se limita a exibir informações e capturar entradas do usuário, o controlador cuida exclusivamente da lógica de aplicação, e a entidade modela seus próprios dados e comportamentos. Isso garante que cada classe tenha uma única razão para mudar, com foco bem definido, facilitando a legibilidade do código e a reutilização de componentes.


---------- RESUMINDO ---------- 

Usamos um Controller para deixar claro o que cada parte do sistema deve fazer. Ele separa a parte visual (interface) da parte que toma decisões e processa os dados (lógica de negócio) e cria o objeto Aplicacao. Isso ajuda a manter o sistema mais organizado, fácil de entender e de modificar no futuro. Além disso, facilita os testes e permite aproveitar partes do código em outros projetos. Como o Controller coordena tudo o que acontece entre a interface e os dados, ele também ajuda a manter a qualidade e o crescimento do sistema de forma mais controlada.

Com a aplicação dos princípios de Baixo Acoplamento e Alta Coesão, reforçamos ainda mais essa separação de responsabilidades: reduzimos o impacto de mudanças internas entre os componentes e garantimos que cada parte do sistema seja especializada e eficiente em sua função. Esse equilíbrio entre baixo acoplamento e alta coesão é essencial para construir um sistema escalável, testável e sustentável.
