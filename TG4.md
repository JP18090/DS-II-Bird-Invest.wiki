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

# DIAGRAMA DE SEQUÊNCIA 
<img src="https://github.com/user-attachments/assets/6804ddd2-3339-466a-af45-749735dcfc75" width="1029" height="884" />
<img src="https://github.com/user-attachments/assets/7ad5f54b-e781-4ae7-89bc-b0a0d06bbfab"  width="1030" height="884" />

---

# # COMO OS PADRÕES FORAM APLICADOS E O MOTIVO DA SUA UTILIZAÇÃO

Para organizar melhor o sistema, usamos uma estrutura que divide o programa em três partes, cada uma com uma função diferente: Model, View e Controller

• Model (Modelo): É a parte do sistema que cuida dos dados e das regras do negócio. Tudo o que envolve armazenar informações, fazer cálculos ou validar dados acontece aqui. Ele representa o "coração" da lógica da aplicação.

• View (Visão): É a interface com a qual o usuário interage, como telas e botões (por exemplo, a telaBirdInvest). Ela mostra as informações na tela e capta as ações do usuário, como cliques e preenchimento de campos. A View apenas exibe e envia essas ações para o Controller, sem tomar decisões ou processar dados.

• Controller: No sistema, o ctrTelaBirdInvest é quem faz esse papel. Ele recebe as ações da View, decide o que fazer com base nas regras do sistema e se comunica com o Model para pegar ou salvar dados. Ele é o "tradutor" entre o que o usuário faz e o que o sistema precisa executar.

• Baixo Acoplamento: Esse padrão foi aplicado ao manter a View separada da lógica de negócio. A telaBirdInvest apenas envia comandos ao controlador, sem saber como o processamento é feito. Isso reduz dependências entre as partes, facilitando futuras alterações na lógica sem impactar a interface. Por exemplo, o método Aplicar() na View apenas chama o Controller, que se encarrega de exibir os fundos disponíveis (exibirFundosDisponiveis()), mantendo como o princípio GRASP indicou.

• Alta Coesão: Ao mesmo tempo, cada parte do sistema foi projetada para ter responsabilidades bem definidas e agrupadas. O Controller concentra todas as ações do fluxo de investimento, como validar saldo e gerar comprovante (ValidaSaldoDisponível, gerarComprovanteInvestimento()), enquanto a View apenas exibe ou recebe dados, e o Model lida com regras e dados do investidor. Esse equilíbrio entre coesão alta e acoplamento baixo torna o sistema mais organizado e robusto.

---------- RESUMINDO ---------- 

Usamos um Controller para deixar claro o que cada parte do sistema deve fazer. Ele separa a parte visual (interface) da parte que toma decisões e processa os dados (lógica de negócio). Isso ajuda a manter o sistema mais organizado, fácil de entender e de modificar no futuro. Além disso, facilita os testes e permite aproveitar partes do código em outros projetos. Como o Controller coordena tudo o que acontece entre a interface e os dados, ele também ajuda a manter a qualidade e o crescimento do sistema de forma mais controlada.

Com a aplicação dos princípios de Baixo Acoplamento e Alta Coesão, reforçamos ainda mais essa separação de responsabilidades: reduzimos o impacto de mudanças internas entre os componentes e garantimos que cada parte do sistema seja especializada e eficiente em sua função. Esse equilíbrio entre baixo acoplamento e alta coesão é essencial para construir um sistema escalável, testável e sustentável.
