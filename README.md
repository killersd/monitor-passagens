# Monitor de passagens

Monitora passagens entre quaisquer aeroportos atendidos pelo Google Flights. A
origem, o destino, as datas, os passageiros, a classe, a moeda e os limites de
monitoramento sao definidos em `config.json`; o projeto nao fica preso a uma
rota especifica.

Le os precos do Google Flights e usa apenas a biblioteca padrao do Python 3.10+.
Nao precisa instalar nada.

## 1. Criar o bot do Telegram

1. No Telegram, fale com o **@BotFather** e envie `/newbot`.
2. Escolha um nome e um usuario para o bot. Ele devolve um token parecido com
   `123456789:AAH...`.
3. Envie qualquer mensagem para o seu bot (por exemplo `/start`) para abrir a conversa.
4. Descubra o seu `chat_id` abrindo no navegador:
   `https://api.telegram.org/bot<SEU_TOKEN>/getUpdates` e procure por
   `"chat":{"id":123456789`.

## 2. Configurar a viagem

Copie `config.exemplo.json` para `config.json` e edite os valores para a viagem
que deseja acompanhar. Use os codigos IATA dos aeroportos, como `GRU`, `AJU` ou
`LIS`, e datas no formato `AAAA-MM-DD`.

```json
{
  "origem": "GRU",
  "destino": "LIS",
  "data_ida": "2027-04-24",
  "data_volta": "2027-04-26",
  "adultos": 1,
  "classe": "economica",
  "moeda": "BRL",
  "preco_maximo": 1200,
  "intervalo_minutos": 60,
  "telegram_bot_token": "",
  "telegram_chat_id": ""
}
```

Todos os campos de viagem e monitoramento ficam no JSON:

| Campo | Descricao |
| --- | --- |
| `origem`, `destino` | Codigos IATA dos aeroportos de partida e chegada |
| `data_ida`, `data_volta` | Datas no formato `AAAA-MM-DD`; deixe `data_volta` como `""` para pesquisar so ida |
| `adultos` | Quantidade de passageiros adultos |
| `classe` | `economica`, `premium`, `executiva` ou `primeira` |
| `moeda` | Moeda dos precos, por exemplo `BRL`, `USD` ou `EUR` |
| `preco_maximo` | Limite que dispara o alerta |
| `intervalo_minutos` | Intervalo entre consultas no modo continuo |
| `telegram_bot_token`, `telegram_chat_id` | Credenciais e destinatario das notificacoes |

### Voos especificos (opcional)

Alem da pesquisa principal, da para acompanhar voos escolhidos pelo numero. Cada
item de `voos_monitorados` e um monitoramento a parte, com alerta proprio:

```json
"voos_monitorados": [
  {
    "nome": "Gol AJU-CGH via GIG",
    "origem": "AJU",
    "destino": "CGH",
    "data_ida": "2027-04-23",
    "data_volta": "2027-04-26",
    "voos_ida": ["G3 2001", "G3 1447"],
    "voos_volta": ["G3 1450", "G3 2002"],
    "preco_maximo": 850
  }
]
```

| Campo | Descricao |
| --- | --- |
| `nome` | Como o monitoramento aparece no log e no Telegram |
| `origem`, `destino` | Primeira e ultima cidade da viagem (as conexoes nao entram aqui) |
| `voos_ida`, `voos_volta` | Voos de cada sentido, na ordem, com o codigo da companhia (`G3 2001`) |
| `data_ida`, `data_volta`, `preco_maximo` | Se faltarem, vem da pesquisa principal |

So conta o itinerario formado exatamente por esses voos, na ordem dada. Cada
verificacao faz tres consultas a mais por monitoramento: so ida da ida, so ida
da volta e ida e volta com a ida ja escolhida, que da o preco exato do par
comprado junto. O alerta sai quando o menor entre a soma dos dois trechos e o
total comprado junto fica abaixo de `preco_maximo`.

Os valores acima sao apenas um exemplo: altere origem, destino e os demais
campos no `config.json` para cada monitoramento. Mantenha o token do bot em
segredo. Se preferir nao guarda-lo no arquivo, use as variaveis de ambiente
`TELEGRAM_BOT_TOKEN` e `TELEGRAM_CHAT_ID`, que tem prioridade sobre o JSON.

Confirme o envio:

```powershell
python monitor_passagens.py --testar-telegram
```

## 3. Rodar

Uma consulta unica:

```powershell
python monitor_passagens.py --once
```

Modo continuo, consultando a cada 60 minutos:

```powershell
python monitor_passagens.py
```

Ou use `executar.ps1`, que so chama o script na pasta certa.

Opcoes uteis:

| Opcao | Efeito |
| --- | --- |
| `--once` | uma consulta e sai (ideal para o Agendador de Tarefas) |
| `--intervalo 30` | 30 minutos entre consultas no modo continuo |
| `--preco-maximo 900` | muda o limite do alerta |
| `--sem-notificar` | so consulta e mostra os precos, sem Telegram |
| `--previa` | consulta agora e manda o alerta no Telegram, mesmo acima do limite |
| `--origem` `--destino` `--data-ida` `--data-volta` `--adultos` | sobrescrevem o `config.json` |
| `--verbose` | mostra a URL consultada e mais detalhes |

## 4. Agendar no Windows

Rodar a cada hora sem manter o terminal aberto:

```powershell
./agendar-tarefa.ps1
```

Isso cria a tarefa `MonitorPassagensAJU-GRU` no Agendador de Tarefas, executando
`--once` de hora em hora e usando os parametros definidos em `config.json`. Para remover:

```powershell
Unregister-ScheduledTask -TaskName "MonitorPassagensAJU-GRU" -Confirm:$false
```

## Como o alerta se comporta

- Alerta quando o menor preco da viagem fica **abaixo** de `preco_maximo`. Esse
  preco e o menor entre o total de ida e volta comprado junto e a soma dos dois
  trechos comprados separados.
- A mensagem abre com o bloco **PRECOS**, que separa o valor da ida, o da volta,
  a soma dos dois e o total de ida e volta comprando junto. Cada valor vem com a
  companhia e o horario do voo mais barato daquele trecho.
- Depois vem as tres melhores opcoes de **ida** e as tres de **volta**, cada uma
  com companhia, horarios, duracao, paradas, o preco do trecho avulso e o total
  de ida e volta com aquele voo.
- Em viagens de ida e volta, cada verificacao faz quatro consultas: a lista de
  ida e a lista de volta da pesquisa de ida e volta, que dao o total da viagem,
  e uma pesquisa de so ida para cada trecho, que da o preco separado de cada um.
- Envia o alerta em toda consulta que encontrar preco abaixo de `preco_maximo`,
  sem intervalo minimo entre avisos.
- O historico fica em `estado.json` (`menor_preco_ida`, `menor_preco_volta`,
  `menor_total`, `melhores_ida` e `melhores_volta`) e o log em `monitor.log`.
  Os voos especificos ficam em `voos_monitorados`, um registro por `nome`.
- Cada voo especifico manda sua propria mensagem, com o preco da ida, o da
  volta, a soma e o total comprando junto. Um erro numa consulta nao impede as
  outras. `--previa` manda tambem essas mensagens.

## Limitacoes

- Os precos vem da pagina publica do Google Flights. Se o Google mudar o HTML ou
  bloquear as consultas, o script registra `Nenhum preco extraido` no log. Nesse
  caso o seletor em `parse_voos` precisa ser ajustado.
- Intervalos muito curtos aumentam a chance de bloqueio. Como sao quatro
  requisicoes por verificacao, mais tres para cada voo especifico, uma consulta por hora e um bom limite; evite menos
  de 30 minutos.
- Precos sao para o total de passageiros configurado, sem bagagem despachada, e
  podem variar na hora da compra.
- Na pesquisa principal, o total combina a ida mais barata com a volta mais
  barata, o que pode dar um valor um pouco diferente do par que voce comprar;
  confira no link antes de comprar. Os voos especificos nao tem esse problema:
  o total deles vem com a ida ja escolhida na URL.
- Os voos especificos sao lidos dos dados embutidos na pagina (blocos
  `AF_initDataCallback`), em `parse_itinerarios`. Se o Google mudar esse formato,
  o log mostra `Nenhum itinerario lido`.
