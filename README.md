# Xô Alexandre — Releases

APKs do app **Xô Alexandre** (bloqueio de notificações por horário, Android 13+).
O código-fonte fica apenas na máquina do desenvolvedor; aqui ficam só os APKs anexados às releases.

## Testar a atualização automática (recomendado)

1. Instale a **v0.3** (versão com o verificador de atualização):
   https://github.com/talles-git/xo-alexandre-releases/releases/download/v0.3/xo-alexandre-v0.3.apk
2. Se o Android pedir, permita instalar apps desconhecidos para o navegador.
3. Abra o app **Xô Alexandre**. Ao abrir, ele consulta a última release do GitHub.
4. Deve aparecer o cartão **Nova versão v0.4 disponível**. Toque em **Baixar e instalar v0.4**.
5. Acompanhe a barra de progresso e confirme a instalação no instalador do Android (atualização por cima, preserva os dados).
6. Reabra o app: a versão instalada será **0.4** e a verificação dirá que está na versão mais recente.

Também há o botão **Verificar atualização** (manual) e a verificação automática é feita no máximo 1x por dia.

## Outras versões

- Última release: https://github.com/talles-git/xo-alexandre-releases/releases/latest (v0.4)
- v0.4 (para instalar direto): https://github.com/talles-git/xo-alexandre-releases/releases/download/v0.4/xo-alexandre-v0.4.apk
- v0.2-teste (primeira com associação por Bluetooth): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.2-teste
- Todas as releases: https://github.com/talles-git/xo-alexandre-releases/releases

## Instalar e testar a Fase 0 no app

1. Abra o app e toque em **Associar aparelho Bluetooth (seletor do sistema)**. Escolha qualquer aparelho Bluetooth na tela do sistema. (A associação self-managed não é permitida pelo Android para apps comuns.)
2. Se o Android bloquear por "configurações restritas": Configurações > Apps > Xô Alexandre > menu (3 pontos) > **Permitir configurações restritas**.
3. Depois de associar, o app chama o pedido de acesso às notificações sozinho; se não conceder, use os botões de acesso às notificações e **Atualizar estado**.
4. Em **Canais dos apps**, escolha WhatsApp Business ou Teams, toque em **Listar canais de ...**, selecione um canal e teste **Silenciar**, **Bloquear (NONE)** e **Restaurar**.

## Aviso

Esta versão de teste altera canais de notificação de verdade. Use **Restaurar** ou **Restaurar todos os backups** antes de desinstalar o app. Os backups ficam salvos no aparelho; se o app fechar, reabra e toque em Restaurar todos os backups.