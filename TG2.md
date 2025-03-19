Modelo de Domínio:
1. Realize a modelagem de domínio para o projeto;
2. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;
3. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;
<hr> 
<p> A modelagem do diagrama foi realizada com base em conceitos de modelagem de classes e relacionamentos UML, utilizando padrões de análise comuns em sistemas financeiros e de investimentos. Seguem as principais características da modelagem:

### **1. Padrões de Análise Utilizados**
- **Relacionamentos de agregação e composição**:  
  - A classe `Fundolmobilario` está associada a `Stakeholder` em um relacionamento de composição (preenchido com losango), indicando que um fundo imobiliário é criado por um stakeholder e depende dele para existir.
  - A relação entre `Conta` e `Investidor` é uma agregação, indicando que um investidor pode ter várias contas, mas uma conta pode existir sem um investidor específico.

- **Generalização e especialização:**  
  - Não há explicitamente herança no modelo, mas algumas entidades desempenham papéis distintos dentro do sistema.

- **Relacionamentos entre entidades principais:**  
  - A classe `Investidor` tem uma relação direta com `Conta`, `Renda` e `Relatório`, representando a aplicação de fundos e a recepção de informações financeiras.
  - A classe `Pagamento` está associada a `AdminFundos`, que tem a responsabilidade de validar os pagamentos, garantindo uma hierarquia administrativa na aplicação.

### **2. Baseado em Casos de Uso**
- **Processo de aplicação e retirada de fundos**  
  - A classe `Investidor` aplica dinheiro em `FundoImobiliario`, gerando `Renda`.  
  - O investidor pode resgatar fundos (`ResgatarFundos`), o que aumenta o saldo da sua `Conta`.  
  - O `Comprovante` é gerado, representando a finalização da transação.

- **Geração e validação de relatórios**  
  - O `Investidor` recebe relatórios financeiros (`Relatório`).  
  - `AdminFundos` tem o papel de validar pagamentos (`Pagamento`), garantindo que os fundos sejam processados corretamente.  

- **Monitoramento de fundos e notificações**  
  - `Stakeholder` monitora os `Relatórios`, permitindo o acompanhamento do desempenho dos fundos.  
  - `Stakeholder` recebe `Notificacoes`, representando um mecanismo de alerta sobre movimentações relevantes.

### **3. Modificações e Decisões de Modelagem**
- O relacionamento entre `ResgatarFundos` e `Comprovante` é representado com uma linha tracejada, sugerindo que o vínculo pode ser opcional ou baseado em regras de negócio.
- O relacionamento entre `Pagamento` e `AdminFundos` foi modelado de forma a garantir que cada pagamento seja validado por pelo menos um administrador de fundos.

A modelagem reflete um fluxo lógico baseado em operações financeiras, buscando garantir consistência entre os processos de aplicação, retirada e validação de fundos. </p>

<img weigth="1132" height="583" src="https://github.com/user-attachments/assets/c5a684b2-c194-4b0d-8cf7-43584e65a821"/>
<hr>

Prototipação:

1. Tendo em vista as interações que os usuários terão com o sistema proposto, elabore a prototipação das telas e navegabilidade;
2. Vocês podem construir wireframes (baixa fidelidade);
3. Façam essa atividade utilizando a ferramenta Figma;
4. Na Wiki do projeto apresentem imagens das telas e descrevam quais seus principais elementos e os seus objetivos. Vocês podem enviar o link interativo do protótipo.

<img src="https://github.com/user-attachments/assets/4f0da4a7-2a68-4573-8ccc-394acc618866" />
<br>
A imagem acima representa a nossa Home Page, onde você encontrará os destaques do mercado imobiliário e novos empreendimentos. Também temos uma seção dedicada a contar um pouco sobre a nossa empresa, a Bird, além de compartilhar o feedback de alguns de nossos clientes. No canto superior direito, você pode encontrar nossas redes sociais. Sinta-se à vontade para nos seguir! 
<hr>

<img src="https://github.com/user-attachments/assets/d6aea9af-99c5-4ddf-be07-15aacc491017" />
<img src="https://github.com/user-attachments/assets/796f6173-a3fe-42d7-844a-395fa66bb7c0" />
<img src="https://github.com/user-attachments/assets/a1315e6f-4d48-42a8-a612-b18f4b9ff6e3" />
<br>
Ao acessar a página de imóveis, você encontrará diversas opções disponíveis, com informações sobre metragem, número de banheiros, quartos e vagas. Ao clicar em um imóvel, você poderá visualizar detalhes adicionais, incluindo características exclusivas de cada propriedade, opções de lazer disponíveis, uma breve descrição do imóvel e sua localização. Logo abaixo, você também encontrará outras oportunidades na região. Aproveite para explorar!
<hr>

<img src="https://github.com/user-attachments/assets/28fb89e1-3749-4702-a8a0-ded13f19ac47" />
<br> 
Aqui, você encontrará a área de login, onde poderá inserir seu usuário e senha para acessar o sistema da Bird. Estamos felizes em tê-lo conosco!
<hr>

<img src="https://github.com/user-attachments/assets/6c5c0f82-1c1e-443e-83a5-3d3bba52ce45" />
<br>
No topo, temos um painel com um resumo do seu portfólio, mostrando o valor total da conta, o valor total investido.

Logo Abaixo, um espaço para realizar transações, onde você pode comprar ou vender ativos com apenas alguns cliques, além de definir alertas de preço para que você seja notificado quando um ativo atingir um valor específico.

E no rodapé, uma seção dedicada a gráficos interativos, onde você pode visualizar o desempenho dos seus investimentos ao longo do tempo, com opções para filtrar por períodos específicos, nesta caso de ano.

E, claro, tudo isso com um design amigável e cores agradáveis, tornando a experiência de investimento não apenas informativa, mas também agradável!
<hr>

<img src="https://github.com/user-attachments/assets/589b9c2f-ed91-4624-a87f-fc0061c64098" />
<img src="https://github.com/user-attachments/assets/a504fe7c-7cd1-4052-9eb5-43d6dfb1964e" />
<br>
Aqui está a área onde você pode compartilhar seu feedback, que é muito importante para nós. Agradecemos sua contribuição!

Se quiser ter uma experiencias mais interativa sinta-se a vontade para testar uma previa do sistema da Bird!. Acessando os links abaixo, tanto na versão desktop quanto na versão mobile.

[Link Bird Invest - Desktop ](https://www.figma.com/proto/vLT2rHT3OlrRJV4HMYKgwS/%5BBIRD-INVEST%5D?node-id=4015-304&t=oAt0TfVhXwNENcvz-1)

[Link Bird Invest - Mobile ](https://www.figma.com/proto/vLT2rHT3OlrRJV4HMYKgwS/%5BBIRD-INVEST%5D?node-id=52-2&t=oAt0TfVhXwNENcvz-1)