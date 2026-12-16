# Xô Alexandre — Releases

APKs do app **Xô Alexandre** (bloqueio de notificações por horário, Android 13+).
O código-fonte fica apenas na máquina do desenvolvedor; aqui ficam só os APKs anexados às releases.

## Versão atual: v0.8 (Fase 2 - ajustes)

- Release: https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.8
- Download direto: https://github.com/talles-git/xo-alexandre-releases/releases/download/v0.8/xo-alexandre-v0.8.apk

Novidades da v0.8:
- **Apps do sistema nunca aparecem** na lista e são sempre protegidos (checkbox "Mostrar apps do sistema" removido). Lista só com apps instalados pelo usuário (o próprio app também não aparece).
- **Lista padrão Android:** ícone do app, nome, pacote, checkbox/check e cadeado para protegidos, item marcado destacado.
- **Protegidos extras** no botão "Protegidos (N)": diálogo com ícone e checkbox para Proteger/Desproteger; protegidos fixos ficam travados.
- **Bateria (Acessos):** item opcional não fica mais vermelho quando o Android responde `isIgnoringBatteryOptimizations = false`; explica o caso Samsung ("Sem restrição" do fabricante pode não estar na lista do Android) e tem botões **Pedir isenção ao Android** e **Abrir informações do app**.
- 8 testes unitários passando.

Quem está na v0.3+ atualiza pelo próprio app: **Verificar atualização** → cartão da v0.8 → **Baixar e instalar v0.8** → confirme no instalador.

## Teste manual da v0.8

1. Aba Apps: só apps instalados por você, com ícone; busque "WhatsApp"/"Teams".
2. Marque/desmarque; feche e reabra: seleção mantida.
3. "Protegidos (N)": proteja e desproteja um app; ele ganha cadeado e não pode ser marcado.
4. Marcar/Desmarcar todos agem só nos apps visíveis e ignoram protegidos.
5. Acessos > 6. Bateria: veja o texto explicativo; se o Android já isenta, mostra OK.
6. Diagnóstico > Abrir testes da Fase 0: Voltar do Android volta ao app.

## Versões anteriores

- v0.7 (Fase 2 - lista de apps): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.7
- v0.6 (Fase 1 - fundação): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.6
- v0.5 (Copiar log): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.5
- v0.4 (teste de atualização): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.4
- v0.3 (verificador de atualização): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.3
- v0.2-teste (associação Bluetooth): https://github.com/talles-git/xo-alexandre-releases/releases/tag/v0.2-teste
- Todas as releases: https://github.com/talles-git/xo-alexandre-releases/releases

## Aviso

As ferramentas de teste alteram canais de notificação de verdade. Use **Restaurar** / **Restaurar todos os backups** antes de desinstalar o app.