# Deployment process
1. Commit into Feature Branch -> CI without deployment
2. Merge into master ->  CI + CD to Dev
3. Nightly build at 3.00 am on Dev 
 -> Create BOM
 -> Updated Maven version with current date
 -> Deploy to Staging
4. Full CI on Staging (including non functional tests) -> CD to Prod

_CI (tests included contract tests)_