# ArgonHub

Biblioteca de UI em Luau usada pelo Argon Hub (Roblox). Janela com abas,
seções, dashboard e configurações nativos (tema, configs salvas, tecla de
abrir/fechar). Fork customizado a partir da Rockstarity, com:

- Tema `Argon` (preto com detalhes branco) como padrão.
- `Keybind = "Tecla"` em qualquer `CreateToggle`: desenha um botão de rebind
  ao lado do switch e a tecla liga/desliga o controle direto.

## Uso

```lua
local Library = loadstring(readfile("ArgonUI.lua"))() -- ou game:HttpGet de onde estiver hospedada

local Window = Library:CreateWindow({
    Id = "MeuHub",
    ConfigFolder = "MeuHub",
})

local Tab = Window:CreateTab({ Name = "Principal" })
local Section = Tab:CreateSection({ Name = "Exemplo" })

Section:CreateToggle({
    Name = "Minha Função",
    Flag = "MinhaFuncao",
    Keybind = "RightShift",
    Callback = function(v) print("ligado:", v) end,
})
```
