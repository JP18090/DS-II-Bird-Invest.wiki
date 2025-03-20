Modelo de Domínio:
1. Realize a modelagem de domínio para o projeto;
2. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;
3. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;
<hr> 
<p> ### **Análise da Modelagem do Novo Diagrama**

A modelagem do diagrama reflete um sistema financeiro baseado em investimentos, utilizando conceitos de UML para representar classes e seus relacionamentos. A estrutura foi construída com base em padrões de análise comuns e inferências a partir dos casos de uso.

---

### **1. Padrões de Análise Utilizados**
- **Relacionamentos entre entidades principais**:
  - `Investidor` está diretamente associado a `Conta`, indicando que cada investidor possui uma conta para gerenciar seus investimentos.
  - `Investidor` aplica valores em `FundoImobiliario`, que é a principal estrutura de investimento do sistema.
  - `FundoImobiliario` gera `Renda`, representando o retorno sobre o investimento.
  - `Investidor` recebe `Relatórios`, que auxiliam no monitoramento de seus investimentos.

- **Relacionamentos de agregação e composição**:
  - A relação entre `FundoImobiliario` e `AdminFundos` indica que os administradores gerenciam um ou mais fundos, o que sugere um vínculo administrativo forte.
  - `Notificacao` tem uma relação com `Investidor`, possivelmente servindo como um alerta de mudanças em seus investimentos.

- **Generalização e especialização**:
  - Assim como no diagrama anterior, não há uso explícito de herança, mas algumas entidades desempenham papéis administrativos distintos (`AdminFundos` e `Investidor`).

---

### **2. Baseado em Casos de Uso**
- **Processo de Aplicação e Recebimento de Renda**  
  - `Investidor` aplica dinheiro em um `FundoImobiliario`, que por sua vez gera `Renda`.  
  - Essa renda pode ser consultada através de relatórios (`Relatorio`), fornecendo transparência ao investidor.  

- **Administração de Fundos**  
  - `AdminFundos` é responsável por gerenciar `FundoImobiliario`, garantindo o funcionamento adequado dos investimentos.  

- **Gerenciamento de Conta e Notificações**  
  - `Investidor` está associado a `Conta`, que armazena seus dados pessoais e saldo.  
  - `Notificacao` é gerada a partir do `FundoImobiliario`, possivelmente para alertar sobre eventos financeiros relevantes.  

---

### **3. Modificações e Decisões de Modelagem**
- O relacionamento entre `Renda` e `FundoImobiliario` é representado com uma linha tracejada, sugerindo que o vínculo pode ser baseado em regras de negócio e não estritamente obrigatório.  
- A relação entre `AdminFundos` e `FundoImobiliario` foi modelada para garantir que cada fundo imobiliário tenha pelo menos um administrador responsável.  
- `Relatorio` e `Notificacao` são modelados como mecanismos auxiliares para acompanhamento e transparência dos investimentos.  

---

A modelagem mantém um fluxo lógico coerente, enfatizando a interação entre investidores, fundos e administração. O diagrama reflete um sistema bem estruturado para gerenciamento de investimentos e acompanhamento de resultados.</p>

<img weigth="1132" height="563" src="https://github.com/user-attachments/assets/c5a684b2-c194-4b0d-8cf7-43584e65a821"/>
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