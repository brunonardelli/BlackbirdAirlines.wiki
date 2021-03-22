<h2>📊 Regras de Negócio</h2>

- <b>RN1:</b> O cliente deverá escolher o voo de acordo com a disponibilidade de voos baseados na origem, destino e data.
- <b>RN2:</b> Enquanto estiver em busca, deve-se executar algum tipo de ação em 10 minutos, antes que a página expire.
- <b>RN3:</b> O passageiro deve informar os dados pessoais para emissão do bilhete. Nome, sobrenome, data de nascimento, RG/CPF e e-mail.
- <b>RN4:</b> O comprador deve informar os dados de pagamento, nome, endereço e CPF.
- <b>RN5:</b> O reembolso possui uma taxa de acordo com a tarifa escolhida no momento da compra dos bilhetes.
- <b>RN6:</b> O check-in só poderá ser feito mediante ao reconhecimento da compra no sistema.
- <b>RN7:</b> O bilhete/QR Code será emitido após o check-in.
- <b>RN8:</b> Não haverá taxas extras se a bagagem respeitar o limite de  23 kg.
- <b>RN9:</b> O reembolso possui uma taxa de acordo com a tarifa dos bilhetes.
- <b>RN10:</b> Os tripulantes verificam os documentos do passageiro antes de embarcar na aeronave.
<br/><br/>

<h2>📄 Lista de Processos</h2>

<table class="cdu">

  <tr>
    <th class="cdu"><b>Atores</b></th>
    <th class="cdu"><b>Ações</b></th>
  </tr>

  <tr>
    <td class="cdu"><b>Cliente</b></td>
    <td class="cdu"> - Buscar programação de voo<br/>
                     - Realizar reserva<br/>
                     - Verificar reserva<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Robô</b></td>
    <td class="cdu"> - Analisar Pagamento<br/>
                     - Notificar sobre o voo<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Atendente</b></td>
    <td class="cdu"> - Realizar Check-in<br/>
                     - Pesar bagagem<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Tripulação</b></td>
    <td class="cdu"> - Recepcionar passageiros<br/>
                     - Realizar Voo<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>
<br>
<h2>📘 Dicionário</h2>

<table class="cdu">

  <tr>
    <th class="cdu"><b>Atores</b></th>
    <th class="cdu"><b>Descrição</b></th>
  </tr>

  <tr>
    <td class="cdu"><b>Cliente</b></td>
    <td class="cdu"> - Pessoa física ou jurídica, que possui interesse em comprar uma passagem aérea.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Robô</b></td>
    <td class="cdu"> - Bot que gerencia as compras das passagens, avaliando as reservas, aprovando pagamentos e posteriormente envia as informações de voo para o piloto.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Atendente</b></td>
    <td class="cdu"> - Presta suporte ao cliente ao chegar no aeroporto, pesando a bagagem, fazendo o check-in e guiando o cliente para a sala de embarque.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Tripulação</b></td>
    <td class="cdu"> - Composta por piloto, que é responsável por conduzir o avião até o destino e comissários de bordo, que verificam os documentos e realizam o serviço de bordo.<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<table class="cdu">

  <tr>
    <th class="cdu"><b>Processo</b></th>
    <th class="cdu"><b>Descrição</b></th>
  </tr>

  <tr>
    <td class="cdu"><b>Buscar programação de voo</b></td>
    <td class="cdu"> - Processo em que o cliente verifica a programação dos voos e decide qual ele deseja comprar a passagem.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Realizar a reserva</b></td>
    <td class="cdu"> - Processo em que o cliente realiza a  reserva da passagem, informando nome, sobrenome, data de nascimento, CPF e email.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Confirmar reserva</b></td>
    <td class="cdu"> - Processo que ocorre caso o pagamento esteja em ordem, e o assento esteja livre.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Verificar reserva</b></td>
    <td class="cdu"> - Processo que ocorre caso o cliente tenha feito a reserva com muita antecedência ou haja alguma alteração e precise verificar.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Cancelar reserva</b></td>
    <td class="cdu"> - Processo que ocorre caso o cliente deseje cancelar a compra.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Atualizar lista de passageiros</b></td>
    <td class="cdu"> - Processo que ocorre após qualquer alteração na lista de passageiros seja com a confirmação de uma reserva ou cancelamento.<br/>
    </td>
  </tr>
  
   <tr>
    <td class="cdu"><b>Analisar pagamento</b></td>
    <td class="cdu"> - Processo em que o cliente faz a reserva e efetua o pagamento, o Robô verifica se o pagamento foi de fato debitado.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Notificar sobre voo</b></td>
    <td class="cdu"> - Processo em que o Robô notifica a tripulação sobre os detalhes do voo.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Realizar check-in</b></td>
    <td class="cdu"> - Processo em que o passageiro realiza o check-in no aeroporto, apresentando os documentos para emitir o QR Code.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pesar bagagem</b></td>
    <td class="cdu"> - Processo em que o atendente pesa a bagagem do Cliente.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pagar taxa</b></td>
    <td class="cdu"> - Processo que ocorre caso a bagagem do cliente pese mais de 23kg, o cliente irá pagar uma taxa adicional pelo peso da mala.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Recepcionar passageiros</b></td>
    <td class="cdu"> - Processo em que a tripulação verifica o QR Code e os documentos do cliente para permitir a entrada no avião.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Realizar voo</b></td>
    <td class="cdu"> - Processo em que a viagem é realizada.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Realizar serviço de bordo</b></td>
    <td class="cdu"> - Processo em que os tripulantes prestam serviços servindo os clientes em voos que duram mais de 2 horas.<br/>
    </td>
  </tr>

  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>

</table>

<h2>Caso de Uso - Visão Cliente </h2>

<table class="cdu">

  <tr>
    <td class="cdu"><b>Identificador</b></td>
    <td class="cdu"> - BBA-C0001<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Nome</b></td>
    <td class="cdu"> - Comprar Passagem<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Atores</b></td>
    <td class="cdu"> - Cliente(principal), Robô, Tripulação, Atendente <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Sumário</b></td>
    <td class="cdu"> - Comprar passagem para o local escolhido pelo cliente <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Complexidade</b></td>
    <td class="cdu"> - Complexo <br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Regras de Negócio</b></td>
    <td class="cdu"> - RN1, RN2, RN3, RN4 <br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pré-Condições</b></td>
    <td class="cdu"> - Existir assento disponível <br/>
    </td>
  </tr>
  
   <tr>
    <td class="cdu"><b>Pós-Condições</b></td>
    <td class="cdu"> - Pagar valor da passagem <br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pontos de Inclusão</b></td>
    <td class="cdu"> - Não há <br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pontos de Extensão</b></td>
    <td class="cdu"> - Cancelar reserva <br/>
    </td>
  </tr>

  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h2>Fluxo Principal - Visão Cliente </h2>

<table class="cdu">

  <tr>
    <th class="cdu"><b>Ações do Ator</b></th>
    <th class="cdu"><b>Ações do Sistema</b></th>
  </tr>

  <tr>
    <td class="cdu">1. Busca programação do voo</td>
    <td class="cdu"> 2. Sistema busca e exibe os voos disponíveis para o Cliente<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 3. Realiza a reserva efetuando a compra<br/>
					 - 4. Cliente espera a aprovação<br/>
                     - 5. Robô notifica o Cliente sobre o pagamento aprovado e informações do voo<br/>
					 - 6. Robô notifica o Cliente sobre as informações do voo<br/> </td>
    <td class="cdu"> - 7. Sistema adiciona o Cliente à lista de passageiros<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 8. Cliente verifica a reserva<br/>
					 - 9. Atendente Realiza o Check-in do Cliente </td><br/>
    <td class="cdu"> - 10. Sistema verifica se o Cliente está na lista de passageiros<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 11. Atendente conclui o Check-in emitindo QR Code<br/>
						- 12. Atendente pesa a bagagem do Cliente<br/>
						- 13. Cliente é recepcionado pela Tripulação<br/>
						- 14. Tripulação realiza o voo para os Clientes </td><br/>
    <td class="cdu">	- 15. Sistema verifica se o passageiro viajou <br/>
						- 16. Sistema atualiza as informações da reserva<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h2>Fluxo Alternativo - Visão Cliente</h2>

<h4>Fluxo Alternativo - Passo 2 - Tempo Expirado<h4>
<table class="cdu">

  <tr>
    <td class="cdu">Ações do Ator</td>
    <td class="cdu"> Ações do Sistema<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> -  <br/>
    <td class="cdu"> - 2.1. Expira os 10 minutos e tem de atualizar a página<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 2.2. Cliente atualiza a página<br/>
    <td class="cdu"> - <br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Fluxo Alternativo - Passo 5 - Pagamento Recusado<h4>

<table class="cdu">

  <tr>
    <td class="cdu">Ações do Ator</td>
    <td class="cdu"> Ações do Sistema<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 5.1. Robô notifica ao Cliente que o pagamento foi recusado<br/>
					 - 5.2. Cliente volta para o Passo 3<br/>
    <td class="cdu"> - 
    </td>
  </tr>

  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Fluxo Alternativo - Passo 8 - Cancelar Reserva<h4>

<table class="cdu">

  <tr>
    <td class="cdu">Ações do Ator</td>
    <td class="cdu"> Ações do Sistema<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 8.1. Cliente cancela a reserva  <br/>
    <td class="cdu"> - 8.2. Sistema remove o Cliente da lista de passageiros
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Fluxo Alternativo - Passo 10 - Não está na Lista<h4>

<table class="cdu">
  <tr>
    <th class="cdu"><b>Ações do Ator</b></th>
    <th class="cdu"><b>Ações do Sistema</b></th>
  </tr>

  <tr>
    <td class="cdu"> - </td>
    <td class="cdu"> - 10.1. Sistema não encontra Cliente na lista<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu">10.2. Cliente volta para o primeiro passo e compra a passagem</td>
    <td class="cdu"> - </b>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Fluxo Alternativo - Passo 12 - Excesso de Bagagem<h4>
<table class="cdu">
    <th class="cdu"><b>Ações do Ator</b></th>
    <th class="cdu"><b>Ações do Sistema</b></th>
  </tr>

  <tr>
    <td class="cdu"> - 12.1. Atendente pesa a bagagem e ultrapassa os 23kg<br/>
                     - 12.2. Cliente paga a taxa por excesso de peso na bagagem<br/> </td>
    <td class="cdu"> - <br/>
    </td>
  </tr>
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>

</table>

<h2>Caso de Uso - Visão Tripulação </h2>

<table class="cdu">
 <tr>
    <td class="cdu"><b>Identificador</b></td>
    <td class="cdu"> - BBA-T0001<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Nome</b></td>
    <td class="cdu"> - Realizar o voo<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Atores</b></td>
    <td class="cdu"> - Tripulação(principal), Cliente, Robô<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Sumário</b></td>
    <td class="cdu"> - Levar os clientes ao destino <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Complexidade</b></td>
    <td class="cdu"> - Média<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Regras de Negócio</b></td>
    <td class="cdu"> - RN10<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pré-Condições</b></td>
    <td class="cdu"> - Receber passageiros e documentos em ordem<br/>
    </td>
  </tr>
  
   <tr>
    <td class="cdu"><b>Pós-Condições</b></td>
    <td class="cdu"> - Realizar voo<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pontos de Inclusão</b></td>
    <td class="cdu"> - Não há. <br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pontos de Extensão</b></td>
    <td class="cdu"> - Voos longos recebem serviço de bordo<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h2>Fluxo Principal - Visão Tripulante </h2>

<table class="cdu">
  <tr>
    <th class="cdu"><b>Ações do Ator</b></th>
    <th class="cdu"><b>Ações do Sistema</b></th>
  </tr>

  <tr>
    <td class="cdu"> - 1. Robô notifica a Tripulação sobre o voo<br/>
					 - 2. A tripulação recepciona passageiros<br/> </td>
    <td class="cdu"> - 3. Sistema verifica o QR Code<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 4. Tripulação realiza o voo para os Clientes<br/> </td>
    <td class="cdu"> - 5. Sistema verifica se o passageiro viajou<br/>
					 - 6. Sistema atualiza as informações da reserva<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h2>Fluxo Alternativo - Visão Tripulante </h2>
<h4> Fluxo Alternativo - Passo 3 - Falha QR code <h4>

<table class="cdu">

  <tr>
    <th class="cdu"><b>Ações do Ator</b></th>
    <th class="cdu"><b>Ações do Sistema</b></th>
  </tr>

  <tr>
    <td class="cdu"> - <br/>
    <td class="cdu"> - 3.1 Sistema encontra falha na leitura do QR Code<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 3.2 Cliente é barrado de entrar no avião<br/> </td>
    <td class="cdu"> - <br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4> Fluxo Alternativo - Passo 4 - Voo longo <h4>

<table class="cdu">

  <tr>
    <th class="cdu"><b>Ações do Ator</b></th>
    <th class="cdu"><b>Ações do Sistema</b></th>
  </tr>

  <tr>
    <td class="cdu"> - Tripulação realiza Serviço de bordo para os clientes <br/>
    <td class="cdu"> - <br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h2>Caso de Uso - Visão Robô </h2>

<table class="cdu">
 <tr>
    <td class="cdu"><b>Identificador</b></td>
    <td class="cdu"> - BBA-R0001<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Nome</b></td>
    <td class="cdu"> - Analisar dados<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Atores</b></td>
    <td class="cdu"> - Robô <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Sumário</b></td>
    <td class="cdu"> - Analisar pagamentos e notificar sobre o voo <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Complexidade</b></td>
    <td class="cdu"> - Simples<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Regras de Negócio</b></td>
    <td class="cdu"> - RN4, RN5<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pré-Condições</b></td>
    <td class="cdu"> - Dados do cliente atualizados<br/>
    </td>
  </tr>
  
   <tr>
    <td class="cdu"><b>Pós-Condições</b></td>
    <td class="cdu"> - Aprovação da reserva e notifica tripulação e cliente sobre o voo<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pontos de Inclusão</b></td>
    <td class="cdu"> - Confirmar reserva<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pontos de Extensão</b></td>
    <td class="cdu"> - Não há<br/>
    </td>
  </tr>

  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>

</table>

<h2> Fluxo Principal - Visão Robô </h2>

<table class="cdu">

  <tr>
    <th class="cdu"><b>Ações do Ator</b></th>
    <th class="cdu"><b>Ações do Sistema</b></th>
  </tr>

  <tr>
    <td class="cdu"> - 1. Cliente realiza reserva efetuando compra<br/>
					 - 2. Robô analisa o pagamento e notifica aprovação<br/>
					 - 3. Robô envia informações sobre o voo ao Cliente<br/>
					 - 4. Robô confirma reserva do Cliente<br/> </td>
    <td class="cdu"> - 5. Sistema adiciona o Cliente à lista de passageiros<br/>
					 - 6. Sistema notifica Tripulação sobre o voo<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>
<h2> Fluxo Alternativo - Visão Robô </h2>

<h4> Fluxo Alternativo - Passo 2 - Falha no pagamento

<table class="cdu">

  <tr>
    <th class="cdu"><b>Ações do Ator</b></th>
    <th class="cdu"><b>Ações do Sistema</b></th>
  </tr>

  <tr>
    <td class="cdu"> - 2.1 Robô encontra erro no pagamento <br/>
					 - 2.2 Robô notifica ao Cliente que o pagamento foi recusado <br/> </td>
    <td class="cdu"> - <br/> </td>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h2> Caso de Uso - Visão Atendente </h2>

<table class="cdu">
 <tr>
    <td class="cdu"><b>Identificador</b></td>
    <td class="cdu"> - BBA-A0001<br/>
    </td>
  </tr>
  <tr>
    <td class="cdu"><b>Nome</b></td>
    <td class="cdu"> - Verificar passageiros<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Atores</b></td>
    <td class="cdu"> - Atendente (principal), cliente <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Sumário</b></td>
    <td class="cdu"> - Atendente verifica informações do cliente e checar bagagem<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>Complexidade</b></td>
    <td class="cdu"> - Média<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Regras de Negócio</b></td>
    <td class="cdu"> - RN6, RN7, RN8<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pré-Condições</b></td>
    <td class="cdu"> - Cliente ter comprado passagem <br/>
    </td>
  </tr>
  
   <tr>
    <td class="cdu"><b>Pós-Condições</b></td>
    <td class="cdu"> - Atendente libera cliente para o voo<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pontos de Inclusão</b></td>
    <td class="cdu"> - Recebe lista atualizada<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>Pontos de Extensão</b></td>
    <td class="cdu"> - Bagagem fora do limite possui taxa<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h2>Fluxo Principal- Visão Atendente </h2>

<table class="cdu">
  <tr>
    <td class="cdu"><b>Ações do Atendente</b></td>
    <td class="cdu"> - <b>Ações do Sistema</b<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - </td>
    <td class="cdu"> - 1. Fornece dados do Cliente e do voo ao Atendente <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 2. Realiza o check-in do cliente <br/>
					 - 3. Analisa dados do cliente(nome completo, data de nascimento, RG/CPF) <br/> </td>
    <td class="cdu"> - 4. Informa ao atendente que os dados estão aprovados <br/>
					 - 5. Sistema gera um QR Code para o Cliente <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 6. Atendente conclui o Check-in emitindo QR Code para o cliente <br/>
					 - 7. Pegar bagagem para testar o limite de peso <br/> </td>
    <td class="cdu"> - 8. Informa que a bagagem está dentro do peso permitido <br/>
    </td>
  </tr>

</table>

<h2>Fluxo Alternativo - Visão Atendente </h2>
<h4>Fluxo Alternativo - Passo 4 - Dado não encontrado </h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>Ações do Atendente</b></td>
    <td class="cdu"> - <b>Ações do Sistema</b<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - </td>
    <td class="cdu"> - 4.1. Sistema não encontra dados na Lista de Passageiros <br/>
					 - 4.2. Sistema informa ao atendente que os dados foram negados 
    </td>
  </tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>

</table>

<h4>Fluxo Alternativo - Passo 8 - Bagagem acima do peso permitido </h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>Ações do Atendente</b></td>
    <td class="cdu"> - <b>Ações do Sistema</b<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - </td>
    <td class="cdu"> - 8.1. Sistema informa que a bagagem ultrapassou o peso permitido <br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"> - 8.2. Atendente cobra a taxa de excesso de peso ao Cliente </td>
    <td class="cdu"> -  <br/>
    </td>
  </tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
</table>