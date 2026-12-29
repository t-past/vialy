# Vialy

Controle de aplicações de medicamentos injetáveis (subcutâneos e intramusculares): região do corpo com rodízio sugerido, quanto puxar na seringa, agenda da próxima dose, histórico e peso.

Versão de teste instalável (PWA), feita para a família experimentar.

- **Dados:** ficam só no aparelho de cada pessoa (localStorage). Nada vai para servidor. Use "Fazer backup" na tela Histórico.
- **Instalar:** no iPhone, Safari → Compartilhar → Adicionar à Tela de Início. No Android, Chrome → Instalar app.
- **Lembretes:** a tela Notificações gera um arquivo .ics para a agenda do celular, com alarme 15 min antes e na hora.
- **Atualizar:** ao mudar arquivos, aumente `VERSAO` em `sw.js`.

Este app não substitui orientação médica. Confira toda dose com a prescrição e com o profissional de saúde.

## Novidades (18/12/2026)

- **Estoque**: quantos mL restam, quantas aplicações ainda dá e aviso quando está acabando.
- **Tela "Hoje"** no Início: o que falta aplicar hoje e registro em um toque, com a região já sugerida.
- **Frequência flexível**: a cada X horas ou dias, dias fixos da semana, ou todo dia com vários horários, com prévia das próximas datas.
- **Reação no local**: ao registrar, marque dor, caroço ou outra reação. O rodízio evita aquela região pelos dias configurados.
- **Meta de peso e IMC** na tela Peso.
- **Histórico antigo**: quem já usava antes pode preencher as aplicações passadas (ficam marcadas como estimadas).
- **Exames periódicos** na tela Exames, com aviso de quando repetir.

Os valores padrão de dias (7 para repetir região, 14 para região com reação) são suposições, não regras clínicas. Confirme com seu médico ou enfermeiro.

## Novidades (25/12/2026)

- **Agenda com calendário mensal**: doses feitas, previstas e sem registro por dia, filtro por medicamento e detalhe do dia com botão Registrar.
- **Peso**: filtro de período (7d, 30d, 3m, 6m, Total) e, no Início, uma faixa com peso atual, início, perdido e meta.
- **Gráficos**: ésteres de testosterona (enantato, cipionato, propionato, undecanoato) aparecem em **ng/dL**; a escala é calibrada pela média da bula do Xyosted (75 mg/semana ≈ 553 ng/dL) e não é medida de ninguém. Empilhamento de doses **só demonstrativo**, a partir de meias-vidas publicadas (fonte mostrada em cada cartão). Não mede nível no sangue e não serve para decidir dose. Insulina fica fora de propósito.
