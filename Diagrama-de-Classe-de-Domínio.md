![](https://github.com/bruno-nard/BlackbirdAirlines/blob/main/Wiki_Images/ClasseDominio.PNG)

<h2>📘 Dicionário</h2>
<h4>Ticket_QRcode</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>public NumeroTicket::int</b></td>
    <td class="cdu"> Gera o número do ticket.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private CodigoReserva::string</b></td>
    <td class="cdu"> Gera o código de reserva.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>public Descrição::string</b></td>
    <td class="cdu"> Armazena as Informações de voo, horário, portão.<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Tripulação</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>public EfetuarVoo::bool</b></td>
    <td class="cdu"> Pode ou não acontecer o voo.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>public ChecarQRcode()::bool</b></td>
    <td class="cdu"> A tripulação checa o QRcode.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>public ServiçoBordo()::bool</b></td>
    <td class="cdu"> Se o voo possuir 2 ou mais horas, o serviço acontecerá.<br/>
    </td>
  </tr>
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Voo</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>private NumVoo::int</b></td>
    <td class="cdu"> ID do voo.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private Destino::string</b></td>
    <td class="cdu"> Informação sobre o destino.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private Chegada::date</b></td>
    <td class="cdu"> Informação sobre a data do voo.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>private Descrição::string</b></td>
    <td class="cdu"> Informações adicionais sobre o voo, portão, classe.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>public Chegada()::bool</b></td>
    <td class="cdu"> O voo pode ou não acontecer.<br/>
    </td>
  </tr>
  
   <tr>
   <td class="cdu"><b>public Partida ()::bool</b></td>
   <td class="cdu"> O voo pode ou não acontecer.<br/>
   </td>
 </tr>
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Pagamento</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>private Quantidade::int</b></td>
    <td class="cdu"> Quantidade de passagens que serão compradas.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private Data::date</b></td>
    <td class="cdu"> Data que o pagamento será efetuado.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private Detalhamento::string</b></td>
    <td class="cdu"> Forma em que será efetuado o pagamento (Crédito, Débito, Pix..).<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>public Pagar Online()</b></td>
    <td class="cdu"> Cliente efetua o pagamento através do site da companhia aérea.<br/>
    </td>
  </tr>
  
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Assentos</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>private TipoAssento::string</b></td>
    <td class="cdu"> Quantidade de passagens que serão compradas.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private NumAssento::int</b></td>
    <td class="cdu"> Número de assento escolhido pelo Cliente.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>public Vazio()</b></td>
    <td class="cdu"> Informa quais assentos estão vazios para serem escolhidos.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>public Ocupado()</b></td>
    <td class="cdu"> Informa quais assentos já foram escolhidos e estão ocupados.<br/>
    </td>
  </tr>
  
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>EscalaDeVoos</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>private NumVoo:: int</b></td>
    <td class="cdu"> ID do voo.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private DataPartida:: date</b></td>
    <td class="cdu"> Informação sobre o destino.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private Preço:: float</b></td>
    <td class="cdu"> Informação sobre o preço do voo<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>public Chegada()::bool</b></td>
    <td class="cdu"> Quando o voo chegará ao destino.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>public Partida ()::bool</b></td>
    <td class="cdu"> Quando o voo sairá do ponto de partida.<br/>
    </td>
  </tr>
  
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Atendente</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>private NumAtend:: int</b></td>
    <td class="cdu"> ID do atendente.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private Endereço:: string</b></td>
    <td class="cdu">  Endereço em que o funcionario reside.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>public RealizarCheck-in()</b></td>
    <td class="cdu"> Realizar o Check-in.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>public PesarBagagem()</b></td>
    <td class="cdu"> Pesar a bagagem do Cliente e verificar se está abaixo de 23kg.<br/>
    </td>
  </tr>
  
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>ListaPassageiros</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>public Remover()</b></td>
    <td class="cdu"> Remove o Cliente que cancelou a reserva da Lista.<br/>
    </td>
  </tr>
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Robô</h4>

<table class="cdu">

  <tr>
    <td class="cdu"><b>public Adicionar::bool</b></td>
    <td class="cdu"> Confirma a reserva do Cliente.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>public AnalisarPagamento()::bool</b></td>
    <td class="cdu"> Robô verifica se o pagamento foi aprovado.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>public Notificar()</b></td>
    <td class="cdu"> Robô notifica os passageiros e a tripulação.<br/>
    </td>
  </tr>

  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>

<h4>Cliente</h4>

<table class="cdu">
  <tr>
    <td class="cdu"><b>private NumIdent:: int</b></td>
    <td class="cdu"> Cliente informa sua identidade.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private Procura:: string</b></td>
    <td class="cdu"> Cliente procura o melhor voo.<br/>
    </td>
  </tr>

  <tr>
    <td class="cdu"><b>private Destino:: string</b></td>
    <td class="cdu"> O cliente procura o destino que deseja viajar.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>private NúmeroAssento:: int</b></td>
    <td class="cdu"> O Cliente escolhe o número do assento que deseja sentar.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>private DataViagem:: date</b></td>
    <td class="cdu"> O cliente escolhe a data que ele prefere viajar.<br/>
    </td>
  </tr>
  
  <tr>
    <td class="cdu"><b>public Viajar(): bool</b></td>
    <td class="cdu"> Cliente pode ou não viajar.<br/>
    </td>
  </tr>
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>