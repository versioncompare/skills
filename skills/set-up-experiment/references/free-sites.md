# Free sites

## Run one set for free

Each ordinary unpaid site can run one version set at a time for free, including commercial sites. You do not need a card or a claim. If Version Compare discovers more than one set, it picks one at random when it regenerates the site's selection model. It does not pick a different set for each visitor. Other sets show the author's default and do not record views or goals.

Verified members receive one notification for a site over the limit, not a new message each time the model refreshes. Discovering another set does not start billing. To upgrade for concurrent tests, open **Account** > [**Billing**](https://version.compare/app/billing).

A site can run all its sets if your paid capacity covers it, it has an active qualifying claim, or DoNoHarm has granted your account free access. A qualifying claim covers that site only. A site paused after Support revokes its claim does not fall back to the one-set limit.

## Which sites qualify?

- **NGO:** The site serves the mission of an independent, non-governmental, non-profit organisation. This includes a charity's fundraising site. A for-profit business or a government body does not qualify as an NGO.
- **Personal:** An individual's site can qualify if its main purpose is not to run a business. Sites that mainly run a shop or a commercial publication do not qualify as personal sites. Personal writing, portfolios, and hobby sites can qualify.
- **Open source project:** The site must be the project's official home, documentation site, download site, or community site. The project must publish its source code under an open source licence. Using open source software or publishing the site's own code under an open source licence is not enough to qualify.

Donations or sponsorship alone do not make a site ineligible. Its purpose matters, not its address or domain ending. The offer works on the honour system. You do not need to upload proof.

## Claim free access

Sign in to your account as a verified member. For an existing site, open **Site settings** and select **Check whether this site qualifies for free service**. For a new site, open [Sites](https://version.compare/app) and select **Add a qualifying site for free**. Use this route before approving any paid site setup.

Review the site and choose the category that applies. Free access starts when you confirm. You do not have to wait for support to review the claim.

If the site's purpose changes and it no longer qualifies, [contact Support while signed in](https://version.compare/support). Support may review a claim and revoke free access. You cannot claim the offer again for that site after revocation. Revocation does not start billing. You must choose standard billing in your browser if you want to use a paid plan.

## Get help from a coding agent

An agent can explain the one-set limit without connecting to your account. It can mention a qualifying claim if details you shared or details already in the project suggest one of these categories. Only you can decide eligibility, choose a category, and confirm or decline.

1. If the account holder wants to check a qualifying claim, ask permission to match the site in the connected account. If available, call `get_free_site_status` with the existing `site_id` or the agreed public URL for a new site. Never include a secret in the URL. The tool does not inspect the page, check eligibility, create a site, or change billing.
2. If you receive a `confirmation_url`, open it for the account holder with permission or share it only with them. Let them sign in and make their own choice. The link does not confirm the claim.
3. After confirmation, ask the account holder for the **Site ID** or **Public homepage** shown on the result page. Do not ask for credentials. Call `get_free_site_status` again with that site ID or public URL. If the original address redirected, do not use it to check the claim.

`active` means the claim is in effect. `eligible_to_confirm` means the account holder can open the confirmation page, not that the tool has verified eligibility. `paused` means support revoked the claim and the account holder has not opted in to paid service. `paid_resumed` means the account holder opted in to paid service after revocation.

If the claim is `active`, use the returned `site_id` to continue setup on that site. If the account holder declines, do not create or change a site without separate approval.

Report the claim status separately from service access. An existing account-wide free agreement can still cover a site after revocation.

If the tool is unavailable, the offer is not visible, or eligibility is unclear, direct the account holder to [Support while signed in](https://version.compare/support). Do not register a billable site in place of a free claim or create another site to work around a pause.
