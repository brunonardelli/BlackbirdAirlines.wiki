<h2>🧾 <b>Diagrama de Modelo de Negócio</b></h2>
<h3>Contexto</h3>
Blackbird Airlines é uma companhia aérea que visa o conforto de seus clientes, nós disponibilizamos para os nossos clientes toda a segurança e conforto que começa a partir da compra de seu assento até a chegada em seu destino. Nossos funcionários são altamente capacitados para atende-los e tornar a viagem segura e confortável. Nosso sistema de reservas conta com um sistema altamente seguro, automático e tecnológico. Contamos também com atendimento 24/7 através de nossos chatbots.
<br>

***

<h3>Cliente</h3>

- Solicitar Reserva
- Adicionar Informações Pessoais
- Solicitar Suporte
- Realizar Pagamento
- Receber Dados do Voo
- Ir ao Aeroporto

<h3>Atendente</h3>

- Atender o Cliente
- Pesar a Bagagem
- Realizar o Check-in

<h3>Robô</h3>

- Avaliar Reserva
- Validar Dados de Pagamento
- Enviar Dados do Voo

<h3>Tripulação</h3>

- Receber Dados do Voo
- Verificar Documentos dos Passageiros
- Conduzir o Avião
- Realizar Serviço de Bordo
- Aterrissar no Destino

![](https://github.com/bruno-nard/BlackbirdAirlines/blob/main/Wiki_Images/ModeloNegocio.png)

***

<h2> Fluxo Principal</h2>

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

  <tr>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ </b></th>
    <th class="cdu"><b>⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀⠀ ⠀⠀⠀</b></th>
  </tr>

</table>