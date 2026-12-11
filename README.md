# tsccode/.github

Org-wide defaults for tsccode repositories. GitHub uses a file here for every repo in the org that has no file of that type of its own, and it requires this repo to be public.

## Issue templates

`.github/ISSUE_TEMPLATE/` holds the Feature, Bug and Task forms. Each sets the issue's Type, and their sections are those of the `tsc-issue` skill in [tsc-devtools](https://github.com/tsccode/tsc-devtools/tree/main/skills/tsc-issue): Why · Before and after · What · Depends on · Done when · Open questions · Source, with Reproduce and Root cause for a bug. Change the two together.

A repo with its own `.github/ISSUE_TEMPLATE/` folder sees none of these, because GitHub does not merge the two sets. On 2026-12-11 that was tsc-transform (`claude-fix.md`, which its fix runner parses), tsc-support and tbi-support.

No field is marked required. GitHub's form schema documents `required` as "Only for public repositories" ([syntax for GitHub's form schema](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema)), and every repo these forms reach is private, so grooming is what catches an empty Why. The forms set no labels and add no project, since a label a form sets must exist in every repo that uses it and `projects:` needs the filer to have write access. Priority, Effort, the project and Version Target are set while the issue is groomed.
