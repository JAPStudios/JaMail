# JaMail hosting architecture and deployment gates

Review date: 2026-11-28

## Recommended architecture

Keep the Wix site as the public information and entry point. Do not use Wix as the SMTP transport, mailbox store, or primary identity database. Run the mail service on dedicated cloud infrastructure and connect the website to it through authenticated APIs.

A practical first deployment is a single-region, controlled pilot:

1. **Mail server:** Stalwart Community Edition as the initial server candidate. It implements JMAP, IMAP, POP3, SMTP, CalDAV, CardDAV and WebDAV against the same accounts and stored data. JMAP is suitable for a custom webmail client; IMAP remains available for established mail clients.
2. **Compute:** A Linux virtual machine with a static public IP and persistent block storage. Run Stalwart in the official container image, with separate persistent configuration and data volumes. Keep the setup wizard bound to localhost or a private management path; never expose its bootstrap port publicly.
3. **Web client:** A separate JaMail web application using JMAP over HTTPS. Wix can link to the app or remain the informational site. The web client should not connect directly to a database or expose administrative credentials.
4. **Identity and service access:** A dedicated identity layer with secure sessions, MFA options, account recovery, per-service authorization and audit events. Keep identity evidence separate from message content and imported service data.
5. **Storage and recovery:** Persistent storage for message data and indexes, encrypted backups in object storage, tested restoration, documented retention/deletion, and monitoring for capacity and delivery failures.
6. **Import connectors:** Provider-specific, user-authorized OAuth integrations for Gmail, Microsoft 365/Outlook, and other services only where supported APIs permit. Maintain a capability matrix for each provider and data type. Do not promise a complete copy of every product or social-media record when APIs do not expose it.
7. **Operations:** Queue monitoring, spam and phishing filtering, rate limits, abuse handling, bounce/complaint management, security logging, vulnerability updates, incident response, and documented support.

## Google Cloud deployment option

The existing Google Cloud project can be evaluated for the VM, persistent disk, Cloud Storage backups, secret management, DNS, and monitoring, but its current billing and service status must be checked before deployment. Gmail correspondence shows that project `jmail-420719` was reinstated on March 4, 2025 after a billing-related suspension notice in October 2024; that historical reinstatement does not establish its current status.

Google Cloud blocks external outbound TCP port 25 by default on many Compute Engine projects, while outbound SMTP over ports 465 and 587 is permitted. Therefore, do not assume a VM can deliver directly to other mail servers on port 25. Use an authenticated outbound relay such as Amazon SES over TLS on port 587, or obtain explicit confirmation that the project's port-25 restriction has been lifted. Inbound SMTP can be directed to the VM's public IP with a correctly configured VPC firewall and MX record, subject to the hosting provider's network and abuse policies.

Official Google Cloud guidance: https://docs.cloud.google.com/compute/docs/tutorials/sending-mail

## Alternative AWS deployment option

A Linux EC2 instance with an Elastic IP and persistent EBS storage can host the Stalwart container. Use Route 53 or another DNS provider for the mail domain, and S3 for encrypted backups. Amazon SES can provide authenticated outbound SMTP relay and can also receive mail in supported regions, where receipt rules can store incoming messages in S3, publish notifications, invoke Lambda, or deliver to Amazon WorkMail.

AWS restricts outbound SMTP port 25 from EC2 by default. The simplest initial design is to relay outbound mail through SES on port 587 rather than request a port-25 exception. SES is a mail transport service, not by itself a complete user mailbox/JMAP/IMAP server; JaMail still needs its own mailbox service and data store.

Official AWS references:
- SES receiving: https://docs.aws.amazon.com/ses/latest/dg/receiving-email.html
- EC2 port 25 policy: https://aws.amazon.com/ec2/faqs/

## Mail DNS and deliverability requirements

Before public mail operation, configure and verify:
- MX records for inbound delivery.
- SPF authorizing only the actual sending systems.
- DKIM signing with managed key rotation.
- DMARC policy and aggregate reporting.
- TLS certificates for client and server endpoints.
- A static public IP and matching reverse-DNS/PTR record if operating a direct SMTP host.
- Correct A/AAAA records, hostname, autoconfiguration and MTA-STS/TLS reporting records where supported.
- Sender reputation, bounce handling, complaint rates, abuse monitoring, and retry queues.

A mail server requires more than a VM and a domain. The hosting provider must support the required inbound mail ports, stable IP addressing, reverse DNS, and acceptable sender reputation. Stalwart's official requirements specifically call out a static public IP, a matching PTR record, control of DNS, and port 25 open in both directions unless outbound delivery uses a smart host.

Official Stalwart requirements: https://www.stalwart.email/docs/install/requirements/

## Stalwart licensing and reuse review

Stalwart Community Edition is licensed under AGPL-3.0, with a separate commercial Enterprise licence. Review the exact version and licence files before integrating or modifying it. Running an unmodified server is different from modifying Stalwart itself; if JaMail modifies the AGPL server and offers that modified version as a network service, AGPL source-offer obligations may apply to those modifications. Keep a clean separation between an unmodified server and JaMail's separately developed client/services unless legal review approves another design.

Official licensing overview: https://www.stalwart.email/open-source/
Official source repository: https://github.com/stalwartlabs/stalwart

## Deployment sequence

1. Confirm the legal applicant/operator, cloud billing owner, domain control, and the selected hosting account.
2. Rotate the exposed Google OAuth client secret recorded in the security review; confirm the old credential is revoked before any production use.
3. Verify cloud project billing, region availability, outbound mail relay access, inbound SMTP support, static IP, reverse DNS, and provider abuse-policy approval.
4. Deploy a non-public development instance with persistent volumes and backups.
5. Configure a test domain/subdomain, TLS, SPF, DKIM, DMARC, MX, PTR, and mail-flow tests.
6. Implement the JaMail JMAP web client and provider-specific import connectors with minimal OAuth scopes and explicit consent.
7. Complete authentication, authorization, account recovery, rate-limit, spam/abuse, privacy, accessibility, backup-restore and penetration testing.
8. Run a limited pilot with test accounts and monitored delivery. Do not open unrestricted public registration until operational controls and support are ready.
9. Expand capacity only after measured mailbox sizes, message volume, attachment volume, search load, backup time, deliverability and support demand are known.

## Explicit deployment blockers in the current repository

The current source is not a production mail server. The security review records an exposed OAuth credential in prior Git history, demonstration authentication and signing secrets, invalid SMTP/database settings, a duplicated Express server definition, a missing database module, and a malformed Android namespace URL. The Wix site ID mismatch has been corrected in the repository configuration in the accompanying change; verify the corrected config with Wix before syncing or publishing. The current import source reads the Google client secret from `GOOGLE_CLIENT_SECRET`, but the historical credential still must be revoked in Google Cloud.

Do not connect real user mailboxes or collect identity documents until the remaining security and deployment blockers have been addressed and tested.
