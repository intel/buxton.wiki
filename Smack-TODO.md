This list contains issues (bugs/features) related to Smack integration in Buxton.

* Remove "label" field from BuxtonData and treat it as a separate item in the array. Details: The way we are currently handling labels internally in Buxton is really hairy. We should refactor this so that BuxtonDatas do not contain the "label" field, since most clients will/should not care about labels (only privileged clients should care about them, and these won't be common).

   * Priority: low. Would be nice to include for v1, but not mandatory.

* Disallow set_label in user layers. Details: The UID==0 check in set_label, and set_label in general, only makes sense for system layers, since clients with arbitrary UIDs will be writing to the layers and unprivileged clients cannot set Smack labels. A create_group API should be added instead that is equivalent to set_label, but without any label argument, just the group argument.

   * Target: v1

* Need to think of a race-free way to properly check capabilities of clients, instead of checking UID==0.

   * Priority: low

* Add API for unset_label. Details: Useful for packages that want to leave behind "owned" keys upon uninstall, so they "disown" the keys by unsetting the label on these keys, and buxton will assign a new floor ("_") label for each respective key. This behavior aligns with Smack's treating of files without labels as having an implicit floor label.

   * Target: v1

* Add a transmute option for groups. Details: It may be useful for clients to set values for keys and have the key labels inherited from the group label. This would be implemented as an optional flag for a group set during group creation. This idea is equivalent to Smack's "transmuting" directory feature. Full support requires that Buxton understand the "t" flag in Smack rules. We need a list of use cases, too.

   * Target: v2

* Correct Smack checks for get_value. Details: We need to check for read access on a group before checking read access for the key.

   * Target: v1

* ~~Correct Smack checks for create group. Details: See above discussion for set_label; "create group" is synonymous with set_label from the client's POV, so the same checks apply/do not apply.~~ (Covered by set_label API item)

* Correct Smack checks for set_value. Details: Mostly complete, but need to first check write access on the key's group before proceeding with further Smack checks. The check for the group's existence happens at the same time.

   * Target: v1

* Clean up logic in direct_get_value to avoid multiple Smack checks for the target layer. Details: Simplify code in buxton_direct_get_value() so that we don't need a final buxton_direct_get_value_for_layer() call on the return; we can instead cache the BuxtonData (variable "d") in a separate variable when required, and return it if it's non-NULL, else false.

   * Priority: low

* Smack support for notifications. Details: Might not be needed after all, because individual notifications call get_value... Need to verify and validate.

* Smack support for list keys (by group, layer and all, also be able to display their associated labels). Details: Simple read checks for keys in a group, or keys in groups in layers. Might need some adjustment with the way BuxtonArrays are handled by the daemon, backend, etc. (copying parts of the array, maybe?).

   * Target: v1

* ~~Adding a root requirement for setting extended attributes to allow more Smack testing in make check. Details: Not needed in v1, maybe not at all, as long as we cover all Smack rule combinations we care about. Also, this is problematic to support on non-Smack-enabled systems.~~ (Not needed for 1.0)

* Add more coverage tests to test/check_smack.c. The big gaps are the inotify test for test/test.load2 and more tests that exercise the rules with "_" subject, and possibly a "User" subject so that the test suite can be run as an unprivileged user in Tizen 3.0.