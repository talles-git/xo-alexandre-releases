# Xô Alexandre — Releases

APKs do app **Xô Alexandre** (bloqueio de notificações por horário, Android 13+).
O código-fonte fica apenas na máquina do desenvolvedor; aqui ficam só os APKs anexados às releases.

## Versão atual: v0.11 (Fase 3 - correções no motor)

- Release: https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.11
- Download direto: https://github.com/talles-git/xo-alexandre-releases/releases/download/v0.11/xo-alexandre-v0.11.apk

Novidades da v0.11:
- Mensagens de prontidão distintas: acesso às notificações / associação companion / listener não conectado.
- Rebind automático do listener (NotificationListenerService.requestRebind) quando o acesso está concedido mas o serviço está offline.
- **Restaurar tudo agora** (Início e Diagnóstico) agora também restaura os backups antigos da tela de testes da Fase 0, além dos backups do motor no Room.

Se o log mostrar "Backups carregados da memória: N", são backups da tela de testes da Fase 0; use "Restaurar tudo agora" ou a tela de testes > "Restaurar todos os backups".

Quem está na v0.3+ atualiza pelo próprio app: **Verificar atualização** → cartão da v0.11 → **Baixar e instalar v0.11** → confirme no instalador.

## Como testar a Fase 3 (v0.10/v0.11)

1. Acessos: confirme associação e acesso às notificações OK e o listener conectado (se aparecer listener não conectado, use Solicitar acesso / Atualizar status).
2. Diagnóstico > Restaurar tudo agora (zera também os backups antigos da tela de testes).
3. Apps: marque WhatsApp Business e/ou Teams.
4. Início: ligue "Ativar agendamento" e ajuste Início/Fim para incluir o horário atual. O log deve mostrar "reconcile(...): Ativo agora" e "Silenciar ...".
5. Mande mensagem de teste: sem som e sem vibração.
6. Desligue a chave (ou tire o horário da janela) e toque em Executar agora: restaura; o som/vibração voltam.
7. Dentro da janela, altere o canal manualmente nas configurações do Android: o log mostra "Canal alterado fora do app ... backup descartado" e não reaplica.
8. Use "Copiar" no log do Diagnóstico se precisar enviar.

## Versões anteriores

- v0.10 (Fase 3 - motor do Silenciar): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.10
- v0.9 (ajustes visuais da lista): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.9
- v0.8 (apps com ícone, sem apps do sistema): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.8
- v0.7 (Fase 2 - lista de apps): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.7
- v0.6 (Fase 1 - fundação): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.6
- Todas as releases: https://github.com/talles-git/xo-alexandre-releases/releases

## Aviso

As ferramentas de teste alteram canais de notificação de verdade. Use **Restaurar** / **Restaurar todos os backups** antes de desinstalar o app.