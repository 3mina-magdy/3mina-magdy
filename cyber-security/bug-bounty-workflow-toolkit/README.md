[Mina Magdy](https://github.com/3mina-magdy) / Cyber Security

# Bug Bounty Workflow Toolkit

**Introduction to Cyber Security** · Presented by Mina Magdy Thapet and Youssef Micheal Saad

[Project presentation](https://bug-bounty-workflow-toolkit.deed.page/#overview) · [Back to the portfolio](https://github.com/3mina-magdy/3mina-magdy#cyber-security)

A lab finding can appear in a database, on a dashboard, and in a report. The toolkit brings these views together in a single Python application. This case study follows the review process and looks at two places where the results can diverge.

## Following a finding through review

| Stage | What the reviewer sees | How it works |
| --- | --- | --- |
| Record | A title, description, impact, and severity | SQLite stores the finding with its creation time, update time, and an initial status of `new`. |
| Review | A searchable list and counts for new, verified, and reported findings | The Flask dashboard reads the stored records. Reviewers can mark a finding as verified or reported. |
| Document | A Markdown report with supporting evidence and remediation notes | The report generator includes a CVSS 3.1 score based on the supplied metrics. |

## What the lab revealed

**Markdown succeeded while HTML failed.** In the local evaluation, only the Markdown report was usable. The application writes that file first. If the HTML step fails, it can still return both filenames. A reviewer who sees two paths could reasonably expect two usable files.

A useful acceptance test is to open each output independently and check that its title, status, and contents match the selected record.

**Scores need a consistency check, too.** The dashboard displays the score saved in SQLite. The report calculates its own score and uses defaults for missing metrics. Comparing both views of a single record would help catch discrepancies before a report is shared.

## Evaluation scope

The course presentation describes 14 functional checks and an isolated local lab. It uses demonstration data for the dashboard screenshots. This portfolio entry includes documentation only.
