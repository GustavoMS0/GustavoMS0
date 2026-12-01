# Gustavo Martins da Silva

**Analista de Infraestrutura de TI Sênior | Cloud, Segurança, Observabilidade & Automação**

<p align="left">
  <a href="https://www.linkedin.com/in/gustavotecnologia"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://gustavoms0.github.io/GartinTecnologia/"><img src="https://img.shields.io/badge/Gartin_Tecnologia-1B365D?style=flat-square&logo=cloudflare&logoColor=white" alt="Gartin Tecnologia" /></a>
  <a href="mailto:gustavomartins0911@gmail.com"><img src="https://img.shields.io/badge/gustavomartins0911%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="E-mail" /></a>
  <img src="https://img.shields.io/badge/Osasco%2C_SP-Brasil-2EA44F?style=flat-square" alt="Osasco, SP" />
</p>

Mais de **8 anos de experiência** em arquitetura, segurança, continuidade de negócios (**BCDR 3-2-1-1-0**) e sustentação de ambientes corporativos críticos (*on-premises*, híbridos e *multicloud*). Atuação sólida no ecossistema **Microsoft** (Azure, Microsoft 365, Entra ID, Intune e Active Directory), segurança perimetral e **Zero Trust** (Fortinet FortiGate, Cloudflare), observabilidade (**Zabbix 8.0** e **Grafana**) e governança **ITSM** (GLPI / ITIL), combinada com engenharia de software e automação em **C# / .NET**, **Go**, **Python** e **PowerShell**.

- **Atuação atual:** Infraestrutura Sênior & Projetos Críticos no **Grupo Gequímica / Brasceras S.A.**
- **Foco de engenharia:** Backup imutável e recuperação de desastres, consolidação de diretórios e clusters, observabilidade automatizada e ferramentas open source para operações de TI.

---

### Plataformas de Engenharia ([Gartin Tecnologia](https://gustavoms0.github.io/GartinTecnologia/))

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://gustavoms0.github.io/GartinTecnologia/gartin-shelter/">Gartin Shelter &amp; Gartin Central</a></h4>
      <p><code>C# / .NET 10</code> · <code>PostgreSQL 18</code> · <code>Docker</code> · <code>Cloudflare Workers / D1</code></p>
      <p>Plataforma corporativa de backup fora do tenant e BCDR 3-2-1-1-0 em produção:</p>
      <ul>
        <li>Proteção de <b>Exchange Online, OneDrive, SharePoint/Teams, Entra ID</b> e <b>File Servers Windows</b> (VSS + histórico de permissões NTFS SDDL);</li>
        <li>Deduplicação em blocos, criptografia <b>AES-256-GCM</b>, 2FA TOTP, carência anti-ransomware de 7 dias e agentes assinados com <b>ECDSA P-256</b>;</li>
        <li>Gravação nativa em <b>fita magnética LTO-5+</b> (sem LTFS) com rotação GFS automatizada, espelho S3/Azure/SMB e exportação PST/ZIP.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Gartin RMM</h4>
      <p><code>Go</code> · <code>Protobuf</code> · <code>WebRTC</code> · <code>PostgreSQL RLS</code> · <code>React</code></p>
      <p>Plataforma multi-tenant de gerenciamento e suporte remoto para estações e servidores Windows e Linux:</p>
      <ul>
        <li>Isolamento estrito entre clientes no banco de dados via <b>Row-Level Security (RLS)</b> validado em testes de integração;</li>
        <li>Serviço nativo Windows (<code>LocalSystem</code> + worker em sessão interativa) e daemon <code>systemd</code>;</li>
        <li>Autenticação federada OIDC, fila de jobs, inventário, terminal remoto e sinalização WebRTC com modelo formal de ameaças.</li>
      </ul>
    </td>
  </tr>
</table>

---

### Projetos Open Source em Destaque

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/GustavoMS0/grafana-mongodb-community-plugin">grafana-mongodb-community-plugin</a></h4>
      <p><code>Go 1.24</code> · <code>TypeScript</code> · <code>React 18</code> · <code>Grafana 11/12</code></p>
      <p>Datasource open source v2.0 para conectar Grafana 11 e 12 ao <b>MongoDB 6, 7 e 8</b> sem licença Enterprise: pool persistente de conexões, suporte a Time Series e Atlas (<code>mongodb+srv://</code>), autenticação <b>mTLS (X.509)</b> e <b>SCRAM-SHA-256</b>, limites de tempo/memória contra OOM e inferência determinística de esquema.</p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/GustavoMS0/zabbix-autodiscovery">zabbix-autodiscovery</a></h4>
      <p><code>Python</code> · <code>SNMP v2c/v3</code> · <code>Zabbix API</code> · <code>Grafana</code></p>
      <p>Varredura concorrente de sub-redes <code>/24</code> em 1,18 s via API nativa do Windows (<code>iphlpapi.dll</code>), fingerprinting SNMP e cadastro declarativo no <b>Zabbix 6.0 a 8.0</b> (FortiGate, switches Aruba/Dell, UniFi, iDRAC e servidores), com auditoria contínua de SSL/TLS, RDAP e mapas topológicos dinâmicos.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/GustavoMS0/GLPI-AssetTerms">GLPI-AssetTerms</a> &amp; Ecossistema GLPI 10/11/12</h4>
      <p><code>PHP 8</code> · <code>JavaScript</code> · <code>ITIL</code> · <code>ISO 9001 / LGPD</code></p>
      <p>Autor do <b>GLPI-AssetTerms</b> (publicado no catálogo oficial do GLPI: termos de entrega/devolução em PDF com assinatura na tela, link ou QR code e hash SHA-256) e de suíte modular para GLPI: <a href="https://github.com/GustavoMS0/GLPI-SsoLogin">SsoLogin</a> (OIDC PKCE S256), <a href="https://github.com/GustavoMS0/GLPI-VaultSend">VaultSend</a> (AES-256-GCM), <a href="https://github.com/GustavoMS0/GLPI-CveScan">CveScan</a> (CVE/OSV), <a href="https://github.com/GustavoMS0/GLPI-ProblemFlow">ProblemFlow</a>, <a href="https://github.com/GustavoMS0/GLPI-OrderService">OrderService</a>, <a href="https://github.com/GustavoMS0/GLPI-Chatbot">Chatbot</a> e <a href="https://github.com/GustavoMS0/Cascater">Cascater</a>.</p>
    </td>
    <td width="50%" valign="top">
      <h4>Automação Windows, Dell iDRAC &amp; Microsoft 365</h4>
      <p><code>PowerShell</code> · <code>Bash</code> · <code>Microsoft Graph API</code> · <code>Intune</code></p>
      <ul>
        <li><a href="https://github.com/GustavoMS0/idrac-legacy-toolkit"><b>idrac-legacy-toolkit</b></a>: diagnóstico TLS/cifras/Redfish e abertura de Console Virtual KVM com <i>pinning</i> SHA-256 (TOFU) para Dell PowerEdge legados (iDRAC 6/7/8);</li>
        <li><a href="https://github.com/GustavoMS0/Install-Gm"><b>Install-Gm</b></a>: provisionamento de GLPI em Linux FHS + pacote <code>.intunewin</code> para deploy silencioso via Microsoft Intune;</li>
        <li><a href="https://github.com/GustavoMS0/utilitarios-microsoft"><b>utilitarios-microsoft</b></a>: onboarding padronizado, governança e auditoria no Microsoft 365 e Entra ID.</li>
      </ul>
    </td>
  </tr>
</table>

---

### Competências & Tecnologias

<table>
  <tr>
    <td width="26%" valign="top"><b>Cloud &amp; Modern Workplace</b></td>
    <td width="74%">
      <code>Microsoft Azure (IaaS/PaaS/Arc)</code> · <code>Microsoft 365 (Exchange/SharePoint/OneDrive/Purview)</code> · <code>Intune (MDM/MAM/BitLocker)</code> · <code>Google Workspace</code> · <code>OCI</code> · <code>GCP</code> · <code>Cloudflare Workers</code>
    </td>
  </tr>
  <tr>
    <td width="26%" valign="top"><b>Identidade &amp; SecOps (IAM)</b></td>
    <td width="74%">
      <code>Microsoft Entra ID (Conditional Access/MFA/SSO)</code> · <code>Active Directory (AD DS/GPO/DNS/DHCP/RBAC)</code> · <code>Auditoria NTFS (SDDL)</code> · <code>AES-256-GCM</code> · <code>ECDSA P-256</code> · <code>mTLS (X.509)</code> · <code>OIDC / OAuth 2.0 PKCE</code>
    </td>
  </tr>
  <tr>
    <td width="26%" valign="top"><b>BCDR, Backup &amp; Storage</b></td>
    <td width="74%">
      <code>Arquitetura 3-2-1-1-0</code> · <code>Fita LTO-5+ (Rotação GFS)</code> · <code>Windows VSS</code> · <code>Veeam Backup &amp; Replication</code> · <code>Acronis Cyber Protect</code> · <code>Arcserve</code> · <code>Oracle RMAN</code> · <code>SMB / S3 / Azure Blob</code>
    </td>
  </tr>
  <tr>
    <td width="26%" valign="top"><b>Redes &amp; Zero Trust</b></td>
    <td width="74%">
      <code>Fortinet FortiGate (VPN IPsec/SSL, SD-WAN, IPS, FSSO)</code> · <code>Cloudflare Zero Trust Tunnel</code> · <code>Nginx Reverse Proxy</code> · <code>Switches Aruba/HP (VLANs 802.1Q)</code> · <code>Ubiquiti UniFi</code>
    </td>
  </tr>
  <tr>
    <td width="26%" valign="top"><b>Observabilidade &amp; ITSM</b></td>
    <td width="74%">
      <code>Zabbix 6.0–8.0 (LLD REST API / SNMP)</code> · <code>Grafana 11/12</code> · <code>ChatOps (Webhooks Teams)</code> · <code>GLPI 10/11/12 (ITIL / SLA / RCA)</code> · <code>ISO 9001 &amp; LGPD</code>
    </td>
  </tr>
  <tr>
    <td width="26%" valign="top"><b>Sistemas, Virtualização &amp; Dados</b></td>
    <td width="74%">
      <code>Windows Server (2012 R2–2025, Failover Cluster)</code> · <code>Linux (Debian/Ubuntu)</code> · <code>VMware vSphere/ESXi</code> · <code>Hyper-V</code> · <code>Docker Compose</code> · <code>Dell iDRAC</code> · <code>Oracle 19c</code> · <code>PostgreSQL 18</code> · <code>SQL Server</code> · <code>MongoDB</code> · <code>TOTVS Protheus 12</code>
    </td>
  </tr>
  <tr>
    <td width="26%" valign="top"><b>Automação &amp; Desenvolvimento</b></td>
    <td width="74%">
      <code>PowerShell</code> · <code>Python</code> · <code>C# / .NET 10</code> · <code>Go (Golang)</code> · <code>Bash</code> · <code>PHP 8</code> · <code>JavaScript / TypeScript</code> · <code>Protobuf</code> · <code>Git / GitHub Actions</code>
    </td>
  </tr>
</table>

---

### Formação & Certificações

- **Tecnólogo em Redes de Computadores** — Universidade Nove de Julho (UNINOVE)
- **Microsoft Azure Fundamentals (AZ-900)**
- **Fortinet Certified Fundamentals in Cybersecurity (FCF)**
- **TOTVS Protheus / ADVPL — Administração Técnica e Suporte**
