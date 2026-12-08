Gere casos de teste para a funcionalidade descrita abaixo.
Funcionalidade: transferência via Pix com agendamento
Produto: aplicativo de um banco digital onde o cliente realiza pagamentos, transferências e gerencia seu saldo pelo celular
Quem executa essa ação: cliente pessoa física com conta ativa, realizando pagamentos no dia a dia

O caminho principal, passo a passo:
1. O cliente acessa a área Pix, informa a chave do destinatário e digita o valor da transferência.
2. O sistema valida a chave, exibe os dados do destinatário e permite escolher entre pagar na hora ou agendar uma data futura.
3. O cliente seleciona uma data futura, revisa o resumo e confirma a operação digitando a senha transacional de 4 dígitos.
4. O sistema registra o agendamento, exibe o comprovante na tela e envia uma notificação push de confirmação.

Regras de negócio que valem para essa funcionalidade:
- O valor mínimo para transferência agendada é de R$ 1,00 e o limite máximo por transação é de R$ 5.000,00.
- A data escolhida para o agendamento deve ser de no mínimo 1 dia à frente e no máximo 90 dias corridos a partir da data atual.
- Não é permitido agendar uma transferência Pix para a própria chave do titular (mesmo CPF).

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: cliente que cancela um Pix já agendado antes da data prevista.
- Erro e validação: uma tentativa que viola cada regra listada acima.
- Borda: valor de exatamente R$ 1,00, valor de R$ 5.000,00, valor de R$ 5.000,01, agendamento para exatamente 90 dias à frente e para 91 dias à frente.

Quero receber 12 casos, em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago. Diga o que aparece na tela.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja ambíguo para você.
