# Sprint 3 - 04/06 à 11/06

[1. Histórias Planejadas](https://github.com/mdsgpp2016/frontend/wiki/Sprint-3#1-hist%C3%B3rias-planejadas)

[2. Burndown](https://github.com/mdsgpp2016/frontend/wiki/Sprint-3#2-burndown)

[3. Retrospectiva](https://github.com/mdsgpp2016/frontend/wiki/Sprint-3#3-retrospectiva)

# 1. Histórias Planejadas
_Obs: O gerenciamento do projeto está sendo feito essencialmente com a utilização do [ZenHub](https://www.zenhub.io/). Caso você não esteja o utilizando, sua visão das atividades do projeto pode acabar sendo prejudicada. A seguir, será mostrada uma lista das estórias e dívidas da Sprint 3. Para mais informações, é possível acessar a página da atividade, mas é fortemente recomendado a visualização a partir da página [Boards](https://github.com/mdsgpp2016/frontend#boards) (na página de issues do github MarkDown não funciona tão bem)._

Histórias e Dívidas:

* [S01US12 - Entrar em uma carona](https://github.com/mdsgpp2016/frontend/issues/30) - 8 pontos
* [S03US20 - Criar página Home no hospedeiro do Backend](https://github.com/mdsgpp2016/frontend/issues/49) - 2 pontos
* [S03DT01 - Cadastrar Veículos](https://github.com/mdsgpp2016/frontend/issues/50) - 1 ponto
* [S03DT02 - Salvar dados no Backend ao criar Carona](https://github.com/mdsgpp2016/frontend/issues/51) - 1 ponto
* [S03US21 - Disponibilizar para o Frontend somente caronas válidas](https://github.com/mdsgpp2016/frontend/issues/53) - 1 ponto
* [S03DT03 - Visualizar detalhes de uma carona](https://github.com/mdsgpp2016/frontend/issues/52) - 1 ponto
* [S03US19 - Lançar aplicativo na PlayStore](https://github.com/mdsgpp2016/frontend/issues/48) - 5 pontos

<table>
  <tr>
    <td colspan="2"><b>US12 - Entrar em uma carona.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Eu, como passageiro, desejo entrar em uma carona existente para poder participar da viagem.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>A partir da tela de detalhes de uma carona.<br>
	Deve ser possível entrar na carona escolhida.<br>
	Não deve ser possível entrar na própria carona.<br>
	Só deve ser possível entrar em uma carona uma vez.<br>
	No detalhamento de uma carona, deve ser possível visualizar a lista de passageiros e o motorista. <br>
	Ao fazer parte de uma carona, deve ser atualizado o número de vagas dessa carona.<br>
	Não deve ser possível entrar mais pessoas que o limite da carona.<br>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>3 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Vital, Sconetto e Miguel.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US20 - Criar página Home no hospedeiro do Backend.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Como usuário, desejo que o aplicativo disponibilize uma página que descreva a aplicação, para que eu possa me interessar pelo seu uso.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
	Refatoração da página de privacidade, para que utilize uma controller chamada StaticPages ou Pages (ficando assim de acordo com a convenção utilizada pela comunidade Rails).<br>
Criar a página home no servidor do backend.<br>
Todos os membros devem achar que a página ficou dentro dos padrões esperados<br>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>2 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Gustavo , Wilton.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US21 - Disponibilizar para o Frontend somente caronas válidas.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Como usuário, desejo que seja disponibilizado na lista de caronas somente caronas que ainda não ocorreram e caronas válidas, diminuindo assim o volume de informações apresentadas.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
	Na lista de caronas padrão, somente caronas que ainda não ocorreram devem ser mostradas.<br>
Caso uma carona tenha seu término enquanto um usuário visualiza a lista, não há a necessidade de remoção dessa carona da lista em tempo real.<br>
Só devem ser mostradas caronas ativas.<br>
Deve haver 70% de cobertura em todo o conteúdo do repositório de frontend gerado nessa estória, e 100% de cobertura em todo o conteúdo do repositório de backend.<br>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>3 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Daniel, Gustavo.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>US19 - Lançar aplicativo na PlayStore</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Como usuário, desejo que o aplicativo seja disponibilizado na PlayStore para que eu possa o obter de maneira mais fácil em meu celular.</td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
	O aplicativo deve estar, ao final de tudo, disponível na PlayStore.<br>
O aplicativo deve conter os ícones corretos.<br>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>5 pontos.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Sconetto, Eduardo, Vital.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>DT01 - Cadastrar Veículos</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Essa dívida técnica é advinda da história S02US18 - Cadastrar Veículos.</td>
  </tr>
  <tr>
    <td>Divída:</td>
    <td>
	Deve ser possível remover um veículo do seu perfil.
    </td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
	Deve ser possível remover um veículo do seu perfil.<br>
	Não deve ser possível remover veículos de outras pessoas.<br>
	Caronas em que aquele veículo foi utilizado não devem ser afetadas.<br>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>1 ponto.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Arnaud, Vital.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>DT02 - Salvar dados no Backend ao criar Carona.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Essa dívida técnica é advinha da estória S02US16 - Salvar dados no backend ao criar carona.</td>
  </tr>
 <tr>
    <td>Divída:</td>
    <td>
	Salvar o veículo que vai ser utilizado nessa carona.
    </td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
	O frontend deve enviar requisições para o backend num formato entendível (REST).<br>
Não deve ser criado um veículo caso a carona não seja válida.
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>1 ponto.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Dylan, Daniel.</td>
  </tr>
</table>

<table>
  <tr>
    <td colspan="2"><b>DT03 - Visualizar detalhes de uma carona.</b></td>
  </tr>
  <tr>
    <td>Descrição:</td>
    <td>Essa dívida técnica é advinda da história S01US14 - Visualizar detalhes de uma carona.</td>
  </tr>
 <tr>
    <td>Divída:</td>
    <td>
	Deve ser possível visualizar detalhes do carro referente aquela carona.
    </td>
  </tr>
  <tr>
    <td>Critérios de Aceitação:</td>
    <td>
	Deve ser possível visualizar os detalhes do carro referente aquela carona.<br>
Não deve ser mostrado o id do carro.<br>
Os detalhes não podem ultrapassar o container de conteúdo da aplicação (criando rolagem na página).<br>
    </td>
  </tr>
  <tr>
    <td>Pontuação:</td>
    <td>1 ponto.</td>
  </tr>
  <tr>
    <td>Responsáveis:</td>
    <td>Wilton, Sconetto.</td>
  </tr>
</table>

# 2. Burndown

|História|Data de Conclusão|Pontuação|Pontos Queimados|
|------|---------|-------|-------|
|||||

# 3. Retrospectiva

|Pontos positivos|Pontos negativos|A melhorar|
|------|---------|-------|
|Pareamento funcional.|Membros brigando.|Fazer testes mais bem feitos.|
|As histórias foram concluidas mais cedo.|Duplas sem parear.|GPP procurar os coachs.|
|Bug critíco consertado.|Comunicação efetiva.|Buscar melhorar comunicação.|
|Participação do coach.|Testes quebrados.||
|Software em produção.|GPP atrasado com suas obrigações.||
|Reunião mais organizada.|GPP indeciso.||
||GPP perdido com relação ao projeto.||
||Membros desmotivados.||
||Falta de foco.||
||Falta de responsabilidade com a história.||