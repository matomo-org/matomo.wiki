Our goal is to triage all issues in issue trackers in the matomo-org organization. 

## Finding issues to triage

 We look at the following issues:

* [look at issues with no milestones](https://github.com/piwik/piwik/issues?q=is%3Aopen+is%3Aissue+no%3Amilestone)
* [PRs with no milestones](https://github.com/piwik/piwik/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+no%3Amilestone)
* [Issues without a type](https://github.com/piwik/piwik/issues?q=is%3Aopen+is%3Aissue+-label%3Atask+-label%3Aenhancement+-label%3Abug+-label:RFC)
* [Issues without a component](https://github.com/piwik/piwik/issues?q=is%3Aopen++-label%3A%22c%3A+Log+Analytics+%28import_logs.py%29%22+-label%3A%22c%3A+Marketplace%22+-label%3A%22c%3A+Performance%22+-label%3A%22c%3A+Platform%22+-label%3A%22c%3A+Plugins+Wishlist%22+-label%3A%22c%3A+Privacy%22+-label%3A%22c%3A+Security%22+-label%3A%22c%3A+UI+-+UX+%28AngularJS+twig+less%29%22+-label%3A%22c%3A+Website+piwik.org%22+-label%3A%22c%3A+Tests+%26+QA%22+-label%3A%22c%3A+Usability%22+-label%3A%22RFC%22)
* Issues across Matomo-org important repos (plugins, ...) that haven't been triaged yet (no labels)

## Triage an issue

To triage an issue, we go through the following steps:

* try to understand the issue and read the full description and comments
* if the issue can be closed, close it with the right label (`duplicate`, `invalid`, `answered`...) and write a comment explaining why (see saved replies below)
* comment to thank user for submitting the feature request/suggestion/bug report 
* comment to ask more details as needed: steps to reproduce, version numbers, use cases, examples...
* once it's clear what the issue is, add the right type label: `Bug`, `Enhancement`, `Task`...
* add one or more components, especially for `Enhancement` and `Task` issues
* add `Waiting for user feedback / Cannot reproduce yet` when we are waiting on the reporter to reply
* add `Help wanted` when the issue can be done by someone new to the project
* add `Regression` when it is a regression
* add `RFC` if it's a request for comment or a general discussion about an idea
* if the title is not clear, edit title for clarity

##  Assigning milestones and `Major` labels

Then product leads will go through these issues and assign a milestone, and possibly a `Major` label:

* [look at issues with no milestones](https://github.com/piwik/piwik/issues?q=is%3Aopen+is%3Aissue+no%3Amilestone)
* [PRs with no milestones](https://github.com/piwik/piwik/pulls?utf8=%E2%9C%93&q=is%3Apr+is%3Aopen+no%3Amilestone)

## Cleaning up the backlog

From time to time, we may go through the [Backlog](https://github.com/matomo-org/matomo/milestone/20)  and try to close issues that don't apply anymore, for example:

* a bug is not valid anymore (feature was removed, bug was fixed in the meantime...)
* issues we likely will never implement (too time consuming, not enough impact, too edge case...)



# Reusing saved replies

## bug, troubleshooting no data, check visits log, core:archive cron --> close issue

Thanks for creating the issue.

**Do you have logs registered in your Matomo (Piwik) database?** If your Matomo tracking code is properly installed, Matomo would record visits in your database. To check if you have logs in your database, go to Matomo > Visitors > Visits log, and select “today” in the calendar. If you see recent visitor information, it means that the visitor tracking is working, but maybe there is a problem with reports archiving.

**If you see visits in the Visits Log but not in the reports** then please check your archiving works correctly.
-> Please review our doc here: https://matomo.org/docs/setup-auto-archiving/

This should resolve your issue. Please check and if you have any issue let us know or re-open the issue.

## can be done as 3rd party plugin, but we won't fix it

Thanks for the suggestion! 
We won't implement this ourselves, but it could be done as a 3rd party custom plugin. 
Will now close this issue as won't fix. 

##  can't reproduce issue, ask everyone, add "Cant reproduce" tag 

