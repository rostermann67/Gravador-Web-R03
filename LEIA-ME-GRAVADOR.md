# Catálogo 2.18 — Gravador Web R03 / BUFFER-R03

Correção da recuperação com `POST 302` e `BATCH_ACK_PENDENTE`, mantendo o catálogo e os perfis Supervisório R5/R4 da publicação original.

## Atualizar o T8100

1. Recarregue o gravador com Ctrl+F5 e confira **Gravador Web R03**.
2. Use **ATUALIZAR — PRESERVAR DADOS**, do firmware normal, com **Erase device desmarcado**.
3. Reinicie e acompanhe `BUFFER RECUPERACAO INDIVIDUAL: confirmados=... | pendentes=...` no monitor.

Não use DO ZERO, limpeza do buffer ou reset de identidade para recuperar a fila. Se a configuração permanece correta, não é necessário regravar a Etapa 3.

A fila pode diminuir antes de a aplicação voltar a preservar novos pacotes: o journal registra as confirmações primeiro; a compactação libera o espaço físico quando já pode criar uma cópia verificada. Nesse período, a linha Principal pode ainda mostrar o erro local `-11` do pacote atual. O indicador da recuperação é a redução dos pendentes nos logs históricos.

## Correções

- Na R02, a recuperação por lotes não tentava os registros históricos individualmente quando não havia ACK de lote. A R03 usa o caminho GET individual original da Platform, conservando a query e exigindo o ACK de cada pacote antes da remoção.
- Depois de um lote não confirmado, o firmware aguarda 60 segundos antes de sondar novamente o POST. Enquanto isso, pode continuar a recuperação individual. Não transforma `BATCH_ACK_PENDENTE` ou HTTP 200 em confirmação.
- A conferência do ACK individual usa Serial, Epoch e Seq **do registro transmitido**, incluindo históricos, e não a identidade atual como substituta.
- A consulta do ACK de lote usa o serial do primeiro registro efetivamente incluído no lote. Nenhum serial armazenado é reescrito.
- A R16.14 pode retornar `ACK_BATCH|CONFIRMED=...|STORED=...|DUP=...|INTERVAL=...`, sem `SKIPPED`. A R03 aceita essa forma apenas se todos os registros esperados estiverem contabilizados como gravados ou duplicados. Se `SKIPPED` estiver presente, continua exigindo zero e rejeitando valores inválidos/duplicados.
- O log mostra também a resposta obtida do POST via ContentService, para não ocultar um eventual erro da Platform atrás de uma consulta pendente.

O motivo interno de o endpoint real retornar pendente não foi confirmado pela leitura da planilha em produção; foram analisados o print e o código R16.14 disponível. A correção fornece uma rota alternativa já suportada pela Platform, sem apagar dados nem exigir alteração do script para instalar o firmware.

## Perfis preservados

Normal M79: Supervisório R4 com Saída 1 em GPIO26, condicionado ao vínculo, à regra e à disponibilidade do pino. R5 e R4 de quatro relés: GPIO26, GPIO25, GPIO27 e GPIO14, com versões ativo alto e ativo baixo. R5 mantém informes em lote e exige receptor R01.6 ou posterior; R4 mantém informes individuais. Diagnóstico continua sem controle de relés.

Aquisição em segundo plano, sensores, calibrações, janelas de vazão/volume, regras e TLS do Supervisório são mantidos. A recuperação ocorre fora do bloqueio de aquisição. A opção PRESERVAR grava apenas a aplicação, mantendo NVS/LittleFS; não muda nome, ID, Epoch, sequência ou Wi-Fi.

## Validação e limites

A simulação usa as funções reais de POST, consulta de ACK, envio GET, replay, recuperação e envio normal, com HTTP e LittleFS simulados. Reproduz a R02 sem reduzir a fila; na R03, confirma drenagem e retomada do envio atual. Inclui POST já gravado com recibo perdido, ACK de outra identidade, resposta genérica OK, falha de rede, formato legado R16.14 e horário histórico ausente.

As seis variantes são compiladas para ESP32 clássico de 4 MB, DIO 80 MHz e partições `no_ota`, com core ESP32 Arduino 3.3.12. GPIOs e polaridades são conferidos nos ELFs. Não houve flash USB, ESP32 físico ou acionamento de cargas nestes testes. A recuperação do equipamento real precisa ser acompanhada.

Sem espaço e sem ACK, novas medições podem deixar de ser preservadas; nenhum buffer finito evita perdas em uma interrupção indefinida. A atualização não recupera medições que nunca foram armazenadas e não inventa timestamps para registros `UNSYNCED`.

A referência original permanece em https://github.com/rostermann67/SENS-INSTALLER-CATALOGO2_18 . A versão R02 anterior fica preservada na branch `backup/pre-buffer-r03` deste gravador de teste.
