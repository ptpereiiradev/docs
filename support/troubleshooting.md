# Problemas comuns

## A resource não inicia

Confirma se:

- A pasta está dentro de `resources`.
- O nome usado no `server.cfg` corresponde ao nome da pasta.
- As dependências iniciam antes da resource.
- Não existem erros de sintaxe na consola.
- A resource não está duplicada noutra pasta.

Usa na consola:

```text
refresh
ensure nome_da_resource
```

## Os targets não aparecem

Confirma se `ox_target` está iniciado e se estás dentro da distância configurada. Em veículos addon, os bones podem ter nomes diferentes dos veículos padrão. Nesse caso, ajusta `Config.VehicleTargets`.

## Os items não aparecem no inventário

Confirma se os nomes dos items foram copiados para o ficheiro de items do `ox_inventory`. Reinicia primeiro o `ox_inventory` e depois a resource que usa os items.

## A NUI não aparece

Confirma se os ficheiros estão presentes dentro da resource e se o `fxmanifest.lua` aponta para o `ui_page` correto. Limpa a cache do cliente apenas depois de confirmar que os ficheiros estão corretos.

## O erro continua

Não alteres vários ficheiros ao mesmo tempo. Reverte a última alteração, reinicia a resource e abre um ticket com a mensagem completa da consola.
