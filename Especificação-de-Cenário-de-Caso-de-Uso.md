<h2>Regras de Negócio</h2>

- <b>RN1:</b> O cliente deverá escolher o voo de acordo com a disponibilidade de voos baseados na origem, destino e data.
- <b>RN2:</b> Enquanto estiver em busca, deve-se executar algum tipo de ação em 10 minutos, antes que a página expire.
- <b>RN3:</b> O passageiro deve informar os dados pessoais para emissão do bilhete. Nome, sobrenome, data de nascimento, RG/CPF e e-mail.
- <b>RN4:</b> O comprador deve informar os dados de pagamento, nome, endereço e CPF.
- <b>RN5:</b> O reembolso possui uma taxa de acordo com a tarifa escolhida no momento da compra dos bilhetes.
- <b>RN6:</b> O check-in só poderá ser feito mediante ao reconhecimento da compra no sistema.
- <b>RN7:</b> O bilhete/QR Code será emitido após o check-in.
- <b>RN8:</b> Não haverá taxas extras se a bagagem respeitar o limite de  23 kg.
- <b>RN9:</b> O reembolso possui uma taxa de acordo com a tarifa dos bilhetes.
<br/><br/>

<h2>Lista de Processos</h2>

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
</table>