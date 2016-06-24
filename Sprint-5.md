# Sprint 5 -18/06 à 23/06

1. <a href="#burn">Burndown.</a>
1. <a href="#historias">Histórias planejadas.</a>
1. <a href="#retrospectiva">Retrospectiva</a>
1. <a href="#codeclimate">Resultado Code Climate - Frontend</a>
1. <a href="#cobertura">Cobertura de Testes - Frontend</a>
1. <a href="#codeclimate2">Resultado Code Climate - Backend</a>
1. <a href="#cobertura2">Cobertura de Testes - Backend</a>

<a name="burn" />
### Burndown

[[images/sprint5.png]]

<a name="historias" />
### Histórias planejadas

<table>
  <tr>
    <td colspan="2"><b>US25 - Refatorar design.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como usuário, desejo que a aplicação possua uma design mais atrativo e intuitivo.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>Aumentar a usabilidade do app.<br>
Padronizar os ícones.<br>
Padronizar as cores.<br>
Padronizar os botões.</td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>2 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Sconetto.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>DT05 - Teste unitário em 90%</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Dívida técnica relacionada a história S04US23 - Teste unitário 95%.
    </td>
  </tr>
 <tr>
    <td>Divída:</td>
    <td>
	Cobertura deve estar em 90%.
    </td>
  </tr>
    <td>Critérios de Aceitação:</td>
    <td>Testar todas as funcionalidades das sprints 0, 1, 2, 3 e 4.</td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>3 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Dylan, Eduardo, Daniel.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US26 - Corrigir bugs.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu como, desenvolvedor, desejo ser corrigir os bugs listados no documento de listagem de bugs.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>Corrigir os bugs identificados no bug report</td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>3 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Sconetto, Arnaud, Eduardo, Miguel, Daniel.</td>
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
	Deve ser possível ver a fotos dos usuários dentro da carona.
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
    <td>2 ponto.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Arnaud, Vital.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US27 - Revisar documentação e apresentação.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu como, gerente de projeto, desejeo que a Wiki esteja atualizada para refletir o estado atual do projeto.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>Revisar documentação.<br>
    Criar apresentação do produto.
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>5 pontos.</td>
  </tr>
  <tr>|Pontos positivos|Pontos negativos|A melhorar|
|------|---------|-------|
|Ganho de conhecimento de teste|Falta de tempo|Pareamento|
|Mais ajuda da equipe|Sprint menor||
|Suporte de GPP|Quebrar codigo para passar teste||
|Foco de GPP|Falta de atenção e comprometimento||
|Código não foi bem cuidado||
|Dependência de membros da equipe específicos||
|Falta de conhecimentopara para levantar ambiente de determinados membros||
|Não ler a documentação||
|Commmits e PR mal feitos||
|Numeração da historia||
    <td>Responsáveis:</td>
    <td>Wilton, Dylan, Vital e Gustavo.</td>
  </tr>
</table>
<a name="retrospectiva" />

### Retrospectiva

|Pontos positivos|Pontos negativos|A melhorar|
|------|---------|-------|
|Ganho de conhecimento de teste|Falta de tempo|Pareamento|
|Mais ajuda da equipe|Sprint menor||
|Suporte de GPP|Quebrar codigo para passar teste||
|Foco de GPP|Falta de atenção e comprometimento||
|Código não foi bem cuidado||
|Dependência de membros da equipe específicos||
|Falta de conhecimentopara para levantar ambiente de determinados membros||
|Não ler a documentação||
|Commmits e PR mal feitos||
|Numeração da historia||

<a name="codeclimate" />
### Nota final Code Climate - Frontend

[[images/s051.png]]
[[images/s052.png]]
[[images/s053.png]]
[[images/s054.png]]
[[images/s055.png]]
[[images/s056.png]]
[[images/s05frontgpa.png]]

Algumas outras classes tiveram nota 1 na métrica de BugRisk, somente uma classe teve alta complexidade.

<a name="cobertura" />
### Cobertura de Testes - Frontend

[[images/sprint5frontend.png]]
<a name="codeclimate2" />
### Nota final Code Climate - Backend

Não se atingiu nota máxima, devido a códigos duplicados em algumas classes.

[[images/s05backgpa.png]]
<a name="cobertura2" />
### Cobertura de Testes - Backend

[[images/sprint5backend.png]]