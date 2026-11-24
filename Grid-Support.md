# Grid Support

Several worlds run Halcyon, each with its own needs. These are the rules this copy follows so that a change for one doesn't break another.

## Existing content keeps working

- Every change is checked for whether it could break content worlds already have. If it could, we avoid or soften the break.
- If a break can't be avoided, the release notes say so, and it counts as a reason for a major release.
- Network messages and stored data are extended in ways older parts still understand.
- New viewer features (see the [Roadmap](Roadmap)) are added alongside the old ones. Old settings keep working: for example, regions keep their Windlight environments when environment settings (EEP) arrive.

## One world's special features

We don't add code that serves only one world. If your world needs something special, keep it in your own fork. Some InWorldz-specific code is long part of Halcyon and stays, because removing it would break existing content.

## Backups

Every feature must survive OAR and IAR export, so a world can always carry its regions and inventories with it.
