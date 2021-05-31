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

***

<h2>📑 Caso de Uso</h2>

![](https://github.com/bruno-nard/BlackbirdAirlines/blob/main/Wiki_Images/DiagramaCasoDeUso.png)


***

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

<h2> Vídeo Explicativo</h2>

https://youtu.be/qqaqM5RWo0M