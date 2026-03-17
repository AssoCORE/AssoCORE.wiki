Our projet use the [convco](https://convco.github.io/) norme convco for the commit name and branch name.

Our project follows an Agile methodology.

To add a feature, you need to define its scope, which include: its epic (the feature as a whole; for example, everything linked to the account is in the "Account" epic); its stories (each part of a different feature, in case of an "Account" epic, this include the ability to modify users data) and each task (adding or removing a data for the ability to modify data).
Once that is done, you need to create an epic branch (or base yourself of an existing one), create the related story branches and then the task branches.

After the task/story has been fully implemented, every branch must be updated before creating a pull request towards the related story/epic, a person member of the project must review it. Once it has been approved by enough members and the checks have passed, it can be merge.
To merge an epic towards the main, the same system must be followed, except it must be approved by 3 members instead.
The last person with a commit on a branch cannot merge said branch into another one.