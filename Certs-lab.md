<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SYS-265 Tech Journal - Certificates, Certificate Authorities &amp; Windows Admin Center</h1>
<h2>Lab Overview</h2>
<p>This lab focused on building a Public Key Infrastructure (PKI) within an Active Directory environment by creating a two-tier Certificate Authority hierarchy, configuring custom certificate templates with auto-enrollment via Group Policy, and deploying Windows Admin Center as a browser-based server management tool. The objectives included installing and configuring a Root CA and Subordinate CA, creating a custom certificate template with Smart Card Logon, deploying user certificates automatically via GPO, and managing domain hosts through Windows Admin Center.</p>
<h2>Lab Environment</h2>
<h3>Systems Used</h3>
<ul>
<li><strong>ad01-thomas</strong>: Windows Server 2022 Core (Domain Controller + Root CA)</li>
<li><strong>mgmt01-thomas</strong>: Windows Server 2022 with GUI (Management Server + Sub-CA)</li>
<li><strong>wks01</strong>: Windows 11 workstation (domain member, GPO target)</li>
</ul>
<h3>Prerequisites</h3>
<ul>
<li>Functional Active Directory domain (thomas.local)</li>
<li>DNS resolution working properly</li>
<li>All systems domain-joined</li>
<li>Administrative access to domain (-adm account in Enterprise Admins)</li>
<li>Remote Server Administration Tools (RSAT) installed on mgmt01</li>
</ul>
<h2>Understanding PKI and Certificate Authorities</h2>
<h3>What is a Certificate Authority?</h3>
<p>A <strong>Certificate Authority (CA)</strong> is a trusted entity that issues digital certificates, verifying the identity of organizations, servers, and users. CAs form the backbone of the <strong>Web of Trust</strong> used in HTTPS, email encryption, VPNs, smart card authentication, and more.</p>
<p><strong>Two-Tier CA Hierarchy:</strong></p>
<p>In production environments, a two-tier model is standard:</p>
<ol>
<li><strong>Root CA</strong>: Top of the trust chain, self-signed, typically kept offline for security</li>
<li><strong>Subordinate CA (Sub-CA)</strong>: Issues certificates to end entities (users, computers, services), signed by the Root CA</li>
</ol>
<p><strong>Why Two Tiers?</strong></p>
<ul>
<li>Root CA compromise = entire PKI is compromised</li>
<li>Keeping Root CA offline limits attack surface</li>
<li>Sub-CA handles day-to-day certificate issuance</li>
<li>Sub-CA can be revoked/replaced without rebuilding entire PKI</li>
</ul>
<p><strong>Certificate Trust Chain:</strong></p>
<pre><code>Root CA (self-signed)
  └── Sub-CA (signed by Root CA)
       └── End-entity cert (signed by Sub-CA)
            Example: User certificate, SSL cert, Smart Card cert
</code></pre>
<p><strong>Key Terminology:</strong></p>

Term | Definition
-- | --
CA (Certificate Authority) | Trusted entity that issues and signs digital certificates
CSR (Certificate Signing Request) | Request sent to a CA asking it to sign a certificate
PKI (Public Key Infrastructure) | Framework of policies, hardware, software for managing digital certificates
DER | Binary encoding format for certificates
Self-Signed | Certificate where Issued To = Issued By (Root CAs)
Enterprise CA | CA integrated with Active Directory for auto-enrollment
Standalone CA | CA not integrated with AD (manual enrollment only)


<h2>PowerShell Commands Reference</h2>
<h3>Certificate Authority Management</h3>
<pre><code class="language-powershell"># Check if CertSvc is running on ad01
Get-Service -Name CertSvc -ComputerName ad01

# List all issued certificates from Sub-CA
Get-ChildItem Cert:\LocalMachine\CA

# View certificate details
Get-ChildItem Cert:\CurrentUser\My | Format-List *

# Export certificate to file
$cert = Get-ChildItem Cert:\CurrentUser\My | Where-Object {$_.Issuer -like "*SUB-CA*"}
Export-Certificate -Cert $cert -FilePath C:\Temp\user-cert.cer
</code></pre>
<h3>Group Policy Management</h3>
<pre><code class="language-powershell"># Force GPO update
gpupdate /force

# View applied GPOs (detailed)
gpresult /r

# Generate HTML GPO report
gpresult /h C:\Temp\gpresult.html

# Get specific GPO details
Get-GPO -Name "Champ Lab Users" | Format-List *

# Check GPO links
Get-GPInheritance -Target "DC=thomas,DC=local" | Select-Object -ExpandProperty GpoLinks
</code></pre>
<h3>WAC Service Management</h3>
<pre><code class="language-powershell"># Check WAC service
Get-Service *admin*

# Find WAC port
netstat -an | findstr LISTENING | findstr 443

# Restart WAC if needed
Restart-Service WindowsAdminCenter
</code></pre>
<h2>Network Topology</h2>
<pre><code>                    ┌─────────────────────────────┐
                    │    Active Directory Domain   │
                    │        thomas.local          │
                    └──────────────┬──────────────┘
                                   │
                    ┌──────────────┴──────────────┐
                    │   ad01-thomas (10.0.5.5)     │
                    │   Windows Server 2022 Core   │
                    │   Roles:                     │
                    │   - Domain Controller         │
                    │   - ROOT CA (thomas-ROOT-CA)  │
                    │   - DNS Server                │
                    └──────────────┬──────────────┘
                                   │
                 ┌─────────────────┼─────────────────┐
                 │                                   │
   ┌─────────────┴─────────────┐     ┌──────────────┴──────────────┐
   │ mgmt01-thomas (10.0.5.10) │     │     wks01 (10.0.5.100)      │
   │ Windows Server 2022 GUI   │     │     Windows 11               │
   │ Roles:                    │     │     Roles:                   │
   │ - SUB-CA (thomas-SUB-CA)  │     │     - Domain Workstation     │
   │ - CA Web Enrollment       │     │     - GPO Target             │
   │ - IIS                     │     │     - Auto-Enrolled Certs    │
   │ - Windows Admin Center    │     │                              │
   │ - RSAT Management Tools   │     │     User: tom.marshall       │
   └───────────────────────────┘     └─────────────────────────────┘

PKI Trust Chain:
═══════════════
  thomas-ROOT-CA (ad01) ─── self-signed
       │
       └──► thomas-SUB-CA (mgmt01) ─── signed by ROOT-CA
                 │
                 └──► User Certificate (wks01) ─── signed by SUB-CA
                       - Issued To: thomas marshall
                       - Template: Champ Lab User
                       - Intended Purpose: Smart Card Logon
                       - Deployed via: GPO "Champ Lab Users"

GPO Auto-Enrollment Flow:
═════════════════════════
  1. Admin creates "Champ Lab Users" GPO linked to thomas.local domain
  2. GPO enables User Certificate Auto-Enrollment
  3. tom.marshall logs into wks01
  4. wks01 applies User GPO settings
  5. Auto-enrollment triggers against Sub-CA on mgmt01
  6. Sub-CA issues cert using "Champ Lab User" template
  7. Certificate installed to user's Personal cert store
  8. Trust chain: ROOT-CA → SUB-CA → User Cert

WAC Management Flow:
════════════════════
  Browser (mgmt01) ──HTTPS──► WAC Gateway (mgmt01:443)
       │
       ├──WinRM──► ad01 (Server Core management)
       ├──WinRM──► mgmt01 (local management)
       └──WinRM──► wks01 (workstation management)
</code></pre>
<h2>Key Learnings</h2>
<h3>PKI and Certificate Authorities</h3>
<ol>
<li><strong>Two-Tier Hierarchy</strong>: Root CAs sign Sub-CAs; Sub-CAs issue end-entity certs. This protects the Root CA from exposure.</li>
<li><strong>Enterprise vs Standalone CA</strong>: Enterprise CAs integrate with AD for auto-enrollment and template management; Standalone CAs require manual certificate requests.</li>
<li><strong>Self-Signed vs CA-Signed</strong>: Root CA certs are self-signed (Issued To = Issued By). Sub-CA certs are signed by their parent (Issued By = Root CA).</li>
<li><strong>Certificate Export</strong>: DER format is the standard binary encoding for exporting certificates between systems.</li>
<li><strong>Cryptographic Choices</strong>: SHA512 / 4096-bit RSA is strong crypto suitable for CAs with multi-year validity periods.</li>
</ol>
<h3>Certificate Templates and Auto-Enrollment</h3>
<ol>
<li><strong>Duplicate, Don't Modify</strong>: Always duplicate an existing template rather than modifying the built-in one — preserves the original.</li>
<li><strong>Security Permissions Matter</strong>: Authenticated Users need Read + Enroll + Autoenroll for auto-enrollment to work.</li>
<li><strong>Template Must Be Issued</strong>: Creating a template isn't enough — you must also right-click Certificate Templates → New → Certificate Template to Issue.</li>
<li><strong>User vs Computer GPO</strong>: User certificate auto-enrollment goes in User Configuration, not Computer Configuration. The logged-in user matters.</li>
<li><strong>GPO Refresh</strong>: User GPOs require logoff/logon to fully apply. <code>gpupdate /force</code> helps but a fresh logon may still be needed.</li>
</ol>
<h3>Windows Admin Center</h3>
<ol>
<li><strong>Browser-Based Management</strong>: WAC provides GUI management for Server Core systems without RSAT or RDP.</li>
<li><strong>Authentication Format</strong>: Use <code>DOMAIN\username</code> format (e.g., <code>THOMAS\tom.marshall-adm</code>) when logging into WAC.</li>
<li><strong>Extensions</strong>: WAC is modular — install only the extensions you need (AD, DNS) and remove unnecessary ones (Azure, Cluster).</li>
<li><strong>WinRM Dependency</strong>: WAC relies on WinRM for remote management; ensure it's enabled and firewall ports are open on managed servers.</li>
</ol>
<h3>Troubleshooting Skills</h3>
<ol>
<li><strong>Read Error Messages</strong>: The certsrv 0x424 error clearly stated "service does not exist" — meaning we were targeting the wrong server.</li>
<li><strong>Check Target Servers</strong>: Many issues came from targeting the wrong machine (installing role on mgmt01 vs ad01, certsrv pointing locally instead of remotely).</li>
<li><strong>Credential Formatting</strong>: Domain login format matters — <code>THOMAS\username</code> vs just <code>username</code> can be the difference between success and access denied.</li>
<li><strong>Navigation Precision</strong>: Computer Config vs User Config, left pane vs right pane — small navigation differences lead to completely different results.</li>
</ol>
<h2>Security Considerations</h2>
<h3>CA Security Best Practices</h3>
<p><strong>Root CA Protection:</strong></p>
<ul>
<li>In production, Root CA should be offline (powered down)</li>
<li>Only brought online to sign Sub-CA certificates or CRLs</li>
<li>Physical security of Root CA server is critical</li>
<li>In our lab, Root CA is online on the DC (acceptable for learning)</li>
</ul>
<p><strong>Sub-CA Security:</strong></p>
<ul>
<li>Sub-CA handles all day-to-day issuance</li>
<li>If compromised, can be revoked without rebuilding Root CA</li>
<li>Monitor issued certificates regularly</li>
<li>Audit certificate template permissions</li>
</ul>
<h3>Certificate Template Security</h3>
<p><strong>Principle of Least Privilege:</strong></p>
<ul>
<li>Only grant Autoenroll to groups that need automatic certificates</li>
<li>Review template permissions periodically</li>
<li>Remove unnecessary extensions and key usages</li>
<li>Use separate templates for different purposes (user auth vs smart card vs email signing)</li>
</ul>
<h3>GPO Security</h3>
<p><strong>GPO Filtering:</strong></p>
<ul>
<li>Security filtering controls which users/computers receive the GPO</li>
<li>Default: Authenticated Users (applies to everyone in scope)</li>
<li>Can restrict to specific security groups for phased rollout</li>
<li>WMI filtering provides additional targeting based on system attributes</li>
</ul>
<h2>Conclusion</h2>
<p>This lab successfully demonstrated building a complete PKI infrastructure in Active Directory, from Root CA creation through automated end-user certificate deployment. Key achievements include establishing a two-tier CA hierarchy (Root CA on ad01, Sub-CA on mgmt01) with SHA512/4096-bit cryptography, creating a custom Champ Lab User certificate template with Smart Card Logon capabilities, configuring Group Policy auto-enrollment to automatically deploy user certificates domain-wide, verifying the complete trust chain from Root CA through Sub-CA to end-user certificate on wks01, and deploying Windows Admin Center as a browser-based management alternative for the domain environment.</p>
<p>The PKI skills demonstrated here are foundational for enterprise security — certificate-based authentication is used in VPNs, wireless networks (802.1X), smart card login, email encryption (S/MIME), and HTTPS everywhere. Understanding how to build, manage, and troubleshoot a CA hierarchy is essential for any systems administrator or security professional.</p>
<p>The troubleshooting experience gained — from typos in AD group names to targeting the wrong server, navigating the correct GPO path, and formatting domain credentials properly — reflects real-world administration challenges that develop practical problem-solving instincts.</p></body></html><!--EndFragment-->
</body>
</html>