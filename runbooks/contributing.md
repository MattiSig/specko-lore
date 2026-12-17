# Contribute to Specko Lore

From a clean clone of the CLI, inspect specko.yml, build the CLI and run specko init. Confirm specko read lore/specs/projects.md returns the project contract.

1. Choose an affected requirement. Update its behavior and verification together. For a new decision explain the alternatives and trade-offs.
2. Review git -C "$(specko path --source lore)" diff and status. Never include secrets or customer data.
3. For maintainers, commit code first, then run specko checkpoint -m "Describe the behavior" and specko sync on the appropriate branch. For contributors without write access, submit a pull request from a fork of this lore repository.
4. Verify specko show HEAD specs/projects.md on a bound checkout. Search works on live files even before the next checkpoint.

If histories diverge, stop and inspect both knowledge tips. Merge in the companion and resolve the conflicting statements with the author. Abort the in-progress merge there if necessary. Preserve unsynced work before replacing a checkout.
