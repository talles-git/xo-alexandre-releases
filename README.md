# Xô Alexandre — Releases

APKs do app **Xô Alexandre** (bloqueio de notificações por horário, Android 13+).
O código-fonte fica apenas na máquina do desenvolvedor; aqui ficam só os APKs anexados às releases.

## Versão atual: v0.10 (Fase 3 - motor do Silenciar)

- Release: https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.10
- Download direto: https://github.com/talles-git/xo-alexandre-releases/releases/download/v0.10/xo-alexandre-v0.10.apk

Novidades da v0.10:
- Motor definitivo (Engine/ChannelDriver/AndroidChannelGateway/EchoTracker): reconcile sob Mutex único; backups no Room; aplica LOW + sem vibração sem tocar no som; restaura o original; respeita mudança manual; descarta backup de canal removido; proteção contra eco; canal novo é aplicado; UPDATED manual não é reaplicado.
- Início com chave **Ativar agendamento**, horários **Início/Fim** (TimePicker), estado (**Desligado / Ativo agora / Fora do horário**), adiantamento de 5 min, **Executar agora** e **Restaurar tudo agora**.
- Diagnóstico com **Restaurar tudo agora** (desliga a chave e restaura).
- Reconcile dispara ao abrir/retomar o app, listener conectar, mudar configuração/seleção e botões. Alarmes exatos/watchdog ficam para a Fase 5.
- 29 testes unitários passando (Janela, ChannelDriver, Engine, SelecaoApps, Protegidos).

Quem está na v0.3+ atualiza pelo próprio app: **Verificar atualização** → cartão da v0.10 → **Baixar e instalar v0.10** → confirme no instalador.

## Como testar a Fase 3

1. Aba Apps: marque WhatsApp Business e/ou Teams.
2. Início: ligue "Ativar agendamento" e ajuste Início/Fim para incluir o horário atual (ou use 17:30→08:00 se estiver no período). O log do Diagnóstico mostra "Silenciar ..." e "reconcile: Ativo agora".
3. Mande mensagem de teste: sem som e sem vibração.
4. Desligue a chave (ou tire o horário da janela) e toque em Executar agora: restaura; som/vibração voltam.
5. Diagnóstico > Restaurar tudo agora: desliga a chave e restaura.
6. Dentro da janela, altere o canal manualmente nas configurações do Android: o log mostra "Canal alterado fora do app ... backup descartado" e não reaplica.
7. Use "Copiar" no log do Diagnóstico para me enviar se algo falhar.

## Versões anteriores

- v0.9 (ajustes visuais da lista): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.9
- v0.8 (apps com ícone, sem apps do sistema): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.8
- v0.7 (Fase 2 - lista de apps): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.7
- v0.6 (Fase 1 - fundação): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.6
- v0.5 (Copiar log): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.5
- v0.4 / v0.3 / v0.2-teste: ver https://github.com/talles-git/xo-alexandre-releases/releases

## Aviso

As ferramentas de teste alteram canais de notificação de verdade. Use **Restaurar** / **Restaurar todos os backups** antes de desinstalar o app.