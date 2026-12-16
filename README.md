# Xô Alexandre — Releases

APKs do app **Xô Alexandre** (bloqueio de notificações por horário, Android 13+).
O código-fonte fica apenas na máquina do desenvolvedor; aqui ficam só os APKs anexados às releases.

## Versão atual: v0.7 (Fase 2 - lista de apps)

- Release: https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.7
- Download direto: https://github.com/talles-git/xo-alexandre-releases/releases/download/v0.7/xo-alexandre-v0.7.apk

Novidades da v0.7:
- Aba **Apps** funcional: busca, filtro padrão só apps do usuário, checkbox **Mostrar apps do sistema**, **Marcar todos** / **Desmarcar todos** (só a lista visível, ignoram protegidos), contador de marcados.
- **Protegidos** detectados em tempo real (discador padrão, SMS padrão, relógio/alarme, Configurações, SystemUI e o próprio app) com cadeado e não marcáveis; botão **Proteger/Desproteger** para a lista editável.
- Seleção e protegidos extras salvos no Room (sobrevivem a fechar/reabrir). Padrão: nenhum marcado.
- Voltar do Android dentro de "Abrir testes da Fase 0" agora volta ao app (e nas outras abas volta para Início).
- 9 testes unitários novos passando (filtro/busca/marcar-todos e detecção de protegidos).

Quem está na v0.3+ atualiza pelo próprio app: **Verificar atualização** → cartão da v0.7 → **Baixar e instalar v0.7** → confirme no instalador.

## Teste manual da v0.7

1. Aba Apps: comece com 0 marcados; busque "WhatsApp" e "Teams".
2. Marque/desmarque apps, feche e reabra o app: a seleção deve continuar.
3. Ligue "Mostrar apps do sistema": Configurações, SystemUI e Xô Alexandre aparecem com cadeado.
4. Teste "Proteger"/"Desproteger" em um app qualquer.
5. Teste "Marcar todos" com/sem apps do sistema e com busca ativa; protegidos ficam de fora.
6. Diagnóstico > Abrir testes da Fase 0 > Voltar do Android retorna ao app.

## Versões anteriores

- v0.6 (Fase 1 - fundação): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.6
- v0.5 (Copiar log): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.5
- v0.4 (teste de atualização): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.4
- v0.3 (verificador de atualização): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.3
- v0.2-teste (associação Bluetooth): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.2-teste
- Todas as releases: https://github.com/talles-git/xo-alexandre-releases/releases

## Aviso

As ferramentas de teste alteram canais de notificação de verdade. Use **Restaurar** / **Restaurar todos os backups** antes de desinstalar o app.