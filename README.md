# Mabrik'Immo AI

[Français](#français) · [English](#english)

---

## Français

Ce dépôt connecte votre assistant IA à **Mabrik'Immo**, le logiciel des promoteurs et marchands de biens : opérations immobilières, simulations financières, profils, contacts, offres, notaires, planning et médiathèque.

Il contient :

- un **plugin Claude Code** et un **plugin Codex** nommés `mabrikimmo` ;
- le **serveur MCP distant** de Mabrik'Immo : `https://app.mabrik.immo/mcp` ;
- deux **skills** :
  - `mabrikimmo-mcp` : les règles pour utiliser le serveur sans erreur (lire avant d'écrire, mises à jour complètes avec `updated_at`, confirmation avant suppression, quotas, envoi de fichiers) ;
  - `mabrikimmo-simulation` : la méthode pour construire la simulation financière d'une opération.

Le plugin ne contient aucun code exécutable : uniquement l'adresse du serveur et des instructions.

### Avant de commencer

- Un compte Mabrik'Immo actif.
- **Marque blanche** : si vous vous connectez à Mabrik'Immo par l'adresse de votre réseau, utilisez l'adresse MCP affichée sur la page **« API & MCP »** de votre compte (`/account/api-keys` sur votre adresse habituelle) à la place de `https://app.mabrik.immo/mcp`.
- La connexion se fait par **OAuth** : votre client n'a besoin que de l'adresse. Une page Mabrik'Immo s'ouvre dans le navigateur ; connectez-vous et choisissez les niveaux d'accès que vous donnez à l'assistant.
- Pour un client sans OAuth, créez une **clé API** sur la page « API & MCP » et envoyez l'en-tête `Authorization: Bearer <clé>`.
- **Après la connexion, commencez une nouvelle conversation** pour que l'assistant voie les outils.

### Claude Code

Dans une session Claude Code :

```text
/plugin marketplace add Mabrik-Immo/mabrikimmo-plugins
/plugin install mabrikimmo@mabrikimmo-plugins
```

Ou dans un terminal :

```bash
claude plugin marketplace add Mabrik-Immo/mabrikimmo-plugins
claude plugin install mabrikimmo@mabrikimmo-plugins
```

Puis :

1. Lancez `/reload-plugins` (ou redémarrez Claude Code).
2. Lancez `/mcp`, choisissez `plugin:mabrikimmo:mabrikimmo` et authentifiez-vous dans le navigateur.
3. Commencez une nouvelle conversation.

**Marque blanche ou clé API** : ajoutez votre propre serveur, puis désactivez `plugin:mabrikimmo:mabrikimmo` dans `/mcp`. Les skills restent actives.

```bash
# OAuth, adresse de votre marque
claude mcp add --transport http mabrikimmo https://<votre-adresse>/mcp

# Clé API
claude mcp add --transport http mabrikimmo https://app.mabrik.immo/mcp \
  --header "Authorization: Bearer <votre-clé>"
```

### Codex (CLI, application ChatGPT)

```bash
codex plugin marketplace add Mabrik-Immo/mabrikimmo-plugins
codex plugin add mabrikimmo@mabrikimmo-plugins
```

Vous pouvez aussi ouvrir `/plugins` dans Codex CLI, ou l'onglet **Plugins** de l'application ChatGPT, et installer « Mabrik'Immo » depuis la source `mabrikimmo-plugins`. Connectez le serveur quand Codex le demande (sinon, lancez `codex mcp login mabrikimmo`), puis commencez une nouvelle conversation.

**Sans plugin** (ou marque blanche, ou clé API) :

```bash
codex mcp add mabrikimmo --url https://app.mabrik.immo/mcp   # ou l'adresse de votre marque
codex mcp login mabrikimmo
```

Avec une clé API, dans `~/.codex/config.toml` :

```toml
[mcp_servers.mabrikimmo]
url = "https://app.mabrik.immo/mcp"
bearer_token_env_var = "MABRIKIMMO_API_KEY"
```

Pour les skills sans plugin, copiez les dossiers de `plugins/mabrikimmo/skills/` dans `~/.agents/skills/`.

### Claude (web et bureau)

Ouvrez les paramètres des **connecteurs**, ajoutez un **connecteur personnalisé** avec l'adresse `https://app.mabrik.immo/mcp` (ou celle de votre marque), puis connectez-vous dans la fenêtre Mabrik'Immo.

### ChatGPT

Pour les offres Business, Enterprise et Edu, sur le web (les règles de votre espace de travail s'appliquent) :

1. Ouvrez [chatgpt.com/plugins](https://chatgpt.com/plugins), sélectionnez **+**, puis **Add custom MCP server**.
2. Saisissez un nom (« Mabrik'Immo ») et, sous **Connection**, l'adresse `https://app.mabrik.immo/mcp` (ou celle de votre marque).
3. Choisissez l'authentification **OAuth**, lisez l'avertissement, puis sélectionnez **I understand and want to continue**.
4. Sélectionnez **Create as a plugin**.
5. Installez le plugin, connectez-vous à Mabrik'Immo, puis commencez une nouvelle conversation et tapez `@` pour choisir Mabrik'Immo.

Référence : [Connect and test your plugin](https://developers.openai.com/plugins/deploy/connect-chatgpt).

### Autres clients MCP

- Transport : Streamable HTTP.
- Adresse : `https://app.mabrik.immo/mcp` (ou celle de votre marque).
- Authentification : OAuth 2.1 avec découverte automatique (enregistrement dynamique du client, PKCE), ou l'en-tête `Authorization: Bearer <clé API>`.

### Limites

Mabrik'Immo limite le nombre d'appels par compte et par jour, et par clé et par minute. Les niveaux d'accès que vous donnez limitent les outils visibles.

### Confidentialité

- Le plugin ne collecte aucune donnée et ne contient aucun code.
- L'assistant lit et modifie les données de votre compte Mabrik'Immo avec les niveaux d'accès que vous avez donnés. Ces données passent par le fournisseur de l'assistant (Anthropic, OpenAI…), selon ses conditions.
- L'outil `report-feedback` envoie à l'équipe MaBrik'Immo un court texte sur un comportement inattendu d'un outil, sans donnée personnelle.
- Révoquez un accès à tout moment depuis la page « API & MCP » de votre compte.

### Gérer l'accès

Page « API & MCP » : <https://app.mabrik.immo/account/api-keys>

---

## English

This repository connects your AI assistant to **Mabrik'Immo**, the software for French real-estate developers: property operations, financial simulations, profiles, contacts, offers, notaries, planning and media library.

It contains:

- a **Claude Code plugin** and a **Codex plugin** named `mabrikimmo`;
- the Mabrik'Immo **remote MCP server**: `https://app.mabrik.immo/mcp`;
- two **skills**:
  - `mabrikimmo-mcp`: rules to use the server correctly (read before write, full-form updates with `updated_at`, confirmation before deletes, quotas, file uploads);
  - `mabrikimmo-simulation`: the workflow to build the financial simulation of an operation.

The plugin contains no executable code: only the server address and instructions.

### Before you start

- An active Mabrik'Immo account.
- **White label**: if you sign in to Mabrik'Immo through your network's own address, use the MCP address shown on the **"API & MCP"** page of your account (`/account/api-keys` on your usual address) instead of `https://app.mabrik.immo/mcp`.
- Sign-in uses **OAuth**: your client needs only the address. A Mabrik'Immo page opens in your browser; sign in and choose the access levels you give to the assistant.
- For a client without OAuth, create an **API key** on the "API & MCP" page and send the header `Authorization: Bearer <key>`.
- **After you connect, start a new conversation** so that the assistant sees the tools.

### Claude Code

In a Claude Code session:

```text
/plugin marketplace add Mabrik-Immo/mabrikimmo-plugins
/plugin install mabrikimmo@mabrikimmo-plugins
```

Or in a terminal:

```bash
claude plugin marketplace add Mabrik-Immo/mabrikimmo-plugins
claude plugin install mabrikimmo@mabrikimmo-plugins
```

Then:

1. Run `/reload-plugins` (or restart Claude Code).
2. Run `/mcp`, select `plugin:mabrikimmo:mabrikimmo` and authenticate in the browser.
3. Start a new conversation.

**White label or API key**: add your own server, then disable `plugin:mabrikimmo:mabrikimmo` in `/mcp`. The skills stay active.

```bash
# OAuth, your brand's address
claude mcp add --transport http mabrikimmo https://<your-address>/mcp

# API key
claude mcp add --transport http mabrikimmo https://app.mabrik.immo/mcp \
  --header "Authorization: Bearer <your-key>"
```

### Codex (CLI, ChatGPT app)

```bash
codex plugin marketplace add Mabrik-Immo/mabrikimmo-plugins
codex plugin add mabrikimmo@mabrikimmo-plugins
```

You can also open `/plugins` in Codex CLI, or the **Plugins** tab of the ChatGPT app, and install "Mabrik'Immo" from the `mabrikimmo-plugins` source. Connect the server when Codex asks (if it does not, run `codex mcp login mabrikimmo`), then start a new conversation.

**Without the plugin** (or white label, or API key):

```bash
codex mcp add mabrikimmo --url https://app.mabrik.immo/mcp   # or your brand's address
codex mcp login mabrikimmo
```

With an API key, in `~/.codex/config.toml`:

```toml
[mcp_servers.mabrikimmo]
url = "https://app.mabrik.immo/mcp"
bearer_token_env_var = "MABRIKIMMO_API_KEY"
```

For the skills without the plugin, copy the folders of `plugins/mabrikimmo/skills/` into `~/.agents/skills/`.

### Claude (web and desktop)

Open the **Connectors** settings, add a **custom connector** with the address `https://app.mabrik.immo/mcp` (or your brand's address), then sign in in the Mabrik'Immo window.

### ChatGPT

On Business, Enterprise and Edu plans, on the web (your workspace policies apply):

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins), select **+**, then **Add custom MCP server**.
2. Enter a name ("Mabrik'Immo") and, under **Connection**, the address `https://app.mabrik.immo/mcp` (or your brand's address).
3. Choose **OAuth** authentication, read the warning, then select **I understand and want to continue**.
4. Select **Create as a plugin**.
5. Install the plugin, sign in to Mabrik'Immo, then start a new conversation and type `@` to select Mabrik'Immo.

Reference: [Connect and test your plugin](https://developers.openai.com/plugins/deploy/connect-chatgpt).

### Other MCP clients

- Transport: Streamable HTTP.
- Address: `https://app.mabrik.immo/mcp` (or your brand's address).
- Authentication: OAuth 2.1 with discovery (dynamic client registration, PKCE), or the header `Authorization: Bearer <API key>`.

### Limits

Mabrik'Immo limits calls per account per day, and per key per minute. The access levels you grant limit the tools you see.

### Privacy

- The plugin collects no data and contains no code.
- The assistant reads and changes the data of your Mabrik'Immo account with the access levels you granted. That data goes through the assistant's provider (Anthropic, OpenAI…), under its terms.
- The `report-feedback` tool sends the MaBrik'Immo team a short text about an unexpected tool behaviour, without personal data.
- Revoke access at any time on the "API & MCP" page of your account.

### Manage access

"API & MCP" page: <https://app.mabrik.immo/account/api-keys>

---

## Repository layout

```text
.claude-plugin/marketplace.json     Claude Code marketplace
.agents/plugins/marketplace.json    Codex marketplace
plugins/mabrikimmo/
  .claude-plugin/plugin.json        Claude Code manifest
  .mcp.json                         Claude Code MCP server
  plugin.json                       Agent Plugins manifest (Codex)
  mcp.json                          Agent Plugins MCP server (Codex)
  skills/                           Shared skills
```

When you change a skill or a manifest, raise `version` in both `plugin.json` files so that installed copies update.

## License

[MIT](LICENSE) © MaBrik'Immo
