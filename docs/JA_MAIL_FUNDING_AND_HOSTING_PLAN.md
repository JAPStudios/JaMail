# JaMail funding, hosting and delivery plan

Review date: 2026-11-28

## Project definition

JaMail is intended to be a unified email service and common account for JAPStudios public services. The stated concept includes user-authorized import of email and other supported account data, preservation of source attributes where APIs permit, one JaMail identity across services, and organisational accounts for public bodies.

This plan does not assume that the phrase "not-for-profit" establishes a particular legal or tax status. The legal applicant, its registration, tax classification, bank account, financial statements, operating budget, and authority to contract must be verified before an application or public-sector proposal is submitted.

## Funding assessment

No currently verified unrestricted cash grant has been established as directly available to JaMail on the information reviewed. The strongest paths depend on the legal applicant and on a narrower, measurable project scope.

### 1. New York State R&D matching grant — conditional

The NYSTAR Innovation Matching Grants Program matches qualifying federal SBIR/STTR awards, with published caps of up to $100,000 for Phase I and $200,000 for Phase II, subject to the program's matching limit and eligibility rules. It is not a general grant for routine software development. JaMail would need a genuine technical R&D project that matches an open federal SBIR/STTR topic, and the applicant would need to qualify as a New York small business. Treat this as a later route only after a suitable federal topic and technical novelty are identified.

Official program: https://esd.ny.gov/innovation-matching-grants-program

### 2. Government procurement and paid pilots — commercial route

Approach public bodies as prospective customers or pilot partners for a defined organisational email and records-management service. A public-sector purchase is a contract, not a grant. The proposal should specify the service boundary, service levels, data residency, accessibility, retention, records export, security controls, incident response, procurement terms, and total cost of ownership. Do not promise that JaMail saves government money until a defensible comparison against the agency's current licensing, storage, support, migration, and compliance costs exists.

A government organisation should not receive unlimited free storage by default. Any no-charge allocation needs a funded service budget, explicit usage limits, retention rules, and a sustainability model.

### 3. Cloud and software credits — in-kind support, not cash

Microsoft's nonprofit program advertises Azure credits and discounts for eligible nonprofit organisations. Its published Azure grant is $2,000 in annual Azure service credits, not cash; eligibility and usage restrictions apply. This is only relevant if the legal applicant qualifies under Microsoft's current nonprofit rules.

Official overview: https://www.microsoft.com/en-us/nonprofits
Official FAQ: https://www.microsoft.com/en-us/nonprofits/faq

AWS Imagine Grants are for qualifying U.S. 501(c)(3) nonprofits. This does not fit an applicant that is not eligible or does not wish to pursue that status, so it is not presented as an available route.

Official program: https://aws.amazon.com/government-education/nonprofits/aws-imagine-grant-program/

### 4. Google Cloud credits — startup credits exclude nonprofits

Google for Startups Cloud Program advertises up to $350,000 in Cloud credits for qualifying startups, but its current eligibility page explicitly excludes nonprofits, government entities, agencies, consultancies, and other listed categories. Its larger Scale tiers also depend on verifiable Pre-Seed to Series A funding. This is not a fit for a nonprofit JaMail applicant or a plan that does not meet the startup programme's funding criteria.

Official program and eligibility: https://cloud.google.com/startup
Official FAQ: https://cloud.google.com/startup/faq

Google's separate Free Trial advertises $300 in credit for eligible new Google Cloud customers for 90 days. It is temporary testing credit, not a development grant or sustainable hosting budget. The existence of an existing JaMail Cloud project does not establish that its billing account is eligible for a new-customer trial; verify eligibility and billing status in the console before relying on it.

Official free trial: https://cloud.google.com/free

### 5. Internet Society cybersecurity funding — not currently a direct fit

The Common Good Cyber Fund is scheduled to open in 2027 but requires a qualifying 501(c)(3) or equivalent nonprofit focused on cybersecurity, an official organisational bank account, and evidence of cybersecurity infrastructure or services protecting high-risk communities. A general-purpose email competitor is not automatically eligible. This route should only be revisited if the applicant already meets the published legal criteria and JaMail has a distinct, evidence-backed cybersecurity service within the programme objectives.

Official program: https://www.isocfoundation.org/grant-programme/common-good-cyber-fund/

### 6. Connectivity grants — adjacent scope, not JaMail mailbox development

The Internet Society Foundation's Community-Centered Connectivity programme offered up to $50,000 for Catalyst and up to $200,000 for Scaling in its 2026 round, and accepted registered nonprofits or social enterprises for the Catalyst track. The round closed on 7 May 2026 and funded community connectivity deployments, not ordinary email product development. It is not an open application now and should not be represented as JaMail funding.

Official program: https://www.isocfoundation.org/grant-programme/community-centered-connectivity/

### 7. New York Global Entrepreneurs Program — not a JaMail grant

The current NYSTAR portal lists a December 17, 2026 deadline for NYGEP. The programme funds universities and affiliated nonprofits to operate Global Entrepreneurs in Residence programmes for eligible immigrant founders; it does not provide a direct product-development grant to JaMail. It is not a fit unless the actual applicant is an eligible university or affiliated nonprofit proposing that specific programme.

Official portal: https://esd-nystar.submittable.com/submit

## Recommended funding sequence

1. Identify the exact legal entity that will own and operate JaMail, apply for funds, sign cloud agreements, and enter public-sector contracts.
2. Prepare an entity evidence pack: formation and tax documents, governing documents, bank-account evidence, current budget, financial statements, ownership/control information, and signing authority.
3. Separate the budget into product engineering, mail infrastructure, storage and bandwidth, security/compliance, data migration, support, accessibility, and ongoing operations.
4. Build a technical cost model using expected accounts, storage per account, inbound/outbound message volume, attachment sizes, backup retention, abuse rates, and support load.
5. Seek paid public-sector discovery or pilot contracts only after a working, independently reviewed service boundary and procurement-ready security documentation exist.
6. Match a specific R&D work package to an open SBIR/STTR topic before treating NYSTAR matching funds as a realistic possibility.
7. Apply for cloud credits only after confirming applicant eligibility and calculating the likely cloud bill. Credits do not pay staff, legal costs, or other cash expenses.

## Hosting architecture

Wix can remain the public information and onboarding website, but it should not be treated as the mailbox transport and storage system. The JaMail site context shows a published Wix site with Velo enabled, but the installed-app list does not show Wix Members Area. The repository's checked-in Wix site ID also does not match the JaMail site ID.

A production design should separate these components:

- Web application and API: account settings, mailbox UI, contacts, calendar views, organisation administration, and service integrations.
- Identity and access: standards-based authentication, MFA, secure session management, account recovery, and per-service authorisation.
- Mail transport: inbound SMTP with MX records, outbound SMTP submission, queueing, spam/abuse controls, SPF, DKIM, DMARC, TLS, reputation monitoring, and bounce handling.
- Mailbox storage: durable message and attachment storage, indexing, search, retention, deletion, export, and recoverable backups.
- Import connectors: separate OAuth integrations for Gmail, Microsoft 365/Outlook, and each other supported provider. Request only the scopes needed for the selected import; show the user exactly what will be imported and let them revoke access.
- Operations: monitoring, alerting, incident response, key management, disaster recovery, and documented support procedures.

Google Cloud, AWS, or another provider can host the application and storage. The selected provider must be evaluated for outbound mail restrictions, abuse policies, data location, backup and restore, cost, support, and any government security requirements. A cloud VM alone does not provide reliable email delivery or sender reputation. Do not migrate production mailboxes until domain authentication, abuse controls, deliverability, backup restoration, and security tests pass.

## Data import limits

"Import all data" is not a technically or contractually supportable promise across every Google, Microsoft, and social-media product. Each provider exposes different APIs, scopes, export tools, rate limits, and data types. Some data—such as private messages, search history, application settings, document comments, and version history—may be unavailable through the API or restricted by provider policy. Build a per-provider capability matrix and preserve original source metadata wherever the provider actually supplies it. Never claim complete migration until a data-type-by-data-type reconciliation has passed.

## Government value case

Potential benefits to measure include reduced account administration, fewer separate vendor contracts, unified retention and export workflows, improved accessibility, lower support burden, and predictable storage costs. Establish a baseline from a real agency before quantifying savings. Government registration alone does not establish procurement approval, security authorization, or entitlement to free service.
