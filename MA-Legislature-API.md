The MA Legislature makes bills, committee information, and legislator information available through an API on its site. We scrape that API on the backend and sync the data to our application database in Firestore.

- [MA Legislature API][swagger]
- [Our client][mal code]

You may see SSL errors about not being able to verify the connection to the MA Legislature API endpoint. This is due to a missing root certificate in the chain they distribute. You can safely ignore the error. [See this issue for more information][ssl].

[ssl]: https://github.com/codeforboston/maple/issues/646
[swagger]: https://malegislature.gov/api/swagger/index.html?url=/api/swagger/v1/swagger.json#/
[mal code]: https://github.com/alexjball/maple/blob/main/functions/src/malegislature.ts#L1