# Patches

Aplicados com `patch-package` no `postinstall` (a imagem Docker copia esta pasta antes do `npm ci`).

- `baileys+7.0.0-rc13.patch`: confirma (ack) os stanzas `<status>` que o WhatsApp passou a enviar.
  Sem isso a instância fica `open` mas para de receber mensagens (ou recebe horas depois) e a conexão
  cai com `stream errored out` a cada ~50 min. Equivalente ao patch do upstream 2.3.8
  (`baileys+7.0.0-rc.9.patch`), reescrito para o Baileys rc13 usado neste fork (pareamento com passkey).
  Ao trocar a versão do Baileys, refazer o patch (`npx patch-package baileys`).
