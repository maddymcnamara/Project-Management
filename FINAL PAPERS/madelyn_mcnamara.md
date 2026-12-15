# ATP Match Predictor: Managing an Open-Source Tennis Analytics Platform

Madelyn McNamara | Fall 2026 | IS 340 | https://github.com/maddymcnamara

## Introduction

Tennis can be difficult to predict. A higher-ranked player is not guaranteed to win because court surface, recent performance, injuries, and the strength of previous opponents can all influence the outcome. Although historical tennis data is widely available, analyzing it requires technical skills that many fans and students may not have. I chose this project to make match data more accessible and help people learn how sports analytics can be used responsibly.

The ATP Match Predictor is a proposed open-source platform that would allow users to select two professional men’s tennis players, choose a court surface, and receive estimated win probabilities. A Python prototype already exists, but my larger goal is to build a platform that a community can maintain and improve together. The public website, repository, and contributor community are planned features rather than completed parts of the project.

This report explains how I would manage the platform as it develops. I apply three principles from the course: working open, workflow process mapping and technical debt management. Together, they provide a structure for transparent communication, staged development and long-term maintenance. The technical prototype demonstrates one possible use of the project, but effective project management is just as important to the platform’s success as prediction accuracy.

## Project Motivation and Vision

I chose this project because it connects sports and data science in a way that is easy to understand. A tennis match gives users a concrete question to explore, and a platform can help them see how a prediction changes when assumptions or conditions change. For example, a user could compare the same two players on clay and grass and see why their estimated chances differ. That approach could make the project useful to both tennis fans and students learning to evaluate data.

The initial audience would include tennis fans, data science students, and people interested in sports analytics. Fans could explore matchups without writing code, while students could examine the project’s data preparation and evaluation methods. Developers and researchers could contribute improvements to the model or the presentation of results. To keep the amount of data and maintenance manageable, the initial release would focus exclusively on ATP singles matches.

The main features would include a simple matchup tool, historical player information, and an explanation of each prediction and its limitations. The basic tool would remain free, and users would not need an account to compare players. The platform would not operate as a betting service or suggest that a probability guarantees an outcome. These boundaries would help keep future development focused on the original educational purpose.

## Technical Vision and Implementation

The existing Python prototype uses 25,362 ATP matches from October 2012 through April 2023. It considers historical rankings, match results, court surfaces, and other features to estimate each player’s chance of winning. One method is Elo, a rating system that adjusts a competitor’s rating based on previous results and the strength of their opponents (Elo, 1978). The prototype combines these ratings with other match-related features to generate predictions. It was trained on earlier matches and evaluated on later matches to reduce the risk of using future information in historical predictions.

The saved test results provide a baseline for future development rather than proof that the platform is ready for public use. Across 3,384 held-out matches with usable market odds, ATP rankings achieved 63.8% accuracy, surface-specific Elo achieved 64.8%, and the combined model achieved 65.8%. The betting market achieved 68.2%. Although the prediction models improved upon rankings, they did not outperform the market. I would use the ranking baseline as a starting point for evaluating future improvements.

![Figure 1](ATP_Figure_1.png)

**Figure 1.** Prediction accuracy on historical test matches. Source: existing ATP Match Predictor prototype outputs.

For the proposed website, I would separate the user interface from the prediction code. Users would choose two players and a court surface, and the Python model would calculate their estimated chances of winning. The results page would display both probabilities, the date of the last successful data update, and a brief explanation of the factors considered by the model. I would postpone accounts, social features, and a mobile application until the platform had reliable data and demonstrated user demand. Keeping the first release simple would also make the project easier for new contributors to understand.

## Community Building and Engagement

The first course principle is working open. Publishing code alone does not create an open community; people need clear communication, usable documentation and a way to participate. Fogel (2005) describes these elements as essential to successful open-source projects. Once the data and code permissions are confirmed, I would use a public GitHub repository for source code, documentation, issues and development discussions. This would give community members a shared record of decisions and reduce the risk that project knowledge remains with one person.

The repository would include a README that explains the project, lists installation requirements and shows how to use the predictor. A contribution guide would explain issue reporting, feature proposals and pull-request procedures. The existing prototype already includes a contribution guide and an MIT license, so these materials can provide a starting point. Before publication, I would confirm that the code is eligible for release under the MIT license and separately verify permission to redistribute the dataset. If redistribution is prohibited, the repository would provide instructions for obtaining an authorized copy rather than publishing restricted data.

Participation should not be limited to people who write code. A developer might improve the model, but a tennis fan could notice an incorrect player name, and a beginner could test installation instructions or clarify the documentation. GitHub’s open-source community guidance emphasizes accessible instructions and clearly identified beginner tasks (GitHub, n.d.). I would apply that advice with labels such as documentation, data quality and good first issue. Low-code and non-code work would be especially important in the early project because it can improve quality without requiring machine-learning expertise.

I would begin by contacting students interested in data science and members of tennis communities. I would ask a small group of early users whether the results are understandable, whether the interface is easy to use and what information they want to see. GitHub Discussions and structured issue forms would give feedback a public, searchable record instead of relying on private messages. A monthly summary would highlight completed work, upcoming priorities and decisions that need community input. This would keep people informed without requiring them to follow every discussion.

As project manager, I would initially set priorities and review proposed changes. As contributors gained experience, I could invite them to maintain areas such as data, documentation or the website. Major decisions would remain open to review, with maintainers explaining why a proposal was accepted, postponed or rejected. A code of conduct would establish expectations for respectful participation. Clear and consistent decisions are especially important when contributors disagree about a model or feature: disagreement is useful when the discussion stays focused on evidence and project goals.

## Project Management

The second course principle is workflow process mapping. I would organize development around four recurring stages: define, design, development and production. Each major release would pass through the same cycle, and feedback from production would help shape the next round of work. This structure makes responsibilities clear without assuming that every project will follow one fixed, linear path. Unexpected findings can be addressed by returning to an earlier stage before they create wider problems.

![Figure 2](ATP_Figure_2.png)

**Figure 2.** Proposed development workflow and feedback cycle.

In the define stage, the team would identify the user need, project scope and a measurable outcome. For example, if users struggle to compare matchups, the goal might be to create a matchup page that can be used without any programming knowledge. The design stage would define the layout, required information and changes to the prediction code. A basic mockup could be shared before development begins, giving the community a chance to identify misunderstandings while changes are still inexpensive.

During development, contributors would work in separate branches and link each change to an issue describing the task and expected outcome. Pull requests would allow maintainers to review code, tests and documentation before a merge. Automated checks would verify that existing functionality still works. In production, the team would release the update, summarize changes and collect feedback. If a serious problem arose, maintainers could roll back to the previous stable version while they investigate the cause.

A GitHub project board would show work in Backlog, Ready, In Progress, Review and Done columns. Large goals would be divided into smaller issues with clear dependencies. Updating the historical dataset, for example, would include confirming permission to use the data, format checks, record cleaning, validation and documentation. Breaking the work into parts would help volunteers choose suitable tasks and would make delays easier to identify before they affect a planned release.

Because the project would initially rely on a small group of volunteers, I would avoid unnecessary management roles and frequent meetings. A short weekly written update would allow contributors to share their progress and identify problems. I would prioritize issues based on user impact, effort, and importance to the next release. For example, a bug affecting prediction accuracy would take priority over a visual improvement. Contributors could choose tasks that fit their schedules, and maintainers could reassign unfinished work when necessary.

## Practical Applications and Challenges

One practical use of the platform is comparing the same matchup across surfaces. The existing prototype estimated Carlos Alcaraz’s probability of beating Novak Djokovic at 45.1% on hard courts, 49.8% on clay and 36.7% on grass. This is the kind of comparison users could explore, but the values are historical estimates based on data ending in April 2023. They should not be presented as current forecasts or attached to a specific future match. The results page would state the data date and explain that no probability guarantees a winner.

The third course principle is technical debt management. Fowler (n.d.) describes technical debt as the additional effort that can result from earlier design decisions. Maintaining several prediction models could create unnecessary technical debt in this project. The combined model achieved 65.8% accuracy, while logistic regression performed slightly better. Before adding another algorithm, I would evaluate whether a simpler model could maintain comparable accuracy while requiring less code and maintenance. This would allow contributors to spend more time improving the platform instead of maintaining unnecessary complexity.

Keeping data current would be another maintenance challenge. The existing dataset is suitable for historical evaluation, but a public platform would need an authorized and reliable source of new match results. I would establish checks for missing values, duplicate matches, inconsistent player names, and changes in the data format. Although automation could reduce routine work, maintainers would still need to review errors. If an update failed validation, the system would stop the update, notify a maintainer, and continue displaying the date of the last successful update.

Each development cycle would reserve time for maintenance. This would include fixing known defects, updating dependencies and improving documentation rather than adding only new features. The prototype already has automated tests that could be expanded when features change. I would also record the data version and model settings used by each release. That information would make it easier to reproduce results and determine whether an improvement came from a real change or only from a different dataset or configuration.

Community growth could also create management problems. A large volume of feature requests may become difficult for a small team to handle, and contributors may pause when school or work becomes busy. I would maintain a realistic backlog, document features that are outside the current scope and ensure that more than one maintainer understood important parts of the project. I would also limit infrastructure and avoid collecting personal information for the basic tool. These choices would reduce both hosting costs and organizational burden.

## Future Development

The roadmap would focus on three areas: product development, technology, and community growth. These areas are connected, but they would not need to advance at the same pace. For example, launching a website before establishing a reliable data source could leave users with outdated predictions. I would therefore prioritize the work needed to support each release before expanding the project. The proposed milestones would guide development without committing volunteers to rigid launch dates.

During the first three months, I would prepare the prototype for open development. The work would include confirming dataset permissions, documenting reproduction steps, expanding automated tests and identifying an authorized update process. The community goal would be to recruit a few early contributors and collect feedback on the documentation. This stage would be complete when someone unfamiliar with the project could follow the instructions and reproduce the historical evaluation successfully.

Between months three and six, the team would build a simple web interface where users could select players and view predictions. Early users would test the interface and recommend changes before the team added more features. During this period, I would also establish a regular schedule for updating match data and testing software changes before publishing them. Between six months and one year, the focus would shift toward improving the platform based on user feedback and expanding the maintainer team. Additional features, such as women’s tennis or more detailed player statistics, would depend on data availability and contributor interest.

**Table 1.** Proposed development roadmap for the ATP Match Predictor.

| Timeline | Product | Technology | Community |
| --- | --- | --- | --- |
| 0–3 months | Prepare prototype | Verify data permissions; expand tests | Recruit early contributors |
| 3–6 months | Build web interface | Schedule data updates; test changes before release | Collect user feedback |
| 6–12 months | Improve features | Improve reliability | Expand maintainer team |

I would measure success across product development, technology, and community participation. User testing would help determine whether people could complete a matchup comparison and understand the results. Technical measures would include how recently the data had been updated, whether automated tests passed, and how the model performed against the ranking baseline. Community measures would include whether new contributors completed their first tasks, whether issues received useful responses, and whether multiple maintainers could support important parts of the project. Reviewing these measures regularly would help identify areas that needed improvement.

Long-term sustainability would depend on keeping the project manageable. Development could begin locally with open-source libraries, and a small hosting budget could support the website once it was ready. If costs increased, I would consider university support or donations while keeping the basic tool free. Maintainers would share responsibility for documentation, repository access, and release procedures so that the project could continue if I became unavailable. This approach would support gradual growth without relying on one person or a large budget.

## Conclusion

The ATP Match Predictor is an opportunity to make sports analytics more accessible while bringing people together around tennis and data science. The existing prototype shows that historical performance and court surface can provide information beyond rankings, but it is still only a starting point. The project’s larger purpose is to become a useful resource that other people can understand, contribute to and maintain.

Working open would support transparency and collaboration, workflow process mapping would organize development, and technical debt management would keep the platform from becoming unnecessarily difficult to maintain. Used together, these principles would guide the project from a historical prototype toward a sustainable open-source platform. Its success would depend not only on prediction quality, but also on clear documentation, an active community and the ability to adapt to changing needs.

## References

Elo, A. E. (1978). The rating of chessplayers, past and present. Arco Publishing.

Fogel, K. (2005). Producing open source software: How to run a successful free software project. O’Reilly Media. https://producingoss.com/

Fowler, M. (n.d.). Technical debt. https://martinfowler.com/bliki/TechnicalDebt.html

GitHub. (n.d.). Building welcoming communities. Open Source Guides. https://opensource.guide/building-community/

OpenAI. (2026). ChatGPT [Large language model]. https://chatgpt.com/

## AI Use Disclosure

Generative AI (OpenAI, 2026) was used to assist with drafting, organizing, and revising this report based on the project materials, presentation notes, and assignment instructions. Example prompts included: “Can you proofread my report” and “I have a completed project for the tennis prediction but I don’t want it to be the center focus. Can you change different sentence phrasing to be more focused on the management side rather than the actual project.” AI also assisted with formatting and the proposed roadmap.


