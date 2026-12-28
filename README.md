# Barbearia Navalha de Ouro — App de agendamento anti-falta

Projeto de estudo: um app web de agendamento para barbearia, em que o cliente agenda sozinho pelo celular, escolhendo barbeiro, serviço, dia e horário.

O diferencial é o **anti-falta**: cadeira vazia por cliente que não aparece é prejuízo direto para o barbeiro. Por isso o app já nasce pensando em reduzir faltas.

## O que já funciona

- Navegação em abas, igual aplicativo: **Início**, **Agendar** e **Meus horários**
- Tela inicial com cartões de serviços e barbeiros e o **próximo horário livre**, com botão "Pegar esse" que já preenche o formulário
- Agendamento com nome, WhatsApp validado, barbeiro, serviço, dia e horário
- Horários ocupados e que já passaram aparecem marcados e desabilitados na escolha
- **Barbearia fechada aos domingos**: não agenda nem remarca para domingo
- Lista de agendamentos separada em **próximos horários** e **já passaram**, em ordem
- **Cancelar**, **Remarcar** (sem perder o horário antigo se a nova escolha for inválida) e **Confirmar presença**
- **Lista de espera com fila** em ordem de chegada: quando um horário é cancelado ou remarcado, o app oferece para a primeira pessoa da fila
- **Lembrete na véspera** para confirmar ou cancelar
- **Botão "Chamar no WhatsApp"** no agendamento, com mensagem de confirmação já escrita
- **Chamado de retorno** a partir de 20 dias do último horário
- Visual de barbearia clássica: topo escuro, fundo creme, detalhes em caramelo, pensado para celular primeiro
- Dados guardados no navegador (localStorage), sem servidor

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo `index.html`. Sem frameworks e sem instalação.

## Como testar

1. Baixe o arquivo `index.html`.
2. Abra no navegador do computador ou do celular.
3. Agende um horário, cancele, remarque, entre na lista de espera e confira as abas.

## Próximos passos

- Banco de dados de verdade, para vários clientes usarem ao mesmo tempo sem conflito
- Lembretes automáticos no WhatsApp na véspera
- Painel do barbeiro com a agenda do dia
- Reaproveitar a mesma base para outros segmentos que sofrem com falta (clínicas, salões, aulas)

## Autoria

Luana Bernardo — Analista de Implantação de CRM e Automação de Processos, aprendendo a construir aplicativos passo a passo.
