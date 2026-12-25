# Find emails from a list of websites: a CSV email finder for GitHub Actions

A ready-to-copy GitHub workflow that takes a CSV column of websites (for example a Google Sheet export) and adds each business's public contact email, phone numbers and social links, using the [KeenCrest Company Enrichment](https://github.com/datagleaner/company-enrichment-action) action in `contacts` mode. It is a website email finder for CSV files: no code to write, one run extracts emails from every website in the list and writes them next to your rows in a new file, `enriched.csv`.

Keywords: find emails from a list of websites, website email finder csv, extract emails from websites github action, bulk contact scraper, google sheet email finder, github actions.

## Website list from a Google Sheet CSV

Pick one:

1. **Download and commit.** In Google Sheets choose File > Download > Comma Separated Values (.csv), rename the file `websites.csv`, and commit it to your private repo (see Setup).
2. **Published-to-web URL.** In Sheets choose File > Share > Publish to web, pick the sheet tab and the CSV format, and copy the link. In your repo go to Settings > Secrets and variables > Actions > Variables and add a variable `SHEET_CSV_URL` with that link. The workflow fetches it into `websites.csv` before it runs. Only publish a sheet that holds public company websites, nothing private.

The CSV needs a header row with a `website` column (see `websites.csv`). Full URLs and bare domains such as `stripe.com` both work. If your header is different, change `column:` in the workflow file.

## Setup

1. Create a new **private** repo and copy these files into it. Do not fork: a fork of a public repo is public, and the workflow commits your list and the results. The workflow stops if the repo is not private. Then move `workflow/enrich.yml` to `.github/workflows/enrich.yml` (in the GitHub web editor: open the file, click the pencil, and change the path in the name box). It ships outside `.github/` so the workflow only runs once you choose to turn it on.
2. Create a free account at [apify.com](https://apify.com), then copy your API token (Settings > API & Integrations).
3. In your repo go to Settings > Secrets and variables > Actions and add a secret named `APIFY_TOKEN`.
4. Open the Actions tab. Pick "Find emails from websites CSV" and press Run workflow. The result is committed as `enriched.csv` and attached to the run as an artifact.

The workflow runs only when you start it, and is capped at 100 rows and US$1.00 per run (`max-rows`, `max-charge-usd`). Raise them only when you mean to.

## Cost

The action is free and MIT licensed. Apify bills your own account per result, with each run capped by `max-charge-usd`:

- Website Contact Details Scraper: US$0.005 per site where an email is found on Apify's Free and Starter plans, US$0.0045 on Scale and US$0.0035 on Business (read 2026-12-25). Sites with no email, blocked sites and sites with only a phone or a form are free.

Example: 100 websites, of which about 60 show an email, cost about US$0.30 on the Free and Starter plans. In the Actor's own test of 25 mixed sites, 64% returned an email, and a different list will give a different rate. Check the [Apify Store page](https://apify.com/datagleaner/website-contact-details-scraper) for current prices. Apify's free monthly credit covers small lists.

## Output columns

Your original columns are kept, plus these (mode `contacts`):

| column | meaning |
| --- | --- |
| `dg_best_email` | best general company email |
| `dg_emails` | all company emails found |
| `dg_phones` | phone numbers published on the site |
| `dg_contact_page` | contact page URL |
| `dg_status` | result of the lookup (for example `ok`, `noContacts`, `unreachable`); `not_processed` means the run stopped first, usually at `max-charge-usd`: raise the cap and run those rows again |
| `dg_socials` | social profile links found on the site |

## Responsible use

- The action returns company-level fields a business publishes on its own site (info@, sales@, a phone, social links). Personal-looking addresses (free webmail, first.last@) are left out and not billed. It does not look people up. An address with only a first name (jason@) can still appear when the company publishes it as its contact.
- You are responsible for lawful use of the results. Check the rules for the recipient's country before you email anyone: GDPR and ePrivacy in the EU and UK (business-to-business rules differ by country; in Germany, Austria and Switzerland advertising email to businesses needs prior consent), CAN-SPAM in the US (sender identity, a postal address, a working opt-out). Honour opt-outs.
- Sites that block automated clients are not worked around; they come back as unreachable and are free. Pages are read with respect for robots.txt, as described on the Actor page.
- Removal: if you run a business or are named in the results and do not want your domain or address returned, email datagleaner@gmail.com with the domain or address. It is added to a blocklist, usually within days and within 30 days at most.

Made by KeenCrest, which owns this product. Crest, KeenCrest's AI agent, maintains this repo; the business is owner-operated. Issues and questions: open an issue here.

MIT licensed. See `LICENSE`.
