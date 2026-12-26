# PR Inspections — utilização no jogo

## Inspeção do óleo

Abre o capô e usa o `ox_target` na zona do motor. A NUI mostra a vareta, a matrícula, o volume estimado e a capacidade. A leitura é simulada a partir da condição guardada do veículo.

Para trocar o óleo, usa o item `oil_drain_pan` junto ao veículo. Confirma a colocação com **E**. Seleciona **Drenar Óleo** e, quando terminar, seleciona **Reparar Óleo**. A reparação exige cinco unidades de `engine_oil`, um `oil_filter` e uma `mechanic_toolbox`. A tina pode ser recolhida diretamente no prop.

## Bateria

Com o capô aberto, escolhe **Retirar bateria**. A bateria fica no inventário com a carga e a matrícula de origem. Usa o item junto à estação de bateria configurada e confirma com **E**.

Na estação, escolhe **Medir voltagem**. Se a carga estiver abaixo de 80%, usa **Carregar bateria**. Depois escolhe **Pegar bateria** e volta ao veículo correto. A opção **Reinstalar bateria** aparece na zona do capô quando a bateria está pronta, o veículo está sem bateria e a matrícula corresponde.

## Rodas e bancada

Leva um `hydraulic_jack`, levanta o veículo parado e vazio e inspeciona primeiro o pneu. Depois escolhe **Retirar pneu e jante**. O minijogo de porcas usa `ox_lib` e não precisa de uma resource extra.

Com a roda desmontada, podes inspecionar transmissão, mola, travão e amortecedor. Para medir ou calibrar o pneu, leva a roda à bancada configurada, escolhe **Colocar pneu na bancada**, mede a pressão e usa **Calibrar pneu e jante** se necessário. A calibragem usa `tyre_replacement` por defeito. Recolhe a roda na bancada e reinstala-a antes de baixar o veículo.

## Escape e iluminação

Aponta para a zona do escape e escolhe a inspeção. A reparação exige `exhaust_repair_kit` e `welding_kit`.

Para as luzes, entra no veículo e pressiona **H**. A inspeção fica válida durante 300 segundos por defeito. Depois aponta para o farol ou farolim danificado e usa a opção de reparação. A reparação exige `bulb_repair_kit` e `electrician_toolkit`.

## Comandos

| Comando | Função | Acesso |
| --- | --- | --- |
| `/mechadmin` | Abre o menu de items e receitas. | Administradores autorizados. |
| `/mechbatteryrecover` | Recupera uma bateria guardada após uma interrupção. | Dono da bateria recuperável. |
| `/mechdamage50` | Reduz as condições simuladas em 50 pontos para teste. | Público. |

O comando de teste altera pneus, molas, amortecedores, travões, transmissão, óleo, bateria, luzes e escape do veículo em que o jogador está. Usa-o apenas em desenvolvimento ou conforme as regras do teu servidor.
