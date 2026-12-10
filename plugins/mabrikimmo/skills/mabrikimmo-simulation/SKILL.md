---
name: mabrikimmo-simulation
description: Workflow to build or complete a financial simulation (simulation financière, bilan, plan de financement) of a Mabrik'Immo operation through its MCP server — find or create the operation, create the simulation with its lots, add expenses and financings by hand or from a simulation template, then read the results. Use when the user asks to simulate, chiffrer, budget or finance a real-estate operation in Mabrik'Immo.
---

# Build an operation simulation in Mabrik'Immo

Follow the `mabrikimmo-mcp` skill for every call (check `result.isError`, read before write, ask before destructive tools).

## 1. Find or create the operation

1. Call `search-operations` with the name, the town or the address the user gave.
2. One match: confirm it with the user. Many matches: show them and let the user choose.
3. No match: ask the user to confirm, then call `create-operation`. Keep the returned operation ID.
4. Call `get-operation` to read the operation before you continue.

## 2. Create the simulation

Call `create-operation-simulation` on the operation with:

- `name` (100 characters maximum).
- `ledger.acquisitions`: the purchases (price, agency fees, notary fees and their VAT, in integer cents).
- `ledger.projects`: one entry per lot to sell. The refund price of a lot (`refund_price_in_cents`) defaults to the lot price, which means 100 % financing. Send it only when the user gives another value.
- `is_foreign_operation`: `true` only for an operation outside France. A French operation gets the French VAT code.
- Leave out `vir` to get the default call schedule; send `null` for no VIR.

Expenses and financings are not part of this call. Keep the returned simulation ID.

## 3. Add expenses and financings

From the user's figures: call `create-simulation-expense` once per expense and `create-simulation-financing` once per financing. Amounts are integer cents; rates are percentage points.

From a template:

1. Call `list-simulation-templates` and let the user choose a template.
2. Call `get-simulation-template` to read its expense and financing rows.
3. For each row, call `create-simulation-expense` or `create-simulation-financing` with the values of that row. Adapt a value only when the user asks.

To save the current set of rows as a new template, use `create-simulation-template`. Change or delete a template only when the user asks (`update-simulation-template` is a full-form update; `delete-simulation-template` needs a confirmation). To mark or unmark a template as a favorite, use `add-simulation-template-favorite` or `remove-simulation-template-favorite`.

## 4. Check the results

1. Call `get-operation-simulation` and read the calculated results.
2. Show the user a short summary. Point out the values that look wrong, for example a negative margin.
3. To change the simulation itself, use `update-operation-simulation` as a full-form update. To make it the operation's reference simulation, call `set-operation-reference-simulation` after the user agrees.
