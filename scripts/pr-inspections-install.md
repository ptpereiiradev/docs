# PR Inspections — instalação e dependências

## Dependências

Instala estas resources e garante que iniciam antes do PR Inspections:

```cfg
ensure ox_lib
ensure qb-core       # ou qbx_core / es_extended
ensure ox_inventory
ensure ox_target
ensure advanced_mech_inspection
```

Mantém a pasta com o nome `advanced_mech_inspection` e usa o mesmo nome no `ensure`. Os items deste recurso chamam os exports `advanced_mech_inspection.useDrainPan` e `advanced_mech_inspection.useBattery`; se mudares o nome da pasta sem atualizar esses exports, a tina e a bateria deixam de funcionar pelo inventário. O `fxmanifest.lua` identifica o recurso como `PR-Inspections`.

## Instalação

Copia a pasta do recurso para a pasta `resources` com o nome `advanced_mech_inspection`. Depois, copia os items abaixo para `ox_inventory/data/items.lua`. Os nomes devem ser mantidos exatamente como estão, porque são usados pelas receitas e validações do servidor.

```lua
['tyre_replacement'] = { label = 'Pneu', weight = 8000, stack = true, close = true },
['suspension_spring'] = { label = 'Mola de suspensão', weight = 4500, stack = true, close = true },
['shock_absorber'] = { label = 'Amortecedor', weight = 5000, stack = true, close = true },
['transmission_kit'] = { label = 'Kit de transmissão', weight = 7000, stack = true, close = true },
['brake_pad_set'] = { label = 'Jogo de pastilhas', weight = 2500, stack = true, close = true },
['engine_oil'] = { label = 'Óleo de motor (1 L)', weight = 1000, stack = true, close = true },
['oil_filter'] = { label = 'Filtro de óleo', weight = 800, stack = true, close = true },
['oil_drain_pan'] = { label = 'Tina de drenagem', weight = 2500, stack = false, close = true, consume = 0, client = { export = 'advanced_mech_inspection.useDrainPan' } },
['car_battery'] = { label = 'Bateria automóvel', weight = 10000, stack = false, close = true, consume = 0, client = { export = 'advanced_mech_inspection.useBattery' } },
['bulb_repair_kit'] = { label = 'Kit de lâmpadas/fusíveis', weight = 1200, stack = true, close = true },
['exhaust_repair_kit'] = { label = 'Kit de reparação de escape', weight = 3000, stack = true, close = true },
['hydraulic_jack'] = { label = 'Macaco hidráulico', weight = 12000, stack = false, close = true, consume = 0, client = { event = 'advanced_mech_inspection:useHydraulicJack' } },
['wheel_wrench'] = { label = 'Chave de rodas', weight = 2500, stack = false, close = true },
['mechanic_toolbox'] = { label = 'Caixa de ferramentas mecânicas', weight = 10000, stack = false, close = true },
['electrician_toolkit'] = { label = 'Ferramentas de eletricista', weight = 4500, stack = false, close = true },
['welding_kit'] = { label = 'Kit de soldadura', weight = 8000, stack = false, close = true },
```

`oil_drain_pan`, `car_battery` e `hydraulic_jack` são itens reutilizáveis. A metadata da bateria guarda a carga e a matrícula de origem.

## Configuração inicial

Em `config.lua`, confirma `Config.Framework` e `Config.Locale`. Os valores suportados para a framework são `auto`, `qbcore`, `qbox` e `esx`. Os idiomas disponíveis incluem `pt`, `pt_br`, `en`, `es`, `fr`, `de` e `it`.

Reinicia `ox_inventory` e a resource depois de alterar items ou configuração.

## Persistência

O estado dos veículos é guardado em `data/vehicles.json`. O servidor precisa de ter permissão para escrever nesse ficheiro. A recuperação de baterias interrompidas usa `data/battery_recoveries.json`.
