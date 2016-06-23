* **Início:** 08/03/2016  
* **Fim:** 23/06/2016  
* **Custo:** R$ 37.642,39

O projeto Partiu! teve como objetivo a criação de um aplicativo de código livre que permitisse amigos em comum criarem caronas entre si. A obrigatoriedade de cadastro no Facebook foi pensada como forma de garantir a segurança dos utilizadores da carona, já que essa foi identificado como uma das maiores preocupações para quem participa de uma carona.

Para a concretização desses objetivos, foram planejados duas Releases, uma utilizando metodologias tradicionais de gerenciamento e desenvolvimento de software: RUP (_Rational Unified Process_) e PMBOK (_Project Management Body of Knowledge_); e a outra utilizando metodologias adaptativas: SCRUM e XP (_Extreme Programing_).

# Resumo da Primeira Release

* **Início:** 08/03/2016  
* **Fim:** 14/05/2016  
* **Custo:** R$ 29.529,76

A primeira release mostrou que é importante haver uma boa integração entre a equipe para que sejam superados os desafios de um projeto de Software. Embora a equipe tenha escolhido uma tecnologia que não conhecesse (o Ionic/AngularJS), foi através do bom relacionamento e ajuda mútua que esse obstáculo foi sendo superado.

No entanto, a falta de preocupação com o ambiente de produção foi um erro que prejudicou o produto final da release, e que contribuiu para a não-entrega de um produto pronto para uso.

Abaixo destacamos tópicos relevantes da release 1.

## Equipe e Comunicação

A equipe teve uma excelente dinâmica de trabalho durante toda a release, não havendo nenhum conflito relatado. A comunicação embora tenha tido um pequeno problema no inicio do projeto, quando ainda não se havia estabelecido uma política sólida de comunicação, foi sanada completamente após a política de comunicação ser estabelecida.

A integração entre a equipe e comunicação foi o ponto forte de toda a release e fundamental para que a mesma evoluísse.

## Escopo

- Login com Facebook
- Manter Carona (Exibir, Editar, Pesquisar)
- Exibir Perfil

O escopo planejado não foi concluído em sua totalidade. Embora tenham sido desenvolvidas, havia um bug no login com Facebook na build gerada para Android que impossibilitava totalmente o funcionamento da aplicação em sua plataforma alvo. Entendemos que a falta de experiência em ambiente de produção resultou nessa falha, pois não havia a preocupação com a plataforma alvo, e focava-se apenas em validar as histórias em desenvolvimento.

# Resumo da Segunda Release

* **Início:** 15/03/2016  
* **Fim:** 23/06/2016  
* **Custo:** R$ 8.112,63

A segunda release mostrou que embora a equipe tenha se destacado em GCS(Gerência de Configuração de Software), isso não foi o bastante para garantir um desenvolvimento tranquilo e constante. Concluiu-se que a utilização de Metodologias Ágeis deve vir acompanhada de uma equipe madura, capaz de reagir bem as mudanças, e que seja composta de membros multidisciplinares - características difíceis de serem adquiridas logo de início.

Novamente o problema com o ambiente de produção persistiu na hora de gerar a aplicação Android, porém conseguiu-se alcançar uma solução, embora um pouco tardia. E ao fim desse problema foi implantado a aplicação em fase Alpha na PlayStore.

Foi notado também uma falta de comprometimento de alguns membros, que aparentaram ainda não ter conhecimentos básicos sobre o funcionamento da aplicação, o que evidência a falta de transferência de conhecimento ou falta de interesse, ou, o que seria pior: a não contribuição no desenvolvimento.

Abaixo destacamos tópicos relevantes da release 2.

## Equipe e Comunicação

A equipe não teve uma integração tão grande na segunda release. Embora esse tenha sido o ponto forte na release 1, a falta de evolução e entrega de valor para o cliente, impactou negativamente a equipe, aumentando progressivamente os atritos entre a equipe a partir da Sprint 3, em que houve um principio de briga entre dois membros de MDS.

Além do princípio de briga, o descomprometimento de alguns membros de MDS, e falta de conhecimentos que deveriam ter sido adquiridos da primeira release, deixou alguns membros de GPP completamente descrentes da capacidade do time em concluir o projeto.

Apesar de tudo, a comunicação entre a equipe nunca foi abandona por ninguém, e sempre houve respeitos entre os membros, o que evitou que problemas maiores ocorressem.

## Escopo

- Entrar em Carona
- Manter Veículo (Criar e Editar)

O escopo da segunda release foi alterado durante o andamento do projeto, o que pode ser visto com mais detalhes no [[Backlog]].

O escopo precisou ser alterado pois percebeu-se que não seria possível entregar tudo o que foi planejado inicialmente dentro do prazo (que não poderia ser alterado).

A princípio, havia-se a ideia de que a experiência adquirida durante a primeira release possibilitaria ao time a capacidade de concluir histórias mais complexas na segunda release, mas notou-se que a evolução da equipe não foi satisfatório, e que as mesmas dificuldades referentes as tecnologias utilizadas continuavam a persistir.

Com a diminuição do escopo e foco na entrega mínima do que mais agregava valor ao usuário, pensou-se que não haveria mais problemas para o progresso do desenvolvimento do projeto. O que não foi totalmente verdade, mas ao menos, conseguiu-se entregar o escopo que foi re-planejado.

É importante relatar que o problema do login do Facebook no aplicativo gerado para Android foi apenas resolvido na Sprint 2, o que colaborou para a diminuição do escopo.

## Gerência de Configuração de Software

A GCS(Gerência de Configuração de Software) foi o ponto forte da segunda release. Desde a primeira sprint houve uma preocupação constante em deixar a baseline sempre atualizada, e evitar conflitos em PRs(_Pull Requests_).

### Build Deploy

A implementação do build deploy automatizado no Backend foi um passo importante para que não se desperdiçasse tempo atualizando o servidor, e integrado a Integração Contínua, fez com que tivéssemos um ambiente real de Entrega Contínua.

### Integração Contínua

A CI(_Continuos Integration_) no backend e frontend foi um dos pontos sugeridos ao fim da Release 1, para evitar que problemas de baseline desatualizada e conflitos entre branches fossem sanados. No entanto, embora tenha-se conseguido implementar a CI logo na Sprint 1, percebeu-se o lado negativo: só funciona em uma equipe madura que tenha compromisso total com a qualidade do Software.

Percebeu-se que com a CI provocou os seguintes problemas:
* Integrado código de baixa qualidade
* Integrado código comentado
* Integrado múltiplos commits que não faziam nada de efetivo (poderiam ser juntados em apenas 1 commit)
* Integrado commits que desfaziam outros commits

A imposição de regras fortes de teste na Sprint 4, que impediam que commits reduzissem o nível de testes ou ficassem abaixo do nível permitido (90%) para que o PR fosse integrado automaticamente na baseline não se mostrou efetiva para sanar os problemas mencionados acima. Talvez, apenas com a utilização profunda do TDD, poderia-se sanar os problemas mencionados. Porém, o TDD, assim como a CI não são recomendadas para equipes imaturas e com pouca experiência.

### GULP Tasks: alteração entre ambiente de desenvolvimento e produção

Para facilitar a alteração do ambiente de desenvolvimento para ambiente de produção e desenvolvimento, no frontend, foi criado duas bower task que automaticamente realizava a troca de configurações da aplicação:
* **bower dev:** configura a aplicação para ambiente de desenvolvimento, utilizando o backend local.
* **bower prod:** configura a aplicação para ambiente de produção, utilizando o backend hospedado no DigitalOcean.

Essa necessidade apareceu quando percebemos que a medida que a aplicação evoluía, tornava-se mais difícil alterar manualmente o link para o backend. Porém, até o final da release, havia ainda integrante que não sabia o correto funcionamento da aplicação, mesmo o README estando sempre atualizado.

### README

O README foi constantemente atualizado para permitir que qualquer pessoas com o mínimo de conhecimento Linux, conseguisse rodar a aplicação e configurá-la. Também foi linkado badges informativos sobre o status do projeto no README.

### NPM Tasks

Para facilitar a execução dos testes, utilizando uma interface padrão, foi configurada duas tasks que abstraem as diferentes ferramentas de testes usitlizadas (Karma, Protractor, e Jasmine):

* **npm test:** para rodar os testes unitários e de integração.
* **npm func-test:** para rodar os testes funcionais.

### PlayStore

Embora não tenha sido viável a criação de scripts para o deploy automático do APK na PlayStore, a implantação da aplicação na PlayStore é uma conquista notável na visão da equipe, que demonstra o comprometimento com o desenvolvimento do software e principalmente com a entrega. Pois a equipe entende que não se pode dizer que pratica-se Engenharia de Software sem passar por todas as disciplinas dela, incluindo a implantação em ambiente de produção, que nota-se ser uma preocupação secundária na maioria dos projetos de GPP/MDS, e onde observa-se os maiores problemas que a equipe enfrentou.

## Testes e Qualidade

A equipe se preocupou bastante com testes e qualidade do software, realizando o tracking a cada sprint, e tentando refatorar sempre que necessário o código para que as metas de qualidade definidas no inicio do projeto fossem cumpridas. O que foi alcançado com êxito e acima do esperado.

## Backend

Em relação aos testes, desde a Release 1, conseguiu-se alcançar mais de 90% de cobertura de teste do tipo S0 no backend, e ao final da Release 2, conseguiu-se alcançar a marca de 99% de cobertura S0. Entendemos que a cobertura do tipo S0 não é a mais adequada e não garante que nosso software está livre de falhas. Porém, já é uma sinalização de que a equipe está comprometida a continuar melhorando e aperfeiçoando os testes dos produtos que desenvolve.

## Frontend

No frontend, não se alcançou a meta de 90% de cobertura do tipo S0, porém, essa dificuldade é inerente ao JavaScript e ao AngularJS/Ionic, que tornam a tarefa de testar muito mais custosa e complicada. Entendemos que 73% de cobertura do tipo S0 no frontend é uma marca louvável pelo retrospecto dos outros projetos de GPP/MDS que também utilizavam JavaScript.

Partiu! foi o primeiro projeto a não desistir da tarefa de testar JavaScript e que conseguiu alcançar uma valor considerável de cobertura. É importante destacar, que não só alcançamos 73% de cobertura em testes unitários, como testamos as principais funcionalidades do software através de testes de integração, algo também inédito em aplicações JavaScript de MDS/GPP.

Esperamos que ao sermos os primeiros a mostrar que é possível testar JavaScript em MDS/GPP, possam vir muitos outros projetos que cheguem ainda mais longe do que nós.

# Considerações finais do projeto

O projeto ficou aquém do idealizado, porém, há algumas possíveis razões para isso:

* Má escolha da tecnologia utilizada: ninguém conhecia a tecnologia Ionic, e a mesma mostrou-se pouco sólida.
* Falta de comprometimento por alguns membros no desenvolvimento
* Falta de ambiente adequado para pareamento

No entanto, ao ser a primeira equipe de GPP/MDS a trabalhar com dados abertos não providos pelo governo, e num segmento cheio de oportunidades e que carecia de uma solução de código aberto, enaltecesse a coragem da equipe em arriscar (o que inclui a escolha de uma tecnologia pouco sólida), que não pode ser desprezada.

A equipe sempre trabalhou em conjunto para enfrentar todas as barreiras e não deixar que conflitos internos fossem externalizados. A inovação foi o principal combustível da equipe, e todo o conhecimento obtido, além da entrega de um código livre que pode continuar a evoluir e tornar-se uma solução real e competitiva para o segmento de mobilidade urbana, mostram que a equipe saiu vitoriosa nessa épica batalha que durou cerca de 4 meses.

Tudo será aproveitado, a glória e o ônus!