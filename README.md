# BraatzBooks tamper-evidence anchors

The latest fingerprint of each BraatzBooks vault's books, committed here on a schedule so the history cannot be quietly rewritten
(this branch refuses force-push and deletion). Digests only: a file is named by sha256(tenant id) and carries the fingerprint heads,
row counts, a UTC time and the serving sha. No tenant id, no amount, no description ever appears here.

THE CHAIN: fp_i = sha256( fp_{i-1} || canon(row_i) ), GENESIS = 64 zeros, one chain per table (r_ops the decision log, a_raw the raw
bank lines, rules the rulebook) in the table's own append order; the vault head = sha256( fp_r_ops || fp_a_raw || fp_rules ).

TO CHECK IT (anyone, stdlib Python only): `v3/ops/tamperevident/verify_chain.py` in https://github.com/jasoncbraatz/braatzio-plan,
fed the vault's export (`ledger.fingerprint_export(<table>)`) and the anchor file here:

    verify_chain.py vault --r_ops r_ops.tsv --a_raw a_raw.tsv --rules rules.tsv --anchor anchors/<sha256(tenant)>.json

It recomputes every fingerprint from the export alone and names the first breaking index if a row was edited, deleted or reordered.

Layout: `anchors/<sha256(tenant_id)>.json` = {head_fp, r_ops, a_raw, rules, n: {r_ops, a_raw, rules}, at, sha, env}.
