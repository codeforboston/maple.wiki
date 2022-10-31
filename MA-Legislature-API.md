The MA Legislature makes bills, committee information, and legislator information available through an API on its site. We scrape that API on the backend and sync the data to our application database in Firestore.

- [MA Legislature API][swagger]
- [Our client][mal code]

[swagger]: https://malegislature.gov/api/swagger/index.html?url=/api/swagger/v1/swagger.json#/
[mal code]: https://github.com/alexjball/maple/blob/main/functions/src/malegislature.ts#L1