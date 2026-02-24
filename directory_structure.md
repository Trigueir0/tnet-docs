# 📂 Diretórios e Configurações

Os diretórios são os locais na base onde você encontra os arquivos essenciais para realizar alterações nos scripts.

{% hint style="info" %}
**Lembrando:** É necessário entender o funcionamento básico da base **tNet** para realizar alterações avançadas.
{% endhint %}

### 📁 Estrutura Principal

`[tnet]`
Pasta onde estão os scripts principais e exclusivos da base.

### ⚠️ IMPORTANTE:

**Localizações:** Geralmente encontradas em arquivos `shared/config.lua` ou `client/config.lua`.
**Configuração:** Ajustes de preços, itens e permissões ficam em `shared/config.lua` ou `server/config.lua`.

---

### 🛠️ SERVICE (Ponto/Bater Cartão)

**Descrição:** Sistema para entrar e sair de serviço (Polícia, Médico, Mecânica).
**Arquivo:** `resources/[tnet]/tnet_players/shared/config.lua`

*   **Client-side:** Você não precisa mexer aqui para configurar pontos.
*   **Shared-side:** Você altera as coordenadas (`vec3`), o raio do blip e os itens que o jogador ganha ao entrar em serviço.

---

### ⛏️ JOBS (Empregos Legais)

**Descrição:** Configuração de empregos como Minerador, Lixeiro, etc.
**Arquivo:** `resources/[tnet]/tnet_jobs/[jobs]/<nome_do_emprego>/shared/config.lua`

*   **Shared-side:** Configura rotas, pagamentos, itens necessários e veículos.
