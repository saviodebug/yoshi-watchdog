# yoshi-watchdog

Vigia externo do servidor de casa (homelab). Roda no GitHub Actions, fora da rede de casa, para
perceber quando o servidor inteiro some: desligado, travado ou sem internet, situação em que um
monitor rodando dentro dele não conseguiria avisar.

## Como funciona

O workflow [`vigia.yml`](.github/workflows/vigia.yml) está agendado a cada 5 minutos e também roda manualmente. O GitHub não garante esse intervalo em agendamentos: na prática ele já rodou com horas de diferença, então o vigia serve de aviso tardio, não de monitor em tempo real. Ele também desativa agendamentos de repositórios sem commits por 60 dias.

1. Consulta o endpoint de heartbeat da YOSHI Central, autenticado com um token próprio do vigia.
   A Central responde há quanto tempo recebeu o último resumo publicado pelo servidor de casa.
2. Se o último sinal tiver mais de 10 minutos, ou a Central não responder, manda um alerta para
   um webhook do Discord.
3. Enquanto o problema continuar, repete o aviso a cada 6 horas; quando o sinal volta, avisa que
   normalizou e por quanto tempo ficou fora.

O estado entre execuções (em alerta ou não, desde quando) fica num `estado.json` guardado no
cache do Actions. O log público da execução mostra só dois booleanos (`problema` e `alerta`):
nenhuma URL, resposta da Central ou detalhe do servidor.

O GitHub pausa agendamentos de repositórios públicos sem atividade por 60 dias. Por isso o último
passo faz um commit vazio quando o último commit tem mais de 45 dias.

## Configuração

Segredos do repositório (Settings → Secrets and variables → Actions):

| Segredo | Uso |
|---|---|
| `WATCHDOG_TOKEN` | Enviado no cabeçalho `X-Watchdog-Token` ao heartbeat da Central |
| `ALERT_WEBHOOK` | URL do webhook do Discord que recebe os alertas |

Permissões: o `GITHUB_TOKEN` só tem `contents: write`, usado apenas no commit de manutenção.
A action de terceiros (`actions/cache`) está fixada por SHA.

O workflow [`lint.yml`](.github/workflows/lint.yml) roda o actionlint (com shellcheck nos passos
`run`) e compila o Python embutido no vigia sempre que um workflow muda. Ele só lê o repositório.

## Licença

O repositório ainda não tem arquivo de licença.
