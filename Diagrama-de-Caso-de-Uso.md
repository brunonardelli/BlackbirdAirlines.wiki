<h2>⚠️ Diagrama de Caso de Uso</h2>

<table class="cdu">
  <tr>
    <th class="cdu"><b>Nome</b></th>
    <th class="cdu"><b>Comprar Passagem</b></th>
  </tr>
  <tr>
    <td class="cdu"><b>Atores</b></td>
    <td class="cdu">Cliente, Robô, Atendente, "Tripulação"</td>
  </tr>
  <tr>
    <td class="cdu"><b>Resumo</b></td>
    <td class="cdu">Descreve a sequência de funções realizadas para fazer a compra de um ou mais passagens.</td>
  </tr>
<td class="cdu"><b>Pré-Condições</b></td>
    <td class="cdu">Existir assento disponível</td>
  </tr>
  <tr>
    <td class="cdu"><b>Pós-Condições</b></td>
    <td class="cdu">Pagar valor da passagem</td>
  </tr>
</table>

![](https://github.com/bruno-nard/BlackbirdAirlines/blob/main/Wiki_Images/CasoDeUso.png)

<h2>⚠️ Fluxo Principal</h2>

<table class="fp">
  <tr>
    <th class="fp"><b>Ações do Ator</b></th>
    <th class="fp"><b>Ações do Sistema</b></th>
  </tr>
  <tr>
    <td class="fp">1. Cliente informa o dia que deseja viajar</td>
    <td class="fp">2. Sistema busca pelos voos disponíveis no dia <br /> 3. Sistema exibe os voos disponíveis para o Cliente</td>
  </tr>
  <tr>
    <td class="fp">4. Cliente seleciona uma "reserva"</td>
    <td class="fp">5. Sistema exibe informações detalhadas do voo</td>
  </tr>
<td class="fp">6. Cliente analisa e solicita reserva<br /> 7. Cliente preenche o formulário com os dados</td>
    <td class="fp">8. Sistema verifica se os campos estão preenchidos<br /> corretamente e envia ao Robô</td>
  </tr>
  <tr>
    <td class="fp">9. Atendente faz o check-in do Cliente</td>
    <td class="fp">10. Sistema gera ticket em QR Code</td>
  </tr>
</table>

<h2>⚠️ Fluxo Alternativo</h2>