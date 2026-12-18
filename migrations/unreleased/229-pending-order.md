# Unreleased: a default order by due date, and an order the CEO can set for the pending list

The pending list (the items of "Waiting on the CEO", and the open tasks of `company/todo.md` where a reader shows them together) now has a written default order: overdue items first, then urgent (`high`) items, then the closest due date, then the oldest. Before, readers used urgency and then the age of the item (`since`). The CEO can also set an order: the chief of staff records it in a new optional file, `company/pending-order.md` (`schemas/pending-order.md`), a list of codes, highest first; the items it names come first and every other item follows in the default order. A department asks for a new order with an optional `pending_order` field in its handoff; the chief of staff applies it with the `intake` skill, but never moves an item the CEO placed.

Why: an item's age says little about what to do next, while its deadline does; and the CEO, or a department that knows the work, sometimes needs a different order than any rule gives.

No schema version changes: `state/1`, `todo/1` and the handoff format stay, with one new optional handoff field. New schema `pending-order/1`. No existing file needs `company/pending-order.md`; nothing creates it until someone asks to move an item.

## Order rule in CLAUDE.md

`CLAUDE.md`, section "The CEO pending list": right before the line that starts with `- Tasks the CEO owns personally (reply to someone, chase an answer) are not on this list:`, insert this line:

`- Order: the list is shown overdue first, then by urgency, then by the closest due date. When the CEO asks to move an item up or down, write the order to `company/pending-order.md` (plugin's `schemas/pending-order.md`); a department asks for an order with `pending_order` in its handoff, and never moves what the CEO placed. "Back to the usual order" deletes the file.`

`CLAUDE.md`, section "Where things are": right after the row `| The CEO's own tasks (optional) | `company/todo.md` |`, insert the row `| The order the CEO set for the pending list (optional) | `company/pending-order.md` |`.

## Order in operating-model.md

`operating-model.md`, section "The pending list and codes": right before the paragraph that starts with `Tasks you own yourself (reply to someone, follow up on a review) can go on an optional todo list,`, insert this paragraph, followed by a blank line:

`The list is shown overdue items first, then by urgency, then by the closest due date. To change that, tell the CoS ("put the vendor contract first", "move the beta launch down"): it records your order in `company/pending-order.md`, and the app and the CoS show the list in that order. A department can ask for an order too, in its handoff; the CoS applies it but never moves an item you placed. "Back to the usual order" clears it.`

## Order requests in the inbox README

`inbox/README.md`, only if the file exists: in the format block, right after the line `held_since: YYYY-MM-DD   # optional, with hold`, insert the line `pending_order: [<code>, <code>]   # optional, see below`. Then, right before the paragraph that starts with `If `needs_ceo_decision` is `yes`, the CoS adds a card`, insert this paragraph, followed by a blank line:

`` `pending_order` proposes a new order for some items of the CEO's pending list: their codes, highest first. The items swap among the places they hold now, so to move one to the top, name the current top item too; say why in `## Ask or finding`. The CoS applies it, except for items the CEO placed (marked `by ceo`), and records the order in `company/pending-order.md`. ``

Plain summary for the CEO: "Your list now puts what is due soonest first, after anything overdue and urgent; you can also ask me to move any item up or down, and departments can suggest an order that I apply without touching what you placed."

## Check after applying

- `CLAUDE.md` mentions `company/pending-order.md` in "The CEO pending list" and in "Where things are"
- `operating-model.md` mentions `company/pending-order.md` in "The pending list and codes"
- `inbox/README.md`, if present, lists `pending_order` in its format block
