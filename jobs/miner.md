# ⛏️ Minerador

Emprego utilizado para farmar e vender minérios. O sistema conta com durabilidade de picaretas e chance de drop de minérios raros.

### 📍 Localizações (Zones)

As zonas de mineração são áreas onde as rochas são geradas automaticamente.

**Pedreira (Principal):**
```lua
vec3(2932.50, 2829.98, 50.46)
```

**Mina Subterrânea:**
```lua
vec3(-1143.59, 4427.29, 15.0)
```

### ❓ Como funciona?

1.  O jogador deve possuir uma **Picareta** (pode ser Normal, Ferro, Ouro ou Diamante).
2.  Ao chegar na zona, basta pressionar **"E"** nas rochas para começar a minerar.
3.  Cada tipo de picareta tem uma velocidade e durabilidade diferente.

### 💎 Minérios e Chances

Abaixo a lista de minérios que podem ser obtidos e suas respectivas chances de drop configuradas na base:

| Minério | Chance | Quantidade (Min/Max) |
| :--- | :--- | :--- |
| **Carvão (Coal)** | 100% (Comum) | 1 a 3 |
| **Ferro (Iron)** | 50% | 1 a 2 |
| **Esmeralda** | 25% | 1 |
| **Ouro (Gold)** | 10% | 1 a 3 |
| **Diamante** | 5% (Raro) | 1 |

{% hint style="warning" %}
**OBSERVAÇÃO:**
As picaretas possuem durabilidade.
*   **Picareta Normal:** Demora 20s, perde 5 de durabilidade.
*   **Picareta Diamante:** Demora apenas 8s, perde 2 de durabilidade.
{% endhint %}
