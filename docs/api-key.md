# Cómo conseguir una API key de Claude / How to get a Claude API key

*Última verificación / Last checked: 2026-12-28. La interfaz puede cambiar; si algo no coincide, ve a la documentación oficial / If the interface has changed, see the official docs: https://platform.claude.com/docs/en/get-api-key*

---

## Español

### ¿Por qué hace falta?
Este repo llama a la API de Claude. Una suscripción a Claude (por ejemplo Pro) **no incluye** una API key: son productos separados y la API se paga aparte, con créditos prepagados, a través de la Claude Console. Los planes Max, Ultra y Team incluyen créditos mensuales de API que se reclaman vinculando una organización de la Console (ver "Si tienes Max, Ultra o Team").

### Pasos
1. **Crea una cuenta en la Claude Console:** https://platform.claude.com. Te pedirá datos de tu organización y del uso que le darás (puede ser personal).
2. **Carga créditos:** en la página de facturación (https://platform.claude.com/spending/billing) pulsa **Buy credits**, escribe el monto y confirma. Con un monto pequeño alcanza para este repo.
3. **Crea una API key:** en https://platform.claude.com/settings/keys pulsa **Create key**, ponle un nombre y elige una fecha de expiración. La clave empieza con `sk-ant-` y **se muestra una sola vez**: cópiala en ese momento.
4. **Úsala solo en tu sesión de terminal:**
   ```bash
   export ANTHROPIC_API_KEY=sk-ant-...        # macOS / Linux
   ```
   ```powershell
   $env:ANTHROPIC_API_KEY = "sk-ant-..."      # Windows PowerShell
   ```
5. **Comprueba que está definida** (sin imprimirla):
   ```bash
   python -c "import os; print(bool(os.environ.get('ANTHROPIC_API_KEY')))"
   ```
6. **Corre el repo:** `python bin/tui_harness.py`

### Cuánto consume
Una corrida procesa 5 secuencias y hace unas 15 llamadas al modelo; el número exacto depende de cuántas herramientas use el Critic. Después de tu primera corrida mira el saldo en la página de facturación para ver el costo real.

### Seguridad
- **Nunca subas tu clave** al repositorio ni la pegues en un chat o un issue. El `.gitignore` de este repo excluye `.env`, y `.env.example` solo lleva marcadores.
- **Si usas Claude Code,** no definas la clave en tu configuración global (por ejemplo `~/.zshrc`): Claude Code da prioridad a una clave de API definida en el entorno sobre tu suscripción, y te cobraría tarifas de API. Defínela solo en la terminal donde corres este proyecto.
- **No actives la recarga automática** de créditos si quieres que tu gasto nunca pase de lo que cargaste.
- Si la clave se filtra, **revócala** en la Console y crea otra.

### Si tienes Max, Ultra o Team
Estos planes incluyen créditos mensuales de API. En claude.ai ve a **Settings > Billing**, sección **API credits**, pulsa **Link organization** y elige la organización de la Console que los recibirá. No hace falta método de pago para reclamarlos ni usarlos.

---

## English

### Why you need one
This repo calls the Claude API. A Claude subscription (for example Pro) **does not include** an API key: they are separate products, and API usage is paid separately with prepaid credits through the Claude Console. Max, Ultra and Team plans include monthly API credits, which you claim by linking a Console organization (see "If you have Max, Ultra or Team").

### Steps
1. **Create a Claude Console account:** https://platform.claude.com. It asks about your organization and how you will use the API (personal use is fine).
2. **Add credits:** on the billing page (https://platform.claude.com/spending/billing) click **Buy credits**, enter an amount and confirm. A small amount is enough for this repo.
3. **Create an API key:** at https://platform.claude.com/settings/keys click **Create key**, name it and choose an expiration date. The key starts with `sk-ant-` and is **shown only once**: copy it right then.
4. **Use it only in your terminal session:**
   ```bash
   export ANTHROPIC_API_KEY=sk-ant-...        # macOS / Linux
   ```
   ```powershell
   $env:ANTHROPIC_API_KEY = "sk-ant-..."      # Windows PowerShell
   ```
5. **Check that it is set** (without printing it):
   ```bash
   python -c "import os; print(bool(os.environ.get('ANTHROPIC_API_KEY')))"
   ```
6. **Run the repo:** `python bin/tui_harness.py`

### How much it uses
One run processes 5 sequences and makes about 15 model calls; the exact number depends on how many tools the Critic uses. After your first run, check the balance on the billing page to see the real cost.

### Security
- **Never commit your key** or paste it in a chat or an issue. This repo's `.gitignore` excludes `.env`, and `.env.example` only holds placeholders.
- **If you use Claude Code,** do not set the key in your global shell configuration (for example `~/.zshrc`): Claude Code prefers an API key set in the environment over your subscription, and would bill you at API rates. Set it only in the terminal where you run this project.
- **Leave auto-reload off** if you want your spending to stay within what you loaded.
- If a key leaks, **revoke it** in the Console and create a new one.

### If you have Max, Ultra or Team
These plans include monthly API credits. On claude.ai go to **Settings > Billing**, find the **API credits** section, click **Link organization** and choose the Console organization that will receive them. No payment method is needed to claim or use them.
