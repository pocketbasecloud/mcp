---
name: change-schema
description: Rename, retype or constrain PocketBase fields that already hold records without losing data, live or on a preview. Use when a collection with records needs a field renamed, its type changed (text to number, single to multi relation), made required or unique, or removed.
---

# Change a schema that already holds data

PocketBase refuses an in-place type change, and a removed field takes its data with it. Work in small, approved steps and prove each one with a count.

## 1. Read before planning

- `get_collection` for the collection: field ids, types, rules and indexes.
- `list_records` with `count: true` on the fields involved, so you know how many values each step must carry.
- `search_cloud_files` for the field names, to find the hooks and pages that use them.

## 2. Pick the path

| Change | Path |
|---|---|
| Rename | Send the field with its **id** under the new name in one `apply_collections` call, with every rule and index that names it rewritten in the same call. Never drop and re-add: that loses the data. |
| Type change | Expand and contract: add a new field with the new type, copy the values, prove the copy, remove the old field, then rename the new one by its id. |
| Make required | Add it optional, fill every record, then make it required. |
| Unique index | First find duplicates with `list_records`; the user decides how to settle them. Add the index alone. |
| Remove | `remove_fields` only after the user confirms the data can go; take a backup first. |

## 3. Where the values are copied decides whether they ship

- **On a preview:** records written there stay there. `ship_preview` takes files and migrations, never records. Copy the values in a `pb_migrations` file (`write_cloud_files`), so the copy runs again on live when the preview ships. A copy made with `write_records` on a preview would ship as a schema change with empty values and wipe live data.
- **Live, with the user's approval:** `write_records` with `mode: "upsert"` and each record's id is fine, in batches of at most 100, a few records first.

A migration that copies text prices to a number field looks like:

```js
/// <reference path="../pb_data/types.d.ts" />
migrate((app) => {
  const unconverted = [];
  for (const r of app.findAllRecords("products")) {
    const raw = String(r.get("price") ?? "").trim();
    const cleaned = raw.replace(/[^0-9,.-]/g, "").replace(/,(\d{1,2})$/, ".$1").replace(/,/g, "");
    const n = cleaned === "" ? NaN : Number(cleaned);
    if (Number.isFinite(n)) {
      r.set("price_number", n);
      app.save(r);
    } else if (raw !== "") {
      unconverted.push(`${r.id}: ${raw}`);
    }
  }
  if (unconverted.length > 0) console.log(`price not converted: ${unconverted.join("; ")}`);
});
```

It reads "6.50", "€3" and "2,20" as numbers, skips empty prices (an unset number field reads as 0 in PocketBase, so decide with the user whether 0 is right or the field should stay unset), and logs every value it could not read (such as "free") instead of guessing; `get_logs` shows them. Agree with the user beforehand how each kind of value converts, and keep the old field until the counts match.

## 4. Plan, then one approved change at a time

1. Show a numbered plan, with the `apply_collections` `dryRun: true` result of the first step, and ask before changing anything.
2. Before each destructive step, `create_backup` (or `backupFirst`).
3. Apply one change per call. Never edit a migration `list_cloud_files` shows as ran; write a new one.
4. After each step, count again with `list_records` and compare with step 1.

## 5. Finish

- Rules changed: `check_resource` with `checks: ["security"]`.
- On a preview: `diff_preview`, the user's approval, then `ship_preview`; then count the records on live.
- List the places in the app's code (from step 1) that must use the new field name.

A restored backup brings records back but replays later schema changes on restart, so a removed field stays removed; only restoring into a new instance avoids that.
