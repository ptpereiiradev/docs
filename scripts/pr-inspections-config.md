# PR Inspections — configuração e administração

## Menu administrativo

O comando `/mechadmin` abre o painel NUI para administradores. O acesso usa os grupos configurados em `Config.AdminMenu.frameworkGroups` para QBCore/Qbox, `Config.AdminMenu.esxGroups` para ESX, ou a permissão ACE `advanced_mech_inspection.admin`.

A configuração padrão aceita os grupos `admin` e `god` em QBCore/Qbox e `admin` e `superadmin` em ESX. O painel permite alterar o item de calibragem e as receitas de pneus, molas, amortecedores, transmissão, travões, óleo, luzes e escape. Cada receita pode alterar nome, duração, quantidade, item consumido e ferramenta reutilizável.

Os items usados nas receitas têm de existir no `ox_inventory`. As alterações são gravadas em `data/admin_settings.json` e aplicadas aos jogadores. **Restaurar valores padrão** repõe as receitas de `config.lua` sem alterar as localizações runtime.

## Parâmetros importantes

| Configuração | Padrão | Função |
| --- | ---: | --- |
| `Config.VehicleDistance` | `5.0` | Distância máxima para interagir com o veículo. |
| `Config.TargetDistance` | `1.6` | Distância dos targets. |
| `Config.InspectionLifetimeSeconds` | `300` | Validade de uma inspeção. |
| `Config.MaxVehicleSpeedForRepair` | `2.0` | Velocidade máxima para reparar. |
| `Config.OilCapacityMl` | `5000` | Capacidade simulada do óleo. |
| `Config.WheelLugCount` | `5` | Número de passos do minijogo das porcas. |
| `Config.Wear.Enabled` | `true` | Ativa o desgaste por distância. |

## Localizações

A estação de bateria começa em `101.9379, -1796.0481, 29.1352`. A bancada de pneus começa em `102.8063, -1794.5724, 29.2383`.

As localizações são definidas em `config.lua`. O menu administrativo atual não cria, move ou remove estações. Se adicionares uma nova estação, atribui-lhe um `id` único e reinicia a resource.

## Bones de veículos

Os alvos padrão usam `bonnet`, `exhaust`, `exhaust_2`, `exhaust_3`, `exhaust_4`, `wheel_lf`, `wheel_rf`, `wheel_lr`, `wheel_rr`, `headlight_l`, `headlight_r`, `taillight_l` e `taillight_r`.

Veículos addon podem usar bones diferentes. Ajusta as listas em `Config.VehicleTargets` quando uma interação não aparecer num modelo específico.

## ACE opcional

Para usar ACE no menu administrativo, adiciona uma regra equivalente no `server.cfg`:

```cfg
add_ace group.admin advanced_mech_inspection.admin allow
```

A permissão ACE não altera o acesso ao comando público `/mechdamage50`.
