This list contains issues (bugs/features) related to Smack integration in Buxton.

* Disallow set_label in user layers. Details: The UID==0 check in set_label, and set_label in general, only makes sense for system layers, since clients with arbitrary UIDs will be writing to the layers and unprivileged clients cannot set Smack labels. In other words, unprivileged clients can run "create_group" but not "set_label".

   * Target: v1

* Need to think of a race-free way to properly check capabilities of clients, instead of checking UID==0.

   * Target: v2
   * Priority: low

* Add API for create_group. Details: This API is equivalent to set_label, but without any label argument, just the group argument. The client label is used for the group label. Privileged clients can only create groups in system layers, and unprivileged clients only in their user layer.

   * Target: v1

* Add API for unset_label. Details: Useful for packages that want to leave behind "owned" keys upon uninstall, so they "disown" the keys by unsetting the label on these keys, and buxton will assign a new floor ("_") label for each respective key. This behavior aligns with Smack's treating of files without labels as having an implicit floor label.

   * Target: v1

* Add a transmute option for groups. Details: It may be useful for clients to set values for keys and have the key labels inherited from the group label. This would be implemented as an optional flag for a group set during group creation. This idea is equivalent to Smack's "transmuting" directory feature. Full support requires that Buxton understand the "t" flag in Smack rules. We need a list of use cases, too.

   * Target: v2

* Correct Smack checks for get_value. Details: We need to check for read access on a group before checking read access for the key.

   * Target: v1
   * Status: in progress (owner: Patrick)

* Correct Smack checks for set_value. Details: Mostly complete, but need to first check write access on the key's group before proceeding with further Smack checks. The check for the group's existence happens at the same time. If setting a new key, no further Smack checks are needed.

   * Target: v1
   * Status: in progress (owner: Patrick)

* Clean up logic in direct_get_value to avoid multiple Smack checks for the target layer. Details: Simplify code in buxton_direct_get_value() so that we don't need a final buxton_direct_get_value_for_layer() call on the return; we can instead cache the BuxtonData (variable "d") in a separate variable when required, and return it if it's non-NULL, else false.

   * Target: would be nice for v1
   * Priority: low

* Smack support for notifications. Details: Might not be needed after all, because individual notifications call get_value... Need to verify and validate.

   * Target: if relevant, v1

* Smack support for list keys. Details: Check read access for groups within the given layer, and return a new array containing only the keys within readable groups.

   * Target: v1

* Adding a root requirement for setting extended attributes to allow more Smack testing in make check. Details: Not needed in v1, maybe not at all, as long as we cover all Smack rule combinations we care about. Also, this is problematic to support on non-Smack-enabled systems. This feature will also be useful for testing other types of clients, e.g. those that connect to bt-daemon via IP sockets, etc.

   * Target: v2 minimum

* Add more coverage tests to test/check_smack.c. Details: The big gaps are the inotify test for test/test.load2 and more tests that exercise the rules with "_" subject, and possibly a "User" subject so that the test suite can be run as an unprivileged user in Tizen 3.0.

   * Target: v1

* Add get_label API. Details: Group labels should be world-readable, so no Smack checks needed there. For labels on keys, we check for read access on the key's group label.

   * Target: v1, might slip, since we haven't drafted use cases yet
   * Priority: low