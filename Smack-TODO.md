This list contains _most_ of the remaining issues related to Smack integration in Buxton. These need to be fixed before 1.0.

* Remove "label" field from BuxtonData and treat it as a separate item in the array. Details: The way we are currently handling labels internally in Buxton is really hairy. We should refactor this so that BuxtonDatas do not contain the "label" field, since most clients will/should not care about labels (only privileged clients should care about them, and these won't be common).

   * Priority: low

* Add API for set_label separate from set_value (unset will work the same as both must be removed at the same time). Details: Need to separate because set_label does not require access checks. Instead it requires a UID and/or CAP_MAC_OVERRIDE/ADMIN check on the client (for system layers), and no checks at all for user layers. More specifically, set_label for user layers will ignore the label value and instead a group/key will be created with the client's label. This is appropriate because (a) the client is likely unprivileged, and (b) unprivileged clients don't care about Smack labels. It might be smart to implement a "create-group" buxtonctl subcommand that accepts an optional label that privileged clients can pass.

   * There would be a race in checking CAP_MAC_\*, so for now set_label will check for UID==0. Also, most services running with UID 0 will have CAP_MAC_\*, and most non-root services will not, so the UID==0 check will provide most coverage. Need to think of a race-free way to properly check capabilities of clients. For user layers, there will be no UID check.

* Add API for unset_label. Details: Useful for packages that want to leave behind "owned" keys upon uninstall, so they "disown" the keys by unsetting the label on these keys, and buxton will assign a new label for each key, inherited from their respective group labels.

   * IIUC, Smack treats unlabeled files as having floor ("_") access implicitly. Perhaps buxton should align with Smack here.

* ~~Correct Smack checks for create group. Details: See above discussion for set_label; "create group" is synonymous with set_label from the client's POV, so the same checks apply/do not apply.~~ (Covered by set_label API item)

* Correct Smack checks for set_value. Details: Mostly complete, but need to first check write access on the key's group before proceeding with further Smack checks. As a side effect, the check will also enforce the group-must-exist-before-the-key rule :) We also need feedback from the Smack team about whether "transmute" should be the default behavior for Buxton, or not. Some use cases that William and I discussed sound like transmute would make maintenance easier, but it's more complex and there might be more gotchas involved (also, the Smack hash table would need to include the "t" flag, etc.). We can use some clarification on expected use cases for "transmute" as it could apply to Buxton groups, whether it makes sense for Buxton, etc.

   * For now, I think it's best to not make "transmute" the default. Perhaps it would make sense to support a transmute option in system layers, we need a list of use cases first.

* Clean up logic in direct_get_value to avoid multiple Smack checks for the target layer. Details: Simplify code in buxton_direct_get_value() so that we don't need a final buxton_direct_get_value_for_layer() call on the return; we can instead cache the BuxtonData (variable "d") in a separate variable when required, and return it if it's non-NULL, else false.

   * Priority: low

* Smack support for notifications. Details: Might not be needed after all, because individual notifications call get_value... Need to verify and validate.

* Smack support for list keys (by group, layer and all, also be able to display their associated labels). Details: Simple read checks for keys in a group, or keys in groups in layers. Might need some adjustment with the way BuxtonArrays are handled by the daemon, backend, etc. (copying parts of the array, maybe?).

* ~~Adding a root requirement for setting extended attributes to allow more Smack testing in make check. Details: Not needed in v1, maybe not at all, as long as we cover all Smack rule combinations we care about. Also, this is problematic to support on non-Smack-enabled systems.~~ (Not needed for 1.0)

* Add more coverage tests to test/check_smack.c. The big gaps are the inotify test for test/test.load2 and more tests that exercise the rules with "_" subject, and possibly a "User" subject so that the test suite can be run as an unprivileged user in Tizen 3.0.