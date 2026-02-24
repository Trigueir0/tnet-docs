# 👮 Polícia

Documentação referente às funcionalidades da polícia, incluindo sistema de bater ponto (Service Entry).

### 🛡️ Entrada de Serviço (Service Entry)

O sistema de ponto permite que o policial entre em serviço, receba seus equipamentos iniciais e tenha acesso às funções da corporação.

**Configuração:** `resources/[tnet]/tnet_players/shared/config.lua`

**CDS (Mission Row):**
```lua
vec3(441.05, -978.80, 30.68)
```

**Itens Recebidos:**
Ao bater o ponto, o policial recebe automaticamente:
*   `1x` Rádio (Comunicador)

### ❓ Como adicionar novo local?

Para adicionar um novo local de ponto (ex: para uma nova delegacia em Paleto), você deve adicionar um novo bloco na tabela `ServiceEntry` do config:

```lua
{
    position = vec3(X, Y, Z), -- Coloque a coordenada aqui
    groupName = 'police',     -- O grupo que terá acesso
    radius = 1.5,             -- Tamanho do blip
    giveItems = {             -- Itens que ganha ao entrar
        radio = 1
    }
},
```

{% hint style="danger" %}
**IMPORTANTE:**
Certifique-se de que o `groupName` corresponde exatamente ao nome do grupo no banco de dados (tabela `tnet_groups`).
{% endhint %}
