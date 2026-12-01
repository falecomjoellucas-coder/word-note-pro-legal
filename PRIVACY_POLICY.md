# Privacy Policy — Word Note Pro (UXP Plugin for Adobe Premiere)

**Effective Date / Data de Vigência:** December 1, 2026 (1º de dezembro de 2026)  
**Plugin Name:** Word Note Pro — UXP Plugin for Adobe Premiere (v26.0+, Windows & macOS)  
**Adobe Plugin ID:** `5829b138`  
**Developer / Controller:** Joel Lucas Moura (`falecomjoellucas@gmail.com`)  

---

## English Version

### 1. Overview — 100% Local & Offline Architecture
**Word Note Pro** is a commercial, proprietary **UXP Plugin for Adobe Premiere** designed to operate **100% locally and offline** on your workstation.

- **Zero Personal Data Collection:** The Plugin does **not** collect, transmit, rent, sell, or share any personal data, personally identifiable information (PII), script/subtitle contents, project metadata, usage analytics, crash telemetry, or tracking identifiers.
- **Zero Outbound Network Calls:** The production build declares empty network permissions (`network.domains: []` and `webview.domains: []`). The Plugin never connects to external servers or APIs.

### 2. Local Data & Manifest Permissions Explained
Every permission declared in `manifest.json` exists strictly for local editing inside Adobe Premiere:
- **`localFileSystem: "request"`:** Allows you to open and save local files (`.txt`, `.md`, `.srt`, `.vtt`, `.csv`, `.json`, `.log`, `.docx`, `.pdf`) exclusively through OS file dialogs you initiate, plus stores non-sensitive UI preferences (font size, word wrap, line numbers, screenplay formatting mode, interface language, and the local UXP persistent token to reopen your last file) inside Adobe UXP's local `plugin-data:/prefs.json` folder on your own device.
- **`webview` (`allowLocalRendering: "yes"`, `domains: []`, `enableMessageBridge: "localOnly"`):** Renders the local CodeMirror 6 editor UI from `plugin:/webview-ui/` without any remote URLs or external scripts.
- **`clipboard: "readAndWrite"`:** Used solely when you click **Copy** or paste text in the editor.
- **`launchProcess` (`schemes: ["https"]`, `extensions: [".pdf"]`):** Used exclusively to open local `.pdf` scripts in your operating system's default PDF viewer upon your request.

### 3. Payments, Perpetual License & Independent Roles
Word Note Pro is sold as a **one-time purchase (perpetual license)** via the **Adobe Creative Cloud Marketplace**. Data processing related to commerce and installation is strictly separated across **three independent layers**:

1. **Adobe Creative Cloud Marketplace (Adobe Inc.):** Manages your Adobe ID account, plugin distribution, installation, updates, and native license entitlement verification through the *Adobe Creative Cloud Desktop* app. Governed by the [Adobe Privacy Policy](https://www.adobe.com/privacy/policy.html).
2. **Merchant of Record & Payment Processing (FastSpring / Authorized Partners):** Processes checkout, credit card/payment details, invoicing, global tax/VAT compliance, and refund requests. Governed by the [FastSpring Privacy Policy](https://fastspring.com/privacy/).
3. **Developer (Joel Lucas Moura):** Never receives, accesses, or stores your credit card or payment credentials. The Developer only receives non-sensitive aggregated marketplace payout reports and any email correspondence you voluntarily send to support (`falecomjoellucas@gmail.com`).

### 4. Support Communications & Legal Compliance (LGPD / Marco Civil / GDPR)
If you contact support by email, your email address and message are used exclusively to respond to your request and provide technical assistance, and are never sold or shared with third parties.

This Privacy Policy complies with the **Brazilian General Data Protection Law (LGPD — Law No. 13.709/2018)**, the **Brazilian Civil Rights Framework for the Internet (Marco Civil — Law No. 12.965/2014)**, and the **EU General Data Protection Regulation (GDPR — Regulation (EU) 2016/679)**. Because the Plugin stores no personal data on external servers, you remain in full control of your local files and may delete local preferences at any time by uninstalling the Plugin or clearing `plugin-data:/prefs.json`. To request deletion of any prior support email, contact `falecomjoellucas@gmail.com`.

---

## Versão em Português (PT-BR)

### 1. Visão Geral — Arquitetura 100% Local e Offline
O **Word Note Pro** é um **UXP Plugin for Adobe Premiere** comercial e proprietário, projetado para operar **100% localmente e offline** no seu computador.

- **Zero Coleta de Dados Pessoais:** O Plugin **não** coleta, transmite, aluga, vende ou compartilha dados pessoais, conteúdo dos seus roteiros ou legendas, metadados de projeto, telemetria, analytics ou identificadores de rastreamento.
- **Zero Chamadas de Rede:** O pacote de produção declara listas de rede vazias (`network.domains: []` e `webview.domains: []`). O Plugin nunca se conecta a servidores externos.

### 2. Dados Locais e Justificativa das Permissões (`manifest.json`)
- **`localFileSystem: "request"`:** Permite abrir e salvar arquivos locais (`.txt`, `.md`, `.srt`, `.vtt`, `.csv`, `.json`, `.log`, `.docx`, `.pdf`) exclusivamente por diálogos iniciados por você, além de salvar preferências visuais (tamanho de fonte, quebra de linha, numeração, estilo de roteiro, idioma e token local do último arquivo) na pasta local do UXP (`plugin-data:/prefs.json`).
- **`webview` (`allowLocalRendering: "yes"`, `domains: []`, `enableMessageBridge: "localOnly"`):** Renderiza a interface local do editor CodeMirror 6 a partir de `plugin:/webview-ui/`, sem domínios remotos.
- **`clipboard: "readAndWrite"`:** Usado apenas ao copiar ou colar texto no editor.
- **`launchProcess` (`schemes: ["https"]`, `extensions: [".pdf"]`):** Usado exclusivamente para abrir roteiros `.pdf` locais no visualizador padrão do seu sistema operacional.

### 3. Pagamentos, Licença Perpétua e Separação em 3 Camadas Independentes
O Word Note Pro é comercializado como **compra única (licença perpétua)** pelo **Adobe Creative Cloud Marketplace**. O tratamento de dados comerciais ocorre em **3 camadas independentes**:

1. **Adobe Creative Cloud Marketplace (Adobe Inc.):** Gerencia sua conta Adobe ID, instalação, atualizações e validação nativa da licença pelo aplicativo *Adobe Creative Cloud Desktop*. Regido pela [Política de Privacidade da Adobe](https://www.adobe.com/br/privacy/policy.html).
2. **Merchant of Record e Pagamentos (FastSpring / Parceiros Autorizados):** Processa checkout, cartão de crédito, faturamento, impostos globais/VAT e reembolsos. Regido pela [Política de Privacidade da FastSpring](https://fastspring.com/privacy/).
3. **Desenvolvedor (Joel Lucas Moura):** Nunca recebe, acessa nem armazena dados de cartão ou pagamento; acessa apenas relatórios não sensíveis de repasse do Marketplace e e-mails enviados voluntariamente para o suporte (`falecomjoellucas@gmail.com`).

### 4. Suporte e Conformidade Legal (LGPD, Marco Civil e GDPR)
E-mails enviados ao suporte são usados exclusivamente para atendimento técnico e nunca são compartilhados com terceiros. Esta política está em conformidade com a **LGPD (Lei nº 13.709/2018)**, o **Marco Civil da Internet (Lei nº 12.965/2014)** e o **GDPR (UE 2016/679)**. Você pode solicitar a exclusão de eventuais e-mails de suporte a qualquer momento escrevendo para `falecomjoellucas@gmail.com`.
