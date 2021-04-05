<h2>📘 Dicionário</h2>
<h4>TICKET_QRCODE</h4>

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
    <td class="cdu"><b>public Function Chegada()::bool</b></td>
    <td class="cdu"> O voo pode ou não acontecer.<br/>
    </td>
  </tr>
  
   <tr>
   <td class="cdu"><b>public Function Partida ()::bool</b></td>
   <td class="cdu"> O voo pode ou não acontecer.<br/>
   </td>
 </tr>
  
  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>
</table>