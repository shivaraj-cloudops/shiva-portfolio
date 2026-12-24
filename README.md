# React Portfolio and Node.js API — Historical Reference

**React · Express · MySQL · JavaScript**

This historical project includes a React portfolio frontend and separate Express API for contact forms and user-access modules. It is distinct from the maintained portfolio in the active account's `final` repository.

| Path | Purpose |
| --- | --- |
| [Shivaraj-porfolio/my-portfolio](Shivaraj-porfolio/my-portfolio) | React frontend and components |
| [Shivaraj-porfolio/PortfolioAPis](Shivaraj-porfolio/PortfolioAPis) | Express server, routes, service layer and database access |
| [API environment template](Shivaraj-porfolio/PortfolioAPis/.env.example) | Configuration keys only |

## Local evaluation

Configure a disposable local database and new local credentials; do not reuse old configuration. Copy the API's `.env.example` to an untracked `.env`, set the database and application variables, and review dependency compatibility.

The frontend and API have their own package files and `npm start` scripts. Use an isolated compatible Node.js environment and review the API route configuration and frontend endpoints before running. Database schema setup and end-to-end validation remain unverified.

This is an archival project, not a production claim. Rotate any real historic exposed settings. The current checkout no longer includes the original local environment file, but this does not erase Git history.

Restored public fork of [the former account](https://github.com/shivarajkonnur45/shiva-portfolio). Original history and contributors remain intact.
