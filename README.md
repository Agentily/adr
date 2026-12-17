# Architecture Decision Record

<table style="border-collapse:collapse;width:100%">
<thead><tr><th style="vertical-align:top;border:1px solid #999;padding:8px" width="20%">Section</th><th style="vertical-align:top;border:1px solid #999;padding:8px">Content</th></tr></thead>
<tbody>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Reference Number / Title and Date</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p><strong>Reference number:</strong> <code>[TBC: e.g. ADR-SF-INT-001]</code></p>
<p><strong>Title:</strong> Salesforce integration changes: (D1) Connected Apps to External Client Apps for inbound access; (D2) Apigee to Kong for outbound callouts through the existing Named Credentials</p>
<p><strong>Date:</strong> 17 Dec 2026</p>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Author</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p><code>[TBC: name, role]</code></p>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Status</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p>Proposed: for Architecture Forum approval.</p>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Governance Body</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p>Architecture Review Forum <code>[TBC: forum name]</code></p>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Recommended Decisions</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<table style="border-collapse:collapse" border="1" cellpadding="4">
<thead>
<tr>
<th>#</th>
<th>Direction</th>
<th>Recommended decision</th>
<th>Nature</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>D1</strong></td>
<td><strong>Inbound</strong> (external systems → Salesforce)</td>
<td><strong>Like-for-like migration</strong> of every Connected App to a local External Client App (ECA).</td>
<td>Strategic</td>
</tr>
<tr>
<td><strong>D2</strong></td>
<td><strong>Outbound</strong> (Salesforce → APIs through middleware)</td>
<td><strong>Option A now:</strong> repoint the existing <code>Apigee_*</code> Named Credentials to Kong (host name and client credentials only, no Apex change). <strong>Option B later:</strong> new Kong Named Credentials and Apex updates, as committed remediation.</td>
<td>Tactical, with committed remediation</td>
</tr>
</tbody>
</table>
<p>The two changes are presented together because they touch the same integration estate and the same test and release capacity in Q1 2027. They are approved as separate decisions.</p>
<p><strong>D1. Inbound: Connected Apps → External Client Apps</strong></p>
<ol>
<li><strong>Adopt External Client Apps (ECAs)</strong> as the only approved mechanism for inbound OAuth access to our Salesforce orgs. From approval, every <strong>new</strong> inbound integration uses an ECA.</li>
<li><strong>Migrate like-for-like.</strong> Move every inbound integration from its Connected App to a <strong>local ECA</strong>. Keep its current OAuth flow, scopes, callback URLs, permitted users and policies wherever ECAs support them.<ul>
<li>Use Salesforce's migration tool wherever the app is eligible. It keeps the consumer key and secret, so consuming systems don't change [R3][R8].</li>
<li>Rebuild apps the tool can't migrate as new ECAs with the same configuration.</li>
</ul>
</li>
<li><strong>Change a flow only where Salesforce forces it.</strong> Integrations on the username-password, user-agent or hybrid user-agent flows move to a supported flow: client credentials, JWT bearer, or authorization code + PKCE. ECAs don't support those flows, and they stop working for Connected Apps on 20 Feb 2027 [R2][R6].</li>
<li><strong>Keep secrets out of source control.</strong> ECA settings may be deployed through the pipeline, but consumer secrets and certificates are never committed [R9].</li>
<li><strong>Run the migration in risk-ordered waves.</strong> Integrations on retiring flows go first, so they finish before <strong>20 Feb 2027</strong>. Every integration gets a parallel run and a tested rollback.</li>
</ol>
<p><strong>D2. Outbound: Apigee → Kong through the existing Named Credentials</strong></p>
<ol>
<li><strong>Now (Option A):</strong> move Salesforce outbound traffic from Apigee to Kong by changing <strong>only the configuration of the existing Apigee Named Credentials</strong>:<ul>
<li>Change the endpoint <strong>URL</strong> (host name) from the Apigee host to the Kong host.</li>
<li>Change the <strong>client credentials</strong> used for authentication to the credentials Kong issues. These are on the linked External Credential, or on the Named Credential itself if it's a legacy one.</li>
<li>Leave the Named Credential API names (<code>Apigee_*</code>, <code>[TBC: confirm the actual naming pattern]</code>) and the <strong>Apex classes unchanged</strong>. The Apex keeps calling <code>callout:Apigee_&lt;name&gt;/...</code>.</li>
</ul>
</li>
<li><strong>Later (Option B, remediation):</strong> raise a funded follow-up project <code>[TBC: project / backlog ID]</code> to:<ul>
<li>create new Kong-named Named Credentials and External Credentials, following the naming standard;</li>
<li>update the Apex classes to reference them, and test;</li>
<li>decommission the <code>Apigee_*</code> Named Credentials.</li>
</ul>
</li>
<li><strong>Record the technical debt.</strong> Until remediation is done, record the <code>Apigee_*</code> naming as known debt in the integration catalogue and in each Named Credential's description ("Points to Kong; legacy Apigee name; see this ADR").</li>
</ol>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Issue or Problem Statement / Motivation</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p><strong>D1. Inbound</strong></p>
<p>Salesforce is replacing Connected Apps with External Client Apps, and the dates are fixed:</p>
<table style="border-collapse:collapse" border="1" cellpadding="4">
<thead>
<tr>
<th>Date</th>
<th>Platform change</th>
</tr>
</thead>
<tbody>
<tr>
<td>Spring '26 (in effect)</td>
<td>New Connected Apps can't be created by default, in the UI or through the Metadata API. Only Salesforce Support can re-enable creation [R1][R2].</td>
</tr>
<tr>
<td>30 Nov 2026 (in effect)</td>
<td>The OAuth device flow is limited to local ECAs [R2][R5].</td>
</tr>
<tr>
<td><strong>20 Feb 2027</strong></td>
<td>The <strong>username-password flow</strong> for Connected Apps stops working, and the <strong>user-agent / hybrid user-agent</strong> flows are retired [R2][R6].</td>
</tr>
<tr>
<td>Summer '27</td>
<td>The release update "Migrate All Connected Apps to External Client Apps" takes effect [R7]. <em>Confirm the exact date in Setup &gt; Release Updates.</em></td>
</tr>
</tbody>
</table>
<p>Beyond the deadlines:
- ECAs are closed by default and support only modern OAuth flows [R3].
- Developer settings and admin policies are separate, and admin policies survive developer updates [R3].
- Settings can go through the pipeline while secrets stay out of source control [R9].
- We stop depending on a framework Salesforce is retiring.</p>
<p><strong>D2. Outbound</strong></p>
<ul>
<li>The enterprise is moving its API middleware from <strong>Apigee</strong> to <strong>Kong</strong>. Salesforce outbound callouts reach Apigee through several Named Credentials named <code>Apigee_*</code>, which <strong>many Apex classes</strong> reference.</li>
<li>Apex references a Named Credential by name in the endpoint (<code>callout:&lt;NamedCredential&gt;/&lt;path&gt;</code>) [R11][R14]. Changing the Named Credential <strong>name</strong> means changing, retesting and redeploying every Apex class that uses it.</li>
<li>The Kong cutover has a fixed date <code>[TBC: Kong cutover date / Apigee decommission date]</code>. There isn't enough time to review, change and regression-test all the affected Apex classes before then.</li>
<li>We need to move traffic to Kong <strong>on time and with minimal risk</strong>, without losing sight of the right long-term design.</li>
</ul>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Assumptions</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p><strong>D1. Inbound</strong></p>
<ul>
<li>A1. ECAs are available in every Salesforce edition and org we run. <code>[TBC: confirm with Salesforce account team]</code></li>
<li>A2. ECAs carry no extra Salesforce licence cost. <code>[TBC: confirm]</code></li>
<li>A3. Consuming systems on retiring flows can be changed to a supported flow (client credentials, JWT bearer or authorization code + PKCE) before 20 Feb 2027.</li>
<li>A4. Existing integration users, permissions and policies stay as they are. Reviewing or hardening them is out of scope.</li>
<li>A5. Only <strong>local</strong> ECAs are in scope. Packaged (2GP) ECAs are not needed.</li>
<li>A6. Teams that own consuming systems have release capacity in Q1 2027.</li>
</ul>
<p><strong>D2. Outbound</strong></p>
<ul>
<li>A7. <strong>Contract compatibility:</strong> for every proxied API, Kong exposes the same resource paths, methods, request and response payloads and status codes as Apigee. The Apex therefore works unchanged.</li>
<li>A8. <strong>Authentication compatibility:</strong> Kong's authentication, for example OAuth 2.0 client credentials, can be configured on the existing Named Credential / External Credential [R12]. If Kong's token endpoint needs custom headers, that's a known constraint: Salesforce doesn't currently pass External Credential custom headers to the OAuth token request [R15].</li>
<li>A9. <strong>No Apigee-specific logic in Apex:</strong> Apex classes don't hard-code Apigee host names, Apigee-specific headers or API keys, or Apigee-specific error handling. <em>Verify this before cutover with an automated code scan for Apigee host names, header names and keys. This is a scan, not a full code review.</em></li>
<li>A10. <strong>Network and TLS:</strong> Kong's endpoint is reachable from Salesforce, and Salesforce trusts its TLS certificate chain. Any IP allowlisting on Kong includes Salesforce's ranges. If mutual TLS is needed, the client certificate is configured on the Named Credential.</li>
<li>A11. <strong>Named Credential type:</strong> <code>[TBC: are the Apigee_* credentials enhanced (Named + External Credential) or legacy?]</code> Salesforce has deprecated legacy Named Credentials [R13]. Any legacy ones stay legacy under Option A until remediation.</li>
<li>A12. <strong>Secrets:</strong> Kong client secrets are entered in each environment through Setup or a secure automated process. They are never stored in source control.</li>
<li>A13. Remediation (Option B) will be funded and scheduled. <code>[TBC: target quarter]</code></li>
</ul>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Alternatives</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p><strong>D1. Inbound</strong></p>
<table style="border-collapse:collapse" border="1" cellpadding="4">
<thead>
<tr>
<th>Option</th>
<th>Description</th>
<th>Outcome</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>A. Do nothing / defer</strong></td>
<td>Keep Connected Apps. Ask Salesforce Support to re-enable creation when needed. Fix breakages as they happen.</td>
<td><strong>Rejected.</strong> Integrations on retiring flows stop working on 20 Feb 2027, and we stay on a framework that is being retired.</td>
</tr>
<tr>
<td><strong>B. Like-for-like migration</strong> <em>(recommended)</em></td>
<td>Move each Connected App to a local ECA with the same flows and policies, using the migration tool where eligible. Change a flow only where Salesforce forces it.</td>
<td><strong>Recommended.</strong></td>
</tr>
</tbody>
</table>
<p><strong>D2. Outbound</strong></p>
<table style="border-collapse:collapse" border="1" cellpadding="4">
<thead>
<tr>
<th>Option</th>
<th>Description</th>
<th>Pros</th>
<th>Cons</th>
<th>Outcome</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>A. Update the existing Named Credentials</strong> <em>(recommended now)</em></td>
<td>Change the URL and client credentials on the existing <code>Apigee_*</code> Named Credentials. No Apex change.</td>
<td>Fastest, and meets the cutover date. Configuration only: no code deployment and no Apex regression cycle. Simple rollback (restore URL and credentials). Lowest delivery risk.</td>
<td>The <code>Apigee_*</code> names now point to Kong, which misleads developers and support. Cutover is all-or-nothing per Named Credential, so Apigee and Kong can't run side by side on the same credential. Technical debt remains, plus the legacy credential type if A11 applies.</td>
<td><strong>Recommended (tactical)</strong></td>
</tr>
<tr>
<td><strong>B. New Named Credentials and Apex changes</strong></td>
<td>Create Kong-named Named Credentials and External Credentials, update all Apex classes, then test and deploy.</td>
<td>Clean, self-describing names. Gradual per-class migration and side-by-side running are possible. A chance to move to enhanced Named Credentials and clean up the code.</td>
<td>Every affected Apex class must be reviewed, changed and regression-tested. Can't finish before the Kong cutover date. Higher delivery risk now.</td>
<td><strong>Target state, deferred to remediation</strong></td>
</tr>
<tr>
<td><em>C. DNS cutover (for information only)</em></td>
<td>Kong takes over the Apigee host name, so Salesforce needs no change.</td>
<td>Nothing changes in Salesforce.</td>
<td>Depends on the middleware team and on certificates for the Apigee host name. Hides the change completely and doesn't move credentials to Kong. <code>[TBC: not formally evaluated; keep only if the forum wants it recorded]</code></td>
<td>Not proposed</td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Justification</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p><strong>D1. Inbound</strong></p>
<ul>
<li><strong>The deadlines are fixed and close.</strong> The username-password and user-agent flows stop on 20 Feb 2027 whatever we decide [R2][R6]. Doing nothing turns planned work into production incidents.</li>
<li><strong>Least disruption.</strong> Keeping flows, scopes and policies the same limits the change to the Salesforce side. The migration tool keeps the consumer key and secret, so eligible integrations need no change in the consuming system [R3][R8].</li>
<li><strong>Lowest effort and delivery risk.</strong> Each integration needs only a migration and a functional retest, not a redesign. Consumer-side changes are limited to integrations that Salesforce forces off retiring flows.</li>
<li><strong>It follows Salesforce's direction.</strong> Salesforce recommends ECAs in all situations, and recommends migrating local Connected Apps to local ECAs [R4].</li>
<li><strong>It still improves the platform.</strong> ECAs are closed by default and separate developer settings from admin policies [R3], so we gain these benefits without a redesign.</li>
</ul>
<p><strong>D2. Outbound</strong></p>
<ul>
<li><strong>It meets the timeline.</strong> Option A is a configuration change. It avoids a code-change and regression cycle across many Apex classes, which can't be completed before the Kong cutover date.</li>
<li><strong>It's lower risk now.</strong> The Apex is unchanged, so behaviour that is tested today stays the same. The change is limited to endpoint and authentication, and it's quick to reverse.</li>
<li><strong>The debt is contained and visible.</strong> The only lasting cost is a naming mismatch, and possibly the legacy credential type. Both are recorded, labelled on each Named Credential, and tied to a committed remediation project, so the target design (Option B) isn't lost.</li>
<li><strong>It doesn't block the target state.</strong> Option B can be delivered later, class by class, without another middleware change.</li>
</ul>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Implications</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p><strong>D1. Inbound</strong></p>
<table style="border-collapse:collapse" border="1" cellpadding="4">
<thead>
<tr>
<th>Area</th>
<th>Implication</th>
</tr>
</thead>
<tbody>
<tr>
<td>Integrations</td>
<td>Tool-eligible integrations keep their key and secret, so their consumers don't change [R8]. Consumers on retiring flows must be reconfigured, and possibly changed in code, for client credentials, JWT bearer or PKCE.</td>
</tr>
<tr>
<td>Feature gaps</td>
<td>The migration tool can't migrate apps that have Canvas or user provisioning enabled, or that use the username-password flow [R8]. User provisioning isn't available on ECAs, and dynamic client registration isn't yet supported [R4]. Those apps must be rebuilt, or kept temporarily under a time-boxed exception.</td>
</tr>
<tr>
<td>Single sign-on</td>
<td>ECAs support SAML SSO service providers [R10], but SSO Connected Apps can't be moved with the migration tool [R8]. SSO runs as a separate workstream.</td>
</tr>
<tr>
<td>DevOps</td>
<td>ECAs can't be created directly in scratch orgs [R3]. Local ECAs aren't copied when a sandbox is created or refreshed [R4], so every sandbox refresh needs an ECA redeploy step. Pipeline authentication moves to an ECA-based JWT.</td>
</tr>
<tr>
<td>Security / operations</td>
<td>Existing permissions and policies carry over unchanged, so any weaknesses in them remain (for example broad integration-user permissions). Fixing them is outside this decision. Idle refresh tokens expire after 30 days, so low-frequency integrations must tolerate re-authorisation [R2].</td>
</tr>
<tr>
<td>Rollback</td>
<td>For tool migrations, deleting the new ECA reactivates the original Connected App [R3]. After decommissioning there's no rollback, because new Connected Apps can't be created [R1]. Decommission only once the parallel-run exit criteria are met.</td>
</tr>
<tr>
<td>Cost</td>
<td>Migration and functional retest per integration. Consumer-side changes are needed only for integrations on retiring flows. <code>[TBC: budget / FTE-weeks]</code></td>
</tr>
<tr>
<td>Standards</td>
<td>Adds an "ECA only" standard and a design gate for every new or changed inbound integration.</td>
</tr>
</tbody>
</table>
<p><strong>D2. Outbound</strong></p>
<table style="border-collapse:collapse" border="1" cellpadding="4">
<thead>
<tr>
<th>Area</th>
<th>Implication</th>
<th>Mitigation</th>
</tr>
</thead>
<tbody>
<tr>
<td>Naming / maintainability</td>
<td>The <code>Apigee_*</code> names point to Kong, which can mislead developers, support and auditors.</td>
<td>Update each Named Credential's label and description, and the integration catalogue, to say "Kong". Keep the API name until remediation.</td>
</tr>
<tr>
<td>Testing</td>
<td>The Apex doesn't change, but <strong>every integration that uses an updated Named Credential needs end-to-end testing through Kong</strong>: success, error codes, timeouts, payload sizes, authentication and token refresh.</td>
<td>Test in a full-copy sandbox pointed at Kong non-production. Sign off per Named Credential.</td>
</tr>
<tr>
<td>Cutover</td>
<td>Changing a Named Credential moves <strong>all</strong> callouts that use it at once. Apigee and Kong can't run side by side on the same credential.</td>
<td>Cut over one Named Credential at a time, in low-traffic windows. Monitor callout errors (Salesforce error logs and Kong dashboards) during hypercare.</td>
</tr>
<tr>
<td>Rollback</td>
<td>Restore the previous URL and Apigee credentials on the Named Credential.</td>
<td>Record the current URL and credential settings before cutover. Keep Apigee available until the rollback window closes <code>[TBC]</code>.</td>
</tr>
<tr>
<td>Security</td>
<td>Kong client credentials must be issued, stored and rotated. Old Apigee credentials must be revoked after decommissioning.</td>
<td>Store secrets in the vault, and enter them through Setup or a secure automated process. Revoke Apigee credentials once Apigee is retired.</td>
</tr>
<tr>
<td>Per-environment configuration</td>
<td>Named Credential URLs and secrets differ between each sandbox and production.</td>
<td>Maintain a per-environment configuration sheet, and check it after every sandbox refresh.</td>
</tr>
<tr>
<td>Legacy credentials (if A11 applies)</td>
<td>Salesforce has deprecated legacy Named Credentials [R13]. Option A keeps them for now.</td>
<td>Include the move to enhanced Named Credentials + External Credentials in the Option B remediation.</td>
</tr>
<tr>
<td>Technical debt</td>
<td>Remediation (Option B) is required work, not optional.</td>
<td>Fund and schedule it <code>[TBC]</code>. The forum reviews it on the review date in section 12.</td>
</tr>
</tbody>
</table>
<p><strong>Combined</strong></p>
<ul>
<li><strong>Shared capacity:</strong> both changes need integration testing and release windows in Q1 2027. D1 Wave 1 has a hard Salesforce deadline of 20 Feb 2027, so plan the D2 cutovers so they don't collide with it <code>[TBC: Kong cutover date]</code>.</li>
<li><strong>Kong calling into Salesforce:</strong> if Kong also makes inbound calls into Salesforce, that client is migrated to an ECA under D1. Its OAuth configuration should be aligned with the D2 Kong cutover.</li>
</ul>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Related Decisions / Artifacts</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<p><strong>Related decisions</strong></p>
<ul>
<li><strong>D1 and D2 are related:</strong> D1 covers inbound integration and D2 covers outbound.</li>
<li><code>[TBC]</code> Enterprise decision to replace Apigee with Kong as the API gateway / middleware.</li>
<li><code>[TBC]</code> Future ADR or change for the D2 remediation: Kong-named Named Credentials and Apex refactor (Option B).</li>
<li><code>[TBC]</code> Enterprise IAM / secrets management standard.</li>
<li><code>[TBC]</code> Enterprise integration standard.</li>
</ul>
<p><strong>Artifacts</strong></p>
<p><strong>D1. Inbound</strong>
- Per-integration migration runbook (migration tool or rebuild, parallel run, cutover, rollback, decommission) <code>[TBC: link]</code>
- Migration tracker and wave plan <code>[TBC: link]</code>
- ECA design gate checklist for new or changed inbound integrations <code>[TBC: link]</code></p>
<p><strong>D2. Outbound</strong>
- Named Credential / External Credential inventory, with the Apex classes that reference each one <code>[TBC: link]</code>
- Apigee → Kong route and auth mapping <code>[TBC: link]</code>
- Per-environment configuration sheet (URLs and credential references, no secrets) <code>[TBC: link]</code>
- Cutover, test and rollback runbook <code>[TBC: link]</code>
- Technical-debt register entry and remediation backlog item <code>[TBC: ID]</code></p>
<p><strong>References (Salesforce sources)</strong></p>
<table style="border-collapse:collapse" border="1" cellpadding="4">
<thead>
<tr>
<th>Ref</th>
<th>Source</th>
</tr>
</thead>
<tbody>
<tr>
<td>R1</td>
<td>Salesforce Architects, "Spring '26 Release: Architect Highlights": https://www.salesforce.com/blog/spring-26-release-architect-highlights/</td>
</tr>
<tr>
<td>R2</td>
<td>Trailhead, "Discover What's New with Platform Identity and Access Management for Winter '27": https://trailhead.salesforce.com/content/learn/modules/salesforce-architect-certification-maintenance-winter-27/discover-whats-new-with-platform-identity-and-access-management-for-winter-27</td>
</tr>
<tr>
<td>R3</td>
<td>Salesforce Architecture Blog, "Architecting Inbound Governance with External Client Apps": https://www.salesforce.com/blog/architecting-inbound-governance-external-client-apps/</td>
</tr>
<tr>
<td>R4</td>
<td>Salesforce Help, "Comparison of Connected Apps and External Client Apps Features": https://help.salesforce.com/s/articleView?language=en_US&amp;id=sf.connected_apps_and_external_client_apps_features.htm&amp;type=5</td>
</tr>
<tr>
<td>R5</td>
<td>Salesforce Release Notes, "Restrict the OAuth 2.0 Device Flow to Local External Client Apps": https://help.salesforce.com/s/articleView?id=release-notes.rn_security_oauth_device.htm&amp;release=264&amp;type=5</td>
</tr>
<tr>
<td>R6</td>
<td>Salesforce Help, OAuth username-password flow retirement: https://help.salesforce.com/s/articleView?id=005461279&amp;type=1</td>
</tr>
<tr>
<td>R7</td>
<td>Salesforce Release Notes, "Migrate All Connected Apps to External Client Apps (Release Update)": https://help.salesforce.com/s/articleView?id=release-notes.rn_security_migrate_all_connected_apps.htm&amp;release=264&amp;type=5</td>
</tr>
<tr>
<td>R8</td>
<td>Salesforce Help, "Connected App to External Client App Migration": https://help.salesforce.com/s/articleView?language=en_US&amp;id=xcloud.connected_app_to_external_client_app_migration.htm&amp;type=5</td>
</tr>
<tr>
<td>R9</td>
<td>Metadata API Developer Guide, ExtlClntAppGlobalOauthSettings: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_extlclntappglobaloauthsettings.htm</td>
</tr>
<tr>
<td>R10</td>
<td>Salesforce Release Notes, "Integrate Single Sign-On Service Providers with the External Client Apps Framework": https://help.salesforce.com/s/articleView?id=release-notes.rn_security_eca_saml.htm&amp;release=254&amp;type=5</td>
</tr>
<tr>
<td>R11</td>
<td>Salesforce Help, "Named Credentials": https://help.salesforce.com/s/articleView?id=sf.named_credentials_about.htm&amp;language=en_US&amp;type=5</td>
</tr>
<tr>
<td>R12</td>
<td>Salesforce Help, "Create Named Credentials and External Credentials": https://help.salesforce.com/s/articleView?language=en_US&amp;id=xcloud.nc_named_creds_and_ext_creds.htm&amp;type=5</td>
</tr>
<tr>
<td>R13</td>
<td>Salesforce Help, "Understand Legacy Named Credentials": https://help.salesforce.com/s/articleView?id=sf.named_credentials_legacy_about.htm&amp;language=en_US&amp;type=5</td>
</tr>
<tr>
<td>R14</td>
<td>Apex Developer Guide, "Named Credentials as Callout Endpoints": https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-callouts-named-credentials.html</td>
</tr>
<tr>
<td>R15</td>
<td>Salesforce Help knowledge article, "Named Credentials OAuth Token Error with External Credentials and Custom Headers": https://help.salesforce.com/s/articleView?id=002471436&amp;language=en_US&amp;type=1</td>
</tr>
</tbody>
</table>
</td>
</tr>
<tr>
<td style="vertical-align:top;border:1px solid #999;padding:8px"><strong>Review Date</strong></td>
<td style="vertical-align:top;border:1px solid #999;padding:8px">
<table style="border-collapse:collapse" border="1" cellpadding="4">
<thead>
<tr>
<th>Date</th>
<th>Decision</th>
<th>Review</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>1 Feb 2027</strong></td>
<td>D1</td>
<td>Checkpoint on Wave 1 progress. Escalate if retiring-flow integrations are at risk.</td>
</tr>
<tr>
<td><strong>1 Mar 2027</strong></td>
<td>D1</td>
<td>After the 20 Feb 2027 retirement, confirm no integrations remain on retiring flows.</td>
</tr>
<tr>
<td><code>[TBC: Kong cutover date + 1 month]</code></td>
<td>D2</td>
<td>Confirm all Named Credentials are cut over, Apigee credentials are revoked, and there are no open incidents.</td>
</tr>
<tr>
<td><code>[TBC: e.g. end of Q2 2027]</code></td>
<td>D2</td>
<td>Confirm Option B remediation is funded and scheduled (or complete). Close or extend the tactical decision.</td>
</tr>
<tr>
<td><code>[TBC: Summer '27 + 1 month]</code></td>
<td>D1</td>
<td>Confirm all in-scope integrations are on ECAs and the remaining Connected Apps are decommissioned.</td>
</tr>
</tbody>
</table>
</td>
</tr>
</tbody>
</table>
