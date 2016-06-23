# Sprint 0 - 14/05 à 21/05

1. <a href="#burn">Burndown.</a>
1. <a href="#historias">Histórias planejadas.</a>
1. <a href="#retrospectiva">Retrospectiva</a>
1. <a href="#codeclimate">Resultado Code Climate - Frontend</a>
1. <a href="#cobertura">Cobertura de Testes - Frontend</a>
1. <a href="#codeclimate2">Resultado Code Climate - Backend</a>
1. <a href="#cobertura2">Cobertura de Testes - Backend</a>

<a name="burn" />
### Burndown

[[images/sprint0.png]]
<a name="historias" />
### Histórias planejadas

<table>
  <tr>
    <td colspan="2"><b>US01 - Configurar e implantar integração contínua.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo ter integração continua para a branch devel sempre esteja com as últimas atualizações sem haver testes falhando.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
      <li>Todos os commits devem automaticamente passar pela integração contínua;</li>
      <li>Deve ser gerado o deploy automático sempre que a devel for atualizada;</li>
      <li>Todos os pull requests só podem ser aceitos após verificar se todos os testes estão passando;</li>
      <li>Todos os pull requests devem ser aceitos automaticamente pela ferramenta de integração contínua se nenhum teste estiver quebrado.</li>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>3 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Vital e Wilton.</td>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Concluído.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US05 - Integração do Facebook no aplicativo Android.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo corrigir a integração do aplicativo Android com Facebook para que o comportamento do aplicativo android seja o mesmo do local.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
      <li>O APK gerado deve funcionar em dispositivos android >= v4.0;</li>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>8 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Miguel e Gustavo.</td>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Concluído.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US06 - Desaparecimento do Menu no aplicativo Android.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo corrigir o bug que causa o desaparecimento da barra de menu de forma inesperada.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
      <li>A barra de menu lateral não pode desaparecer durante o uso da aplicação;</li>
      <li>A raíz do problema deve ser identificada e documentada.</li>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>1 ponto.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Sconetto.</td>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Concluído.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US07 - Refatorar a service.js</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo refatorar o service.js para que as factories sejam separadas das services.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
      <li>A service e factories deve ter sua nota no CodeClimate >= B;</li>
      <li>Cada service ou factory deve possuir uma única função.</li>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>2 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Dylan e Sconetto.</td>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Concluído.</td>
  </tr>
</table>
<table>
  <tr>
    <td colspan="2"><b>US08 - Colocar imagem do Facebook na API.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo conseguir gravar a imagem do Facebook na API para que o cliente não precise fazer requisições ao Facebook após a criação do usuário.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
      <li>A imagem atual do perfil do facebook de quando o usuário se conecta pela primeira vez no aplicativo deve aparecer na aplicação, no seu Perfil;</li>
      <li>A imagem deve ser persistida no backend.</li>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>1 ponto.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Daniel e Miguel.</td>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Concluído.</td>
  </tr>
</table>
<table>
  <tr>
    <td colspan="2"><b>US10 - Corrigir armazenamento do ID do Facebook na API</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo alterar a forma como o ID do usuário é ­armazenado na API para que seja preservada a integridade das informações entre o cliente e a API.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
      <li>O id provido pelo facebook deve ser armazenado no backend;</li>
      <li>Deve-se conseguir recuperar os usuários no backend através de seu id.</li>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>8 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Arnaud e Eduardo.</td>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Não concluído.</td>
  </tr>
</table>
<table>
  <tr>
    <td colspan="2"><b>US11 - Configurar e implantar o framework de testes.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo configurar o framework de testes para que possa-se a partir de então iniciar os testes do aplicativo.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
      <li>O karma deve ser configurado no projeto.</li>
      <li>Deve-se configurar o karma para utilizar o Jasmine como framework de teste.</li>
      <li>Deve-se configurar o karma para gerar relatórios lcov.</li>
      <li>Deve-se criar a task 'npm test' que rode os testes do projeto, para facilitar a execução dos testes.</li>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>3 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Dylan e Sconetto.</td>
  </tr>
  <tr>
    <td>Status:</td>
    <td>Concluído.</td>
  </tr>
</table>

<a name="retrospectiva" />
### Retrospectiva

|Pontos positivos|Pontos negativos|A melhorar|
|------|---------|-------|
|Integração continua.|Dificuldade em adaptação em novas funcionalidades de duplas.|Arrumar o ambiente.|
|Erros foram notados.|Problema em estimar pontuações de histórias.|Estudar sobre métodos ágeis.|
|Experiencia com erros.|Inexperiência sobre compromissos de métodos ágeis.||
|Melhora na organização e definição.|Falta responsabilidade e comprometimento.||
|Commits com melhor qualidade.|Nem todos tem o ambiente para o desenvolvimento em Android.||
||Sem teste no Frontend.||
||Desatenção.||


<a name="codeclimate" />
### Nota final Code Climate - Frontend
![](http://i.imgur.com/YaAUYTy.png)
#### Qualidade não atingida
Nesta sprint, duas classes do frontend não atingiram a qualidade determinada no plano de qualidade: a vehicleCtrl, que feriu o número de bugrisks e a nota por classe do CodeClimate, e a rideCtrl, pelos mesmos motivos.
![](http://i.imgur.com/sAxU5rJ.png)
![](http://i.imgur.com/kjYZ4nU.png)

<a name="cobertura" />
### Cobertura de Testes - Frontend
A Sprint 0 não conteve testes no frontend.

<a name="codeclimate2" />
### Nota final Code Climate - Backend
![](http://i.imgur.com/lGxyUKy.png)
Observação: A nota ser 4.0 (máxima) implica em nenhum critério do Plano de Qualidade ter sido quebrado. E, como ressaltado no planejamento do projeto, as métricas cedidas pela ferramenta são para cada classe, de modo que devem ser acompanhadas durante todo o desenvolvimento, e não podem ser colocadas na wiki (por serem de cada classe).

<a name="cobertura2" />
### Cobertura de Testes - Backend
![](http://i.imgur.com/RBPK28T.png)
