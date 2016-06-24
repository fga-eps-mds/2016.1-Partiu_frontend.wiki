# Sprint 4 -11/06 à 18/06

1. <a href="#burn">Burndown.</a>
1. <a href="#historias">Histórias planejadas.</a>
1. <a href="#retrospectiva">Retrospectiva</a>
1. <a href="#codeclimate">Resultado Code Climate - Frontend</a>
1. <a href="#cobertura">Cobertura de Testes - Frontend</a>
1. <a href="#codeclimate2">Resultado Code Climate - Backend</a>
1. <a href="#cobertura2">Cobertura de Testes - Backend</a>

<a name="burn" />
### Burndown

[[images/sprint4.png]]

<a name="historias" />
### Histórias planejadas

<table>
  <tr>
    <td colspan="2"><b>US22 - Testes funcionais.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo que a aplicação possua uma suíte de teste funcionais (automatizada).</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>Configurar o ambiente de testes.<br>
Testar o logar com facebook.<br>
Testar o manter (criar e editar) carona.<br>
Testar o ver caronas.<br>
Testar o manter veículo.</td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>8 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Dylan, Daniel.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US23 - Teste unitário em 95%</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como desenvolvedor, desejo que a cobertura de testes da aplicação esteja acima de 95%.
    </td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>Testar todas as funcionalidades das sprints 0, 1, 2 e 3.</td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>5 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Eduardo, Gustavo.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US02 - Notificar Motorista.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu como, passageiro e motorista, desejo ser notificado quando uma mudança ocorrer na minha carona.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>Quando um passageiro entrar na carona, o motorista deve ser notificado.<br>
Quando um passageiro deixar a carona, o motorista deve ser notificado.<br>
Quando um motorista aceitar um passageiro na carona, o mesmo deve ser notificado.</td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>8 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Vital, Miguel, Sconetto.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>DT04 - Entrar em uma carona.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Essa dívida técnica é advinda da história S03US12 - Entrar em uma carona.</td>
  </tr>
  <tr>
    <td>Divída:</td>
    <td>
	Deve ser possível entrar em uma carona.
    </td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
	A partir da tela de detalhes de uma carona.<br>
Deve ser possível entrar na carona escolhida.<br>
Não deve ser possível entrar na própria carona.<br>
Só deve ser possível entrar em uma carona uma vez.<br>
No detalhamento de uma carona, deve ser possível visualizar a lista de passageiros e o motorista.<br>
Ao fazer parte de uma carona, deve ser atualizado o número de vagas dessa carona.<br>
Não deve ser possível entrar mais pessoas que o limite da carona.
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>5 ponto.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Arnaud, Wilton.</td>
  </tr>
</table>

<a name="retrospectiva" />
### Retrospectiva

|Pontos positivos|Pontos negativos|A melhorar|
|------|---------|-------|
|Maior autonomia de MDS|Conflitos internos|Foco na entrega(Entregáveis do Plano de ensino)|
|Fechamento das histórias|Falta de Tempo||
||Perca de um membro na sprint (Devido a motivos pessoais)||
||Imprevisto do prazo de finalização da última sprint||
||Dedicação||
||Falta de padronização do código||
||Desenvolvedor herói||


<a name="codeclimate" />
### Nota final Code Climate - Frontend
[[images/s04-1.png]]
[[images/s04-2.png]]
[[images/s04-3.png]]
[[images/s04-4.png]]
[[images/s04-5.png]]
[[images/sprint04frontgpa.png]]

Algumas classes não atingiram os critérios definidos no plano de qualidade, principalmente pelas métricas de BugRisk e de duplicação. Somente uma classe teve alta complexidade.
<a name="cobertura" />
### Cobertura de Testes - Frontend
[[images/sprint04frontend.png]]
<a name="codeclimate2" />
### Nota final Code Climate - Backend
[[images/sprint04backgpa.png]]

Não se atingiu a nota máxima devido a trechos de código duplicado.
<a name="cobertura2" />
### Cobertura de Testes - Backend
[[images/sprint04backend.png]]
