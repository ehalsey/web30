### EUDI Architecture Reference Framework (ARF)

The **EUDI Architecture and Reference Framework (ARF)** is the core technical blueprint for the European Digital Identity (EUDI) Wallet ecosystem. It defines the overall architecture, components, interactions, protocols, security/privacy requirements, and high-level specifications to ensure interoperability across the EU. It's developed collaboratively by the European Commission, Member States (via the eIDAS Expert Group and European Digital Identity Cooperation Group), and stakeholders, with ongoing iterations based on implementing acts and feedback.

As of late 2025, the ARF is actively evolving (recent versions reference 2025 Commission Implementing Regulations like CIR 2025/1569, 2025/1945, etc.).

#### Best Places to Learn More (Primary/Official Sources)
- **Official GitHub Repository** (most up-to-date and authoritative):  
  https://github.com/eu-digital-identity-wallet/eudi-doc-architecture-and-reference-framework  
  This is where the full ARF document lives, including the main narrative, annexes with requirements, change logs, discussion topics, and releases. Check the "latest" rendered version or specific releases (e.g., recent ones from 2025).

- **Rendered Latest Version** (human-readable HTML):  
  https://eu-digital-identity-wallet.github.io/eudi-doc-architecture-and-reference-framework/latest/architecture-and-reference-framework-main/  
  Start here for the complete document. It includes chapters on ecosystem overview, use cases, design principles, components (e.g., PID Providers, Wallets, Relying Parties), protocols (e.g., OpenID4VP, SD-JWT), and detailed requirements.

- **European Commission Digital Strategy Page**:  
  https://digital-strategy.ec.europa.eu/en/library/european-digital-identity-wallet-architecture-and-reference-framework  
  Official overview and downloadable PDFs of key versions.

- **EUDI Wallet Dev Hub** (alternative rendering):  
  https://eudi.dev/ (browse versions like 2.5.0 or latest).

For developers/implementers: The repo includes links to related technical specifications (e.g., protocols for issuance/presentation, interfaces). Follow the "Discussion Topics" section in the repo for open items being resolved through 2025–2026.

### Personal Data Pods / Solid Protocol (Tim Berners-Lee’s Project)

**Solid** (Social Linked Data) is an open protocol/specification for decentralized personal data storage and interoperability. Users store data in "Pods" (Personal Online Data Stores) that they fully control, deciding which apps/people can access what data, with fine-grained permissions. It's built on existing web standards (RDF, LDP, WebACL, etc.) and aims to separate data from applications.

Solid is community-driven under the W3C Solid Community Group, with commercial support from Inrupt (co-founded by Tim Berners-Lee).

#### Best Places to Learn More (Primary/Official Sources)
- **Main Project Website**:  
  https://solidproject.org/  
  Great starting point: Explains the vision, how Pods work, getting started, and links to developers/resources.

- **Official Solid Protocol Specification** (W3C Editor's Draft):  
  https://solidproject.org/TR/protocol  
  The normative spec covering HTTP interactions, authentication (WebID), authorization, data formats, notifications, etc. Includes primers and best practices.

- **Solid Notifications Protocol** (key extension):  
  https://solid.github.io/notifications/protocol  

- **Inrupt (Commercial/Enterprise Arm)**:  
  https://www.inrupt.com/solid  
  Tim Berners-Lee's page/explanation, plus enterprise tools like Enterprise Solid Server (used in real deployments, e.g., Flanders/Belgium government Pods).

- **W3C Solid Community Group Reports**:  
  https://solid.github.io/specification/  
  Full list of technical reports, including the protocol, use cases, and registries.

- **Developer Resources**:  
  - https://solidproject.org/developers (tutorials, tools, apps).  
  - GitHub: https://github.com/solid (various repos for specs, servers, clients).

Solid is seeing real-world adoption in government/healthcare (e.g., Belgium's Flemish region has the largest live deployment). If you're technical, try creating a Pod via a provider like https://solidcommunity.net or Inrupt's hosted options.

Both topics are highly standards-focused and open-source—dive into the GitHub repos for the deepest, most current details! If you have a specific aspect (e.g., implementation guides, comparisons), let me know.