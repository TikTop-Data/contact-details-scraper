# How to get contact details for a list of websites

Get the public contact details of a list of company websites: emails, phone numbers, social profiles and the contact page link. The Actor reads only what each website shows.

## When to use it

Use this guide with [Contact Details Scraper](https://apify.com/redfoxscout/website-contact-extractor) when you want to do this job on a schedule or in a script instead of by hand. The repository [README](../README.md) shows how to start the Actor from curl, Python and JavaScript.

## Input

The example input is in [`examples/input.json`](../examples/input.json). These are its fields:

- `urls`: Company websites or domains, one per line. Or pick a dataset below (e.g. Google Maps results). Or use "Websites from another Actor" below.
- `includePeople`: List the people the company shows on its own team, about, leadership and staff pages: name, title, and the email, phone or LinkedIn shown beside them. Team pages count toward Contact pages per site. Off: no team pages are read and people i…

## Steps

1. Put the company websites or domains in `urls`, one per line.
2. Keep `includePeople` false. This guide returns company contact details only, not lists of team members.
3. Raise `maxPagesPerSite` if contact details sit on pages other than the home page.
4. To check the websites of a lead list you already have, use `datasetId` and `datasetUrlField` instead of `urls`.
5. Export the dataset as CSV and join it to your list on the `domain` column.

## Output

Each row has more fields than these columns; see `examples/output-sample.json` in the repository for a full row. Three rows from a real run:

| domain | companyName | primaryEmail | primaryPhone | linkedin | instagram | contactPageUrl |
|---|---|---|---|---|---|---|
| terriblelovecoffee.com | Terrible Love Coffee | info@terriblelovecoffee.com |  |  |  |  |
| kyokocoffee.com | Kyoko Coffee | info@kyokocoffee.com | (512) 387-1373 |  | https://www.instagram.com/kyoko.coffee | https://kyokocoffee.com/about |
| joscoffee.com | Jo's Coffee | info@joscoffee.com |  |  | https://www.instagram.com/joscoffee | https://www.joscoffee.com/contact |

**Price: $1.50 per 1,000 websites.** Optional extras cost per website, only when the check returns data: tech stack $1.00 per 1,000, Shopify check $1.00 per 1,000, email security $0.50 per 1,000. Sites that fail to load or block the visit are free. Apify's free plan ($5 monthly credit) covers about 3,300 websites a month without extras.

Actor: [Contact Details Scraper on the Apify Store](https://apify.com/redfoxscout/website-contact-extractor). Back to the [repository README](../README.md).
