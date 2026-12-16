# Xô Alexandre — Releases

APKs do app **Xô Alexandre** (bloqueio de notificações por horário, Android 13+).
O código-fonte fica apenas na máquina do desenvolvedor; aqui ficam só os APKs anexados às releases.

## Versão atual: v0.5

- Release: https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.5
- Download direto: https://github.com/talles-git/xo-alexandre-releases/releases/download/v0.5/xo-alexandre-v0.5.apk

Novidade da v0.5: botão **Copiar log** na tela de teste (copia as últimas linhas do log para a área de transferência).

Se você já tem a **v0.3 ou v0.4** instalada: abra o app e toque em **Verificar atualização** (ou reabra o app; ele verifica 1x/dia) — o cartão da v0.5 aparece, toque em **Baixar e instalar v0.5** e confirme no instalador do Android. A atualização é por cima e preserva os dados.
Quem está na v0.2-teste (sem verificador) instala pelo link direto acima.

## Testar o app (Fase 0)

1. Abra o app e toque em **Associar aparelho Bluetooth (seletor do sistema)**. Ligue a Localização (GPS) e o Bluetooth; escolha qualquer aparelho Bluetooth por perto e confirme. (A associação self-managed não é permitida pelo Android para apps comuns.)
2. Se o Android bloquear por "configurações restritas": Configurações > Apps > Xô Alexandre > menu (3 pontos) > **Permitir configurações restritas**.
3. Depois de associar, o app chama o pedido de acesso às notificações sozinho; se não conceder, use os botões de acesso às notificações e **Atualizar estado**. Os três itens devem ficar OK.
4. Em **Canais dos apps**, escolha WhatsApp Business ou Teams, toque em **Listar canais de ...** e selecione o canal principal de mensagens (`individual_chat_defaults_5` no WhatsApp Business).
5. Teste **Silenciar**, **Bloquear (NONE)** e **Restaurar**, mandando mensagens de teste de outro celular.
6. Se algo falhar, toque em **Copiar log** e cole o texto.

## Outras versões

- v0.4 (latest anterior, teste de atualização): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.4
- v0.3 (verificador de atualização): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.3
- v0.2-teste (associação Bluetooth): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.2-teste
- Todas as releases: https://github.com/talles-git/xo-alexandre-releases/releases

## Aviso

Esta versão de teste altera canais de notificação de verdade. Use **Restaurar** ou **Restaurar todos os backups** antes de desinstalar o app. Os backups ficam salvos no aparelho; se o app fechar, reabra e toque em Restaurar todos os backups.