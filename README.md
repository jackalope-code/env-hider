# ENV Hider

A VS Code extension that blocks `.env*` files from opening in the editor, preventing accidental exposure of secrets and environment variables.

## Features

- **Zero content flash** — files are intercepted before any content is rendered using a `CustomTextEditorProvider`
- **Blocked view** — a styled "File Blocked" panel replaces the editor with a clear explanation
- **Warning notification** — a popup fires each time a blocked file is accessed
- **Status bar toggle** — green lock icon in the bottom-left status bar shows the current state
- **Confirmation on disable** — a modal dialog prevents accidental disabling
- **Persistent state** — enabled/disabled preference survives VS Code restarts

## Blocked file patterns

`.env` · `.env.*` · `*.env` · `*.env.*`

Examples: `.env`, `.env.local`, `.env.production`, `secrets.env`, `.env.test.local`

## Usage

The extension is **enabled by default** when installed. The status bar shows:

- `🔒 ENV Hider: ON` (green) — files are blocked
- `🔓 ENV Hider: OFF` (red background) — files open normally

Click the status bar item or run **ENV Hider: Toggle On/Off** from the Command Palette (`Ctrl+Shift+P`) to toggle.

When disabling, a confirmation dialog appears — click **Disable** to confirm.

---

## Development

### Prerequisites

- [Node.js](https://nodejs.org/) v18+
- VS Code 1.74+

### Setup

```bash
git clone https://github.com/jackalope-code/ENV_HIDER.git
cd ENV_HIDER
npm install
```

### Run locally

1. Open the `ENV_HIDER` folder in VS Code
2. Press **F5** — this compiles the extension and opens an **Extension Development Host** window
3. In the new window, open any `.env*` file to test

### Compile manually

```bash
npm run compile
```

---

## Publishing

### 1. Install vsce

```bash
npm install -g @vscode/vsce
```

### 2. Create a Personal Access Token (PAT)

1. Go to [dev.azure.com](https://dev.azure.com) and sign in with your Microsoft account
2. Click your profile icon → **Personal access tokens**
3. Click **New Token**
   - Name: anything (e.g. `vsce-publish`)
   - Organization: **All accessible organizations**
   - Expiration: your choice
   - Scopes: **Marketplace → Manage**
4. Copy the token — you won't see it again

### 3. Create a publisher (first time only)

```bash
vsce create-publisher jackalope-code
```

Or create one at [marketplace.visualstudio.com/manage](https://marketplace.visualstudio.com/manage).

Make sure `"publisher": "jackalope-code"` in `package.json` matches your publisher ID exactly.

### 4. Log in

```bash
vsce login jackalope-code
# Paste your PAT when prompted
```

### 5. Package (optional — creates a .vsix for local install)

```bash
vsce package
# Produces: env-hider-0.1.0.vsix
```

Install locally with:

```bash
code --install-extension env-hider-0.1.0.vsix
```

### 6. Publish to the Marketplace

```bash
vsce publish
```

To bump the version and publish in one step:

```bash
vsce publish patch   # 0.1.0 → 0.1.1
vsce publish minor   # 0.1.0 → 0.2.0
vsce publish major   # 0.1.0 → 1.0.0
```

The extension will be live at `https://marketplace.visualstudio.com/items?itemName=jackalope-code.env-hider` within a few minutes.

### 7. Update an existing publish

Make your changes, bump the version in `package.json`, then:

```bash
npm run compile
vsce publish
```

---

## License

MIT
