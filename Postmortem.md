#### 1. Objetivos
O objetivo desta seção é formalizar e registrar um histórico das decisões que foram acertadas e das falhas que ocorreram com relação ao projeto Partiu! na segunda release.

#### 2. Pontos Positivos

* A integração continua foi implementada desde a Sprint 0, e junto com uma política de branches sólida, contribuiu para que os problemas de códigos desatualizados e conflitantes não ocorressem mais.

* A entrega contínua foi implementada com sucesso no Backend desde a Sprint 0, o que removeu todo o trabalho de geração de build a cada atualização no código. Mantendo sempre o servidor no DigitalOcean com as últimas novidades implementadas. 

* A equipe conseguiu o feito notável de testar código JavaScript, incluindo testes funcionais, unitários e de integração.

* A implantação do aplicativo na PlayStore foi realizada com sucesso e o aplicativo já está em fase Alpha, aberto para qualquer um testá-lo: [Partiu!](https://play.google.com/apps/testing/com.mdsgpp.partiuapp)

* A Gerência de Configuração de Software foi o ponto forte da equipe desde o início da release.

#### 3. Pontos Negativos

* É necessário ter um computador com sistema operacional Mac OS para gerar a build para o iOS, não agregando valor de negócio diretamente por desenvolver em IONIC, pois não é possível testar a aplicação no iOS.

* Demora para deixar funcional a build no Android, como o Partiu é uma aplicação mobile híbrida, não é tão simples deixá-lo funcional como em uma aplicação nativa.

* Recebimento dos dados do Facebook somente no final do período de desenvolvimento, sendo que toda a aplicação é baseada nos dados do Facebook.

* Inconsistências com as pontuações, identificadores das histórias, GPP não soube administrar as mudanças de pontuações no início do projeto.

* Decidir utilizar o Zenhub para gerenciar as issues e burndowns se mostrou uma decisão problemática. Pois diminuiu o controle da equipe sobre a atualização das dívidas técnicas das sprints.

* Má escolha de tecnologia. Ao final, não conseguimos criar uma build para iOS. Se essa impossibilidade tivesse sido levantada desde o ínício, optaríamos por utilizar Java p/ Android.

* Distribuição de conhecimento: não foi efetiva a distribuição de conhecimento. Deveria ter tido mais pareamento. No entanto, a dificuldade de encontrar um lugar apropriado para pareamento foi o que mais impossibilitou o pareamento. Infelizmente a faculdade não tem infraestrutura adequada para um curso de Engenharia de Software, e os alunos tem que se virar para conseguir usar a internet.

* Falta de comprometimento de alguns membros da equipe.

### 4. Considerações sobre o produto final

* Mal acabado esteticamente
* Atualmente não é uma opção viável para o problema de caronas
* O produto é satisfatório dentro do prazo e limitações que foram impostas
* A equipe acreditava que poderia ter conseguido criar um produto melhor

### 5. O que a equipe aprendeu com o projeto

* Trabalhar em equipe
* O que é metodologias de desenvolvimento e gerênciamento de projetos na prática
* Importância da metodologia de desenvolvimento de software
* Como evoluir
* Novas linguagens e tecnologias
* Como funciona a integração entre serviços e APIs
* O que é um termo de privacidade e como fazê-lo
* Conter as expectativas e ser mais realista
* Dimensionar melhor o escopo do produto
* Entregar um produto final
* Que é preciso ter maturidade para que a integração contínua seja benéfica
* Que é preciso ter maturidade para que metodologias adaptativas funcionem
* Ambiente de produção é totalmente diferente de ambiente de desenvolvimento

### 6. Considerações finais

* JavaScript é uma bomba! Mas nós sabemos como desarmá-la.
* É possível testar JavaScript! #YesWeDidIt!
* Somos uma equipe integrada!
* É preciso ter foco no produto! 
* Se o escopo é grande, diminua!
* Não subestime uma nova tecnologia!
* Dê o seu melhor! Mas a saúde vem em primeiro lugar!
* Quero ver no ambiente de produção!
* Partiu!