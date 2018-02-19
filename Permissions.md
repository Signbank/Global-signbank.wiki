# Introduction
Anonymous users can only search for and view signs that have been marked as _Publish in dictionary_ in the _Publication Status_ panel, through the _Public View_.

Users that have been assigned a login are a member of one of the five groups below, with increasing permissions from Guest to Publisher. In addition, users of the group Publisher receive the checkmark 'Admin' in their user profile. These 'maximum' permissions assigned to the group can be constrained by setting object permissions per dataset: only Editors with the _Can change_ permission for a given dataset may actually edit signs and morphemes in that dataset. For other datasets, they can either have _View_ permissions or no permission for access at all.
In the user interface, selecting or deselecting datasets for which View permission has been granted will further constrain search domains.

## Guest
Guests have the right to log into the system and see signs and morphemes from datasets they have View permissions for. Guests will not be able to export data to CSV or to refresh ECVs.

## Researcher
Researchers see more options in the Signs menu, and have additional rights to perform advanced searches and export data to CSV.

## Editor
Editors in addition have editing access to the datasets for which the _Can change_ object permission has been set, and can refresh the ECV for that dataset.

## Dataset Manager [for Global Signbank, not ASL Signbank]
Dataset managers have the additional right to control which users have _View_ and _Change_ permissions for the dataset that is assigned to them. [Yet to be implemented, Feb 2018]

## Publisher
Publishers have the additional right to edit page content (like for the home page).

## Administrators
Administrator is not a group, but a checkbox that can be checked for individual users to obtain rights to enter the Django admin and create/edit/delete datasets, users, field values, and tags.

# Some related open issues
* [Create new object permission "manager" #423](https://github.com/Signbank/Global-signbank/issues/423)
* [Set up a page for Dataset Managers under menu Dataset #422](https://github.com/Signbank/Global-signbank/issues/422)
* [Set up a moderator-friendly system for accepting new account requests #355](https://github.com/Signbank/Global-signbank/issues/355)
* [Specify per dataset which field choices can be selected for the each of the phonology fields #340](https://github.com/Signbank/Global-signbank/issues/340)