# Contact Details Scraper: examples for the Apify Actor

Contact Details Scraper is an Apify Actor that returns emails, phones and social profiles from any list of websites. This repository shows how to run it from the Apify API with curl, the Python client and the JavaScript client. It holds an example input and a sample of the output.

**Price: $1.50 per 1,000 websites.** Optional extras cost per website, only when the check returns data: tech stack $1.00 per 1,000, Shopify check $1.00 per 1,000, email security $0.50 per 1,000. Sites that fail to load or block the visit are free. Apify's free plan ($5 monthly credit) covers about 3,300 websites a month without extras.

The Actor runs on Apify: [Contact Details Scraper on the Apify Store](https://apify.com/redfoxscout/website-contact-extractor). You need an Apify account and an API token in the environment variable `APIFY_TOKEN`. An example with ready-made input: [contact-emails-checked-one-row-per-company](https://apify.com/redfoxscout/website-contact-extractor/examples/contact-emails-checked-one-row-per-company).

## Sample rows

Three rows from a real run of the Actor. The full output has more fields; see `examples/output-sample.json`, where long text is shortened to 500 characters.

| domain | companyName | primaryEmail | primaryPhone | instagram |
|---|---|---|---|---|
| terriblelovecoffee.com | Terrible Love Coffee | info@terriblelovecoffee.com |  |  |
| kyokocoffee.com | Kyoko Coffee | info@kyokocoffee.com | (512) 387-1373 | https://www.instagram.com/kyoko.coffee |
| joscoffee.com | Jo's Coffee | info@joscoffee.com |  | https://www.instagram.com/joscoffee |

## Example input

`examples/input.json`:

```json
{
  "urls": [
    "kyokocoffee.com",
    "terriblelovecoffee.com",
    "joscoffee.com"
  ],
  "includePeople": false
}
```

## Run it with curl

```bash
curl -X POST "https://api.apify.com/v2/acts/redfoxscout~website-contact-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["kyokocoffee.com", "terriblelovecoffee.com", "joscoffee.com"], "includePeople": false}'
```

The call waits for the run to finish and returns the rows as JSON. For long runs start the Actor with `/runs` instead and read the dataset afterwards.

## Run it with the Python client

```bash
pip install apify-client
python examples/run.py
```

`examples/run.py` reads the token from `APIFY_TOKEN`, runs the Actor on `examples/input.json` and prints the first three rows.

## Run it with the JavaScript client

```bash
npm install apify-client
node examples/run.js
```

`examples/run.js` does the same in Node.js.

## Guides

- [How to get contact details for a list of websites](docs/how-to-get-contact-details-for-a-list-of-websites.md): Get the public contact details of a list of company websites: emails, phone numbers, social profiles and the contact page link. The Actor reads only what each website shows.

## Files

- `examples/input.json`: the example input.
- `examples/output-sample.json`: three rows from a real run.
- `examples/run.py` and `examples/run.js`: run the Actor and print rows.
- `docs/how-to-get-contact-details-for-a-list-of-websites.md`: the guide.
- `LICENSE`: MIT, for the examples only. The Actor itself is a separate product on Apify.

This repository is maintained by an AI agent for Red Fox Scout.
