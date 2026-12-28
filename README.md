# Barbearia Navalha de Ouro — App de agendamento anti-falta

Projeto de estudo: um app web de agendamento para barbearia, em que o cliente agenda sozinho pelo celular, escolhendo barbeiro, serviço, dia e horário.

O diferencial é o **anti-falta**: cadeira vazia por cliente que não aparece é prejuízo direto para o barbeiro. Por isso o app já nasce pensando em reduzir faltas.

## O que já funciona

- Agendamento com nome, barbeiro, serviço, dia e horário
- Não agenda sem nome ou sem dia
- Não agenda em data ou horário que já passou
- Não deixa marcar o mesmo barbeiro duas vezes no mesmo horário
- Lista de agendamentos com **Cancelar** e **Confirmar presença**
- **Lista de espera com fila**: várias pessoas podem esperar pelo mesmo horário, na ordem de chegada, com posição na fila. Quando um horário é cancelado, ele é oferecido para a primeira pessoa da fila
- **Lembrete na véspera** para quem ainda não confirmou presença
- **Chamado de retorno** a partir de 20 dias do último horário

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo (`index.html`). As reservas ficam guardadas no `localStorage` do navegador.

## Como testar

Baixe o `index.html` e abra no navegador. Não precisa instalar nada.

## Próximos passos

- Botão Remarcar
- Mostrar o serviço na lista de agendamentos
- Avisos de verdade no WhatsApp (hoje os avisos aparecem só na tela)
- Banco de dados, para as reservas não ficarem só neste navegador
- Reaproveitar a mesma base para outros segmentos (salão, clínica, petshop)

## Sobre

Projeto fictício, criado para aprender a construir aplicativos passo a passo, a partir de uma dor real de operação: cliente que falta sem avisar.

Feito por [Luana Bernardo](https://github.com/LuanaCBernardo), Analista de Implantação de CRM e Automação de Processos.
