# QuadTune

A demo dashboard for troubleshooting slow queries in SQL Server, PostgreSQL, MySQL and MongoDB.

## What works
- Sample monitoring view with **simulated** metrics and test results
- Rule-based query checks and candidate indexes, run in your browser
- Example collector queries for each database

It does not connect to a database. Have a DBA review any suggestion and test it on a non-production copy.

## Run it
Download the folder and open `index.html` in a browser.

To host it with GitHub Pages: repository **Settings > Pages > Deploy from a branch**, then choose `main` and `/ (root)`.

## Roadmap
- [ ] Live collectors
- [ ] Execution plan analysis
- [ ] User sign-in and secure credential handling
- [ ] Tests for the analyzer rules

## Contributing
Open an issue to report a problem or suggest a rule, or send a pull request. Never include passwords or private data.

## License
MIT. See [LICENSE](LICENSE).
