# Checklist de entrega e atualização

## Antes de publicar

- [ ] A resource inicia num FXServer limpo.
- [ ] O `fxmanifest.lua` está correto.
- [ ] As dependências estão listadas.
- [ ] A instalação foi testada com a framework suportada.
- [ ] Os comandos e exports documentados foram testados.
- [ ] Os items necessários estão documentados.
- [ ] O ZIP não contém ficheiros temporários, credenciais ou backups.
- [ ] A versão do produto foi atualizada.
- [ ] O changelog foi escrito.
- [ ] O ficheiro entregue foi validado com `unzip -t`.

## Ao publicar uma atualização

1. Guarda uma cópia da versão anterior.
2. Descreve alterações incompatíveis.
3. Indica se o cliente precisa de atualizar items ou `config.lua`.
4. Atualiza a página Tebex e o GitBook.
5. Publica o aviso no Discord.
6. Testa novamente o pacote descarregado pela Tebex.
