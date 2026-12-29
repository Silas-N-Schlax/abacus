# Abacus

A North Carolina sales and use tax helper for food trucks, with the tax split by county.

> **Early development.** The app is only a starter page so far. None of the tax features
> below work yet, so please don't use it for a real filing.

## The problem

A food truck can sell in several counties in one month, and each county has its own rate.
At filing time, someone has to work out which sales belong to which county and which line of
the state's forms they go on.

## The plan

Abacus will take your Square sales report and work out the numbers for the NC Department of
Revenue's (NCDOR) Form E-500 and its county schedule, Form E-536. You'll copy them into
NCDOR's online filing yourself.

- Upload a Square report, or enter county sales by hand
- See the tax for each county and each form line, with a check that the two forms agree
- Get a warning about local prepared-meals taxes, which are filed separately

Everything will run in your browser, so your sales data won't leave your computer. The
[roadmap](dev_notes/ROADMAP.md) has the details.

Abacus does math and formatting. It isn't a tax service, and it won't file anything for you.

## Run it locally

```sh
npm install
npm run dev
```

`npm test` runs the tests, `npm run lint` checks the code and `npm run build` makes a
production build.

## License

[MIT](LICENSE)
