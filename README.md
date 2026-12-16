# Xô Alexandre — Releases

APKs do app **Xô Alexandre** (bloqueio de notificações por horário, Android 13+).
O código-fonte fica apenas na máquina do desenvolvedor; aqui ficam só os APKs anexados às releases.

## Versão atual: v0.6 (Fase 1 - fundação)

- Release: https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.6
- Download direto: https://github.com/talles-git/xo-alexandre-releases/releases/download/v0.6/xo-alexandre-v0.6.apk

Novidades da v0.6:
- Abas na parte de baixo: **Início**, **Apps**, **Acessos**, **Diagnóstico**.
- Banco Room único (configuração, backups de canais, log, estado).
- Tela **Acessos**: assistente de permissões com o status real e botões para cada configuração do Android (associação companion, acesso às notificações, configurações restritas, alarmes exatos, notificações do app, bateria, instalar apps desconhecidos).
- Tela **Início**: configuração salva no Room, aviso de backups guardados e cartão de atualização.
- Tela **Diagnóstico**: backups no Room, log com Copiar/Limpar e botão **Abrir testes da Fase 0** (a ferramenta de canais continua lá).
- A aba **Apps** ainda é placeholder (Fase 2).

Se você já tem a **v0.3 ou mais nova**: abra o app → **Verificar atualização** (ou reabra) → cartão da v0.6 → **Baixar e instalar v0.6** → confirme no instalador. A atualização é por cima e preserva associação, permissões e dados.
Quem está na v0.2-teste (sem verificador) instala pelo link direto acima.

## Depois de atualizar

1. Abra **Acessos** e confira o status de cada item; use os botões para completar o que estiver PENDENTE.
2. Em **Início**, veja a configuração salva no Room e o cartão de atualização.
3. Em **Diagnóstico**, veja o log do banco; o botão **Abrir testes da Fase 0** leva à ferramenta de canais (selecionar WhatsApp Business/Teams, Silenciar, Bloquear NONE, Restaurar, Copiar log).
4. **Antes de desinstalar**, abra os testes da Fase 0 e toque em **Restaurar todos os backups**.

## Versões anteriores

- v0.5 (Copiar log): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.5
- v0.4 (teste de atualização): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.4
- v0.3 (verificador de atualização): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.3
- v0.2-teste (associação Bluetooth): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.2-teste
- Todas as releases: https://github.com/talles-git/xo-alexandre-releases/releases

## Aviso

As ferramentas de teste alteram canais de notificação de verdade. Use **Restaurar** / **Restaurar todos os backups** antes de desinstalar o app.