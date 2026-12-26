moodle-housekeeping
===================

This repository holds the housekeeping configuration for the Moodle plugin repositories of the GitHub organization [ssystems-de](https://github.com/ssystems-de).

It describes how a plugin repository of this organization should look like: its GitHub settings as well as the content which every plugin repository has in common. The repositories are compared against this configuration regularly and deviations are reported.


Files
-----

| File | Purpose |
|---|---|
| `housekeeping.yml` | The target state of the plugin repositories: repository settings, topics, GitHub Actions settings, security settings, rulesets for branches and tags, access, webhooks, issue labels and content rules. |
| `templates/README.md` | The template which the README.md of every plugin follows. |
| `templates/UPGRADE.md` | The template which the UPGRADE.md of every plugin follows. |
| `templates/SECURITY.md` | The template which the SECURITY.md of every plugin follows. |
| `templates/CHANGES.md` | The template which the CHANGES.md of every plugin follows. |


How it is used
--------------

The checks themselves do not live in this repository. They are provided as reusable workflows in [moodle-an-hochschulen/moodle-workflows](https://github.com/moodle-an-hochschulen/moodle-workflows) and read their rules from this repository:

* Every plugin repository checks its own content by calling the moodle-housekeeper workflow. A repository is under housekeeping as soon as it contains the file `.github/workflows/moodle-housekeeper.yml`.
* The content is checked on the default branch and on the release branches of a repository. Which release branches these are is not defined here, but for all organizations in moodle-an-hochschulen/moodle-workflows.
* The settings of the public repositories are checked centrally from this repository by the moodle-janitor workflow. This central check also covers every public repository which carries the topic `moodle-plugin` but does not contain the workflow file yet, and reports the missing file.


Rules for the configuration
---------------------------

* The configuration only distinguishes between public and private repositories and, in its variants, between repositories with and without a topic.
* It does not contain exceptions for single repositories.
* It does not contain names of private repositories, as this repository is public.


Relation to moodle-an-hochschulen
---------------------------------

This configuration started as a copy of [moodle-an-hochschulen/moodle-housekeeping](https://github.com/moodle-an-hochschulen/moodle-housekeeping), but it is self-contained and does not inherit anything from there.

The main difference: The plugin repositories of this organization are mirrors. The code is developed in GitLab and published to GitHub by a pipeline. Fixes to the content of a repository therefore have to be made in GitLab, and the rulesets only allow the publishing user and the repository admins to write to the mirrored branches and tags.

A plugin repository which carries the topic `wip` is the exception: It is still developed on GitHub and has not been moved to GitLab yet. Its team may have the admin role and is thereby able to merge pull requests into the protected branches, while teams must not have a higher role than triage in the mirrors. Its housekeeper workflow checks it as strictly as every other repository, but what the moodle-janitor workflow finds about this workflow is only shown in the report and does not let the central check fail. As soon as the repository becomes a mirror, remove the topic and lower the role of the team. This has to happen before the first release at the latest: The topic `wip` is only allowed as long as the repository does not have any release tag.
