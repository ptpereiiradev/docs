# PR Inspections

O **PR Inspections** é um sistema de inspeção e reparação de veículos para FiveM. O recurso simula o diagnóstico de óleo, bateria, escape, rodas, suspensão, transmissão, travões e iluminação, com interações através do `ox_target` e uma interface NUI para algumas leituras.

## Compatibilidade

O recurso suporta QBCore, Qbox e ESX Legacy. Também depende de `ox_lib`, `ox_inventory` e `ox_target`. A framework pode ser detetada automaticamente ou definida em `config.lua`.

## Sistemas incluídos

| Sistema | O que permite fazer |
| --- | --- |
| Óleo | Inspecionar o nível, drenar o óleo usado e fazer a troca com tina, óleo e filtro. |
| Bateria | Remover, medir, carregar e reinstalar a bateria correspondente ao veículo. |
| Escape | Inspecionar e reparar o escape. |
| Rodas | Levantar o veículo, desmontar uma roda, inspecionar componentes e usar a bancada. |
| Pneus | Medir a pressão simulada e calibrar/reparar o pneu. |
| Suspensão | Inspecionar e substituir molas e amortecedores. |
| Travões | Inspecionar e substituir pastilhas. |
| Transmissão | Inspecionar e reparar a transmissão. |
| Luzes | Inspecionar a iluminação dentro do veículo e reparar faróis ou farolins. |
| Administração | Editar items e receitas pelo comando `/mechadmin`. |

A condição das peças é simulada e guardada por matrícula. O desgaste por distância pode ser ativado ou desativado em `Config.Wear`.

## Próximos passos

- [Instalação e dependências](pr-inspections-install.md)
- [Utilização no jogo](pr-inspections-usage.md)
- [Configuração e administração](pr-inspections-config.md)
