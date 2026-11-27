Finance Lab is a personal budgeting app with a Russian interface and whole-ruble amounts. Use this page to choose a starting point.

## Try Finance Lab

[Run the local demo](https://github.com/finance-lab-project/finance-lab#run-the-local-fixture) to explore a sample budget with disposable accounts. For a first walkthrough, open March 2027, change a category’s spending and save the month. The [Budget user journey](https://github.com/finance-lab-project/finance-lab/blob/main/docs/budget-v1-user-journey.md) explains how saved amounts feed the yearly review. The hosted instance serves one owner.

## Understand the architecture

The [implementation decision](https://github.com/finance-lab-project/finance-lab/blob/main/docs/implementation-approach.md) explains how Spring MVC, Thymeleaf and SQLite support the same monthly budget on a phone and a desktop. The [product scope](https://github.com/finance-lab-project/finance-lab/blob/main/docs/product-scope.md) describes the budgeting rules behind those choices.

## Follow a change to production

Find work on the [sprint board](https://github.com/orgs/finance-lab-project/projects/11/views/1). The [sprint workflow](https://github.com/finance-lab-project/finance-lab/blob/main/ops/agents/README.md) describes implementation, independent review and CI. The [weekly release procedure](https://github.com/finance-lab-project/finance-lab#releases) covers backup and deployment checks. See the [latest published release](https://github.com/finance-lab-project/finance-lab/releases/latest) for what is available today.