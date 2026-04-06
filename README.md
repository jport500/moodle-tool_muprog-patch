# moodle-tool_muprog-patch

A small patch against Moodle's `tool_muprog` (program management) plugin that
gates credit-item program completion on CE framework **proration** and
**category compliance**, in addition to the raw required-credits total.

This is a companion to [`moodle-tool_mutrain`](https://github.com/jport500/moodle-tool_mutrain),
which adds rolling-window tracking, category rules, and mid-cycle proration
on top of `tool_mutrain`. Without this patch, `tool_muprog` would mark a
credit item complete as soon as `credits >= requiredcredits`, ignoring those
two extra constraints.

## What it changes

One line in `public/admin/tool/muprog/classes/local/allocation.php`, inside
the SQL that decides whether a credit-framework item has been satisfied for
an allocation:

```sql
-- before:
JOIN {tool_mutrain_credit} mcr ON mcr.frameworkid = pi.creditframeworkid
     AND mcr.userid = pa.userid
     AND tfr.requiredcredits <= mcr.credits

-- after:
JOIN {tool_mutrain_credit} mcr ON mcr.frameworkid = pi.creditframeworkid
     AND mcr.userid = pa.userid
     AND COALESCE(mcr.proratedcredits, tfr.requiredcredits) <= mcr.credits
     AND mcr.categorycompliant = 1
```

Effect:

- `COALESCE(mcr.proratedcredits, tfr.requiredcredits)` — honor the per-user
  prorated requirement (set by `tool_mutrain` when `proratejoins` is on and
  the user joined mid-cycle) instead of always using the full framework
  requirement.
- `AND mcr.categorycompliant = 1` — require that the user has also met every
  category minimum defined on the framework, not just the total.

## Applying the patch

From the root of your Moodle checkout:

```sh
git apply /path/to/0001-gate-credit-item-completion.patch
```

Or with `patch(1)`:

```sh
patch -p1 < /path/to/0001-gate-credit-item-completion.patch
```

## Requires

- A Moodle tree that includes `tool_muprog`.
- [`moodle-tool_mutrain`](https://github.com/jport500/moodle-tool_mutrain)
  installed and upgraded, so that `tool_mutrain_credit.proratedcredits` and
  `tool_mutrain_credit.categorycompliant` columns exist.
