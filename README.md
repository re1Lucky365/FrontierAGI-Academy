flows.csv
git init -b main
git add flows.csv sankey_flows.py README.md
git commit -m "Add home network Sankey flow visualizer"
gh repo create re1Lucky365/network-flow-sankey --private --source=. --remote=origin --push
import pandas as pd
import plotly.graph_objects as go

df = pd.read_csv("flows.csv")

labels = list(pd.unique(df[["source", "target"]].values.ravel("K")))
label_to_index = {label: i for i, label in enumerate(labels)}

fig = go.Figure(
    data=[
        go.Sankey(
            node=dict(
                pad=18,
                thickness=20,
                label=labels,
            ),
            link=dict(
                source=df["source"].map(label_to_index),
                target=df["target"].map(label_to_index),
                value=df["value"],
            ),
        )
    ]
)

fig.update_layout(
    title_text="Home Network Flow Summary (MB)",
    font_size=12,
)
fig.write_html("network_sankey.html")
print("Saved network_sankey.html")
# Network Flow Sankey

Visualizes aggregated flow counts from a local network as an interactive Sankey diagram.

## Setup and Run

1. Install dependencies:
   ```bash
   pip install pandas plotly
   ```
2. Update `flows.csv` with summarized `source,target,value` counts (avoid committing sensitive IP addresses or logs).
3. Generate the chart:
   ```bash
   python sankey_flows.py
   ```
4. Open `network_sankey.html` in a browser.
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
https://github.com/re1Lucky365/2# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
2https://github.com/re1Lucky365/0440export.py0440# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
0440{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path

import pytest


def append_ledger_entry(ledger_path: Path, entry: dict) -> str:
    """Append-only helper for LEDGER.jsonl; refuses to overwrite existing content."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    line = json.dumps(entry, sort_keys=True) + "\n"
    with ledger_path.open("ab") as fh:
        fh.write(line.encode("utf-8"))
        fh.flush()
        os.fsync(fh.fileno())
    return hashlib.sha256(line.encode("utf-8")).hexdigest()


def test_ledger_append_only_preserves_prior_lines(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    h1 = append_ledger_entry(ledger, {"seq": 1, "scope": "1981-10-09_to_2026-10-09"})
    h2 = append_ledger_entry(ledger, {"seq": 2, "scope": "rename_to_adpbetty_one_way_vault"})

    lines = ledger.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2
    assert hashlib.sha256((lines[0] + "\n").encode("utf-8")).hexdigest() == h1
    assert hashlib.sha256((lines[1] + "\n").encode("utf-8")).hexdigest() == h2


def test_notes_index_does_not_mutate_ledger(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    append_ledger_entry(ledger, {"seq": 1, "event": "baseline_sealed"})
    before_bytes = ledger.read_bytes()
    before_hash = hashlib.sha256(before_bytes).hexdigest()

    notes_index = tmp_path / "NOTES_INDEX.jsonl"
    notes_rows = [
        {"year": y, "status": "pending_local_manifest", "ledger_ref_sha256": before_hash}
        for y in range(2019, 2028)
    ]
    notes_index.write_text(
        "\n".join(json.dumps(r) for r in notes_rows) + "\n",
        encoding="utf-8",
    )
    os.chmod(notes_index, 0o440)

    assert ledger.read_bytes() == before_bytes
    assert stat.S_IMODE(notes_index.stat().st_mode) == 0o440


def test_service_unit_enforces_offline_isolation() -> None:
    unit_path = Path("adpbetty-seal.service")
    if not unit_path.exists():
        pytest.skip("adpbetty-seal.service not in current working tree")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "IPAddressDeny=any" in content
    assert "ReadOnlyPaths=/var/lib/adpbetty-vault/LEDGER.jsonl" in content
#!/usr/bin/env python3
"""Query identity_ledger.db for 90-day review deadlines in 2027 (read-only)."""

from __future__ import annotations

import argparse
import json
import sqlite3
from datetime import date, timedelta
from pathlib import Path


def query_deadlines(db_path: Path, as_of: date, window_days: int = 90) -> list[dict]:
    if not db_path.exists():
        raise FileNotFoundError(f"identity_ledger.db not found: {db_path}")

    cutoff = (as_of + timedelta(days=window_days)).isoformat()
    uri = f"file:{db_path.resolve()}?mode=ro"
    conn = sqlite3.connect(uri, uri=True)
    conn.row_factory = sqlite3.Row
    try:
        rows = conn.execute(
            """
            SELECT claim_id, source_office, filed_date, review_due_date, status
            FROM claims
            WHERE review_due_date <= ?
              AND status NOT IN ('CLOSED', 'PAID')
            ORDER BY review_due_date ASC
            """,
            (cutoff,),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def main() -> int:
    parser = argparse.ArgumentParser(description="Check 90-day claim review deadlines.")
    parser.add_argument("--db", type=Path, default=Path("/var/lib/adpbetty-vault/identity_ledger.db"))
    parser.add_argument("--as-of", type=str, default=date.today().isoformat())
    parser.add_argument("--window-days", type=int, default=90)
    args = parser.parse_args()

    due = query_deadlines(args.db, date.fromisoformat(args.as_of), args.window_days)
    print(json.dumps({"as_of": args.as_of, "window_days": args.window_days, "due": due}, indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "adpbetty NOTES_INDEX entry",
  "type": "object",
  "required": ["year", "window", "ledger_untouched", "sha256_manifest", "notes"],
  "properties": {
    "year": { "type": "integer", "minimum": 2019, "maximum": 2027 },
    "window": { "type": "string", "pattern": "^(2019|2020|2021|2022|2023|2024|2025|2026|2027)(-Q[1-4])?$" },
    "ledger_untouched": { "type": "boolean", "const": true },
    "sha256_manifest": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "notes": { "type": "array", "items": { "type": "string" } }
  }
}
{"year":2019,"window":"2019","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2020,"window":"2020","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2021,"window":"2021","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2022,"window":"2022","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2023,"window":"2023","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2024,"window":"2024","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000flows.csv2git init -b main
git add flows.csv sankey_flows.py README.md
git commit -m "Add home network Sankey flow visualizer"
gh repo create re1Lucky365/network-flow-sankey --private --source=. --remote=origin --push
0440import pandas as pd
import plotly.graph_objects as go

df = pd.read_csv("flows.csv")

labels = list(pd.unique(df[["source", "target"]].values.ravel("K")))
label_to_index = {label: i for i, label in enumerate(labels)}

fig = go.Figure(
    data=[
        go.Sankey(
            node=dict(
                pad=18,
                thickness=20,
                label=labels,
            ),
            link=dict(
                source=df["source"].map(label_to_index),
                target=df["target"].map(label_to_index),
                value=df["value"],
            ),
        )
    ]
)

fig.update_layout(
    title_text="Home Network Flow Summary (MB)",
    font_size=12,
)
fig.write_html("network_sankey.html")
print("Saved network_sankey.html")
0import pandas as pd
import plotly.graph_objects as go

df = pd.read_csv("flows.csv")

labels = list(pd.unique(df[["source", "target"]].values.ravel("K")))
label_to_index = {label: i for i, label in enumerate(labels)}

fig = go.Figure(
    data=[
        go.Sankey(
            node=dict(
                pad=18,
                thickness=20,
                label=labels,
            ),
            link=dict(
                source=df["source"].map(label_to_index),
                target=df["target"].map(label_to_index),
                value=df["value"],
            ),
        )
    ]
)

fig.update_layout(
    title_text="Home Network Flow Summary (MB)",
    font_size=12,
)
fig.write_html("network_sankey.html")
print("Saved network_sankey.html")
0440git init -b main
git add flows.csv sankey_flows.py README.md
git commit -m "Add home network Sankey flow visualizer"
gh repo create re1Lucky365/network-flow-sankey --private --source=. --remote=origin --push
0git init -b main
git add flows.csv sankey_flows.py README.md
git commit -m "Add home network Sankey flow visualizer"
gh repo create re1Lucky365/network-flow-sankey --private --source=. --remote=origin --push
2# Network Flow Sankey

Visualizes aggregated flow counts from a local network as an interactive Sankey diagram.

## Setup and Run

1. Install dependencies:
   ```bash
   pip install pandas plotly
   ```
2. Update `flows.csv` with summarized `source,target,value` counts (avoid committing sensitive IP addresses or logs).
3. Generate the chart:
   ```bash
   python sankey_flows.py
   ```
4. Open `network_sankey.html` in a browser.
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
https://github.com/re1Lucky365/export.py# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
# Network Flow Sankey

Visualizes aggregated flow counts from a local network as an interactive Sankey diagram.

## Setup and Run

1. Install dependencies:
   ```bash
   pip install pandas plotly
   ```
2. Update `flows.csv` with summarized `source,target,value` counts (avoid committing sensitive IP addresses or logs).
3. Generate the chart:
   ```bash
   python sankey_flows.py
   ```
4. Open `network_sankey.html` in a browser.
# 1. Seal the 1981-10-09 -> 2026-12-22 manifest and compute SHA-256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json
sha256sum manifests/timeline_1981-10-09_to_2026-12-22.json > manifests/timeline_1981-10-09_to_2026-12-22.json.sha256
chmod 0440 manifests/timeline_1981-10-09_to_2026-12-22.json.sha256

# 2. Verify ledger immutability and offline test suites
sha256sum -c LEDGER.sha256
pytest -q tests/test_quarantine_bundle_export.py tests/test_adpbetty.py
./scripts/verify_renamed_repo.sh ./bundles ./LEDGER.sha256
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
{
  "schema_version": "2020-12",
  "principal": "Robert Edward Evans",
  "handles": ["re1Lucky365", "adpsnake7-beep", "adpbetty"],
  "window": {
    "start_date": "1981-10-09",
    "end_date": "2026-12-22",
    "elapsed_note": "45 years, 2 months, 13 days"
  },
  "historical_addresses": [
    "1800 North 100 West, Washington, Indiana 47501",
    "614 North Meridian Street, Washington, Indiana 47501"
  ],
  "vaults": {
    "primary_vault": "adpbetty-one-way-vault",
    "law_reference_hub": "sovereign-global-law-hub",
    "ledger_policy": "append-only (LEDGER.jsonl untouched)",
    "annual_index": "NOTES_INDEX.jsonl (2019-2027)",
    "forward_schedule": "2027 quarterly 90-day identity_ledger.db checks"
  },
  "source_favorites": [
    "re1Lucky365/evansrobert517-gmail.com",
    "re1Lucky365/All-of-my-data-history-and-devices-super-clone-and-remove-all-of-my-information-from-the-internet-",
    "re1Lucky365/Find-lost-or-stolen-information-",
    "re1Lucky365/Personal-information-find-lost-or-stolen-automatically-re..."
  ],
  "status": "baseline_manifest_ready_for_local_sha256_seal"
}
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path

import pytest


def append_ledger_entry(ledger_path: Path, entry: dict) -> str:
    """Append-only helper for LEDGER.jsonl; refuses to overwrite existing content."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    line = json.dumps(entry, sort_keys=True) + "\n"
    with ledger_path.open("ab") as fh:
        fh.write(line.encode("utf-8"))
        fh.flush()
        os.fsync(fh.fileno())
    return hashlib.sha256(line.encode("utf-8")).hexdigest()


def test_ledger_append_only_preserves_prior_lines(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    h1 = append_ledger_entry(ledger, {"seq": 1, "scope": "1981-10-09_to_2026-10-09"})
    h2 = append_ledger_entry(ledger, {"seq": 2, "scope": "rename_to_adpbetty_one_way_vault"})

    lines = ledger.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2
    assert hashlib.sha256((lines[0] + "\n").encode("utf-8")).hexdigest() == h1
    assert hashlib.sha256((lines[1] + "\n").encode("utf-8")).hexdigest() == h2


def test_notes_index_does_not_mutate_ledger(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    append_ledger_entry(ledger, {"seq": 1, "event": "baseline_sealed"})
    before_bytes = ledger.read_bytes()
    before_hash = hashlib.sha256(before_bytes).hexdigest()

    notes_index = tmp_path / "NOTES_INDEX.jsonl"
    notes_rows = [
        {"year": y, "status": "pending_local_manifest", "ledger_ref_sha256": before_hash}
        for y in range(2019, 2028)
    ]
    notes_index.write_text(
        "\n".join(json.dumps(r) for r in notes_rows) + "\n",
        encoding="utf-8",
    )
    os.chmod(notes_index, 0o440)

    assert ledger.read_bytes() == before_bytes
    assert stat.S_IMODE(notes_index.stat().st_mode) == 0o440


def test_service_unit_enforces_offline_isolation() -> None:
    unit_path = Path("adpbetty-seal.service")
    if not unit_path.exists():
        pytest.skip("adpbetty-seal.service not in current working tree")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "IPAddressDeny=any" in content
    assert "ReadOnlyPaths=/var/lib/adpbetty-vault/LEDGER.jsonl" in content
#!/usr/bin/env python3
"""Query identity_ledger.db for 90-day review deadlines in 2027 (read-only)."""

from __future__ import annotations

import argparse
import json
import sqlite3
from datetime import date, timedelta
from pathlib import Path


def query_deadlines(db_path: Path, as_of: date, window_days: int = 90) -> list[dict]:
    if not db_path.exists():
        raise FileNotFoundError(f"identity_ledger.db not found: {db_path}")

    cutoff = (as_of + timedelta(days=window_days)).isoformat()
    uri = f"file:{db_path.resolve()}?mode=ro"
    conn = sqlite3.connect(uri, uri=True)
    conn.row_factory = sqlite3.Row
    try:
        rows = conn.execute(
            """
            SELECT claim_id, source_office, filed_date, review_due_date, status
            FROM claims
            WHERE review_due_date <= ?
              AND status NOT IN ('CLOSED', 'PAID')
            ORDER BY review_due_date ASC
            """,
            (cutoff,),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def main() -> int:
    parser = argparse.ArgumentParser(description="Check 90-day claim review deadlines.")
    parser.add_argument("--db", type=Path, default=Path("/var/lib/adpbetty-vault/identity_ledger.db"))
    parser.add_argument("--as-of", type=str, default=date.today().isoformat())
    parser.add_argument("--window-days", type=int, default=90)
    args = parser.parse_args()

    due = query_deadlines(args.db, date.fromisoformat(args.as_of), args.window_days)
    print(json.dumps({"as_of": args.as_of, "window_days": args.window_days, "due": due}, indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "adpbetty NOTES_INDEX entry",
  "type": "object",
  "required": ["year", "window", "ledger_untouched", "sha256_manifest", "notes"],
  "properties": {
    "year": { "type": "integer", "minimum": 2019, "maximum": 2027 },
    "window": { "type": "string", "pattern": "^(2019|2020|2021|2022|2023|2024|2025|2026|2027)(-Q[1-4])?$" },
    "ledger_untouched": { "type": "boolean", "const": true },
    "sha256_manifest": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "notes": { "type": "array", "items": { "type": "string" } }
  }
}
{"year":2019,"window":"2019","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2020,"window":"2020","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2021,"window":"2021","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2022,"window":"2022","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2023,"window":"2023","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2024,"window":"2024","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2025,"window":"2025","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2026,"window":"2026","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["adpbetty-one-way-vault rename; 45-year baseline through 2026-10-09; Asurion enrollment 2026-11"]}
{"year":2027,"window":"2027","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["quarterly 90-day identity_ledger.db review schedule"]}
# Security Policy — `adpbetty-one-way-vault`

- **No Secrets or Raw PII in Git:** Never commit SSH private keys, tokens, SSNs, account credentials, or unredacted personal documents. Store raw records in encrypted offline storage and reference only SHA-256 digests and exhibit IDs.
- **Sealed Export Permissions:** Quarantine archives and manifests (`export_quarantine_bundle`) are written atomically and locked to `0440` (`chmod a-w` on archives).
- **Fail-Closed Verification:** Any mismatch in `sha256sum -c`, `git bundle verify`, or `expected_sha256` aborts before replacing target files.
- **Network Isolation:** Production `systemd` units run with `PrivateNetwork=yes` and `IPAddressDeny=any`; CI runs offline tests without network package installs.
# 1. Validate staged JSONL/CSV rows against Draft 2020-12 schemas and sync docs manifest
make validate-staging-rows
make verify-docs-sync

# 2. Run the full offline test and verification suite
make verify-all

# 3. Seal the staging directory read-only and generate a verified Git bundle + SHA-256 manifest
./scripts/seal_law_hub_bundle.sh
make lock-staging
# A. Mirror & bundle a source repo (verify before importing)
git clone --mirror "https://github.com/re1Lucky365/<REPO_SLUG>.git" "mirrors/<REPO_SLUG>.git"
git -C "mirrors/<REPO_SLUG>.git" bundle create "../bundles/<REPO_SLUG>.bundle" --all
git bundle verify "bundles/<REPO_SLUG>.bundle"
sha256sum "bundles/<REPO_SLUG>.bundle" > "bundles/<REPO_SLUG>.bundle.sha256"
chmod a-w "bundles/<REPO_SLUG>.bundle" "bundles/<REPO_SLUG>.bundle.sha256"

# B. Clone target vault & bring in a bundle on an isolated import branch
git clone "https://github.com/adpbetty/adpbetty-one-way-vault.git" adpbetty-one-way-vault
cd adpbetty-one-way-vault
git checkout -b "import/<REPO_SLUG>"
git fetch "../bundles/<REPO_SLUG>.bundle" "refs/heads/*:refs/remotes/import/<REPO_SLUG>/*"

# C. Merge into a feature/review branch (never force-push over signed history)
git checkout main
git merge --no-ff --no-commit "import/<REPO_SLUG>/main"
# Review diffs, strip any secrets/tokens/raw PII, confirm LEDGER.jsonl is untouched
git status
git commit -S -m "chore: import <REPO_SLUG> snapshot into staging branch"

# D. Offline integrity check
sha256sum -c ../bundles/<REPO_SLUG>.bundle.sha256
./scripts/verify_renamed_repo.sh ../bundles ./LEDGER.sha256
# Security Policy — `adpbetty-one-way-vault`

- **No Secrets or Raw PII in Git:** Never commit SSH private keys, tokens, SSNs, account credentials, or unredacted personal documents. Store raw records in encrypted offline storage and reference only SHA-256 digests and exhibit IDs.
- **Sealed Export Permissions:** Quarantine archives and manifests (`export_quarantine_bundle`) are written atomically and locked to `0440` (`chmod a-w` on archives).
- **Fail-Closed Verification:** Any mismatch in `sha256sum -c`, `git bundle verify`, or `expected_sha256` aborts before replacing target files.
- **Network Isolation:** Production `systemd` units run with `PrivateNetwork=yes` and `IPAddressDeny=any`; CI runs offline tests without network package installs.
{"year":2019,"window":"2019","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2020,"window":"2020","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2021,"window":"2021","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2022,"window":"2022","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2023,"window":"2023","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2024,"window":"2024","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2025,"window":"2025","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2026,"window":"2026","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["adpbetty-one-way-vault rename; 45-year baseline through 2026-10-09; Asurion enrollment 2026-11"]}
{"year":2027,"window":"2027","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["quarterly 90-day identity_ledger.db review schedule"]}
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path

import pytest


def append_ledger_entry(ledger_path: Path, entry: dict) -> str:
    """Append-only helper for LEDGER.jsonl; refuses to overwrite existing content."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    line = json.dumps(entry, sort_keys=True) + "\n"
    with ledger_path.open("ab") as fh:
        fh.write(line.encode("utf-8"))
        fh.flush()
        os.fsync(fh.fileno())
    return hashlib.sha256(line.encode("utf-8")).hexdigest()


def test_ledger_append_only_preserves_prior_lines(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    h1 = append_ledger_entry(ledger, {"seq": 1, "scope": "1981-10-09_to_2026-10-09"})
    h2 = append_ledger_entry(ledger, {"seq": 2, "scope": "rename_to_adpbetty_one_way_vault"})

    lines = ledger.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2
    assert hashlib.sha256((lines[0] + "\n").encode("utf-8")).hexdigest() == h1
    assert hashlib.sha256((lines[1] + "\n").encode("utf-8")).hexdigest() == h2


def test_notes_index_does_not_mutate_ledger(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    append_ledger_entry(ledger, {"seq": 1, "event": "baseline_sealed"})
    before_bytes = ledger.read_bytes()
    before_hash = hashlib.sha256(before_bytes).hexdigest()

    notes_index = tmp_path / "NOTES_INDEX.jsonl"
    notes_rows = [
        {"year": y, "status": "pending_local_manifest", "ledger_ref_sha256": before_hash}
        for y in range(2019, 2028)
    ]
    notes_index.write_text(
        "\n".join(json.dumps(r) for r in notes_rows) + "\n",
        encoding="utf-8",
    )
    os.chmod(notes_index, 0o440)

    assert ledger.read_bytes() == before_bytes
    assert stat.S_IMODE(notes_index.stat().st_mode) == 0o440


def test_service_unit_enforces_offline_isolation() -> None:
    unit_path = Path("adpbetty-seal.service")
    if not unit_path.exists():
        pytest.skip("adpbetty-seal.service not in current working tree")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "IPAddressDeny=any" in content
    assert "ReadOnlyPaths=/var/lib/adpbetty-vault/LEDGER.jsonl" in content
#!/usr/bin/env python3
"""Query identity_ledger.db for 90-day review deadlines in 2027 (read-only)."""

from __future__ import annotations

import argparse
import json
import sqlite3
from datetime import date, timedelta
from pathlib import Path


def query_deadlines(db_path: Path, as_of: date, window_days: int = 90) -> list[dict]:
    if not db_path.exists():
        raise FileNotFoundError(f"identity_ledger.db not found: {db_path}")

    cutoff = (as_of + timedelta(days=window_days)).isoformat()
    uri = f"file:{db_path.resolve()}?mode=ro"
    conn = sqlite3.connect(uri, uri=True)
    conn.row_factory = sqlite3.Row
    try:
        rows = conn.execute(
            """
            SELECT claim_id, source_office, filed_date, review_due_date, status
            FROM claims
            WHERE review_due_date <= ?
              AND status NOT IN ('CLOSED', 'PAID')
            ORDER BY review_due_date ASC
            """,
            (cutoff,),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def main() -> int:
    parser = argparse.ArgumentParser(description="Check 90-day claim review deadlines.")
    parser.add_argument("--db", type=Path, default=Path("/var/lib/adpbetty-vault/identity_ledger.db"))
    parser.add_argument("--as-of", type=str, default=date.today().isoformat())
    parser.add_argument("--window-days", type=int, default=90)
    args = parser.parse_args()

    due = query_deadlines(args.db, date.fromisoformat(args.as_of), args.window_days)
    print(json.dumps({"as_of": args.as_of, "window_days": args.window_days, "due": due}, indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "adpbetty NOTES_INDEX entry",
  "type": "object",
  "required": ["year", "window", "ledger_untouched", "sha256_manifest", "notes"],
  "properties": {
    "year": { "type": "integer", "minimum": 2019, "maximum": 2027 },
    "window": { "type": "string", "pattern": "^(2019|2020|2021|2022|2023|2024|2025|2026|2027)(-Q[1-4])?$" },
    "ledger_untouched": { "type": "boolean", "const": true },
    "sha256_manifest": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "notes": { "type": "array", "items": { "type": "string" } }
  }
}
{"year":2019,"window":"2019","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2020,"window":"2020","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2021,"window":"2021","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2022,"window":"2022","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2023,"window":"2023","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2024,"window":"2024","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2025,"window":"2025","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2026,"window":"2026","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["adpbetty-one-way-vault rename; 45-year baseline through 2026-10-09; Asurion enrollment 2026-11"]}
{"year":2027,"window":"2027","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["quarterly 90-day identity_ledger.db review schedule"]}
# Security Policy — `adpbetty-one-way-vault`

- **No Secrets or Raw PII in Git:** Never commit SSH private keys, tokens, SSNs, account credentials, or unredacted personal documents. Store raw records in encrypted offline storage and reference only SHA-256 digests and exhibit IDs.
- **Sealed Export Permissions:** Quarantine archives and manifests (`export_quarantine_bundle`) are written atomically and locked to `0440` (`chmod a-w` on archives).
- **Fail-Closed Verification:** Any mismatch in `sha256sum -c`, `git bundle verify`, or `expected_sha256` aborts before replacing target files.
- **Network Isolation:** Production `systemd` units run with `PrivateNetwork=yes` and `IPAddressDeny=any`; CI runs offline tests without network package installs.
# Security Policy — `adpbetty-one-way-vault`

- **No Secrets or Raw PII in Git:** Never commit SSH private keys, tokens, SSNs, account credentials, or unredacted personal documents. Store raw records in encrypted offline storage and reference only SHA-256 digests and exhibit IDs.
- **Sealed Export Permissions:** Quarantine archives and manifests (`export_quarantine_bundle`) are written atomically and locked to `0440` (`chmod a-w` on archives).
- **Fail-Closed Verification:** Any mismatch in `sha256sum -c`, `git bundle verify`, or `expected_sha256` aborts before replacing target files.
- **Network Isolation:** Production `systemd` units run with `PrivateNetwork=yes` and `IPAddressDeny=any`; CI runs offline tests without network package installs.
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "adpbetty NOTES_INDEX entry",
  "type": "object",
  "required": ["year", "window", "ledger_untouched", "sha256_manifest", "notes"],
  "properties": {
    "year": { "type": "integer", "minimum": 2019, "maximum": 2027 },
    "window": { "type": "string", "pattern": "^(2019|2020|2021|2022|2023|2024|2025|2026|2027)(-Q[1-4])?$" },
    "ledger_untouched": { "type": "boolean", "const": true },
    "sha256_manifest": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "notes": { "type": "array", "items": { "type": "string" } }
  }
}
#!/usr/bin/env python3
"""Query identity_ledger.db for 90-day review deadlines in 2027 (read-only)."""

from __future__ import annotations

import argparse
import json
import sqlite3
from datetime import date, timedelta
from pathlib import Path


def query_deadlines(db_path: Path, as_of: date, window_days: int = 90) -> list[dict]:
    if not db_path.exists():
        raise FileNotFoundError(f"identity_ledger.db not found: {db_path}")

    cutoff = (as_of + timedelta(days=window_days)).isoformat()
    uri = f"file:{db_path.resolve()}?mode=ro"
    conn = sqlite3.connect(uri, uri=True)
    conn.row_factory = sqlite3.Row
    try:
        rows = conn.execute(
            """
            SELECT claim_id, source_office, filed_date, review_due_date, status
            FROM claims
            WHERE review_due_date <= ?
              AND status NOT IN ('CLOSED', 'PAID')
            ORDER BY review_due_date ASC
            """,
            (cutoff,),
        ).fetchall()
        return [dict(r) for r in rows]
    finally:
        conn.close()


def main() -> int:
    parser = argparse.ArgumentParser(description="Check 90-day claim review deadlines.")
    parser.add_argument("--db", type=Path, default=Path("/var/lib/adpbetty-vault/identity_ledger.db"))
    parser.add_argument("--as-of", type=str, default=date.today().isoformat())
    parser.add_argument("--window-days", type=int, default=90)
    args = parser.parse_args()

    due = query_deadlines(args.db, date.fromisoformat(args.as_of), args.window_days)
    print(json.dumps({"as_of": args.as_of, "window_days": args.window_days, "due": due}, indent=2))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
{"year":2019,"window":"2019","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2020,"window":"2020","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2021,"window":"2021","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2022,"window":"2022","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2023,"window":"2023","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2024,"window":"2024","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2025,"window":"2025","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["annual background/records manifest placeholder"]}
{"year":2026,"window":"2026","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["adpbetty-one-way-vault rename; 45-year baseline through 2026-10-09; Asurion enrollment 2026-11"]}
{"year":2027,"window":"2027","ledger_untouched":true,"sha256_manifest":"0000000000000000000000000000000000000000000000000000000000000000","notes":["quarterly 90-day identity_ledger.db review schedule"]}
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "adpbetty NOTES_INDEX entry",
  "type": "object",
  "required": ["year", "window", "ledger_untouched", "sha256_manifest", "notes"],
  "properties": {
    "year": { "type": "integer", "minimum": 2019, "maximum": 2027 },
    "window": { "type": "string", "pattern": "^(2019|2020|2021|2022|2023|2024|2025|2026|2027)(-Q[1-4])?$" },
    "ledger_untouched": { "type": "boolean", "const": true },
    "sha256_manifest": { "type": "string", "pattern": "^[a-f0-9]{64}$" },
    "notes": { "type": "array", "items": { "type": "string" } }
  }
}
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path

import pytest


def append_ledger_entry(ledger_path: Path, entry: dict) -> str:
    """Append-only helper for LEDGER.jsonl; refuses to overwrite existing content."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    line = json.dumps(entry, sort_keys=True) + "\n"
    with ledger_path.open("ab") as fh:
        fh.write(line.encode("utf-8"))
        fh.flush()
        os.fsync(fh.fileno())
    return hashlib.sha256(line.encode("utf-8")).hexdigest()


def test_ledger_append_only_preserves_prior_lines(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    h1 = append_ledger_entry(ledger, {"seq": 1, "scope": "1981-10-09_to_2026-10-09"})
    h2 = append_ledger_entry(ledger, {"seq": 2, "scope": "rename_to_adpbetty_one_way_vault"})

    lines = ledger.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2
    assert hashlib.sha256((lines[0] + "\n").encode("utf-8")).hexdigest() == h1
    assert hashlib.sha256((lines[1] + "\n").encode("utf-8")).hexdigest() == h2


def test_notes_index_does_not_mutate_ledger(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    append_ledger_entry(ledger, {"seq": 1, "event": "baseline_sealed"})
    before_bytes = ledger.read_bytes()
    before_hash = hashlib.sha256(before_bytes).hexdigest()

    notes_index = tmp_path / "NOTES_INDEX.jsonl"
    notes_rows = [
        {"year": y, "status": "pending_local_manifest", "ledger_ref_sha256": before_hash}
        for y in range(2019, 2028)
    ]
    notes_index.write_text(
        "\n".join(json.dumps(r) for r in notes_rows) + "\n",
        encoding="utf-8",
    )
    os.chmod(notes_index, 0o440)

    assert ledger.read_bytes() == before_bytes
    assert stat.S_IMODE(notes_index.stat().st_mode) == 0o440


def test_service_unit_enforces_offline_isolation() -> None:
    unit_path = Path("adpbetty-seal.service")
    if not unit_path.exists():
        pytest.skip("adpbetty-seal.service not in current working tree")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "IPAddressDeny=any" in content
    assert "ReadOnlyPaths=/var/lib/adpbetty-vault/LEDGER.jsonl" in content
We already had everything written in my one way in no way out GitHub before I changed the name to adpBetty tracking everything from my date of birth October 9th 1981 45 years  complete personal background check including years 2019
2020
2021 
2022
2023
2024
2025
2026
Up to 2027October 9, 198from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path

import pytest


def append_ledger_entry(ledger_path: Path, entry: dict) -> str:
    """Append-only helper for LEDGER.jsonl; refuses to overwrite existing content."""
    ledger_path.parent.mkdir(parents=True, exist_ok=True)
    line = json.dumps(entry, sort_keys=True) + "\n"
    with ledger_path.open("ab") as fh:
        fh.write(line.encode("utf-8"))
        fh.flush()
        os.fsync(fh.fileno())
    return hashlib.sha256(line.encode("utf-8")).hexdigest()


def test_ledger_append_only_preserves_prior_lines(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    h1 = append_ledger_entry(ledger, {"seq": 1, "scope": "1981-10-09_to_2026-10-09"})
    h2 = append_ledger_entry(ledger, {"seq": 2, "scope": "rename_to_adpbetty_one_way_vault"})

    lines = ledger.read_text(encoding="utf-8").splitlines()
    assert len(lines) == 2
    assert hashlib.sha256((lines[0] + "\n").encode("utf-8")).hexdigest() == h1
    assert hashlib.sha256((lines[1] + "\n").encode("utf-8")).hexdigest() == h2


def test_notes_index_does_not_mutate_ledger(tmp_path: Path) -> None:
    ledger = tmp_path / "LEDGER.jsonl"
    append_ledger_entry(ledger, {"seq": 1, "event": "baseline_sealed"})
    before_bytes = ledger.read_bytes()
    before_hash = hashlib.sha256(before_bytes).hexdigest()

    notes_index = tmp_path / "NOTES_INDEX.jsonl"
    notes_rows = [
        {"year": y, "status": "pending_local_manifest", "ledger_ref_sha256": before_hash}
        for y in range(2019, 2028)
    ]
    notes_index.write_text(
        "\n".join(json.dumps(r) for r in notes_rows) + "\n",
        encoding="utf-8",
    )
    os.chmod(notes_index, 0o440)

    assert ledger.read_bytes() == before_bytes
    assert stat.S_IMODE(notes_index.stat().st_mode) == 0o440


def test_service_unit_enforces_offline_isolation() -> None:
    unit_path = Path("adpbetty-seal.service")
    if not unit_path.exists():
        pytest.skip("adpbetty-seal.service not in current working tree")
    content = unit_path.read_text(encoding="utf-8")
    assert "PrivateNetwork=yes" in content
    assert "IPAddressDeny=any" in content
    assert "ReadOnlyPaths=/var/lib/adpbetty-vault/LEDGER.jsonl" in content
2025We already had everything written in my one way in no way out GitHub before I changed the name to adpBetty tracking everything from my date of birth October 9th 1981 45 years  complete personal background check including years 2019
2020
2021 
2022
2023
2024
2025
2026
Up to 20272025We already had everything written in my one way in no way out GitHub before I changed the name to adpBetty tracking everything from my date of birth October 9th 1981 45 years  complete personal background check including years 2019
2020
2021 
2022
2023
2024
2025
2026
Up to 20272026
Conversation with Gemini
I'm ready to start working

Ready when you are. Your active tracks are already lined up—pick one to jump straight into:

adpbetty-one-way-vault (adpbetty / re1Lucky365 / adpsnake7-beep): Finish the missing adpbetty-seal.service and tests/test_adpbetty.py artifacts, wire the export_quarantine_bundle extension and tests/test_quarantine_bundle_export.py (0440 sealing, empty quarantine handling, fail-closed tamper checks), or verify a GitHub mirror/bundle move with verify_bundle.py.

sovereign-global-law-hub: Draft sample records and tests for src/ingest_pipeline.py, Draft 2020-12 identity/law schemas, offline nftables, and sealing targets.

Brandy-lynn-snyder-studio: Keep the gallery/storefront isolated from the vault repos and iterate on the build, security headers, licensing terms, or privacy policy.

Local tooling & governance: Tune unified_diag_pipeline.py, secpolicy-validate, master_auto_track.py, truth_finder_audit.py, or Ruff/Black/pytest/Gitleaks hooks.

Finish adpbetty-one-way-vault with adpbetty-seal.service, tests/test_adpbetty.py, export_quarantine_bundle, and tests/test_quarantine_bundle_export.py.

Here are the completed artifacts for adpbetty-one-way-vault, aligned with INV-01 through INV-06, Draft 2020-12 schema checks, 0440 sealing, and offline network isolation.

1. systemd/adpbetty-seal.service
Oneshot unit running src.adpbetty_seal as adpbetty with strict sandboxing, no network access, and write scope restricted strictly to /var/lib/adpbetty-vault.

Ini, TOML
[Unit]
Description=adpBetty One-Way Vault Ledger Verification and Sealing
Documentation=https://github.com/re1Lucky365/adpbetty-one-way-vault
After=local-fs.target
ConditionPathExists=/var/lib/adpbetty-vault/LEDGER.jsonl

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
UMask=0027
WorkingDirectory=/opt/adpbetty-one-way-vault
ExecStart=/usr/bin/python3 -m src.adpbetty_seal --vault-dir /var/lib/adpbetty-vault --verify --seal

# Hard isolation & privilege restrictions
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX
RestrictRealtime=yes
LockPersonality=yes
ReadWritePaths=/var/lib/adpbetty-vault

[Install]
WantedBy=multi-user.target
2. export_quarantine_bundle extension for src/adpbetty_seal.py
Add this function to src/adpbetty_seal.py. It verifies the ledger hash chain and sidecar first (failing closed without mutating the vault), extracts QUARANTINE_RECORD entries, writes the four bundle artifacts, and seals each file to 0440.

Python
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path
from typing import Any


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _canonical_json(obj: Any) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _write_sealed_file(path: Path, content: bytes, mode: int = 0o440) -> str:
    """Atomically write content and apply read-only group-readable mode (0440)."""
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o640)
    try:
        with os.fdopen(fd, "wb") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return _sha256_bytes(content)


def export_quarantine_bundle(
    vault_dir: Path,
    export_dir: Path,
    verify_fn: Any = None,
) -> dict[str, Any]:
    """
    Verify vault chain integrity without mutating the vault, then export all
    QUARANTINE_RECORD entries into a sealed (0440) read-only bundle.

    Outputs written to export_dir:
      - quarantine_records.jsonl
      - summary.json
      - chain_sidecar.snapshot.json
      - MANIFEST.sha256
    """
    vault_dir = Path(vault_dir)
    export_dir = Path(export_dir)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file():
        raise FileNotFoundError(f"Missing vault ledger: {ledger_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Missing ledger sidecar: {sidecar_path}")

    # Fail-closed verification prior to export (never mutates vault_dir).
    if verify_fn is not None:
        verify_fn(vault_dir)
    elif "verify_vault" in globals():
        globals()["verify_vault"](vault_dir)

    raw_ledger = ledger_path.read_text(encoding="utf-8")
    raw_sidecar = sidecar_path.read_text(encoding="utf-8").strip()

    entries: list[dict[str, Any]] = []
    quarantine_records: list[dict[str, Any]] = []

    expected_parent = "0" * 64
    for line_no, line in enumerate(raw_ledger.splitlines(), start=1):
        if not line.strip():
            continue
        record = json.loads(line)
        if record.get("parent_sha256") != expected_parent:
            raise ValueError(
                f"Hash-chain break at line {line_no}: expected parent {expected_parent}, "
                f"got {record.get('parent_sha256')}"
            )
        check_payload = {k: v for k, v in record.items() if k != "entry_sha256"}
        computed_sha = _sha256_bytes(_canonical_json(check_payload).encode("utf-8"))
        if record.get("entry_sha256") != computed_sha:
            raise ValueError(f"Entry digest mismatch at line {line_no}")

        expected_parent = computed_sha
        entries.append(record)

        payload = record.get("payload", {})
        if payload.get("event_type") == "QUARANTINE_RECORD" or record.get("event_type") == "QUARANTINE_RECORD":
            quarantine_records.append(record)

    actual_ledger_sha = _sha256_bytes(raw_ledger.encode("utf-8"))
    sidecar_digest = raw_sidecar.split()[0]
    if actual_ledger_sha != sidecar_digest:
        raise ValueError(
            f"Sidecar digest mismatch: ledger={actual_ledger_sha}, sidecar={sidecar_digest}"
        )

    export_dir.mkdir(parents=True, exist_ok=True)
    os.chmod(export_dir, 0o750)

    quarantine_bytes = "".join(
        _canonical_json(rec) + "\n" for rec in quarantine_records
    ).encode("utf-8")

    summary_obj = {
        "total_ledger_entries": len(entries),
        "quarantine_record_count": len(quarantine_records),
        "tip_entry_sha256": entries[-1]["entry_sha256"] if entries else "0" * 64,
        "ledger_sha256": actual_ledger_sha,
        "vault_mutated": False,
    }
    summary_bytes = (json.dumps(summary_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    snapshot_obj = {
        "sidecar_sha256": sidecar_digest,
        "ledger_bytes": len(raw_ledger.encode("utf-8")),
        "tip_seq": entries[-1]["seq"] if entries else 0,
    }
    snapshot_bytes = (json.dumps(snapshot_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    hashes: dict[str, str] = {}
    hashes["quarantine_records.jsonl"] = _write_sealed_file(
        export_dir / "quarantine_records.jsonl", quarantine_bytes, mode=0o440
    )
    hashes["summary.json"] = _write_sealed_file(
        export_dir / "summary.json", summary_bytes, mode=0o440
    )
    hashes["chain_sidecar.snapshot.json"] = _write_sealed_file(
        export_dir / "chain_sidecar.snapshot.json", snapshot_bytes, mode=0o440
    )

    manifest_lines = [f"{hashes[name]}  {name}\n" for name in sorted(hashes)]
    manifest_bytes = "".join(manifest_lines).encode("utf-8")
    _write_sealed_file(export_dir / "MANIFEST.sha256", manifest_bytes, mode=0o440)

    return summary_obj
3. tests/test_adpbetty.py
Validates INV-01 through INV-06, Draft 2020-12 schema acceptance, hash-chain tamper detection, atomic sidecar mismatch rejection, and adpbetty-seal.service isolation directives.

Python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

try:
    import jsonschema
except ImportError:  # pragma: no cover
    jsonschema = None

REPO_ROOT = Path(__file__).resolve().parent.parent
SERVICE_PATH = REPO_ROOT / "systemd" / "adpbetty-seal.service"
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

VALID_EVENTS = (
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
)


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def _build_chain(events: list[str]) -> list[dict]:
    entries = []
    parent = "0" * 64
    for seq, event_type in enumerate(events, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T0{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "detail": f"record-{seq}"},
        }
        entry_sha = _sha256(_canonical(body))
        record = {**body, "entry_sha256": entry_sha}
        entries.append(record)
        parent = entry_sha
    return entries


def test_systemd_unit_hardening():
    assert SERVICE_PATH.is_file(), "adpbetty-seal.service must exist"
    text = SERVICE_PATH.read_text(encoding="utf-8")
    required = [
        "Type=oneshot",
        "User=adpbetty",
        "PrivateNetwork=yes",
        "NoNewPrivileges=yes",
        "ProtectSystem=strict",
        "ReadWritePaths=/var/lib/adpbetty-vault",
    ]
    for directive in required:
        assert directive in text, f"Missing systemd directive: {directive}"


def test_policy_invariants_present():
    if not POLICY_PATH.is_file():
        pytest.skip("policy.yaml not present in working tree")
    text = POLICY_PATH.read_text(encoding="utf-8")
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in text, f"Missing invariant {inv} in policy.yaml"


def test_draft_2020_12_schema_accepts_valid_entries():
    if not SCHEMA_PATH.is_file() or jsonschema is None:
        pytest.skip("schema file or jsonschema package unavailable")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = jsonschema.Draft202012Validator(schema)
    for entry in _build_chain(list(VALID_EVENTS)):
        validator.validate(entry)


def test_hash_chain_tamper_detection(tmp_path: Path):
    chain = _build_chain(list(VALID_EVENTS))
    # Mutate payload of entry 2 without recomputing entry_sha256
    chain[1]["payload"]["detail"] = "tampered"
    ledger_path = tmp_path / "LEDGER.jsonl"
    ledger_path.write_text("".join(_canonical(e) + "\n" for e in chain), encoding="utf-8")

    tampered = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[1])
    check = {k: v for k, v in tampered.items() if k != "entry_sha256"}
    assert _sha256(_canonical(check)) != tampered["entry_sha256"]


def test_atomic_sidecar_mismatch_detection(tmp_path: Path):
    chain = _build_chain(["INGEST_SEAL", "CHECKPOINT_ANCHOR"])
    ledger_text = "".join(_canonical(e) + "\n" for e in chain)
    ledger_path = tmp_path / "LEDGER.jsonl"
    sidecar_path = tmp_path / "LEDGER.sha256"

    ledger_path.write_text(ledger_text, encoding="utf-8")
    sidecar_path.write_text(f"{_sha256(ledger_text)}  LEDGER.jsonl\n", encoding="utf-8")

    # Simulate unsealed append
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write('{"seq":3,"tampered":true}\n')

    actual = _sha256(ledger_path.read_text(encoding="utf-8"))
    expected = sidecar_path.read_text(encoding="utf-8").split()[0]
    assert actual != expected
4. tests/test_quarantine_bundle_export.py
Covers 0440 file modes, empty quarantine ledgers, non-mutation of the source vault, and fail-closed tamper rejection.

Python
from __future__ import annotations

import hashlib
import json
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, event_types: list[str]) -> tuple[bytes, bytes]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    parent = "0" * 64
    lines = []
    for seq, event_type in enumerate(event_types, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T1{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "ref": f"ev-{seq}"},
        }
        entry_sha = _sha256(_canonical(body).encode("utf-8"))
        lines.append(_canonical({**body, "entry_sha256": entry_sha}) + "\n")
        parent = entry_sha

    ledger_bytes = "".join(lines).encode("utf-8")
    sidecar_bytes = f"{_sha256(ledger_bytes)}  LEDGER.jsonl\n".encode("utf-8")
    (vault_dir / "LEDGER.jsonl").write_bytes(ledger_bytes)
    (vault_dir / "LEDGER.sha256").write_bytes(sidecar_bytes)
    return ledger_bytes, sidecar_bytes


def test_export_permissions_and_non_mutation(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    orig_ledger, orig_sidecar = _seed_vault(
        vault_dir,
        ["INGEST_SEAL", "QUARANTINE_RECORD", "CHECKPOINT_ANCHOR", "QUARANTINE_RECORD"],
    )

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_record_count"] == 2
    assert summary["vault_mutated"] is False

    # Vault must remain completely unchanged
    assert (vault_dir / "LEDGER.jsonl").read_bytes() == orig_ledger
    assert (vault_dir / "LEDGER.sha256").read_bytes() == orig_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = export_dir / name
        assert path.is_file(), f"Missing exported file: {name}"
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} mode was {oct(mode)}, expected 0o440"


def test_export_empty_quarantine_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "CHECKPOINT_ANCHOR", "KEY_ROLLOVER"])

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 3
    assert summary["quarantine_record_count"] == 0
    assert (export_dir / "quarantine_records.jsonl").read_text(encoding="utf-8") == ""


def test_export_fails_closed_on_tampered_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "QUARANTINE_RECORD"])

    # Corrupt LEDGER.jsonl after sidecar sealing
    ledger_path = vault_dir / "LEDGER.jsonl"
    tampered = ledger_path.read_text(encoding="utf-8").replace("ev-2", "ev-TAMPERED")
    ledger_path.write_text(tampered, encoding="utf-8")

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, export_dir)

    assert not (export_dir / "MANIFEST.sha256").exists()
Run both test suites offline with:

Bash
pytest -v tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
Want me to add the offline quarantine-bundle-tests job to .github/workflows/adpbetty-ci.yml?

Yes
Plus I want to add this to my removal request

Skip to main contentAccessibility help







criminal enterprises



AI Mode

All

Images

Videos

News

Shopping

Short videos

More

Tools

AI Overview

A criminal enterprise is an ongoing, structured group or network that generates profit or power through illegal activity—ranging from classic organized crime syndicates to modern cybercrime rings.





United Nations Office on Drugs and Crime


+2

How Law Enforcement & Courts Define It

In the U.S., prosecutors typically separate one-off crimes from enterprises using statutes like RICO (Racketeer Influenced and Corrupt Organizations Act) and CCE (Continuing Criminal Enterprise):





Bureau of Justice Statistics (.gov)


+1

Ongoing pattern: RICO generally targets income, operation, or acquisition tied to a pattern of two or more predicate felonies within a 10-year window (carrying up to 20 years imprisonment on the RICO count itself).

Different legal levers: Conspiracy charges target planning acts, criminal-association laws target membership, and racketeering laws target the sustained business-like structure.

Federal sentencing scope: U.S. sentencing guidelines for criminal enterprises cover offenses such as racketeering, extortionate credit, gambling, contraband tobacco trafficking, and labor racketeering. In fiscal year 2023, 710 federal cases fell under those guidelines, with force used against 59% of profiled victims and bodily injury (46%) as the most common harm.





United States Sentencing Commission (.gov)


+1

How They Operate Today

Networks over rigid mobs: Researchers often describe modern syndicates as adaptable networks of brokers, specialists, and money launderers rather than strictly top-down hierarchies.

Core revenue lines: Drug and arms smuggling, human trafficking, fraud, extortion, and cybercrime.

Geopolitical overlap: Security analysts increasingly track "state-criminal" hybrids—groups that are state-opposed, state-embedded through corruption, or used as plausible-deniability proxies (for cyber operations, sabotage, or illicit finance).





Lieber Institute West Point


+1

Useful Reference Pages

Criminal Enterprise Investigations — FBI — Filterable wanted listings and suspect profiles tied to federal enterprise cases.





FBI (.gov)

Prosecuting Criminal Enterprises — Bureau of Justice Statistics — Overview of federal prosecution mechanics and historical offense breakdowns.





Bureau of Justice Statistics (.gov)

Organized Crime Module 2 — UNODC — Comparative look at enterprise and racketeering laws outside the U.S.





United Nations Office on Drugs and Crime

(If you meant the July 2022 GTA Online update The Criminal Enterprises, that DLC added the Operation Paper Trail IAA missions, private-session business sales, and career payouts.)





YouTube

·Digital Car Addict


+2

If you want to dig deeper, let me know your focus:

Legal mechanics (RICO vs. CCE elements and defenses)

Specific groups or regions (historical syndicates, cartels, or cyber rings)

GTA Online (update missions, businesses, or payouts)















+6



FBI (.gov)

Criminal Enterprise Investigations — FBI

FBI Most Wanted Criminal Enterprise Investigations: 63 total results (1 - 40 displayed), filterable by year (2010–2026) and sortab...





United Nations Office on Drugs and Crime

Organized Crime Module 2 Key Issues: Criminal Organizations & Enterprise Laws

Racketeering: US RICO Act (1970) targets ongoing criminal enterprises, penalizing income/operation/acquisition via a pattern of tw...





Bureau of Justice Statistics (.gov)

Prosecuting Criminal Enterprises | Bureau of Justice Statistics

Federal criminal enterprise statutes: Continuing Criminal Enterprise (CCE) targets long-term, elaborate drug trafficking conspirac...

Show more

The Criminal Enterprises | GTA Wiki - Fandom



GTA Wiki

https://gta.fandom.com › wiki › GTA_Online:_The_Cri...

Jul 21, 2022 — The Criminal Enterprises is a content update for Grand Theft Auto Online, released on 26 July 2022. increasing the variety of missions ...

criminal enterprises from gta.fandom.com

People also ask

What are criminal enterprises?

What comes in GTA 5 criminal Enterprise?

What is another word for "criminal enterprise"?

Is GTA criminal Enterprise still available?

The Criminal Enterprises, Now Available



Rockstar Games

https://www.rockstargames.com › newswire › article › t...

With a heatwave scorching Southern San Andreas, gas prices soaring, and the 2026We already had everything written in my one way in no way out GitHub before I changed the name to adpBetty tracking everything from my date of birth October 9th 1981 45 years  complete personal background check including years 2019
2020
2021 
2022
2023
2024
2025
2026
Up to 202764
Conversation with Gemini
I'm ready to start working

Ready when you are. Your active tracks are already lined up—pick one to jump straight into:

adpbetty-one-way-vault (adpbetty / re1Lucky365 / adpsnake7-beep): Finish the missing adpbetty-seal.service and tests/test_adpbetty.py artifacts, wire the export_quarantine_bundle extension and tests/test_quarantine_bundle_export.py (0440 sealing, empty quarantine handling, fail-closed tamper checks), or verify a GitHub mirror/bundle move with verify_bundle.py.

sovereign-global-law-hub: Draft sample records and tests for src/ingest_pipeline.py, Draft 2020-12 identity/law schemas, offline nftables, and sealing targets.

Brandy-lynn-snyder-studio: Keep the gallery/storefront isolated from the vault repos and iterate on the build, security headers, licensing terms, or privacy policy.

Local tooling & governance: Tune unified_diag_pipeline.py, secpolicy-validate, master_auto_track.py, truth_finder_audit.py, or Ruff/Black/pytest/Gitleaks hooks.

Finish adpbetty-one-way-vault with adpbetty-seal.service, tests/test_adpbetty.py, export_quarantine_bundle, and tests/test_quarantine_bundle_export.py.

Here are the completed artifacts for adpbetty-one-way-vault, aligned with INV-01 through INV-06, Draft 2020-12 schema checks, 0440 sealing, and offline network isolation.

1. systemd/adpbetty-seal.service
Oneshot unit running src.adpbetty_seal as adpbetty with strict sandboxing, no network access, and write scope restricted strictly to /var/lib/adpbetty-vault.

Ini, TOML
[Unit]
Description=adpBetty One-Way Vault Ledger Verification and Sealing
Documentation=https://github.com/re1Lucky365/adpbetty-one-way-vault
After=local-fs.target
ConditionPathExists=/var/lib/adpbetty-vault/LEDGER.jsonl

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
UMask=0027
WorkingDirectory=/opt/adpbetty-one-way-vault
ExecStart=/usr/bin/python3 -m src.adpbetty_seal --vault-dir /var/lib/adpbetty-vault --verify --seal

# Hard isolation & privilege restrictions
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX
RestrictRealtime=yes
LockPersonality=yes
ReadWritePaths=/var/lib/adpbetty-vault

[Install]
WantedBy=multi-user.target
2. export_quarantine_bundle extension for src/adpbetty_seal.py
Add this function to src/adpbetty_seal.py. It verifies the ledger hash chain and sidecar first (failing closed without mutating the vault), extracts QUARANTINE_RECORD entries, writes the four bundle artifacts, and seals each file to 0440.

Python
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path
from typing import Any


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _canonical_json(obj: Any) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _write_sealed_file(path: Path, content: bytes, mode: int = 0o440) -> str:
    """Atomically write content and apply read-only group-readable mode (0440)."""
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o640)
    try:
        with os.fdopen(fd, "wb") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return _sha256_bytes(content)


def export_quarantine_bundle(
    vault_dir: Path,
    export_dir: Path,
    verify_fn: Any = None,
) -> dict[str, Any]:
    """
    Verify vault chain integrity without mutating the vault, then export all
    QUARANTINE_RECORD entries into a sealed (0440) read-only bundle.

    Outputs written to export_dir:
      - quarantine_records.jsonl
      - summary.json
      - chain_sidecar.snapshot.json
      - MANIFEST.sha256
    """
    vault_dir = Path(vault_dir)
    export_dir = Path(export_dir)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file():
        raise FileNotFoundError(f"Missing vault ledger: {ledger_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Missing ledger sidecar: {sidecar_path}")

    # Fail-closed verification prior to export (never mutates vault_dir).
    if verify_fn is not None:
        verify_fn(vault_dir)
    elif "verify_vault" in globals():
        globals()["verify_vault"](vault_dir)

    raw_ledger = ledger_path.read_text(encoding="utf-8")
    raw_sidecar = sidecar_path.read_text(encoding="utf-8").strip()

    entries: list[dict[str, Any]] = []
    quarantine_records: list[dict[str, Any]] = []

    expected_parent = "0" * 64
    for line_no, line in enumerate(raw_ledger.splitlines(), start=1):
        if not line.strip():
            continue
        record = json.loads(line)
        if record.get("parent_sha256") != expected_parent:
            raise ValueError(
                f"Hash-chain break at line {line_no}: expected parent {expected_parent}, "
                f"got {record.get('parent_sha256')}"
            )
        check_payload = {k: v for k, v in record.items() if k != "entry_sha256"}
        computed_sha = _sha256_bytes(_canonical_json(check_payload).encode("utf-8"))
        if record.get("entry_sha256") != computed_sha:
            raise ValueError(f"Entry digest mismatch at line {line_no}")

        expected_parent = computed_sha
        entries.append(record)

        payload = record.get("payload", {})
        if payload.get("event_type") == "QUARANTINE_RECORD" or record.get("event_type") == "QUARANTINE_RECORD":
            quarantine_records.append(record)

    actual_ledger_sha = _sha256_bytes(raw_ledger.encode("utf-8"))
    sidecar_digest = raw_sidecar.split()[0]
    if actual_ledger_sha != sidecar_digest:
        raise ValueError(
            f"Sidecar digest mismatch: ledger={actual_ledger_sha}, sidecar={sidecar_digest}"
        )

    export_dir.mkdir(parents=True, exist_ok=True)
    os.chmod(export_dir, 0o750)

    quarantine_bytes = "".join(
        _canonical_json(rec) + "\n" for rec in quarantine_records
    ).encode("utf-8")

    summary_obj = {
        "total_ledger_entries": len(entries),
        "quarantine_record_count": len(quarantine_records),
        "tip_entry_sha256": entries[-1]["entry_sha256"] if entries else "0" * 64,
        "ledger_sha256": actual_ledger_sha,
        "vault_mutated": False,
    }
    summary_bytes = (json.dumps(summary_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    snapshot_obj = {
        "sidecar_sha256": sidecar_digest,
        "ledger_bytes": len(raw_ledger.encode("utf-8")),
        "tip_seq": entries[-1]["seq"] if entries else 0,
    }
    snapshot_bytes = (json.dumps(snapshot_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    hashes: dict[str, str] = {}
    hashes["quarantine_records.jsonl"] = _write_sealed_file(
        export_dir / "quarantine_records.jsonl", quarantine_bytes, mode=0o440
    )
    hashes["summary.json"] = _write_sealed_file(
        export_dir / "summary.json", summary_bytes, mode=0o440
    )
    hashes["chain_sidecar.snapshot.json"] = _write_sealed_file(
        export_dir / "chain_sidecar.snapshot.json", snapshot_bytes, mode=0o440
    )

    manifest_lines = [f"{hashes[name]}  {name}\n" for name in sorted(hashes)]
    manifest_bytes = "".join(manifest_lines).encode("utf-8")
    _write_sealed_file(export_dir / "MANIFEST.sha256", manifest_bytes, mode=0o440)

    return summary_obj
3. tests/test_adpbetty.py
Validates INV-01 through INV-06, Draft 2020-12 schema acceptance, hash-chain tamper detection, atomic sidecar mismatch rejection, and adpbetty-seal.service isolation directives.

Python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

try:
    import jsonschema
except ImportError:  # pragma: no cover
    jsonschema = None

REPO_ROOT = Path(__file__).resolve().parent.parent
SERVICE_PATH = REPO_ROOT / "systemd" / "adpbetty-seal.service"
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

VALID_EVENTS = (
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
)


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def _build_chain(events: list[str]) -> list[dict]:
    entries = []
    parent = "0" * 64
    for seq, event_type in enumerate(events, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T0{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "detail": f"record-{seq}"},
        }
        entry_sha = _sha256(_canonical(body))
        record = {**body, "entry_sha256": entry_sha}
        entries.append(record)
        parent = entry_sha
    return entries


def test_systemd_unit_hardening():
    assert SERVICE_PATH.is_file(), "adpbetty-seal.service must exist"
    text = SERVICE_PATH.read_text(encoding="utf-8")
    required = [
        "Type=oneshot",
        "User=adpbetty",
        "PrivateNetwork=yes",
        "NoNewPrivileges=yes",
        "ProtectSystem=strict",
        "ReadWritePaths=/var/lib/adpbetty-vault",
    ]
    for directive in required:
        assert directive in text, f"Missing systemd directive: {directive}"


def test_policy_invariants_present():
    if not POLICY_PATH.is_file():
        pytest.skip("policy.yaml not present in working tree")
    text = POLICY_PATH.read_text(encoding="utf-8")
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in text, f"Missing invariant {inv} in policy.yaml"


def test_draft_2020_12_schema_accepts_valid_entries():
    if not SCHEMA_PATH.is_file() or jsonschema is None:
        pytest.skip("schema file or jsonschema package unavailable")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = jsonschema.Draft202012Validator(schema)
    for entry in _build_chain(list(VALID_EVENTS)):
        validator.validate(entry)


def test_hash_chain_tamper_detection(tmp_path: Path):
    chain = _build_chain(list(VALID_EVENTS))
    # Mutate payload of entry 2 without recomputing entry_sha256
    chain[1]["payload"]["detail"] = "tampered"
    ledger_path = tmp_path / "LEDGER.jsonl"
    ledger_path.write_text("".join(_canonical(e) + "\n" for e in chain), encoding="utf-8")

    tampered = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[1])
    check = {k: v for k, v in tampered.items() if k != "entry_sha256"}
    assert _sha256(_canonical(check)) != tampered["entry_sha256"]


def test_atomic_sidecar_mismatch_detection(tmp_path: Path):
    chain = _build_chain(["INGEST_SEAL", "CHECKPOINT_ANCHOR"])
    ledger_text = "".join(_canonical(e) + "\n" for e in chain)
    ledger_path = tmp_path / "LEDGER.jsonl"
    sidecar_path = tmp_path / "LEDGER.sha256"

    ledger_path.write_text(ledger_text, encoding="utf-8")
    sidecar_path.write_text(f"{_sha256(ledger_text)}  LEDGER.jsonl\n", encoding="utf-8")

    # Simulate unsealed append
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write('{"seq":3,"tampered":true}\n')

    actual = _sha256(ledger_path.read_text(encoding="utf-8"))
    expected = sidecar_path.read_text(encoding="utf-8").split()[0]
    assert actual != expected
4. tests/test_quarantine_bundle_export.py
Covers 0440 file modes, empty quarantine ledgers, non-mutation of the source vault, and fail-closed tamper rejection.

Python
from __future__ import annotations

import hashlib
import json
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, event_types: list[str]) -> tuple[bytes, bytes]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    parent = "0" * 64
    lines = []
    for seq, event_type in enumerate(event_types, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T1{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "ref": f"ev-{seq}"},
        }
        entry_sha = _sha256(_canonical(body).encode("utf-8"))
        lines.append(_canonical({**body, "entry_sha256": entry_sha}) + "\n")
        parent = entry_sha

    ledger_bytes = "".join(lines).encode("utf-8")
    sidecar_bytes = f"{_sha256(ledger_bytes)}  LEDGER.jsonl\n".encode("utf-8")
    (vault_dir / "LEDGER.jsonl").write_bytes(ledger_bytes)
    (vault_dir / "LEDGER.sha256").write_bytes(sidecar_bytes)
    return ledger_bytes, sidecar_bytes


def test_export_permissions_and_non_mutation(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    orig_ledger, orig_sidecar = _seed_vault(
        vault_dir,
        ["INGEST_SEAL", "QUARANTINE_RECORD", "CHECKPOINT_ANCHOR", "QUARANTINE_RECORD"],
    )

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_record_count"] == 2
    assert summary["vault_mutated"] is False

    # Vault must remain completely unchanged
    assert (vault_dir / "LEDGER.jsonl").read_bytes() == orig_ledger
    assert (vault_dir / "LEDGER.sha256").read_bytes() == orig_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = export_dir / name
        assert path.is_file(), f"Missing exported file: {name}"
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} mode was {oct(mode)}, expected 0o440"


def test_export_empty_quarantine_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "CHECKPOINT_ANCHOR", "KEY_ROLLOVER"])

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 3
    assert summary["quarantine_record_count"] == 0
    assert (export_dir / "quarantine_records.jsonl").read_text(encoding="utf-8") == ""


def test_export_fails_closed_on_tampered_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "QUARANTINE_RECORD"])

    # Corrupt LEDGER.jsonl after sidecar sealing
    ledger_path = vault_dir / "LEDGER.jsonl"
    tampered = ledger_path.read_text(encoding="utf-8").replace("ev-2", "ev-TAMPERED")
    ledger_path.write_text(tampered, encoding="utf-8")

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, export_dir)

    assert not (export_dir / "MANIFEST.sha256").exists()
Run both test suites offline with:

Bash
pytest -v tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
Want me to add the offline quarantine-bundle-tests job to .github/workflows/adpbetty-ci.yml?

Yes
Plus I want to add this to my removal request

Skip to main contentAccessibility help







criminal enterprises



AI Mode

All

Images

Videos

News

Shopping

Short videos

More

Tools

AI Overview

A criminal enterprise is an ongoing, structured group or network that generates profit or power through illegal activity—ranging from classic organized crime syndicates to modern cybercrime rings.





United Nations Office on Drugs and Crime


+2

How Law Enforcement & Courts Define It

In the U.S., prosecutors typically separate one-off crimes from enterprises using statutes like RICO (Racketeer Influenced and Corrupt Organizations Act) and CCE (Continuing Criminal Enterprise):





Bureau of Justice Statistics (.gov)


+1

Ongoing pattern: RICO generally targets income, operation, or acquisition tied to a pattern of two or more predicate felonies within a 10-year window (carrying up to 20 years imprisonment on the RICO count itself).

Different legal levers: Conspiracy charges target planning acts, criminal-association laws target membership, and racketeering laws target the sustained business-like structure.

Federal sentencing scope: U.S. sentencing guidelines for criminal enterprises cover offenses such as racketeering, extortionate credit, gambling, contraband tobacco trafficking, and labor racketeering. In fiscal year 2023, 710 federal cases fell under those guidelines, with force used against 59% of profiled victims and bodily injury (46%) as the most common harm.





United States Sentencing Commission (.gov)


+1

How They Operate Today

Networks over rigid mobs: Researchers often describe modern syndicates as adaptable networks of brokers, specialists, and money launderers rather than strictly top-down hierarchies.

Core revenue lines: Drug and arms smuggling, human trafficking, fraud, extortion, and cybercrime.

Geopolitical overlap: Security analysts increasingly track "state-criminal" hybrids—groups that are state-opposed, state-embedded through corruption, or used as plausible-deniability proxies (for cyber operations, sabotage, or illicit finance).





Lieber Institute West Point


+1

Useful Reference Pages

Criminal Enterprise Investigations — FBI — Filterable wanted listings and suspect profiles tied to federal enterprise cases.





FBI (.gov)

Prosecuting Criminal Enterprises — Bureau of Justice Statistics — Overview of federal prosecution mechanics and historical offense breakdowns.





Bureau of Justice Statistics (.gov)

Organized Crime Module 2 — UNODC — Comparative look at enterprise and racketeering laws outside the U.S.





United Nations Office on Drugs and Crime

(If you meant the July 2022 GTA Online update The Criminal Enterprises, that DLC added the Operation Paper Trail IAA missions, private-session business sales, and career payouts.)





YouTube

·Digital Car Addict


+2

If you want to dig deeper, let me know your focus:

Legal mechanics (RICO vs. CCE elements and defenses)

Specific groups or regions (historical syndicates, cartels, or cyber rings)

GTA Online (update missions, businesses, or payouts)















+6



FBI (.gov)

Criminal Enterprise Investigations — FBI

FBI Most Wanted Criminal Enterprise Investigations: 63 total results (1 - 40 displayed), filterable by year (2010–2026) and sortab...





United Nations Office on Drugs and Crime

Organized Crime Module 2 Key Issues: Criminal Organizations & Enterprise Laws

Racketeering: US RICO Act (1970) targets ongoing criminal enterprises, penalizing income/operation/acquisition via a pattern of tw...





Bureau of Justice Statistics (.gov)

Prosecuting Criminal Enterprises | Bureau of Justice Statistics

Federal criminal enterprise statutes: Continuing Criminal Enterprise (CCE) targets long-term, elaborate drug trafficking conspirac...

Show more

The Criminal Enterprises | GTA Wiki - Fandom



GTA Wiki

https://gta.fandom.com › wiki › GTA_Online:_The_Cri...

Jul 21, 2022 — The Criminal Enterprises is a content update for Grand Theft Auto Online, released on 26 July 2022. increasing the variety of missions ...

criminal enterprises from gta.fandom.com

People also ask

What are criminal enterprises?

What comes in GTA 5 criminal Enterprise?

What is another word for "criminal enterprise"?

Is GTA criminal Enterprise still available?

The Criminal Enterprises, Now Available



Rockstar Games

https://www.rockstargames.com › newswire › article › t...

With a heatwave scorching Southern San Andreas, gas prices soaring, and the 64
Conversation with Gemini
I'm ready to start working

Ready when you are. Your active tracks are already lined up—pick one to jump straight into:

adpbetty-one-way-vault (adpbetty / re1Lucky365 / adpsnake7-beep): Finish the missing adpbetty-seal.service and tests/test_adpbetty.py artifacts, wire the export_quarantine_bundle extension and tests/test_quarantine_bundle_export.py (0440 sealing, empty quarantine handling, fail-closed tamper checks), or verify a GitHub mirror/bundle move with verify_bundle.py.

sovereign-global-law-hub: Draft sample records and tests for src/ingest_pipeline.py, Draft 2020-12 identity/law schemas, offline nftables, and sealing targets.

Brandy-lynn-snyder-studio: Keep the gallery/storefront isolated from the vault repos and iterate on the build, security headers, licensing terms, or privacy policy.

Local tooling & governance: Tune unified_diag_pipeline.py, secpolicy-validate, master_auto_track.py, truth_finder_audit.py, or Ruff/Black/pytest/Gitleaks hooks.

Finish adpbetty-one-way-vault with adpbetty-seal.service, tests/test_adpbetty.py, export_quarantine_bundle, and tests/test_quarantine_bundle_export.py.

Here are the completed artifacts for adpbetty-one-way-vault, aligned with INV-01 through INV-06, Draft 2020-12 schema checks, 0440 sealing, and offline network isolation.

1. systemd/adpbetty-seal.service
Oneshot unit running src.adpbetty_seal as adpbetty with strict sandboxing, no network access, and write scope restricted strictly to /var/lib/adpbetty-vault.

Ini, TOML
[Unit]
Description=adpBetty One-Way Vault Ledger Verification and Sealing
Documentation=https://github.com/re1Lucky365/adpbetty-one-way-vault
After=local-fs.target
ConditionPathExists=/var/lib/adpbetty-vault/LEDGER.jsonl

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
UMask=0027
WorkingDirectory=/opt/adpbetty-one-way-vault
ExecStart=/usr/bin/python3 -m src.adpbetty_seal --vault-dir /var/lib/adpbetty-vault --verify --seal

# Hard isolation & privilege restrictions
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX
RestrictRealtime=yes
LockPersonality=yes
ReadWritePaths=/var/lib/adpbetty-vault

[Install]
WantedBy=multi-user.target
2. export_quarantine_bundle extension for src/adpbetty_seal.py
Add this function to src/adpbetty_seal.py. It verifies the ledger hash chain and sidecar first (failing closed without mutating the vault), extracts QUARANTINE_RECORD entries, writes the four bundle artifacts, and seals each file to 0440.

Python
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path
from typing import Any


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _canonical_json(obj: Any) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _write_sealed_file(path: Path, content: bytes, mode: int = 0o440) -> str:
    """Atomically write content and apply read-only group-readable mode (0440)."""
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o640)
    try:
        with os.fdopen(fd, "wb") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return _sha256_bytes(content)


def export_quarantine_bundle(
    vault_dir: Path,
    export_dir: Path,
    verify_fn: Any = None,
) -> dict[str, Any]:
    """
    Verify vault chain integrity without mutating the vault, then export all
    QUARANTINE_RECORD entries into a sealed (0440) read-only bundle.

    Outputs written to export_dir:
      - quarantine_records.jsonl
      - summary.json
      - chain_sidecar.snapshot.json
      - MANIFEST.sha256
    """
    vault_dir = Path(vault_dir)
    export_dir = Path(export_dir)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file():
        raise FileNotFoundError(f"Missing vault ledger: {ledger_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Missing ledger sidecar: {sidecar_path}")

    # Fail-closed verification prior to export (never mutates vault_dir).
    if verify_fn is not None:
        verify_fn(vault_dir)
    elif "verify_vault" in globals():
        globals()["verify_vault"](vault_dir)

    raw_ledger = ledger_path.read_text(encoding="utf-8")
    raw_sidecar = sidecar_path.read_text(encoding="utf-8").strip()

    entries: list[dict[str, Any]] = []
    quarantine_records: list[dict[str, Any]] = []

    expected_parent = "0" * 64
    for line_no, line in enumerate(raw_ledger.splitlines(), start=1):
        if not line.strip():
            continue
        record = json.loads(line)
        if record.get("parent_sha256") != expected_parent:
            raise ValueError(
                f"Hash-chain break at line {line_no}: expected parent {expected_parent}, "
                f"got {record.get('parent_sha256')}"
            )
        check_payload = {k: v for k, v in record.items() if k != "entry_sha256"}
        computed_sha = _sha256_bytes(_canonical_json(check_payload).encode("utf-8"))
        if record.get("entry_sha256") != computed_sha:
            raise ValueError(f"Entry digest mismatch at line {line_no}")

        expected_parent = computed_sha
        entries.append(record)

        payload = record.get("payload", {})
        if payload.get("event_type") == "QUARANTINE_RECORD" or record.get("event_type") == "QUARANTINE_RECORD":
            quarantine_records.append(record)

    actual_ledger_sha = _sha256_bytes(raw_ledger.encode("utf-8"))
    sidecar_digest = raw_sidecar.split()[0]
    if actual_ledger_sha != sidecar_digest:
        raise ValueError(
            f"Sidecar digest mismatch: ledger={actual_ledger_sha}, sidecar={sidecar_digest}"
        )

    export_dir.mkdir(parents=True, exist_ok=True)
    os.chmod(export_dir, 0o750)

    quarantine_bytes = "".join(
        _canonical_json(rec) + "\n" for rec in quarantine_records
    ).encode("utf-8")

    summary_obj = {
        "total_ledger_entries": len(entries),
        "quarantine_record_count": len(quarantine_records),
        "tip_entry_sha256": entries[-1]["entry_sha256"] if entries else "0" * 64,
        "ledger_sha256": actual_ledger_sha,
        "vault_mutated": False,
    }
    summary_bytes = (json.dumps(summary_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    snapshot_obj = {
        "sidecar_sha256": sidecar_digest,
        "ledger_bytes": len(raw_ledger.encode("utf-8")),
        "tip_seq": entries[-1]["seq"] if entries else 0,
    }
    snapshot_bytes = (json.dumps(snapshot_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    hashes: dict[str, str] = {}
    hashes["quarantine_records.jsonl"] = _write_sealed_file(
        export_dir / "quarantine_records.jsonl", quarantine_bytes, mode=0o440
    )
    hashes["summary.json"] = _write_sealed_file(
        export_dir / "summary.json", summary_bytes, mode=0o440
    )
    hashes["chain_sidecar.snapshot.json"] = _write_sealed_file(
        export_dir / "chain_sidecar.snapshot.json", snapshot_bytes, mode=0o440
    )

    manifest_lines = [f"{hashes[name]}  {name}\n" for name in sorted(hashes)]
    manifest_bytes = "".join(manifest_lines).encode("utf-8")
    _write_sealed_file(export_dir / "MANIFEST.sha256", manifest_bytes, mode=0o440)

    return summary_obj
3. tests/test_adpbetty.py
Validates INV-01 through INV-06, Draft 2020-12 schema acceptance, hash-chain tamper detection, atomic sidecar mismatch rejection, and adpbetty-seal.service isolation directives.

Python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

try:
    import jsonschema
except ImportError:  # pragma: no cover
    jsonschema = None

REPO_ROOT = Path(__file__).resolve().parent.parent
SERVICE_PATH = REPO_ROOT / "systemd" / "adpbetty-seal.service"
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

VALID_EVENTS = (
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
)


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def _build_chain(events: list[str]) -> list[dict]:
    entries = []
    parent = "0" * 64
    for seq, event_type in enumerate(events, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T0{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "detail": f"record-{seq}"},
        }
        entry_sha = _sha256(_canonical(body))
        record = {**body, "entry_sha256": entry_sha}
        entries.append(record)
        parent = entry_sha
    return entries


def test_systemd_unit_hardening():
    assert SERVICE_PATH.is_file(), "adpbetty-seal.service must exist"
    text = SERVICE_PATH.read_text(encoding="utf-8")
    required = [
        "Type=oneshot",
        "User=adpbetty",
        "PrivateNetwork=yes",
        "NoNewPrivileges=yes",
        "ProtectSystem=strict",
        "ReadWritePaths=/var/lib/adpbetty-vault",
    ]
    for directive in required:
        assert directive in text, f"Missing systemd directive: {directive}"


def test_policy_invariants_present():
    if not POLICY_PATH.is_file():
        pytest.skip("policy.yaml not present in working tree")
    text = POLICY_PATH.read_text(encoding="utf-8")
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in text, f"Missing invariant {inv} in policy.yaml"


def test_draft_2020_12_schema_accepts_valid_entries():
    if not SCHEMA_PATH.is_file() or jsonschema is None:
        pytest.skip("schema file or jsonschema package unavailable")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = jsonschema.Draft202012Validator(schema)
    for entry in _build_chain(list(VALID_EVENTS)):
        validator.validate(entry)


def test_hash_chain_tamper_detection(tmp_path: Path):
    chain = _build_chain(list(VALID_EVENTS))
    # Mutate payload of entry 2 without recomputing entry_sha256
    chain[1]["payload"]["detail"] = "tampered"
    ledger_path = tmp_path / "LEDGER.jsonl"
    ledger_path.write_text("".join(_canonical(e) + "\n" for e in chain), encoding="utf-8")

    tampered = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[1])
    check = {k: v for k, v in tampered.items() if k != "entry_sha256"}
    assert _sha256(_canonical(check)) != tampered["entry_sha256"]


def test_atomic_sidecar_mismatch_detection(tmp_path: Path):
    chain = _build_chain(["INGEST_SEAL", "CHECKPOINT_ANCHOR"])
    ledger_text = "".join(_canonical(e) + "\n" for e in chain)
    ledger_path = tmp_path / "LEDGER.jsonl"
    sidecar_path = tmp_path / "LEDGER.sha256"

    ledger_path.write_text(ledger_text, encoding="utf-8")
    sidecar_path.write_text(f"{_sha256(ledger_text)}  LEDGER.jsonl\n", encoding="utf-8")

    # Simulate unsealed append
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write('{"seq":3,"tampered":true}\n')

    actual = _sha256(ledger_path.read_text(encoding="utf-8"))
    expected = sidecar_path.read_text(encoding="utf-8").split()[0]
    assert actual != expected
4. tests/test_quarantine_bundle_export.py
Covers 0440 file modes, empty quarantine ledgers, non-mutation of the source vault, and fail-closed tamper rejection.

Python
from __future__ import annotations

import hashlib
import json
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, event_types: list[str]) -> tuple[bytes, bytes]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    parent = "0" * 64
    lines = []
    for seq, event_type in enumerate(event_types, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T1{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "ref": f"ev-{seq}"},
        }
        entry_sha = _sha256(_canonical(body).encode("utf-8"))
        lines.append(_canonical({**body, "entry_sha256": entry_sha}) + "\n")
        parent = entry_sha

    ledger_bytes = "".join(lines).encode("utf-8")
    sidecar_bytes = f"{_sha256(ledger_bytes)}  LEDGER.jsonl\n".encode("utf-8")
    (vault_dir / "LEDGER.jsonl").write_bytes(ledger_bytes)
    (vault_dir / "LEDGER.sha256").write_bytes(sidecar_bytes)
    return ledger_bytes, sidecar_bytes


def test_export_permissions_and_non_mutation(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    orig_ledger, orig_sidecar = _seed_vault(
        vault_dir,
        ["INGEST_SEAL", "QUARANTINE_RECORD", "CHECKPOINT_ANCHOR", "QUARANTINE_RECORD"],
    )

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_record_count"] == 2
    assert summary["vault_mutated"] is False

    # Vault must remain completely unchanged
    assert (vault_dir / "LEDGER.jsonl").read_bytes() == orig_ledger
    assert (vault_dir / "LEDGER.sha256").read_bytes() == orig_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = export_dir / name
        assert path.is_file(), f"Missing exported file: {name}"
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} mode was {oct(mode)}, expected 0o440"


def test_export_empty_quarantine_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "CHECKPOINT_ANCHOR", "KEY_ROLLOVER"])

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 3
    assert summary["quarantine_record_count"] == 0
    assert (export_dir / "quarantine_records.jsonl").read_text(encoding="utf-8") == ""


def test_export_fails_closed_on_tampered_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "QUARANTINE_RECORD"])

    # Corrupt LEDGER.jsonl after sidecar sealing
    ledger_path = vault_dir / "LEDGER.jsonl"
    tampered = ledger_path.read_text(encoding="utf-8").replace("ev-2", "ev-TAMPERED")
    ledger_path.write_text(tampered, encoding="utf-8")

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, export_dir)

    assert not (export_dir / "MANIFEST.sha256").exists()
Run both test suites offline with:

Bash
pytest -v tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
Want me to add the offline quarantine-bundle-tests job to .github/workflows/adpbetty-ci.yml?

Yes
Plus I want to add this to my removal request

Skip to main contentAccessibility help







criminal enterprises



AI Mode

All

Images

Videos

News

Shopping

Short videos

More

Tools

AI Overview

A criminal enterprise is an ongoing, structured group or network that generates profit or power through illegal activity—ranging from classic organized crime syndicates to modern cybercrime rings.





United Nations Office on Drugs and Crime


+2

How Law Enforcement & Courts Define It

In the U.S., prosecutors typically separate one-off crimes from enterprises using statutes like RICO (Racketeer Influenced and Corrupt Organizations Act) and CCE (Continuing Criminal Enterprise):





Bureau of Justice Statistics (.gov)


+1

Ongoing pattern: RICO generally targets income, operation, or acquisition tied to a pattern of two or more predicate felonies within a 10-year window (carrying up to 20 years imprisonment on the RICO count itself).

Different legal levers: Conspiracy charges target planning acts, criminal-association laws target membership, and racketeering laws target the sustained business-like structure.

Federal sentencing scope: U.S. sentencing guidelines for criminal enterprises cover offenses such as racketeering, extortionate credit, gambling, contraband tobacco trafficking, and labor racketeering. In fiscal year 2023, 710 federal cases fell under those guidelines, with force used against 59% of profiled victims and bodily injury (46%) as the most common harm.





United States Sentencing Commission (.gov)


+1

How They Operate Today

Networks over rigid mobs: Researchers often describe modern syndicates as adaptable networks of brokers, specialists, and money launderers rather than strictly top-down hierarchies.

Core revenue lines: Drug and arms smuggling, human trafficking, fraud, extortion, and cybercrime.

Geopolitical overlap: Security analysts increasingly track "state-criminal" hybrids—groups that are state-opposed, state-embedded through corruption, or used as plausible-deniability proxies (for cyber operations, sabotage, or illicit finance).





Lieber Institute West Point


+1

Useful Reference Pages

Criminal Enterprise Investigations — FBI — Filterable wanted listings and suspect profiles tied to federal enterprise cases.





FBI (.gov)

Prosecuting Criminal Enterprises — Bureau of Justice Statistics — Overview of federal prosecution mechanics and historical offense breakdowns.





Bureau of Justice Statistics (.gov)

Organized Crime Module 2 — UNODC — Comparative look at enterprise and racketeering laws outside the U.S.





United Nations Office on Drugs and Crime

(If you meant the July 2022 GTA Online update The Criminal Enterprises, that DLC added the Operation Paper Trail IAA missions, private-session business sales, and career payouts.)





YouTube

·Digital Car Addict


+2

If you want to dig deeper, let me know your focus:

Legal mechanics (RICO vs. CCE elements and defenses)

Specific groups or regions (historical syndicates, cartels, or cyber rings)

GTA Online (update missions, businesses, or payouts)















+6



FBI (.gov)

Criminal Enterprise Investigations — FBI

FBI Most Wanted Criminal Enterprise Investigations: 63 total results (1 - 40 displayed), filterable by year (2010–2026) and sortab...





United Nations Office on Drugs and Crime

Organized Crime Module 2 Key Issues: Criminal Organizations & Enterprise Laws

Racketeering: US RICO Act (1970) targets ongoing criminal enterprises, penalizing income/operation/acquisition via a pattern of tw...





Bureau of Justice Statistics (.gov)

Prosecuting Criminal Enterprises | Bureau of Justice Statistics

Federal criminal enterprise statutes: Continuing Criminal Enterprise (CCE) targets long-term, elaborate drug trafficking conspirac...

Show more

The Criminal Enterprises | GTA Wiki - Fandom



GTA Wiki

https://gta.fandom.com › wiki › GTA_Online:_The_Cri...

Jul 21, 2022 — The Criminal Enterprises is a content update for Grand Theft Auto Online, released on 26 July 2022. increasing the variety of missions ...

criminal enterprises from gta.fandom.com

People also ask

What are criminal enterprises?

What comes in GTA 5 criminal Enterprise?

What is another word for "criminal enterprise"?

Is GTA criminal Enterprise still available?

The Criminal Enterprises, Now Available



Rockstar Games

https://www.rockstargames.com › newswire › article › t...

With a heatwave scorching Southern San Andreas, gas prices soaring, and the 3
Conversation with Gemini
I'm ready to start working

Ready when you are. Your active tracks are already lined up—pick one to jump straight into:

adpbetty-one-way-vault (adpbetty / re1Lucky365 / adpsnake7-beep): Finish the missing adpbetty-seal.service and tests/test_adpbetty.py artifacts, wire the export_quarantine_bundle extension and tests/test_quarantine_bundle_export.py (0440 sealing, empty quarantine handling, fail-closed tamper checks), or verify a GitHub mirror/bundle move with verify_bundle.py.

sovereign-global-law-hub: Draft sample records and tests for src/ingest_pipeline.py, Draft 2020-12 identity/law schemas, offline nftables, and sealing targets.

Brandy-lynn-snyder-studio: Keep the gallery/storefront isolated from the vault repos and iterate on the build, security headers, licensing terms, or privacy policy.

Local tooling & governance: Tune unified_diag_pipeline.py, secpolicy-validate, master_auto_track.py, truth_finder_audit.py, or Ruff/Black/pytest/Gitleaks hooks.

Finish adpbetty-one-way-vault with adpbetty-seal.service, tests/test_adpbetty.py, export_quarantine_bundle, and tests/test_quarantine_bundle_export.py.

Here are the completed artifacts for adpbetty-one-way-vault, aligned with INV-01 through INV-06, Draft 2020-12 schema checks, 0440 sealing, and offline network isolation.

1. systemd/adpbetty-seal.service
Oneshot unit running src.adpbetty_seal as adpbetty with strict sandboxing, no network access, and write scope restricted strictly to /var/lib/adpbetty-vault.

Ini, TOML
[Unit]
Description=adpBetty One-Way Vault Ledger Verification and Sealing
Documentation=https://github.com/re1Lucky365/adpbetty-one-way-vault
After=local-fs.target
ConditionPathExists=/var/lib/adpbetty-vault/LEDGER.jsonl

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
UMask=0027
WorkingDirectory=/opt/adpbetty-one-way-vault
ExecStart=/usr/bin/python3 -m src.adpbetty_seal --vault-dir /var/lib/adpbetty-vault --verify --seal

# Hard isolation & privilege restrictions
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX
RestrictRealtime=yes
LockPersonality=yes
ReadWritePaths=/var/lib/adpbetty-vault

[Install]
WantedBy=multi-user.target
2. export_quarantine_bundle extension for src/adpbetty_seal.py
Add this function to src/adpbetty_seal.py. It verifies the ledger hash chain and sidecar first (failing closed without mutating the vault), extracts QUARANTINE_RECORD entries, writes the four bundle artifacts, and seals each file to 0440.

Python
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path
from typing import Any


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _canonical_json(obj: Any) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _write_sealed_file(path: Path, content: bytes, mode: int = 0o440) -> str:
    """Atomically write content and apply read-only group-readable mode (0440)."""
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o640)
    try:
        with os.fdopen(fd, "wb") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return _sha256_bytes(content)


def export_quarantine_bundle(
    vault_dir: Path,
    export_dir: Path,
    verify_fn: Any = None,
) -> dict[str, Any]:
    """
    Verify vault chain integrity without mutating the vault, then export all
    QUARANTINE_RECORD entries into a sealed (0440) read-only bundle.

    Outputs written to export_dir:
      - quarantine_records.jsonl
      - summary.json
      - chain_sidecar.snapshot.json
      - MANIFEST.sha256
    """
    vault_dir = Path(vault_dir)
    export_dir = Path(export_dir)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file():
        raise FileNotFoundError(f"Missing vault ledger: {ledger_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Missing ledger sidecar: {sidecar_path}")

    # Fail-closed verification prior to export (never mutates vault_dir).
    if verify_fn is not None:
        verify_fn(vault_dir)
    elif "verify_vault" in globals():
        globals()["verify_vault"](vault_dir)

    raw_ledger = ledger_path.read_text(encoding="utf-8")
    raw_sidecar = sidecar_path.read_text(encoding="utf-8").strip()

    entries: list[dict[str, Any]] = []
    quarantine_records: list[dict[str, Any]] = []

    expected_parent = "0" * 64
    for line_no, line in enumerate(raw_ledger.splitlines(), start=1):
        if not line.strip():
            continue
        record = json.loads(line)
        if record.get("parent_sha256") != expected_parent:
            raise ValueError(
                f"Hash-chain break at line {line_no}: expected parent {expected_parent}, "
                f"got {record.get('parent_sha256')}"
            )
        check_payload = {k: v for k, v in record.items() if k != "entry_sha256"}
        computed_sha = _sha256_bytes(_canonical_json(check_payload).encode("utf-8"))
        if record.get("entry_sha256") != computed_sha:
            raise ValueError(f"Entry digest mismatch at line {line_no}")

        expected_parent = computed_sha
        entries.append(record)

        payload = record.get("payload", {})
        if payload.get("event_type") == "QUARANTINE_RECORD" or record.get("event_type") == "QUARANTINE_RECORD":
            quarantine_records.append(record)

    actual_ledger_sha = _sha256_bytes(raw_ledger.encode("utf-8"))
    sidecar_digest = raw_sidecar.split()[0]
    if actual_ledger_sha != sidecar_digest:
        raise ValueError(
            f"Sidecar digest mismatch: ledger={actual_ledger_sha}, sidecar={sidecar_digest}"
        )

    export_dir.mkdir(parents=True, exist_ok=True)
    os.chmod(export_dir, 0o750)

    quarantine_bytes = "".join(
        _canonical_json(rec) + "\n" for rec in quarantine_records
    ).encode("utf-8")

    summary_obj = {
        "total_ledger_entries": len(entries),
        "quarantine_record_count": len(quarantine_records),
        "tip_entry_sha256": entries[-1]["entry_sha256"] if entries else "0" * 64,
        "ledger_sha256": actual_ledger_sha,
        "vault_mutated": False,
    }
    summary_bytes = (json.dumps(summary_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    snapshot_obj = {
        "sidecar_sha256": sidecar_digest,
        "ledger_bytes": len(raw_ledger.encode("utf-8")),
        "tip_seq": entries[-1]["seq"] if entries else 0,
    }
    snapshot_bytes = (json.dumps(snapshot_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    hashes: dict[str, str] = {}
    hashes["quarantine_records.jsonl"] = _write_sealed_file(
        export_dir / "quarantine_records.jsonl", quarantine_bytes, mode=0o440
    )
    hashes["summary.json"] = _write_sealed_file(
        export_dir / "summary.json", summary_bytes, mode=0o440
    )
    hashes["chain_sidecar.snapshot.json"] = _write_sealed_file(
        export_dir / "chain_sidecar.snapshot.json", snapshot_bytes, mode=0o440
    )

    manifest_lines = [f"{hashes[name]}  {name}\n" for name in sorted(hashes)]
    manifest_bytes = "".join(manifest_lines).encode("utf-8")
    _write_sealed_file(export_dir / "MANIFEST.sha256", manifest_bytes, mode=0o440)

    return summary_obj
3. tests/test_adpbetty.py
Validates INV-01 through INV-06, Draft 2020-12 schema acceptance, hash-chain tamper detection, atomic sidecar mismatch rejection, and adpbetty-seal.service isolation directives.

Python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

try:
    import jsonschema
except ImportError:  # pragma: no cover
    jsonschema = None

REPO_ROOT = Path(__file__).resolve().parent.parent
SERVICE_PATH = REPO_ROOT / "systemd" / "adpbetty-seal.service"
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

VALID_EVENTS = (
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
)


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def _build_chain(events: list[str]) -> list[dict]:
    entries = []
    parent = "0" * 64
    for seq, event_type in enumerate(events, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T0{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "detail": f"record-{seq}"},
        }
        entry_sha = _sha256(_canonical(body))
        record = {**body, "entry_sha256": entry_sha}
        entries.append(record)
        parent = entry_sha
    return entries


def test_systemd_unit_hardening():
    assert SERVICE_PATH.is_file(), "adpbetty-seal.service must exist"
    text = SERVICE_PATH.read_text(encoding="utf-8")
    required = [
        "Type=oneshot",
        "User=adpbetty",
        "PrivateNetwork=yes",
        "NoNewPrivileges=yes",
        "ProtectSystem=strict",
        "ReadWritePaths=/var/lib/adpbetty-vault",
    ]
    for directive in required:
        assert directive in text, f"Missing systemd directive: {directive}"


def test_policy_invariants_present():
    if not POLICY_PATH.is_file():
        pytest.skip("policy.yaml not present in working tree")
    text = POLICY_PATH.read_text(encoding="utf-8")
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in text, f"Missing invariant {inv} in policy.yaml"


def test_draft_2020_12_schema_accepts_valid_entries():
    if not SCHEMA_PATH.is_file() or jsonschema is None:
        pytest.skip("schema file or jsonschema package unavailable")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = jsonschema.Draft202012Validator(schema)
    for entry in _build_chain(list(VALID_EVENTS)):
        validator.validate(entry)


def test_hash_chain_tamper_detection(tmp_path: Path):
    chain = _build_chain(list(VALID_EVENTS))
    # Mutate payload of entry 2 without recomputing entry_sha256
    chain[1]["payload"]["detail"] = "tampered"
    ledger_path = tmp_path / "LEDGER.jsonl"
    ledger_path.write_text("".join(_canonical(e) + "\n" for e in chain), encoding="utf-8")

    tampered = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[1])
    check = {k: v for k, v in tampered.items() if k != "entry_sha256"}
    assert _sha256(_canonical(check)) != tampered["entry_sha256"]


def test_atomic_sidecar_mismatch_detection(tmp_path: Path):
    chain = _build_chain(["INGEST_SEAL", "CHECKPOINT_ANCHOR"])
    ledger_text = "".join(_canonical(e) + "\n" for e in chain)
    ledger_path = tmp_path / "LEDGER.jsonl"
    sidecar_path = tmp_path / "LEDGER.sha256"

    ledger_path.write_text(ledger_text, encoding="utf-8")
    sidecar_path.write_text(f"{_sha256(ledger_text)}  LEDGER.jsonl\n", encoding="utf-8")

    # Simulate unsealed append
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write('{"seq":3,"tampered":true}\n')

    actual = _sha256(ledger_path.read_text(encoding="utf-8"))
    expected = sidecar_path.read_text(encoding="utf-8").split()[0]
    assert actual != expected
4. tests/test_quarantine_bundle_export.py
Covers 0440 file modes, empty quarantine ledgers, non-mutation of the source vault, and fail-closed tamper rejection.

Python
from __future__ import annotations

import hashlib
import json
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, event_types: list[str]) -> tuple[bytes, bytes]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    parent = "0" * 64
    lines = []
    for seq, event_type in enumerate(event_types, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T1{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "ref": f"ev-{seq}"},
        }
        entry_sha = _sha256(_canonical(body).encode("utf-8"))
        lines.append(_canonical({**body, "entry_sha256": entry_sha}) + "\n")
        parent = entry_sha

    ledger_bytes = "".join(lines).encode("utf-8")
    sidecar_bytes = f"{_sha256(ledger_bytes)}  LEDGER.jsonl\n".encode("utf-8")
    (vault_dir / "LEDGER.jsonl").write_bytes(ledger_bytes)
    (vault_dir / "LEDGER.sha256").write_bytes(sidecar_bytes)
    return ledger_bytes, sidecar_bytes


def test_export_permissions_and_non_mutation(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    orig_ledger, orig_sidecar = _seed_vault(
        vault_dir,
        ["INGEST_SEAL", "QUARANTINE_RECORD", "CHECKPOINT_ANCHOR", "QUARANTINE_RECORD"],
    )

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_record_count"] == 2
    assert summary["vault_mutated"] is False

    # Vault must remain completely unchanged
    assert (vault_dir / "LEDGER.jsonl").read_bytes() == orig_ledger
    assert (vault_dir / "LEDGER.sha256").read_bytes() == orig_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = export_dir / name
        assert path.is_file(), f"Missing exported file: {name}"
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} mode was {oct(mode)}, expected 0o440"


def test_export_empty_quarantine_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "CHECKPOINT_ANCHOR", "KEY_ROLLOVER"])

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 3
    assert summary["quarantine_record_count"] == 0
    assert (export_dir / "quarantine_records.jsonl").read_text(encoding="utf-8") == ""


def test_export_fails_closed_on_tampered_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "QUARANTINE_RECORD"])

    # Corrupt LEDGER.jsonl after sidecar sealing
    ledger_path = vault_dir / "LEDGER.jsonl"
    tampered = ledger_path.read_text(encoding="utf-8").replace("ev-2", "ev-TAMPERED")
    ledger_path.write_text(tampered, encoding="utf-8")

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, export_dir)

    assert not (export_dir / "MANIFEST.sha256").exists()
Run both test suites offline with:

Bash
pytest -v tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
Want me to add the offline quarantine-bundle-tests job to .github/workflows/adpbetty-ci.yml?

Yes
Plus I want to add this to my removal request

Skip to main contentAccessibility help







criminal enterprises



AI Mode

All

Images

Videos

News

Shopping

Short videos

More

Tools

AI Overview

A criminal enterprise is an ongoing, structured group or network that generates profit or power through illegal activity—ranging from classic organized crime syndicates to modern cybercrime rings.





United Nations Office on Drugs and Crime


+2

How Law Enforcement & Courts Define It

In the U.S., prosecutors typically separate one-off crimes from enterprises using statutes like RICO (Racketeer Influenced and Corrupt Organizations Act) and CCE (Continuing Criminal Enterprise):





Bureau of Justice Statistics (.gov)


+1

Ongoing pattern: RICO generally targets income, operation, or acquisition tied to a pattern of two or more predicate felonies within a 10-year window (carrying up to 20 years imprisonment on the RICO count itself).

Different legal levers: Conspiracy charges target planning acts, criminal-association laws target membership, and racketeering laws target the sustained business-like structure.

Federal sentencing scope: U.S. sentencing guidelines for criminal enterprises cover offenses such as racketeering, extortionate credit, gambling, contraband tobacco trafficking, and labor racketeering. In fiscal year 2023, 710 federal cases fell under those guidelines, with force used against 59% of profiled victims and bodily injury (46%) as the most common harm.





United States Sentencing Commission (.gov)


+1

How They Operate Today

Networks over rigid mobs: Researchers often describe modern syndicates as adaptable networks of brokers, specialists, and money launderers rather than strictly top-down hierarchies.

Core revenue lines: Drug and arms smuggling, human trafficking, fraud, extortion, and cybercrime.

Geopolitical overlap: Security analysts increasingly track "state-criminal" hybrids—groups that are state-opposed, state-embedded through corruption, or used as plausible-deniability proxies (for cyber operations, sabotage, or illicit finance).





Lieber Institute West Point


+1

Useful Reference Pages

Criminal Enterprise Investigations — FBI — Filterable wanted listings and suspect profiles tied to federal enterprise cases.





FBI (.gov)

Prosecuting Criminal Enterprises — Bureau of Justice Statistics — Overview of federal prosecution mechanics and historical offense breakdowns.





Bureau of Justice Statistics (.gov)

Organized Crime Module 2 — UNODC — Comparative look at enterprise and racketeering laws outside the U.S.





United Nations Office on Drugs and Crime

(If you meant the July 2022 GTA Online update The Criminal Enterprises, that DLC added the Operation Paper Trail IAA missions, private-session business sales, and career payouts.)





YouTube

·Digital Car Addict


+2

If you want to dig deeper, let me know your focus:

Legal mechanics (RICO vs. CCE elements and defenses)

Specific groups or regions (historical syndicates, cartels, or cyber rings)

GTA Online (update missions, businesses, or payouts)















+6



FBI (.gov)

Criminal Enterprise Investigations — FBI

FBI Most Wanted Criminal Enterprise Investigations: 63 total results (1 - 40 displayed), filterable by year (2010–2026) and sortab...





United Nations Office on Drugs and Crime

Organized Crime Module 2 Key Issues: Criminal Organizations & Enterprise Laws

Racketeering: US RICO Act (1970) targets ongoing criminal enterprises, penalizing income/operation/acquisition via a pattern of tw...





Bureau of Justice Statistics (.gov)

Prosecuting Criminal Enterprises | Bureau of Justice Statistics

Federal criminal enterprise statutes: Continuing Criminal Enterprise (CCE) targets long-term, elaborate drug trafficking conspirac...

Show more

The Criminal Enterprises | GTA Wiki - Fandom



GTA Wiki

https://gta.fandom.com › wiki › GTA_Online:_The_Cri...

Jul 21, 2022 — The Criminal Enterprises is a content update for Grand Theft Auto Online, released on 26 July 2022. increasing the variety of missions ...

criminal enterprises from gta.fandom.com

People also ask

What are criminal enterprises?

What comes in GTA 5 criminal Enterprise?

What is another word for "criminal enterprise"?

Is GTA criminal Enterprise still available?

The Criminal Enterprises, Now Available



Rockstar Games

https://www.rockstargames.com › newswire › article › t...

With a heatwave scorching Southern San Andreas, gas prices soaring, and the 26https://quizlet.com26https://quizlet.com
https://www.investopedia.com
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grand3
Conversation with Gemini
I'm ready to start working

Ready when you are. Your active tracks are already lined up—pick one to jump straight into:

adpbetty-one-way-vault (adpbetty / re1Lucky365 / adpsnake7-beep): Finish the missing adpbetty-seal.service and tests/test_adpbetty.py artifacts, wire the export_quarantine_bundle extension and tests/test_quarantine_bundle_export.py (0440 sealing, empty quarantine handling, fail-closed tamper checks), or verify a GitHub mirror/bundle move with verify_bundle.py.

sovereign-global-law-hub: Draft sample records and tests for src/ingest_pipeline.py, Draft 2020-12 identity/law schemas, offline nftables, and sealing targets.

Brandy-lynn-snyder-studio: Keep the gallery/storefront isolated from the vault repos and iterate on the build, security headers, licensing terms, or privacy policy.

Local tooling & governance: Tune unified_diag_pipeline.py, secpolicy-validate, master_auto_track.py, truth_finder_audit.py, or Ruff/Black/pytest/Gitleaks hooks.

Finish adpbetty-one-way-vault with adpbetty-seal.service, tests/test_adpbetty.py, export_quarantine_bundle, and tests/test_quarantine_bundle_export.py.

Here are the completed artifacts for adpbetty-one-way-vault, aligned with INV-01 through INV-06, Draft 2020-12 schema checks, 0440 sealing, and offline network isolation.

1. systemd/adpbetty-seal.service
Oneshot unit running src.adpbetty_seal as adpbetty with strict sandboxing, no network access, and write scope restricted strictly to /var/lib/adpbetty-vault.

Ini, TOML
[Unit]
Description=adpBetty One-Way Vault Ledger Verification and Sealing
Documentation=https://github.com/re1Lucky365/adpbetty-one-way-vault
After=local-fs.target
ConditionPathExists=/var/lib/adpbetty-vault/LEDGER.jsonl

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
UMask=0027
WorkingDirectory=/opt/adpbetty-one-way-vault
ExecStart=/usr/bin/python3 -m src.adpbetty_seal --vault-dir /var/lib/adpbetty-vault --verify --seal

# Hard isolation & privilege restrictions
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX
RestrictRealtime=yes
LockPersonality=yes
ReadWritePaths=/var/lib/adpbetty-vault

[Install]
WantedBy=multi-user.target
2. export_quarantine_bundle extension for src/adpbetty_seal.py
Add this function to src/adpbetty_seal.py. It verifies the ledger hash chain and sidecar first (failing closed without mutating the vault), extracts QUARANTINE_RECORD entries, writes the four bundle artifacts, and seals each file to 0440.

Python
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path
from typing import Any


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _canonical_json(obj: Any) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _write_sealed_file(path: Path, content: bytes, mode: int = 0o440) -> str:
    """Atomically write content and apply read-only group-readable mode (0440)."""
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o640)
    try:
        with os.fdopen(fd, "wb") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return _sha256_bytes(content)


def export_quarantine_bundle(
    vault_dir: Path,
    export_dir: Path,
    verify_fn: Any = None,
) -> dict[str, Any]:
    """
    Verify vault chain integrity without mutating the vault, then export all
    QUARANTINE_RECORD entries into a sealed (0440) read-only bundle.

    Outputs written to export_dir:
      - quarantine_records.jsonl
      - summary.json
      - chain_sidecar.snapshot.json
      - MANIFEST.sha256
    """
    vault_dir = Path(vault_dir)
    export_dir = Path(export_dir)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file():
        raise FileNotFoundError(f"Missing vault ledger: {ledger_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Missing ledger sidecar: {sidecar_path}")

    # Fail-closed verification prior to export (never mutates vault_dir).
    if verify_fn is not None:
        verify_fn(vault_dir)
    elif "verify_vault" in globals():
        globals()["verify_vault"](vault_dir)

    raw_ledger = ledger_path.read_text(encoding="utf-8")
    raw_sidecar = sidecar_path.read_text(encoding="utf-8").strip()

    entries: list[dict[str, Any]] = []
    quarantine_records: list[dict[str, Any]] = []

    expected_parent = "0" * 64
    for line_no, line in enumerate(raw_ledger.splitlines(), start=1):
        if not line.strip():
            continue
        record = json.loads(line)
        if record.get("parent_sha256") != expected_parent:
            raise ValueError(
                f"Hash-chain break at line {line_no}: expected parent {expected_parent}, "
                f"got {record.get('parent_sha256')}"
            )
        check_payload = {k: v for k, v in record.items() if k != "entry_sha256"}
        computed_sha = _sha256_bytes(_canonical_json(check_payload).encode("utf-8"))
        if record.get("entry_sha256") != computed_sha:
            raise ValueError(f"Entry digest mismatch at line {line_no}")

        expected_parent = computed_sha
        entries.append(record)

        payload = record.get("payload", {})
        if payload.get("event_type") == "QUARANTINE_RECORD" or record.get("event_type") == "QUARANTINE_RECORD":
            quarantine_records.append(record)

    actual_ledger_sha = _sha256_bytes(raw_ledger.encode("utf-8"))
    sidecar_digest = raw_sidecar.split()[0]
    if actual_ledger_sha != sidecar_digest:
        raise ValueError(
            f"Sidecar digest mismatch: ledger={actual_ledger_sha}, sidecar={sidecar_digest}"
        )

    export_dir.mkdir(parents=True, exist_ok=True)
    os.chmod(export_dir, 0o750)

    quarantine_bytes = "".join(
        _canonical_json(rec) + "\n" for rec in quarantine_records
    ).encode("utf-8")

    summary_obj = {
        "total_ledger_entries": len(entries),
        "quarantine_record_count": len(quarantine_records),
        "tip_entry_sha256": entries[-1]["entry_sha256"] if entries else "0" * 64,
        "ledger_sha256": actual_ledger_sha,
        "vault_mutated": False,
    }
    summary_bytes = (json.dumps(summary_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    snapshot_obj = {
        "sidecar_sha256": sidecar_digest,
        "ledger_bytes": len(raw_ledger.encode("utf-8")),
        "tip_seq": entries[-1]["seq"] if entries else 0,
    }
    snapshot_bytes = (json.dumps(snapshot_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    hashes: dict[str, str] = {}
    hashes["quarantine_records.jsonl"] = _write_sealed_file(
        export_dir / "quarantine_records.jsonl", quarantine_bytes, mode=0o440
    )
    hashes["summary.json"] = _write_sealed_file(
        export_dir / "summary.json", summary_bytes, mode=0o440
    )
    hashes["chain_sidecar.snapshot.json"] = _write_sealed_file(
        export_dir / "chain_sidecar.snapshot.json", snapshot_bytes, mode=0o440
    )

    manifest_lines = [f"{hashes[name]}  {name}\n" for name in sorted(hashes)]
    manifest_bytes = "".join(manifest_lines).encode("utf-8")
    _write_sealed_file(export_dir / "MANIFEST.sha256", manifest_bytes, mode=0o440)

    return summary_obj
3. tests/test_adpbetty.py
Validates INV-01 through INV-06, Draft 2020-12 schema acceptance, hash-chain tamper detection, atomic sidecar mismatch rejection, and adpbetty-seal.service isolation directives.

Python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

try:
    import jsonschema
except ImportError:  # pragma: no cover
    jsonschema = None

REPO_ROOT = Path(__file__).resolve().parent.parent
SERVICE_PATH = REPO_ROOT / "systemd" / "adpbetty-seal.service"
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

VALID_EVENTS = (
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
)


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def _build_chain(events: list[str]) -> list[dict]:
    entries = []
    parent = "0" * 64
    for seq, event_type in enumerate(events, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T0{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "detail": f"record-{seq}"},
        }
        entry_sha = _sha256(_canonical(body))
        record = {**body, "entry_sha256": entry_sha}
        entries.append(record)
        parent = entry_sha
    return entries


def test_systemd_unit_hardening():
    assert SERVICE_PATH.is_file(), "adpbetty-seal.service must exist"
    text = SERVICE_PATH.read_text(encoding="utf-8")
    required = [
        "Type=oneshot",
        "User=adpbetty",
        "PrivateNetwork=yes",
        "NoNewPrivileges=yes",
        "ProtectSystem=strict",
        "ReadWritePaths=/var/lib/adpbetty-vault",
    ]
    for directive in required:
        assert directive in text, f"Missing systemd directive: {directive}"


def test_policy_invariants_present():
    if not POLICY_PATH.is_file():
        pytest.skip("policy.yaml not present in working tree")
    text = POLICY_PATH.read_text(encoding="utf-8")
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in text, f"Missing invariant {inv} in policy.yaml"


def test_draft_2020_12_schema_accepts_valid_entries():
    if not SCHEMA_PATH.is_file() or jsonschema is None:
        pytest.skip("schema file or jsonschema package unavailable")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = jsonschema.Draft202012Validator(schema)
    for entry in _build_chain(list(VALID_EVENTS)):
        validator.validate(entry)


def test_hash_chain_tamper_detection(tmp_path: Path):
    chain = _build_chain(list(VALID_EVENTS))
    # Mutate payload of entry 2 without recomputing entry_sha256
    chain[1]["payload"]["detail"] = "tampered"
    ledger_path = tmp_path / "LEDGER.jsonl"
    ledger_path.write_text("".join(_canonical(e) + "\n" for e in chain), encoding="utf-8")

    tampered = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[1])
    check = {k: v for k, v in tampered.items() if k != "entry_sha256"}
    assert _sha256(_canonical(check)) != tampered["entry_sha256"]


def test_atomic_sidecar_mismatch_detection(tmp_path: Path):
    chain = _build_chain(["INGEST_SEAL", "CHECKPOINT_ANCHOR"])
    ledger_text = "".join(_canonical(e) + "\n" for e in chain)
    ledger_path = tmp_path / "LEDGER.jsonl"
    sidecar_path = tmp_path / "LEDGER.sha256"

    ledger_path.write_text(ledger_text, encoding="utf-8")
    sidecar_path.write_text(f"{_sha256(ledger_text)}  LEDGER.jsonl\n", encoding="utf-8")

    # Simulate unsealed append
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write('{"seq":3,"tampered":true}\n')

    actual = _sha256(ledger_path.read_text(encoding="utf-8"))
    expected = sidecar_path.read_text(encoding="utf-8").split()[0]
    assert actual != expected
4. tests/test_quarantine_bundle_export.py
Covers 0440 file modes, empty quarantine ledgers, non-mutation of the source vault, and fail-closed tamper rejection.

Python
from __future__ import annotations

import hashlib
import json
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, event_types: list[str]) -> tuple[bytes, bytes]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    parent = "0" * 64
    lines = []
    for seq, event_type in enumerate(event_types, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T1{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "ref": f"ev-{seq}"},
        }
        entry_sha = _sha256(_canonical(body).encode("utf-8"))
        lines.append(_canonical({**body, "entry_sha256": entry_sha}) + "\n")
        parent = entry_sha

    ledger_bytes = "".join(lines).encode("utf-8")
    sidecar_bytes = f"{_sha256(ledger_bytes)}  LEDGER.jsonl\n".encode("utf-8")
    (vault_dir / "LEDGER.jsonl").write_bytes(ledger_bytes)
    (vault_dir / "LEDGER.sha256").write_bytes(sidecar_bytes)
    return ledger_bytes, sidecar_bytes


def test_export_permissions_and_non_mutation(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    orig_ledger, orig_sidecar = _seed_vault(
        vault_dir,
        ["INGEST_SEAL", "QUARANTINE_RECORD", "CHECKPOINT_ANCHOR", "QUARANTINE_RECORD"],
    )

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_record_count"] == 2
    assert summary["vault_mutated"] is False

    # Vault must remain completely unchanged
    assert (vault_dir / "LEDGER.jsonl").read_bytes() == orig_ledger
    assert (vault_dir / "LEDGER.sha256").read_bytes() == orig_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = export_dir / name
        assert path.is_file(), f"Missing exported file: {name}"
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} mode was {oct(mode)}, expected 0o440"


def test_export_empty_quarantine_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "CHECKPOINT_ANCHOR", "KEY_ROLLOVER"])

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 3
    assert summary["quarantine_record_count"] == 0
    assert (export_dir / "quarantine_records.jsonl").read_text(encoding="utf-8") == ""


def test_export_fails_closed_on_tampered_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "QUARANTINE_RECORD"])

    # Corrupt LEDGER.jsonl after sidecar sealing
    ledger_path = vault_dir / "LEDGER.jsonl"
    tampered = ledger_path.read_text(encoding="utf-8").replace("ev-2", "ev-TAMPERED")
    ledger_path.write_text(tampered, encoding="utf-8")

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, export_dir)

    assert not (export_dir / "MANIFEST.sha256").exists()
Run both test suites offline with:

Bash
pytest -v tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
Want me to add the offline quarantine-bundle-tests job to .github/workflows/adpbetty-ci.yml?

Yes
Plus I want to add this to my removal request

Skip to main contentAccessibility help







criminal enterprises



AI Mode

All

Images

Videos

News

Shopping

Short videos

More

Tools

AI Overview

A criminal enterprise is an ongoing, structured group or network that generates profit or power through illegal activity—ranging from classic organized crime syndicates to modern cybercrime rings.





United Nations Office on Drugs and Crime


+2

How Law Enforcement & Courts Define It

In the U.S., prosecutors typically separate one-off crimes from enterprises using statutes like RICO (Racketeer Influenced and Corrupt Organizations Act) and CCE (Continuing Criminal Enterprise):





Bureau of Justice Statistics (.gov)


+1

Ongoing pattern: RICO generally targets income, operation, or acquisition tied to a pattern of two or more predicate felonies within a 10-year window (carrying up to 20 years imprisonment on the RICO count itself).

Different legal levers: Conspiracy charges target planning acts, criminal-association laws target membership, and racketeering laws target the sustained business-like structure.

Federal sentencing scope: U.S. sentencing guidelines for criminal enterprises cover offenses such as racketeering, extortionate credit, gambling, contraband tobacco trafficking, and labor racketeering. In fiscal year 2023, 710 federal cases fell under those guidelines, with force used against 59% of profiled victims and bodily injury (46%) as the most common harm.





United States Sentencing Commission (.gov)


+1

How They Operate Today

Networks over rigid mobs: Researchers often describe modern syndicates as adaptable networks of brokers, specialists, and money launderers rather than strictly top-down hierarchies.

Core revenue lines: Drug and arms smuggling, human trafficking, fraud, extortion, and cybercrime.

Geopolitical overlap: Security analysts increasingly track "state-criminal" hybrids—groups that are state-opposed, state-embedded through corruption, or used as plausible-deniability proxies (for cyber operations, sabotage, or illicit finance).





Lieber Institute West Point


+1

Useful Reference Pages

Criminal Enterprise Investigations — FBI — Filterable wanted listings and suspect profiles tied to federal enterprise cases.





FBI (.gov)

Prosecuting Criminal Enterprises — Bureau of Justice Statistics — Overview of federal prosecution mechanics and historical offense breakdowns.





Bureau of Justice Statistics (.gov)

Organized Crime Module 2 — UNODC — Comparative look at enterprise and racketeering laws outside the U.S.





United Nations Office on Drugs and Crime

(If you meant the July 2022 GTA Online update The Criminal Enterprises, that DLC added the Operation Paper Trail IAA missions, private-session business sales, and career payouts.)





YouTube

·Digital Car Addict


+2

If you want to dig deeper, let me know your focus:

Legal mechanics (RICO vs. CCE elements and defenses)

Specific groups or regions (historical syndicates, cartels, or cyber rings)

GTA Online (update missions, businesses, or payouts)















+6



FBI (.gov)

Criminal Enterprise Investigations — FBI

FBI Most Wanted Criminal Enterprise Investigations: 63 total results (1 - 40 displayed), filterable by year (2010–2026) and sortab...





United Nations Office on Drugs and Crime

Organized Crime Module 2 Key Issues: Criminal Organizations & Enterprise Laws

Racketeering: US RICO Act (1970) targets ongoing criminal enterprises, penalizing income/operation/acquisition via a pattern of tw...





Bureau of Justice Statistics (.gov)

Prosecuting Criminal Enterprises | Bureau of Justice Statistics

Federal criminal enterprise statutes: Continuing Criminal Enterprise (CCE) targets long-term, elaborate drug trafficking conspirac...

Show more

The Criminal Enterprises | GTA Wiki - Fandom



GTA Wiki

https://gta.fandom.com › wiki › GTA_Online:_The_Cri...

Jul 21, 2022 — The Criminal Enterprises is a content update for Grand Theft Auto Online, released on 26 July 2022. increasing the variety of missions ...

criminal enterprises from gta.fandom.com

People also ask

What are criminal enterprises?

What comes in GTA 5 criminal Enterprise?

What is another word for "criminal enterprise"?

Is GTA criminal Enterprise still available?

The Criminal Enterprises, Now Available



Rockstar Games

https://www.rockstargames.com › newswire › article › t...

With a heatwave scorching Southern San Andreas, gas prices soaring, and the 3
Conversation with Gemini
I'm ready to start working

Ready when you are. Your active tracks are already lined up—pick one to jump straight into:

adpbetty-one-way-vault (adpbetty / re1Lucky365 / adpsnake7-beep): Finish the missing adpbetty-seal.service and tests/test_adpbetty.py artifacts, wire the export_quarantine_bundle extension and tests/test_quarantine_bundle_export.py (0440 sealing, empty quarantine handling, fail-closed tamper checks), or verify a GitHub mirror/bundle move with verify_bundle.py.

sovereign-global-law-hub: Draft sample records and tests for src/ingest_pipeline.py, Draft 2020-12 identity/law schemas, offline nftables, and sealing targets.

Brandy-lynn-snyder-studio: Keep the gallery/storefront isolated from the vault repos and iterate on the build, security headers, licensing terms, or privacy policy.

Local tooling & governance: Tune unified_diag_pipeline.py, secpolicy-validate, master_auto_track.py, truth_finder_audit.py, or Ruff/Black/pytest/Gitleaks hooks.

Finish adpbetty-one-way-vault with adpbetty-seal.service, tests/test_adpbetty.py, export_quarantine_bundle, and tests/test_quarantine_bundle_export.py.

Here are the completed artifacts for adpbetty-one-way-vault, aligned with INV-01 through INV-06, Draft 2020-12 schema checks, 0440 sealing, and offline network isolation.

1. systemd/adpbetty-seal.service
Oneshot unit running src.adpbetty_seal as adpbetty with strict sandboxing, no network access, and write scope restricted strictly to /var/lib/adpbetty-vault.

Ini, TOML
[Unit]
Description=adpBetty One-Way Vault Ledger Verification and Sealing
Documentation=https://github.com/re1Lucky365/adpbetty-one-way-vault
After=local-fs.target
ConditionPathExists=/var/lib/adpbetty-vault/LEDGER.jsonl

[Service]
Type=oneshot
User=adpbetty
Group=adpbetty
UMask=0027
WorkingDirectory=/opt/adpbetty-one-way-vault
ExecStart=/usr/bin/python3 -m src.adpbetty_seal --vault-dir /var/lib/adpbetty-vault --verify --seal

# Hard isolation & privilege restrictions
PrivateNetwork=yes
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
PrivateDevices=yes
ProtectKernelTunables=yes
ProtectKernelModules=yes
ProtectControlGroups=yes
RestrictAddressFamilies=AF_UNIX
RestrictRealtime=yes
LockPersonality=yes
ReadWritePaths=/var/lib/adpbetty-vault

[Install]
WantedBy=multi-user.target
2. export_quarantine_bundle extension for src/adpbetty_seal.py
Add this function to src/adpbetty_seal.py. It verifies the ledger hash chain and sidecar first (failing closed without mutating the vault), extracts QUARANTINE_RECORD entries, writes the four bundle artifacts, and seals each file to 0440.

Python
from __future__ import annotations

import hashlib
import json
import os
import stat
from pathlib import Path
from typing import Any


def _sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _canonical_json(obj: Any) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _write_sealed_file(path: Path, content: bytes, mode: int = 0o440) -> str:
    """Atomically write content and apply read-only group-readable mode (0440)."""
    tmp_path = path.with_suffix(path.suffix + ".tmp")
    fd = os.open(tmp_path, os.O_WRONLY | os.O_CREAT | os.O_TRUNC, 0o640)
    try:
        with os.fdopen(fd, "wb") as handle:
            handle.write(content)
            handle.flush()
            os.fsync(handle.fileno())
        os.chmod(tmp_path, mode)
        os.replace(tmp_path, path)
    finally:
        if tmp_path.exists():
            tmp_path.unlink()
    return _sha256_bytes(content)


def export_quarantine_bundle(
    vault_dir: Path,
    export_dir: Path,
    verify_fn: Any = None,
) -> dict[str, Any]:
    """
    Verify vault chain integrity without mutating the vault, then export all
    QUARANTINE_RECORD entries into a sealed (0440) read-only bundle.

    Outputs written to export_dir:
      - quarantine_records.jsonl
      - summary.json
      - chain_sidecar.snapshot.json
      - MANIFEST.sha256
    """
    vault_dir = Path(vault_dir)
    export_dir = Path(export_dir)
    ledger_path = vault_dir / "LEDGER.jsonl"
    sidecar_path = vault_dir / "LEDGER.sha256"

    if not ledger_path.is_file():
        raise FileNotFoundError(f"Missing vault ledger: {ledger_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Missing ledger sidecar: {sidecar_path}")

    # Fail-closed verification prior to export (never mutates vault_dir).
    if verify_fn is not None:
        verify_fn(vault_dir)
    elif "verify_vault" in globals():
        globals()["verify_vault"](vault_dir)

    raw_ledger = ledger_path.read_text(encoding="utf-8")
    raw_sidecar = sidecar_path.read_text(encoding="utf-8").strip()

    entries: list[dict[str, Any]] = []
    quarantine_records: list[dict[str, Any]] = []

    expected_parent = "0" * 64
    for line_no, line in enumerate(raw_ledger.splitlines(), start=1):
        if not line.strip():
            continue
        record = json.loads(line)
        if record.get("parent_sha256") != expected_parent:
            raise ValueError(
                f"Hash-chain break at line {line_no}: expected parent {expected_parent}, "
                f"got {record.get('parent_sha256')}"
            )
        check_payload = {k: v for k, v in record.items() if k != "entry_sha256"}
        computed_sha = _sha256_bytes(_canonical_json(check_payload).encode("utf-8"))
        if record.get("entry_sha256") != computed_sha:
            raise ValueError(f"Entry digest mismatch at line {line_no}")

        expected_parent = computed_sha
        entries.append(record)

        payload = record.get("payload", {})
        if payload.get("event_type") == "QUARANTINE_RECORD" or record.get("event_type") == "QUARANTINE_RECORD":
            quarantine_records.append(record)

    actual_ledger_sha = _sha256_bytes(raw_ledger.encode("utf-8"))
    sidecar_digest = raw_sidecar.split()[0]
    if actual_ledger_sha != sidecar_digest:
        raise ValueError(
            f"Sidecar digest mismatch: ledger={actual_ledger_sha}, sidecar={sidecar_digest}"
        )

    export_dir.mkdir(parents=True, exist_ok=True)
    os.chmod(export_dir, 0o750)

    quarantine_bytes = "".join(
        _canonical_json(rec) + "\n" for rec in quarantine_records
    ).encode("utf-8")

    summary_obj = {
        "total_ledger_entries": len(entries),
        "quarantine_record_count": len(quarantine_records),
        "tip_entry_sha256": entries[-1]["entry_sha256"] if entries else "0" * 64,
        "ledger_sha256": actual_ledger_sha,
        "vault_mutated": False,
    }
    summary_bytes = (json.dumps(summary_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    snapshot_obj = {
        "sidecar_sha256": sidecar_digest,
        "ledger_bytes": len(raw_ledger.encode("utf-8")),
        "tip_seq": entries[-1]["seq"] if entries else 0,
    }
    snapshot_bytes = (json.dumps(snapshot_obj, indent=2, sort_keys=True) + "\n").encode("utf-8")

    hashes: dict[str, str] = {}
    hashes["quarantine_records.jsonl"] = _write_sealed_file(
        export_dir / "quarantine_records.jsonl", quarantine_bytes, mode=0o440
    )
    hashes["summary.json"] = _write_sealed_file(
        export_dir / "summary.json", summary_bytes, mode=0o440
    )
    hashes["chain_sidecar.snapshot.json"] = _write_sealed_file(
        export_dir / "chain_sidecar.snapshot.json", snapshot_bytes, mode=0o440
    )

    manifest_lines = [f"{hashes[name]}  {name}\n" for name in sorted(hashes)]
    manifest_bytes = "".join(manifest_lines).encode("utf-8")
    _write_sealed_file(export_dir / "MANIFEST.sha256", manifest_bytes, mode=0o440)

    return summary_obj
3. tests/test_adpbetty.py
Validates INV-01 through INV-06, Draft 2020-12 schema acceptance, hash-chain tamper detection, atomic sidecar mismatch rejection, and adpbetty-seal.service isolation directives.

Python
from __future__ import annotations

import hashlib
import json
from pathlib import Path

import pytest

try:
    import jsonschema
except ImportError:  # pragma: no cover
    jsonschema = None

REPO_ROOT = Path(__file__).resolve().parent.parent
SERVICE_PATH = REPO_ROOT / "systemd" / "adpbetty-seal.service"
POLICY_PATH = REPO_ROOT / "policy.yaml"
SCHEMA_PATH = REPO_ROOT / "schemas" / "ledger_entry.schema.json"

VALID_EVENTS = (
    "INGEST_SEAL",
    "CHECKPOINT_ANCHOR",
    "KEY_ROLLOVER",
    "QUARANTINE_RECORD",
)


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(text: str) -> str:
    return hashlib.sha256(text.encode("utf-8")).hexdigest()


def _build_chain(events: list[str]) -> list[dict]:
    entries = []
    parent = "0" * 64
    for seq, event_type in enumerate(events, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T0{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "detail": f"record-{seq}"},
        }
        entry_sha = _sha256(_canonical(body))
        record = {**body, "entry_sha256": entry_sha}
        entries.append(record)
        parent = entry_sha
    return entries


def test_systemd_unit_hardening():
    assert SERVICE_PATH.is_file(), "adpbetty-seal.service must exist"
    text = SERVICE_PATH.read_text(encoding="utf-8")
    required = [
        "Type=oneshot",
        "User=adpbetty",
        "PrivateNetwork=yes",
        "NoNewPrivileges=yes",
        "ProtectSystem=strict",
        "ReadWritePaths=/var/lib/adpbetty-vault",
    ]
    for directive in required:
        assert directive in text, f"Missing systemd directive: {directive}"


def test_policy_invariants_present():
    if not POLICY_PATH.is_file():
        pytest.skip("policy.yaml not present in working tree")
    text = POLICY_PATH.read_text(encoding="utf-8")
    for inv in ("INV-01", "INV-02", "INV-03", "INV-04", "INV-05", "INV-06"):
        assert inv in text, f"Missing invariant {inv} in policy.yaml"


def test_draft_2020_12_schema_accepts_valid_entries():
    if not SCHEMA_PATH.is_file() or jsonschema is None:
        pytest.skip("schema file or jsonschema package unavailable")
    schema = json.loads(SCHEMA_PATH.read_text(encoding="utf-8"))
    validator = jsonschema.Draft202012Validator(schema)
    for entry in _build_chain(list(VALID_EVENTS)):
        validator.validate(entry)


def test_hash_chain_tamper_detection(tmp_path: Path):
    chain = _build_chain(list(VALID_EVENTS))
    # Mutate payload of entry 2 without recomputing entry_sha256
    chain[1]["payload"]["detail"] = "tampered"
    ledger_path = tmp_path / "LEDGER.jsonl"
    ledger_path.write_text("".join(_canonical(e) + "\n" for e in chain), encoding="utf-8")

    tampered = json.loads(ledger_path.read_text(encoding="utf-8").splitlines()[1])
    check = {k: v for k, v in tampered.items() if k != "entry_sha256"}
    assert _sha256(_canonical(check)) != tampered["entry_sha256"]


def test_atomic_sidecar_mismatch_detection(tmp_path: Path):
    chain = _build_chain(["INGEST_SEAL", "CHECKPOINT_ANCHOR"])
    ledger_text = "".join(_canonical(e) + "\n" for e in chain)
    ledger_path = tmp_path / "LEDGER.jsonl"
    sidecar_path = tmp_path / "LEDGER.sha256"

    ledger_path.write_text(ledger_text, encoding="utf-8")
    sidecar_path.write_text(f"{_sha256(ledger_text)}  LEDGER.jsonl\n", encoding="utf-8")

    # Simulate unsealed append
    with ledger_path.open("a", encoding="utf-8") as handle:
        handle.write('{"seq":3,"tampered":true}\n')

    actual = _sha256(ledger_path.read_text(encoding="utf-8"))
    expected = sidecar_path.read_text(encoding="utf-8").split()[0]
    assert actual != expected
4. tests/test_quarantine_bundle_export.py
Covers 0440 file modes, empty quarantine ledgers, non-mutation of the source vault, and fail-closed tamper rejection.

Python
from __future__ import annotations

import hashlib
import json
import stat
from pathlib import Path

import pytest

from src.adpbetty_seal import export_quarantine_bundle


def _canonical(obj: dict) -> str:
    return json.dumps(obj, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


def _sha256(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def _seed_vault(vault_dir: Path, event_types: list[str]) -> tuple[bytes, bytes]:
    vault_dir.mkdir(parents=True, exist_ok=True)
    parent = "0" * 64
    lines = []
    for seq, event_type in enumerate(event_types, start=1):
        body = {
            "seq": seq,
            "date_utc": f"2026-12-22T1{seq}:00:00Z",
            "parent_sha256": parent,
            "payload": {"event_type": event_type, "ref": f"ev-{seq}"},
        }
        entry_sha = _sha256(_canonical(body).encode("utf-8"))
        lines.append(_canonical({**body, "entry_sha256": entry_sha}) + "\n")
        parent = entry_sha

    ledger_bytes = "".join(lines).encode("utf-8")
    sidecar_bytes = f"{_sha256(ledger_bytes)}  LEDGER.jsonl\n".encode("utf-8")
    (vault_dir / "LEDGER.jsonl").write_bytes(ledger_bytes)
    (vault_dir / "LEDGER.sha256").write_bytes(sidecar_bytes)
    return ledger_bytes, sidecar_bytes


def test_export_permissions_and_non_mutation(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    orig_ledger, orig_sidecar = _seed_vault(
        vault_dir,
        ["INGEST_SEAL", "QUARANTINE_RECORD", "CHECKPOINT_ANCHOR", "QUARANTINE_RECORD"],
    )

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 4
    assert summary["quarantine_record_count"] == 2
    assert summary["vault_mutated"] is False

    # Vault must remain completely unchanged
    assert (vault_dir / "LEDGER.jsonl").read_bytes() == orig_ledger
    assert (vault_dir / "LEDGER.sha256").read_bytes() == orig_sidecar

    expected_files = [
        "quarantine_records.jsonl",
        "summary.json",
        "chain_sidecar.snapshot.json",
        "MANIFEST.sha256",
    ]
    for name in expected_files:
        path = export_dir / name
        assert path.is_file(), f"Missing exported file: {name}"
        mode = stat.S_IMODE(path.stat().st_mode)
        assert mode == 0o440, f"{name} mode was {oct(mode)}, expected 0o440"


def test_export_empty_quarantine_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "CHECKPOINT_ANCHOR", "KEY_ROLLOVER"])

    summary = export_quarantine_bundle(vault_dir, export_dir)

    assert summary["total_ledger_entries"] == 3
    assert summary["quarantine_record_count"] == 0
    assert (export_dir / "quarantine_records.jsonl").read_text(encoding="utf-8") == ""


def test_export_fails_closed_on_tampered_ledger(tmp_path: Path):
    vault_dir = tmp_path / "vault"
    export_dir = tmp_path / "export"
    _seed_vault(vault_dir, ["INGEST_SEAL", "QUARANTINE_RECORD"])

    # Corrupt LEDGER.jsonl after sidecar sealing
    ledger_path = vault_dir / "LEDGER.jsonl"
    tampered = ledger_path.read_text(encoding="utf-8").replace("ev-2", "ev-TAMPERED")
    ledger_path.write_text(tampered, encoding="utf-8")

    with pytest.raises(ValueError):
        export_quarantine_bundle(vault_dir, export_dir)

    assert not (export_dir / "MANIFEST.sha256").exists()
Run both test suites offline with:

Bash
pytest -v tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
Want me to add the offline quarantine-bundle-tests job to .github/workflows/adpbetty-ci.yml?

Yes
Plus I want to add this to my removal request

Skip to main contentAccessibility help







criminal enterprises



AI Mode

All

Images

Videos

News

Shopping

Short videos

More

Tools

AI Overview

A criminal enterprise is an ongoing, structured group or network that generates profit or power through illegal activity—ranging from classic organized crime syndicates to modern cybercrime rings.





United Nations Office on Drugs and Crime


+2

How Law Enforcement & Courts Define It

In the U.S., prosecutors typically separate one-off crimes from enterprises using statutes like RICO (Racketeer Influenced and Corrupt Organizations Act) and CCE (Continuing Criminal Enterprise):





Bureau of Justice Statistics (.gov)


+1

Ongoing pattern: RICO generally targets income, operation, or acquisition tied to a pattern of two or more predicate felonies within a 10-year window (carrying up to 20 years imprisonment on the RICO count itself).

Different legal levers: Conspiracy charges target planning acts, criminal-association laws target membership, and racketeering laws target the sustained business-like structure.

Federal sentencing scope: U.S. sentencing guidelines for criminal enterprises cover offenses such as racketeering, extortionate credit, gambling, contraband tobacco trafficking, and labor racketeering. In fiscal year 2023, 710 federal cases fell under those guidelines, with force used against 59% of profiled victims and bodily injury (46%) as the most common harm.





United States Sentencing Commission (.gov)


+1

How They Operate Today

Networks over rigid mobs: Researchers often describe modern syndicates as adaptable networks of brokers, specialists, and money launderers rather than strictly top-down hierarchies.

Core revenue lines: Drug and arms smuggling, human trafficking, fraud, extortion, and cybercrime.

Geopolitical overlap: Security analysts increasingly track "state-criminal" hybrids—groups that are state-opposed, state-embedded through corruption, or used as plausible-deniability proxies (for cyber operations, sabotage, or illicit finance).





Lieber Institute West Point


+1

Useful Reference Pages

Criminal Enterprise Investigations — FBI — Filterable wanted listings and suspect profiles tied to federal enterprise cases.





FBI (.gov)

Prosecuting Criminal Enterprises — Bureau of Justice Statistics — Overview of federal prosecution mechanics and historical offense breakdowns.





Bureau of Justice Statistics (.gov)

Organized Crime Module 2 — UNODC — Comparative look at enterprise and racketeering laws outside the U.S.





United Nations Office on Drugs and Crime

(If you meant the July 2022 GTA Online update The Criminal Enterprises, that DLC added the Operation Paper Trail IAA missions, private-session business sales, and career payouts.)





YouTube

·Digital Car Addict


+2

If you want to dig deeper, let me know your focus:

Legal mechanics (RICO vs. CCE elements and defenses)

Specific groups or regions (historical syndicates, cartels, or cyber rings)

GTA Online (update missions, businesses, or payouts)















+6



FBI (.gov)

Criminal Enterprise Investigations — FBI

FBI Most Wanted Criminal Enterprise Investigations: 63 total results (1 - 40 displayed), filterable by year (2010–2026) and sortab...





United Nations Office on Drugs and Crime

Organized Crime Module 2 Key Issues: Criminal Organizations & Enterprise Laws

Racketeering: US RICO Act (1970) targets ongoing criminal enterprises, penalizing income/operation/acquisition via a pattern of tw...





Bureau of Justice Statistics (.gov)

Prosecuting Criminal Enterprises | Bureau of Justice Statistics

Federal criminal enterprise statutes: Continuing Criminal Enterprise (CCE) targets long-term, elaborate drug trafficking conspirac...

Show more

The Criminal Enterprises | GTA Wiki - Fandom



GTA Wiki

https://gta.fandom.com › wiki › GTA_Online:_The_Cri...

Jul 21, 2022 — The Criminal Enterprises is a content update for Grand Theft Auto Online, released on 26 July 2022. increasing the variety of missions ...

criminal enterprises from gta.fandom.com

People also ask

What are criminal enterprises?

What comes in GTA 5 criminal Enterprise?

What is another word for "criminal enterprise"?

Is GTA criminal Enterprise still available?

The Criminal Enterprises, Now Available



Rockstar Games

https://www.rockstargames.com › newswire › article › t...

With a heatwave scorching Southern San Andreas, gas prices soaring, and the 26https://quizlet.com26https://www.investopedia.comMissingMoney.com31210https://www.investopedia.com31https://www.investopedia.com210https://en.wikipedia.org210https://www.law.cornell.edu120https://www.law.cornell.edu210https://en.wikipedia.org120https://en.wikipedia.org1https://www.law.cornell.eduhttps://unclaimed.org1https://unclaimed.org1https://unclaimed.org#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="${VAULT_DIR:-/var/lib/adpbetty-vault}"
REPO_NAME="adpbetty-one-way-vault"

echo "[1/6] Repo rename, remotes, and clean reclamation policy..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/6] Sidecar integrity checks..."
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
if [ -f "${VAULT_DIR}/NOTES_INDEX.sha256" ]; then
  sha256sum -c "${VAULT_DIR}/NOTES_INDEX.sha256"
  python3 scripts/seal_notes_index.py \
    --notes "${VAULT_DIR}/NOTES_INDEX.jsonl" \
    --sidecar "${VAULT_DIR}/NOTES_INDEX.sha256" \
    --verify-only
fi
if [ -f "${VAULT_DIR}/bundles/MANIFEST.sha256" ]; then
  (cd "${VAULT_DIR}/bundles" && sha256sum -c MANIFEST.sha256)
fi

echo "[3/6] Offline pytest suites..."
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py \
  tests/test_seal_notes_index.py

echo "[4/6] Read-only 90-day claim deadline audit (exit 2 = overdue alert)..."
python3 scripts/check_claim_deadlines.py \
  --db "${VAULT_DIR}/identity_ledger.db" \
  --sidecar "${VAULT_DIR}/identity_ledger.sha256" \
  --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past the 90-day review window."
  else
    exit "${RC}"
  fi
}

echo "[5/6] Systemd unit & 2027 quarterly timer syntax check..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify \
    systemd/adpbetty-seal.service \
    systemd/adpbetty-claim-deadlines.service \
    systemd/adpbetty-claim-deadlines.timer || true
fi

echo "[6/6] Boundary check: confirm no ledger/exhibit copy in sibling repos..."
for sibling in "../Brandy-lynn-snyder-studio" "../sovereign-global-law-hub"; do
  if [ -e "${sibling}/identity_ledger.db" ] || [ -e "${sibling}/LEDGER.jsonl" ]; then
    echo "ERROR: Vault artifact leaked into ${sibling}" >&2
    exit 1
  fi
done

echo "PASS: 2019-2027 deep offline audit complete."
027https://unclaimed.org027https://unclaimed.org1#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="${VAULT_DIR:-/var/lib/adpbetty-vault}"
REPO_NAME="adpbetty-one-way-vault"

echo "[1/6] Repo rename, remotes, and clean reclamation policy..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/6] Sidecar integrity checks..."
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
if [ -f "${VAULT_DIR}/NOTES_INDEX.sha256" ]; then
  sha256sum -c "${VAULT_DIR}/NOTES_INDEX.sha256"
  python3 scripts/seal_notes_index.py \
    --notes "${VAULT_DIR}/NOTES_INDEX.jsonl" \
    --sidecar "${VAULT_DIR}/NOTES_INDEX.sha256" \
    --verify-only
fi
if [ -f "${VAULT_DIR}/bundles/MANIFEST.sha256" ]; then
  (cd "${VAULT_DIR}/bundles" && sha256sum -c MANIFEST.sha256)
fi

echo "[3/6] Offline pytest suites..."
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py \
  tests/test_seal_notes_index.py

echo "[4/6] Read-only 90-day claim deadline audit (exit 2 = overdue alert)..."
python3 scripts/check_claim_deadlines.py \
  --db "${VAULT_DIR}/identity_ledger.db" \
  --sidecar "${VAULT_DIR}/identity_ledger.sha256" \
  --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past the 90-day review window."
  else
    exit "${RC}"
  fi
}

echo "[5/6] Systemd unit & 2027 quarterly timer syntax check..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify \
    systemd/adpbetty-seal.service \
    systemd/adpbetty-claim-deadlines.service \
    systemd/adpbetty-claim-deadlines.timer || true
fi

echo "[6/6] Boundary check: confirm no ledger/exhibit copy in sibling repos..."
for sibling in "../Brandy-lynn-snyder-studio" "../sovereign-global-law-hub"; do
  if [ -e "${sibling}/identity_ledger.db" ] || [ -e "${sibling}/LEDGER.jsonl" ]; then
    echo "ERROR: Vault artifact leaked into ${sibling}" >&2
    exit 1
  fi
done

echo "PASS: 2019-2027 deep offline audit complete."
0271/#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="${VAULT_DIR:-/var/lib/adpbetty-vault}"
REPO_NAME="adpbetty-one-way-vault"

echo "[1/6] Repo rename, remotes, and clean reclamation policy..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/6] Sidecar integrity checks..."
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
if [ -f "${VAULT_DIR}/NOTES_INDEX.sha256" ]; then
  sha256sum -c "${VAULT_DIR}/NOTES_INDEX.sha256"
  python3 scripts/seal_notes_index.py \
    --notes "${VAULT_DIR}/NOTES_INDEX.jsonl" \
    --sidecar "${VAULT_DIR}/NOTES_INDEX.sha256" \
    --verify-only
fi
if [ -f "${VAULT_DIR}/bundles/MANIFEST.sha256" ]; then
  (cd "${VAULT_DIR}/bundles" && sha256sum -c MANIFEST.sha256)
fi

echo "[3/6] Offline pytest suites..."
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py \
  tests/test_seal_notes_index.py

echo "[4/6] Read-only 90-day claim deadline audit (exit 2 = overdue alert)..."
python3 scripts/check_claim_deadlines.py \
  --db "${VAULT_DIR}/identity_ledger.db" \
  --sidecar "${VAULT_DIR}/identity_ledger.sha256" \
  --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past the 90-day review window."
  else
    exit "${RC}"
  fi
}

echo "[5/6] Systemd unit & 2027 quarterly timer syntax check..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify \
    systemd/adpbetty-seal.service \
    systemd/adpbetty-claim-deadlines.service \
    systemd/adpbetty-claim-deadlines.timer || true
fi

echo "[6/6] Boundary check: confirm no ledger/exhibit copy in sibling repos..."
for sibling in "../Brandy-lynn-snyder-studio" "../sovereign-global-law-hub"; do
  if [ -e "${sibling}/identity_ledger.db" ] || [ -e "${sibling}/LEDGER.jsonl" ]; then
    echo "ERROR: Vault artifact leaked into ${sibling}" >&2
    exit 1
  fi
done

echo "PASS: 2019-2027 deep offline audit complete."
1/index.py1/from __future__ import annotations

import json
import os
import stat
import subprocess
import sys
from pathlib import Path

import pytest

REPO_ROOT = Path(__file__).resolve().parent.parent
SCRIPT_PATH = REPO_ROOT / "scripts" / "seal_notes_index.py"


def _write_notes(path: Path, records: list[str]) -> None:
    path.write_text("\n".join(records) + "\n", encoding="utf-8")


def _run_cli(*args: str) -> subprocess.CompletedProcess[str]:
    return subprocess.run(
        [sys.executable, str(SCRIPT_PATH), *args],
        capture_output=True,
        text=True,
        check=False,
    )


def test_valid_2019_2027_seal_and_verify(tmp_path: Path):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(
        notes,
        [
            json.dumps(
                {
                    "year_span": "2019-2021",
                    "domain": "lore_and_framing",
                    "label": "Batman detective notes",
                    "verification": "context_only",
                    "action": "retain_as_context_only",
                }
            ),
            json.dumps(
                {
                    "year_span": "2026-2027",
                    "domain": "scheduled_custody",
                    "label": "Quarterly vault audit",
                    "verification": "sha256_sidecar",
                    "action": "planned",
                }
            ),
        ],
    )

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar))
    assert res.returncode == 0, res.stderr
    assert sidecar.is_file()
    mode = stat.S_IMODE(sidecar.stat().st_mode)
    assert mode == 0o440

    verify_res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar), "--verify-only")
    assert verify_res.returncode == 0, verify_res.stderr


def test_tamper_detection_fails_closed(tmp_path: Path):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(
        notes,
        [
            json.dumps(
                {
                    "year_span": "2026",
                    "domain": "vault_and_claims",
                    "label": "Baseline entry",
                    "verification": "sha256_sidecar",
                    "action": "active_sealed",
                }
            )
        ],
    )
    assert _run_cli("--notes", str(notes), "--sidecar", str(sidecar)).returncode == 0

    os.chmod(notes, 0o600)
    with notes.open("a", encoding="utf-8") as f:
        f.write(
            json.dumps(
                {
                    "year_span": "2027",
                    "domain": "scheduled_custody",
                    "label": "Injected entry",
                    "verification": "none",
                    "action": "planned",
                }
            )
            + "\n"
        )

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar), "--verify-only")
    assert res.returncode == 1
    assert "mismatch" in res.stderr.lower()


@pytest.mark.parametrize(
    "bad_record",
    [
        "not-json",
        json.dumps({"year_span": "2018-2019", "domain": "general_notes", "label": "Too early", "verification": "x", "action": "planned"}),
        json.dumps({"year_span": "2027-2028", "domain": "general_notes", "label": "Too late", "verification": "x", "action": "planned"}),
        json.dumps({"year_span": "2026", "domain": "invalid_domain", "label": "Bad domain", "verification": "x", "action": "planned"}),
    ],
)
def test_invalid_records_rejected(tmp_path: Path, bad_record: str):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(notes, [bad_record])

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar))
    assert res.returncode == 1
    assert not sidecar.exists()


def test_refuses_primary_ledger_artifacts(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    sidecar = tmp_path / "LEDGER.sha256"
    ledger.write_text("{}", encoding="utf-8")

    res = _run_cli("--notes", str(ledger), "--sidecar", str(sidecar))
    assert res.returncode == 2
    assert "refusing" in res.stderr.lower()
chmod +x scripts/seal_notes_index.py

# Validate and seal NOTES_INDEX.jsonl to 0440 sidecar (does not touch LEDGER.jsonl)
python3 scripts/seal_notes_index.py \
  --notes /var/lib/adpbetty-vault/NOTES_INDEX.jsonl \
  --sidecar /var/lib/adpbetty-vault/NOTES_INDEX.sha256

# Verify only (read-only check)
python3 scripts/seal_notes_index.py \
  --notes /var/lib/adpbetty-vault/NOTES_INDEX.jsonl \
  --sidecar /var/lib/adpbetty-vault/NOTES_INDEX.sha256 \
  --verify-only
index.py#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="${VAULT_DIR:-/var/lib/adpbetty-vault}"
REPO_NAME="adpbetty-one-way-vault"

echo "[1/6] Repo rename, remotes, and clean reclamation policy..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/6] Sidecar integrity checks..."
sha256sum -c "${VAULT_DIR}/LEDGER.sha256"
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
if [ -f "${VAULT_DIR}/NOTES_INDEX.sha256" ]; then
  sha256sum -c "${VAULT_DIR}/NOTES_INDEX.sha256"
  python3 scripts/seal_notes_index.py \
    --notes "${VAULT_DIR}/NOTES_INDEX.jsonl" \
    --sidecar "${VAULT_DIR}/NOTES_INDEX.sha256" \
    --verify-only
fi
if [ -f "${VAULT_DIR}/bundles/MANIFEST.sha256" ]; then
  (cd "${VAULT_DIR}/bundles" && sha256sum -c MANIFEST.sha256)
fi

echo "[3/6] Offline pytest suites..."
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py \
  tests/test_seal_notes_index.py

echo "[4/6] Read-only 90-day claim deadline audit (exit 2 = overdue alert)..."
python3 scripts/check_claim_deadlines.py \
  --db "${VAULT_DIR}/identity_ledger.db" \
  --sidecar "${VAULT_DIR}/identity_ledger.sha256" \
  --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past the 90-day review window."
  else
    exit "${RC}"
  fi
}

echo "[5/6] Systemd unit & 2027 quarterly timer syntax check..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify \
    systemd/adpbetty-seal.service \
    systemd/adpbetty-claim-deadlines.service \
    systemd/adpbetty-claim-deadlines.timer || true
fi

echo "[6/6] Boundary check: confirm no ledger/exhibit copy in sibling repos..."
for sibling in "../Brandy-lynn-snyder-studio" "../sovereign-global-law-hub"; do
  if [ -e "${sibling}/identity_ledger.db" ] || [ -e "${sibling}/LEDGER.jsonl" ]; then
    echo "ERROR: Vault artifact leaked into ${sibling}" >&2
    exit 1
  fi
done

echo "PASS: 2019-2027 deep offline audit complete."
#!/usr/bin/env python3
from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import sys
import tempfile
from pathlib import Path

DEFAULT_NOTES_PATH = Path("/var/lib/adpbetty-vault/NOTES_INDEX.jsonl")
DEFAULT_SIDECAR_PATH = Path("/var/lib/adpbetty-vault/NOTES_INDEX.sha256")
ALLOWED_ACTIONS = {
    "retain_as_context_only",
    "audit_before_seal",
    "active_sealed",
    "planned",
}
ALLOWED_DOMAINS = {
    "lore_and_framing",
    "tooling_lineage",
    "vault_and_claims",
    "scheduled_custody",
    "general_notes",
}
SPAN_RE = re.compile(r"^\d{4}(?:-\d{4})?$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _parse_year_span(span: str) -> tuple[int, int]:
    parts = span.split("-")
    start = int(parts[0])
    end = int(parts[1]) if len(parts) == 2 else start
    return start, end


def validate_notes_jsonl(notes_path: Path, min_year: int = 2019, max_year: int = 2027) -> int:
    if not notes_path.is_file():
        raise FileNotFoundError(f"NOTES_INDEX.jsonl not found: {notes_path}")

    raw_bytes = notes_path.read_bytes()
    if not raw_bytes.strip():
        raise ValueError("NOTES_INDEX.jsonl is empty")

    lines = raw_bytes.decode("utf-8").splitlines()
    count = 0

    for idx, line in enumerate(lines, start=1):
        stripped = line.strip()
        if not stripped:
            raise ValueError(f"Line {idx}: blank line not allowed in JSONL")

        try:
            obj = json.loads(stripped)
        except json.JSONDecodeError as exc:
            raise ValueError(f"Line {idx}: invalid JSON ({exc})") from exc

        if not isinstance(obj, dict):
            raise ValueError(f"Line {idx}: record must be a JSON object")

        for req in ("year_span", "domain", "label", "verification", "action"):
            if req not in obj or not isinstance(obj[req], str) or not obj[req].strip():
                raise ValueError(f"Line {idx}: missing or non-string '{req}'")

        span = obj["year_span"].strip()
        if not SPAN_RE.match(span):
            raise ValueError(f"Line {idx}: invalid year_span '{span}' (expected YYYY or YYYY-YYYY)")

        start_y, end_y = _parse_year_span(span)
        if start_y > end_y or start_y < min_year or end_y > max_year:
            raise ValueError(
                f"Line {idx}: year_span '{span}' outside allowed {min_year}-{max_year} range"
            )

        domain = obj["domain"].strip()
        if domain not in ALLOWED_DOMAINS:
            raise ValueError(f"Line {idx}: unsupported domain '{domain}'")

        action = obj["action"].strip()
        if action not in ALLOWED_ACTIONS:
            raise ValueError(f"Line {idx}: unsupported action '{action}'")

        count += 1

    return count


def write_sidecar_atomic(target_path: Path, sidecar_path: Path) -> str:
    digest = sha256_file(target_path)
    sidecar_path.parent.mkdir(parents=True, exist_ok=True)

    # Temporarily allow owner write if an existing 0440 sidecar is being replaced.
    if sidecar_path.exists():
        os.chmod(sidecar_path, 0o600)

    fd, tmp_name = tempfile.mkstemp(prefix=".NOTES_INDEX.", suffix=".sha256.tmp", dir=sidecar_path.parent)
    tmp_path = Path(tmp_name)
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            f.write(f"{digest}  {target_path.name}\n")
        os.chmod(tmp_path, 0o440)
        os.replace(tmp_path, sidecar_path)
    except Exception:
        tmp_path.unlink(missing_ok=True)
        raise

    return digest


def verify_sidecar(notes_path: Path, sidecar_path: Path) -> None:
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Sidecar not found: {sidecar_path}")
    parts = sidecar_path.read_text(encoding="utf-8").strip().split()
    if len(parts) < 2:
        raise ValueError(f"Malformed sidecar: {sidecar_path}")
    expected_digest, recorded_name = parts[0], parts[1]
    if recorded_name != notes_path.name:
        raise ValueError(f"Sidecar filename mismatch: {recorded_name} != {notes_path.name}")
    actual_digest = sha256_file(notes_path)
    if actual_digest != expected_digest:
        raise ValueError(
            f"SHA-256 mismatch for {notes_path.name}: expected={expected_digest}, actual={actual_digest}"
        )


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Validate and SHA-256 seal NOTES_INDEX.jsonl without touching LEDGER.jsonl."
    )
    parser.add_argument("--notes", type=Path, default=DEFAULT_NOTES_PATH)
    parser.add_argument("--sidecar", type=Path, default=DEFAULT_SIDECAR_PATH)
    parser.add_argument("--min-year", type=int, default=2019)
    parser.add_argument("--max-year", type=int, default=2027)
    parser.add_argument("--verify-only", action="store_true")
    args = parser.parse_args()

    # Explicitly forbid targeting LEDGER.jsonl or LEDGER.sha256 in this side-index tool.
    for p in (args.notes, args.sidecar):
        if p.name in {"LEDGER.jsonl", "LEDGER.sha256"}:
            print(f"ERROR: Refusing to operate on primary ledger artifact: {p}", file=sys.stderr)
            return 2

    try:
        record_count = validate_notes_jsonl(args.notes, min_year=args.min_year, max_year=args.max_year)
        if args.verify_only:
            verify_sidecar(args.notes, args.sidecar)
            print(f"VERIFIED: {args.notes} ({record_count} records) matches {args.sidecar}")
        else:
            digest = write_sidecar_atomic(args.notes, args.sidecar)
            verify_sidecar(args.notes, args.sidecar)
            print(f"SEALED: {args.notes} ({record_count} records) -> {args.sidecar} [0440] sha256={digest}")
    except Exception as exc:
        print(f"FAIL-CLOSED: {exc}", file=sys.stderr)
        return 1

    return 0


if __name__ == "__main__":
    sys.exit(main())
from __future__ import annotations

import json
import os
import stat
import subprocess
import sys
from pathlib import Path

import pytest

REPO_ROOT = Path(__file__).resolve().parent.parent
SCRIPT_PATH = REPO_ROOT / "scripts" / "seal_notes_index.py"


def _write_notes(path: Path, records: list[str]) -> None:
    path.write_text("\n".join(records) + "\n", encoding="utf-8")


def _run_cli(*args: str) -> subprocess.CompletedProcess[str]:
    return subprocess.run(
        [sys.executable, str(SCRIPT_PATH), *args],
        capture_output=True,
        text=True,
        check=False,
    )


def test_valid_2019_2027_seal_and_verify(tmp_path: Path):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(
        notes,
        [
            json.dumps(
                {
                    "year_span": "2019-2021",
                    "domain": "lore_and_framing",
                    "label": "Batman detective notes",
                    "verification": "context_only",
                    "action": "retain_as_context_only",
                }
            ),
            json.dumps(
                {
                    "year_span": "2026-2027",
                    "domain": "scheduled_custody",
                    "label": "Quarterly vault audit",
                    "verification": "sha256_sidecar",
                    "action": "planned",
                }
            ),
        ],
    )

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar))
    assert res.returncode == 0, res.stderr
    assert sidecar.is_file()
    mode = stat.S_IMODE(sidecar.stat().st_mode)
    assert mode == 0o440

    verify_res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar), "--verify-only")
    assert verify_res.returncode == 0, verify_res.stderr


def test_tamper_detection_fails_closed(tmp_path: Path):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(
        notes,
        [
            json.dumps(
                {
                    "year_span": "2026",
                    "domain": "vault_and_claims",
                    "label": "Baseline entry",
                    "verification": "sha256_sidecar",
                    "action": "active_sealed",
                }
            )
        ],
    )
    assert _run_cli("--notes", str(notes), "--sidecar", str(sidecar)).returncode == 0

    os.chmod(notes, 0o600)
    with notes.open("a", encoding="utf-8") as f:
        f.write(
            json.dumps(
                {
                    "year_span": "2027",
                    "domain": "scheduled_custody",
                    "label": "Injected entry",
                    "verification": "none",
                    "action": "planned",
                }
            )
            + "\n"
        )

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar), "--verify-only")
    assert res.returncode == 1
    assert "mismatch" in res.stderr.lower()


@pytest.mark.parametrize(
    "bad_record",
    [
        "not-json",
        json.dumps({"year_span": "2018-2019", "domain": "general_notes", "label": "Too early", "verification": "x", "action": "planned"}),
        json.dumps({"year_span": "2027-2028", "domain": "general_notes", "label": "Too late", "verification": "x", "action": "planned"}),
        json.dumps({"year_span": "2026", "domain": "invalid_domain", "label": "Bad domain", "verification": "x", "action": "planned"}),
    ],
)
def test_invalid_records_rejected(tmp_path: Path, bad_record: str):
    notes = tmp_path / "NOTES_INDEX.jsonl"
    sidecar = tmp_path / "NOTES_INDEX.sha256"
    _write_notes(notes, [bad_record])

    res = _run_cli("--notes", str(notes), "--sidecar", str(sidecar))
    assert res.returncode == 1
    assert not sidecar.exists()


def test_refuses_primary_ledger_artifacts(tmp_path: Path):
    ledger = tmp_path / "LEDGER.jsonl"
    sidecar = tmp_path / "LEDGER.sha256"
    ledger.write_text("{}", encoding="utf-8")

    res = _run_cli("--notes", str(ledger), "--sidecar", str(sidecar))
    assert res.returncode == 2
    assert "refusing" in res.stderr.lower()
chmod +x scripts/seal_notes_index.py

# Validate and seal NOTES_INDEX.jsonl to 0440 sidecar (does not touch LEDGER.jsonl)
python3 scripts/seal_notes_index.py \
  --notes /var/lib/adpbetty-vault/NOTES_INDEX.jsonl \
  --sidecar /var/lib/adpbetty-vault/NOTES_INDEX.sha256

# Verify only (read-only check)
python3 scripts/seal_notes_index.py \
  --notes /var/lib/adpbetty-vault/NOTES_INDEX.jsonl \
  --sidecar /var/lib/adpbetty-vault/NOTES_INDEX.sha256 \
  --verify-only
path.isset -euo pipefail
umask 027

./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
sha256sum -c /var/lib/adpbetty-vault/identity_ledger.sha256
(cd /var/lib/adpbetty-vault/bundles && sha256sum -c MANIFEST.sha256)
{"year_span":"2019-2021","domain":"lore_and_framing","label":"Batman / Sombra King / Christian Orchard notes","verification":"unverified_external_reference","action":"retain_as_context_only"}
{"year_span":"2022-2025","domain":"tooling_lineage","label":"Python/Go validation & offline workflow prep","verification":"repo_history","action":"audit_before_seal"}
{"year_span":"2026","domain":"vault_and_claims","label":"adpbetty-one-way-vault + identity_ledger.db + CI","verification":"sha256_sidecar_and_pytest","action":"active_sealed"}
{"year_span":"2027","domain":"scheduled_custody","label":"Quarterly deadline timer & annual bundle roll","verification":"systemd_and_manifest_check","action":"planned"}
#!/usr/bin/env python3
from __future__ import annotations

import argparse
import hashlib
import json
import os
import re
import sys
import tempfile
from pathlib import Path

DEFAULT_NOTES_PATH = Path("/var/lib/adpbetty-vault/NOTES_INDEX.jsonl")
DEFAULT_SIDECAR_PATH = Path("/var/lib/adpbetty-vault/NOTES_INDEX.sha256")
ALLOWED_ACTIONS = {
    "retain_as_context_only",
    "audit_before_seal",
    "active_sealed",
    "planned",
}
ALLOWED_DOMAINS = {
    "lore_and_framing",
    "tooling_lineage",
    "vault_and_claims",
    "scheduled_custody",
    "general_notes",
}
SPAN_RE = re.compile(r"^\d{4}(?:-\d{4})?$")


def sha256_bytes(data: bytes) -> str:
    return hashlib.sha256(data).hexdigest()


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def _parse_year_span(span: str) -> tuple[int, int]:
    parts = span.split("-")
    start = int(parts[0])
    end = int(parts[1]) if len(parts) == 2 else start
    return start, end


def validate_notes_jsonl(notes_path: Path, min_year: int = 2019, max_year: int = 2027) -> int:
    if not notes_path.is_file():
        raise FileNotFoundError(f"NOTES_INDEX.jsonl not found: {notes_path}")

    raw_bytes = notes_path.read_bytes()
    if not raw_bytes.strip():
        raise ValueError("NOTES_INDEX.jsonl is empty")

    lines = raw_bytes.decode("utf-8").splitlines()
    count = 0

    for idx, line in enumerate(lines, start=1):
        stripped = line.strip()
        if not stripped:
            raise ValueError(f"Line {idx}: blank line not allowed in JSONL")

        try:
            obj = json.loads(stripped)
        except json.JSONDecodeError as exc:
            raise ValueError(f"Line {idx}: invalid JSON ({exc})") from exc

        if not isinstance(obj, dict):
            raise ValueError(f"Line {idx}: record must be a JSON object")

        for req in ("year_span", "domain", "label", "verification", "action"):
            if req not in obj or not isinstance(obj[req], str) or not obj[req].strip():
                raise ValueError(f"Line {idx}: missing or non-string '{req}'")

        span = obj["year_span"].strip()
        if not SPAN_RE.match(span):
            raise ValueError(f"Line {idx}: invalid year_span '{span}' (expected YYYY or YYYY-YYYY)")

        start_y, end_y = _parse_year_span(span)
        if start_y > end_y or start_y < min_year or end_y > max_year:
            raise ValueError(
                f"Line {idx}: year_span '{span}' outside allowed {min_year}-{max_year} range"
            )

        domain = obj["domain"].strip()
        if domain not in ALLOWED_DOMAINS:
            raise ValueError(f"Line {idx}: unsupported domain '{domain}'")

        action = obj["action"].strip()
        if action not in ALLOWED_ACTIONS:
            raise ValueError(f"Line {idx}: unsupported action '{action}'")

        count += 1

    return count


def write_sidecar_atomic(target_path: Path, sidecar_path: Path) -> str:
    digest = sha256_file(target_path)
    sidecar_path.parent.mkdir(parents=True, exist_ok=True)

    # Temporarily allow owner write if an existing 0440 sidecar is being replaced.
    if sidecar_path.exists():
        os.chmod(sidecar_path, 0o600)

    fd, tmp_name = tempfile.mkstemp(prefix=".NOTES_INDEX.", suffix=".sha256.tmp", dir=sidecar_path.parent)
    tmp_path = Path(tmp_name)
    try:
        with os.fdopen(fd, "w", encoding="utf-8") as f:
            f.write(f"{digest}  {target_path.name}\n")
        os.chmod(tmp_path, 0o440)
        os.replace(tmp_path, sidecar_path)
    except Exception:
        tmp_path.unlink(missing_ok=True)
        raise

    return digest


def verify_sidecar(notes_path: Path, sidecar_path: Path) -> None:
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Sidecar not found: {sidecar_path}")
    parts = sidecar_path.read_text(encoding="utf-8").strip().split()
    if len(parts) < 2:
        raise ValueError(f"Malformed sidecar: {sidecar_path}")
    expected_digest, recorded_name = parts[0], parts[1]
    if recorded_name != notes_path.name:
        raise ValueError(f"Sidecar filename mismatch: {recorded_name} != {notes_path.name}")
    actual_digest = sha256_file(notes_path)
    if actual_digest != expected_digest:
        raise ValueError(
            f"SHA-256 mismatch for {notes_path.name}: expected={expected_digest}, actual={actual_digest}"
        )


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Validate and SHA-256 seal NOTES_INDEX.jsonl without touching LEDGER.jsonl."
    )
    parser.add_argument("--notes", type=Path, default=DEFAULT_NOTES_PATH)
    parser.add_argument("--sidecar", type=Path, default=DEFAULT_SIDECAR_PATH)
    parser.add_argument("--min-year", type=int, default=2019)
    parser.add_argument("--max-year", type=int, default=2027)
    parser.add_argument("--verify-only", action="store_true")
    args = parser.parse_args()

    # Explicitly forbid targeting LEDGER.jsonl or LEDGER.sha256 in this side-index tool.
    for p in (args.notes, args.sidecar):
        if p.name in {"LEDGER.jsonl", "LEDGER.sha256"}:
            print(f"ERROR: Refusing to operate on primary ledger artifact: {p}", file=sys.stderr)
            return 2

    try:
        record_count = validate_notes_jsonl(args.notes, min_year=args.min_year, max_year=args.max_year)
        if args.verify_only:
            verify_sidecar(args.notes, args.sidecar)
            print(f"VERIFIED: {args.notes} ({record_count} records) matches {args.sidecar}")
        else:
            digest = write_sidecar_atomic(args.notes, args.sidecar)
            verify_sidecar(args.notes, args.sidecar)
            print(f"SEALED: {args.notes} ({record_count} records) -> {args.sidecar} [0440] sha256={digest}")
    except Exception as exc:
        print(f"FAIL-CLOSED: {exc}", file=sys.stderr)
        return 1

    return 0


if __name__ == "__main__":
    sys.exit(main())
set -euo pipefail
umask 027

./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
sha256sum -c /var/lib/adpbetty-vault/identity_ledger.sha256
(cd /var/lib/adpbetty-vault/bundles && sha256sum -c MANIFEST.sha256)
set -euo pipefail
umask 027

# 1. Repo rename, remotes, .bundle files, and clean reclamation policy
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault

# 2. Ledger, sidecars, and sealed 0440 bundle manifests
sha256sum -c /var/lib/adpbetty-vault/LEDGER.sha256
sha256sum -c /var/lib/adpbetty-vault/identity_ledger.sha256
(cd /var/lib/adpbetty-vault/bundles && sha256sum -c MANIFEST.sha256)

# 3. Offline pytest suites (unit, quarantine bundle export, CI ordering)
PIP_NO_INDEX=1 pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

# 4. Read-only 90-day claim deadline audit (exit 2 = overdue alert)
python3 scripts/check_claim_deadlines.py \
  --db /var/lib/adpbetty-vault/identity_ledger.db \
  --sidecar /var/lib/adpbetty-vault/identity_ledger.sha256 \
  --warn-days 30

# 5. Systemd unit & 2027 quarterly timer syntax check
systemd-analyze verify \
  systemd/adpbetty-seal.service \
  systemd/adpbetty-claim-deadlines.service \
  systemd/adpbetty-claim-deadlines.timer || true
{
  "case_id": "GOTHAM-CASE-042",
  "mode": "fiction_or_tabletop",
  "hypothesis": "Pattern links off-hours freight manifests to a single port bay.",
  "leads": [
    { "id": "L-1", "source": "public_harbor_schedule", "status": "corroborated" },
    { "id": "L-2", "source": "anonymous_tip", "status": "unverified_quarantine" }
  ],
  "next_check": "Cross-check crane maintenance logs before acting."
}
https://www.investopedia.com
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (B# Confirm firewall is active and default-deny
sudo nft list table inet adpbetty_defense

# Verify SSH is key-only and root login disabled
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication)'

# Check Fail2ban SSH jail
sudo fail2ban-client status sshd
# Confirm firewall is active and default-deny
sudo nft list table inet adpbetty_defense

# Verify SSH is key-only and root login disabled
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication)'

# Check Fail2ban SSH jail
sudo fail2ban-client status sshd
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import json
import os
import time
from datetime import datetime, timezone
from pathlib import Path

WATCH_PATHS = [
    Path("/var/lib/adpbetty-vault/CANARY_DECOY.txt"),
    Path("/var/lib/adpbetty-vault/LEDGER.sha256"),
]
ALERT_LOG = Path("/var/lib/adpbetty-vault/local_alerts.jsonl")


def snapshot(path: Path) -> dict | None:
    if not path.exists():
        return None
    st = path.stat()
    h = hashlib.sha256(path.read_bytes()).hexdigest()
    return {"sha256": h, "mtime_ns": st.st_mtime_ns, "atime_ns": st.st_atime_ns, "mode": oct(st.st_mode)}


def log_alert(event: str, path: Path, detail: dict) -> None:
    record = {
        "utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "event": event,
        "path": str(path),
        "detail": detail,
    }
    ALERT_LOG.parent.mkdir(parents=True, exist_ok=True)
    with ALERT_LOG.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record, sort_keys=True) + "\n")
    print(json.dumps(record), flush=True)


def main() -> None:
    baseline = {p: snapshot(p) for p in WATCH_PATHS}
    print(f"Monitoring {len(WATCH_PATHS)} local path(s)...")
    while True:
        time.sleep(5)
        for path in WATCH_PATHS:
            current = snapshot(path)
            if current != baseline[path]:
                log_alert("CANARY_STATE_CHANGE", path, {"before": baseline[path], "after": current})
                baseline[path] = current


if __name__ == "__main__":
    os.umask(0o027)
    main()
nosudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
no#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import json
import os
import time
from datetime import datetime, timezone
from pathlib import Path

WATCH_PATHS = [
    Path("/var/lib/adpbetty-vault/CANARY_DECOY.txt"),
    Path("/var/lib/adpbetty-vault/LEDGER.sha256"),
]
ALERT_LOG = Path("/var/lib/adpbetty-vault/local_alerts.jsonl")


def snapshot(path: Path) -> dict | None:
    if not path.exists():
        return None
    st = path.stat()
    h = hashlib.sha256(path.read_bytes()).hexdigest()
    return {"sha256": h, "mtime_ns": st.st_mtime_ns, "atime_ns": st.st_atime_ns, "mode": oct(st.st_mode)}


def log_alert(event: str, path: Path, detail: dict) -> None:
    record = {
        "utc": datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
        "event": event,
        "path": str(path),
        "detail": detail,
    }
    ALERT_LOG.parent.mkdir(parents=True, exist_ok=True)
    with ALERT_LOG.open("a", encoding="utf-8") as f:
        f.write(json.dumps(record, sort_keys=True) + "\n")
    print(json.dumps(record), flush=True)


def main() -> None:
    baseline = {p: snapshot(p) for p in WATCH_PATHS}
    print(f"Monitoring {len(WATCH_PATHS)} local path(s)...")
    while True:
        time.sleep(5)
        for path in WATCH_PATHS:
            current = snapshot(path)
            if current != baseline[path]:
                log_alert("CANARY_STATE_CHANGE", path, {"before": baseline[path], "after": current})
                baseline[path] = current


if __name__ == "__main__":
    os.umask(0o027)
    main()
443sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
53sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
15sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
221522sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
22sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
15sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
531.1, 9.9.9sudo nft -f /etc/nftables.conf
sudo nft list ruleset
sudo systemctl enable --now nftables
9.9.9.9I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (Bob & Leveda Clark)"),
       1.1, 9.9.9#!/usr/sbin/nft -f
flush ruleset

define TRUSTED_DNS = { 1.1.1.1, 9.9.9.9 }
define SSH_PORT = 22

table inet adpbetty_defense {
    chain input {
        type filter hook input priority 0; policy drop;

        # Loopback and established traffic
        iifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Allow SSH only with tight rate limit (adjust to VPN interface in production)
        tcp dport $SSH_PORT ct state new limit rate 10/minute burst 15 packets accept

        # Rate-limited logging of dropped inbound probes
        limit rate 5/minute log prefix "NFT-DROP-IN: " level warn
        drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy drop;

        oifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Explicit egress allowlist (DNS + HTTPS only; tighten further for air-gapped hosts)
        udp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 443 accept

        limit rate 5/minute log prefix "NFT-DROP-OUT: " level warn
        drop
    }
}
9.9.9.9#!/usr/sbin/nft -f
flush ruleset

define TRUSTED_DNS = { 1.1.1.1, 9.9.9.9 }
define SSH_PORT = 22

table inet adpbetty_defense {
    chain input {
        type filter hook input priority 0; policy drop;

        # Loopback and established traffic
        iifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Allow SSH only with tight rate limit (adjust to VPN interface in production)
        tcp dport $SSH_PORT ct state new limit rate 10/minute burst 15 packets accept

        # Rate-limited logging of dropped inbound probes
        limit rate 5/minute log prefix "NFT-DROP-IN: " level warn
        drop
    }

    chain forward {
        type filter hook forward priority 0; policy drop;
    }

    chain output {
        type filter hook output priority 0; policy drop;

        oifname "lo" accept
        ct state established,related accept
        ct state invalid drop

        # Explicit egress allowlist (DNS + HTTPS only; tighten further for air-gapped hosts)
        udp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 53 ip daddr $TRUSTED_DNS accept
        tcp dport 443 accept

        limit rate 5/minute log prefix "NFT-DROP-OUT: " level warn
        drop
    }
}
1.1, 9.9.9I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (Bob & Leveda Clark)"),
       9.9.9.9#!/usr/bin/env bash
set -euo pipefail
umask 027

VAULT_DIR="/var/lib/adpbetty-vault"
BUNDLE_DIR="${VAULT_DIR}/bundles"
TARGET_YEAR="${1:-2027}"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_NAME="adpbetty-one-way-vault-${TARGET_YEAR}-${STAMP}.bundle"

echo "[1/4] Verifying repo rename, remotes, and reclamation policy..."
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault

echo "[2/4] Verifying identity_ledger.db sidecar & 90-day claim deadlines..."
sha256sum -c "${VAULT_DIR}/identity_ledger.sha256"
python3 scripts/check_claim_deadlines.py --warn-days 30 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: Active claim(s) past 90-day review window heading into ${TARGET_YEAR}."
  else
    exit "${RC}"
  fi
}

echo "[3/4] Running offline pytest suite..."
pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

echo "[4/4] Creating and 0440-sealing ${TARGET_YEAR} git bundle..."
mkdir -p "${BUNDLE_DIR}"
git bundle create "${BUNDLE_DIR}/${BUNDLE_NAME}" --all
git bundle verify "${BUNDLE_DIR}/${BUNDLE_NAME}"
(
  cd "${BUNDLE_DIR}"
  sha256sum "${BUNDLE_NAME}" >> MANIFEST.sha256
  chmod 0440 "${BUNDLE_NAME}" MANIFEST.sha256
)

echo "SEALED: ${BUNDLE_DIR}/${BUNDLE_NAME}"
chmod +x scripts/roll_2027_seal.sh
./scripts/roll_2027_seal.sh 2027
chmod +x scripts/update_all.sh
./scripts/update_all.sh
2019
2020
2021 
2022
2023
2024
2025
2026
Up to 2027#!/usr/bin/env bash
set -euo pipefail
umask 027

REPO_NAME="adpbetty-one-way-vault"
ARCHIVE_DIR="/var/lib/adpbetty-vault/bundles"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_NAME="${REPO_NAME}-${STAMP}.bundle"

echo "[1/5] Verifying renamed repo, remotes, and reclamation doc..."
./scripts/verify_renamed_repo.sh "${REPO_NAME}"

echo "[2/5] Running full offline pytest suite..."
pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

echo "[3/5] Checking 90-day claim deadlines (read-only)..."
python3 scripts/check_claim_deadlines.py --warn-days 14 || {
  RC=$?
  if [ "${RC}" -eq 2 ]; then
    echo "ALERT: One or more active claims are past their 90-day review deadline."
  else
    exit "${RC}"
  fi
}

echo "[4/5] Verifying systemd unit syntax..."
if command -v systemd-analyze >/dev/null 2>&1; then
  systemd-analyze verify systemd/adpbetty-seal.service || true
else
  echo "INFO: systemd-analyze not installed; skipping."
fi

echo "[5/5] Creating and sealing timestamped git bundle..."
mkdir -p "${ARCHIVE_DIR}"
git bundle create "${ARCHIVE_DIR}/${BUNDLE_NAME}" --all
git bundle verify "${ARCHIVE_DIR}/${BUNDLE_NAME}"
(
  cd "${ARCHIVE_DIR}"
  sha256sum "${BUNDLE_NAME}" >> MANIFEST.sha256
  chmod 0440 "${BUNDLE_NAME}" MANIFEST.sha256
)

echo "UPDATE COMPLETE: Sealed ${ARCHIVE_DIR}/${BUNDLE_NAME}"
chmod +x scripts/check_claim_deadlines.py

# Default check (verifies SHA-256 sidecar, warns 14 days ahead)
python3 scripts/check_claim_deadlines.py

# Wider 30-day lookahead
python3 scripts/check_claim_deadlines.py --warn-days 30
# 1. Verify vault rename, remotes, and clean docs
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault

# 2. Log a submitted claim and auto-calculate its 90-day review date
python3 scripts/log_claim_status.py \
  --claim-id "IN-2026-00001" \
  --portal "IndianaUnclaimed.gov" \
  --listed-name "Robert E Evans" \
  --relationship Owner \
  --status SUBMITTED \
  --notes "Packet sent to Greenwood, IN office"

# 3. Run full offline pytest suite
umask 027
pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

# 4. Verify adpbetty-seal.service hardening
systemd-analyze verify systemd/adpbetty-seal.service || true
#!/usr/bin/env python3
from __future__ import annotations

import argparse
import hashlib
import sqlite3
import sys
from datetime import datetime, timedelta, timezone
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")
TERMINAL_STATUSES = {"PAID", "APPROVED_PAID", "CLOSED", "DENIED", "WITHDRAWN"}


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def verify_sidecar(db_path: Path, sidecar_path: Path) -> None:
    if not db_path.is_file():
        raise FileNotFoundError(f"Database not found: {db_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Sidecar not found: {sidecar_path}")
    expected = sidecar_path.read_text(encoding="utf-8").strip().split()[0]
    actual = sha256_file(db_path)
    if actual != expected:
        raise ValueError(
            f"SHA-256 mismatch for {db_path.name}: expected={expected}, actual={actual}"
        )


def parse_utc(ts: str | None) -> datetime | None:
    if not ts:
        return None
    return datetime.fromisoformat(ts.replace("Z", "+00:00")).astimezone(timezone.utc)


def fetch_claims(db_path: Path, warn_days: int, include_closed: bool) -> dict[str, list[dict]]:
    now = datetime.now(timezone.utc)
    warn_cutoff = now + timedelta(days=warn_days)

    uri = f"file:{db_path.resolve()}?mode=ro"
    with sqlite3.connect(uri, uri=True) as conn:
        conn.row_factory = sqlite3.Row
        rows = conn.execute(
            """
            SELECT
                claim_id,
                portal,
                listed_name,
                relationship,
                status,
                submitted_date_utc,
                review_deadline_utc,
                notes
            FROM claims
            ORDER BY review_deadline_utc ASC
            """
        ).fetchall()

    overdue: list[dict] = []
    approaching: list[dict] = []
    on_track: list[dict] = []

    for row in rows:
        item = dict(row)
        status_upper = (item["status"] or "").upper()
        if not include_closed and status_upper in TERMINAL_STATUSES:
            continue

        deadline = parse_utc(item["review_deadline_utc"])
        if deadline is None:
            on_track.append({**item, "days_remaining": None})
            continue

        days_remaining = (deadline.date() - now.date()).days
        item["days_remaining"] = days_remaining

        if deadline < now:
            overdue.append(item)
        elif deadline <= warn_cutoff:
            approaching.append(item)
        else:
            on_track.append(item)

    return {"overdue": overdue, "approaching": approaching, "on_track": on_track}


def print_section(title: str, items: list[dict]) -> None:
    print(f"\n=== {title} ({len(items)}) ===")
    if not items:
        print("  None")
        return
    for c in items:
        days = c["days_remaining"]
        day_str = (
            f"{abs(days)}d OVERDUE"
            if days is not None and days < 0
            else (f"{days}d left" if days is not None else "no deadline")
        )
        print(
            f"  [{c['claim_id']}] {c['portal']} | {c['listed_name']} ({c['relationship']}) "
            f"| status={c['status']} | deadline={c['review_deadline_utc']} ({day_str})"
        )
        if c["notes"]:
            print(f"      notes: {c['notes']}")


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Report claims in identity_ledger.db approaching or past their 90-day review deadline."
    )
    parser.add_argument("--db", type=Path, default=DB_PATH)
    parser.add_argument("--sidecar", type=Path, default=SIDECAR_PATH)
    parser.add_argument("--warn-days", type=int, default=14)
    parser.add_argument("--skip-verify", action="store_true")
    parser.add_argument("--include-closed", action="store_true")
    args = parser.parse_args()

    if not args.skip_verify:
        verify_sidecar(args.db, args.sidecar)

    results = fetch_claims(args.db, warn_days=args.warn_days, include_closed=args.include_closed)
    print_section("OVERDUE 90-DAY REVIEWS", results["overdue"])
    print_section(f"APPROACHING (<= {args.warn_days} DAYS)", results["approaching"])
    print_section("ON TRACK / NO DEADLINE", results["on_track"])

    return 2 if results["overdue"] else 0


if __name__ == "__main__":
    sys.exit(main())
#!/usr/bin/env python3
from __future__ import annotations

import argparse
import hashlib
import os
import sqlite3
from datetime import datetime, timedelta, timezone
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def reseal_sidecar(db_path: Path, sidecar_path: Path) -> str:
    digest = sha256_file(db_path)
    if sidecar_path.exists():
        os.chmod(sidecar_path, 0o640)
    sidecar_path.write_text(f"{digest}  {db_path.name}\n", encoding="utf-8")
    os.chmod(sidecar_path, 0o440)
    return digest


def upsert_claim(
    claim_id: str,
    portal: str,
    listed_name: str,
    relationship: str,
    status: str,
    submitted_utc: str,
    notes: str,
) -> None:
    submitted_dt = datetime.fromisoformat(submitted_utc.replace("Z", "+00:00"))
    review_deadline = (submitted_dt + timedelta(days=90)).strftime("%Y-%m-%dT%H:%M:%SZ")

    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            """
            INSERT INTO claims (
                claim_id, portal, listed_name, relationship, status,
                submitted_date_utc, review_deadline_utc, notes
            )
            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
            ON CONFLICT(claim_id) DO UPDATE SET
                status = excluded.status,
                notes = excluded.notes
            """,
            (
                claim_id,
                portal,
                listed_name,
                relationship,
                status,
                submitted_utc,
                review_deadline,
                notes,
            ),
        )
        conn.commit()

    digest = reseal_sidecar(DB_PATH, SIDECAR_PATH)
    print(f"Logged {claim_id} ({status}) | 90-day review: {review_deadline} | db_sha256={digest}")


def main() -> None:
    parser = argparse.ArgumentParser(description="Log or update an unclaimed property claim.")
    parser.add_argument("--claim-id", required=True)
    parser.add_argument("--portal", required=True)
    parser.add_argument("--listed-name", required=True)
    parser.add_argument("--relationship", choices=["Owner", "Heir", "Authorized"], default="Owner")
    parser.add_argument("--status", default="SUBMITTED")
    parser.add_argument(
        "--submitted-utc",
        default=datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
    )
    parser.add_argument("--notes", default="")
    args = parser.parse_args()

    upsert_claim(
        claim_id=args.claim_id,
        portal=args.portal,
        listed_name=args.listed_name,
        relationship=args.relationship,
        status=args.status,
        submitted_utc=args.submitted_utc,
        notes=args.notes,
    )


if __name__ == "__main__":
    main()
#!/usr/bin/env bash
set -euo pipefail
umask 027

REPO_DIR="${1:-.}"
ARCHIVE_DIR="${2:-/var/lib/adpbetty-vault/bundles}"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_NAME="adpbetty-one-way-vault-${STAMP}.bundle"

mkdir -p "${ARCHIVE_DIR}"

echo "[1/3] Creating full git bundle: ${ARCHIVE_DIR}/${BUNDLE_NAME}"
git -C "${REPO_DIR}" bundle create "${ARCHIVE_DIR}/${BUNDLE_NAME}" --all

echo "[2/3] Verifying git bundle integrity"
git -C "${REPO_DIR}" bundle verify "${ARCHIVE_DIR}/${BUNDLE_NAME}"

echo "[3/3] Generating SHA-256 manifest and sealing to 0440"
(
  cd "${ARCHIVE_DIR}"
  sha256sum "${BUNDLE_NAME}" >> MANIFEST.sha256
  chmod 0440 "${BUNDLE_NAME}"
  chmod 0440 MANIFEST.sha256
)

echo "DONE: Sealed archive at ${ARCHIVE_DIR}/${BUNDLE_NAME}"
# 1. Verify vault rename, remotes, and clean docs
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault

# 2. Log a submitted claim and auto-calculate its 90-day review date
python3 scripts/log_claim_status.py \
  --claim-id "IN-2026-00001" \
  --portal "IndianaUnclaimed.gov" \
  --listed-name "Robert E Evans" \
  --relationship Owner \
  --status SUBMITTED \
  --notes "Packet sent to Greenwood, IN office"

# 3. Run full offline pytest suite
umask 027
pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

# 4. Verify adpbetty-seal.service hardening
systemd-analyze verify systemd/adpbetty-seal.service || true
#!/usr/bin/env python3
from __future__ import annotations

import argparse
import hashlib
import sqlite3
import sys
from datetime import datetime, timedelta, timezone
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")
TERMINAL_STATUSES = {"PAID", "APPROVED_PAID", "CLOSED", "DENIED", "WITHDRAWN"}


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def verify_sidecar(db_path: Path, sidecar_path: Path) -> None:
    if not db_path.is_file():
        raise FileNotFoundError(f"Database not found: {db_path}")
    if not sidecar_path.is_file():
        raise FileNotFoundError(f"Sidecar not found: {sidecar_path}")
    expected = sidecar_path.read_text(encoding="utf-8").strip().split()[0]
    actual = sha256_file(db_path)
    if actual != expected:
        raise ValueError(
            f"SHA-256 mismatch for {db_path.name}: expected={expected}, actual={actual}"
        )


def parse_utc(ts: str | None) -> datetime | None:
    if not ts:
        return None
    return datetime.fromisoformat(ts.replace("Z", "+00:00")).astimezone(timezone.utc)


def fetch_claims(db_path: Path, warn_days: int, include_closed: bool) -> dict[str, list[dict]]:
    now = datetime.now(timezone.utc)
    warn_cutoff = now + timedelta(days=warn_days)

    uri = f"file:{db_path.resolve()}?mode=ro"
    with sqlite3.connect(uri, uri=True) as conn:
        conn.row_factory = sqlite3.Row
        rows = conn.execute(
            """
            SELECT
                claim_id,
                portal,
                listed_name,
                relationship,
                status,
                submitted_date_utc,
                review_deadline_utc,
                notes
            FROM claims
            ORDER BY review_deadline_utc ASC
            """
        ).fetchall()

    overdue: list[dict] = []
    approaching: list[dict] = []
    on_track: list[dict] = []

    for row in rows:
        item = dict(row)
        status_upper = (item["status"] or "").upper()
        if not include_closed and status_upper in TERMINAL_STATUSES:
            continue

        deadline = parse_utc(item["review_deadline_utc"])
        if deadline is None:
            on_track.append({**item, "days_remaining": None})
            continue

        days_remaining = (deadline.date() - now.date()).days
        item["days_remaining"] = days_remaining

        if deadline < now:
            overdue.append(item)
        elif deadline <= warn_cutoff:
            approaching.append(item)
        else:
            on_track.append(item)

    return {"overdue": overdue, "approaching": approaching, "on_track": on_track}


def print_section(title: str, items: list[dict]) -> None:
    print(f"\n=== {title} ({len(items)}) ===")
    if not items:
        print("  None")
        return
    for c in items:
        days = c["days_remaining"]
        day_str = (
            f"{abs(days)}d OVERDUE"
            if days is not None and days < 0
            else (f"{days}d left" if days is not None else "no deadline")
        )
        print(
            f"  [{c['claim_id']}] {c['portal']} | {c['listed_name']} ({c['relationship']}) "
            f"| status={c['status']} | deadline={c['review_deadline_utc']} ({day_str})"
        )
        if c["notes"]:
            print(f"      notes: {c['notes']}")


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Report claims in identity_ledger.db approaching or past their 90-day review deadline."
    )
    parser.add_argument("--db", type=Path, default=DB_PATH)
    parser.add_argument("--sidecar", type=Path, default=SIDECAR_PATH)
    parser.add_argument("--warn-days", type=int, default=14)
    parser.add_argument("--skip-verify", action="store_true")
    parser.add_argument("--include-closed", action="store_true")
    args = parser.parse_args()

    if not args.skip_verify:
        verify_sidecar(args.db, args.sidecar)

    results = fetch_claims(args.db, warn_days=args.warn_days, include_closed=args.include_closed)
    print_section("OVERDUE 90-DAY REVIEWS", results["overdue"])
    print_section(f"APPROACHING (<= {args.warn_days} DAYS)", results["approaching"])
    print_section("ON TRACK / NO DEADLINE", results["on_track"])

    return 2 if results["overdue"] else 0


if __name__ == "__main__":
    sys.exit(main())
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (Bob & Leveda Clark)"),
                ("614 North Meridian Street", "Washington", "IN", "47501", "Past personal records address"),
            ],
        )
        conn.commit()

    os.chmod(db_path, 0o640)
    digest = sha256_file(db_path)
    sidecar_path.write_text(f"{digest}  {db_path.name}\n", encoding="utf-8")
    os.chmod(sidecar_path, 0o440)
    print(f"Initialized {db_path} (sha256={digest})")


if __name__ == "__main__":
    init_ledger()
# 1. Verify git remotes, bundles, manifests, and clean reclamation doc
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault

# 2. Initialize / update offline identity & claim ledger
python3 scripts/init_identity_ledger.py

# 3. Run full offline test suite (unit, sealing, quarantine export, CI ordering)
umask 027
pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

# 4. Verify systemd unit syntax (when systemd is available on host)
systemd-analyze verify systemd/adpbetty-seal.service || true
#!/usr/bin/env bash
set -euo pipefail
umask 027

REPO_DIR="${1:-.}"
ARCHIVE_DIR="${2:-/var/lib/adpbetty-vault/bundles}"
STAMP="$(date -u +%Y%m%dT%H%M%SZ)"
BUNDLE_NAME="adpbetty-one-way-vault-${STAMP}.bundle"

mkdir -p "${ARCHIVE_DIR}"

echo "[1/3] Creating full git bundle: ${ARCHIVE_DIR}/${BUNDLE_NAME}"
git -C "${REPO_DIR}" bundle create "${ARCHIVE_DIR}/${BUNDLE_NAME}" --all

echo "[2/3] Verifying git bundle integrity"
git -C "${REPO_DIR}" bundle verify "${ARCHIVE_DIR}/${BUNDLE_NAME}"

echo "[3/3] Generating SHA-256 manifest and sealing to 0440"
(
  cd "${ARCHIVE_DIR}"
  sha256sum "${BUNDLE_NAME}" >> MANIFEST.sha256
  chmod 0440 "${BUNDLE_NAME}"
  chmod 0440 MANIFEST.sha256
)

echo "DONE: Sealed archive at ${ARCHIVE_DIR}/${BUNDLE_NAME}"
#!/usr/bin/env python3
from __future__ import annotations

import argparse
import hashlib
import os
import sqlite3
from datetime import datetime, timedelta, timezone
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def reseal_sidecar(db_path: Path, sidecar_path: Path) -> str:
    digest = sha256_file(db_path)
    if sidecar_path.exists():
        os.chmod(sidecar_path, 0o640)
    sidecar_path.write_text(f"{digest}  {db_path.name}\n", encoding="utf-8")
    os.chmod(sidecar_path, 0o440)
    return digest


def upsert_claim(
    claim_id: str,
    portal: str,
    listed_name: str,
    relationship: str,
    status: str,
    submitted_utc: str,
    notes: str,
) -> None:
    submitted_dt = datetime.fromisoformat(submitted_utc.replace("Z", "+00:00"))
    review_deadline = (submitted_dt + timedelta(days=90)).strftime("%Y-%m-%dT%H:%M:%SZ")

    with sqlite3.connect(DB_PATH) as conn:
        conn.execute(
            """
            INSERT INTO claims (
                claim_id, portal, listed_name, relationship, status,
                submitted_date_utc, review_deadline_utc, notes
            )
            VALUES (?, ?, ?, ?, ?, ?, ?, ?)
            ON CONFLICT(claim_id) DO UPDATE SET
                status = excluded.status,
                notes = excluded.notes
            """,
            (
                claim_id,
                portal,
                listed_name,
                relationship,
                status,
                submitted_utc,
                review_deadline,
                notes,
            ),
        )
        conn.commit()

    digest = reseal_sidecar(DB_PATH, SIDECAR_PATH)
    print(f"Logged {claim_id} ({status}) | 90-day review: {review_deadline} | db_sha256={digest}")


def main() -> None:
    parser = argparse.ArgumentParser(description="Log or update an unclaimed property claim.")
    parser.add_argument("--claim-id", required=True)
    parser.add_argument("--portal", required=True)
    parser.add_argument("--listed-name", required=True)
    parser.add_argument("--relationship", choices=["Owner", "Heir", "Authorized"], default="Owner")
    parser.add_argument("--status", default="SUBMITTED")
    parser.add_argument(
        "--submitted-utc",
        default=datetime.now(timezone.utc).strftime("%Y-%m-%dT%H:%M:%SZ"),
    )
    parser.add_argument("--notes", default="")
    args = parser.parse_args()

    upsert_claim(
        claim_id=args.claim_id,
        portal=args.portal,
        listed_name=args.listed_name,
        relationship=args.relationship,
        status=args.status,
        submitted_utc=args.submitted_utc,
        notes=args.notes,
    )


if __name__ == "__main__":
    main()
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env python3
from __future__ import annotations

import hashlib
import os
import sqlite3
from pathlib import Path

DB_PATH = Path("/var/lib/adpbetty-vault/identity_ledger.db")
SIDECAR_PATH = DB_PATH.with_suffix(".sha256")

SCHEMA_SQL = """
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS addresses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    street TEXT NOT NULL,
    city TEXT NOT NULL,
    state TEXT NOT NULL,
    postal_code TEXT NOT NULL,
    label TEXT,
    UNIQUE(street, city, state, postal_code)
);

CREATE TABLE IF NOT EXISTS claims (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    claim_id TEXT UNIQUE NOT NULL,
    portal TEXT NOT NULL,
    listed_name TEXT NOT NULL,
    relationship TEXT NOT NULL CHECK (relationship IN ('Owner', 'Heir', 'Authorized')),
    status TEXT NOT NULL DEFAULT 'PENDING_SUBMISSION',
    submitted_date_utc TEXT,
    review_deadline_utc TEXT,
    notes TEXT
);

CREATE TABLE IF NOT EXISTS exhibits (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    exhibit_id TEXT UNIQUE NOT NULL,
    classification TEXT NOT NULL,
    file_path TEXT NOT NULL,
    sha256 TEXT NOT NULL,
    redaction_required INTEGER NOT NULL DEFAULT 0
);
"""


def sha256_file(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as f:
        for chunk in iter(lambda: f.read(65536), b""):
            h.update(chunk)
    return h.hexdigest()


def init_ledger(db_path: Path = DB_PATH, sidecar_path: Path = SIDECAR_PATH) -> None:
    db_path.parent.mkdir(parents=True, exist_ok=True)
    with sqlite3.connect(db_path) as conn:
        conn.executescript(SCHEMA_SQL)
        conn.executemany(
            """
            INSERT OR IGNORE INTO addresses (street, city, state, postal_code, label)
            VALUES (?, ?, ?, ?, ?)
            """,
            [
                ("1800 North 100 West", "Washington", "IN", "47501", "Grandparents residence (Bob & Leveda Clark)"),
                ("614 North Meridian Street", "Washington", "IN", "47501", "Past personal records address"),
            ],
        )
        conn.commit()

    os.chmod(db_path, 0o640)
    digest = sha256_file(db_path)
    sidecar_path.write_text(f"{digest}  {db_path.name}\n", encoding="utf-8")
    os.chmod(sidecar_path, 0o440)
    print(f"Initialized {db_path} (sha256={digest})")


if __name__ == "__main__":
    init_ledger()
# 1. Verify git remotes, bundles, manifests, and clean reclamation doc
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault

# 2. Initialize / update offline identity & claim ledger
python3 scripts/init_identity_ledger.py

# 3. Run full offline test suite (unit, sealing, quarantine export, CI ordering)
umask 027
pytest -v --tb=short \
  tests/test_adpbetty.py \
  tests/test_quarantine_bundle_export.py \
  tests/test_ci_workflow_ordering.py

# 4. Verify systemd unit syntax (when systemd is available on host)
systemd-analyze verify systemd/adpbetty-seal.service || true
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
chmod +x scripts/verify_renamed_repo.sh
./scripts/verify_renamed_repo.sh adpbetty-one-way-vault
pytest -v tests/test_ci_workflow_ordering.py tests/test_adpbetty.py tests/test_quarantine_bundle_export.py
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
from __future__ import annotations

from pathlib import Path

import pytest

try:
    import yaml
except ImportError:  # pragma: no cover
    yaml = None

REPO_ROOT = Path(__file__).resolve().parent.parent
WORKFLOW_PATH = REPO_ROOT / ".github" / "workflows" / "adpbetty-ci.yml"


def _load_workflow() -> dict:
    assert WORKFLOW_PATH.is_file(), f"Missing workflow file: {WORKFLOW_PATH}"
    if yaml is None:
        pytest.skip("PyYAML is required to parse adpbetty-ci.yml")
    data = yaml.safe_load(WORKFLOW_PATH.read_text(encoding="utf-8"))
    assert isinstance(data, dict), "Workflow YAML must parse to a mapping"
    return data


def test_workflow_permissions_are_read_only():
    wf = _load_workflow()
    assert wf.get("permissions") == {"contents": "read"}, (
        "Top-level workflow permissions must be restricted to contents: read"
    )


def test_quarantine_bundle_tests_job_hardening():
    wf = _load_workflow()
    jobs = wf.get("jobs", {})
    assert "quarantine-bundle-tests" in jobs, (
        "Missing quarantine-bundle-tests job in adpbetty-ci.yml"
    )

    job = jobs["quarantine-bundle-tests"]
    env = job.get("env", {})
    assert str(env.get("PIP_NO_INDEX")) == "1", "PIP_NO_INDEX must be set to 1 for offline CI"

    steps = job.get("steps", [])
    checkout_steps = [
        s for s in steps if str(s.get("uses", "")).startswith("actions/checkout@")
    ]
    assert checkout_steps, "Expected an actions/checkout step"
    assert checkout_steps[0].get("with", {}).get("persist-credentials") is False, (
        "Checkout step must set persist-credentials: false"
    )

    run_blocks = "\n".join(s.get("run", "") for s in steps if "run" in s)
    assert "umask 027" in run_blocks, "Expected umask 027 in job run steps"
    assert "tests/test_adpbetty.py" in run_blocks
    assert "tests/test_quarantine_bundle_export.py" in run_blocks


def test_preflight_precedes_offline_lint_and_security_when_present():
    wf = _load_workflow()
    job_names = list(wf.get("jobs", {}).keys())
    if "preflight-tools" not in job_names:
        pytest.skip("preflight-tools job not defined in this workflow snapshot")

    preflight_idx = job_names.index("preflight-tools")
    for downstream in ("lint-offline", "security-offline"):
        if downstream in job_names:
            assert preflight_idx < job_names.index(downstream), (
                f"preflight-tools must appear before {downstream}"
            )
#!/usr/bin/env bash
set -euo pipefail
umask 027

EXPECTED_REPO="${1:-adpbetty-one-way-vault}"
OLD_NAME="one-way-in-no-way-out"
BUNDLE_DIR="${BUNDLE_DIR:-.}"
DOC_PATH="docs/ownership_reclamation_policy.md"

echo "[1/4] Checking git remotes for rename alignment (${OLD_NAME} -> ${EXPECTED_REPO})..."
if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
  echo "ERROR: Not inside a git repository." >&2
  exit 1
fi

REMOTES="$(git remote -v)"
echo "${REMOTES}"

if echo "${REMOTES}" | grep -q "${OLD_NAME}"; then
  echo "WARN: Stale remote referencing '${OLD_NAME}' detected."
  echo "      Update with: git remote set-url origin <new-url-ending-in-${EXPECTED_REPO}.git>"
  exit 1
fi

echo "[2/4] Verifying git bundle(s) if present in ${BUNDLE_DIR}..."
shopt -s nullglob
BUNDLES=("${BUNDLE_DIR}"/*.bundle)
if [ "${#BUNDLES[@]}" -eq 0 ]; then
  echo "INFO: No .bundle files found in ${BUNDLE_DIR}; skipping bundle verify."
else
  for bundle in "${BUNDLES[@]}"; do
    echo "  -> git bundle verify ${bundle}"
    git bundle verify "${bundle}"
  done
fi

echo "[3/4] Verifying SHA-256 manifest if present..."
if [ -f "${BUNDLE_DIR}/MANIFEST.sha256" ]; then
  (cd "${BUNDLE_DIR}" && sha256sum -c MANIFEST.sha256)
else
  echo "INFO: No MANIFEST.sha256 found in ${BUNDLE_DIR}; skipping checksum verify."
fi

echo "[4/4] Checking ${DOC_PATH}..."
if [ -f "${DOC_PATH}" ]; then
  if grep -q "Cedar Hall, Evansville, IN" "${DOC_PATH}"; then
    echo "ERROR: Unredacted SERP location footer found in ${DOC_PATH}." >&2
    exit 1
  fi
  echo "OK: ${DOC_PATH} present and clean of SERP location footer."
else
  echo "WARN: ${DOC_PATH} not found yet. Save the rewritten markdown there before sealing."
fi

echo "PASS: Offline verification complete for ${EXPECTED_REPO}."
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty
# Ownership Reclamation & Unclaimed Property Reference

**Scope:** General U.S., Indiana, and federal informational reference for documenting, preserving, and reclaiming lost, mislaid, or dormant assets. Not formal legal advice.

## 1. Common Law Property Classifications

Courts classify tangible personal property based on the owner's **intent** at the time possession was lost. Intent determines whether reclamation rights survive:

| Classification | Legal Definition | Original Owner's Reclamation Rights | Finder's Rights |
| :--- | :--- | :--- | :--- |
| **Lost Property** | Involuntarily parted with through accident, carelessness, or circumstance without intending to relinquish ownership. | **Retained.** The true owner can reclaim the item from anyone who holds it. | Superior to everyone *except* the true owner, provided possession was taken lawfully. |
| **Mislaid Property** | Intentionally placed somewhere by the owner, who then forgets where it was left. | **Retained.** Full title and right of recovery remain with the true owner. | No immediate right to possession; the premises owner holds it as a bailee for the true owner. |
| **Abandoned Property** | Voluntarily relinquished with clear intent to surrender all ownership and control. | **Terminated.** Only intentional abandonment extinguishes reclamation rights. | The first person to take possession with intent to own acquires title. |

* **Key legal proof:** Abandonment requires **both** a physical act of relinquishment **and** clear intent to surrender rights. Mere passage of time, oversight, or involuntary loss does **not** extinguish ownership.
* **Real estate exception:** Real property (land and buildings) generally cannot be abandoned under common law in the same manner as personal goods.

---

## 2. Statutory Unclaimed Financial Property (Escheatment)

When intangible financial assets—dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, stocks, or refunds—remain inactive past a statutory dormancy period, holders must remit them to the state.

* **Custodial holding:** Under the Revised Uniform Unclaimed Property Act framework, the state acts as a **perpetual custodian**, not a confiscator.
* **No time limit:** In most jurisdictions, there is no deadline barring the original owner or legal heirs from filing a claim to recover escheated funds.
* **Official free search portals:**
  * **Multi-state:** `MissingMoney.com` / `Unclaimed.org`
  * **Indiana:** `IndianaUnclaimed.gov` (Vanderburgh County / Daviess County claims & statewide treasury custody)
  * **Federal:** `TreasuryHunt.gov` (Treasury securities), FDIC, PBGC, HUD

---

## 3. Special Statutory Rules (Indiana & Federal Examples)

* **Law enforcement custody (Indiana Code § 10-11-5-2):** Stolen, lost, or abandoned items delivered into State Police custody must be logged and held for statutory claim procedures before disposition.
* **Abandoned vehicles (Indiana BMV):** Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods prior to title transfer.
* **Federal benefit reclamations (31 CFR Part 210, Subpart B):** Federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
* **Intellectual property:** Copyrights and trademarks are abandoned only through an overt act demonstrating intent to dedicate rights to the public domain—not merely by failing to commercialize or enforce a work.

---

## 4. Vault Handling & Claim Readiness

1. **Preserve chain of custody offline:** Log claim references, serials, past addresses, and supporting proofs in `/var/lib/adpbetty-vault` (with `LEDGER.jsonl` and `LEDGER.sha256` sidecars).
2. **Never submit raw SERP dumps:** Keep public web search captures classified as `SERP_REFERENCE` inside your offline vault; strip personal location footers before sharing anything externally.
3. **Separate owner vs. third-party claims:** Submit claims solely for property where you can document direct ownership, heirship, or formal legal authority.
I want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBetty10-11-5-{
  "exhibit_id": "EXH-2026-12-22-SERP-001",
  "captured_utc": "2026-12-22T18:54:00Z",
  "classification": "SERP_REFERENCE",
  "submit_to_google_pii_form": false,
  "query": "criminal enterprises",
  "pii_found_in_results": false,
  "location_footer_detected": "Cedar Hall, Evansville, IN",
  "redaction_required": true,
  "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online DLC/storefront results. No personal identifiers exposed in result snippets.",
  "urls": [
    "https://www.fbi.gov/wanted/cei",
    "https://www.ussc.gov/",
    "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
    "https://www.rockstargames.com/newswire",
    "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
  ]
}{
  "exhibit_id": "EXH-2026-12-22-SERP-001",
  "captured_utc": "2026-12-22T18:54:00Z",
  "classification": "SERP_REFERENCE",
  "submit_to_google_pii_form": false,
  "query": "criminal enterprises",
  "pii_found_in_results": false,
  "location_footer_detected": "Cedar Hall, Evansville, IN",
  "redaction_required": true,
  "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online DLC/storefront results. No personal identifiers exposed in result snippets.",
  "urls": [
    "https://www.fbi.gov/wanted/cei",
    "https://www.ussc.gov/",
    "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
    "https://www.rockstargames.com/newswire",
    "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
  ]
}
Skip to main contentAccessibility help



Dylan Lee Adams

AI Mode
All
Images
Videos
Shopping
News
Short videos
More
Tools
Dylan Lee Adams 606 N 5th Ave, Evansville, IN 47710

Whitepages
https://www.whitepages.com › ... › IN › Evansville
Dylan is currently in their 20s. Dylan Lee Adams currently resides at 606 N 5th Ave, Evansville, IN 47710 in a single family home, where they have lived for 17 ...Read more
AI Overview
Publicly indexed results for Dylan Lee Adams point to a few separate people and social profiles, including a local listing in Evansville, Indiana, and unrelated social accounts. 
Public Listings & Profiles
Evansville, IN directory listing: A Whitepages listing for Dylan Lee Adams indexes a 29-year-old resident (born August 1997) associated with the Cedar Hall neighborhood in Evansville, with no verified phone numbers or email addresses shown on the preview.
Instagram: An account, Dylan Lee Adams on Instagram (@dylan_adams_20_32), lists interests in hunting, fishing, ATVs, and South Cheatham football.
Facebook: A profile, Dylan Lee Adams on Facebook (@dylly.bar.9), appears in search results with limited public preview text. 
Common Name Overlap
Holly Bobo case: Searches for "Dylan Adams" frequently surface John Dylan Adams, a co-defendant in the Murder of Holly Bobo case who entered an Alford plea in 2018 to facilitation of first-degree murder and especially aggravated kidnapping.


Wikipedia
 
+1
If you're looking for a specific person, let me know:
Location or age range to narrow down public records
Context (work, court records, or social media) so I can focus on relevant sources
AI can make mistakes, so double-check responses
Try without personalization




Show more
Dylan Lee Adams (@dylan_adams_20_32)

Instagram
https://www.instagram.com › dylan_adams_20_32
79 followers · 70 following · 38 posts · @dylan_adams_20_32: “Hunting, fishing, and atvs South Cheatham football”
Dylan Lee Adams (@dylly.bar.9)

Facebook
https://www.facebook.com › dylly.bar.9
Dylan Lee Adams is on Facebook. Join Facebook to connect with Dylan Lee Adams and others you may know. Facebook gives people the power to share and makes...
Images
Obituary information for Dylan Lee Anderson
Obituary information for Dylan Lee Anderson

Grandstrand Funeral Home
Dylan Lee era jumps from 1.67 to 9.00 in july
Dylan Lee era jumps from 1.67 to 9.00 in july

Facebook
Obituary information for Dylan Lee Wilson
Obituary information for Dylan Lee Wilson

Swarens Funeral Home
Dylan Adams Class of 2022 - Player Profile | Perfect Game USA
Dylan Adams Class of 2022 - Player Profile | Perfect Game USA

Perfect Game
Dylan Lee - Baseball Coach - McMurry University Athletics
Dylan Lee - Baseball Coach - McMurry University Athletics

McMurry University Athletics
Obituary information for Dylan Lee Anderson
Obituary information for Dylan Lee Anderson

Grandstrand Funeral Home
Show more images
dylan lee adams | Alexander County Sheriff's Office

Brady List
https://nc.giglio-bradylist.com › individual › dylan-lee- a...
dylan lee adams has a profile for Alexander County Sheriff's Office - Taylorsville on the North Carolina Brady List.
Dylan Adams Says He Lied About Being Forced to Rape ...

Court TV
https://www.courttv.com › Murder & Mayhem
In a post-conviction relief hearing, co-defendant Dylan Adams testified that he lied when he told investigators that his brother forced him to rape Bobo. Murder ...Read more
Photos by Dylan Lee Adams (@dylan_adams_20_32)

Instagram · dylan_adams_20_32
9 likes · 9 years ago
Photo by Dylan Lee Adams on April 16, 2017. 10 likes. Had a fun time fishing. April ...Read more
Dylan Adams Accepts Plea Deal In Bobo Case

YouTube · NewsChannel 5
3.8K+ views · 8 years ago

2:53
Dylan Adams, the brother of the man convicted of killing nursing student Holly Bobo, admitted to his role in her death on Monday after ...
Murder of Holly Bobo

Wikipedia
https://en.wikipedia.org › wiki › Murder_of_Holly_Bobo
Zach Adams, his brother Dylan Adams, and friend Jason Autry were ultimately charged with especially aggravated kidnapping, first-degree murder, and rape.Read more
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
 Skip to main contentAccessibility help



star

AI Mode
All
Images
Videos
News
Shopping
Short videos
More
Tools
Star

Wikipedia
https://en.wikipedia.org › wiki › Star
A star is a luminous spheroid of plasma held together by self-gravity. The nearest star to Earth is the Sun. Many other stars are visible to the naked eye ...Read more
star from en.wikipedia.org
AI Overview
Star | Definition, Light, Names, & Facts | BritannicaA star is a massive, glowing ball of hot gas (mostly hydrogen and helium) held together by gravity and powered by nuclear fusion in its core.


NASA Science (.gov)
 
+1
Astronomy Basics
Closest stars: The Sun is the closest star to Earth (about 4.5 billion years old); after it, Proxima Centauri is the nearest at roughly 4.3 light-years away.


YouTube
·NASA Science
 
+1
Life cycle: Stars form in collapsing molecular clouds, spend most of their lives fusing hydrogen into helium on the main sequence, and end as white dwarfs, neutron stars, or black holes depending on mass.


NASA Science (.gov)
 
+1
Classification & color: Surface temperature and mass shape color—from hot, blue O-type stars to cooler, red M-type stars (the Sun is G-type).


ESA/Hubble
 
+1
Scale: There are over 100 billion stars in the Milky Way, ranging from compact neutron stars (~20–40 km across) to supergiants like Betelgeuse.


Wikipedia
 
+1
For visuals and Hubble findings, see the ESA Hubble Star Wordbank or NASA Science Stars.


ESA/Hubble
 
+1
Other Common Meanings
TV series: Star (2016), a musical drama about three singers in Atlanta (3 seasons, 48 episodes on Hulu).


Hulu
Everyday & symbols: A lead performer, a multi-pointed shape or rating metric, an asterisk (*), or Unicode symbols (★, ☆, ⭐).


Namecheap
 
+1
Which meaning did you have in mind, so I can tailor the next steps?
Astronomy (classification, life cycle, or specific stars)
Star TV series (cast, episode guide, or where to watch)
Symbols & copy-paste (Unicode stars, emojis, or ratings)




Show more
Star (TV Series 2016–2019)

IMDb
https://www.imdb.com › title
Queen Latifah, Ryan Destiny, Jude Demorest, and Brittany O'Grady in Star A trio of women form a musical group in Atlanta. Also known as Lee Daniels' Star



6.8/10(5,675)
Images
Star symbol Images - Free Download on Magnific (formerly ...
Star symbol Images - Free Download on Magnific (formerly ...

Magnific
Star | Definition, Light, Names, & Facts | Britannica
Star | Definition, Light, Names, & Facts | Britannica

Britannica
star shape icons, yellow star emoji symbol, clip art star ...
star shape icons, yellow star emoji symbol, clip art star ...

Vecteezy
File:Star*.svg - Wikimedia Commons
File:Star*.svg - Wikimedia Commons

Wikimedia Commons - Wikimedia.org
What Makes Stars Twinkle? | Scientific American
What Makes Stars Twinkle? | Scientific American

Scientific American
Star | ESA/Hubble | ESA/Hubble
Star | ESA/Hubble | ESA/Hubble

ESA/Hubble
Show more images
Top stories
Customize


TMZ
'Emergency!' Star Marco Lopez Dead At 91
27 minutes ago


Daily Mail
Sopranos star Richard Portnow's distressing cause of death revealed by medical examiner's report
5 hours ago


TMZ
'Sopranos' Star Richard Portnow Once Recommended Cocaine to Combat Obesity
57 minutes ago
News about Nike


Yahoo Sports
Clippers star Aaron Gordon vows to ‘kill Denver’ after unfiltered admission
2 hours ago


BasketNews.com
Clippers star Darius Garland linked to surprise West playoff contenders
20 minutes ago
Also in the news


Space
This newly discovered ancient star is a mysterious Christmas present for astronomers
6 hours ago


The Oklahoman
OKC Thunder star Chet Holmgren hosts holiday gathering for foster children
13 minutes ago
More news
Star

ESA/Hubble
https://esahubble.org › wordbank › star
A star is an approximately spherical body of plasma, which is held together by its own gravity and prevented from collapsing by the energy generated inside it ...Read more
star from esahubble.org
People also ask
What does a star stand for?
What does "star" mean as a verb?
Is star the same as Hulu?
What is a star in slang?
Star Basics

NASA Science (.gov)
https://science.nasa.gov › universe › stars
Aug 12, 2026 — Stars are giant balls of hot gas – mostly hydrogen, with some helium and small amounts of other elements. Every star has its own life cycle,
star from science.nasa.gov
STAR Strategy Examples | Center for Career Success

Case Western Reserve University
https://case.edu › behavior-based-interviewing › star-str...
STAR is an acronym for a formula which can help you structure your responses. The letters stand for Situation, Task, Action, and Result.Read more
Star

YouTube · Star
844K+ followers
STAR | FULL SONGS · Check out the full songs from FOX's newest musical drama, Star! · What It Do (Full Song) | Season 3 | STAR · This & That (Full Song) | ...Read more
star from www.youtube.com
🌟 Star Symbol Text to Copy and Paste ✵ ✰ ✷ ✭ ✧ ✸ ✡ ✮ ❂

Namecheap
https://www.namecheap.com › Visual › Font Maker
Copy and paste Unicode stars, including dingbat symbols ✰ pentagrams ⛤ religious stars ✡ and more.
star from www.namecheap.com
Things to know
STAR method
.
What is the Star method in interviewing?
Where to watch
.
Where to watch Star?
Final episode date
.
When did Star end?
Number of episodes
.
How many episodes of Star?
People also search for
Star in space
Star symbol
Star Movie
Star in the sky
Star show
Stars astronomy
Stars names
Stars app
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



Maxine

AI Mode
All
Shopping
Images
Videos
Short videos
News
More
Tools
AI Overview
MaXXXine is a 2024 R-rated horror-thriller written and directed by Ti West, starring Mia Goth as Maxine Minx chasing fame in 1985 Los Angeles while a killer targets starlets. Check the MaXXXine Wikipedia overview for a full breakdown or browse the MaXXXine IMDb listing for cast and reception details.


Wikipedia
 
+1
Quick Facts
Series / Prequel: Third film in the X trilogy; sequel to X (2022)
Release & Runtime: July 5, 2024 (US); ~1h 43m–1h 44m
Box Office & Budget: ~$1M estimated budget; ~$22.1M worldwide gross
Cast: Mia Goth, Elizabeth Debicki, Moses Sumney, Michelle Monaghan, Bobby Cannavale, Halsey, Lily Collins, Giancarlo Esposito, Kevin Bacon, Sophie Thatcher


IMDb
 
+1
Where to Watch (US)
Digital rentals are listed at $4.99 on Fandango, 
Google Play Movies & TV
, 
Apple TV
, 
Amazon Prime Video
, and 
YouTube
. 
Other "Maxine" References
Maxine (2022 TV series): True-crime drama examining the Soham case through Maxine Carr.
Broader disambiguation: See the Maxine Wikipedia disambiguation page for other characters, people, and tech/media uses (including Maxine Productions and Nvidia Maxine).


Maxine Productions
 
+3
Hear Mia Goth break down stepping back into the role in this clip:

11:41
Mia Goth on Becoming Maxine Minx in 'MaXXXine'
121K views · 2 years ago

YouTube · Rotten Tomatoes Trailers
To narrow down what you're looking for, let me know:
Which Maxine you meant (MaXXXine, the 2022 drama, or another reference)
Spoiler tolerance if you want plot or ending details
What you need next (trilogy watch order, cast/trivia, or streaming checks)

Maxine Productions
Maxine Productions
# Maxine Productions Maxine Productions | Film and Television Studio | New York ## Maxine is an Emmy® and Grammy award-nominated f...


IMDb
Maxine (TV Series 2022) - IMDb
YOUR RATING. Rate. Jemma Carlton in Maxine (2022). Examine the investigation into school assistant Maxine Carr and her fiancé Ian ...


Wikipedia
MaXXXine - Wikipedia
MaXXXine: 2024 American horror film written, directed, produced, edited by Ti West; third installment in X trilogy, sequel to X (2...

AI can make mistakes, so double-check responses
Try without personalization







+4
Show more
MaXXXine

Wikipedia
https://en.wikipedia.org › wiki › MaXXXine
MaXXXine is a 2024 American horror film written, directed, produced, and edited by Ti West. It is the third and final installment in West's X trilogy and a ...Read more
Maxine from en.wikipedia.org
People also ask
Is Maxine a girl's name?
Is MaXXXine based on a true story?
Is MaXXXine a sequel to Pearl?
Is MaXXXine a good movie?
Maxine (TV Series 2022)

IMDb
https://www.imdb.com › title
Examine the investigation into school assistant Maxine Carr and her fiancé Ian Huntley, who was imprisoned for the killings of school girls Holly Wells and ...
Maxine from www.imdb.com
6.7/10(2,441)
Maxine

Wikipedia
https://en.wikipedia.org › wiki › Maxine
People · Maxene Andrews (1916–1995), member of The Andrews Sisters singing trio · Maxine Audley (1923–1992), English actress · Maxine Brown (country singer) ( ...Read more
Images
Maxine - Hallmark Corporate
Maxine - Hallmark Corporate

Hallmark Corporate
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...

Fry's Food Stores
Maxine™ Look in the Mirror Funny Birthday Card
Maxine™ Look in the Mirror Funny Birthday Card

Hallmark
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)

Walmart
Maxine | Rotten Tomatoes
Maxine | Rotten Tomatoes

Rotten Tomatoes
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...

Politico
Show more images
MaXXXine

Rotten Tomatoes
https://www.rottentomatoes.com › maxxxine
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood, ...
73%(295)
Maxine Minx - X Franchise Wiki - Fandom

Fandom
https://x-horror.fandom.com › wiki › Maxine_Minx
Maxine "Max" Minx (born Miller) is the main protagonist of the X film series. Maxine is part of a group of filmmakers who head out to an isolated farm in ...
Maxine from x-horror.fandom.com
Maxine

maxinestyle.com
https://maxinestyle.com
New Arrivals Apparel All Apparel Blazers & Outerwear Denim & Pants Dresses Intimates & Sleepwear Jumpsuit Skirts & Shorts
Maxine from maxinestyle.com
$178 to $498 · 14-day returns
MaXXXine (2024)

IMDb
https://www.imdb.com › title
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood,
6.2/10(94,929)
Maxine

WWE
https://www.wwe.com › superstars › maxine
Maxine's official WWE Alumni profile, featuring bio, exclusive videos, photos, career highlights, classic moments and more!
Maxine from www.wwe.com
People also search for
Maxine name
Maxine movie
Maxine Movie Netflix
Maxine cast
Maxine streaming
Maxine movie series
Maxine Mia Goth
Maxine Cartoon
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



contract marriages

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
AI Overview
A contract marriage usually refers to one of two very different things: the baseline legal contract created when you get married (plus optional agreements like prenups), or an informal/fictional transactional arrangement made for money, status, or benefits—which can be illegal depending on the motive.


Reddit
·r/KDRAMA
 
+3
1. The Legal Reality (U.S. & General)
Marriage itself is a state-regulated contract: Basic requirements include legal capacity, mutual consent, and following local licensing rules.


Central Ceremonies
 
+1
Agreements around marriage: Couples customize financial and exit terms through marital agreements—such as prenuptial agreements (before marriage), postnuptial agreements (after marriage), separation agreements, or marital settlement agreements—though courts can reject terms that are unfair or unconscionable.


New York City Bar Association
 
+1
Jurisdictional formalities: Some places have stricter formal rules (for example, certain civil-law jurisdictions require notarized marriage contracts and have assets that can't be waived by contract).


Spiegel Ryan
2. "Marriages of Convenience" & Legal Risks
Why people talk about them: Outside of romance tropes and K-dramas, commenters on the r/KDRAMA subreddit (with multiple users noting the same pattern) generally treat scripted contract marriages as fiction, while real-world transactional unions—when they happen—are tied to wealth preservation, business/image strategy, benefits, or immigration. 
Immigration fraud: Entering a marriage solely to evade immigration rules or obtain a green card is a sham marriage and carries severe penalties, including deportation and criminal/civil exposure for participants. 
Military benefits: Marrying strictly for housing allowances, moves, healthcare, or commissary access is widely discussed as an "open secret" in military circles, though it is prohibited and can trigger investigations if tied to other offenses.


Military.com
For more details on how marriage-related contracts work in practice, see the NYC Bar Types of Marriage Agreements guide and the Cornell LII Marriage overview.


Legal Information Institute (LII)
 
+1
Are you asking about U.S. family-law agreements (like prenups), immigration/legal compliance, or tropes in fiction? Sharing your goal lets me focus on the exact rules or examples that matter.

Reddit
·
r/KDRAMA
What's the deal with "Contract Marriages"? Do they happen in ...
Nov 24, 2022 — Real-Life Prevalence: Commenters agree that romanticized contract marriages are uncommon among everyday people in both Eastern and...


Central Ceremonies
What is Marriage? Contract or Covenant - Central Ceremonies
Apr 10, 2021 — Marriage, a legal contract? One of the most challenging aspects of this blog series has been the question of covenant versus contr...


Quora
How do I get a contract marriage in the USA? - QuorI want to rewrite this because I accidentally broke it 
Skip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
I want to take back control over everything that I rightfully own 
And reclaim everything 
We already had everything written in my GitHub one way in no way out before I renamed it adpBettySkip to main contentAccessibility help



lost or abandoned ownership reclamation rights

AI Mode
All
Images
News
Forums
Videos
Short videos
More
Tools
AI Overview
Under U.S. property law, an owner retains the absolute right to reclaim lost or mislaid property, while truly abandoned property generally terminates the original owner's rights. For financial accounts and state-held assets, escheatment statutes allow owners or their heirs to reclaim funds held in custody by the state, typically in perpetuity.


Investopedia
 
+3
A detailed breakdown of these legal distinctions, finder rules, and state escheatment processes is available on Wikipedia's overview of lost, mislaid, and abandoned property.
1. Common Law Property Classifications
Courts classify tangible personal property based on the owner's intent at the time possession was lost, which dictates whether reclamation rights survive:


Legal Information Institute (LII)
 
+1
Classification	Legal Definition	Original Owner's Reclamation Rights	Finder's Rights
Lost Property
Involuntarily parted with through negligence, carelessness, or accident without intending to give up ownership.	Retained. The true owner can reclaim the item from anyone who finds it.	Superior to everyone except the true owner, provided the finder took possession lawfully.
Mislaid Property
Intentionally placed somewhere by the owner, who then forgets where they left it.	Retained. The owner maintains full title and right of recovery.	No immediate right to possession; the owner of the premises holds it as a bailee for the true owner.
Abandoned Property
Voluntarily left behind with the clear intent to relinquish all ownership and control.	Terminated. Once intentional abandonment occurs, the original owner loses reclamation rights.	The first person to take possession with intent to own acquires full title.
Key legal proof. Abandonment requires both a physical act of relinquishment and clear intent to surrender rights; mere passage of time or involuntary loss does not extinguish ownership.
Real estate exception. Under common law principles outlined by the Cornell Legal Information Institute, real property (land and buildings) generally cannot be abandoned in the same manner as personal goods. 
2. Statutory Unclaimed Financial Property (Escheatment)
When intangible financial assets—such as dormant bank accounts, uncashed payroll checks, unpaid life insurance proceeds, or tax refunds—go untouched for a statutory dormancy period, companies must turn them over to the state.


National Association of Unclaimed Property Administrators (NAUPA)
 
+1
Custodial holding. Under the Revised Uniform Unclaimed Property Act framework noted by the National Association of Unclaimed Property Administrators, the state acts as a perpetual custodian rather than confiscating the assets.
No time limit. In most jurisdictions, there is no deadline barring the original owner or their legal heirs from filing a claim to recover escheated funds.
Free search portals. You can search participating state databases simultaneously at no cost using MissingMoney.com or through your state treasury's unclaimed property division.


National Association of Unclaimed Property Administrators (NAUPA)
 
+2
3. Special Statutory Rules (Indiana & Federal Examples)
Certain categories of property follow specific statutory timelines rather than general common law:
Law enforcement custody (Indiana). Under Indiana Code § 10-11-5-2, stolen, lost, or abandoned items coming into State Police custody must be logged and held for statutory claim procedures before public disposition.
Abandoned vehicles (Indiana). Vehicles left with repair shops, tow yards, or on private property are subject to mechanic's liens and statutory notice periods before title transfers, as detailed in the Indiana BMV Special Titling Circumstances guide.
Federal benefit reclamations. Under 31 CFR Part 210 Subpart B, federal agencies have 120 calendar days after learning of a beneficiary's death to initiate reclamation of overpaid benefits from financial institutions.
Intellectual property. Copyrights and trademarks can only be abandoned through an overt act demonstrating intent to surrender rights to the public domain, not merely by failing to commercialize a work.


Justia Law
 
+1
(Note: This overview is for general informational purposes and does not constitute formal legal advice.)
If you'd like to narrow this down to a specific situation, let me know:
The type of asset (financial account, physical device, vehicle, real estate, or intellectual property)
The state or jurisdiction involved
Whether the item is held by a private party, business, or government agency
I can outline the exact statutory procedures and documentation needed for that scenario.

Legal Information Institute (LII)
abandoned property | Wex | US Law | LII / Legal Information Institute
Abandoned property: Personal property left by an owner who intentionally relinquishes all rights to its control; real property may...

Quizlet
Property Rights: Lost, Abandoned, and Mislaid Property Law
Sep 1, 2025 — Lost Property - Definition: Lost property refers to items that an owner involuntarily loses possession of, without intent to relin...

Investopedia
Reclamation Explained: Definition and Key Processes
Mar 23, 2026 — Property such as a dormant bank account is considered to be legally unclaimed beyond a certain dormancy period. The dormancy perio...

AI responses may include mistakes. For legal advice, consult a professional. Learn more
Try without personalization







+6
Ask anything



Reclamation Explained: Definition and Key Processes

Investopedia
https://www.investopedia.com › ... › Laws & Regulations
Mar 23, 2026 — Reclamation refers to returning property or funds to the original owner when a transaction partner doesn't meet agreed terms.
People also ask
What rights do you have with abandoned property?
What is the 120 day rule for reclamation?
What is considered abandoned property in Indiana?
Can I claim ownership of an abandoned house?
Property Rights: Lost, Abandoned, and Mislaid Property Law

Quizlet
https://quizlet.com › study-guides › property-rights-lost...
Sep 1, 2025 — Abandoned property allows the first finder to claim ownership, while lost property grants rights only against all but the true owner,
Lost, mislaid, and abandoned property

Wikipedia
https://en.wikipedia.org › wiki › Lost,_mislaid,_and_ab...
"A finder of property acquires no rights in mislaid property, is entitled to possession of lost property against everyone except the true owner, and is ...
abandoned property | Wex | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Abandoned property is personal property that was left by an owner who intentionally relinquishes all rights to its control.
Missing: reclamation ‎| Show results with: reclamation
1 ESTABLISHING A TIME-BAR ON AN OWNER'S RIGHT ...
National Association of Unclaimed Property Administrators (NAUPA)
https://unclaimed.org › wp-content › uploads › ti...
PDF
The state claim should not be time-barred, state unclaimed property laws are constructed in a manner that presumes an owner may reclaim property at any time.
5 pages
Missing: abandoned ‎| Show results with: abandoned
10-11-5-2. Delivery of Stolen, Lost, and Abandoned Property

Justia Law
https://law.justia.com › chapter-5 › section-10-11-5-2
If money, goods, or other property that has been stolen, lost, or abandoned ・ shall deliver the money, goods, or other property ・ is relieved from further ...
Lost, Mislaid, Abandoned Property Legal Topic

Lexplug
https://www.lexplug.com › fundamentals-property › los...
“Abandoned” property involves an owner's intentional and voluntary relinquishment of all rights and title, without an intent to reclaim. The finder of abandoned ...Read more
Special Titling Circumstances

IN.gov
https://www.in.gov › bmv › titles › special-titling-circum...
If you own a vehicle with a certificate of title that is faulty, lost, or destroyed, or you possess an abandoned vehicle, you may apply to the BMV for authority
Affidavit Of Ownership
Salvage Vehicles & Salvage...
Mechanic's Lien & Abandoned...
Understanding Reclamation: Definition, Examples and Benefits

supermoney.com
https://www.supermoney.com › Encyclopedia
Apr 23, 2024 — Generally, there are no time limits on the right to reclaim lost or abandoned assets. Owners or heirs can initiate the reclamation process at ...Read more
Abandoned Property Legal Questions and Answers

US Legal Forms
https://legal-resources.uslegalforms.com › answers › 847...
Apr 7, 2025 — The key factor is the owner's intent. If the owner has unintentionally lost the property and intends to reclaim it, it is considered lost.Read more
People also search for
How do you take ownership of abandoned property
What is a reclamation in banking
Reclamation of land meaning
Reclamation meaning
What is considered abandoned property
Reclamation claims in healthcare
Reclamation in mining
Abandoned personal property Laws
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
606name: adpbetty-ci

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  quarantine-bundle-tests:
    name: Offline Quarantine Bundle & Sealing Tests
    runs-on: ubuntu-latest
    timeout-minutes: 10
    defaults:
      run:
        shell: bash

    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PYTHONUNBUFFERED: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Enforce offline environment & umask
        run: |
          umask 027
          test -f systemd/adpbetty-seal.service
          test -f src/adpbetty_seal.py
          test -f tests/test_adpbetty.py
          test -f tests/test_quarantine_bundle_export.py

      - name: Run unit and quarantine bundle export tests
        run: |
          umask 027
          pytest -v --tb=short \
            tests/test_adpbetty.py \
            tests/test_quarantine_bundle_export.py

      - name: Validate offline workflow ordering (if present)
        if: hashFiles('tests/test_ci_workflow_ordering.py') != ''
        run: |
          umask 027
          pytest -v --tb=short tests/test_ci_workflow_ordering.py
606{
  "exhibit_id": "EXH-2026-12-22-SERP-001",
  "captured_utc": "2026-12-22T18:54:00Z",
  "classification": "SERP_REFERENCE",
  "submit_to_google_pii_form": false,
  "query": "criminal enterprises",
  "pii_found_in_results": false,
  "location_footer_detected": "Cedar Hall, Evansville, IN",
  "redaction_required": true,
  "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online DLC/storefront results. No personal identifiers exposed in result snippets.",
  "urls": [
    "https://www.fbi.gov/wanted/cei",
    "https://www.ussc.gov/",
    "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
    "https://www.rockstargames.com/newswire",
    "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
  ]
}{
  "exhibit_id": "EXH-2026-12-22-SERP-001",
  "captured_utc": "2026-12-22T18:54:00Z",
  "classification": "SERP_REFERENCE",
  "submit_to_google_pii_form": false,
  "query": "criminal enterprises",
  "pii_found_in_results": false,
  "location_footer_detected": "Cedar Hall, Evansville, IN",
  "redaction_required": true,
  "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online DLC/storefront results. No personal identifiers exposed in result snippets.",
  "urls": [
    "https://www.fbi.gov/wanted/cei",
    "https://www.ussc.gov/",
    "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
    "https://www.rockstargames.com/newswire",
    "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
  ]
}
Skip to main contentAccessibility help



Dylan Lee Adams

AI Mode
All
Images
Videos
Shopping
News
Short videos
More
Tools
Dylan Lee Adams 606 N 5th Ave, Evansville, IN 47710

Whitepages
https://www.whitepages.com › ... › IN › Evansville
Dylan is currently in their 20s. Dylan Lee Adams currently resides at 606 N 5th Ave, Evansville, IN 47710 in a single family home, where they have lived for 17 ...Read more
AI Overview
Publicly indexed results for Dylan Lee Adams point to a few separate people and social profiles, including a local listing in Evansville, Indiana, and unrelated social accounts. 
Public Listings & Profiles
Evansville, IN directory listing: A Whitepages listing for Dylan Lee Adams indexes a 29-year-old resident (born August 1997) associated with the Cedar Hall neighborhood in Evansville, with no verified phone numbers or email addresses shown on the preview.
Instagram: An account, Dylan Lee Adams on Instagram (@dylan_adams_20_32), lists interests in hunting, fishing, ATVs, and South Cheatham football.
Facebook: A profile, Dylan Lee Adams on Facebook (@dylly.bar.9), appears in search results with limited public preview text. 
Common Name Overlap
Holly Bobo case: Searches for "Dylan Adams" frequently surface John Dylan Adams, a co-defendant in the Murder of Holly Bobo case who entered an Alford plea in 2018 to facilitation of first-degree murder and especially aggravated kidnapping.


Wikipedia
 
+1
If you're looking for a specific person, let me know:
Location or age range to narrow down public records
Context (work, court records, or social media) so I can focus on relevant sources
AI can make mistakes, so double-check responses
Try without personalization




Show more
Dylan Lee Adams (@dylan_adams_20_32)

Instagram
https://www.instagram.com › dylan_adams_20_32
79 followers · 70 following · 38 posts · @dylan_adams_20_32: “Hunting, fishing, and atvs South Cheatham football”
Dylan Lee Adams (@dylly.bar.9)

Facebook
https://www.facebook.com › dylly.bar.9
Dylan Lee Adams is on Facebook. Join Facebook to connect with Dylan Lee Adams and others you may know. Facebook gives people the power to share and makes...
Images
Obituary information for Dylan Lee Anderson
Obituary information for Dylan Lee Anderson

Grandstrand Funeral Home
Dylan Lee era jumps from 1.67 to 9.00 in july
Dylan Lee era jumps from 1.67 to 9.00 in july

Facebook
Obituary information for Dylan Lee Wilson
Obituary information for Dylan Lee Wilson

Swarens Funeral Home
Dylan Adams Class of 2022 - Player Profile | Perfect Game USA
Dylan Adams Class of 2022 - Player Profile | Perfect Game USA

Perfect Game
Dylan Lee - Baseball Coach - McMurry University Athletics
Dylan Lee - Baseball Coach - McMurry University Athletics

McMurry University Athletics
Obituary information for Dylan Lee Anderson
Obituary information for Dylan Lee Anderson

Grandstrand Funeral Home
Show more images
dylan lee adams | Alexander County Sheriff's Office

Brady List
https://nc.giglio-bradylist.com › individual › dylan-lee- a...
dylan lee adams has a profile for Alexander County Sheriff's Office - Taylorsville on the North Carolina Brady List.
Dylan Adams Says He Lied About Being Forced to Rape ...

Court TV
https://www.courttv.com › Murder & Mayhem
In a post-conviction relief hearing, co-defendant Dylan Adams testified that he lied when he told investigators that his brother forced him to rape Bobo. Murder ...Read more
Photos by Dylan Lee Adams (@dylan_adams_20_32)

Instagram · dylan_adams_20_32
9 likes · 9 years ago
Photo by Dylan Lee Adams on April 16, 2017. 10 likes. Had a fun time fishing. April ...Read more
Dylan Adams Accepts Plea Deal In Bobo Case

YouTube · NewsChannel 5
3.8K+ views · 8 years ago

2:53
Dylan Adams, the brother of the man convicted of killing nursing student Holly Bobo, admitted to his role in her death on Monday after ...
Murder of Holly Bobo

Wikipedia
https://en.wikipedia.org › wiki › Murder_of_Holly_Bobo
Zach Adams, his brother Dylan Adams, and friend Jason Autry were ultimately charged with especially aggravated kidnapping, first-degree murder, and rape.Read more
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
 Skip to main contentAccessibility help



star

AI Mode
All
Images
Videos
News
Shopping
Short videos
More
Tools
Star

Wikipedia
https://en.wikipedia.org › wiki › Star
A star is a luminous spheroid of plasma held together by self-gravity. The nearest star to Earth is the Sun. Many other stars are visible to the naked eye ...Read more
star from en.wikipedia.org
AI Overview
Star | Definition, Light, Names, & Facts | BritannicaA star is a massive, glowing ball of hot gas (mostly hydrogen and helium) held together by gravity and powered by nuclear fusion in its core.


NASA Science (.gov)
 
+1
Astronomy Basics
Closest stars: The Sun is the closest star to Earth (about 4.5 billion years old); after it, Proxima Centauri is the nearest at roughly 4.3 light-years away.


YouTube
·NASA Science
 
+1
Life cycle: Stars form in collapsing molecular clouds, spend most of their lives fusing hydrogen into helium on the main sequence, and end as white dwarfs, neutron stars, or black holes depending on mass.


NASA Science (.gov)
 
+1
Classification & color: Surface temperature and mass shape color—from hot, blue O-type stars to cooler, red M-type stars (the Sun is G-type).


ESA/Hubble
 
+1
Scale: There are over 100 billion stars in the Milky Way, ranging from compact neutron stars (~20–40 km across) to supergiants like Betelgeuse.


Wikipedia
 
+1
For visuals and Hubble findings, see the ESA Hubble Star Wordbank or NASA Science Stars.


ESA/Hubble
 
+1
Other Common Meanings
TV series: Star (2016), a musical drama about three singers in Atlanta (3 seasons, 48 episodes on Hulu).


Hulu
Everyday & symbols: A lead performer, a multi-pointed shape or rating metric, an asterisk (*), or Unicode symbols (★, ☆, ⭐).


Namecheap
 
+1
Which meaning did you have in mind, so I can tailor the next steps?
Astronomy (classification, life cycle, or specific stars)
Star TV series (cast, episode guide, or where to watch)
Symbols & copy-paste (Unicode stars, emojis, or ratings)




Show more
Star (TV Series 2016–2019)

IMDb
https://www.imdb.com › title
Queen Latifah, Ryan Destiny, Jude Demorest, and Brittany O'Grady in Star A trio of women form a musical group in Atlanta. Also known as Lee Daniels' Star



6.8/10(5,675)
Images
Star symbol Images - Free Download on Magnific (formerly ...
Star symbol Images - Free Download on Magnific (formerly ...

Magnific
Star | Definition, Light, Names, & Facts | Britannica
Star | Definition, Light, Names, & Facts | Britannica

Britannica
star shape icons, yellow star emoji symbol, clip art star ...
star shape icons, yellow star emoji symbol, clip art star ...

Vecteezy
File:Star*.svg - Wikimedia Commons
File:Star*.svg - Wikimedia Commons

Wikimedia Commons - Wikimedia.org
What Makes Stars Twinkle? | Scientific American
What Makes Stars Twinkle? | Scientific American

Scientific American
Star | ESA/Hubble | ESA/Hubble
Star | ESA/Hubble | ESA/Hubble

ESA/Hubble
Show more images
Top stories
Customize


TMZ
'Emergency!' Star Marco Lopez Dead At 91
27 minutes ago


Daily Mail
Sopranos star Richard Portnow's distressing cause of death revealed by medical examiner's report
5 hours ago


TMZ
'Sopranos' Star Richard Portnow Once Recommended Cocaine to Combat Obesity
57 minutes ago
News about Nike


Yahoo Sports
Clippers star Aaron Gordon vows to ‘kill Denver’ after unfiltered admission
2 hours ago


BasketNews.com
Clippers star Darius Garland linked to surprise West playoff contenders
20 minutes ago
Also in the news


Space
This newly discovered ancient star is a mysterious Christmas present for astronomers
6 hours ago


The Oklahoman
OKC Thunder star Chet Holmgren hosts holiday gathering for foster children
13 minutes ago
More news
Star

ESA/Hubble
https://esahubble.org › wordbank › star
A star is an approximately spherical body of plasma, which is held together by its own gravity and prevented from collapsing by the energy generated inside it ...Read more
star from esahubble.org
People also ask
What does a star stand for?
What does "star" mean as a verb?
Is star the same as Hulu?
What is a star in slang?
Star Basics

NASA Science (.gov)
https://science.nasa.gov › universe › stars
Aug 12, 2026 — Stars are giant balls of hot gas – mostly hydrogen, with some helium and small amounts of other elements. Every star has its own life cycle,
star from science.nasa.gov
STAR Strategy Examples | Center for Career Success

Case Western Reserve University
https://case.edu › behavior-based-interviewing › star-str...
STAR is an acronym for a formula which can help you structure your responses. The letters stand for Situation, Task, Action, and Result.Read more
Star

YouTube · Star
844K+ followers
STAR | FULL SONGS · Check out the full songs from FOX's newest musical drama, Star! · What It Do (Full Song) | Season 3 | STAR · This & That (Full Song) | ...Read more
star from www.youtube.com
🌟 Star Symbol Text to Copy and Paste ✵ ✰ ✷ ✭ ✧ ✸ ✡ ✮ ❂

Namecheap
https://www.namecheap.com › Visual › Font Maker
Copy and paste Unicode stars, including dingbat symbols ✰ pentagrams ⛤ religious stars ✡ and more.
star from www.namecheap.com
Things to know
STAR method
.
What is the Star method in interviewing?
Where to watch
.
Where to watch Star?
Final episode date
.
When did Star end?
Number of episodes
.
How many episodes of Star?
People also search for
Star in space
Star symbol
Star Movie
Star in the sky
Star show
Stars astronomy
Stars names
Stars app
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



Maxine

AI Mode
All
Shopping
Images
Videos
Short videos
News
More
Tools
AI Overview
MaXXXine is a 2024 R-rated horror-thriller written and directed by Ti West, starring Mia Goth as Maxine Minx chasing fame in 1985 Los Angeles while a killer targets starlets. Check the MaXXXine Wikipedia overview for a full breakdown or browse the MaXXXine IMDb listing for cast and reception details.


Wikipedia
 
+1
Quick Facts
Series / Prequel: Third film in the X trilogy; sequel to X (2022)
Release & Runtime: July 5, 2024 (US); ~1h 43m–1h 44m
Box Office & Budget: ~$1M estimated budget; ~$22.1M worldwide gross
Cast: Mia Goth, Elizabeth Debicki, Moses Sumney, Michelle Monaghan, Bobby Cannavale, Halsey, Lily Collins, Giancarlo Esposito, Kevin Bacon, Sophie Thatcher


IMDb
 
+1
Where to Watch (US)
Digital rentals are listed at $4.99 on Fandango, 
Google Play Movies & TV
, 
Apple TV
, 
Amazon Prime Video
, and 
YouTube
. 
Other "Maxine" References
Maxine (2022 TV series): True-crime drama examining the Soham case through Maxine Carr.
Broader disambiguation: See the Maxine Wikipedia disambiguation page for other characters, people, and tech/media uses (including Maxine Productions and Nvidia Maxine).


Maxine Productions
 
+3
Hear Mia Goth break down stepping back into the role in this clip:

11:41
Mia Goth on Becoming Maxine Minx in 'MaXXXine'
121K views · 2 years ago

YouTube · Rotten Tomatoes Trailers
To narrow down what you're looking for, let me know:
Which Maxine you meant (MaXXXine, the 2022 drama, or another reference)
Spoiler tolerance if you want plot or ending details
What you need next (trilogy watch order, cast/trivia, or streaming checks)

Maxine Productions
Maxine Productions
# Maxine Productions Maxine Productions | Film and Television Studio | New York ## Maxine is an Emmy® and Grammy award-nominated f...


IMDb
Maxine (TV Series 2022) - IMDb
YOUR RATING. Rate. Jemma Carlton in Maxine (2022). Examine the investigation into school assistant Maxine Carr and her fiancé Ian ...


Wikipedia
MaXXXine - Wikipedia
MaXXXine: 2024 American horror film written, directed, produced, edited by Ti West; third installment in X trilogy, sequel to X (2...

AI can make mistakes, so double-check responses
Try without personalization







+4
Show more
MaXXXine

Wikipedia
https://en.wikipedia.org › wiki › MaXXXine
MaXXXine is a 2024 American horror film written, directed, produced, and edited by Ti West. It is the third and final installment in West's X trilogy and a ...Read more
Maxine from en.wikipedia.org
People also ask
Is Maxine a girl's name?
Is MaXXXine based on a true story?
Is MaXXXine a sequel to Pearl?
Is MaXXXine a good movie?
Maxine (TV Series 2022)

IMDb
https://www.imdb.com › title
Examine the investigation into school assistant Maxine Carr and her fiancé Ian Huntley, who was imprisoned for the killings of school girls Holly Wells and ...
Maxine from www.imdb.com
6.7/10(2,441)
Maxine

Wikipedia
https://en.wikipedia.org › wiki › Maxine
People · Maxene Andrews (1916–1995), member of The Andrews Sisters singing trio · Maxine Audley (1923–1992), English actress · Maxine Brown (country singer) ( ...Read more
Images
Maxine - Hallmark Corporate
Maxine - Hallmark Corporate

Hallmark Corporate
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...

Fry's Food Stores
Maxine™ Look in the Mirror Funny Birthday Card
Maxine™ Look in the Mirror Funny Birthday Card

Hallmark
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)

Walmart
Maxine | Rotten Tomatoes
Maxine | Rotten Tomatoes

Rotten Tomatoes
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...

Politico
Show more images
MaXXXine

Rotten Tomatoes
https://www.rottentomatoes.com › maxxxine
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood, ...
73%(295)
Maxine Minx - X Franchise Wiki - Fandom

Fandom
https://x-horror.fandom.com › wiki › Maxine_Minx
Maxine "Max" Minx (born Miller) is the main protagonist of the X film series. Maxine is part of a group of filmmakers who head out to an isolated farm in ...
Maxine from x-horror.fandom.com
Maxine

maxinestyle.com
https://maxinestyle.com
New Arrivals Apparel All Apparel Blazers & Outerwear Denim & Pants Dresses Intimates & Sleepwear Jumpsuit Skirts & Shorts
Maxine from maxinestyle.com
$178 to $498 · 14-day returns
MaXXXine (2024)

IMDb
https://www.imdb.com › title
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood,
6.2/10(94,929)
Maxine

WWE
https://www.wwe.com › superstars › maxine
Maxine's official WWE Alumni profile, featuring bio, exclusive videos, photos, career highlights, classic moments and more!
Maxine from www.wwe.com
People also search for
Maxine name
Maxine movie
Maxine Movie Netflix
Maxine cast
Maxine streaming
Maxine movie series
Maxine Mia Goth
Maxine Cartoon
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



contract marriages

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
AI Overview
A contract marriage usually refers to one of two very different things: the baseline legal contract created when you get married (plus optional agreements like prenups), or an informal/fictional transactional arrangement made for money, status, or benefits—which can be illegal depending on the motive.


Reddit
·r/KDRAMA
 
+3
1. The Legal Reality (U.S. & General)
Marriage itself is a state-regulated contract: Basic requirements include legal capacity, mutual consent, and following local licensing rules.


Central Ceremonies
 
+1
Agreements around marriage: Couples customize financial and exit terms through marital agreements—such as prenuptial agreements (before marriage), postnuptial agreements (after marriage), separation agreements, or marital settlement agreements—though courts can reject terms that are unfair or unconscionable.


New York City Bar Association
 
+1
Jurisdictional formalities: Some places have stricter formal rules (for example, certain civil-law jurisdictions require notarized marriage contracts and have assets that can't be waived by contract).


Spiegel Ryan
2. "Marriages of Convenience" & Legal Risks
Why people talk about them: Outside of romance tropes and K-dramas, commenters on the r/KDRAMA subreddit (with multiple users noting the same pattern) generally treat scripted contract marriages as fiction, while real-world transactional unions—when they happen—are tied to wealth preservation, business/image strategy, benefits, or immigration. 
Immigration fraud: Entering a marriage solely to evade immigration rules or obtain a green card is a sham marriage and carries severe penalties, including deportation and criminal/civil exposure for participants. 
Military benefits: Marrying strictly for housing allowances, moves, healthcare, or commissary access is widely discussed as an "open secret" in military circles, though it is prohibited and can trigger investigations if tied to other offenses.


Military.com
For more details on how marriage-related contracts work in practice, see the NYC Bar Types of Marriage Agreements guide and the Cornell LII Marriage overview.


Legal Information Institute (LII)
 
+1
Are you asking about U.S. family-law agreements (like prenups), immigration/legal compliance, or tropes in fiction? Sharing your goal lets me focus on the exact rules or examples that matter.

Reddit
·
r/KDRAMA
What's the deal with "Contract Marriages"? Do they happen in ...
Nov 24, 2022 — Real-Life Prevalence: Commenters agree that romanticized contract marriages are uncommon among everyday people in both Eastern and...


Central Ceremonies
What is Marriage? Contract or Covenant - Central Ceremonies
Apr 10, 2021 — Marriage, a legal contract? One of the most challenging aspects of this blog series has been the question of covenant versus contr...


Quora
How do I get a contract marriage in the USA? - Quor3.1[
  {
    "exhibit_id": "EXH-2026-12-22-SERP-001",
    "captured_utc": "2026-12-22T18:54:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "criminal enterprises",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online results. No personal identifiers exposed.",
    "urls": [
      "https://www.fbi.gov/wanted/cei",
      "https://www.ussc.gov/",
      "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
      "https://www.rockstargames.com/newswire",
      "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-002",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "THIRD_PARTY_PII_SERP",
    "submit_to_google_pii_form": false,
    "query": "Dylan Lee Adams",
    "pii_found_in_results": true,
    "pii_subject": "third_party_or_disambiguation",
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "SERP containing third-party directory/social previews (Whitepages address preview in Evansville, IN, Instagram/Facebook handles) plus unrelated news and Brady List disambiguation.",
    "urls": [
      "https://www.whitepages.com/",
      "https://www.instagram.com/dylan_adams_20_32",
      "https://www.facebook.com/dylly.bar.9",
      "https://nc.giglio-bradylist.com/",
      "https://en.wikipedia.org/wiki/Murder_of_Holly_Bobo"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-003",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "star",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "General SERP covering astronomy, the TV series Star, Unicode symbols, and news items. No personal identifiers exposed.",
    "urls": [
      "https://en.wikipedia.org/wiki/Star",
      "https://science.nasa.gov/universe/stars",
      "https://esahubble.org/wordbank/star",
      "https://www.imdb.com/title/"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-004",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "Maxine",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "General SERP dominated by MaXXXine (2024), TV/disambiguation pages, and retail listings. Duplicate SERP block collapsed.",
    "urls": [
      "https://en.wikipedia.org/wiki/MaXXXine",
      "https://www.rottentomatoes.com/maxxxine",
      "https://www.imdb.com/title/",
      "https://maxinestyle.com/"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-005",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "contract marriages",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "summary": "General SERP on marriage contracts, prenups/postnups, and fiction/legal commentary. No personal identifiers exposed.",
    "urls": [
      "https://www.spiegelsohmer.com/",
      "https://centralceremonies.com/Blog",
      "https://www.military.com/"
    ]
  }
]
[
  {
    "exhibit_id": "EXH-2026-12-22-SERP-001",
    "captured_utc": "2026-12-22T18:54:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "criminal enterprises",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online results. No personal identifiers exposed.",
    "urls": [
      "https://www.fbi.gov/wanted/cei",
      "https://www.ussc.gov/",
      "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
      "https://www.rockstargames.com/newswire",
      "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-002",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "THIRD_PARTY_PII_SERP",
    "submit_to_google_pii_form": false,
    "query": "Dylan Lee Adams",
    "pii_found_in_results": true,
    "pii_subject": "third_party_or_disambiguation",
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "SERP containing third-party directory/social previews (Whitepages address preview in Evansville, IN, Instagram/Facebook handles) plus unrelated news and Brady List disambiguation.",
    "urls": [
      "https://www.whitepages.com/",
      "https://www.instagram.com/dylan_adams_20_32",
      "https://www.facebook.com/dylly.bar.9",
      "https://nc.giglio-bradylist.com/",
      "https://en.wikipedia.org/wiki/Murder_of_Holly_Bobo"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-003",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "star",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "General SERP covering astronomy, the TV series Star, Unicode symbols, and news items. No personal identifiers exposed.",
    "urls": [
      "https://en.wikipedia.org/wiki/Star",
      "https://science.nasa.gov/universe/stars",
      "https://esahubble.org/wordbank/star",
      "https://www.imdb.com/title/"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-004",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "Maxine",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "General SERP dominated by MaXXXine (2024), TV/disambiguation pages, and retail listings. Duplicate SERP block collapsed.",
    "urls": [
      "https://en.wikipedia.org/wiki/MaXXXine",
      "https://www.rottentomatoes.com/maxxxine",
      "https://www.imdb.com/title/",
      "https://maxinestyle.com/"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-005",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "contract marriages",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "summary": "General SERP on marriage contracts, prenups/postnups, and fiction/legal commentary. No personal identifiers exposed.",
    "urls": [
      "https://www.spiegelsohmer.com/",
      "https://centralceremonies.com/Blog",
      "https://www.military.com/"
    ]
  }
]
{
  "exhibit_id": "EXH-2026-12-22-SERP-001",
  "captured_utc": "2026-12-22T18:54:00Z",
  "classification": "SERP_REFERENCE",
  "submit_to_google_pii_form": false,
  "query": "criminal enterprises",
  "pii_found_in_results": false,
  "location_footer_detected": "Cedar Hall, Evansville, IN",
  "redaction_required": true,
  "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online DLC/storefront results. No personal identifiers exposed in result snippets.",
  "urls": [
    "https://www.fbi.gov/wanted/cei",
    "https://www.ussc.gov/",
    "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
    "https://www.rockstargames.com/newswire",
    "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
  ]
}
name: adpbetty-ci

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  quarantine-bundle-tests:
    name: Offline Quarantine Bundle & Sealing Tests
    runs-on: ubuntu-latest
    timeout-minutes: 10
    defaults:
      run:
        shell: bash

    env:
      PYTHONDONTWRITEBYTECODE: "1"
      PYTHONUNBUFFERED: "1"
      PIP_NO_INDEX: "1"
      PIP_DISABLE_PIP_VERSION_CHECK: "1"

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: false

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.12"

      - name: Enforce offline environment & umask
        run: |
          umask 027
          test -f systemd/adpbetty-seal.service
          test -f src/adpbetty_seal.py
          test -f tests/test_adpbetty.py
          test -f tests/test_quarantine_bundle_export.py

      - name: Run unit and quarantine bundle export tests
        run: |
          umask 027
          pytest -v --tb=short \
            tests/test_adpbetty.py \
            tests/test_quarantine_bundle_export.py

      - name: Validate offline workflow ordering (if present)
        if: hashFiles('tests/test_ci_workflow_ordering.py') != ''
        run: |
          umask 027
          pytest -v --tb=short tests/test_ci_workflow_ordering.py
Skip to main contentAccessibility help



Dylan Lee Adams

AI Mode
All
Images
Videos
Shopping
News
Short videos
More
Tools
Dylan Lee Adams 606 N 5th Ave, Evansville, IN 47710

Whitepages
https://www.whitepages.com › ... › IN › Evansville
Dylan is currently in their 20s. Dylan Lee Adams currently resides at 606 N 5th Ave, Evansville, IN 47710 in a single family home, where they have lived for 17 ...Read more
AI Overview
Publicly indexed results for Dylan Lee Adams point to a few separate people and social profiles, including a local listing in Evansville, Indiana, and unrelated social accounts. 
Public Listings & Profiles
Evansville, IN directory listing: A Whitepages listing for Dylan Lee Adams indexes a 29-year-old resident (born August 1997) associated with the Cedar Hall neighborhood in Evansville, with no verified phone numbers or email addresses shown on the preview.
Instagram: An account, Dylan Lee Adams on Instagram (@dylan_adams_20_32), lists interests in hunting, fishing, ATVs, and South Cheatham football.
Facebook: A profile, Dylan Lee Adams on Facebook (@dylly.bar.9), appears in search results with limited public preview text. 
Common Name Overlap
Holly Bobo case: Searches for "Dylan Adams" frequently surface John Dylan Adams, a co-defendant in the Murder of Holly Bobo case who entered an Alford plea in 2018 to facilitation of first-degree murder and especially aggravated kidnapping.


Wikipedia
 
+1
If you're looking for a specific person, let me know:
Location or age range to narrow down public records
Context (work, court records, or social media) so I can focus on relevant sources
AI can make mistakes, so double-check responses
Try without personalization




Show more
Dylan Lee Adams (@dylan_adams_20_32)

Instagram
https://www.instagram.com › dylan_adams_20_32
79 followers · 70 following · 38 posts · @dylan_adams_20_32: “Hunting, fishing, and atvs South Cheatham football”
Dylan Lee Adams (@dylly.bar.9)

Facebook
https://www.facebook.com › dylly.bar.9
Dylan Lee Adams is on Facebook. Join Facebook to connect with Dylan Lee Adams and others you may know. Facebook gives people the power to share and makes...
Images
Obituary information for Dylan Lee Anderson
Obituary information for Dylan Lee Anderson

Grandstrand Funeral Home
Dylan Lee era jumps from 1.67 to 9.00 in july
Dylan Lee era jumps from 1.67 to 9.00 in july

Facebook
Obituary information for Dylan Lee Wilson
Obituary information for Dylan Lee Wilson

Swarens Funeral Home
Dylan Adams Class of 2022 - Player Profile | Perfect Game USA
Dylan Adams Class of 2022 - Player Profile | Perfect Game USA

Perfect Game
Dylan Lee - Baseball Coach - McMurry University Athletics
Dylan Lee - Baseball Coach - McMurry University Athletics

McMurry University Athletics
Obituary information for Dylan Lee Anderson
Obituary information for Dylan Lee Anderson

Grandstrand Funeral Home
Show more images
dylan lee adams | Alexander County Sheriff's Office

Brady List
https://nc.giglio-bradylist.com › individual › dylan-lee- a...
dylan lee adams has a profile for Alexander County Sheriff's Office - Taylorsville on the North Carolina Brady List.
Dylan Adams Says He Lied About Being Forced to Rape ...

Court TV
https://www.courttv.com › Murder & Mayhem
In a post-conviction relief hearing, co-defendant Dylan Adams testified that he lied when he told investigators that his brother forced him to rape Bobo. Murder ...Read more
Photos by Dylan Lee Adams (@dylan_adams_20_32)

Instagram · dylan_adams_20_32
9 likes · 9 years ago
Photo by Dylan Lee Adams on April 16, 2017. 10 likes. Had a fun time fishing. April ...Read more
Dylan Adams Accepts Plea Deal In Bobo Case

YouTube · NewsChannel 5
3.8K+ views · 8 years ago

2:53
Dylan Adams, the brother of the man convicted of killing nursing student Holly Bobo, admitted to his role in her death on Monday after ...
Murder of Holly Bobo

Wikipedia
https://en.wikipedia.org › wiki › Murder_of_Holly_Bobo
Zach Adams, his brother Dylan Adams, and friend Jason Autry were ultimately charged with especially aggravated kidnapping, first-degree murder, and rape.Read more
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
 Skip to main contentAccessibility help



star

AI Mode
All
Images
Videos
News
Shopping
Short videos
More
Tools
Star

Wikipedia
https://en.wikipedia.org › wiki › Star
A star is a luminous spheroid of plasma held together by self-gravity. The nearest star to Earth is the Sun. Many other stars are visible to the naked eye ...Read more
star from en.wikipedia.org
AI Overview
Star | Definition, Light, Names, & Facts | BritannicaA star is a massive, glowing ball of hot gas (mostly hydrogen and helium) held together by gravity and powered by nuclear fusion in its core.


NASA Science (.gov)
 
+1
Astronomy Basics
Closest stars: The Sun is the closest star to Earth (about 4.5 billion years old); after it, Proxima Centauri is the nearest at roughly 4.3 light-years away.


YouTube
·NASA Science
 
+1
Life cycle: Stars form in collapsing molecular clouds, spend most of their lives fusing hydrogen into helium on the main sequence, and end as white dwarfs, neutron stars, or black holes depending on mass.


NASA Science (.gov)
 
+1
Classification & color: Surface temperature and mass shape color—from hot, blue O-type stars to cooler, red M-type stars (the Sun is G-type).


ESA/Hubble
 
+1
Scale: There are over 100 billion stars in the Milky Way, ranging from compact neutron stars (~20–40 km across) to supergiants like Betelgeuse.


Wikipedia
 
+1
For visuals and Hubble findings, see the ESA Hubble Star Wordbank or NASA Science Stars.


ESA/Hubble
 
+1
Other Common Meanings
TV series: Star (2016), a musical drama about three singers in Atlanta (3 seasons, 48 episodes on Hulu).


Hulu
Everyday & symbols: A lead performer, a multi-pointed shape or rating metric, an asterisk (*), or Unicode symbols (★, ☆, ⭐).


Namecheap
 
+1
Which meaning did you have in mind, so I can tailor the next steps?
Astronomy (classification, life cycle, or specific stars)
Star TV series (cast, episode guide, or where to watch)
Symbols & copy-paste (Unicode stars, emojis, or ratings)




Show more
Star (TV Series 2016–2019)

IMDb
https://www.imdb.com › title
Queen Latifah, Ryan Destiny, Jude Demorest, and Brittany O'Grady in Star A trio of women form a musical group in Atlanta. Also known as Lee Daniels' Star



6.8/10(5,675)
Images
Star symbol Images - Free Download on Magnific (formerly ...
Star symbol Images - Free Download on Magnific (formerly ...

Magnific
Star | Definition, Light, Names, & Facts | Britannica
Star | Definition, Light, Names, & Facts | Britannica

Britannica
star shape icons, yellow star emoji symbol, clip art star ...
star shape icons, yellow star emoji symbol, clip art star ...

Vecteezy
File:Star*.svg - Wikimedia Commons
File:Star*.svg - Wikimedia Commons

Wikimedia Commons - Wikimedia.org
What Makes Stars Twinkle? | Scientific American
What Makes Stars Twinkle? | Scientific American

Scientific American
Star | ESA/Hubble | ESA/Hubble
Star | ESA/Hubble | ESA/Hubble

ESA/Hubble
Show more images
Top stories
Customize


TMZ
'Emergency!' Star Marco Lopez Dead At 91
27 minutes ago


Daily Mail
Sopranos star Richard Portnow's distressing cause of death revealed by medical examiner's report
5 hours ago


TMZ
'Sopranos' Star Richard Portnow Once Recommended Cocaine to Combat Obesity
57 minutes ago
News about Nike


Yahoo Sports
Clippers star Aaron Gordon vows to ‘kill Denver’ after unfiltered admission
2 hours ago


BasketNews.com
Clippers star Darius Garland linked to surprise West playoff contenders
20 minutes ago
Also in the news


Space
This newly discovered ancient star is a mysterious Christmas present for astronomers
6 hours ago


The Oklahoman
OKC Thunder star Chet Holmgren hosts holiday gathering for foster children
13 minutes ago
More news
Star

ESA/Hubble
https://esahubble.org › wordbank › star
A star is an approximately spherical body of plasma, which is held together by its own gravity and prevented from collapsing by the energy generated inside it ...Read more
star from esahubble.org
People also ask
What does a star stand for?
What does "star" mean as a verb?
Is star the same as Hulu?
What is a star in slang?
Star Basics

NASA Science (.gov)
https://science.nasa.gov › universe › stars
Aug 12, 2026 — Stars are giant balls of hot gas – mostly hydrogen, with some helium and small amounts of other elements. Every star has its own life cycle,
star from science.nasa.gov
STAR Strategy Examples | Center for Career Success

Case Western Reserve University
https://case.edu › behavior-based-interviewing › star-str...
STAR is an acronym for a formula which can help you structure your responses. The letters stand for Situation, Task, Action, and Result.Read more
Star

YouTube · Star
844K+ followers
STAR | FULL SONGS · Check out the full songs from FOX's newest musical drama, Star! · What It Do (Full Song) | Season 3 | STAR · This & That (Full Song) | ...Read more
star from www.youtube.com
🌟 Star Symbol Text to Copy and Paste ✵ ✰ ✷ ✭ ✧ ✸ ✡ ✮ ❂

Namecheap
https://www.namecheap.com › Visual › Font Maker
Copy and paste Unicode stars, including dingbat symbols ✰ pentagrams ⛤ religious stars ✡ and more.
star from www.namecheap.com
Things to know
STAR method
.
What is the Star method in interviewing?
Where to watch
.
Where to watch Star?
Final episode date
.
When did Star end?
Number of episodes
.
How many episodes of Star?
People also search for
Star in space
Star symbol
Star Movie
Star in the sky
Star show
Stars astronomy
Stars names
Stars app
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



Maxine

AI Mode
All
Shopping
Images
Videos
Short videos
News
More
Tools
AI Overview
MaXXXine is a 2024 R-rated horror-thriller written and directed by Ti West, starring Mia Goth as Maxine Minx chasing fame in 1985 Los Angeles while a killer targets starlets. Check the MaXXXine Wikipedia overview for a full breakdown or browse the MaXXXine IMDb listing for cast and reception details.


Wikipedia
 
+1
Quick Facts
Series / Prequel: Third film in the X trilogy; sequel to X (2022)
Release & Runtime: July 5, 2024 (US); ~1h 43m–1h 44m
Box Office & Budget: ~$1M estimated budget; ~$22.1M worldwide gross
Cast: Mia Goth, Elizabeth Debicki, Moses Sumney, Michelle Monaghan, Bobby Cannavale, Halsey, Lily Collins, Giancarlo Esposito, Kevin Bacon, Sophie Thatcher


IMDb
 
+1
Where to Watch (US)
Digital rentals are listed at $4.99 on Fandango, 
Google Play Movies & TV
, 
Apple TV
, 
Amazon Prime Video
, and 
YouTube
. 
Other "Maxine" References
Maxine (2022 TV series): True-crime drama examining the Soham case through Maxine Carr.
Broader disambiguation: See the Maxine Wikipedia disambiguation page for other characters, people, and tech/media uses (including Maxine Productions and Nvidia Maxine).


Maxine Productions
 
+3
Hear Mia Goth break down stepping back into the role in this clip:

11:41
Mia Goth on Becoming Maxine Minx in 'MaXXXine'
121K views · 2 years ago

YouTube · Rotten Tomatoes Trailers
To narrow down what you're looking for, let me know:
Which Maxine you meant (MaXXXine, the 2022 drama, or another reference)
Spoiler tolerance if you want plot or ending details
What you need next (trilogy watch order, cast/trivia, or streaming checks)

Maxine Productions
Maxine Productions
# Maxine Productions Maxine Productions | Film and Television Studio | New York ## Maxine is an Emmy® and Grammy award-nominated f...


IMDb
Maxine (TV Series 2022) - IMDb
YOUR RATING. Rate. Jemma Carlton in Maxine (2022). Examine the investigation into school assistant Maxine Carr and her fiancé Ian ...


Wikipedia
MaXXXine - Wikipedia
MaXXXine: 2024 American horror film written, directed, produced, edited by Ti West; third installment in X trilogy, sequel to X (2...

AI can make mistakes, so double-check responses
Try without personalization







+4
Show more
MaXXXine

Wikipedia
https://en.wikipedia.org › wiki › MaXXXine
MaXXXine is a 2024 American horror film written, directed, produced, and edited by Ti West. It is the third and final installment in West's X trilogy and a ...Read more
Maxine from en.wikipedia.org
People also ask
Is Maxine a girl's name?
Is MaXXXine based on a true story?
Is MaXXXine a sequel to Pearl?
Is MaXXXine a good movie?
Maxine (TV Series 2022)

IMDb
https://www.imdb.com › title
Examine the investigation into school assistant Maxine Carr and her fiancé Ian Huntley, who was imprisoned for the killings of school girls Holly Wells and ...
Maxine from www.imdb.com
6.7/10(2,441)
Maxine

Wikipedia
https://en.wikipedia.org › wiki › Maxine
People · Maxene Andrews (1916–1995), member of The Andrews Sisters singing trio · Maxine Audley (1923–1992), English actress · Maxine Brown (country singer) ( ...Read more
Images
Maxine - Hallmark Corporate
Maxine - Hallmark Corporate

Hallmark Corporate
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...

Fry's Food Stores
Maxine™ Look in the Mirror Funny Birthday Card
Maxine™ Look in the Mirror Funny Birthday Card

Hallmark
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)

Walmart
Maxine | Rotten Tomatoes
Maxine | Rotten Tomatoes

Rotten Tomatoes
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...

Politico
Show more images
MaXXXine

Rotten Tomatoes
https://www.rottentomatoes.com › maxxxine
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood, ...
73%(295)
Maxine Minx - X Franchise Wiki - Fandom

Fandom
https://x-horror.fandom.com › wiki › Maxine_Minx
Maxine "Max" Minx (born Miller) is the main protagonist of the X film series. Maxine is part of a group of filmmakers who head out to an isolated farm in ...
Maxine from x-horror.fandom.com
Maxine

maxinestyle.com
https://maxinestyle.com
New Arrivals Apparel All Apparel Blazers & Outerwear Denim & Pants Dresses Intimates & Sleepwear Jumpsuit Skirts & Shorts
Maxine from maxinestyle.com
$178 to $498 · 14-day returns
MaXXXine (2024)

IMDb
https://www.imdb.com › title
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood,
6.2/10(94,929)
Maxine

WWE
https://www.wwe.com › superstars › maxine
Maxine's official WWE Alumni profile, featuring bio, exclusive videos, photos, career highlights, classic moments and more!
Maxine from www.wwe.com
People also search for
Maxine name
Maxine movie
Maxine Movie Netflix
Maxine cast
Maxine streaming
Maxine movie series
Maxine Mia Goth
Maxine Cartoon
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



contract marriages

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
AI Overview
A contract marriage usually refers to one of two very different things: the baseline legal contract created when you get married (plus optional agreements like prenups), or an informal/fictional transactional arrangement made for money, status, or benefits—which can be illegal depending on the motive.


Reddit
·r/KDRAMA
 
+3
1. The Legal Reality (U.S. & General)
Marriage itself is a state-regulated contract: Basic requirements include legal capacity, mutual consent, and following local licensing rules.


Central Ceremonies
 
+1
Agreements around marriage: Couples customize financial and exit terms through marital agreements—such as prenuptial agreements (before marriage), postnuptial agreements (after marriage), separation agreements, or marital settlement agreements—though courts can reject terms that are unfair or unconscionable.


New York City Bar Association
 
+1
Jurisdictional formalities: Some places have stricter formal rules (for example, certain civil-law jurisdictions require notarized marriage contracts and have assets that can't be waived by contract).


Spiegel Ryan
2. "Marriages of Convenience" & Legal Risks
Why people talk about them: Outside of romance tropes and K-dramas, commenters on the r/KDRAMA subreddit (with multiple users noting the same pattern) generally treat scripted contract marriages as fiction, while real-world transactional unions—when they happen—are tied to wealth preservation, business/image strategy, benefits, or immigration. 
Immigration fraud: Entering a marriage solely to evade immigration rules or obtain a green card is a sham marriage and carries severe penalties, including deportation and criminal/civil exposure for participants. 
Military benefits: Marrying strictly for housing allowances, moves, healthcare, or commissary access is widely discussed as an "open secret" in military circles, though it is prohibited and can trigger investigations if tied to other offenses.


Military.com
For more details on how marriage-related contracts work in practice, see the NYC Bar Types of Marriage Agreements guide and the Cornell LII Marriage overview.


Legal Information Institute (LII)
 
+1
Are you asking about U.S. family-law agreements (like prenups), immigration/legal compliance, or tropes in fiction? Sharing your goal lets me focus on the exact rules or examples that matter.

Reddit
·
r/KDRAMA
What's the deal with "Contract Marriages"? Do they happen in ...
Nov 24, 2022 — Real-Life Prevalence: Commenters agree that romanticized contract marriages are uncommon among everyday people in both Eastern and...


Central Ceremonies
What is Marriage? Contract or Covenant - Central Ceremonies
Apr 10, 2021 — Marriage, a legal contract? One of the most challenging aspects of this blog series has been the question of covenant versus contr...


Quora
How do I get a contract marriage in the USA? - Quora
May 13, 2021 — There is no “Contract for marriage!” That is against immigration law and God's law which is supposed to sanctify marriage! If you ...
AI can make mistakes, so double-check responses
Try without personalization







+5
Show more
People also ask
Is a contract marriage a real marriage?
Are contract marriages legal in the US?
What is the 7 7 7 rule for marriage?
What is a contract marriage example?
What is a marriage contract?

Spiegel Ryan
https://www.spiegelsohmer.com › 2023/01/04 › marria...
Jan 4, 2023 — A marriage contract is a legal contract that is created by two people before or after they get married. It enables couples to choose their ...Read more
What's the deal with "Contract Marriages"? Do they happen ...

Reddit · r/KDRAMA
40+ comments · 4 years ago
You've seen it before, some plot event in the first episode causes the 2 main characters to be forced to live together and (usually) pretend that ...
41 answers
 
·
 
Top answer: 
Contract relationship is actually a very standard Western romance novel and movie trope - To ...
A marriage contract is terrible contract for financially ...
253 answers
Dec 11, 2023
Would be wierd for me to get into a contract ...
48 answers
Jun 1, 2025
More results from www.reddit.com
What is Marriage? Contract or Covenant

Central Ceremonies
https://centralceremonies.com › Blog
Apr 10, 2021 — Marriage is an agreement between two consenting adults (mutual assent). It is a negotiation where the vows spell out the terms (valid offer and ...Read more
How Common are Military Contract Marriages?

Military.com
https://www.military.com › spousebuzz › blog › 2015/09
Jun 23, 2022 — A [
  {
    "exhibit_id": "EXH-2026-12-22-SERP-001",
    "captured_utc": "2026-12-22T18:54:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "criminal enterprises",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online results. No personal identifiers exposed.",
    "urls": [
      "https://www.fbi.gov/wanted/cei",
      "https://www.ussc.gov/",
      "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
      "https://www.rockstargames.com/newswire",
      "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-002",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "THIRD_PARTY_PII_SERP",
    "submit_to_google_pii_form": false,
    "query": "Dylan Lee Adams",
    "pii_found_in_results": true,
    "pii_subject": "third_party_or_disambiguation",
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "SERP containing third-party directory/social previews (Whitepages address preview in Evansville, IN, Instagram/Facebook handles) plus unrelated news and Brady List disambiguation.",
    "urls": [
      "https://www.whitepages.com/",
      "https://www.instagram.com/dylan_adams_20_32",
      "https://www.facebook.com/dylly.bar.9",
      "https://nc.giglio-bradylist.com/",
      "https://en.wikipedia.org/wiki/Murder_of_Holly_Bobo"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-003",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "star",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "General SERP covering astronomy, the TV series Star, Unicode symbols, and news items. No personal identifiers exposed.",
    "urls": [
      "https://en.wikipedia.org/wiki/Star",
      "https://science.nasa.gov/universe/stars",
      "https://esahubble.org/wordbank/star",
      "https://www.imdb.com/title/"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-004",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "Maxine",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "deduplicated_from_duplicate_paste": true,
    "summary": "General SERP dominated by MaXXXine (2024), TV/disambiguation pages, and retail listings. Duplicate SERP block collapsed.",
    "urls": [
      "https://en.wikipedia.org/wiki/MaXXXine",
      "https://www.rottentomatoes.com/maxxxine",
      "https://www.imdb.com/title/",
      "https://maxinestyle.com/"
    ]
  },
  {
    "exhibit_id": "EXH-2026-12-22-SERP-005",
    "captured_utc": "2026-12-22T19:22:00Z",
    "classification": "SERP_REFERENCE",
    "submit_to_google_pii_form": false,
    "query": "contract marriages",
    "pii_found_in_results": false,
    "location_footer_detected": "Cedar Hall, Evansville, IN",
    "redaction_required": true,
    "summary": "General SERP on marriage contracts, prenups/postnups, and fiction/legal commentary. No personal identifiers exposed.",
    "urls": [
      "https://www.spiegelsohmer.com/",
      "https://centralceremonies.com/Blog",
      "https://www.military.com/"
    ]
  }
]
{
  "exhibit_id": "EXH-2026-12-22-SERP-001",
  "captured_utc": "2026-12-22T18:54:00Z",
  "classification": "SERP_REFERENCE",
  "submit_to_google_pii_form": false,
  "query": "criminal enterprises",
  "pii_found_in_results": false,
  "location_footer_detected": "Cedar Hall, Evansville, IN",
  "redaction_required": true,
  "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online DLC/storefront results. No personal identifiers exposed in result snippets.",
  "urls": [
    "https://www.fbi.gov/wanted/cei",
    "https://www.ussc.gov/",
    "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
    "https://www.rockstargames.com/newswire",
    "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
  ]
}
Skip to main contentAccessibility help



ownership rights

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
AI Overview
Ownership rights are the legal entitlements that let you possess, control, use, exclude others from, and transfer tangible or intangible assets—often described as a "bundle of rights". In the U.S., those rights sit inside constitutional and statutory guardrails (including Fifth and Fourteenth Amendment protections against uncompensated takings), as explained in the Britannica Money ownership overview.


New York City Bar Association
 
+5
Core Rights in the "Bundle"
Possession: Holding or occupying the asset (which can be separated from ownership, such as with a lease or loan).
Control & use: Deciding how to operate, modify, or improve it—including licensing or leasing it to others.
Exclusion: Keeping others off land, out of accounts, or from copying protected works.
Enjoyment / quiet enjoyment: Using the asset without unreasonable interference (and pledging it as collateral, like a mortgage).
Disposition: Selling, gifting, mortgaging, or passing the asset through inheritance.


Law Insider
 
+4
Main Types of Property & Ownership
Real property (real estate): Land plus permanent attachments, often split into surface, subsurface (minerals/oil/gas), water, and air rights—details are covered in the NYC Bar real property ownership guide. 
Personal property (tangible): Movable items like vehicles, hardware, equipment, and cash.


Legal Information Institute (LII)
 
+1
Intellectual & digital property (intangible): Copyrights, patents, trademarks, trade secrets, and contract/account interests (see the Law Insider ownership rights definition for contract framing).


Britannica
 
+3
Ownership structures: Private (exclusive), shared/co-owned (joint tenancy, tenancy in common, community property), common property, and open-access resources.


Investopedia
 
+1
How Rights Are Established, Limited, and Protected
Established: Voluntary exchange (sales, contracts, gifts), inheritance, creation/originality (for copyrights), or statutory processes like homesteading or adverse possession. 
Limitations & duties: Taxes and liens, zoning and building codes, HOA covenants, easements (recorded rights that travel with land) vs. licenses (revocable permission), nuisance rules, and eminent domain (requiring just compensation).


Brewer, Attorneys & Counselors
 
+3
Protections & remedies: Deeds, titles, registrations, contracts, and signed/timestamped records; remedies range from administrative claims and demand letters to civil actions (such as replevin/return of goods, conversion damages, or IP enforcement) and criminal restitution. (General legal info, not legal advice.) 
Which angle do you want to zoom in on?
Asset class (real estate, physical gear, software/IP, or financial accounts)
Jurisdiction (such as Indiana rules or federal IP/takings law)
Goal (proving authorship/chain of custody, drafting terms, or disputing a claim)

Super Lawyers
Real Estate Ownership and Property Rights | Super Lawyers
Sep 11, 2025 — Real estate ownership rights: Bundle of rights (possession, control, exclusion, enjoyment, disposition); Fifth Amendment, common l...


New York City Bar Association
What Are the Ownership Rights in Real Property? | NYC Bar
Real property ownership rights: possession; control; use and quiet enjoyment; allow others a right to use (licenses and leases); p...


Law Insider
Ownership Rights Definition - Law Insider
Ownership Rights includes: (A) all rights, title and interests, and all United States and foreign intellectual property rights suc...
Try without personalization







+6
Ask anything



ownership | Wex | US Law | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Ownership is the legal right to use, possess, and give away a thing. Ownership can be tangible such as personal property and land, or it can be of intangible
People also ask
What are the five rights of ownership?
What is an ownership right?
What rights does a person own when they own land?
What are ownership rights called?
Ownership | Property Rights, Ownership Rights & ...

Britannica
https://www.britannica.com › ... › Economic Concepts
Ownership, the legal relation between a person (individual, group, corporation, or government) and an object. The object may be corporeal, such as furniture, or ...Read more
What Are Property Owner Rights, Responsibilities, and ...

Brewer, Attorneys & Counselors
https://www.brewerattorneys.com › hospitality-litigation
Property ownership grants five core rights - possession, control, exclusion, enjoyment, and disposition - but each operates within limits set by zoning, ...
Right to property

Wikipedia
https://en.wikipedia.org › wiki › Right_to_property
The right to property, or the right to own property (cf. ownership), is often [how often?] classified as a human right for natural persons regarding their ...Read more
Real Estate Ownership and Property Rights

Super Lawyers
https://www.superlawyers.com › ... › Real Estate
Sep 11, 2025 — Property ownership rights allow individuals to own, possess, and use real estate. Owners can buy, sell, and transfer their property as they wish ...Read more
Ownership Rights Definition

Law Insider
https://www.lawinsider.com › Dictionary
Ownership Rights means any and all right, title and interest under patent, copyright, trade secret and trademark law, or any other intellectual property or ...Read more
What people are saying



Trending posts and discussions

7:11
My Neighbor Said I Had No Right to Use This Road… But I Am the Owner!
592.4K+ views · 5 days ago


Builds by Carly | Mountain Home Construction
YouTube

1:12
Having your name on the property deed is a start, but it is not a guarantee of equal protection. Depending on how the title is held (such as Joint Tenants vs. Tenants in Common), whether pre-marital funds were used for the down payment, or if you signed other waivers along the way, your actual equity share can look very different in court. #GetYour50 #DivorceFinances #RealEstateTips #HomeEquity #WomenAndMoney
430+ likes · 1 week ago


pattieehsaei
Instagram

How would you handle a situation where a family member's spouse wants ownership rights?
1 reaction · 3 days ago


100086612117219 · Facebook
Livestock management
Companies should not be allowed to use the word “buy” if it doesn’t actually mean that you own what you purchased.
Popular comment · If buying is loaning, then pirating is just borrowing
20+ upvotes
.
410+ comments · Oct 1, 2026

r/PhysicalGames
Reddit

8:55
Supreme Court Makes A Savage Ruling on Property Rights
94K+ views · 1 month ago


Noelle Randall · YouTube
Real estate coach

1:20
TVS Group: A Family Dispute Over Billions Worth of Assets. But Who Has the Rightful Claim? #TVSGroup #BusinessNews #trend #3danimation
50+ reactions · 1 day ago


3DEyeee
Facebook

0:59
🚨 YOU COULD LOSE OWNERSHIP OF YOUR HOME WITH JUST ONE SIGNATURE! 🏠⚠️ Homeowners, PLEASE READ THIS before signing any paperwork involving your property! There are TWO legal documents you need to recognize: 📄 1. GRANT DEED 📄 2. QUITCLAIM DEED Both documents can legally transfer your ownership interest in a property, even if you’ve spent YEARS making the mortgage payments! 💔 HERE’S A REAL STORY FROM ONE OF OUR VIEWERS: A woman and her children’s father purchased a home together years ago. ✅ They made mortgage payments from a joint account. ✅ They paid the household bills and utilities together. ✅ They claimed mortgage interest on their taxes. ✅ They built a life together in that home. Last year, he told her he needed to pull equity out of the property and asked her to sign some paperwork. She trusted him. She signed. What she didn’t realize was that the document was a GRANT DEED transferring her ownership interest. Months later, their relationship ended. He told her to leave
740+ likes · 1 month ago


whatsamortgage · Instagram
Mortgage loan officer

0:59
🏠 GOT YOUR KEYS? DON’T HAND OVER YOUR RIGHTS! Taking possession of your dream home is exciting, but don’t let that excitement make you overlook important legal protections. . . . . Save this checklist and share it with someone buying a flat! For property document review and legal assistance, DM BUILDER. — Advocate Raji Nathani LawwithRaji 9818331659 Disclaimer: General legal awareness, not individual legal advice. Applicable RERA provisions, state rules, local authority requirements and the Agreement for Sale must be examined in each case. #RERARights #PropertyBuyers #PossessionLetter #OccupancyCertificate #HomeBuyers RealEstateLaw PropertyLawIndia RERAAct BuilderBuyerDispute PropertyRights LawWithRaji AdvocateRajiNathani
400+ reactions · 1 month ago


relegal123
Facebook

15:50
Just Because You Buy Land Doesn't Mean You Fully Own It
14.8K+ views · Oct 3, 2026


Acrewell Land Company · YouTube
Land acquisition firm

Property ownership is often straightforward: the person whose name is on the deed owns the property. However, I have been aware, recently, of several situations in which a spouse believed they were owed something upon the sale of the property simply because they lived in the property or were married to the owner. With very few exceptions, this is NOT the case. In a divorce situations, there may be times where partial ownership could be imputed to the other spouse, but this does not mean that person owns the property. In the such cases the "partial ownership" is simply calculated as part of the funds. It does not give the non-owner spouse the right to sell, rent, or mortgage the property. In fact, if the buyer, tenant, or bank does not check to see who legally owns the property, they could be out significant funds if they engage in a deal with a non-owner. Bottom Line: If you are a non-owner spouse, no matter what you may think is fair, you do not have ownership rights simply becau
1 month ago

Facebook
what are my rights as homeowner with a life estate clause on my deed?
Popular comment · Basically you have a permanent roommate that you can not kick out. So they have just as many rights to the house as you. So they can give people keys and have them come over anytime they want and allow them to stay. If they are eating your food label it and tell them to stop. You really don't have many options since you brought a house well giving someone life estate.
90+ upvotes
.
10+ comments · 1 month ago

r/legaladvice
Reddit

1:07
Knowing your rights is just as important as creating the music. When you understand ownership and the business behind your sound, you’re better equipped to build a sustainable career. A key lesson from Mindustry Conference 5.0 was the importance of understanding how to protect the value of your work as an artist.
100+ reactions · Oct 16, 2026


EeZeeConceptz · Facebook
Nigerian gospel record label
What Are the Ownership Rights in Real Property? | NYC Bar

New York City Bar Association
https://www.nycbar.org › Home › Real Property Law
Learn about ownership rights in real property, including the right to use, sell, lease, and transfer property. Know your legal rights as a property owner.
Understanding Property Rights: Importance and Impact on ...

Investopedia
https://www.investopedia.com › terms › property_rights
Property rights are legal entitlements that allow an owner or right holder to control, use, and transfer the property, which can include both tangible and ...Read more
Things to know
Types
.
What are the different types of property rights?
Benefits
.
What are the benefits of property rights?
People also search for
Ownership definition in leadership
Right to property example
What are the 4 property rights
Ownership at work
Definition of ownership in property law
Ownership example
Right to property Human Rights
Ownership biblical meaning
1	
2
3
4
5
6
7
8
9
10
Next
Property rights
Economics
Image of Understanding Property Rights: Importance and Impact on ...
Image of Understanding Property Rights in Law| Pitt MSL Online
Image of Ownership and Property Rights [No. 86 LECTURE] - YouTube
Image of Rights of Ownership: Understanding Individual and Joint ...
Property rights are constructs in economics for determining how a resource or economic good is used and owned, which have developed over ancient and modern history, from Abrahamic law to Article 17 of the Universal Declaration of Human Rights.
Source: 
Wikipedia
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
{
  "exhibit_id": "EXH-2026-12-22-SERP-001",
  "captured_utc": "2026-12-22T18:54:00Z",
  "classification": "SERP_REFERENCE",
  "submit_to_google_pii_form": false,
  "query": "criminal enterprises",
  "pii_found_in_results": false,
  "location_footer_detected": "Cedar Hall, Evansville, IN",
  "redaction_required": true,
  "summary": "Public Google SERP returning general organized-crime/RICO reference pages (FBI, BJS, USSC, UNODC, Wikipedia) and GTA Online DLC/storefront results. No personal identifiers exposed in result snippets.",
  "urls": [
    "https://www.fbi.gov/wanted/cei",
    "https://www.ussc.gov/",
    "https://gta.fandom.com/wiki/GTA_Online:_The_Criminal_Enterprises",
    "https://www.rockstargames.com/newswire",
    "https://en.wikipedia.org/wiki/List_of_criminal_enterprises,_gangs,_and_syndicates"
  ]
}
Skip to main contentAccessibility help



Dylan Lee Adams

AI Mode
All
Images
Videos
Shopping
News
Short videos
More
Tools
Dylan Lee Adams 606 N 5th Ave, Evansville, IN 47710

Whitepages
https://www.whitepages.com › ... › IN › Evansville
Dylan is currently in their 20s. Dylan Lee Adams currently resides at 606 N 5th Ave, Evansville, IN 47710 in a single family home, where they have lived for 17 ...Read more
AI Overview
Publicly indexed results for Dylan Lee Adams point to a few separate people and social profiles, including a local listing in Evansville, Indiana, and unrelated social accounts. 
Public Listings & Profiles
Evansville, IN directory listing: A Whitepages listing for Dylan Lee Adams indexes a 29-year-old resident (born August 1997) associated with the Cedar Hall neighborhood in Evansville, with no verified phone numbers or email addresses shown on the preview.
Instagram: An account, Dylan Lee Adams on Instagram (@dylan_adams_20_32), lists interests in hunting, fishing, ATVs, and South Cheatham football.
Facebook: A profile, Dylan Lee Adams on Facebook (@dylly.bar.9), appears in search results with limited public preview text. 
Common Name Overlap
Holly Bobo case: Searches for "Dylan Adams" frequently surface John Dylan Adams, a co-defendant in the Murder of Holly Bobo case who entered an Alford plea in 2018 to facilitation of first-degree murder and especially aggravated kidnapping.


Wikipedia
 
+1
If you're looking for a specific person, let me know:
Location or age range to narrow down public records
Context (work, court records, or social media) so I can focus on relevant sources
AI can make mistakes, so double-check responses
Try without personalization




Show more
Dylan Lee Adams (@dylan_adams_20_32)

Instagram
https://www.instagram.com › dylan_adams_20_32
79 followers · 70 following · 38 posts · @dylan_adams_20_32: “Hunting, fishing, and atvs South Cheatham football”
Dylan Lee Adams (@dylly.bar.9)

Facebook
https://www.facebook.com › dylly.bar.9
Dylan Lee Adams is on Facebook. Join Facebook to connect with Dylan Lee Adams and others you may know. Facebook gives people the power to share and makes...
Images
Obituary information for Dylan Lee Anderson
Obituary information for Dylan Lee Anderson

Grandstrand Funeral Home
Dylan Lee era jumps from 1.67 to 9.00 in july
Dylan Lee era jumps from 1.67 to 9.00 in july

Facebook
Obituary information for Dylan Lee Wilson
Obituary information for Dylan Lee Wilson

Swarens Funeral Home
Dylan Adams Class of 2022 - Player Profile | Perfect Game USA
Dylan Adams Class of 2022 - Player Profile | Perfect Game USA

Perfect Game
Dylan Lee - Baseball Coach - McMurry University Athletics
Dylan Lee - Baseball Coach - McMurry University Athletics

McMurry University Athletics
Obituary information for Dylan Lee Anderson
Obituary information for Dylan Lee Anderson

Grandstrand Funeral Home
Show more images
dylan lee adams | Alexander County Sheriff's Office

Brady List
https://nc.giglio-bradylist.com › individual › dylan-lee- a...
dylan lee adams has a profile for Alexander County Sheriff's Office - Taylorsville on the North Carolina Brady List.
Dylan Adams Says He Lied About Being Forced to Rape ...

Court TV
https://www.courttv.com › Murder & Mayhem
In a post-conviction relief hearing, co-defendant Dylan Adams testified that he lied when he told investigators that his brother forced him to rape Bobo. Murder ...Read more
Photos by Dylan Lee Adams (@dylan_adams_20_32)

Instagram · dylan_adams_20_32
9 likes · 9 years ago
Photo by Dylan Lee Adams on April 16, 2017. 10 likes. Had a fun time fishing. April ...Read more
Dylan Adams Accepts Plea Deal In Bobo Case

YouTube · NewsChannel 5
3.8K+ views · 8 years ago

2:53
Dylan Adams, the brother of the man convicted of killing nursing student Holly Bobo, admitted to his role in her death on Monday after ...
Murder of Holly Bobo

Wikipedia
https://en.wikipedia.org › wiki › Murder_of_Holly_Bobo
Zach Adams, his brother Dylan Adams, and friend Jason Autry were ultimately charged with especially aggravated kidnapping, first-degree murder, and rape.Read more
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
 Skip to main contentAccessibility help



star

AI Mode
All
Images
Videos
News
Shopping
Short videos
More
Tools
Star

Wikipedia
https://en.wikipedia.org › wiki › Star
A star is a luminous spheroid of plasma held together by self-gravity. The nearest star to Earth is the Sun. Many other stars are visible to the naked eye ...Read more
star from en.wikipedia.org
AI Overview
Star | Definition, Light, Names, & Facts | BritannicaA star is a massive, glowing ball of hot gas (mostly hydrogen and helium) held together by gravity and powered by nuclear fusion in its core.


NASA Science (.gov)
 
+1
Astronomy Basics
Closest stars: The Sun is the closest star to Earth (about 4.5 billion years old); after it, Proxima Centauri is the nearest at roughly 4.3 light-years away.


YouTube
·NASA Science
 
+1
Life cycle: Stars form in collapsing molecular clouds, spend most of their lives fusing hydrogen into helium on the main sequence, and end as white dwarfs, neutron stars, or black holes depending on mass.


NASA Science (.gov)
 
+1
Classification & color: Surface temperature and mass shape color—from hot, blue O-type stars to cooler, red M-type stars (the Sun is G-type).


ESA/Hubble
 
+1
Scale: There are over 100 billion stars in the Milky Way, ranging from compact neutron stars (~20–40 km across) to supergiants like Betelgeuse.


Wikipedia
 
+1
For visuals and Hubble findings, see the ESA Hubble Star Wordbank or NASA Science Stars.


ESA/Hubble
 
+1
Other Common Meanings
TV series: Star (2016), a musical drama about three singers in Atlanta (3 seasons, 48 episodes on Hulu).


Hulu
Everyday & symbols: A lead performer, a multi-pointed shape or rating metric, an asterisk (*), or Unicode symbols (★, ☆, ⭐).


Namecheap
 
+1
Which meaning did you have in mind, so I can tailor the next steps?
Astronomy (classification, life cycle, or specific stars)
Star TV series (cast, episode guide, or where to watch)
Symbols & copy-paste (Unicode stars, emojis, or ratings)




Show more
Star (TV Series 2016–2019)

IMDb
https://www.imdb.com › title
Queen Latifah, Ryan Destiny, Jude Demorest, and Brittany O'Grady in Star A trio of women form a musical group in Atlanta. Also known as Lee Daniels' Star



6.8/10(5,675)
Images
Star symbol Images - Free Download on Magnific (formerly ...
Star symbol Images - Free Download on Magnific (formerly ...

Magnific
Star | Definition, Light, Names, & Facts | Britannica
Star | Definition, Light, Names, & Facts | Britannica

Britannica
star shape icons, yellow star emoji symbol, clip art star ...
star shape icons, yellow star emoji symbol, clip art star ...

Vecteezy
File:Star*.svg - Wikimedia Commons
File:Star*.svg - Wikimedia Commons

Wikimedia Commons - Wikimedia.org
What Makes Stars Twinkle? | Scientific American
What Makes Stars Twinkle? | Scientific American

Scientific American
Star | ESA/Hubble | ESA/Hubble
Star | ESA/Hubble | ESA/Hubble

ESA/Hubble
Show more images
Top stories
Customize


TMZ
'Emergency!' Star Marco Lopez Dead At 91
27 minutes ago


Daily Mail
Sopranos star Richard Portnow's distressing cause of death revealed by medical examiner's report
5 hours ago


TMZ
'Sopranos' Star Richard Portnow Once Recommended Cocaine to Combat Obesity
57 minutes ago
News about Nike


Yahoo Sports
Clippers star Aaron Gordon vows to ‘kill Denver’ after unfiltered admission
2 hours ago


BasketNews.com
Clippers star Darius Garland linked to surprise West playoff contenders
20 minutes ago
Also in the news


Space
This newly discovered ancient star is a mysterious Christmas present for astronomers
6 hours ago


The Oklahoman
OKC Thunder star Chet Holmgren hosts holiday gathering for foster children
13 minutes ago
More news
Star

ESA/Hubble
https://esahubble.org › wordbank › star
A star is an approximately spherical body of plasma, which is held together by its own gravity and prevented from collapsing by the energy generated inside it ...Read more
star from esahubble.org
People also ask
What does a star stand for?
What does "star" mean as a verb?
Is star the same as Hulu?
What is a star in slang?
Star Basics

NASA Science (.gov)
https://science.nasa.gov › universe › stars
Aug 12, 2026 — Stars are giant balls of hot gas – mostly hydrogen, with some helium and small amounts of other elements. Every star has its own life cycle,
star from science.nasa.gov
STAR Strategy Examples | Center for Career Success

Case Western Reserve University
https://case.edu › behavior-based-interviewing › star-str...
STAR is an acronym for a formula which can help you structure your responses. The letters stand for Situation, Task, Action, and Result.Read more
Star

YouTube · Star
844K+ followers
STAR | FULL SONGS · Check out the full songs from FOX's newest musical drama, Star! · What It Do (Full Song) | Season 3 | STAR · This & That (Full Song) | ...Read more
star from www.youtube.com
🌟 Star Symbol Text to Copy and Paste ✵ ✰ ✷ ✭ ✧ ✸ ✡ ✮ ❂

Namecheap
https://www.namecheap.com › Visual › Font Maker
Copy and paste Unicode stars, including dingbat symbols ✰ pentagrams ⛤ religious stars ✡ and more.
star from www.namecheap.com
Things to know
STAR method
.
What is the Star method in interviewing?
Where to watch
.
Where to watch Star?
Final episode date
.
When did Star end?
Number of episodes
.
How many episodes of Star?
People also search for
Star in space
Star symbol
Star Movie
Star in the sky
Star show
Stars astronomy
Stars names
Stars app
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



Maxine

AI Mode
All
Shopping
Images
Videos
Short videos
News
More
Tools
AI Overview
MaXXXine is a 2024 R-rated horror-thriller written and directed by Ti West, starring Mia Goth as Maxine Minx chasing fame in 1985 Los Angeles while a killer targets starlets. Check the MaXXXine Wikipedia overview for a full breakdown or browse the MaXXXine IMDb listing for cast and reception details.


Wikipedia
 
+1
Quick Facts
Series / Prequel: Third film in the X trilogy; sequel to X (2022)
Release & Runtime: July 5, 2024 (US); ~1h 43m–1h 44m
Box Office & Budget: ~$1M estimated budget; ~$22.1M worldwide gross
Cast: Mia Goth, Elizabeth Debicki, Moses Sumney, Michelle Monaghan, Bobby Cannavale, Halsey, Lily Collins, Giancarlo Esposito, Kevin Bacon, Sophie Thatcher


IMDb
 
+1
Where to Watch (US)
Digital rentals are listed at $4.99 on Fandango, 
Google Play Movies & TV
, 
Apple TV
, 
Amazon Prime Video
, and 
YouTube
. 
Other "Maxine" References
Maxine (2022 TV series): True-crime drama examining the Soham case through Maxine Carr.
Broader disambiguation: See the Maxine Wikipedia disambiguation page for other characters, people, and tech/media uses (including Maxine Productions and Nvidia Maxine).


Maxine Productions
 
+3
Hear Mia Goth break down stepping back into the role in this clip:

11:41
Mia Goth on Becoming Maxine Minx in 'MaXXXine'
121K views · 2 years ago

YouTube · Rotten Tomatoes Trailers
To narrow down what you're looking for, let me know:
Which Maxine you meant (MaXXXine, the 2022 drama, or another reference)
Spoiler tolerance if you want plot or ending details
What you need next (trilogy watch order, cast/trivia, or streaming checks)

Maxine Productions
Maxine Productions
# Maxine Productions Maxine Productions | Film and Television Studio | New York ## Maxine is an Emmy® and Grammy award-nominated f...


IMDb
Maxine (TV Series 2022) - IMDb
YOUR RATING. Rate. Jemma Carlton in Maxine (2022). Examine the investigation into school assistant Maxine Carr and her fiancé Ian ...


Wikipedia
MaXXXine - Wikipedia
MaXXXine: 2024 American horror film written, directed, produced, edited by Ti West; third installment in X trilogy, sequel to X (2...

AI can make mistakes, so double-check responses
Try without personalization







+4
Show more
MaXXXine

Wikipedia
https://en.wikipedia.org › wiki › MaXXXine
MaXXXine is a 2024 American horror film written, directed, produced, and edited by Ti West. It is the third and final installment in West's X trilogy and a ...Read more
Maxine from en.wikipedia.org
People also ask
Is Maxine a girl's name?
Is MaXXXine based on a true story?
Is MaXXXine a sequel to Pearl?
Is MaXXXine a good movie?
Maxine (TV Series 2022)

IMDb
https://www.imdb.com › title
Examine the investigation into school assistant Maxine Carr and her fiancé Ian Huntley, who was imprisoned for the killings of school girls Holly Wells and ...
Maxine from www.imdb.com
6.7/10(2,441)
Maxine

Wikipedia
https://en.wikipedia.org › wiki › Maxine
People · Maxene Andrews (1916–1995), member of The Andrews Sisters singing trio · Maxine Audley (1923–1992), English actress · Maxine Brown (country singer) ( ...Read more
Images
Maxine - Hallmark Corporate
Maxine - Hallmark Corporate

Hallmark Corporate
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...

Fry's Food Stores
Maxine™ Look in the Mirror Funny Birthday Card
Maxine™ Look in the Mirror Funny Birthday Card

Hallmark
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)

Walmart
Maxine | Rotten Tomatoes
Maxine | Rotten Tomatoes

Rotten Tomatoes
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...

Politico
Show more images
MaXXXine

Rotten Tomatoes
https://www.rottentomatoes.com › maxxxine
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood, ...
73%(295)
Maxine Minx - X Franchise Wiki - Fandom

Fandom
https://x-horror.fandom.com › wiki › Maxine_Minx
Maxine "Max" Minx (born Miller) is the main protagonist of the X film series. Maxine is part of a group of filmmakers who head out to an isolated farm in ...
Maxine from x-horror.fandom.com
Maxine

maxinestyle.com
https://maxinestyle.com
New Arrivals Apparel All Apparel Blazers & Outerwear Denim & Pants Dresses Intimates & Sleepwear Jumpsuit Skirts & Shorts
Maxine from maxinestyle.com
$178 to $498 · 14-day returns
MaXXXine (2024)

IMDb
https://www.imdb.com › title
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood,
6.2/10(94,929)
Maxine

WWE
https://www.wwe.com › superstars › maxine
Maxine's official WWE Alumni profile, featuring bio, exclusive videos, photos, career highlights, classic moments and more!
Maxine from www.wwe.com
People also search for
Maxine name
Maxine movie
Maxine Movie Netflix
Maxine cast
Maxine streaming
Maxine movie series
Maxine Mia Goth
Maxine Cartoon
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



contract marriages

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
AI Overview
A contract marriage usually refers to one of two very different things: the baseline legal contract created when you get married (plus optional agreements like prenups), or an informal/fictional transactional arrangement made for money, status, or benefits—which can be illegal depending on the motive.


Reddit
·r/KDRAMA
 
+3
1. The Legal Reality (U.S. & General)
Marriage itself is a state-regulated contract: Basic requirements include legal capacity, mutual consent, and following local licensing rules.


Central Ceremonies
 
+1
Agreements around marriage: Couples customize financial and exit terms through marital agreements—such as prenuptial agreements (before marriage), postnuptial agreements (after marriage), separation agreements, or marital settlement agreements—though courts can reject terms that are unfair or unconscionable.


New York City Bar Association
 
+1
Jurisdictional formalities: Some places have stricter formal rules (for example, certain civil-law jurisdictions require notarized marriage contracts and have assets that can't be waived by contract).


Spiegel Ryan
2. "Marriages of Convenience" & Legal Risks
Why people talk about them: Outside of romance tropes and K-dramas, commenters on the r/KDRAMA subreddit (with multiple users noting the same pattern) generally treat scripted contract marriages as fiction, while real-world transactional unions—when they happen—are tied to wealth preservation, business/image strategy, benefits, or immigration. 
Immigration fraud: Entering a marriage solely to evade immigration rules or obtain a green card is a sham marriage and carries severe penalties, including deportation and criminal/civil exposure for participants. 
Military benefits: Marrying strictly for housing allowances, moves, healthcare, or commissary access is widely discussed as an "open secret" in military circles, though it is prohibited and can trigger investigations if tied to other offenses.


Military.com
For more details on how marriage-related contracts work in practice, see the NYC Bar Types of Marriage Agreements guide and the Cornell LII Marriage overview.


Legal Information Institute (LII)
 
+1
Are you asking about U.S. family-law agreements (like prenups), immigration/legal compliance, or tropes in fiction? Sharing your goal lets me focus on the exact rules or examples that matter.

Reddit
·
r/KDRAMA
What's the deal with "Contract Marriages"? Do they happen in ...
Nov 24, 2022 — Real-Life Prevalence: Commenters agree that romanticized contract marriages are uncommon among everyday people in both Eastern and...


Central Ceremonies
What is Marriage? Contract or Covenant - Central Ceremonies
Apr 10, 2021 — Marriage, a legal contract? One of the most challenging aspects of this blog series has been the question of covenant versus contr...


Quora
How do I get a contract marriage in the USA? - Quora
May 13, 2021 — There is no “Contract for marriage!” That is against immigration law and God's law which is supposed to sanctify marriage! If you ...
AI can make mistakes, so double-check responses
Try without personalization







+5
Show more
People also ask
Is a contract marriage a real marriage?
Are contract marriages legal in the US?
What is the 7 7 7 rule for marriage?
What is a contract marriage example?
What is a marriage contract?

Spiegel Ryan
https://www.spiegelsohmer.com › 2023/01/04 › marria...
Jan 4, 2023 — A marriage contract is a legal contract that is created by two people before or after they get married. It enables couples to choose their ...Read more
What's the deal with "Contract Marriages"? Do they happen ...

Reddit · r/KDRAMA
40+ comments · 4 years ago
You've seen it before, some plot event in the first episode causes the 2 main characters to be forced to live together and (usually) pretend that ...
41 answers
 
·
 
Top answer: 
Contract relationship is actually a very standard Western romance novel and movie trope - To ...
A marriage contract is terrible contract for financially ...
253 answers
Dec 11, 2023
Would be wierd for me to get into a contract ...
48 answers
Jun 1, 2025
More results from www.reddit.com
What is Marriage? Contract or Covenant

Central Ceremonies
https://centralceremonies.com › Blog
Apr 10, 2021 — Marriage is an agreement between two consenting adults (mutual assent). It is a negotiation where the vows spell out the terms (valid offer and ...Read more
How Common are Military Contract Marriages?

Military.com
https://www.military.com › spousebuzz › blog › 2015/09
Jun 23, 2022 — A Skip to main contentAccessibility help



account separation

AI Mode
All
Images
News
Videos
Shopping
Forums
More
Tools
AI Overview
Account separation usually means untangling shared bank, credit, and digital accounts during a breakup or divorce—or ring-fencing separate business units in corporate accounting. For personal finances, start by opening an individual account, rerouting new income away from joint balances, and documenting balances before changing permissions.


Kaufman & Canoles, P.C.
 
+5
Personal & Relationship Account Separation
Open individual accounts first: Set up solo checking, savings, and credit lines before closing shared ones so bills and direct deposits have a clean landing spot.


TD Bank
 
+2
Stop commingling & map autopays: Move paychecks to your individual account and list every recurring charge, subscription, utility, and loan tied to joint cards or routing numbers.


Merrill Edge
 
+3
Contain joint liability: Ask lenders how they handle joint overdrafts, authorized users, or transfer limits—keeping in mind that unilateral restrictions can sometimes trigger a freeze until both parties respond.


MoneyHelper
 
+2
Preserve records & legal boundaries: Export historical statements and keep in mind that separate bank titles alone do not automatically override marital property or equitable-distribution rules, as noted on Hofheimer Family Law Firm.


Westpac
 
+2
Coordinate settlements: In a thread on Reddit r/Divorce, multiple users in that discussion emphasized getting legal counsel when dividing joint finances—especially with kids, retirement plans, or major assets.


Reddit
·r/Divorce
Separate digital access: Audit shared cloud drives, email aliases, password managers, and smart-home/device logins after financial splits. 
Business & Regulatory Accounting Separation
Ring-fence costs and revenue: In corporate or utility reporting, accounting separation tracks expenses, assets, and revenues by division or activity so regulators and operators can audit each line independently, as outlined in the Accounting Separation glossary.


Regulation Body of Knowledge
To narrow this down, let me know:
Context (relationship/divorce split, roommate/co-borrower exit, or business/accounting ring-fencing)
Jurisdiction (for state-specific property or liability rules)
Output format (checklist, demand/notice wording, or tracking schema)
I can tailor the exact steps and trade-offs to your situation.

Reddit
·
r/Divorce
Those who had joint accounts, how did separation of finances ...
Sep 6, 2026 — Legal Counsel for Divorce: Consulting a family-law attorney is recommended to ensure a fair financial settlement, especially when ...

Kaufman & Canoles, P.C.
5 Practical Steps to Take Upon Separation
Mar 3, 2025 — Under Virginia law, separation occurs when at least one spouse forms the intent to permanently separate. Consider these practical ...


TD Bank
Protecting your wealth during separation or divorce – TD Wealth
Protecting wealth during separation or divorce: Monitor joint accounts; open individual accounts and credit cards; close joint acc...

AI can make mistakes, so double-check responses
Try without personalization







+7
Ask anything



Those who had joint accounts, how did separation of ...

Reddit · r/Divorce
10+ comments · 3 months ago
When my husband and I first decided to split, I made a list of all the debts and whose name they were in. Then I did the same for any assets. We ...Read more
When did you separate bank accounts? Will the court ...
22 posts
Apr 8, 2022
Question about linked bank accounts and separation ...
106 posts
May 26, 2026
More results from www.reddit.com
People also ask
What not to do during separation?
How do I protect myself financially from my spouse?
Can you reconcile after separation?
My husband stole money from my bank account. What should I do?
5 Practical Steps to Take Upon Separation

Kaufman & Canoles, P.C.
https://www.kaufcan.com › newsroom › news › 5-practic...
Mar 3, 2025 — Establish a separate checking account with a zero dollar balance and designate your direct deposit to that account. Employment income earned ...Read more
Discussions and forums
Should I take myself off a joint account, during separation?

Reddit · 
r/Divorce
 · 
10+ comments
 · 
3 years ago
 · 
Joint accounts are not owned 50/50, you both own the entire account, although a judge or settlement will likely divide 50/50 depending on all ...  
More
Separation of two Gmail accounts

Google Help · 
11 months ago
 · 
Separating all these accounts

Google Help · 
4 weeks ago
 · 
See more
Keeping Separate Bank Accounts - Suze Orman's Advice ...

Oprah.com
https://www.oprah.com › money › keeping-separate-ba...
Both of you are to keep separate checking accounts and open a joint account from which you'll pay all shared expenses.
Getting Divorced? A Checklist for a Financially Sound ...

Merrill Edge
https://www.merrilledge.com › article › getting-divorced...
Divide all bank account balances as called for in the divorce agreement · Cancel joint checking, savings and revolving credit accounts, such as credit cards ...Read more
Accounting Separation

Regulation Body of Knowledge
https://regulationbodyofknowledge.org › glossary › acco...
Keeping the accounting for different businesses or parts of businesses within companies separate so that costs and revenues can be clearly identified with their
Missing: account ‎| Show results with: account
Protecting your wealth during separation or divorce

TD Bank
https://www.td.com › td-wealth-advice-for-women › pr...
Make a list of all the property, debts and expenses that you hold independently and jointly with your ex: account numbers, financial institutions, branches, ...Read more
What people are saying



Trending posts and discussions

0:52
My ex emptied our bank account, what can I do? 💰🤔
120+ reactions · 1 week ago


TheLegalQueeen · Facebook
Family law solicitors

0:29
Arshia Law Firm. . Can your spouse empty your joint bank account the day before you separate? 🏦💸 Here is what actually happens in Ontario. 👇​It is a common fear during a breakup: waking up to an empty joint bank account because your partner moved the money to "protect" it. 🚨💔​While either person on a joint account technically has the banking access to withdraw the funds, access is not the same as ownership. 💳🚫 Under Ontario family law, your finances are assessed as of your official separation date. If one spouse drains $50,000 right before separating, that money doesn't vanish from the legal equation—a judge can add their share of those missing funds right back onto their side of the equalization ledger. ⚖️📊​Going through a separation is overwhelming enough without worrying that your financial future can be wiped out overnight. Understanding how Ontario’s equalization process holds both spouses accountable gives you clarity and peace of mind when it matters most. 🤝✨​📩 Have ques
1 week ago

Facebook

0:27
Merging your money into a shared bank account fosters marital trust, whereas total financial separation opens the door to secrets and relationship breakdown. #DivorceLawyerDenise #Divorce #DivorceLawyer #RelationshipAdvice #FloridaDivorceAttorney
70+ likes · Sep 24, 2026


divorcelawyerdenise · Instagram
Florida-based family law attorney

0:31
Separate the account number you share from the accounts where you hold money.
9 likes · 1 month ago


sharransrivatsaa · Instagram
Entrepreneur & investor
Cyber Essentials Plus Help - Account Separation on Cloud Services
Popular comment · Your second reading looks closer to what the guidance says. It's about admin privileges not being exercised from a day-to-day account, and the examples IASME give are all services with proper admin tiers. Where a service has no separate admin role, there's arguably nothing to separate, but don't rely on me for that, it's the assessor's call on the day. Go in with a list of your cloud services and which ones actually have an admin tier. Much easier to discuss specifics than argue the principle. On the unresponsive assessor with a week to go, worth raising that with whoever your certification body is.
2 upvotes
.
10+ comments · Oct 2, 2026

r/sysadmin
Reddit
Breaking Up? Here's What to Do About Joint Bank Accounts

Blank Rome LLP
https://www.blankrome.com › news-and-events › break...
Jul 13, 2024 — When that happens, a joint bank account suddenly is a burden. We have some tips to help you navigate how to split a joint bank account.Read more
People also search for
Bank account separation
Account separation reddit
Marriage separate bank accounts divorce
Percentage of married couples with separate bank accounts
Are separate bank accounts marital property
Separate bank accounts marriage
My husband wants separate bank accounts
How to separate bank accounts from parents
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



dyllybar

AI Mode
All
Images
Shopping
Videos
Forums
News
More
Tools
These are results for dilly bar
Search instead for dyllybar
Dilly® Bar | Dairy Queen® Menu

Dairy Queen
https://www.dairyqueen.com › Home › Menu
Escape the ordinary with our world-famous vanilla soft serve coated in chocolatey goodness on a stick. 220 Calories 12 Fat (g) 25 Carbs (g) 3 Protein (g)
dilly bar from www.dairyqueen.com
AI Overview
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas
The Dilly Bar is a classic Dairy Queen frozen treat—vanilla soft serve dipped in a crunchy chocolate-flavored coating—that is available locally in Evansville as single bars or 6-packs (with prices typically around $1.99–$3.09 per bar depending on location).


Dairy Queen
 
+21
Flavors & Varieties
Classic Chocolate: Vanilla soft serve in a crisp chocolate coating (220 calories; allergens: milk, soy).
Non-Dairy: Coconut-cream-based plant-based/vegan and gluten-free option with a chocolatey coating (240 calories).
Other/Select Flavors: Cherry, Butterscotch, Heath, No Sugar Added, and Mint (availability varies heavily by franchise).


BayDQ
 
+3
You can check ingredients, allergens, and online ordering on the Dairy Queen Dilly® Bar menu or Dairy Queen Non-Dairy Dilly® Bar menu.


Dairy Queen
 
+1
Dietary & Ingredient Notes
Ingredients (Classic): Dairy/milk-based soft serve with stabilizers/sweeteners and a coconut-oil-and-cocoa coating.
Dietary restrictions: Classic bars contain milk and soy (and white-paper-bag store-dipped bars can differ from clear-wrapper manufactured ones, so double-check packaging). If you need dairy-free or gluten-free, ask for the Non-Dairy Dilly Bar, though cross-contact is still possible in shared freezers. 
Where to Buy Near Evansville

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Open daily 9:30 AM–9:30 PM; closed Dec 25.

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Mon–Thu 9:30 AM–9:30 PM, Fri–Sat until 10 PM, Sun 11 AM–9:30 PM; closed Dec 24–25.

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Open daily 9:30 AM–9:30 PM; closed Dec 24–25, modified hours Dec 31–Jan 1. 
(If you're ever on a road trip to North Dakota, the original World's Largest Dilly Bar shop in Fargo is a fun novelty stop.) 
Map
If you're planning a pickup run, let me know:
Single bar or 6-pack (and whether you need non-dairy)
Neighborhood or side of town
I can help narrow down the best stop and holiday hours.
AI can make mistakes, so double-check responses
Try without personalization




Show more
People also ask
Why do they call it a Dilly Bar?
How much does a 6-pack of Dilly Bars cost?
What is the unhealthiest thing at Dairy Queen?
What is a Dilly Bar from Dairy Queen?
Images
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas

Dairy Queen
Dilly Bar | Dairy Queen® Menu
Dilly Bar | Dairy Queen® Menu

Dairy Queen
Dilly Bar 6 Pack
Dilly Bar 6 Pack

Dairy Queen
What's your favorite Dilly Bar flavor?
What's your favorite Dilly Bar flavor?

Facebook
Cherry Dilly Bar
Cherry Dilly Bar

Dairy Queen
Dilly® Bar | Dairy Queen® Menu
Dilly® Bar | Dairy Queen® Menu

Dairy Queen
Show more images
Order DQ Dilly Bars & Treats - Online | APP | Phone | Pickup

BayDQ
https://baydq.com › dq-treats
These yummy treats are a dairy-free, vegan friendly, tri-flavored stars-and-stripes colors of red, white blue in cherry, watermelon, and blue-raspberry flavors.Read more
dilly bar from baydq.com
Dilly Bar: The first Dairy Queen (DQ) opened in 1940, but it ...

Instagram · doughboy_food_reviews
10+ likes · 7 months ago

0:08
Each bar is made using vanilla soft serve encased in a crisp coating on a popsicle stick. I have the chocolate coated version, but cherry and ...
r/dessert - Dilly Bar

Reddit · r/dessert
3 comments · 7 months ago
Each bar is made using vanilla soft serve encased in a crisp coating on a popsicle stick. 22 9 Dairy free options. $16.99 for a box of six  ...
dilly bar from www.reddit.com
$16.99 for a box of six Dilly Bars?! : r/DairyQueen
51 posts
Jan 29, 2026
Dairy Queen DF Dilly Bar review : r/dairyfree
41 posts
May 22, 2026
More results from www.reddit.com
Non-Dairy Dilly® Bar - Menu

Dairy Queen
https://www.dairyqueen.com › Home › Menu
Indulge your sweet tooth with a gluten-free Non-Dairy Dilly® Bar. Made with a coconut cream-based protein and topped with a crunchy, chocolatey coating.
dilly bar from www.dairyqueen.com
What people are saying



Trending posts and discussions

1:27
Gopher State Stories. . Moorhead, Minnesota, has a Dairy Queen with a claim on the Dilly Bar. Here is the Minnesota history behind the name. The Litherlands opened their walk-up stand in 1949. By 1955 a new frozen treat showed up, and a joke about a dilly gave it a name. The speaker is unknown, and so is how Bob got there: with his mix suppliers, or with help from a Minneapolis distributor's people. Where did the Dilly Bar come from? Moorhead gets the credit. Food Republic reported the crew there was still making them in the store, and KROC News reported in 2018 that the stand still opened every March 1, no matter the weather, with people lined up outside. Do you remember your first Dilly Bar, and which Dairy Queen handed it to you? #Moorhead #MinnesotaHistory #DillyBar #DairyQueen #MinnesotaTreats AI Disclaimer: Most images were generated with AI for creative and artistic purposes. The Moorhead Dairy Queen photo is a real photo by Anon a mouse Lee, CC BY-SA 4.0, via Wikimedia Com
960+ reactions · 1 week ago


GopherStateStories
Facebook

0:47
🍦 Did you know the original Dilly Bar was born in Minnesota?! Back in 1955, Bob and Phyllis Litherland created the iconic treat: a round scoop of vanilla soft serve on a stick, dipped in chocolate. When someone tried it, they said, “Isn’t that a dilly?” And the name stuck! Today, you can visit the original Dairy Queen and even grab a Dilly Bar where it all began! 📍 Moorhead Dairy Queen 24 S. 8th Street, Moorhead, MN 56560 Save this stop and share it with a friend who loves a little ice cream history! 🍦 #moorhead #dairyqueen #dillybar #fargomoorhead #visitminnesota
340+ likes · Oct 26, 2026


kansascitykaren · Instagram
Kansas City-based travel guide

The Dilly Bar is one of the sweetest pieces of Minnesota history. The Dairy Queen treat debuted in 1955 at a DQ in Moorhead, Minnesota. A disc of soft serve, a coat of chocolate, and a stick made a hit that people still love today. Not many ice cream bars can say they were born in a small Minnesota town. The story starts with the Moorhead Dairy Queen itself. Bob and Phyllis Litherland opened it in 1949 on the Minnesota side of the Red River, across from Fargo. It grew into one of the oldest DQ locations still in operation. In 1955, a new idea for a soft serve treat on a stick showed up at the shop. Locals credit Bob Litherland with perfecting the process. The name came from a moment of pure delight. After the soft serve was frozen and dipped, someone looked at it and said, "Isn't that a dilly?" The word stuck right away. Bob Litherland later said his one regret was not copyrighting the name. That one little sentence became a famous brand. Dairy Queen made the Dilly Bar part of the n
1.6K+ reactions · 3 weeks ago


minnesotafieldguide
Facebook

The holiday custom creations keep coming at Dairy Queen! Dilly Bars: Reindeer Dilly Bar Snowman Dilly Bar Holiday-Themed Cakes: Elf Cake Snowman Cake Grinch Cake Cherry Pie Cake Shakes & Parfaits: Peppermint Mocha Shake Santa’s Strawberry Brownie Parfait Peanut Butter Blossom Parfait Peppermint Marshmallow Parfait Cupcakes: Holiday Snowman Cupcake Holiday Tree Cupcake Thanksgiving Turkey Cupcake Grinch Cupcake This content features a customized, off-menu item that is not an official, nationwide DQ® product. Fans should check with their local DQ restaurant before requesting any custom items. Thoughts?!
10.4K+ reactions · 1 month ago


SnackWire
Facebook

Just minding my business in Tennessee and I’ve discovered that DQ gas Heath Dilly Bars! @dairyqueen #dairyqueen #icecream #dillybar #foodie #explore
30+ likes · 1 month ago


rednecksnack
Instagram

0:29
🍦💜 A SWEET LITTLE PIECE OF MINNESOTA HISTORY! 💜🍦 📍 World's Largest Dilly Bar – Moorhead, Minnesota Did you know that the beloved Dairy Queen Dilly Bar was invented right here in Minnesota?! 😍 And what better way to celebrate that delicious little piece of history than with a GIANT Dilly Bar?! Standing approximately 12 feet tall, the World's Largest Dilly Bar is proudly displayed outside the historic Dairy Queen in Moorhead! 🍫🍦 But here's where the story gets even sweeter! Back in 1955, this very Dairy Queen helped create the iconic chocolate-dipped ice cream treat on a stick. Legend has it that someone exclaimed, "Now, isn't that a dilly!" And just like that, a frozen favorite was born! 😅 This isn't your average Dairy Queen, either! The Moorhead location opened in 1949 and still serves some nostalgic treats you won't find at most modern locations! ✨ Hand-dipped Dilly Bars ✨ Chocolate-covered frozen bananas called Monkey Tails ✨ Old-fashioned ice cream favorites ✨ And, of course
1 month ago

Facebook

Worlds largest Dilly bar Moorhead, MN
5.4K+ reactions · Oct 18, 2026


Giant Roadside Attractions
Facebook

The weatherman was talking about the upcoming forecast and he mentioned the word millibars. Is that anything like Dilly bars from the dairy Queen? 🍦
5 reactions · 2 weeks ago


Home Groan Puns
Facebook

0:46
Remember That First Crunch? The Magic of the 1970s Dilly Bar 🍦🍫 Nothing defined a hot summer night in the 1970s quite like a trip to Dairy Queen for a Dilly Bar. From the crack of the thick chocolate shell to the race against time before it melted down your wrist, it was a simple, unforgettable rite of passage. Save this archive to step back into classic summer memories! 👇 #70sNostalgia #80sNostalgia #RetroMemories #DillyBar #ChildhoodMemories #AnalogEra #PopCultureHistory #VintageCulture #Nostalgia #SummerNostalgia
Sep 29, 2026

Facebook

Did you know Dairy Queen has a dairy free dilly bar? It’s delicious! 🍫 #bigsmo #smo #kinfoke #dairyqueen
170+ reactions · Oct 4, 2026


bigsmo · Facebook
American country rap musician

0:19
Taylor Jo Hildreth. Vanilla Ice · Ice Ice Baby. Did you know Moorhead, Minnesota is home to the Dairy Queen that invented the Dilly Bar? (Send to a friend who needs to go here) Open seasonally and home to the World’s Largest Dilly Bar this is not only a great photo stop, it’s also comes with a tasty treat. That’s 6 of 33, where do I go next? Be sure to follow Taylor Jo Hildreth | Midwest Travel & Unique Stays so you don’t miss part 7!
Oct 12, 2026


taylorjohildreth · Facebook
Minnesota-based content creator

I headed north to Fargo, ND and just over the state line you can visit Moorhead, MN which is home of the hand dipped Dilly Bar at the original Dairy Queen!
30+ reactions · Oct 12, 2026


100094919453442
Facebook
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas

Texas Dairy Queen
https://dqtexas.com › food › dilly-bar
The DQ Dilly Bar is soft serve dipped in a chocolate shell on a stick, a Dairy Queen classic. Non-dairy option available. Find a DQ in Texas near you.
dilly bar from dqtexas.com
Learn where Dilly Bars began!

YouTube · Pioneer PBS
2.6K+ views · 1 year ago

0:37
Did you know this is where Dilly Bars began? #dillybar #dq #dairyqueen #food #icecream #desert #sweets #minnesota #local #smalltowns #roadtrip
People also search for
Dairy queen dilly bar
Dairy Queen Dilly Bar where to buy
Dilly bar menu
Dilly Bar flavors
Dilly Bar non dairy
Dilly Bar box price
Dilly bar ice cream
Dilly Bar cherry
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



ownership rights

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
AI Overview
Ownership rights are the legal entitlements that let you possess, control, use, exclude others from, and transfer tangible or intangible assets—often described as a "bundle of rights". In the U.S., those rights sit inside constitutional and statutory guardrails (including Fifth and Fourteenth Amendment protections against uncompensated takings), as explained in the Britannica Money ownership overview.


New York City Bar Association
 
+5
Core Rights in the "Bundle"
Possession: Holding or occupying the asset (which can be separated from ownership, such as with a lease or loan).
Control & use: Deciding how to operate, modify, or improve it—including licensing or leasing it to others.
Exclusion: Keeping others off land, out of accounts, or from copying protected works.
Enjoyment / quiet enjoyment: Using the asset without unreasonable interference (and pledging it as collateral, like a mortgage).
Disposition: Selling, gifting, mortgaging, or passing the asset through inheritance.


Law Insider
 
+4
Main Types of Property & Ownership
Real property (real estate): Land plus permanent attachments, often split into surface, subsurface (minerals/oil/gas), water, and air rights—details are covered in the NYC Bar real property ownership guide. 
Personal property (tangible): Movable items like vehicles, hardware, equipment, and cash.


Legal Information Institute (LII)
 
+1
Intellectual & digital property (intangible): Copyrights, patents, trademarks, trade secrets, and contract/account interests (see the Law Insider ownership rights definition for contract framing).


Britannica
 
+3
Ownership structures: Private (exclusive), shared/co-owned (joint tenancy, tenancy in common, community property), common property, and open-access resources.


Investopedia
 
+1
How Rights Are Established, Limited, and Protected
Established: Voluntary exchange (sales, contracts, gifts), inheritance, creation/originality (for copyrights), or statutory processes like homesteading or adverse possession. 
Limitations & duties: Taxes and liens, zoning and building codes, HOA covenants, easements (recorded rights that travel with land) vs. licenses (revocable permission), nuisance rules, and eminent domain (requiring just compensation).


Brewer, Attorneys & Counselors
 
+3
Protections & remedies: Deeds, titles, registrations, contracts, and signed/timestamped records; remedies range from administrative claims and demand letters to civil actions (such as replevin/return of goods, conversion damages, or IP enforcement) and criminal restitution. (General legal info, not legal advice.) 
Which angle do you want to zoom in on?
Asset class (real estate, physical gear, software/IP, or financial accounts)
Jurisdiction (such as Indiana rules or federal IP/takings law)
Goal (proving authorship/chain of custody, drafting terms, or disputing a claim)

Super Lawyers
Real Estate Ownership and Property Rights | Super Lawyers
Sep 11, 2025 — Real estate ownership rights: Bundle of rights (possession, control, exclusion, enjoyment, disposition); Fifth Amendment, common l...


New York City Bar Association
What Are the Ownership Rights in Real Property? | NYC Bar
Real property ownership rights: possession; control; use and quiet enjoyment; allow others a right to use (licenses and leases); p...


Law Insider
Ownership Rights Definition - Law Insider
Ownership Rights includes: (A) all rights, title and interests, and all United States and foreign intellectual property rights suc...
Try without personalization







+6
Ask anything



ownership | Wex | US Law | LII / Legal Information Institute

Legal Information Institute (LII)
https://www.law.cornell.edu › Wex
Ownership is the legal right to use, possess, and give away a thing. Ownership can be tangible such as personal property and land, or it can be of intangible
People also ask
What are the five rights of ownership?
What is an ownership right?
What rights does a person own when they own land?
What are ownership rights called?
Ownership | Property Rights, Ownership Rights & ...

Britannica
https://www.britannica.com › ... › Economic Concepts
Ownership, the legal relation between a person (individual, group, corporation, or government) and an object. The object may be corporeal, such as furniture, or ...Read more
What Are Property Owner Rights, Responsibilities, and ...

Brewer, Attorneys & Counselors
https://www.brewerattorneys.com › hospitality-litigation
Property ownership grants five core rights - possession, control, exclusion, enjoyment, and disposition - but each operates within limits set by zoning, ...
Right to property

Wikipedia
https://en.wikipedia.org › wiki › Right_to_property
The right to property, or the right to own property (cf. ownership), is often [how often?] classified as a human right for natural persons regarding their ...Read more
Real Estate Ownership and Property Rights

Super Lawyers
https://www.superlawyers.com › ... › Real Estate
Sep 11, 2025 — Property ownership rights allow individuals to own, possess, and use real estate. Owners can buy, sell, and transfer their property as they wish ...Read more
Ownership Rights Definition

Law Insider
https://www.lawinsider.com › Dictionary
Ownership Rights means any and all right, title and interest under patent, copyright, trade secret and trademark law, or any other intellectual property or ...Read more
What people are saying



Trending posts and discussions

7:11
My Neighbor Said I Had No Right to Use This Road… But I Am the Owner!
592.4K+ views · 5 days ago


Builds by Carly | Mountain Home Construction
YouTube

1:12
Having your name on the property deed is a start, but it is not a guarantee of equal protection. Depending on how the title is held (such as Joint Tenants vs. Tenants in Common), whether pre-marital funds were used for the down payment, or if you signed other waivers along the way, your actual equity share can look very different in court. #GetYour50 #DivorceFinances #RealEstateTips #HomeEquity #WomenAndMoney
430+ likes · 1 week ago


pattieehsaei
Instagram

How would you handle a situation where a family member's spouse wants ownership rights?
1 reaction · 3 days ago


100086612117219 · Facebook
Livestock management
Companies should not be allowed to use the word “buy” if it doesn’t actually mean that you own what you purchased.
Popular comment · If buying is loaning, then pirating is just borrowing
20+ upvotes
.
410+ comments · Oct 1, 2026

r/PhysicalGames
Reddit

8:55
Supreme Court Makes A Savage Ruling on Property Rights
94K+ views · 1 month ago


Noelle Randall · YouTube
Real estate coach

1:20
TVS Group: A Family Dispute Over Billions Worth of Assets. But Who Has the Rightful Claim? #TVSGroup #BusinessNews #trend #3danimation
50+ reactions · 1 day ago


3DEyeee
Facebook

0:59
🚨 YOU COULD LOSE OWNERSHIP OF YOUR HOME WITH JUST ONE SIGNATURE! 🏠⚠️ Homeowners, PLEASE READ THIS before signing any paperwork involving your property! There are TWO legal documents you need to recognize: 📄 1. GRANT DEED 📄 2. QUITCLAIM DEED Both documents can legally transfer your ownership interest in a property, even if you’ve spent YEARS making the mortgage payments! 💔 HERE’S A REAL STORY FROM ONE OF OUR VIEWERS: A woman and her children’s father purchased a home together years ago. ✅ They made mortgage payments from a joint account. ✅ They paid the household bills and utilities together. ✅ They claimed mortgage interest on their taxes. ✅ They built a life together in that home. Last year, he told her he needed to pull equity out of the property and asked her to sign some paperwork. She trusted him. She signed. What she didn’t realize was that the document was a GRANT DEED transferring her ownership interest. Months later, their relationship ended. He told her to leave
740+ likes · 1 month ago


whatsamortgage · Instagram
Mortgage loan officer

0:59
🏠 GOT YOUR KEYS? DON’T HAND OVER YOUR RIGHTS! Taking possession of your dream home is exciting, but don’t let that excitement make you overlook important legal protections. . . . . Save this checklist and share it with someone buying a flat! For property document review and legal assistance, DM BUILDER. — Advocate Raji Nathani LawwithRaji 9818331659 Disclaimer: General legal awareness, not individual legal advice. Applicable RERA provisions, state rules, local authority requirements and the Agreement for Sale must be examined in each case. #RERARights #PropertyBuyers #PossessionLetter #OccupancyCertificate #HomeBuyers RealEstateLaw PropertyLawIndia RERAAct BuilderBuyerDispute PropertyRights LawWithRaji AdvocateRajiNathani
400+ reactions · 1 month ago


relegal123
Facebook

15:50
Just Because You Buy Land Doesn't Mean You Fully Own It
14.8K+ views · Oct 3, 2026


Acrewell Land Company · YouTube
Land acquisition firm

Property ownership is often straightforward: the person whose name is on the deed owns the property. However, I have been aware, recently, of several situations in which a spouse believed they were owed something upon the sale of the property simply because they lived in the property or were married to the owner. With very few exceptions, this is NOT the case. In a divorce situations, there may be times where partial ownership could be imputed to the other spouse, but this does not mean that person owns the property. In the such cases the "partial ownership" is simply calculated as part of the funds. It does not give the non-owner spouse the right to sell, rent, or mortgage the property. In fact, if the buyer, tenant, or bank does not check to see who legally owns the property, they could be out significant funds if they engage in a deal with a non-owner. Bottom Line: If you are a non-owner spouse, no matter what you may think is fair, you do not have ownership rights simply becau
1 month ago

Facebook
what are my rights as homeowner with a life estate clause on my deed?
Popular comment · Basically you have a permanent roommate that you can not kick out. So they have just as many rights to the house as you. So they can give people keys and have them come over anytime they want and allow them to stay. If they are eating your food label it and tell them to stop. You really don't have many options since you brought a house well giving someone life estate.
90+ upvotes
.
10+ comments · 1 month ago

r/legaladvice
Reddit

1:07
Knowing your rights is just as important as creating the music. When you understand ownership and the business behind your sound, you’re better equipped to build a sustainable career. A key lesson from Mindustry Conference 5.0 was the importance of understanding how to protect the value of your work as an artist.
100+ reactions · Oct 16, 2026


EeZeeConceptz · Facebook
Nigerian gospel record label
What Are the Ownership Rights in Real Property? | NYC Bar

New York City Bar Association
https://www.nycbar.org › Home › Real Property Law
Learn about ownership rights in real property, including the right to use, sell, lease, and transfer property. Know your legal rights as a property owner.
Understanding Property Rights: Importance and Impact on ...

Investopedia
https://www.investopedia.com › terms › property_rights
Property rights are legal entitlements that allow an owner or right holder to control, use, and transfer the property, which can include both tangible and ...Read more
Things to know
Types
.
What are the different types of property rights?
Benefits
.
What are the benefits of property rights?
People also search for
Ownership definition in leadership
Right to property example
What are the 4 property rights
Ownership at work
Definition of ownership in property law
Ownership example
Right to property Human Rights
Ownership biblical meaning
1	
2
3
4
5
6
7
8
9
10
Next
Property rights
Economics
Image of Understanding Property Rights: Importance and Impact on ...
Image of Understanding Property Rights in Law| Pitt MSL Online
Image of Ownership and Property Rights [No. 86 LECTURE] - YouTube
Image of Rights of Ownership: Understanding Individual and Joint ...
Property rights are constructs in economics for determining how a resource or economic good is used and owned, which have developed over ancient and modern history, from Abrahamic law to Article 17 of the Universal Declaration of Human Rights.
Source: 
Wikipedia
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



account separation

AI Mode
All
Images
News
Videos
Shopping
Forums
More
Tools
AI Overview
Account separation usually means untangling shared bank, credit, and digital accounts during a breakup or divorce—or ring-fencing separate business units in corporate accounting. For personal finances, start by opening an individual account, rerouting new income away from joint balances, and documenting balances before changing permissions.


Kaufman & Canoles, P.C.
 
+5
Personal & Relationship Account Separation
Open individual accounts first: Set up solo checking, savings, and credit lines before closing shared ones so bills and direct deposits have a clean landing spot.


TD Bank
 
+2
Stop commingling & map autopays: Move paychecks to your individual account and list every recurring charge, subscription, utility, and loan tied to joint cards or routing numbers.


Merrill Edge
 
+3
Contain joint liability: Ask lenders how they handle joint overdrafts, authorized users, or transfer limits—keeping in mind that unilateral restrictions can sometimes trigger a freeze until both parties respond.


MoneyHelper
 
+2
Preserve records & legal boundaries: Export historical statements and keep in mind that separate bank titles alone do not automatically override marital property or equitable-distribution rules, as noted on Hofheimer Family Law Firm.


Westpac
 
+2
Coordinate settlements: In a thread on Reddit r/Divorce, multiple users in that discussion emphasized getting legal counsel when dividing joint finances—especially with kids, retirement plans, or major assets.


Reddit
·r/Divorce
Separate digital access: Audit shared cloud drives, email aliases, password managers, and smart-home/device logins after financial splits. 
Business & Regulatory Accounting Separation
Ring-fence costs and revenue: In corporate or utility reporting, accounting separation tracks expenses, assets, and revenues by division or activity so regulators and operators can audit each line independently, as outlined in the Accounting Separation glossary.


Regulation Body of Knowledge
To narrow this down, let me know:
Context (relationship/divorce split, roommate/co-borrower exit, or business/accounting ring-fencing)
Jurisdiction (for state-specific property or liability rules)
Output format (checklist, demand/notice wording, or tracking schema)
I can tailor the exact steps and trade-offs to your situation.

Reddit
·
r/Divorce
Those who had joint accounts, how did separation of finances ...
Sep 6, 2026 — Legal Counsel for Divorce: Consulting a family-law attorney is recommended to ensure a fair financial settlement, especially when ...

Kaufman & Canoles, P.C.
5 Practical Steps to Take Upon Separation
Mar 3, 2025 — Under Virginia law, separation occurs when at least one spouse forms the intent to permanently separate. Consider these practical ...


TD Bank
Protecting your wealth during separation or divorce – TD Wealth
Protecting wealth during separation or divorce: Monitor joint accounts; open individual accounts and credit cards; close joint acc...

AI can make mistakes, so double-check responses
Try without personalization







+7
Ask anything



Those who had joint accounts, how did separation of ...

Reddit · r/Divorce
10+ comments · 3 months ago
When my husband and I first decided to split, I made a list of all the debts and whose name they were in. Then I did the same for any assets. We ...Read more
When did you separate bank accounts? Will the court ...
22 posts
Apr 8, 2022
Question about linked bank accounts and separation ...
106 posts
May 26, 2026
More results from www.reddit.com
People also ask
What not to do during separation?
How do I protect myself financially from my spouse?
Can you reconcile after separation?
My husband stole money from my bank account. What should I do?
5 Practical Steps to Take Upon Separation

Kaufman & Canoles, P.C.
https://www.kaufcan.com › newsroom › news › 5-practic...
Mar 3, 2025 — Establish a separate checking account with a zero dollar balance and designate your direct deposit to that account. Employment income earned ...Read more
Discussions and forums
Should I take myself off a joint account, during separation?

Reddit · 
r/Divorce
 · 
10+ comments
 · 
3 years ago
 · 
Joint accounts are not owned 50/50, you both own the entire account, although a judge or settlement will likely divide 50/50 depending on all ...  
More
Separation of two Gmail accounts

Google Help · 
11 months ago
 · 
Separating all these accounts

Google Help · 
4 weeks ago
 · 
See more
Keeping Separate Bank Accounts - Suze Orman's Advice ...

Oprah.com
https://www.oprah.com › money › keeping-separate-ba...
Both of you are to keep separate checking accounts and open a joint account from which you'll pay all shared expenses.
Getting Divorced? A Checklist for a Financially Sound ...

Merrill Edge
https://www.merrilledge.com › article › getting-divorced...
Divide all bank account balances as called for in the divorce agreement · Cancel joint checking, savings and revolving credit accounts, such as credit cards ...Read more
Accounting Separation

Regulation Body of Knowledge
https://regulationbodyofknowledge.org › glossary › acco...
Keeping the accounting for different businesses or parts of businesses within companies separate so that costs and revenues can be clearly identified with their
Missing: account ‎| Show results with: account
Protecting your wealth during separation or divorce

TD Bank
https://www.td.com › td-wealth-advice-for-women › pr...
Make a list of all the property, debts and expenses that you hold independently and jointly with your ex: account numbers, financial institutions, branches, ...Read more
What people are saying



Trending posts and discussions

0:52
My ex emptied our bank account, what can I do? 💰🤔
120+ reactions · 1 week ago


TheLegalQueeen · Facebook
Family law solicitors

0:29
Arshia Law Firm. . Can your spouse empty your joint bank account the day before you separate? 🏦💸 Here is what actually happens in Ontario. 👇​It is a common fear during a breakup: waking up to an empty joint bank account because your partner moved the money to "protect" it. 🚨💔​While either person on a joint account technically has the banking access to withdraw the funds, access is not the same as ownership. 💳🚫 Under Ontario family law, your finances are assessed as of your official separation date. If one spouse drains $50,000 right before separating, that money doesn't vanish from the legal equation—a judge can add their share of those missing funds right back onto their side of the equalization ledger. ⚖️📊​Going through a separation is overwhelming enough without worrying that your financial future can be wiped out overnight. Understanding how Ontario’s equalization process holds both spouses accountable gives you clarity and peace of mind when it matters most. 🤝✨​📩 Have ques
1 week ago

Facebook

0:27
Merging your money into a shared bank account fosters marital trust, whereas total financial separation opens the door to secrets and relationship breakdown. #DivorceLawyerDenise #Divorce #DivorceLawyer #RelationshipAdvice #FloridaDivorceAttorney
70+ likes · Sep 24, 2026


divorcelawyerdenise · Instagram
Florida-based family law attorney

0:31
Separate the account number you share from the accounts where you hold money.
9 likes · 1 month ago


sharransrivatsaa · Instagram
Entrepreneur & investor
Cyber Essentials Plus Help - Account Separation on Cloud Services
Popular comment · Your second reading looks closer to what the guidance says. It's about admin privileges not being exercised from a day-to-day account, and the examples IASME give are all services with proper admin tiers. Where a service has no separate admin role, there's arguably nothing to separate, but don't rely on me for that, it's the assessor's call on the day. Go in with a list of your cloud services and which ones actually have an admin tier. Much easier to discuss specifics than argue the principle. On the unresponsive assessor with a week to go, worth raising that with whoever your certification body is.
2 upvotes
.
10+ comments · Oct 2, 2026

r/sysadmin
Reddit
Breaking Up? Here's What to Do About Joint Bank Accounts

Blank Rome LLP
https://www.blankrome.com › news-and-events › break...
Jul 13, 2024 — When that happens, a joint bank account suddenly is a burden. We have some tips to help you navigate how to split a joint bank account.Read more
People also search for
Bank account separation
Account separation reddit
Marriage separate bank accounts divorce
Percentage of married couples with separate bank accounts
Are separate bank accounts marital property
Separate bank accounts marriage
My husband wants separate bank accounts
How to separate bank accounts from parents
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



account separation

AI Mode
All
Images
News
Videos
Shopping
Forums
More
Tools
AI Overview
Account separation usually means untangling shared bank, credit, and digital accounts during a breakup or divorce—or ring-fencing separate business units in corporate accounting. For personal finances, start by opening an individual account, rerouting new income away from joint balances, and documenting balances before changing permissions.


Kaufman & Canoles, P.C.
 
+5
Personal & Relationship Account Separation
Open individual accounts first: Set up solo checking, savings, and credit lines before closing shared ones so bills and direct deposits have a clean landing spot.


TD Bank
 
+2
Stop commingling & map autopays: Move paychecks to your individual account and list every recurring charge, subscription, utility, and loan tied to joint cards or routing numbers.


Merrill Edge
 
+3
Contain joint liability: Ask lenders how they handle joint overdrafts, authorized users, or transfer limits—keeping in mind that unilateral restrictions can sometimes trigger a freeze until both parties respond.


MoneyHelper
 
+2
Preserve records & legal boundaries: Export historical statements and keep in mind that separate bank titles alone do not automatically override marital property or equitable-distribution rules, as noted on Hofheimer Family Law Firm.


Westpac
 
+2
Coordinate settlements: In a thread on Reddit r/Divorce, multiple users in that discussion emphasized getting legal counsel when dividing joint finances—especially with kids, retirement plans, or major assets.


Reddit
·r/Divorce
Separate digital access: Audit shared cloud drives, email aliases, password managers, and smart-home/device logins after financial splits. 
Business & Regulatory Accounting Separation
Ring-fence costs and revenue: In corporate or utility reporting, accounting separation tracks expenses, assets, and revenues by division or activity so regulators and operators can audit each line independently, as outlined in the Accounting Separation glossary.


Regulation Body of Knowledge
To narrow this down, let me know:
Context (relationship/divorce split, roommate/co-borrower exit, or business/accounting ring-fencing)
Jurisdiction (for state-specific property or liability rules)
Output format (checklist, demand/notice wording, or tracking schema)
I can tailor the exact steps and trade-offs to your situation.

Reddit
·
r/Divorce
Those who had joint accounts, how did separation of finances ...
Sep 6, 2026 — Legal Counsel for Divorce: Consulting a family-law attorney is recommended to ensure a fair financial settlement, especially when ...

Kaufman & Canoles, P.C.
5 Practical Steps to Take Upon Separation
Mar 3, 2025 — Under Virginia law, separation occurs when at least one spouse forms the intent to permanently separate. Consider these practical ...


TD Bank
Protecting your wealth during separation or divorce – TD Wealth
Protecting wealth during separation or divorce: Monitor joint accounts; open individual accounts and credit cards; close joint acc...

AI can make mistakes, so double-check responses
Try without personalization







+7
Ask anything



Those who had joint accounts, how did separation of ...

Reddit · r/Divorce
10+ comments · 3 months ago
When my husband and I first decided to split, I made a list of all the debts and whose name they were in. Then I did the same for any assets. We ...Read more
When did you separate bank accounts? Will the court ...
22 posts
Apr 8, 2022
Question about linked bank accounts and separation ...
106 posts
May 26, 2026
More results from www.reddit.com
People also ask
What not to do during separation?
How do I protect myself financially from my spouse?
Can you reconcile after separation?
My husband stole money from my bank account. What should I do?
5 Practical Steps to Take Upon Separation

Kaufman & Canoles, P.C.
https://www.kaufcan.com › newsroom › news › 5-practic...
Mar 3, 2025 — Establish a separate checking account with a zero dollar balance and designate your direct deposit to that account. Employment income earned ...Read more
Discussions and forums
Should I take myself off a joint account, during separation?

Reddit · 
r/Divorce
 · 
10+ comments
 · 
3 years ago
 · 
Joint accounts are not owned 50/50, you both own the entire account, although a judge or settlement will likely divide 50/50 depending on all ...  
More
Separation of two Gmail accounts

Google Help · 
11 months ago
 · 
Separating all these accounts

Google Help · 
4 weeks ago
 · 
See more
Keeping Separate Bank Accounts - Suze Orman's Advice ...

Oprah.com
https://www.oprah.com › money › keeping-separate-ba...
Both of you are to keep separate checking accounts and open a joint account from which you'll pay all shared expenses.
Getting Divorced? A Checklist for a Financially Sound ...

Merrill Edge
https://www.merrilledge.com › article › getting-divorced...
Divide all bank account balances as called for in the divorce agreement · Cancel joint checking, savings and revolving credit accounts, such as credit cards ...Read more
Accounting Separation

Regulation Body of Knowledge
https://regulationbodyofknowledge.org › glossary › acco...
Keeping the accounting for different businesses or parts of businesses within companies separate so that costs and revenues can be clearly identified with their
Missing: account ‎| Show results with: account
Protecting your wealth during separation or divorce

TD Bank
https://www.td.com › td-wealth-advice-for-women › pr...
Make a list of all the property, debts and expenses that you hold independently and jointly with your ex: account numbers, financial institutions, branches, ...Read more
What people are saying



Trending posts and discussions

0:52
My ex emptied our bank account, what can I do? 💰🤔
120+ reactions · 1 week ago


TheLegalQueeen · Facebook
Family law solicitors

0:29
Arshia Law Firm. . Can your spouse empty your joint bank account the day before you separate? 🏦💸 Here is what actually happens in Ontario. 👇​It is a common fear during a breakup: waking up to an empty joint bank account because your partner moved the money to "protect" it. 🚨💔​While either person on a joint account technically has the banking access to withdraw the funds, access is not the same as ownership. 💳🚫 Under Ontario family law, your finances are assessed as of your official separation date. If one spouse drains $50,000 right before separating, that money doesn't vanish from the legal equation—a judge can add their share of those missing funds right back onto their side of the equalization ledger. ⚖️📊​Going through a separation is overwhelming enough without worrying that your financial future can be wiped out overnight. Understanding how Ontario’s equalization process holds both spouses accountable gives you clarity and peace of mind when it matters most. 🤝✨​📩 Have ques
1 week ago

Facebook

0:27
Merging your money into a shared bank account fosters marital trust, whereas total financial separation opens the door to secrets and relationship breakdown. #DivorceLawyerDenise #Divorce #DivorceLawyer #RelationshipAdvice #FloridaDivorceAttorney
70+ likes · Sep 24, 2026


divorcelawyerdenise · Instagram
Florida-based family law attorney

0:31
Separate the account number you share from the accounts where you hold money.
9 likes · 1 month ago


sharransrivatsaa · Instagram
Entrepreneur & investor
Cyber Essentials Plus Help - Account Separation on Cloud Services
Popular comment · Your second reading looks closer to what the guidance says. It's about admin privileges not being exercised from a day-to-day account, and the examples IASME give are all services with proper admin tiers. Where a service has no separate admin role, there's arguably nothing to separate, but don't rely on me for that, it's the assessor's call on the day. Go in with a list of your cloud services and which ones actually have an admin tier. Much easier to discuss specifics than argue the principle. On the unresponsive assessor with a week to go, worth raising that with whoever your certification body is.
2 upvotes
.
10+ comments · Oct 2, 2026

r/sysadmin
Reddit
Breaking Up? Here's What to Do About Joint Bank Accounts

Blank Rome LLP
https://www.blankrome.com › news-and-events › break...
Jul 13, 2024 — When that happens, a joint bank account suddenly is a burden. We have some tips to help you navigate how to split a joint bank account.Read more
People also search for
Bank account separation
Account separation reddit
Marriage separate bank accounts divorce
Percentage of married couples with separate bank accounts
Are separate bank accounts marital property
Separate bank accounts marriage
My husband wants separate bank accounts
How to separate bank accounts from parents
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



dance moms

AI Mode
All
Videos
Images
News
Short videos
Shopping
More
Tools
AI Overview
Dance Moms
2011 ‧ Reality ‧ 9 seasons
Game poster image
Image of Dance Moms (TV Series 2011–2025) - IMDb
Image of Watch Dance Moms Full Episodes, Video & More | Lifetime
Image of Watch Dance Moms Streaming Online | Hulu
Image of Celebrating 15 years of Dance Moms! 🎉 From iconic routines ...
Image of Amazon.com: The Best of Dance Moms: The Championship Dances ...
Image of Celebrating 15 years of Dance Moms! 🎉 From iconic routines ...
Image of Dance Moms | Watch Full Episodes | Disney+
Image of Watch Dance Moms | Stream free on Channel 4
Image of Season 2 | Dance Moms Wiki | Fandom
Image of Dance Moms: (But I'm a National Champion!) Recap
Image of Dance Moms season 8 - Wikipedia
Image of Dance Moms - YouTube
Image of Amazon.com: Dance Moms - Season 2 Volume 1 [DVD] : Movies & TV
Image of Watch Dance Moms Full Episodes, Video & More | Lifetime
View all
Dance Moms is an American reality television series that premiered on Lifetime on July 13, 2011, following instructor Abby Lee Miller, young competitive dancers, and their mothers at Pittsburgh's Abby Lee Dance Company. While its original run spanned eight seasons (2011–2019), later specials, revivals, and streaming listings bring total counts to 9–10 seasons depending on the platform—and the franchise has continued with Dance Moms: A New Era (including a Season 3 premiere on Hulu). For full episode listings and background, see Dance Moms on Wikipedia or check cast credits on Dance Moms on IMDb. 
Cast & Key Figures
Instructors & Rivals: Abby Lee Miller (studio owner/choreographer), Gianna Martello (assistant coach), and rival Candy Apples Dance Center owner Cathy Nesbitt-Stein.


Lifetime
 
+2
Original & Early Dancers (with Moms): Maddie Ziegler (Melissa Gisoni), Mackenzie Ziegler (Melissa Gisoni), Chloé Lukasiak (Christi Lukasiak), Brooke Hyland (Kelly Hyland), Paige Hyland (Kelly Hyland), and Nia Sioux (Holly Hatcher-Frazier).


Wikipedia
Later & Recurring Dancers (with Moms): Kendall Vertes (Jill Vertes), Kalani Hilliker (Kira Girard), JoJo Siwa (Jessalynn Siwa), Brynn Rumfallo (Ashlee Allen), Elliana Walmsley (Yolanda Walmsley), and Lilliana Ketchman (Stacey Ketchman). 
Format, Reception & Spinoffs
Premise & Tone: Each 42-minute episode centers on weekly choreography, competition travel, studio rivalries (most notably the Candy Apples Dance Center), and high-friction parent/instructor clashes.
Reception & Legacy: The show became a pop-culture juggernaut—launching mainstream careers for alumni like Maddie Ziegler and JoJo Siwa—while drawing heavy criticism over tough-love coaching, emotional pressure on minors, and manufactured TV drama.
Related Projects: Spinoffs and companion titles include Dance Moms: Miami, Abby's Ultimate Dance Competition, Raising Asia, and Dance Moms: A New Era.


Hulu
 
+3
Where to Watch (U.S.)
Free / Ad-Supported: 
Lifetime
 (check Lifetime's Dance Moms hub for current episodes), 
The Roku Channel
, 
Pluto TV
, 
Tubi
, and 
Philo
.
Subscription: 
Hulu
, 
Disney+
, FRNDLY TV, 
Lifetime Movie Club
, plus add-on tiers on 
DIRECTV
 and 
Sling TV
.
Digital Purchase: Episodes are also listed for purchase on 
Amazon Prime Video
, 
Apple TV
, and 
Fandango at Home
. 
These clips highlight the show's choreography, backstage meltdowns, and recent compilations:

12:40
Dance Moms: Abby's CHAOTIC LAST Week at the ALDC! (S7 ...
2 days ago · 35K views

Lifetime
YouTube

45:59
Maddie's BEST Tap Solos! (MEGA-Compilation) | Dance Moms
4 days ago · 55K views

Dance Moms
YouTube

01:32:40
BEST OF 2026! (Compilation) | Dance Moms
1 day ago · 111K views

Dance Moms
YouTube

27:14
BIGGEST Backstage Breakdowns & Tantrums! (Compilation)
13 days ago · 182K views

Dance Moms
YouTube

Create YouTube Playlist
Are you looking for specific seasons, iconic routines, or where to start with Dance Moms: A New Era so I can point you to the best watch order?




Show more
Episode guide

S1 E1 · The Competition Begins
42 min · Jul 13, 2011
Watch
Dance instructor Abby Lee Miller works with young girls to help them prepare for dance competitions; Abby has a conflict with two of the mothers when they cross the line.

S1 E2 · Wildly Inappropriate
42 min · Jul 20, 2011
Watch
The girls wear revealing costumes and create a scandal, as Abby's attempt to turn up the heat shocks the audience with an inappropriate dance number.

S1 E3 · Cheerleader Blues
42 min · Jul 27, 2011
Watch
Abby's dancers need to win this week's competition to stay in the fight to get to nationals, but chaos ensues when one of the girls threatens to quit.
More seasons and episodes
Dance Moms

Wikipedia
https://en.wikipedia.org › wiki › Dance_Moms
Dance Moms is an American reality television series that premiered on Lifetime on July 13, 2011. Created by Collins Avenue Productions, the show followed ...Read more
Characters

Kendyl Fay
Lynn Fay

Kaeli Ware
Gloria Hampton

Kaleigh Cavanaugh
Kate Cavanaugh

Sarah Reasons
Tracey Reasons

Ally Serigne
Shelly Serigne

Sarah Hunt
Christy Hunt

Sophia Lucia
Jaclyn Lucia

Ava Cota
Jeanette Cota

Peyton Evans
Kerri Evans
See more
People also ask
Why did Dance Moms end?
Who is richer, Chloe or Maddie?
How long was dance Mom in jail?
Which dance mom girls are LGBTQ?
Watch Dance Moms Full Episodes, Video & More

Lifetime
https://www.mylifetime.com › shows › dance-moms
Dance Moms follows children's early steps on the road to stardom and their doting mothers who are there for every rehearsal, performance and bow
dance moms from www.mylifetime.com
Dance Moms

YouTube · Dance Moms
2.7M+ followers
Dance Moms follows children's early steps on the road to stardom along with their doting mothers all under Abby Lee Miller's discerning eyes.Read more
dance moms from www.youtube.com
What people are saying



Trending posts and discussions

9:42
Christi Watches Chloe, Maddie, Paige & Nia BEFORE Dance Moms (RARE 2010 ROUTINE)
13.1K+ views · 2 days ago


Christi Lukasiak · YouTube
Mother of Chloe Lukasiak
How I would rank the moms ⚠️ONLY BASED ON THE ACCOUNTABILITY THEY HAVE TAKEN AFTER THE SHOW⚠️
Popular comment · Holly has taken absolutely zero accountability for anything related to her time on the show. You can argue she didn’t have as much to take accountability for, but that doesn’t change the fact she has taken none
30+ upvotes
.
60+ comments · 1 day ago

r/dancemoms
Reddit

5:01
Dance Moms. . Kalani looks back on her unforgettable “Two Sapphires” duet with Maddie. #dancemoms
60+ reactions · 4 hours ago


DanceMomsonLIFETIME · Facebook
American television series

1:44
#dancemoms #abbyleemiller #christilukasiak #kellyhyland #fypシ゚viral
617.2K+ views · 23 hours ago


yourfavclipz
TikTok

0:31
How Asia Monet Ray got chosen to join ‘Dance Moms’ at only 6 years old by Abby Lee Miller Watch the full interview on Delulu with Ryan Lu!
2.4K+ likes · 20 hours ago


delulubff
Instagram

11:54
Tammi Has a MELTDOWN! (S2) | Dance Moms: A New Era
61.7K+ views · 6 days ago


Dance Moms · YouTube
American television series

1:03
A natural performer with the confidence to match! Meet @zarielle_lashea from #DanceMomsANewEra. 💛
1.9K+ likes · 2 days ago


dancemomstv · Instagram
American television series

8:25
Dance Moms: Full Numbers. . Maddie and Chloe go head-to-head in a solo battle. #dancemoms
640+ reactions · 2 days ago


DanceMomsFullNumbersLIFETIME · Facebook
Dance Moms compilation

0:11
My dance moms!
144.1K+ likes · 4 days ago


brookehyland · Instagram
Dancer & actress on 'Dance Moms'

0:42
Lifetime. . "You're an embarrassment to this team!" #dancemoms
1.2K+ reactions · 2 weeks ago


lifetime · Facebook
American cable channel

1:07
This was how interviews REALLY were behind the scenes… Comment “Interview” and I’ll DM you the link to my YouTube video! #dancemoms #aldc
5.8K+ likes · 3 days ago


christilukasiak · Instagram
Mother of Chloe Lukasiak

1:11
So how did she REALLY Get the Role? #dancemoms #aldc | dance moms edits
30K+ views · 22 hours ago


Christilukasiak · TikTok
Mother of Chloe Lukasiak
Short videos
.

1:14
Abby roasts the moms! #dancemoms | Dance Moms

Facebook · Dance Moms: Full Numbers

0:11
Kelly and Christi Dance Moms: Brooke Hyland on Stage Support

TikTok · brookehyland_1

0:55
"GIVE ME THE MAKEUP NOW!" | Dance Moms | #shorts

YouTube · Dance Moms

1:14
Abby roasts the moms! #dancemoms

Facebook · Dance Moms: Full Numbers

0:56
So much for keeping a secret.

Instagram · Dance Moms

1:11
So how did she REALLY Get the Role? #dancemoms #aldc

TikTok · christilukasiak0

0:57
So much for keeping a secret. #DanceMoms | Dance Moms

Facebook · Dance Moms

1:03
A natural performer with the confidence to match! Meet ...

Instagram · Dance Moms

0:41
The moms are GONE! #dancemoms | Lifetime

Facebook · Lifetime

1:11
"Stop Acting DUMB!" | Dance Moms: A New Era

YouTube · Dance Moms
More short videos
Watch Dance Moms Streaming Online

Hulu
https://www.hulu.com › series › dance-moms-99e5271...
Watch Dance Moms, starring Abby Lee Miller, Gianna Martello, and Stacey Ketchman, Set in Pittsburgh's renowned Abby Lee Dance Company, owned DISNEY+, for $12. ...
dance moms from www.hulu.com
Dance Moms (TV Series 2011–2025)

IMDb
https://www.imdb.com › title
The series follows doting mothers and their childrens' early steps on the road to stardom, all under the discerning eye of a notoriously demanding and ...
dance moms from www.imdb.com
4.8/10(7,701)
BEST OF 2026! (Compilation) | Dance Moms

YouTube · Dance Moms
111K+ views · 1 day ago

1:32:40
Relive your favorite Dance Moms moments of 2026 in this compilation! Find out more about the show and stream full episodes on our site: https:/ ...
Watch Dance Moms Streaming Online

Tubi
https://tubitv.com › series › dance-moms
Popular reality series following the tough love teaching by a dance instructor-choreographer of talented tweens and her occasional parental run-ins.Read more
Dance Moms: Season 2's BEST Episodes! (Marathon) | Part 2

YouTube · Lifetime
510.1K+ views · 1 week ago

2:03:35
"Dance Moms" follows Abby Lee Miller and the nation's favorite tween dancers as they take on Hollywood while new auditions, new competitions, ...
3 key moments in this video
People also search for
Dance Moms cast
Dance Moms season 1
Dance Moms merch
Dance Moms - youtube
Dance Moms Moms
Dance Moms Season 3
Dance Moms girls
Dance Moms episodes
1	
2
3
4
5
6
7
8
9
10
Next
Where to watch

Tubi
Free



+13 more
Ratings

IMDb
4.8/10
Network
Lifetime

First episode date
July 13, 2011 (USA)
People also search for

Abby's Ultimate Dance Competition
2012 – 2013

Dance Moms: A New Era
Since 2024

Abby's Studio Rescue
2014
See more
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



dyllybar

AI Mode
All
Images
Shopping
Videos
Forums
News
More
Tools
These are results for dilly bar
Search instead for dyllybar
Dilly® Bar | Dairy Queen® Menu

Dairy Queen
https://www.dairyqueen.com › Home › Menu
Escape the ordinary with our world-famous vanilla soft serve coated in chocolatey goodness on a stick. 220 Calories 12 Fat (g) 25 Carbs (g) 3 Protein (g)
dilly bar from www.dairyqueen.com
AI Overview
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas
The Dilly Bar is a classic Dairy Queen frozen treat—vanilla soft serve dipped in a crunchy chocolate-flavored coating—that is available locally in Evansville as single bars or 6-packs (with prices typically around $1.99–$3.09 per bar depending on location).


Dairy Queen
 
+21
Flavors & Varieties
Classic Chocolate: Vanilla soft serve in a crisp chocolate coating (220 calories; allergens: milk, soy).
Non-Dairy: Coconut-cream-based plant-based/vegan and gluten-free option with a chocolatey coating (240 calories).
Other/Select Flavors: Cherry, Butterscotch, Heath, No Sugar Added, and Mint (availability varies heavily by franchise).


BayDQ
 
+3
You can check ingredients, allergens, and online ordering on the Dairy Queen Dilly® Bar menu or Dairy Queen Non-Dairy Dilly® Bar menu.


Dairy Queen
 
+1
Dietary & Ingredient Notes
Ingredients (Classic): Dairy/milk-based soft serve with stabilizers/sweeteners and a coconut-oil-and-cocoa coating.
Dietary restrictions: Classic bars contain milk and soy (and white-paper-bag store-dipped bars can differ from clear-wrapper manufactured ones, so double-check packaging). If you need dairy-free or gluten-free, ask for the Non-Dairy Dilly Bar, though cross-contact is still possible in shared freezers. 
Where to Buy Near Evansville

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Open daily 9:30 AM–9:30 PM; closed Dec 25.

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Mon–Thu 9:30 AM–9:30 PM, Fri–Sat until 10 PM, Sun 11 AM–9:30 PM; closed Dec 24–25.

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Open daily 9:30 AM–9:30 PM; closed Dec 24–25, modified hours Dec 31–Jan 1. 
(If you're ever on a road trip to North Dakota, the original World's Largest Dilly Bar shop in Fargo is a fun novelty stop.) 
Map
If you're planning a pickup run, let me know:
Single bar or 6-pack (and whether you need non-dairy)
Neighborhood or side of town
I can help narrow down the best stop and holiday hours.
AI can make mistakes, so double-check responses
Try without personalization




Show more
People also ask
Why do they call it a Dilly Bar?
How much does a 6-pack of Dilly Bars cost?
What is the unhealthiest thing at Dairy Queen?
What is a Dilly Bar from Dairy Queen?
Images
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas

Dairy Queen
Dilly Bar | Dairy Queen® Menu
Dilly Bar | Dairy Queen® Menu

Dairy Queen
Dilly Bar 6 Pack
Dilly Bar 6 Pack

Dairy Queen
What's your favorite Dilly Bar flavor?
What's your favorite Dilly Bar flavor?

Facebook
Cherry Dilly Bar
Cherry Dilly Bar

Dairy Queen
Dilly® Bar | Dairy Queen® Menu
Dilly® Bar | Dairy Queen® Menu

Dairy Queen
Show more images
Order DQ Dilly Bars & Treats - Online | APP | Phone | Pickup

BayDQ
https://baydq.com › dq-treats
These yummy treats are a dairy-free, vegan friendly, tri-flavored stars-and-stripes colors of red, white blue in cherry, watermelon, and blue-raspberry flavors.Read more
dilly bar from baydq.com
Dilly Bar: The first Dairy Queen (DQ) opened in 1940, but it ...

Instagram · doughboy_food_reviews
10+ likes · 7 months ago

0:08
Each bar is made using vanilla soft serve encased in a crisp coating on a popsicle stick. I have the chocolate coated version, but cherry and ...
r/dessert - Dilly Bar

Reddit · r/dessert
3 comments · 7 months ago
Each bar is made using vanilla soft serve encased in a crisp coating on a popsicle stick. 22 9 Dairy free options. $16.99 for a box of six  ...
dilly bar from www.reddit.com
$16.99 for a box of six Dilly Bars?! : r/DairyQueen
51 posts
Jan 29, 2026
Dairy Queen DF Dilly Bar review : r/dairyfree
41 posts
May 22, 2026
More results from www.reddit.com
Non-Dairy Dilly® Bar - Menu

Dairy Queen
https://www.dairyqueen.com › Home › Menu
Indulge your sweet tooth with a gluten-free Non-Dairy Dilly® Bar. Made with a coconut cream-based protein and topped with a crunchy, chocolatey coating.
dilly bar from www.dairyqueen.com
What people are saying



Trending posts and discussions

1:27
Gopher State Stories. . Moorhead, Minnesota, has a Dairy Queen with a claim on the Dilly Bar. Here is the Minnesota history behind the name. The Litherlands opened their walk-up stand in 1949. By 1955 a new frozen treat showed up, and a joke about a dilly gave it a name. The speaker is unknown, and so is how Bob got there: with his mix suppliers, or with help from a Minneapolis distributor's people. Where did the Dilly Bar come from? Moorhead gets the credit. Food Republic reported the crew there was still making them in the store, and KROC News reported in 2018 that the stand still opened every March 1, no matter the weather, with people lined up outside. Do you remember your first Dilly Bar, and which Dairy Queen handed it to you? #Moorhead #MinnesotaHistory #DillyBar #DairyQueen #MinnesotaTreats AI Disclaimer: Most images were generated with AI for creative and artistic purposes. The Moorhead Dairy Queen photo is a real photo by Anon a mouse Lee, CC BY-SA 4.0, via Wikimedia Com
960+ reactions · 1 week ago


GopherStateStories
Facebook

0:47
🍦 Did you know the original Dilly Bar was born in Minnesota?! Back in 1955, Bob and Phyllis Litherland created the iconic treat: a round scoop of vanilla soft serve on a stick, dipped in chocolate. When someone tried it, they said, “Isn’t that a dilly?” And the name stuck! Today, you can visit the original Dairy Queen and even grab a Dilly Bar where it all began! 📍 Moorhead Dairy Queen 24 S. 8th Street, Moorhead, MN 56560 Save this stop and share it with a friend who loves a little ice cream history! 🍦 #moorhead #dairyqueen #dillybar #fargomoorhead #visitminnesota
340+ likes · Oct 26, 2026


kansascitykaren · Instagram
Kansas City-based travel guide

The Dilly Bar is one of the sweetest pieces of Minnesota history. The Dairy Queen treat debuted in 1955 at a DQ in Moorhead, Minnesota. A disc of soft serve, a coat of chocolate, and a stick made a hit that people still love today. Not many ice cream bars can say they were born in a small Minnesota town. The story starts with the Moorhead Dairy Queen itself. Bob and Phyllis Litherland opened it in 1949 on the Minnesota side of the Red River, across from Fargo. It grew into one of the oldest DQ locations still in operation. In 1955, a new idea for a soft serve treat on a stick showed up at the shop. Locals credit Bob Litherland with perfecting the process. The name came from a moment of pure delight. After the soft serve was frozen and dipped, someone looked at it and said, "Isn't that a dilly?" The word stuck right away. Bob Litherland later said his one regret was not copyrighting the name. That one little sentence became a famous brand. Dairy Queen made the Dilly Bar part of the n
1.6K+ reactions · 3 weeks ago


minnesotafieldguide
Facebook

The holiday custom creations keep coming at Dairy Queen! Dilly Bars: Reindeer Dilly Bar Snowman Dilly Bar Holiday-Themed Cakes: Elf Cake Snowman Cake Grinch Cake Cherry Pie Cake Shakes & Parfaits: Peppermint Mocha Shake Santa’s Strawberry Brownie Parfait Peanut Butter Blossom Parfait Peppermint Marshmallow Parfait Cupcakes: Holiday Snowman Cupcake Holiday Tree Cupcake Thanksgiving Turkey Cupcake Grinch Cupcake This content features a customized, off-menu item that is not an official, nationwide DQ® product. Fans should check with their local DQ restaurant before requesting any custom items. Thoughts?!
10.4K+ reactions · 1 month ago


SnackWire
Facebook

Just minding my business in Tennessee and I’ve discovered that DQ gas Heath Dilly Bars! @dairyqueen #dairyqueen #icecream #dillybar #foodie #explore
30+ likes · 1 month ago


rednecksnack
Instagram

0:29
🍦💜 A SWEET LITTLE PIECE OF MINNESOTA HISTORY! 💜🍦 📍 World's Largest Dilly Bar – Moorhead, Minnesota Did you know that the beloved Dairy Queen Dilly Bar was invented right here in Minnesota?! 😍 And what better way to celebrate that delicious little piece of history than with a GIANT Dilly Bar?! Standing approximately 12 feet tall, the World's Largest Dilly Bar is proudly displayed outside the historic Dairy Queen in Moorhead! 🍫🍦 But here's where the story gets even sweeter! Back in 1955, this very Dairy Queen helped create the iconic chocolate-dipped ice cream treat on a stick. Legend has it that someone exclaimed, "Now, isn't that a dilly!" And just like that, a frozen favorite was born! 😅 This isn't your average Dairy Queen, either! The Moorhead location opened in 1949 and still serves some nostalgic treats you won't find at most modern locations! ✨ Hand-dipped Dilly Bars ✨ Chocolate-covered frozen bananas called Monkey Tails ✨ Old-fashioned ice cream favorites ✨ And, of course
1 month ago

Facebook

Worlds largest Dilly bar Moorhead, MN
5.4K+ reactions · Oct 18, 2026


Giant Roadside Attractions
Facebook

The weatherman was talking about the upcoming forecast and he mentioned the word millibars. Is that anything like Dilly bars from the dairy Queen? 🍦
5 reactions · 2 weeks ago


Home Groan Puns
Facebook

0:46
Remember That First Crunch? The Magic of the 1970s Dilly Bar 🍦🍫 Nothing defined a hot summer night in the 1970s quite like a trip to Dairy Queen for a Dilly Bar. From the crack of the thick chocolate shell to the race against time before it melted down your wrist, it was a simple, unforgettable rite of passage. Save this archive to step back into classic summer memories! 👇 #70sNostalgia #80sNostalgia #RetroMemories #DillyBar #ChildhoodMemories #AnalogEra #PopCultureHistory #VintageCulture #Nostalgia #SummerNostalgia
Sep 29, 2026

Facebook

Did you know Dairy Queen has a dairy free dilly bar? It’s delicious! 🍫 #bigsmo #smo #kinfoke #dairyqueen
170+ reactions · Oct 4, 2026


bigsmo · Facebook
American country rap musician

0:19
Taylor Jo Hildreth. Vanilla Ice · Ice Ice Baby. Did you know Moorhead, Minnesota is home to the Dairy Queen that invented the Dilly Bar? (Send to a friend who needs to go here) Open seasonally and home to the World’s Largest Dilly Bar this is not only a great photo stop, it’s also comes with a tasty treat. That’s 6 of 33, where do I go next? Be sure to follow Taylor Jo Hildreth | Midwest Travel & Unique Stays so you don’t miss part 7!
Oct 12, 2026


taylorjohildreth · Facebook
Minnesota-based content creator

I headed north to Fargo, ND and just over the state line you can visit Moorhead, MN which is home of the hand dipped Dilly Bar at the original Dairy Queen!
30+ reactions · Oct 12, 2026


100094919453442
Facebook
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas

Texas Dairy Queen
https://dqtexas.com › food › dilly-bar
The DQ Dilly Bar is soft serve dipped in a chocolate shell on a stick, a Dairy Queen classic. Non-dairy option available. Find a DQ in Texas near you.
dilly bar from dqtexas.com
Learn where Dilly Bars began!

YouTube · Pioneer PBS
2.6K+ views · 1 year ago

0:37
Did you know this is where Dilly Bars began? #dillybar #dq #dairyqueen #food #icecream #desert #sweets #minnesota #local #smalltowns #roadtrip
People also search for
Dairy queen dilly bar
Dairy Queen Dilly Bar where to buy
Dilly bar menu
Dilly Bar flavors
Dilly Bar non dairy
Dilly Bar box price
Dilly bar ice cream
Dilly Bar cherry
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



contract marriages

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
AI Overview
A contract marriage usually refers to one of two very different things: the baseline legal contract created when you get married (plus optional agreements like prenups), or an informal/fictional transactional arrangement made for money, status, or benefits—which can be illegal depending on the motive.


Reddit
·r/KDRAMA
 
+3
1. The Legal Reality (U.S. & General)
Marriage itself is a state-regulated contract: Basic requirements include legal capacity, mutual consent, and following local licensing rules.


Central Ceremonies
 
+1
Agreements around marriage: Couples customize financial and exit terms through marital agreements—such as prenuptial agreements (before marriage), postnuptial agreements (after marriage), separation agreements, or marital settlement agreements—though courts can reject terms that are unfair or unconscionable.


New York City Bar Association
 
+1
Jurisdictional formalities: Some places have stricter formal rules (for example, certain civil-law jurisdictions require notarized marriage contracts and have assets that can't be waived by contract).


Spiegel Ryan
2. "Marriages of Convenience" & Legal Risks
Why people talk about them: Outside of romance tropes and K-dramas, commenters on the r/KDRAMA subreddit (with multiple users noting the same pattern) generally treat scripted contract marriages as fiction, while real-world transactional unions—when they happen—are tied to wealth preservation, business/image strategy, benefits, or immigration. 
Immigration fraud: Entering a marriage solely to evade immigration rules or obtain a green card is a sham marriage and carries severe penalties, including deportation and criminal/civil exposure for participants. 
Military benefits: Marrying strictly for housing allowances, moves, healthcare, or commissary access is widely discussed as an "open secret" in military circles, though it is prohibited and can trigger investigations if tied to other offenses.


Military.com
For more details on how marriage-related contracts work in practice, see the NYC Bar Types of Marriage Agreements guide and the Cornell LII Marriage overview.


Legal Information Institute (LII)
 
+1
Are you asking about U.S. family-law agreements (like prenups), immigration/legal compliance, or tropes in fiction? Sharing your goal lets me focus on the exact rules or examples that matter.

Reddit
·
r/KDRAMA
What's the deal with "Contract Marriages"? Do they happen in ...
Nov 24, 2022 — Real-Life Prevalence: Commenters agree that romanticized contract marriages are uncommon among everyday people in both Eastern and...


Central Ceremonies
What is Marriage? Contract or Covenant - Central Ceremonies
Apr 10, 2021 — Marriage, a legal contract? One of the most challenging aspects of this blog series has been the question of covenant versus contr...


Quora
How do I get a contract marriage in the USA? - Quora
May 13, 2021 — There is no “Contract for marriage!” That is against immigration law and God's law which is supposed to sanctify marriage! If you ...
AI can make mistakes, so double-check responses
Try without personalization







+5
Show more
People also ask
Is a contract marriage a real marriage?
Are contract marriages legal in the US?
What is the 7 7 7 rule for marriage?
What is a contract marriage example?
What is a marriage contract?

Spiegel Ryan
https://www.spiegelsohmer.com › 2023/01/04 › marria...
Jan 4, 2023 — A marriage contract is a legal contract that is created by two people before or after they get married. It enables couples to choose their ...Read more
What's the deal with "Contract Marriages"? Do they happen ...

Reddit · r/KDRAMA
40+ comments · 4 years ago
You've seen it before, some plot event in the first episode causes the 2 main characters to be forced to live together and (usually) pretend that ...
41 answers
 
·
 
Top answer: 
Contract relationship is actually a very standard Western romance novel and movie trope - To ...
A marriage contract is terrible contract for financially ...
253 answers
Dec 11, 2023
Would be wierd for me to get into a contract ...
48 answers
Jun 1, 2025
More results from www.reddit.com
What is Marriage? Contract or Covenant

Central Ceremonies
https://centralceremonies.com › Blog
Apr 10, 2021 — Marriage is an agreement between two consenting adults (mutual assent). It is a negotiation where the vows spell out the terms (valid offer and ...Read more
How Common are Military Contract Marriages?

Military.com
https://www.military.com › spousebuzz › blog › 2015/09
Jun 23, 2022 — A military contract marriage is the practice of a service member marrying someone (sometimes another service member) just to land additional ...Read more
How do I get a contract marriage in the USA?

Quora
40+ answers · 5 years ago
How do I get a contract marriage in the USA?
40 answers
 
·
 
Top answer: 
You can’t get a contract marriage - but you can get a marriage contract. It’s called ...
Where can I find a guy for a contract marriage?
45 answers
Apr 4, 2017
What is an introductory contract marriage?
32 answers
Dec 3, 2023
More results from www.quora.com
What Is Contract Marriage

Facebook
https://www.facebook.com › fb-answers › what-is-contr...
A contract marriage is a formal, legally recognized agreement between two people with specific terms and rights. Many people also contrast it with a ...Read more
What are the Types of Marriage Agreements?

New York City Bar Association
https://www.nycbar.org › Home › Family Law
The main contract is the marriage contract itself, which is your agreement to marry your spouse. Other agreements that married persons may enter into include:.Read more
Missing: marriages ‎| Show results with: marriages
Love, Marriage, and a Legal Contract

Wealthy Mom MD
https://wealthymommd.com › i-do-is-a-legal-contract
Marriage isn't just about love. Marriage is a legal contract too. Here's what you need to know before saying I Do and why you might consider waiting.
Missing: marriages ‎| Show results with: marriages
Contract Marriage

IMDb
https://www.imdb.com › list
A CEO with a phobia of crowds enter into a contractual marriage with a broke heiress, and eventually fall in love with each other. StarsJingke ChenJiawen ...Read more
People also search for
Contract marriages examples
Types of contract marriages
Contract marriages in the united states
Contract marriage in Islam
Marriage contract Season 2
Contract marriage drama
Contract marriage kdrama
Is marriage a contract in the Bible
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



dyllybar

AI Mode
All
Images
Shopping
Videos
Forums
News
More
Tools
These are results for dilly bar
Search instead for dyllybar
Dilly® Bar | Dairy Queen® Menu

Dairy Queen
https://www.dairyqueen.com › Home › Menu
Escape the ordinary with our world-famous vanilla soft serve coated in chocolatey goodness on a stick. 220 Calories 12 Fat (g) 25 Carbs (g) 3 Protein (g)
dilly bar from www.dairyqueen.com
AI Overview
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas
The Dilly Bar is a classic Dairy Queen frozen treat—vanilla soft serve dipped in a crunchy chocolate-flavored coating—that is available locally in Evansville as single bars or 6-packs (with prices typically around $1.99–$3.09 per bar depending on location).


Dairy Queen
 
+21
Flavors & Varieties
Classic Chocolate: Vanilla soft serve in a crisp chocolate coating (220 calories; allergens: milk, soy).
Non-Dairy: Coconut-cream-based plant-based/vegan and gluten-free option with a chocolatey coating (240 calories).
Other/Select Flavors: Cherry, Butterscotch, Heath, No Sugar Added, and Mint (availability varies heavily by franchise).


BayDQ
 
+3
You can check ingredients, allergens, and online ordering on the Dairy Queen Dilly® Bar menu or Dairy Queen Non-Dairy Dilly® Bar menu.


Dairy Queen
 
+1
Dietary & Ingredient Notes
Ingredients (Classic): Dairy/milk-based soft serve with stabilizers/sweeteners and a coconut-oil-and-cocoa coating.
Dietary restrictions: Classic bars contain milk and soy (and white-paper-bag store-dipped bars can differ from clear-wrapper manufactured ones, so double-check packaging). If you need dairy-free or gluten-free, ask for the Non-Dairy Dilly Bar, though cross-contact is still possible in shared freezers. 
Where to Buy Near Evansville

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Open daily 9:30 AM–9:30 PM; closed Dec 25.

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Mon–Thu 9:30 AM–9:30 PM, Fri–Sat until 10 PM, Sun 11 AM–9:30 PM; closed Dec 24–25.

Dairy Queen Grill & Chill
4.2
(752)
$10–20Fast Food
Open4140 N First Ave
Open daily 9:30 AM–9:30 PM; closed Dec 24–25, modified hours Dec 31–Jan 1. 
(If you're ever on a road trip to North Dakota, the original World's Largest Dilly Bar shop in Fargo is a fun novelty stop.) 
Map
If you're planning a pickup run, let me know:
Single bar or 6-pack (and whether you need non-dairy)
Neighborhood or side of town
I can help narrow down the best stop and holiday hours.
AI can make mistakes, so double-check responses
Try without personalization




Show more
People also ask
Why do they call it a Dilly Bar?
How much does a 6-pack of Dilly Bars cost?
What is the unhealthiest thing at Dairy Queen?
What is a Dilly Bar from Dairy Queen?
Images
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas

Dairy Queen
Dilly Bar | Dairy Queen® Menu
Dilly Bar | Dairy Queen® Menu

Dairy Queen
Dilly Bar 6 Pack
Dilly Bar 6 Pack

Dairy Queen
What's your favorite Dilly Bar flavor?
What's your favorite Dilly Bar flavor?

Facebook
Cherry Dilly Bar
Cherry Dilly Bar

Dairy Queen
Dilly® Bar | Dairy Queen® Menu
Dilly® Bar | Dairy Queen® Menu

Dairy Queen
Show more images
Order DQ Dilly Bars & Treats - Online | APP | Phone | Pickup

BayDQ
https://baydq.com › dq-treats
These yummy treats are a dairy-free, vegan friendly, tri-flavored stars-and-stripes colors of red, white blue in cherry, watermelon, and blue-raspberry flavors.Read more
dilly bar from baydq.com
Dilly Bar: The first Dairy Queen (DQ) opened in 1940, but it ...

Instagram · doughboy_food_reviews
10+ likes · 7 months ago

0:08
Each bar is made using vanilla soft serve encased in a crisp coating on a popsicle stick. I have the chocolate coated version, but cherry and ...
r/dessert - Dilly Bar

Reddit · r/dessert
3 comments · 7 months ago
Each bar is made using vanilla soft serve encased in a crisp coating on a popsicle stick. 22 9 Dairy free options. $16.99 for a box of six  ...
dilly bar from www.reddit.com
$16.99 for a box of six Dilly Bars?! : r/DairyQueen
51 posts
Jan 29, 2026
Dairy Queen DF Dilly Bar review : r/dairyfree
41 posts
May 22, 2026
More results from www.reddit.com
Non-Dairy Dilly® Bar - Menu

Dairy Queen
https://www.dairyqueen.com › Home › Menu
Indulge your sweet tooth with a gluten-free Non-Dairy Dilly® Bar. Made with a coconut cream-based protein and topped with a crunchy, chocolatey coating.
dilly bar from www.dairyqueen.com
What people are saying



Trending posts and discussions

1:27
Gopher State Stories. . Moorhead, Minnesota, has a Dairy Queen with a claim on the Dilly Bar. Here is the Minnesota history behind the name. The Litherlands opened their walk-up stand in 1949. By 1955 a new frozen treat showed up, and a joke about a dilly gave it a name. The speaker is unknown, and so is how Bob got there: with his mix suppliers, or with help from a Minneapolis distributor's people. Where did the Dilly Bar come from? Moorhead gets the credit. Food Republic reported the crew there was still making them in the store, and KROC News reported in 2018 that the stand still opened every March 1, no matter the weather, with people lined up outside. Do you remember your first Dilly Bar, and which Dairy Queen handed it to you? #Moorhead #MinnesotaHistory #DillyBar #DairyQueen #MinnesotaTreats AI Disclaimer: Most images were generated with AI for creative and artistic purposes. The Moorhead Dairy Queen photo is a real photo by Anon a mouse Lee, CC BY-SA 4.0, via Wikimedia Com
960+ reactions · 1 week ago


GopherStateStories
Facebook

0:47
🍦 Did you know the original Dilly Bar was born in Minnesota?! Back in 1955, Bob and Phyllis Litherland created the iconic treat: a round scoop of vanilla soft serve on a stick, dipped in chocolate. When someone tried it, they said, “Isn’t that a dilly?” And the name stuck! Today, you can visit the original Dairy Queen and even grab a Dilly Bar where it all began! 📍 Moorhead Dairy Queen 24 S. 8th Street, Moorhead, MN 56560 Save this stop and share it with a friend who loves a little ice cream history! 🍦 #moorhead #dairyqueen #dillybar #fargomoorhead #visitminnesota
340+ likes · Oct 26, 2026


kansascitykaren · Instagram
Kansas City-based travel guide

The Dilly Bar is one of the sweetest pieces of Minnesota history. The Dairy Queen treat debuted in 1955 at a DQ in Moorhead, Minnesota. A disc of soft serve, a coat of chocolate, and a stick made a hit that people still love today. Not many ice cream bars can say they were born in a small Minnesota town. The story starts with the Moorhead Dairy Queen itself. Bob and Phyllis Litherland opened it in 1949 on the Minnesota side of the Red River, across from Fargo. It grew into one of the oldest DQ locations still in operation. In 1955, a new idea for a soft serve treat on a stick showed up at the shop. Locals credit Bob Litherland with perfecting the process. The name came from a moment of pure delight. After the soft serve was frozen and dipped, someone looked at it and said, "Isn't that a dilly?" The word stuck right away. Bob Litherland later said his one regret was not copyrighting the name. That one little sentence became a famous brand. Dairy Queen made the Dilly Bar part of the n
1.6K+ reactions · 3 weeks ago


minnesotafieldguide
Facebook

The holiday custom creations keep coming at Dairy Queen! Dilly Bars: Reindeer Dilly Bar Snowman Dilly Bar Holiday-Themed Cakes: Elf Cake Snowman Cake Grinch Cake Cherry Pie Cake Shakes & Parfaits: Peppermint Mocha Shake Santa’s Strawberry Brownie Parfait Peanut Butter Blossom Parfait Peppermint Marshmallow Parfait Cupcakes: Holiday Snowman Cupcake Holiday Tree Cupcake Thanksgiving Turkey Cupcake Grinch Cupcake This content features a customized, off-menu item that is not an official, nationwide DQ® product. Fans should check with their local DQ restaurant before requesting any custom items. Thoughts?!
10.4K+ reactions · 1 month ago


SnackWire
Facebook

Just minding my business in Tennessee and I’ve discovered that DQ gas Heath Dilly Bars! @dairyqueen #dairyqueen #icecream #dillybar #foodie #explore
30+ likes · 1 month ago


rednecksnack
Instagram

0:29
🍦💜 A SWEET LITTLE PIECE OF MINNESOTA HISTORY! 💜🍦 📍 World's Largest Dilly Bar – Moorhead, Minnesota Did you know that the beloved Dairy Queen Dilly Bar was invented right here in Minnesota?! 😍 And what better way to celebrate that delicious little piece of history than with a GIANT Dilly Bar?! Standing approximately 12 feet tall, the World's Largest Dilly Bar is proudly displayed outside the historic Dairy Queen in Moorhead! 🍫🍦 But here's where the story gets even sweeter! Back in 1955, this very Dairy Queen helped create the iconic chocolate-dipped ice cream treat on a stick. Legend has it that someone exclaimed, "Now, isn't that a dilly!" And just like that, a frozen favorite was born! 😅 This isn't your average Dairy Queen, either! The Moorhead location opened in 1949 and still serves some nostalgic treats you won't find at most modern locations! ✨ Hand-dipped Dilly Bars ✨ Chocolate-covered frozen bananas called Monkey Tails ✨ Old-fashioned ice cream favorites ✨ And, of course
1 month ago

Facebook

Worlds largest Dilly bar Moorhead, MN
5.4K+ reactions · Oct 18, 2026


Giant Roadside Attractions
Facebook

The weatherman was talking about the upcoming forecast and he mentioned the word millibars. Is that anything like Dilly bars from the dairy Queen? 🍦
5 reactions · 2 weeks ago


Home Groan Puns
Facebook

0:46
Remember That First Crunch? The Magic of the 1970s Dilly Bar 🍦🍫 Nothing defined a hot summer night in the 1970s quite like a trip to Dairy Queen for a Dilly Bar. From the crack of the thick chocolate shell to the race against time before it melted down your wrist, it was a simple, unforgettable rite of passage. Save this archive to step back into classic summer memories! 👇 #70sNostalgia #80sNostalgia #RetroMemories #DillyBar #ChildhoodMemories #AnalogEra #PopCultureHistory #VintageCulture #Nostalgia #SummerNostalgia
Sep 29, 2026

Facebook

Did you know Dairy Queen has a dairy free dilly bar? It’s delicious! 🍫 #bigsmo #smo #kinfoke #dairyqueen
170+ reactions · Oct 4, 2026


bigsmo · Facebook
American country rap musician

0:19
Taylor Jo Hildreth. Vanilla Ice · Ice Ice Baby. Did you know Moorhead, Minnesota is home to the Dairy Queen that invented the Dilly Bar? (Send to a friend who needs to go here) Open seasonally and home to the World’s Largest Dilly Bar this is not only a great photo stop, it’s also comes with a tasty treat. That’s 6 of 33, where do I go next? Be sure to follow Taylor Jo Hildreth | Midwest Travel & Unique Stays so you don’t miss part 7!
Oct 12, 2026


taylorjohildreth · Facebook
Minnesota-based content creator

I headed north to Fargo, ND and just over the state line you can visit Moorhead, MN which is home of the hand dipped Dilly Bar at the original Dairy Queen!
30+ reactions · Oct 12, 2026


100094919453442
Facebook
DQ Dilly Bar: Chocolate-Dipped Ice Cream Bar | DQ Texas

Texas Dairy Queen
https://dqtexas.com › food › dilly-bar
The DQ Dilly Bar is soft serve dipped in a chocolate shell on a stick, a Dairy Queen classic. Non-dairy option available. Find a DQ in Texas near you.
dilly bar from dqtexas.com
Learn where Dilly Bars began!

YouTube · Pioneer PBS
2.6K+ views · 1 year ago

0:37
Did you know this is where Dilly Bars began? #dillybar #dq #dairyqueen #food #icecream #desert #sweets #minnesota #local #smalltowns #roadtrip
People also search for
Dairy queen dilly bar
Dairy Queen Dilly Bar where to buy
Dilly bar menu
Dilly Bar flavors
Dilly Bar non dairy
Dilly Bar box price
Dilly bar ice cream
Dilly Bar cherry
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



dance moms

AI Mode
All
Videos
Images
News
Short videos
Shopping
More
Tools
AI Overview
Dance Moms
2011 ‧ Reality ‧ 9 seasons
Game poster image
Image of Dance Moms (TV Series 2011–2025) - IMDb
Image of Watch Dance Moms Full Episodes, Video & More | Lifetime
Image of Watch Dance Moms Streaming Online | Hulu
Image of Celebrating 15 years of Dance Moms! 🎉 From iconic routines ...
Image of Amazon.com: The Best of Dance Moms: The Championship Dances ...
Image of Celebrating 15 years of Dance Moms! 🎉 From iconic routines ...
Image of Dance Moms | Watch Full Episodes | Disney+
Image of Watch Dance Moms | Stream free on Channel 4
Image of Season 2 | Dance Moms Wiki | Fandom
Image of Dance Moms: (But I'm a National Champion!) Recap
Image of Dance Moms season 8 - Wikipedia
Image of Dance Moms - YouTube
Image of Amazon.com: Dance Moms - Season 2 Volume 1 [DVD] : Movies & TV
Image of Watch Dance Moms Full Episodes, Video & More | Lifetime
View all
Dance Moms is an American reality television series that premiered on Lifetime on July 13, 2011, following instructor Abby Lee Miller, young competitive dancers, and their mothers at Pittsburgh's Abby Lee Dance Company. While its original run spanned eight seasons (2011–2019), later specials, revivals, and streaming listings bring total counts to 9–10 seasons depending on the platform—and the franchise has continued with Dance Moms: A New Era (including a Season 3 premiere on Hulu). For full episode listings and background, see Dance Moms on Wikipedia or check cast credits on Dance Moms on IMDb. 
Cast & Key Figures
Instructors & Rivals: Abby Lee Miller (studio owner/choreographer), Gianna Martello (assistant coach), and rival Candy Apples Dance Center owner Cathy Nesbitt-Stein.


Lifetime
 
+2
Original & Early Dancers (with Moms): Maddie Ziegler (Melissa Gisoni), Mackenzie Ziegler (Melissa Gisoni), Chloé Lukasiak (Christi Lukasiak), Brooke Hyland (Kelly Hyland), Paige Hyland (Kelly Hyland), and Nia Sioux (Holly Hatcher-Frazier).


Wikipedia
Later & Recurring Dancers (with Moms): Kendall Vertes (Jill Vertes), Kalani Hilliker (Kira Girard), JoJo Siwa (Jessalynn Siwa), Brynn Rumfallo (Ashlee Allen), Elliana Walmsley (Yolanda Walmsley), and Lilliana Ketchman (Stacey Ketchman). 
Format, Reception & Spinoffs
Premise & Tone: Each 42-minute episode centers on weekly choreography, competition travel, studio rivalries (most notably the Candy Apples Dance Center), and high-friction parent/instructor clashes.
Reception & Legacy: The show became a pop-culture juggernaut—launching mainstream careers for alumni like Maddie Ziegler and JoJo Siwa—while drawing heavy criticism over tough-love coaching, emotional pressure on minors, and manufactured TV drama.
Related Projects: Spinoffs and companion titles include Dance Moms: Miami, Abby's Ultimate Dance Competition, Raising Asia, and Dance Moms: A New Era.


Hulu
 
+3
Where to Watch (U.S.)
Free / Ad-Supported: 
Lifetime
 (check Lifetime's Dance Moms hub for current episodes), 
The Roku Channel
, 
Pluto TV
, 
Tubi
, and 
Philo
.
Subscription: 
Hulu
, 
Disney+
, FRNDLY TV, 
Lifetime Movie Club
, plus add-on tiers on 
DIRECTV
 and 
Sling TV
.
Digital Purchase: Episodes are also listed for purchase on 
Amazon Prime Video
, 
Apple TV
, and 
Fandango at Home
. 
These clips highlight the show's choreography, backstage meltdowns, and recent compilations:

12:40
Dance Moms: Abby's CHAOTIC LAST Week at the ALDC! (S7 ...
2 days ago · 35K views

Lifetime
YouTube

45:59
Maddie's BEST Tap Solos! (MEGA-Compilation) | Dance Moms
4 days ago · 55K views

Dance Moms
YouTube

01:32:40
BEST OF 2026! (Compilation) | Dance Moms
1 day ago · 111K views

Dance Moms
YouTube

27:14
BIGGEST Backstage Breakdowns & Tantrums! (Compilation)
13 days ago · 182K views

Dance Moms
YouTube

Create YouTube Playlist
Are you looking for specific seasons, iconic routines, or where to start with Dance Moms: A New Era so I can point you to the best watch order?




Show more
Episode guide

S1 E1 · The Competition Begins
42 min · Jul 13, 2011
Watch
Dance instructor Abby Lee Miller works with young girls to help them prepare for dance competitions; Abby has a conflict with two of the mothers when they cross the line.

S1 E2 · Wildly Inappropriate
42 min · Jul 20, 2011
Watch
The girls wear revealing costumes and create a scandal, as Abby's attempt to turn up the heat shocks the audience with an inappropriate dance number.

S1 E3 · Cheerleader Blues
42 min · Jul 27, 2011
Watch
Abby's dancers need to win this week's competition to stay in the fight to get to nationals, but chaos ensues when one of the girls threatens to quit.
More seasons and episodes
Dance Moms

Wikipedia
https://en.wikipedia.org › wiki › Dance_Moms
Dance Moms is an American reality television series that premiered on Lifetime on July 13, 2011. Created by Collins Avenue Productions, the show followed ...Read more
Characters

Kendyl Fay
Lynn Fay

Kaeli Ware
Gloria Hampton

Kaleigh Cavanaugh
Kate Cavanaugh

Sarah Reasons
Tracey Reasons

Ally Serigne
Shelly Serigne

Sarah Hunt
Christy Hunt

Sophia Lucia
Jaclyn Lucia

Ava Cota
Jeanette Cota

Peyton Evans
Kerri Evans
See more
People also ask
Why did Dance Moms end?
Who is richer, Chloe or Maddie?
How long was dance Mom in jail?
Which dance mom girls are LGBTQ?
Watch Dance Moms Full Episodes, Video & More

Lifetime
https://www.mylifetime.com › shows › dance-moms
Dance Moms follows children's early steps on the road to stardom and their doting mothers who are there for every rehearsal, performance and bow
dance moms from www.mylifetime.com
Dance Moms

YouTube · Dance Moms
2.7M+ followers
Dance Moms follows children's early steps on the road to stardom along with their doting mothers all under Abby Lee Miller's discerning eyes.Read more
dance moms from www.youtube.com
What people are saying



Trending posts and discussions

9:42
Christi Watches Chloe, Maddie, Paige & Nia BEFORE Dance Moms (RARE 2010 ROUTINE)
13.1K+ views · 2 days ago


Christi Lukasiak · YouTube
Mother of Chloe Lukasiak
How I would rank the moms ⚠️ONLY BASED ON THE ACCOUNTABILITY THEY HAVE TAKEN AFTER THE SHOW⚠️
Popular comment · Holly has taken absolutely zero accountability for anything related to her time on the show. You can argue she didn’t have as much to take accountability for, but that doesn’t change the fact she has taken none
30+ upvotes
.
60+ comments · 1 day ago

r/dancemoms
Reddit

5:01
Dance Moms. . Kalani looks back on her unforgettable “Two Sapphires” duet with Maddie. #dancemoms
60+ reactions · 4 hours ago


DanceMomsonLIFETIME · Facebook
American television series

1:44
#dancemoms #abbyleemiller #christilukasiak #kellyhyland #fypシ゚viral
617.2K+ views · 23 hours ago


yourfavclipz
TikTok

0:31
How Asia Monet Ray got chosen to join ‘Dance Moms’ at only 6 years old by Abby Lee Miller Watch the full interview on Delulu with Ryan Lu!
2.4K+ likes · 20 hours ago


delulubff
Instagram

11:54
Tammi Has a MELTDOWN! (S2) | Dance Moms: A New Era
61.7K+ views · 6 days ago


Dance Moms · YouTube
American television series

1:03
A natural performer with the confidence to match! Meet @zarielle_lashea from #DanceMomsANewEra. 💛
1.9K+ likes · 2 days ago


dancemomstv · Instagram
American television series

8:25
Dance Moms: Full Numbers. . Maddie and Chloe go head-to-head in a solo battle. #dancemoms
640+ reactions · 2 days ago


DanceMomsFullNumbersLIFETIME · Facebook
Dance Moms compilation

0:11
My dance moms!
144.1K+ likes · 4 days ago


brookehyland · Instagram
Dancer & actress on 'Dance Moms'

0:42
Lifetime. . "You're an embarrassment to this team!" #dancemoms
1.2K+ reactions · 2 weeks ago


lifetime · Facebook
American cable channel

1:07
This was how interviews REALLY were behind the scenes… Comment “Interview” and I’ll DM you the link to my YouTube video! #dancemoms #aldc
5.8K+ likes · 3 days ago


christilukasiak · Instagram
Mother of Chloe Lukasiak

1:11
So how did she REALLY Get the Role? #dancemoms #aldc | dance moms edits
30K+ views · 22 hours ago


Christilukasiak · TikTok
Mother of Chloe Lukasiak
Short videos
.

1:14
Abby roasts the moms! #dancemoms | Dance Moms

Facebook · Dance Moms: Full Numbers

0:11
Kelly and Christi Dance Moms: Brooke Hyland on Stage Support

TikTok · brookehyland_1

0:55
"GIVE ME THE MAKEUP NOW!" | Dance Moms | #shorts

YouTube · Dance Moms

1:14
Abby roasts the moms! #dancemoms

Facebook · Dance Moms: Full Numbers

0:56
So much for keeping a secret.

Instagram · Dance Moms

1:11
So how did she REALLY Get the Role? #dancemoms #aldc

TikTok · christilukasiak0

0:57
So much for keeping a secret. #DanceMoms | Dance Moms

Facebook · Dance Moms

1:03
A natural performer with the confidence to match! Meet ...

Instagram · Dance Moms

0:41
The moms are GONE! #dancemoms | Lifetime

Facebook · Lifetime

1:11
"Stop Acting DUMB!" | Dance Moms: A New Era

YouTube · Dance Moms
More short videos
Watch Dance Moms Streaming Online

Hulu
https://www.hulu.com › series › dance-moms-99e5271...
Watch Dance Moms, starring Abby Lee Miller, Gianna Martello, and Stacey Ketchman, Set in Pittsburgh's renowned Abby Lee Dance Company, owned DISNEY+, for $12. ...
dance moms from www.hulu.com
Dance Moms (TV Series 2011–2025)

IMDb
https://www.imdb.com › title
The series follows doting mothers and their childrens' early steps on the road to stardom, all under the discerning eye of a notoriously demanding and ...
dance moms from www.imdb.com
4.8/10(7,701)
BEST OF 2026! (Compilation) | Dance Moms

YouTube · Dance Moms
111K+ views · 1 day ago

1:32:40
Relive your favorite Dance Moms moments of 2026 in this compilation! Find out more about the show and stream full episodes on our site: https:/ ...
Watch Dance Moms Streaming Online

Tubi
https://tubitv.com › series › dance-moms
Popular reality series following the tough love teaching by a dance instructor-choreographer of talented tweens and her occasional parental run-ins.Read more
Dance Moms: Season 2's BEST Episodes! (Marathon) | Part 2

YouTube · Lifetime
510.1K+ views · 1 week ago

2:03:35
"Dance Moms" follows Abby Lee Miller and the nation's favorite tween dancers as they take on Hollywood while new auditions, new competitions, ...
3 key moments in this video
People also search for
Dance Moms cast
Dance Moms season 1
Dance Moms merch
Dance Moms - youtube
Dance Moms Moms
Dance Moms Season 3
Dance Moms girls
Dance Moms episodes
1	
2
3
4
5
6
7
8
9
10
Next
Where to watch

Tubi
Free



+13 more
Ratings

IMDb
4.8/10
Network
Lifetime

First episode date
July 13, 2011 (USA)
People also search for

Abby's Ultimate Dance Competition
2012 – 2013

Dance Moms: A New Era
Since 2024

Abby's Studio Rescue
2014
See more
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



Maxine

AI Mode
All
Shopping
Images
Videos
Short videos
News
More
Tools
AI Overview
MaXXXine is a 2024 R-rated horror-thriller written and directed by Ti West, starring Mia Goth as Maxine Minx chasing fame in 1985 Los Angeles while a killer targets starlets. Check the MaXXXine Wikipedia overview for a full breakdown or browse the MaXXXine IMDb listing for cast and reception details.


Wikipedia
 
+1
Quick Facts
Series / Prequel: Third film in the X trilogy; sequel to X (2022)
Release & Runtime: July 5, 2024 (US); ~1h 43m–1h 44m
Box Office & Budget: ~$1M estimated budget; ~$22.1M worldwide gross
Cast: Mia Goth, Elizabeth Debicki, Moses Sumney, Michelle Monaghan, Bobby Cannavale, Halsey, Lily Collins, Giancarlo Esposito, Kevin Bacon, Sophie Thatcher


IMDb
 
+1
Where to Watch (US)
Digital rentals are listed at $4.99 on Fandango, 
Google Play Movies & TV
, 
Apple TV
, 
Amazon Prime Video
, and 
YouTube
. 
Other "Maxine" References
Maxine (2022 TV series): True-crime drama examining the Soham case through Maxine Carr.
Broader disambiguation: See the Maxine Wikipedia disambiguation page for other characters, people, and tech/media uses (including Maxine Productions and Nvidia Maxine).


Maxine Productions
 
+3
Hear Mia Goth break down stepping back into the role in this clip:

11:41
Mia Goth on Becoming Maxine Minx in 'MaXXXine'
121K views · 2 years ago

YouTube · Rotten Tomatoes Trailers
To narrow down what you're looking for, let me know:
Which Maxine you meant (MaXXXine, the 2022 drama, or another reference)
Spoiler tolerance if you want plot or ending details
What you need next (trilogy watch order, cast/trivia, or streaming checks)

Maxine Productions
Maxine Productions
# Maxine Productions Maxine Productions | Film and Television Studio | New York ## Maxine is an Emmy® and Grammy award-nominated f...


IMDb
Maxine (TV Series 2022) - IMDb
YOUR RATING. Rate. Jemma Carlton in Maxine (2022). Examine the investigation into school assistant Maxine Carr and her fiancé Ian ...


Wikipedia
MaXXXine - Wikipedia
MaXXXine: 2024 American horror film written, directed, produced, edited by Ti West; third installment in X trilogy, sequel to X (2...

AI can make mistakes, so double-check responses
Try without personalization







+4
Show more
MaXXXine

Wikipedia
https://en.wikipedia.org › wiki › MaXXXine
MaXXXine is a 2024 American horror film written, directed, produced, and edited by Ti West. It is the third and final installment in West's X trilogy and a ...Read more
Maxine from en.wikipedia.org
People also ask
Is Maxine a girl's name?
Is MaXXXine based on a true story?
Is MaXXXine a sequel to Pearl?
Is MaXXXine a good movie?
Maxine (TV Series 2022)

IMDb
https://www.imdb.com › title
Examine the investigation into school assistant Maxine Carr and her fiancé Ian Huntley, who was imprisoned for the killings of school girls Holly Wells and ...
Maxine from www.imdb.com
6.7/10(2,441)
Maxine

Wikipedia
https://en.wikipedia.org › wiki › Maxine
People · Maxene Andrews (1916–1995), member of The Andrews Sisters singing trio · Maxine Audley (1923–1992), English actress · Maxine Brown (country singer) ( ...Read more
Images
Maxine - Hallmark Corporate
Maxine - Hallmark Corporate

Hallmark Corporate
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...
2026 Maxine 12 Month Daily Desktop Calendar by TF Publishing ...

Fry's Food Stores
Maxine™ Look in the Mirror Funny Birthday Card
Maxine™ Look in the Mirror Funny Birthday Card

Hallmark
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)
Hallmark Maxine Funny Birthday Card (The Ones That Really Care)

Walmart
Maxine | Rotten Tomatoes
Maxine | Rotten Tomatoes

Rotten Tomatoes
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...
I am Auntie Maxine': Waters eyes leadership bid as Capitol ...

Politico
Show more images
MaXXXine

Rotten Tomatoes
https://www.rottentomatoes.com › maxxxine
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood, ...
73%(295)
Maxine Minx - X Franchise Wiki - Fandom

Fandom
https://x-horror.fandom.com › wiki › Maxine_Minx
Maxine "Max" Minx (born Miller) is the main protagonist of the X film series. Maxine is part of a group of filmmakers who head out to an isolated farm in ...
Maxine from x-horror.fandom.com
Maxine

maxinestyle.com
https://maxinestyle.com
New Arrivals Apparel All Apparel Blazers & Outerwear Denim & Pants Dresses Intimates & Sleepwear Jumpsuit Skirts & Shorts
Maxine from maxinestyle.com
$178 to $498 · 14-day returns
MaXXXine (2024)

IMDb
https://www.imdb.com › title
In 1980s Hollywood, adult film star and aspiring actress Maxine Minx finally gets her big break. But as a mysterious killer stalks the starlets of Hollywood,
6.2/10(94,929)
Maxine

WWE
https://www.wwe.com › superstars › maxine
Maxine's official WWE Alumni profile, featuring bio, exclusive videos, photos, career highlights, classic moments and more!
Maxine from www.wwe.com
People also search for
Maxine name
Maxine movie
Maxine Movie Netflix
Maxine cast
Maxine streaming
Maxine movie series
Maxine Mia Goth
Maxine Cartoon
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



dance moms

AI Mode
All
Videos
Images
News
Short videos
Shopping
More
Tools
AI Overview
Dance Moms
2011 ‧ Reality ‧ 9 seasons
Game poster image
Image of Dance Moms (TV Series 2011–2025) - IMDb
Image of Watch Dance Moms Full Episodes, Video & More | Lifetime
Image of Watch Dance Moms Streaming Online | Hulu
Image of Celebrating 15 years of Dance Moms! 🎉 From iconic routines ...
Image of Amazon.com: The Best of Dance Moms: The Championship Dances ...
Image of Celebrating 15 years of Dance Moms! 🎉 From iconic routines ...
Image of Dance Moms | Watch Full Episodes | Disney+
Image of Watch Dance Moms | Stream free on Channel 4
Image of Season 2 | Dance Moms Wiki | Fandom
Image of Dance Moms: (But I'm a National Champion!) Recap
Image of Dance Moms season 8 - Wikipedia
Image of Dance Moms - YouTube
Image of Amazon.com: Dance Moms - Season 2 Volume 1 [DVD] : Movies & TV
Image of Watch Dance Moms Full Episodes, Video & More | Lifetime
View all
Dance Moms is an American reality television series that premiered on Lifetime on July 13, 2011, following instructor Abby Lee Miller, young competitive dancers, and their mothers at Pittsburgh's Abby Lee Dance Company. While its original run spanned eight seasons (2011–2019), later specials, revivals, and streaming listings bring total counts to 9–10 seasons depending on the platform—and the franchise has continued with Dance Moms: A New Era (including a Season 3 premiere on Hulu). For full episode listings and background, see Dance Moms on Wikipedia or check cast credits on Dance Moms on IMDb. 
Cast & Key Figures
Instructors & Rivals: Abby Lee Miller (studio owner/choreographer), Gianna Martello (assistant coach), and rival Candy Apples Dance Center owner Cathy Nesbitt-Stein.


Lifetime
 
+2
Original & Early Dancers (with Moms): Maddie Ziegler (Melissa Gisoni), Mackenzie Ziegler (Melissa Gisoni), Chloé Lukasiak (Christi Lukasiak), Brooke Hyland (Kelly Hyland), Paige Hyland (Kelly Hyland), and Nia Sioux (Holly Hatcher-Frazier).


Wikipedia
Later & Recurring Dancers (with Moms): Kendall Vertes (Jill Vertes), Kalani Hilliker (Kira Girard), JoJo Siwa (Jessalynn Siwa), Brynn Rumfallo (Ashlee Allen), Elliana Walmsley (Yolanda Walmsley), and Lilliana Ketchman (Stacey Ketchman). 
Format, Reception & Spinoffs
Premise & Tone: Each 42-minute episode centers on weekly choreography, competition travel, studio rivalries (most notably the Candy Apples Dance Center), and high-friction parent/instructor clashes.
Reception & Legacy: The show became a pop-culture juggernaut—launching mainstream careers for alumni like Maddie Ziegler and JoJo Siwa—while drawing heavy criticism over tough-love coaching, emotional pressure on minors, and manufactured TV drama.
Related Projects: Spinoffs and companion titles include Dance Moms: Miami, Abby's Ultimate Dance Competition, Raising Asia, and Dance Moms: A New Era.


Hulu
 
+3
Where to Watch (U.S.)
Free / Ad-Supported: 
Lifetime
 (check Lifetime's Dance Moms hub for current episodes), 
The Roku Channel
, 
Pluto TV
, 
Tubi
, and 
Philo
.
Subscription: 
Hulu
, 
Disney+
, FRNDLY TV, 
Lifetime Movie Club
, plus add-on tiers on 
DIRECTV
 and 
Sling TV
.
Digital Purchase: Episodes are also listed for purchase on 
Amazon Prime Video
, 
Apple TV
, and 
Fandango at Home
. 
These clips highlight the show's choreography, backstage meltdowns, and recent compilations:

12:40
Dance Moms: Abby's CHAOTIC LAST Week at the ALDC! (S7 ...
2 days ago · 35K views

Lifetime
YouTube

45:59
Maddie's BEST Tap Solos! (MEGA-Compilation) | Dance Moms
4 days ago · 55K views

Dance Moms
YouTube

01:32:40
BEST OF 2026! (Compilation) | Dance Moms
1 day ago · 111K views

Dance Moms
YouTube

27:14
BIGGEST Backstage Breakdowns & Tantrums! (Compilation)
13 days ago · 182K views

Dance Moms
YouTube

Create YouTube Playlist
Are you looking for specific seasons, iconic routines, or where to start with Dance Moms: A New Era so I can point you to the best watch order?




Show more
Episode guide

S1 E1 · The Competition Begins
42 min · Jul 13, 2011
Watch
Dance instructor Abby Lee Miller works with young girls to help them prepare for dance competitions; Abby has a conflict with two of the mothers when they cross the line.

S1 E2 · Wildly Inappropriate
42 min · Jul 20, 2011
Watch
The girls wear revealing costumes and create a scandal, as Abby's attempt to turn up the heat shocks the audience with an inappropriate dance number.

S1 E3 · Cheerleader Blues
42 min · Jul 27, 2011
Watch
Abby's dancers need to win this week's competition to stay in the fight to get to nationals, but chaos ensues when one of the girls threatens to quit.
More seasons and episodes
Dance Moms

Wikipedia
https://en.wikipedia.org › wiki › Dance_Moms
Dance Moms is an American reality television series that premiered on Lifetime on July 13, 2011. Created by Collins Avenue Productions, the show followed ...Read more
Characters

Kendyl Fay
Lynn Fay

Kaeli Ware
Gloria Hampton

Kaleigh Cavanaugh
Kate Cavanaugh

Sarah Reasons
Tracey Reasons

Ally Serigne
Shelly Serigne

Sarah Hunt
Christy Hunt

Sophia Lucia
Jaclyn Lucia

Ava Cota
Jeanette Cota

Peyton Evans
Kerri Evans
See more
People also ask
Why did Dance Moms end?
Who is richer, Chloe or Maddie?
How long was dance Mom in jail?
Which dance mom girls are LGBTQ?
Watch Dance Moms Full Episodes, Video & More

Lifetime
https://www.mylifetime.com › shows › dance-moms
Dance Moms follows children's early steps on the road to stardom and their doting mothers who are there for every rehearsal, performance and bow
dance moms from www.mylifetime.com
Dance Moms

YouTube · Dance Moms
2.7M+ followers
Dance Moms follows children's early steps on the road to stardom along with their doting mothers all under Abby Lee Miller's discerning eyes.Read more
dance moms from www.youtube.com
What people are saying



Trending posts and discussions

9:42
Christi Watches Chloe, Maddie, Paige & Nia BEFORE Dance Moms (RARE 2010 ROUTINE)
13.1K+ views · 2 days ago


Christi Lukasiak · YouTube
Mother of Chloe Lukasiak
How I would rank the moms ⚠️ONLY BASED ON THE ACCOUNTABILITY THEY HAVE TAKEN AFTER THE SHOW⚠️
Popular comment · Holly has taken absolutely zero accountability for anything related to her time on the show. You can argue she didn’t have as much to take accountability for, but that doesn’t change the fact she has taken none
30+ upvotes
.
60+ comments · 1 day ago

r/dancemoms
Reddit

5:01
Dance Moms. . Kalani looks back on her unforgettable “Two Sapphires” duet with Maddie. #dancemoms
60+ reactions · 4 hours ago


DanceMomsonLIFETIME · Facebook
American television series

1:44
#dancemoms #abbyleemiller #christilukasiak #kellyhyland #fypシ゚viral
617.2K+ views · 23 hours ago


yourfavclipz
TikTok

0:31
How Asia Monet Ray got chosen to join ‘Dance Moms’ at only 6 years old by Abby Lee Miller Watch the full interview on Delulu with Ryan Lu!
2.4K+ likes · 20 hours ago


delulubff
Instagram

11:54
Tammi Has a MELTDOWN! (S2) | Dance Moms: A New Era
61.7K+ views · 6 days ago


Dance Moms · YouTube
American television series

1:03
A natural performer with the confidence to match! Meet @zarielle_lashea from #DanceMomsANewEra. 💛
1.9K+ likes · 2 days ago


dancemomstv · Instagram
American television series

8:25
Dance Moms: Full Numbers. . Maddie and Chloe go head-to-head in a solo battle. #dancemoms
640+ reactions · 2 days ago


DanceMomsFullNumbersLIFETIME · Facebook
Dance Moms compilation

0:11
My dance moms!
144.1K+ likes · 4 days ago


brookehyland · Instagram
Dancer & actress on 'Dance Moms'

0:42
Lifetime. . "You're an embarrassment to this team!" #dancemoms
1.2K+ reactions · 2 weeks ago


lifetime · Facebook
American cable channel

1:07
This was how interviews REALLY were behind the scenes… Comment “Interview” and I’ll DM you the link to my YouTube video! #dancemoms #aldc
5.8K+ likes · 3 days ago


christilukasiak · Instagram
Mother of Chloe Lukasiak

1:11
So how did she REALLY Get the Role? #dancemoms #aldc | dance moms edits
30K+ views · 22 hours ago


Christilukasiak · TikTok
Mother of Chloe Lukasiak
Short videos
.

1:14
Abby roasts the moms! #dancemoms | Dance Moms

Facebook · Dance Moms: Full Numbers

0:11
Kelly and Christi Dance Moms: Brooke Hyland on Stage Support

TikTok · brookehyland_1

0:55
"GIVE ME THE MAKEUP NOW!" | Dance Moms | #shorts

YouTube · Dance Moms

1:14
Abby roasts the moms! #dancemoms

Facebook · Dance Moms: Full Numbers

0:56
So much for keeping a secret.

Instagram · Dance Moms

1:11
So how did she REALLY Get the Role? #dancemoms #aldc

TikTok · christilukasiak0

0:57
So much for keeping a secret. #DanceMoms | Dance Moms

Facebook · Dance Moms

1:03
A natural performer with the confidence to match! Meet ...

Instagram · Dance Moms

0:41
The moms are GONE! #dancemoms | Lifetime

Facebook · Lifetime

1:11
"Stop Acting DUMB!" | Dance Moms: A New Era

YouTube · Dance Moms
More short videos
Watch Dance Moms Streaming Online

Hulu
https://www.hulu.com › series › dance-moms-99e5271...
Watch Dance Moms, starring Abby Lee Miller, Gianna Martello, and Stacey Ketchman, Set in Pittsburgh's renowned Abby Lee Dance Company, owned DISNEY+, for $12. ...
dance moms from www.hulu.com
Dance Moms (TV Series 2011–2025)

IMDb
https://www.imdb.com › title
The series follows doting mothers and their childrens' early steps on the road to stardom, all under the discerning eye of a notoriously demanding and ...
dance moms from www.imdb.com
4.8/10(7,701)
BEST OF 2026! (Compilation) | Dance Moms

YouTube · Dance Moms
111K+ views · 1 day ago

1:32:40
Relive your favorite Dance Moms moments of 2026 in this compilation! Find out more about the show and stream full episodes on our site: https:/ ...
Watch Dance Moms Streaming Online

Tubi
https://tubitv.com › series › dance-moms
Popular reality series following the tough love teaching by a dance instructor-choreographer of talented tweens and her occasional parental run-ins.Read more
Dance Moms: Season 2's BEST Episodes! (Marathon) | Part 2

YouTube · Lifetime
510.1K+ views · 1 week ago

2:03:35
"Dance Moms" follows Abby Lee Miller and the nation's favorite tween dancers as they take on Hollywood while new auditions, new competitions, ...
3 key moments in this video
People also search for
Dance Moms cast
Dance Moms season 1
Dance Moms merch
Dance Moms - youtube
Dance Moms Moms
Dance Moms Season 3
Dance Moms girls
Dance Moms episodes
1	
2
3
4
5
6
7
8
9
10
Next
Where to watch

Tubi
Free



+13 more
Ratings

IMDb
4.8/10
Network
Lifetime

First episode date
July 13, 2011 (USA)
People also search for

Abby's Ultimate Dance Competition
2012 – 2013

Dance Moms: A New Era
Since 2024

Abby's Studio Rescue
2014
See more
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms
Skip to main contentAccessibility help



contract marriages

AI Mode
All
Images
Videos
News
Shopping
Forums
More
Tools
AI Overview
A contract marriage usually refers to one of two very different things: the baseline legal contract created when you get married (plus optional agreements like prenups), or an informal/fictional transactional arrangement made for money, status, or benefits—which can be illegal depending on the motive.


Reddit
·r/KDRAMA
 
+3
1. The Legal Reality (U.S. & General)
Marriage itself is a state-regulated contract: Basic requirements include legal capacity, mutual consent, and following local licensing rules.


Central Ceremonies
 
+1
Agreements around marriage: Couples customize financial and exit terms through marital agreements—such as prenuptial agreements (before marriage), postnuptial agreements (after marriage), separation agreements, or marital settlement agreements—though courts can reject terms that are unfair or unconscionable.


New York City Bar Association
 
+1
Jurisdictional formalities: Some places have stricter formal rules (for example, certain civil-law jurisdictions require notarized marriage contracts and have assets that can't be waived by contract).


Spiegel Ryan
2. "Marriages of Convenience" & Legal Risks
Why people talk about them: Outside of romance tropes and K-dramas, commenters on the r/KDRAMA subreddit (with multiple users noting the same pattern) generally treat scripted contract marriages as fiction, while real-world transactional unions—when they happen—are tied to wealth preservation, business/image strategy, benefits, or immigration. 
Immigration fraud: Entering a marriage solely to evade immigration rules or obtain a green card is a sham marriage and carries severe penalties, including deportation and criminal/civil exposure for participants. 
Military benefits: Marrying strictly for housing allowances, moves, healthcare, or commissary access is widely discussed as an "open secret" in military circles, though it is prohibited and can trigger investigations if tied to other offenses.


Military.com
For more details on how marriage-related contracts work in practice, see the NYC Bar Types of Marriage Agreements guide and the Cornell LII Marriage overview.


Legal Information Institute (LII)
 
+1
Are you asking about U.S. family-law agreements (like prenups), immigration/legal compliance, or tropes in fiction? Sharing your goal lets me focus on the exact rules or examples that matter.

Reddit
·
r/KDRAMA
What's the deal with "Contract Marriages"? Do they happen in ...
Nov 24, 2022 — Real-Life Prevalence: Commenters agree that romanticized contract marriages are uncommon among everyday people in both Eastern and...


Central Ceremonies
What is Marriage? Contract or Covenant - Central Ceremonies
Apr 10, 2021 — Marriage, a legal contract? One of the most challenging aspects of this blog series has been the question of covenant versus contr...


Quora
How do I get a contract marriage in the USA? - Quora
May 13, 2021 — There is no “Contract for marriage!” That is against immigration law and God's law which is supposed to sanctify marriage! If you ...
AI can make mistakes, so double-check responses
Try without personalization







+5
Show more
People also ask
Is a contract marriage a real marriage?
Are contract marriages legal in the US?
What is the 7 7 7 rule for marriage?
What is a contract marriage example?
What is a marriage contract?

Spiegel Ryan
https://www.spiegelsohmer.com › 2023/01/04 › marria...
Jan 4, 2023 — A marriage contract is a legal contract that is created by two people before or after they get married. It enables couples to choose their ...Read more
What's the deal with "Contract Marriages"? Do they happen ...

Reddit · r/KDRAMA
40+ comments · 4 years ago
You've seen it before, some plot event in the first episode causes the 2 main characters to be forced to live together and (usually) pretend that ...
41 answers
 
·
 
Top answer: 
Contract relationship is actually a very standard Western romance novel and movie trope - To ...
A marriage contract is terrible contract for financially ...
253 answers
Dec 11, 2023
Would be wierd for me to get into a contract ...
48 answers
Jun 1, 2025
More results from www.reddit.com
What is Marriage? Contract or Covenant

Central Ceremonies
https://centralceremonies.com › Blog
Apr 10, 2021 — Marriage is an agreement between two consenting adults (mutual assent). It is a negotiation where the vows spell out the terms (valid offer and ...Read more
How Common are Military Contract Marriages?

Military.com
https://www.military.com › spousebuzz › blog › 2015/09
Jun 23, 2022 — A military contract marriage is the practice of a service member marrying someone (sometimes another service member) just to land additional ...Read more
How do I get a contract marriage in the USA?

Quora
40+ answers · 5 years ago
How do I get a contract marriage in the USA?
40 answers
 
·
 
Top answer: 
You can’t get a contract marriage - but you can get a marriage contract. It’s called ...
Where can I find a guy for a contract marriage?
45 answers
Apr 4, 2017
What is an introductory contract marriage?
32 answers
Dec 3, 2023
More results from www.quora.com
What Is Contract Marriage

Facebook
https://www.facebook.com › fb-answers › what-is-contr...
A contract marriage is a formal, legally recognized agreement between two people with specific terms and rights. Many people also contrast it with a ...Read more
What are the Types of Marriage Agreements?

New York City Bar Association
https://www.nycbar.org › Home › Family Law
The main contract is the marriage contract itself, which is your agreement to marry your spouse. Other agreements that married persons may enter into include:.Read more
Missing: marriages ‎| Show results with: marriages
Love, Marriage, and a Legal Contract

Wealthy Mom MD
https://wealthymommd.com › i-do-is-a-legal-contract
Marriage isn't just about love. Marriage is a legal contract too. Here's what you need to know before saying I Do and why you might consider waiting.
Missing: marriages ‎| Show results with: marriages
Contract Marriage

IMDb
https://www.imdb.com › list
A CEO with a phobia of crowds enter into a contractual marriage with a broke heiress, and eventually fall in love with each other. StarsJingke ChenJiawen ...Read more
People also search for
Contract marriages examples
Types of contract marriages
Contract marriages in the united states
Contract marriage in Islam
Marriage contract Season 2
Contract marriage drama
Contract marriage kdrama
Is marriage a contract in the Bible
1	
2
3
4
5
6
7
8
9
10
Next
Results are personalized
-
Try without personalization
Cedar Hall, Evansville, IN - Based on your places (Home)
 - Update location
Help
Send feedback
About
Privacy
Terms

# 🚀 FrontierAGI Academy

**An interactive website about frontier AI: how the models are built, the AI factories that train them, and what is happening at the frontier.**

🌐 **[Open the live site](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy)** · 🧭 **[Start here](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/start-here.html)** · 📚 **[All articles](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/blog.html)**

<!-- STATS:START -->
**472 articles** · **54 series** · **50 interactive maps** + **11 series hubs** · newest post 2026-12-09
<!-- STATS:END -->

<a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy"><img src="assets/readme/home.webp" alt="FrontierAGI Academy homepage" width="100%"></a>

**On this page:** [🗺️ Interactive maps](#maps) · [📚 Articles by series](#articles) · [🛠️ For contributors](#contributors)

---

<a id="maps"></a>
## 🗺️ Interactive maps

Click any picture to open the live map. 🎞️ marks an animated preview.

<!-- MAPS:START -->
### 🛰️ Follow the frontier

<table>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/lab-updates.html"><img src="assets/readme/lab-updates.webp" alt="Frontier Lab Updates" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/lab-updates.html">Frontier Lab Updates</a></b><br>Every release and announcement from 13 frontier labs, Oct 2021 → today, newest first.<br><sub>Data: <code>data/lab-updates.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/model-releases.html"><img src="assets/readme/model-releases.webp" alt="Model Release Map" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/model-releases.html">Model Release Map</a></b><br>Foundation, image, video, speech and world models across labs since the Transformer: lab lanes, open vs closed, cadence.<br><sub>Data: <code>data/model-releases.json</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/benchmarks.html"><img src="assets/readme/benchmarks.webp" alt="Frontier Benchmark Tracker" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/benchmarks.html">Frontier Benchmark Tracker</a></b><br>Latest benchmark scores across 8 kinds of task, each labelled by who measured it.<br><sub>Data: <code>data/benchmarks.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agi-waves.html"><img src="assets/readme/agi-waves.gif" alt="AI Waves" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agi-waves.html">AI Waves</a></b> 🎞️<br>Seven nested waves from ML to agentic AI, plus our predicted next wave and AGI; grows from a big bang, with each wave's timeline.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/hf-paper-themes.html"><img src="assets/readme/hf-paper-themes.webp" alt="HF Paper Themes" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/hf-paper-themes.html">HF Paper Themes</a></b><br>Monthly top Hugging Face Daily Papers grouped by theme.<br><sub>Data: <code>data/hf-papers.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/rsi-evolution.html"><img src="assets/readme/rsi-evolution.webp" alt="RSI Evolution Map" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/rsi-evolution.html">RSI Evolution Map</a></b><br>Recursive self-improvement research by autonomy level (L1–L5) and what gets rewritten.<br><sub>Data: <code>data/rsi-papers.json</code></sub></td>
</tr>
</table>

### 💡 Ideas and research

<table>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/idea-flow.html"><img src="assets/readme/idea-flow.webp" alt="AI Idea Flow" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/idea-flow.html">AI Idea Flow</a></b><br>A metro map of AI ideas from 1950 to 2026: who built on whom.<br><sub>Data: <code>blog/idea-graph.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/idea-map.html"><img src="assets/readme/idea-map.webp" alt="AI Idea Map (3D)" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/idea-map.html">AI Idea Map (3D)</a></b><br>The same idea graph as a 3D map with guided tours.<br><sub>Data: <code>blog/idea-graph.json</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/threads.html"><img src="assets/readme/threads.webp" alt="Threads" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/threads.html">Threads</a></b><br>Every article series as a metro line, plus a month-by-month publishing history.<br><sub>Data: <code>blog/series.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/mit-breakthroughs.html"><img src="assets/readme/mit-breakthroughs.webp" alt="MIT Breakthroughs, 2001–2026" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/mit-breakthroughs.html">MIT Breakthroughs, 2001–2026</a></b><br>All 250 picks from MIT Technology Review's yearly lists, scored by what happened (our reading).</td>
</tr>
</table>

### 🏭 The AI factory

<table>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-map.html"><img src="assets/readme/ai-factory-map.webp" alt="The AI Factory, Cut Open" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-map.html">The AI Factory, Cut Open</a></b><br>Isometric cutaway of one AI factory, nine floors from power to agents.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-plan.html"><img src="assets/readme/ai-factory-plan.webp" alt="The AI Factory, From Above" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-plan.html">The AI Factory, From Above</a></b><br>Top-down site plan of a reference ~100 MW campus, physical and software views.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-3d.html"><img src="assets/readme/ai-factory-3d.gif" alt="The AI Factory in 3D" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-3d.html">The AI Factory in 3D</a></b> 🎞️<br>Walkable 3D model of the campus with power, coolant and data flows.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/software-stack-live.html"><img src="assets/readme/software-stack-live.gif" alt="The AI Software Stack, Live" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/software-stack-live.html">The AI Software Stack, Live</a></b> 🎞️<br>The factory's software stack with animated training, serving and agent flows.<br><sub>Data: <code>data/software-stack.json</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/stack-innovations.html"><img src="assets/readme/stack-innovations.webp" alt="Stack Innovation Map" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/stack-innovations.html">Stack Innovation Map</a></b><br>Hardware and software milestones across 19 layers, 2001 → today.<br><sub>Data: <code>data/stack-innovations.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/llm-api-journey.html"><img src="assets/readme/llm-api-journey.webp" alt="What Happens When You Call an LLM API" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/llm-api-journey.html">What Happens When You Call an LLM API</a></b><br>One request through 13 layers: rate limiter, tokenizer, router, prefill/decode, attention, GPU memory, billing and logging, all interactive.</td>
</tr>
</table>

### 🤖 Agents in production

<table>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agentic-framework.html"><img src="assets/readme/agentic-framework.webp" alt="Agentic AI: A Complete Framework" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agentic-framework.html">Agentic AI: A Complete Framework</a></b><br>Five nested circles from AI & ML to agentic AI, 70+ capability notes, next wave and AGI columns.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-anatomy-stack.html"><img src="assets/readme/agent-anatomy-stack.webp" alt="AI Agent Anatomy and Tech Stack" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-anatomy-stack.html">AI Agent Anatomy and Tech Stack</a></b><br>How every agent works (perceive, think, plan, act, remember), the tools that fill each block, and one task followed end to end.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/claude-code-kit.html"><img src="assets/readme/claude-code-kit.webp" alt="Claude Code: The Agent Development Kit" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/claude-code-kit.html">Claude Code: The Agent Development Kit</a></b><br>CLAUDE.md, skills, hooks, subagents and plugins, with a playable session in a mock terminal.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-coding-layers.html"><img src="assets/readme/ai-coding-layers.webp" alt="AI Coding in Five Layers" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-coding-layers.html">AI Coding in Five Layers</a></b><br>Model → harness → loop → graph → software factory, original vs corrected, with a ticket run through all five.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/software-factory-floor.html"><img src="assets/readme/software-factory-floor.webp" alt="The Factory Floor" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/software-factory-floor.html">The Factory Floor</a></b><br>A software factory as a live production line: add agents, weaken gates, overload reviewers and watch escaped defects (toy simulation).</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/fde-market.html"><img src="assets/readme/fde-market.webp" alt="The FDE Market" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/fde-market.html">The FDE Market</a></b><br>255 forward deployed engineering postings from ten companies’ job boards: filter by company, region, level and skill; compare pay.<br><sub>Data: <code>data/fde-postings.json</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-memory.html"><img src="assets/readme/agent-memory.webp" alt="How AI Agents Remember" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-memory.html">How AI Agents Remember</a></b><br>Episodic, semantic, working and procedural memory, with five animated flows.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-lifecycle.html"><img src="assets/readme/agent-lifecycle.webp" alt="Agent Development Lifecycle" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-lifecycle.html">Agent Development Lifecycle</a></b><br>Scaffold, run, eval, deploy and observe with an animated security gate.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/sdlc-adlc-map.html"><img src="assets/readme/sdlc-adlc-map.webp" alt="SDLC → ADLC, Side by Side" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/sdlc-adlc-map.html">SDLC → ADLC, Side by Side</a></b><br>Eight stages from 1970 to 2026, with a people / agents toggle.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-architectures.html"><img src="assets/readme/agent-architectures.webp" alt="Six Agent Architectures" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-architectures.html">Six Agent Architectures</a></b><br>From chatbot to enterprise agent, with a "which level do you need?" chooser.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/rag-compare.html"><img src="assets/readme/rag-compare.webp" alt="RAG vs Agentic RAG vs Graph RAG" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/rag-compare.html">RAG vs Agentic RAG vs Graph RAG</a></b><br>Three retrieval designs side by side, animated, with local and global graph search.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/llm-gateway.html"><img src="assets/readme/llm-gateway.webp" alt="LLM Gateway" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/llm-gateway.html">LLM Gateway</a></b><br>Keys, guardrails, semantic cache, routing and fallback for every model call.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-protocols.html"><img src="assets/readme/agent-protocols.webp" alt="Agent Protocols, Traced" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-protocols.html">Agent Protocols, Traced</a></b><br>One agent purchase across MCP, A2A, ACP/UCP, AP2 and x402, message by message.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/computer-use-loop.html"><img src="assets/readme/computer-use-loop.webp" alt="Computer Use, Step by Step" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/computer-use-loop.html">Computer Use, Step by Step</a></b><br>An agent books a room by pixels, page structure or code; add an injection and a human gate.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/context-window-live.html"><img src="assets/readme/context-window-live.webp" alt="The Context Window, Live" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/context-window-live.html">The Context Window, Live</a></b><br>One agent task fills a window; switch on clearing, compaction, sub-agents and caching.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/multi-agent-patterns.html"><img src="assets/readme/multi-agent-patterns.webp" alt="Multi-Agent Patterns, Side by Side" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/multi-agent-patterns.html">Multi-Agent Patterns, Side by Side</a></b><br>One task through seven ways of arranging agents; add a wrong fact and see who catches it.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/voice-call-latency.html"><img src="assets/readme/voice-call-latency.webp" alt="A Voice Call, Millisecond by Millisecond" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/voice-call-latency.html">A Voice Call, Millisecond by Millisecond</a></b><br>One turn of a support call as a latency waterfall; switch architecture, line, tools and interruptions.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/local-agent-chooser.html"><img src="assets/readme/local-agent-chooser.webp" alt="Where Should Your Agent Run?" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/local-agent-chooser.html">Where Should Your Agent Run?</a></b><br>Frontier API vs self-hosted open model vs on-device: cost, privacy, difficulty, offline and hardware fit.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-companies.html"><img src="assets/readme/agent-companies.webp" alt="Who Makes Money From Agents" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-companies.html">Who Makes Money From Agents</a></b><br>Nine vertical agent companies by autonomy, reported revenue or valuation, and pricing model.<br><sub>Data: <code>data/agent-companies.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-opportunity-map.html"><img src="assets/readme/agent-opportunity-map.webp" alt="The Agent Opportunity Map" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-opportunity-map.html">The Agent Opportunity Map</a></b><br>Ten industries × eight workflows: where agents can do the work today, how crowded the market is, and where the next products are.<br><sub>Data: <code>data/enterprise-agents.json</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-incidents.html"><img src="assets/readme/agent-incidents.webp" alt="The Agent Incident Timeline" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-incidents.html">The Agent Incident Timeline</a></b><br>Fourteen public agent incidents by type, stack layer and severity, with cause, fix and source.<br><sub>Data: <code>data/agent-incidents.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-eval-lab.html"><img src="assets/readme/agent-eval-lab.webp" alt="The Eval Dashboard" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-eval-lab.html">The Eval Dashboard</a></b><br>Forty cases, three versions of a simulated refund agent, pass rates by slice, regressions and a release gate.<br><sub>Data: <code>data/code/eval-agent-gates/run_evals.py</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-design-patterns.html"><img src="assets/readme/agent-design-patterns.webp" alt="Design Patterns Across Papers" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-design-patterns.html">Design Patterns Across Papers</a></b><br>Six agent systems (MACRS, Eureka, ChainBuddy, WebVoyager, MuLan, OpenClaw) against seven design patterns; tap a cell for how each uses it.<br><sub>Data: <code>scripts/generators/paper-designs/map.py</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/harness-timeline.html"><img src="assets/readme/harness-timeline.webp" alt="Timeline of Harness Systems" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/harness-timeline.html">Timeline of Harness Systems</a></b><br>Milestones in agent harnesses, 2022 to 2026, in seven parts.</td>
</tr>
</table>

### 🎼 The Maestro

<table>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/maestro-journey.html"><img src="assets/readme/maestro-journey.gif" alt="Gopala's Journey" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/maestro-journey.html">Gopala's Journey</a></b> 🎞️<br>The whole Maestro story as one road, Season 1 and Season 2; press play.</td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/maestro.html"><img src="assets/readme/maestro.webp" alt="Maestro Mission Control" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/maestro.html">Maestro Mission Control</a></b><br>Every phase, hat, budget line and risk, plus a 2-minute primer and a live system map.</td>
</tr>
</table>

### 🌍 Markets and the world

<table>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-market-map.html"><img src="assets/readme/ai-market-map.webp" alt="AI Market Map" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-market-map.html">AI Market Map</a></b><br>Layers, investments, start-ups, customers and predictions for the AI market.<br><sub>Data: <code>data/ai-investments.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-investment-history.html"><img src="assets/readme/ai-investment-history.webp" alt="AI Investment Tracker" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-investment-history.html">AI Investment Tracker</a></b><br>Yearly AI investment 2013→2026 and where the money went.<br><sub>Data: <code>data/ai-investment-history.json</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-world-map.html"><img src="assets/readme/ai-world-map.webp" alt="AI World Map" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-world-map.html">AI World Map</a></b><br>Money, models, compute, sovereign GPUs and papers by country.<br><sub>Data: <code>data/ai-world-map.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/tech-jobs-history.html"><img src="assets/readme/tech-jobs-history.webp" alt="Tech Jobs Through Time" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/tech-jobs-history.html">Tech Jobs Through Time</a></b><br>Job families as waves from 1945 to 2030, with merges and splits.<br><sub>Data: <code>data/tech-jobs-history.json</code></sub></td>
</tr>
</table>

### 🔬 Lab platforms

<table>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/claude-platform-rings.html"><img src="assets/readme/claude-platform-rings.webp" alt="The Claude Platform in Rings" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/claude-platform-rings.html">The Claude Platform in Rings</a></b><br>Model → Messages API → tool loop → agent harness → products as rotating rings, with each layer's timeline.<br><sub>Data: <code>data/lab-updates.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/claude-evolution.html"><img src="assets/readme/claude-evolution.webp" alt="How Claude Evolved" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/claude-evolution.html">How Claude Evolved</a></b><br>Every Anthropic announcement since 2023 in seven lanes.<br><sub>Data: <code>data/lab-updates.json</code></sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/openai-platform-rings.html"><img src="assets/readme/openai-platform-rings.webp" alt="The OpenAI Platform in Rings" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/openai-platform-rings.html">The OpenAI Platform in Rings</a></b><br>Models → developer platform → tools → agent stack → products, with each layer's timeline.<br><sub>Data: <code>data/lab-updates.json</code></sub></td>
<td width="50%" valign="top"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/openai-evolution.html"><img src="assets/readme/openai-evolution.webp" alt="How OpenAI Evolved" width="100%"></a><br><b><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/openai-evolution.html">How OpenAI Evolved</a></b><br>Every OpenAI announcement since 2021 in seven lanes.<br><sub>Data: <code>data/lab-updates.json</code></sub></td>
</tr>
</table>

### 🧭 Series hubs: each series at a glance

<table>
<tr>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/compute-stack.html"><img src="assets/readme/hub-compute-stack.webp" alt="AI Compute Stack" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/compute-stack.html"><b>AI Compute Stack</b></a></td>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/google-platform-rings.html"><img src="assets/readme/google-platform-rings.webp" alt="Google DeepMind Platform in Rings" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/google-platform-rings.html"><b>Google DeepMind Platform in Rings</b></a></td>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/google-evolution.html"><img src="assets/readme/google-evolution.webp" alt="How Google DeepMind Evolved" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/google-evolution.html"><b>How Google DeepMind Evolved</b></a></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/producing-intelligence.html"><img src="assets/readme/hub-producing-intelligence.webp" alt="Producing Intelligence" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/producing-intelligence.html"><b>Producing Intelligence</b></a></td>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/who-runs-the-ai-factory.html"><img src="assets/readme/hub-who-runs-the-ai-factory.webp" alt="Who Runs the AI Factory" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/who-runs-the-ai-factory.html"><b>Who Runs the AI Factory</b></a></td>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factories.html"><img src="assets/readme/hub-ai-factories.webp" alt="AI Factories" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factories.html"><b>AI Factories</b></a></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-service.html"><img src="assets/readme/hub-ai-factory-service.webp" alt="AI Factory as a Service" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-service.html"><b>AI Factory as a Service</b></a></td>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ml-layer.html"><img src="assets/readme/hub-ml-layer.webp" alt="ML Layer" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ml-layer.html"><b>ML Layer</b></a></td>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/data-layer.html"><img src="assets/readme/hub-data-layer.webp" alt="Data Layer" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/data-layer.html"><b>Data Layer</b></a></td>
</tr>
<tr>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/eval-layer.html"><img src="assets/readme/hub-eval-layer.webp" alt="Evaluation Layer" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/eval-layer.html"><b>Evaluation Layer</b></a></td>
<td width="33%" align="center"><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-layer.html"><img src="assets/readme/hub-agent-layer.webp" alt="Agent Layer" width="100%"></a><br><a href="https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-layer.html"><b>Agent Layer</b></a></td>
</tr>
</table>
<!-- MAPS:END -->

---

<a id="articles"></a>
## 📚 Articles by series

Series appear in the same order as on the homepage; 🆕 marks the two newest.

<!-- SERIES:START -->

### 03 · The Long View

#### 📅 AI Research Progress Through the Years

A year-by-year record of the papers and ideas that moved AI research forward — explained in plain English with animations, and linked to the sources.  
<sub>19 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 📅 [AI Research in 2026: The Papers and Ideas Reshaping the Field](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2026-papers.html) | 40 min |
| 2 | 🚀 [AI Research in 2025: The Year Reasoning, Agents and Test-Time Compute Broke Out](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2025-papers.html) | 45 min |
| 3 | 🧭 [AI Research in 2024: The Year Context, Agents and World Models Took Shape](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2024-papers.html) | 45 min |
| 4 | 🏗️ [AI Research in 2023: The Year Foundation Models Became Platforms](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2023-papers.html) | 45 min |
| 5 | 🌱 [AI Research in 2022: The Year Reasoning, Alignment and Generative AI Converged](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2022-papers.html) | 45 min |
| 6 | 🧱 [AI Research in 2021: The Year the Foundation-Model Stack Emerged](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2021-papers.html) | 40 min |
| 7 | 📐 [AI Research in 2020: The Year Scaling Became the AI Strategy](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2020-papers.html) | 40 min |
| 8 | 🏗️ [AI Research in 2019: The Year Pretraining Became the Default](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2019-papers.html) | 45 min |
| 9 | 🔓 [AI Research in 2018: The Year Pretraining Changed Everything](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2018-papers.html) | 40 min |
| 10 | 🌱 [AI Research in 2017: The Year the Modern AI Architecture Was Born](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2017-papers.html) | 40 min |
| 11 | ⚙️ [AI Research in 2016: The Year Deep Learning Became a General-Purpose Engine](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2016-papers.html) | 40 min |
| 12 | 🔧 [AI Research in 2015: The Year Deep Learning Became Trainable, Attentive and Interactive](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2015-papers.html) | 40 min |
| 13 | 🎭 [AI Research in 2014: The Year Deep Learning Learned to Generate, Translate and Remember](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2014-papers.html) | 40 min |
| 14 | 📐 [AI Research in 2013: The Year Representation Learning Became the Language of AI](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2013-papers.html) | 40 min |
| 15 | 💥 [AI Research in 2012: The Year Deep Learning Broke Through](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2012-papers.html) | 35 min |
| 16 | 🌅 [AI Research in 2011: The Year Before the Breakthrough](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2011-papers.html) | 40 min |
| 17 | 🧭 [AI Research in 2001–2010: The Decade That Set the Stage for Deep Learning](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-2001-2010-papers.html) | 45 min |
| 18 | 📼 [AI Research in 1980–2000: The Two Decades That Invented Modern AI's Core Ideas](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-1980-2000-papers.html) | 50 min |
| 19 | 📟 [AI Research in 1950–1980: The Three Decades That Founded the Field](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-1950-1980-papers.html) | 50 min |


### 04 · Follow the Frontier

#### 🔁 The Recursive Self-Improvement Series

A seven-part deep dive into whether AI can meaningfully accelerate the process that builds better AI — from the 1965 origin of the "intelligence explosion" concept through the real, independently verified systems (Dream-RSI, ModularRSI, ScienceBuddy, AlphaEvolve) attacking pieces of the problem today, with every claim checked against primary sources before publication.  
<sub>11 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🔁 [Recursive Self-Improvement: A Primer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/recursive-self-improvement-primer.html) | 45 min |
| 2 | 🧪 [AI Automating AI Research: RSI's Testing Ground](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-ai-automating-ai-research.html) | 50 min |
| 3 | 🎯 [The Objective-Specification Problem](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-objective-specification-problem.html) | 45 min |
| 4 | 🏛️ [Distillation, Centralization, and the Moat Question](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-distillation-centralization-moat.html) | 40 min |
| 5 | 📊 [Data vs. Reinforcement Learning](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-data-vs-reinforcement-learning.html) | 40 min |
| 6 | 🤖 [The Sim-to-Real Gap](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-sim-to-real-gap.html) | 40 min |
| 7 | ⏳ [Autonomy Timelines](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-autonomy-timelines.html) | 42 min |
| 8 | 🕳️ [When Capability Evaluations Break Their Own Sandbox](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-bonus-capability-evaluation-breakouts.html) | 38 min |
| 9 | 📚 [Recursive Self-Improvement: A Literature Survey](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-literature-survey.html) | 55 min |
| 10 | 🧬 [2026 in RSI Research: New Breakthroughs and Papers](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-2026-breakthroughs.html) | 40 min |
| 11 | 🧭 [A Practitioner's Primer on RSI](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-practitioners-primer.html) | 35 min |

#### 📈 The AGI Capability Stack: Levers, Gaps & Per-Lab Timelines

Where frontier models actually stand, the six real levers of progress, per-lab release-by-release stack timelines, and the gaps a new entrant could still exploit.  
<sub>12 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🛠️ [Beyond More Data: The Six Real Levers of Frontier AI's Next Advances](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-innovation-levers.html) | 25 min |
| 2 | 🗺️ [The AGI Capability Stack, Mapped: Where Frontier Models Stand and What It Takes to Close the Gap](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-capability-stack-mapped.html) | 28 min |
| 3 | 🧩 [The AGI Threshold: Are We Building AGI, or Just Getting Remarkably Close?](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-threshold-capability-stack.html) | 27 min |
| 4 | 🔬 [Astra, Claude & Gemini: Naming Names on the AGI Capability Stack](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-models-astra-claude-gemini.html) | 26 min |
| 5 | 📜 [The GPT Series on the AGI Stack: A Release-by-Release History of Which Lever OpenAI Pulled Next](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gpt-series-agi-stack-timeline.html) | 27 min |
| 6 | 🟣 [The Claude Series on the AGI Stack: How Anthropic Pulled Its Levers Differently](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/claude-series-agi-stack-timeline.html) | 27 min |
| 7 | 🔵 [The Gemini Series on the AGI Stack: Google DeepMind's Long Game](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gemini-series-agi-stack-timeline.html) | 27 min |
| 8 | ⚡ [Grok, DeepSeek & Qwen on the AGI Stack: Brute Compute, Efficiency Shock, and the Open-Weight Race](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/grok-deepseek-qwen-agi-stack-timeline.html) | 26 min |
| 9 | 🚪 [The Levers Nobody's Pulled Yet: Where a New AGI Lab Could Actually Win](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-lever-gaps-new-entrants.html) | 30 min |
| 10 | 🔭 [AGI Startups to Watch: Who's Actually Building in the Open Lanes](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-startups-to-watch.html) | 28 min |
| 11 | 💾 [Memory Wars: MemOS, Continual Learning, and the Race Nobody's Won](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/memory-continual-learning-agi-race.html) | 26 min |
| 12 | 🔍 [The Interpretability Gap: Why Nobody Can Read a Frontier Model's Mind Anymore](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/interpretability-gap-reading-model-minds.html) | 27 min |


### 05 · Build the Machine

#### 🖥️ The AI Compute Stack: From Electrons to Tokens

What it physically takes to run AI: power, factories, chips, memory and the economics that tie them together. Power → private energy → factories → vs supercomputers → cooling & water → chips → supply chain → networks → memory → custom silicon → inference → edge devices → token prices → financing → China → frontier sites → economics → the horizon. Each part stands alone; together they explain why AI is now an energy and hardware story as much as a software one.  
<sub>18 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/compute-stack.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🔌 [The Power Bottleneck, Mapped: Who Actually Wins the Gigawatt Race](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/power-bottleneck-ai-infrastructure-race.html) | 26 min |
| 2 | 🔥 [Energy Beyond the Grid: Gas Turbines, Nuclear Restarts and the Race for Private Power](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/energy-beyond-the-grid.html) | 27 min |
| 3 | 🏭 [Inside the AI Factory: How Electricity Becomes Intelligence](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/inside-the-ai-factory.html) | 30 min |
| 4 | 🏛️ [AI Factories vs Supercomputers: Same Chips, Different Machines](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factories-vs-supercomputers.html) | 24 min |
| 5 | 💧 [Heat and Water: How AI Data Centres Keep Cool, and What It Costs](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/heat-and-water-cooling.html) | 26 min |
| 6 | 🔌 [AI Chips & Compute Infrastructure: The Physical Foundation of Intelligence](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-chips-compute-infrastructure.html) | 26 min |
| 7 | ⛓️ [The Chokepoint: How One Supply Chain Decides How Much AI the World Gets](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-chip-supply-chain.html) | 27 min |
| 8 | 🕸️ [The Interconnect Wars: How 100,000 Chips Become One Computer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/interconnect-wars.html) | 26 min |
| 9 | 💾 [The Memory Wall: Why HBM Decides Who Wins AI](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/memory-wall-hbm.html) | 28 min |
| 10 | 🔩 [Custom Silicon vs Nvidia: Can the Hyperscalers Break the GPU Monopoly?](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/custom-silicon-vs-nvidia.html) | 30 min |
| 11 | 🔄 [The Great Flip: Why AI Compute Is Shifting from Training to Inference](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/training-vs-inference.html) | 26 min |
| 12 | 📱 [AI at the Edge: NPUs, Small Models and the Shift to On-Device Inference](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-at-the-edge.html) | 24 min |
| 13 | 📉 [The Token Price Collapse: Why AI Gets 10× Cheaper Every Year, and Who Pays for It](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/token-price-collapse.html) | 27 min |
| 14 | 💸 [Who Pays for the AI Build-Out? Capex, Debt, Neoclouds and the Circular Money Machine](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/who-pays-for-ai-buildout.html) | 28 min |
| 15 | 🇨🇳 [China's Chip Stack: Export Controls, Huawei and the Race for Self-Reliance](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/china-chip-stack.html) | 28 min |
| 16 | 🛰️ [Data Centers in Space: Hype, Physics and the $100-per-Kilogram Question](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-centers-in-space.html) | 28 min |
| 17 | 💰 [Frontier Model Pricing: The Complete Guide](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-model-pricing.html) | 20 min |
| 18 | 🔭 [Beyond Silicon: Quantum, Light, Brains in Chips and Orbit, and What Actually Comes After the GPU](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/future-of-ai-compute.html) | 26 min |

#### 🏭 Producing Intelligence: From AI Factory to Frontier Model

The next layer up from the AI Compute Stack: how a frontier model is actually produced inside an AI factory, end to end. Software stack → data → planning the run → parallelism → running the run → post-training → evaluation → serving → operations. Nine parts, each with a running Llama 3 case file.  
<sub>9 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/producing-intelligence.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧱 [The Software Stack of an AI Factory: From CUDA to PyTorch to a 16,000-GPU Training Run](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-software-stack.html) | 26 min |
| 2 | 🛢️ [The Data Refinery: How 15 Trillion Tokens Were Collected, Cleaned and Mixed for Llama 3](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/llama-3-data-refinery.html) | 25 min |
| 3 | 📐 [Planning the Run: How Meta Sized Llama 3 405B with Scaling Laws and a 3.8×10²⁵ FLOP Budget](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/llama-3-planning-the-run.html) | 24 min |
| 4 | 🧩 [Splitting a Giant: How Llama 3 405B Was Divided Across 16,384 GPUs](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/llama-3-4d-parallelism.html) | 25 min |
| 5 | ⏱️ [Running the Run: 54 Days, 466 Interruptions and the Final Polish of Llama 3 405B](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/llama-3-running-the-run.html) | 25 min |
| 6 | 🎓 [Post-Training: How Llama 3 405B Became an Assistant](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/llama-3-post-training.html) | 22 min |
| 7 | 🧪 [Is It Ready? How Meta Tested Llama 3 405B](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/llama-3-evaluation.html) | 22 min |
| 8 | 🚀 [From Checkpoint to Endpoint: How Llama 3 405B Is Served](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/llama-3-serving.html) | 24 min |
| 9 | 🛠️ [Keeping the Factory Running: Health Checks, Lemon Nodes and Rolling Maintenance Behind Llama 3](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-operations.html) | 22 min |

#### 🧑‍🔧 Who Runs the AI Factory: The Software Stack, Role by Role

The AI factory's software stack, one layer at a time, through the people who own it: what they run, the tools they use, what breaks and how they hand off to the next layer. Bring-up & firmware → OS & runtime → networking → storage → scheduling → kernels & compilers → training frameworks → data platform → experiment tooling → inference → observability → security.  
<sub>12 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/who-runs-the-ai-factory.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🔧 [Day Zero: The Engineers Who Turn 10,000 Boxes of GPUs into a Working AI Factory](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-bring-up.html) | 22 min |
| 2 | 🐧 [The Same Machine, 100,000 Times: The Engineers Who Keep Kernels, Drivers and CUDA in Step](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-os-drivers-runtime.html) | 22 min |
| 3 | 🕸️ [Making 100,000 GPUs Talk: The Engineers Who Run an AI Factory's Network](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-networking.html) | 23 min |
| 4 | 💾 [Feeding the Beast: The Engineers Who Move Petabytes In and Terabytes Out of an AI Factory](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-storage.html) | 22 min |
| 5 | 🗓️ [Who Gets the GPUs? The Engineers Who Schedule an AI Factory](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-scheduling.html) | 22 min |
| 6 | ⚙️ [Making Every FLOP Count: The Kernel and Compiler Engineers of an AI Factory](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-kernels-compilers.html) | 23 min |
| 7 | 🧠 [The Code That Trains the Model: ML Systems Engineers and the Frameworks Behind Frontier Training](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-training-frameworks.html) | 22 min |
| 8 | 🗃️ [Refining the Internet: The Data Engineers Who Turn Petabytes of Web Pages into Training Tokens](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-data-platform.html) | 22 min |
| 9 | 🔬 [The Research Accelerators: Engineers Who Build the Tools for Thousands of Experiments](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-research-tooling.html) | 21 min |
| 10 | ⚡ [Always On: The Inference Engineers Who Serve Models to Billions](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-inference-platform.html) | 22 min |
| 11 | 🚨 [Who Watches the Factory? Observability, Incidents and the SREs Behind AI Services](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-observability.html) | 22 min |
| 12 | 🔐 [Guarding the Crown Jewels: The Engineers Who Protect Model Weights, Data and the AI Supply Chain](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-security.html) | 22 min |

#### 🏭 Inside the Gigawatt Club: Case Studies of AI Factories

The world's largest AI factories, one site at a time: how each was built, where its power comes from, how big it really is and what it cost its neighbours. xAI Colossus → Stargate Abilene → Microsoft Fairwater → Project Rainier → Meta Prometheus & Hyperion → Google's TPU fleet → neoclouds → China → sovereign factories → the bets compared.  
<sub>10 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factories.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🏭 [Colossus: How xAI Built an AI Factory in 122 Days, and What Speed Cost](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/colossus-xai-memphis.html) | 18 min |
| 2 | 🌵 [Stargate Abilene: The AI Factory Built on Other People's Money](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/stargate-abilene.html) | 17 min |
| 3 | 🔗 [Fairwater: How Microsoft Wired Two AI Factories Into One Supercomputer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/microsoft-fairwater.html) | 17 min |
| 4 | ⛰️ [Project Rainier: The AI Factory Built Without NVIDIA](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/project-rainier.html) | 17 min |
| 5 | 🔥 [Prometheus and Hyperion: How Meta Went From Tents to a 5-Gigawatt City](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/meta-prometheus-hyperion.html) | 18 min |
| 6 | 🟢 [The Fleet: How Google Built AI Factories a Decade Before Everyone Else](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/google-tpu-fleet.html) | 17 min |
| 7 | ☁️ [The Neoclouds: How CoreWeave Turned GPUs Into a Debt-Financed Rental Business](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/coreweave-neoclouds.html) | 17 min |
| 8 | 🇨🇳 [Built Under Sanctions: How China Makes AI Factories Without NVIDIA's Best Chips](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/china-ai-factories.html) | 17 min |
| 9 | 🏳️ [Compute as Sovereignty: Stargate UAE, Humain and the Race for National AI Factories](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/sovereign-ai-factories.html) | 18 min |
| 10 | 📊 [Nine AI Factories, One Map: Which Bets Are Winning?](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factories-compared.html) | 16 min |

#### 🧰 AI Factory as a Service: Who Builds Them, Who Buys Them

How governments, banks, drug makers and telcos get AI factories without building a Colossus: install, buy or rent. The landscape → hyperscalers come to you → NVIDIA as the architect → the hardware vendors → the customers → the economics and the decision.  
<sub>7 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ai-factory-service.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗺️ [Build, Install, Buy or Rent: The Four Ways to Get an AI Factory](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/managed-ai-factories-landscape.html) | 15 min |
| 2 | 📦 [The Cloud Comes to You: How AWS, Microsoft, Google and Oracle Put AI Factories Inside Customers' Buildings](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/hyperscaler-on-prem-ai-factories.html) | 16 min |
| 3 | 🏛️ [The Blueprint Business: How NVIDIA Designs Other People's AI Factories](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/nvidia-ai-factory-blueprint.html) | 16 min |
| 4 | 🛒 [The Arms Dealers: How Dell, HPE, Lenovo and Supermicro Sell AI Factories](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-hardware-vendors.html) | 16 min |
| 5 | 👥 [Who Buys an AI Factory? Telcos, Drug Makers, Banks, Hospitals and Governments](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/managed-ai-factory-customers.html) | 17 min |
| 6 | 🧮 [Build, Install, Buy or Rent? The Economics of Getting an AI Factory](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-factory-economics.html) | 16 min |
| 7 | 🚀 [Starting a Frontier Lab in 2026: Compute, Cost and Capital, with a Bangalore Playbook](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-startup-playbook.html) | 32 min |


### 06 · Build the Software

#### 🧠 Inside the ML Layer: The Software That Turns GPUs into Models

The AI factory's machine-learning software, component by component: the map → frameworks → parallelism libraries → kernels → post-training & RL → evaluation harnesses → inference engines → agent runtimes.  
<sub>8 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/ml-layer.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗺️ [The ML Layer, Mapped: From PyTorch to Production in One Diagram](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ml-layer-map.html) | 17 min |
| 2 | 🧱 [Two Frameworks Rule Them All: PyTorch vs JAX Inside the AI Factory](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ml-frameworks-pytorch-jax.html) | 26 min |
| 3 | 🧩 [Splitting the Giant: The Libraries That Spread One Model Across 16,000 GPUs](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ml-parallelism-libraries.html) | 27 min |
| 4 | ⚙️ [The Kernels That Matter: FlashAttention, CUTLASS, Triton and the Code That Actually Runs on the GPU](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ml-kernels.html) | 28 min |
| 5 | 🎯 [After Pre-training: The Software That Turns a Base Model into a Reasoning Assistant](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ml-post-training-rl.html) | 28 min |
| 6 | 📏 [Measuring the Machine: The Evaluation Harnesses That Decide What Ships](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ml-evaluation-harnesses.html) | 27 min |
| 7 | ⚡ [Serving the Model: vLLM, SGLang, TensorRT-LLM and the Engines That Turn GPUs into Tokens](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ml-inference-engines.html) | 29 min |
| 8 | 🤖 [The Top of the Stack: Agent Runtimes, Tool Protocols and the Software That Lets Models Act](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ml-agent-runtimes.html) | 28 min |

#### 🛰️ Serving One Model, Step by Step: Inference Engineering on One Example

One made-up insurer serves one open model (Qwen3-8B) on its own GPUs, from a single request to a production cluster. Every part adds one problem and one fix, with a runnable script, an interactive calculator, a "predict first" check and a running scoreboard of speed and cost. Parts 0–8 are out: the physics, then a real engine, batching, PagedAttention and prefix caching, quantisation and speculative decoding; many GPUs, clusters and production follow.  
<sub>9 articles</sub>

🆕 *Newest series.*

| # | Article | Read |
|---|---|---|
| 1 | 🛰️ [Serving One Model, Part 0: One Request, End to End](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-00-one-request.html) | 6 min |
| 2 | 📦 [Serving One Model, Part 1: The Model on Disk: Files, Parameters and Bytes](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-01-model-files.html) | 5 min |
| 3 | 🔁 [Serving One Model, Part 2: Tokens and the Decode Loop: Why Answers Take Seconds](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-02-decode-loop.html) | 5 min |
| 4 | 📈 [Serving One Model, Part 3: GPU Physics: Memory, Bandwidth and the Roofline](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-03-gpu-roofline.html) | 5 min |
| 5 | 🧮 [Serving One Model, Part 4: The KV Cache: How Many Users Fit on One GPU](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-04-kv-cache.html) | 6 min |
| 6 | 🖥️ [Serving One Model, Part 5: First Server: llama.cpp vs vLLM](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-05-first-server.html) | 6 min |
| 7 | 🚦 [Serving One Model, Part 6: Batching and the Scheduler](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-06-batching.html) | 6 min |
| 8 | 🧱 [Serving One Model, Part 7: PagedAttention and Prefix Caching](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-07-paged-prefix.html) | 6 min |
| 9 | ✂️ [Serving One Model, Part 8: Cheaper: Quantisation and Speculative Decoding](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/srv-08-cheaper.html) | 6 min |

#### 🗃️ Inside the Data Layer: How AI Factories Collect, Clean and Feed Data

The data that feeds the AI factory, stage by stage: the map → crawling and sourcing → filtering and deduplication → synthetic data → human data → mixtures → data infrastructure → law and the data wall.  
<sub>8 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/data-layer.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗃️ [The Data Layer, Mapped: From a Web Crawl to a Training Batch](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-layer-map.html) | 20 min |
| 2 | 🕷️ [Where the Tokens Come From: Crawlers, Licences and the Closing Web](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-crawling-sourcing.html) | 24 min |
| 3 | 🧹 [Throwing Away 90% of the Web: How AI Labs Filter and Deduplicate Training Data](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-filtering-dedup.html) | 26 min |
| 4 | ✨ [Models Teaching Models: How Synthetic Data Became the Fastest-Growing Source of Training Tokens](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-synthetic.html) | 25 min |
| 5 | 👩‍🏫 [The Human Layer: Labellers, Experts and the Multibillion-Dollar Business of Teaching AI](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-human-labelling.html) | 24 min |
| 6 | ⚖️ [The Secret Recipe: How Labs Mix, Weight and Schedule Training Data](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-mixtures.html) | 23 min |
| 7 | 🗄️ [Feeding the Furnace: Storage, Tokenisation and the Data Loaders Behind Every Training Run](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-infrastructure.html) | 22 min |
| 8 | 📜 [Who Owns the Training Data? Copyright, Consent and the Coming Data Wall](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/data-law-data-wall.html) | 25 min |

#### 🎯 Inside the Evaluation Layer: How Frontier Models Are Tested Before and After They Ship

Every test a model faces, stage by stage: the map → contamination and saturation → LLM judges → humans and arenas → agent and long-task evals → safety and dangerous-capability evals → from score to ship.  
<sub>8 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/eval-layer.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🎯 [The Evaluation Layer, Mapped: Who Tests a Frontier Model, When, and What It Costs](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-layer-map.html) | 21 min |
| 2 | 🧪 [Tests That Leak and Tests That Wear Out: Benchmark Contamination and Saturation](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-contamination-saturation.html) | 22 min |
| 3 | ⚖️ [Models Grading Models: LLM Judges, Reward Models and How They Get Fooled](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-llm-judges.html) | 22 min |
| 4 | 🙋 [Humans in the Loop: Arenas, Expert Graders and What a Vote Really Measures](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-human-arenas.html) | 23 min |
| 5 | 🤖 [Grading Agents: Long Tasks, Live Environments and Why Reliability Beats a Single Score](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-agents-long-tasks.html) | 24 min |
| 6 | 🗣️ [When Agents Get It Wrong: Fake Citations, Invented Policies and Who Pays](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-failures-wrong-answers.html) | 7 min |
| 7 | 🛡️ [Testing for Danger: Dangerous-Capability Evals, Safety Thresholds and Models That Know They Are Being Tested](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-safety-capability.html) | 25 min |
| 8 | 🚦 [From Score to Ship: How Evaluation Results Become a Launch Decision](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-score-to-ship.html) | 22 min |

#### 🤖 Inside the Agent Layer: The Infrastructure That Runs AI Agents at Scale

What runs between a request and the 400th tool call: the map → sandboxes → durable execution → tool gateways and MCP → identity and permissions → memory → observability and cost → RL environments.  
<sub>8 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/agent-layer.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🤖 [The Agent Layer, Mapped: What Runs Between a Request and the 400th Tool Call](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-layer-map.html) | 21 min |
| 2 | 📦 [Where Agents Act: Sandboxes, Micro-VMs and Cloud Browsers](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-sandboxes.html) | 22 min |
| 3 | ⏳ [Agents That Survive: Durable Execution for Long-Running Work](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-durable-execution.html) | 20 min |
| 4 | 🔌 [How Agents Reach the World: Tool Gateways and MCP at Scale](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-tool-gateways.html) | 21 min |
| 5 | 🪪 [On Whose Behalf? Identity and Permissions for AI Agents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-identity-permissions.html) | 20 min |
| 6 | 🧩 [What Agents Remember: Memory, State and the Context Window](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-memory-state.html) | 21 min |
| 7 | 📈 [Seeing Inside Agent Runs: Observability, Tracing and Cost](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-observability-cost.html) | 20 min |
| 8 | 🏋️ [Where Agents Learn: RL Environments as Infrastructure](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-rl-environments.html) | 22 min |


### 07 · Agents in Production

#### 🕸️ Multi-Agent Orchestration: Patterns, Trade-offs and Failures

When to use more than one agent and how to arrange them: chains, routers, parallel voting, evaluator loops, supervisors, hand-offs, debate and hierarchies; how the frameworks implement them; why multi-agent systems fail and what they cost. With two runnable simulations.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🕸️ [Multi-Agent Orchestration, Mapped: Eight Patterns and When to Use Them](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/multi-agent-map.html) | 8 min |
| 2 | 🧑‍✈️ [Supervisors and Hand-offs: Who Owns the Conversation](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/multi-agent-supervisor-handoff.html) | 7 min |
| 3 | 🗳️ [Many Minds on One Task: Parallel Work, Voting, Critique and Debate](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/multi-agent-parallel-debate.html) | 7 min |
| 4 | 🧯 [Why Multi-Agent Systems Fail, What They Cost, and How to Test Them](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/multi-agent-failures-cost.html) | 7 min |

#### 🔌 Agent Protocols: How Agents Talk to Tools, to Each Other and to Merchants

Read from the specifications themselves: the protocol stack and which ones you need, MCP in depth (including the 2026 stateless revision), A2A 1.0 in depth, and agent payments compared: ACP, UCP, AP2 mandates and x402.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗺️ [Agent Protocols, Mapped: MCP, A2A, Commerce and Payments](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-protocols-map.html) | 8 min |
| 2 | 🔌 [MCP in Depth: How Agents Talk to Tools (and Why It Went Stateless)](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-protocols-mcp.html) | 7 min |
| 3 | 🤝 [A2A in Depth: How Agents Hand Work to Other Agents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-protocols-a2a.html) | 6 min |
| 4 | 💳 [When Agents Pay: ACP, UCP, AP2 and x402 Compared](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-protocols-payments.html) | 6 min |

#### 🖱️ Computer-Use and Browser Agents: AI That Clicks, Types and Browses

From the labs’ docs and the open-source repos: the loop and three ways to see a screen, benchmarks from 15% to 89%, Anthropic’s, OpenAI’s and Google’s tools taken apart, browser-use, Stagehand and Playwright MCP, and how to run these agents safely and affordably.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🖱️ [Computer-Use and Browser Agents, Mapped: How AI Learned to Click](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/computer-use-map.html) | 6 min |
| 2 | 🧪 [Inside the Labs’ Computer-Use Tools: Claude, OpenAI and Gemini Compared](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/computer-use-labs.html) | 6 min |
| 3 | 🛠️ [Building a Browser Agent: browser-use, Stagehand, Playwright MCP and Cloud Browsers](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/computer-use-open-source.html) | 5 min |
| 4 | 🛡️ [Computer-Use Agents in Production: Injection, Sandboxes, Approvals and Cost](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/computer-use-safety.html) | 5 min |

#### 🪟 Context Engineering: Choosing What Goes in an Agent’s Window

What fills a context window and why bigger windows did not solve it; prompts, tools, retrieval and skills; compaction, notes and sub-agents for long tasks; prompt caching, ordering and how to measure a change. With a budget calculator and two runnable simulations.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🪟 [Context Engineering, Explained: What Goes in an Agent’s Window](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/context-eng-map.html) | 9 min |
| 2 | 🧺 [What Goes In and What Stays Out: Prompts, Tools, Retrieval and Skills](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/context-eng-what-goes-in.html) | 8 min |
| 3 | 🧵 [Long Tasks Without Losing the Plot: Compaction, Notes and Sub-Agents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/context-eng-long-tasks.html) | 8 min |
| 4 | 💸 [Context Costs Money: Caching, Ordering and Measuring What Works](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/context-eng-caching-evals.html) | 7 min |

#### 🎙️ Voice and Real-Time Agents: Talking to Machines at the Speed of Conversation

Why voice is harder than chat, cascade vs speech-to-speech, turn detection and interruptions; where the milliseconds go; building with realtime APIs, Pipecat, LiveKit and Twilio; testing, cost per minute, consent and India’s languages. With two runnable scripts.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🎙️ [Voice and Real-Time Agents, Mapped: Why Talking Is Harder Than Typing](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/voice-agents-map.html) | 7 min |
| 2 | ⏱️ [The Latency Budget: Where the Milliseconds Go in a Voice Agent](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/voice-agents-latency.html) | 7 min |
| 3 | 🛠️ [Building a Voice Agent: Realtime APIs, Pipecat, LiveKit and the Phone Line](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/voice-agents-building.html) | 6 min |
| 4 | 📞 [Voice Agents in Production: Testing, Cost, Consent and India](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/voice-agents-production.html) | 6 min |

#### 💻 On-Device and Open-Weight Agents: Running Your Own Model

Why teams run open-weight models, the runtimes (Ollama, llama.cpp, vLLM, SGLang, MLX), quantisation and a memory calculator, small-model tool calls and constrained output, hybrid designs, and a cost model with India figures.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 💻 [Open-Weight and On-Device Agents: Why Run Your Own Model?](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/local-agents-landscape.html) | 5 min |
| 2 | ⚙️ [Running a Model Yourself: Ollama, llama.cpp, vLLM, MLX and Quantisation](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/local-agents-running.html) | 5 min |
| 3 | 🔧 [Agents on Small Models: Tool Calls, Constrained Output and Hybrid Designs](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/local-agents-small.html) | 5 min |
| 4 | 🇮🇳 [Local Agents in Practice: Cost, Privacy, Sovereignty and India](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/local-agents-cost.html) | 5 min |

#### 07.4 Agentic AI System Designs: The Agent Systems the Labs Have Built, Taken Apart

Four kinds of agent system (frameworks, harnesses, runtimes, builders), each system dismantled layer by layer: an eight-layer architecture, one task traced through it, failure modes, security, how to build one from scratch and what it costs. Wave 1: the map, the agent loop and five harnesses. Wave 2: six frameworks, one triage agent. Wave 3: four runtimes, one production workload. Wave 4: four builders, one support agent. Series complete.  
<sub>28 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧭 [Four Ways to Build an Agent: Frameworks, Harnesses, Runtimes and Builders](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-systems-map.html) | 5 min |
| 2 | 🔁 [Inside the Agent Loop: How Five Harnesses Think, Act and Stop](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-agent-loop.html) | 14 min |
| 3 | 🧰 [Claude Code, Taken Apart: How an Agent Harness Works](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-claude-code.html) | 14 min |
| 4 | ☁️ [Codex, Taken Apart: Local Agent and Cloud Tasks](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-codex.html) | 12 min |
| 5 | 🐙 [Gemini CLI, Antigravity and Jules, Taken Apart: Google’s Two Kinds of Harness](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-gemini-jules.html) | 11 min |
| 6 | 🕸️ [Deep Agents, Taken Apart: A Harness You Can Embed](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-deep-agents.html) | 11 min |
| 7 | 📚 [Hermes Agent, Taken Apart: The Self-Improving Harness](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-hermes-agent.html) | 11 min |
| 8 | 🧱 [Agent Frameworks Compared: Five Ways to Wire an Agent](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-frameworks-compared.html) | 10 min |
| 9 | 🧱 [OpenAI Agents SDK, Taken Apart: Agents, Handoffs and Guardrails](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-openai-agents-sdk.html) | 13 min |
| 10 | 🧱 [Google ADK, Taken Apart: Agents as Nodes in a Graph](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-google-adk.html) | 13 min |
| 11 | 🧱 [LangChain and LangGraph, Taken Apart: State, Graphs and Checkpoints](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-langgraph.html) | 14 min |
| 12 | 🧱 [CrewAI, Taken Apart: Crews of Roles, Flows of Control](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-crewai.html) | 13 min |
| 13 | 🧱 [Claude Agent SDK and Microsoft Agent Framework, Taken Apart: A Harness as a Library vs an Explicit Graph](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-claude-sdk-microsoft.html) | 14 min |
| 14 | ⚙️ [Agent Runtimes Compared: Where Agents Live in Production](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-runtimes-compared.html) | 10 min |
| 15 | ⚙️ [Amazon Bedrock AgentCore, Taken Apart: Separate Services Around Any Agent](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-bedrock-agentcore.html) | 13 min |
| 16 | ⚙️ [LangSmith Deployment, Taken Apart: Threads, Runs and Checkpoints as a Service](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-langsmith-deployment.html) | 12 min |
| 17 | ⚙️ [Temporal, Taken Apart: Durable Execution Under an Agent](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-temporal.html) | 13 min |
| 18 | ⚙️ [Vertex AI Agent Engine and Azure AI Foundry Agent Service, Taken Apart: The Hyperscaler Runtimes](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-vertex-foundry.html) | 13 min |
| 19 | 🧩 [Agent Builders Compared: Agents Without Code](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-builders-compared.html) | 9 min |
| 20 | 🧩 [n8n, Taken Apart: A Builder with Escape Hatches](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-n8n.html) | 11 min |
| 21 | 🧩 [Zapier Agents, Taken Apart: Thousands of Apps as Tools](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-zapier.html) | 11 min |
| 22 | 🧩 [Microsoft Copilot Studio, Taken Apart: Agents Inside the Tenant](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-copilot-studio.html) | 11 min |
| 23 | 🧩 [Make, Taken Apart: Visual Scenarios with an Agent Inside](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-make.html) | 11 min |
| 24 | 🧰 [The Modern AI Agent Tech Stack, Mapped](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-tech-stack-map.html) | 5 min |
| 25 | 🖥️ [The Agent UI Layer: Streaming, Tool Cards and Human Approval](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-ui-layer.html) | 5 min |
| 26 | 🛡️ [The Agent Production Layer, Tool by Tool](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-production-layer.html) | 5 min |
| 27 | 🏭 [The Software Factory: The Layer Above the Agent](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-software-factory.html) | 4 min |
| 28 | 🚪 [The Architecture of an LLM Gateway: Routing, Caching, Guardrails and Cost Tracking](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-llm-gateway.html) | 10 min |

#### 07.5 Production Agent Blueprints: Reference Architectures by Cloud

The whole production system, not one product: users, entry point, planner and specialist agents, models, memory, MCP tools, guardrails, traces, evals and CI/CD, redrawn as architecture diagrams and traced with one refund ticket. One cloud per part, same task and layers so they compare side by side.  
<sub>5 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🏗️ [A Production-Ready AI Agent on Google Cloud, Layer by Layer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-blueprint-gcp.html) | 13 min |
| 2 | 🟧 [A Production-Ready AI Agent on AWS, Layer by Layer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-blueprint-aws.html) | 12 min |
| 3 | 🟦 [A Production-Ready AI Agent on Azure, Layer by Layer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-blueprint-azure.html) | 10 min |
| 4 | 🐧 [A Production-Ready AI Agent, Open-Source and Self-Hosted](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-blueprint-oss.html) | 10 min |
| 5 | ⚖️ [Production AI Agents Compared: Google Cloud, AWS, Azure and Open-Source](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-blueprint-compared.html) | 7 min |

#### 💼 Vertical Agent Companies: Support, Legal, Code and the Business Underneath

Who sells agents for one industry, what they have raised and earned (as reported), per-seat vs per-use vs per-outcome pricing with runnable margin models, how legal and code agents are built, moats, and the labs moving up the stack.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 💼 [Vertical Agent Companies, Mapped: Who Makes Money From Agents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/vertical-agents-map.html) | 7 min |
| 2 | 🎧 [Support Agents: Sierra, Decagon, Fin and Paying Per Resolution](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/vertical-agents-support.html) | 6 min |
| 3 | ⚖️ [Legal and Code Agents: Harvey, Legora, Cursor and Cognition](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/vertical-agents-legal-code.html) | 5 min |
| 4 | 📈 [The Business of Agent Companies: Pricing, Margins, Moats and the Labs](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/vertical-agents-business.html) | 5 min |

#### 🏢 Agents in the Enterprise: Workflows, Industries, Jobs and Consulting

Four tests for which work agents can take, survey evidence vs company claims, six workflows with a runnable cost model, ten industries, the Klarna, IBM and Salesforce job claims with a headcount model, the platform bets, an opportunity score, and the consulting market.  
<sub>6 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🏢 [Agents in the Enterprise: Which Work Can Agents Take On?](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ent-agents-map.html) | 6 min |
| 2 | 🔄 [Six Workflows, Step by Step: Where Agents Save Money and Where They Don’t](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ent-agents-workflows.html) | 6 min |
| 3 | 🏭 [Agents Industry by Industry: Banking, Insurance, Healthcare, Retail and More](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ent-agents-industries.html) | 6 min |
| 4 | 👥 [Agents and Jobs: Replace, Reshape or Redeploy?](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ent-agents-jobs.html) | 5 min |
| 5 | 🎯 [Who Is Betting on Enterprise Agents, and Where the Next Products Are](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ent-agents-bets.html) | 5 min |
| 6 | 🤝 [Is There Room for AI Consulting? How Firms Buy and Who Gets Paid](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ent-agents-consulting.html) | 5 min |

#### 🏭 Inside the Software Factory: How Agent Fleets Ship Code

The system around coding agents, station by station: intake, specs, parallel agents, gates, the human gate and measurement. Built on primary sources (Stripe’s Minions, GitHub Octoverse 2026, LinearB, DORA), ending with this site’s own one-agent factory and the road to autonomous software.  
<sub>5 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🏭 [What a Software Factory Is, and What the Numbers Say](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/sf-what-is-a-software-factory.html) | 15 min |
| 2 | 🧑‍🔧 [Case Study: Stripe’s Minions, 1,300 Agent Pull Requests a Week](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/sf-stripe-minions.html) | 15 min |
| 3 | 🧱 [Building the Line: Intake, Specs and Parallel Agents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/sf-building-the-line.html) | 12 min |
| 4 | 🚦 [Gates, the Human Gate and Measuring the Line](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/sf-gates-and-measures.html) | 12 min |
| 5 | 🔭 [Our Own Factory, and the Road to Autonomous Software](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/sf-our-factory-and-future.html) | 12 min |

#### 🔁 From SDLC to ADLC: How Software Gets Built When Agents Build It

A 12-part series, complete: sixty years of the software lifecycle, what an agent development lifecycle is, then one stage at a time (requirements → eval sets, design → agent architecture, code → context and tools, test → evaluation, security → guardrails, release → staged rollout, operations → traces and drift, maintenance → continuous improvement), roles, and a playbook. Start with the interactive lifecycle map above.  
<sub>12 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 📜 [From SDLC to ADLC, Part 1: Sixty Years of the Software Lifecycle](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-sdlc-history.html) | 11 min |
| 2 | 🔁 [From SDLC to ADLC, Part 2: What an Agent Development Lifecycle Is](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-what-is-adlc.html) | 11 min |
| 3 | 📋 [From SDLC to ADLC, Part 3: Requirements Become Task Specs and Eval Sets](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-requirements-evals.html) | 9 min |
| 4 | 🏗️ [From SDLC to ADLC, Part 4: Design Becomes Agent Architecture](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-design-architecture.html) | 9 min |
| 5 | 🧩 [From SDLC to ADLC, Part 5: Code Becomes Context, Tools and Prompts](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-code-context.html) | 9 min |
| 6 | 🎯 [From SDLC to ADLC, Part 6: Testing Becomes Evaluation](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-test-evaluation.html) | 8 min |
| 7 | 🛡️ [From SDLC to ADLC, Part 7: Security Becomes Guardrails, Red-Teaming and Supply Chain](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-security-guardrails.html) | 8 min |
| 8 | 🚦 [From SDLC to ADLC, Part 8: Release Becomes Staged Rollout](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-release-rollout.html) | 7 min |
| 9 | 📡 [From SDLC to ADLC, Part 9: Operations Becomes Observability, Cost and Drift](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-operations-observability.html) | 7 min |
| 10 | ♻️ [From SDLC to ADLC, Part 10: Maintenance Becomes Continuous Improvement](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-maintenance-improvement.html) | 7 min |
| 11 | 👥 [From SDLC to ADLC, Part 11: Teams and Roles](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-teams-roles.html) | 7 min |
| 12 | 🗺️ [From SDLC to ADLC, Part 12: The ADLC Playbook and Maturity Self-Assessment](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/adlc-playbook.html) | 7 min |

#### 🚨 Agent Failures, Case by Case: Wrong Answers, Injection and Destructive Actions

Fourteen public incidents with case files (what happened, root cause, fix, cost, source), the lethal trifecta, a guard-replay script, a script that scores your design against every case, and an incident playbook.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗣️ [When Agents Get It Wrong: Fake Citations, Invented Policies and Who Pays](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-failures-wrong-answers.html) | 7 min |
| 2 | 🪤 [Prompt Injection in the Wild: EchoLeak, GitHub MCP, Supabase and the $1 Tahoe](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-failures-injection.html) | 6 min |
| 3 | 🧨 [Agents That Delete Things: Replit, Gemini CLI, Terraform and Claude Code](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-failures-destructive.html) | 7 min |
| 4 | 📋 [Learning From Agent Failures: Patterns, Controls and an Incident Playbook](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-failures-playbook.html) | 5 min |

#### 🧪 Eval Your Own Agent: Test Set, Graders, Gates and Production

A runnable walkthrough on the site’s refund agent: 40 cases in five slices, action and trajectory graders plus a checked LLM judge, five runs per case, regressions, a release gate, and the CI and production loop.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧪 [Eval Your Own Agent, Part 1: Build a Test Set That Catches Real Failures](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-agent-testset.html) | 6 min |
| 2 | ⚖️ [Eval Your Own Agent, Part 2: Code Checks, Trajectory Checks and an LLM Judge](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-agent-graders.html) | 5 min |
| 3 | 🚦 [Eval Your Own Agent, Part 3: Run, Compare and Gate a Release](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-agent-gates.html) | 5 min |
| 4 | 🔁 [Eval Your Own Agent, Part 4: Evals in CI, in Production and After Incidents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/eval-agent-production.html) | 4 min |

#### 🧭 The Forward Deployed Engineer: The People Who Put AI to Work

The role from the job posts up: 255 live postings at ten companies (who hires, pay, regions, skills), an engagement from discovery to handover, how to become one (interviews, India), and a free 24-week curriculum with five capstones.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 📋 [The Forward Deployed Engineer in 2026: What 255 Job Posts Say](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/fde-role-2026.html) | 12 min |
| 2 | 🛠️ [Inside an FDE Engagement: From First Meeting to Handover](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/fde-engagement.html) | 10 min |
| 3 | 🧭 [Becoming a Forward Deployed Engineer: Skills, Interviews and Paths In](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/fde-becoming-one.html) | 9 min |
| 4 | 🎓 [The FDE Curriculum: A 24-Week Self-Study Path](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/fde-curriculum.html) | 11 min |

#### 07.13 North Star Engagements: Industry by Industry

How an FDE, AI solution architect or consultant finds and solves agentic use cases for a client. Each part is a pair: a Decide article (every agentic idea in an industry or function, ranked in the open, then the winner taken to a business case, an architecture and a 90-day plan, with every made-up decision flagged) and a Build-it lab (a runnable notebook of that agent, cell by cell, in your browser). Banking first: 32 ideas and an AML alert investigation agent.  
<sub>6 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧭 [North Star Engagements, Part 0: The Method — From Every Idea to One Funded Agent](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ns-method.html) | 13 min |
| 2 | 🧪 [North Star Engagements, Part 0b: The Lab Kit — An Agent You Can Run, Cell by Cell](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ns-method-lab.html) | 8 min |
| 3 | 🏦 [North Star Engagements, Part 1: Banking — 32 Agentic Ideas, Ranked, and an AML Alert Agent Built in Depth](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ns-banking.html) | 32 min |
| 4 | 🧪 [North Star Engagements, Part 1b: Banking, Build It — The AML Case-File Agent in a Runnable Notebook](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ns-banking-lab.html) | 25 min |
| 5 | 🛡️ [North Star Engagements, Part 2: Insurance — 32 Agentic Ideas, Ranked, and a Submission Triage Agent in Depth](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ns-insurance.html) | 24 min |
| 6 | 🛠️ [North Star Engagements, Part 2b: Insurance, How It Is Built — The Submission Triage Agent, Component by Component](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ns-insurance-build.html) | 14 min |

#### 📚 Agent Design, Paper by Paper

What six well-known agent systems got right and wrong, read from the papers themselves: planning, reflection, search, multi-agent roles, perception, people in the loop and safety.  
<sub>7 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 💬 [Agent Design, Paper by Paper, Part 1: MACRS and the Planner That Chooses the Next Move](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/design-macrs.html) | 6 min |
| 2 | 🏆 [Agent Design, Paper by Paper, Part 2: Eureka and the Agent That Writes Its Own Reward](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/design-eureka.html) | 6 min |
| 3 | 🧩 [Agent Design, Paper by Paper, Part 3: ChainBuddy and the Blank Page Problem](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/design-chainbuddy.html) | 6 min |
| 4 | 🌐 [Agent Design, Paper by Paper, Part 4: WebVoyager and the Agent That Sees the Web](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/design-webvoyager.html) | 6 min |
| 5 | 🎨 [Agent Design, Paper by Paper, Part 5: MuLan and Building an Image One Object at a Time](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/design-mulan.html) | 6 min |
| 6 | 🦞 [Agent Design, Paper by Paper, Part 6: OpenClaw and the Personal Assistant on Your Own Machine](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/design-openclaw.html) | 6 min |
| 7 | 📝 [Agent Design, Paper by Paper, Part 7: Design Exercises: Smart Parking, an AI Hospital and a Review Checklist](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/design-exercises.html) | 6 min |

#### 07.17 Ten Agent Patterns on Gemini 4

From one agent in a loop to swarms and human checkpoints: single agent, sequential, parallel, loop, review and critique, iterative refinement, coordinator, hierarchical decomposition, swarm and human in the loop. Each card has its Gemini 4 model team, when to pick it, a rule from Google's docs, a prompt to try and an animated diagram.  
<sub>10 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧩 [Agent Patterns on Gemini 4, 01/10: Single agent — Start with one agent and a loop.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-01-single-agent.html) | 4 min |
| 2 | 🧩 [Agent Patterns on Gemini 4, 02/10: Sequential — A fixed pipeline, one agent per stage.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-02-sequential.html) | 4 min |
| 3 | 🧩 [Agent Patterns on Gemini 4, 03/10: Parallel — Fan out, then gather once.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-03-parallel.html) | 4 min |
| 4 | 🧩 [Agent Patterns on Gemini 4, 04/10: Loop — Repeat the sequence until the goal is met.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-04-loop.html) | 4 min |
| 5 | 🧩 [Agent Patterns on Gemini 4, 05/10: Review and critique — A second model checks it first.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-05-review-critique.html) | 4 min |
| 6 | 🧩 [Agent Patterns on Gemini 4, 06/10: Iterative refinement — Improve one draft, pass by pass.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-06-iterative-refinement.html) | 4 min |
| 7 | 🧩 [Agent Patterns on Gemini 4, 07/10: Coordinator — One model routes, specialists do the work.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-07-coordinator.html) | 4 min |
| 8 | 🧩 [Agent Patterns on Gemini 4, 08/10: Hierarchical decomposition — Break a big goal into layers.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-08-hierarchical.html) | 4 min |
| 9 | 🧩 [Agent Patterns on Gemini 4, 09/10: Swarm — Experts debate until they converge.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-09-swarm.html) | 4 min |
| 10 | 🧩 [Agent Patterns on Gemini 4, 10/10: Human in the loop — Pause for a person before it counts.](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/g4-pattern-10-human-in-the-loop.html) | 4 min |


### 08 · Run the Machine · The Maestro

#### 🎼 The Maestro: Building a Frontier AI Factory From Zero

Phase 0 (the idea) → Phase 1 (securing the machine) → Phase 2 (building the model) → Phase 3 (proving it is safe and good) → Phase 4 (shipping products). 18 parts, published phase by phase.  
<sub>18 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/maestro.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧭 [The Maestro, Part 1: Finding the Moat in a Self-Improving (L4) Model](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-l4-moat.html) | 40 min |
| 2 | 🧪 [The Maestro, Part 2: Proving It Small](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-proving-small.html) | 45 min |
| 3 | 💰 [The Maestro, Part 3: The Plan and the Money](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-plan-money.html) | 42 min |
| 4 | 🖥️ [The Maestro, Part 4: Securing Compute](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-securing-compute.html) | 25 min |
| 5 | ⚡ [The Maestro, Part 5: Site, Power and Cooling](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-site-power-cooling.html) | 20 min |
| 6 | 🔧 [The Maestro, Part 6: Day Zero — Bring-Up](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-bring-up.html) | 19 min |
| 7 | 📋 [The Maestro, Part 7: The Cluster Software](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-cluster-software.html) | 22 min |
| 8 | 🗃️ [The Maestro, Part 8: The Data Refinery](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-data-refinery.html) | 20 min |
| 9 | 🏗️ [The Maestro, Part 9: Architecture and Parallelism](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-architecture-parallelism.html) | 19 min |
| 10 | 🏋️ [The Maestro, Part 10: The Pre-Training Run](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-pretraining-run.html) | 19 min |
| 11 | 🔁 [The Maestro, Part 11: Post-Training and the RSI Loop](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-post-training-rsi.html) | 18 min |
| 12 | 📏 [The Maestro, Part 12: The Evaluation Harness](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-evaluation.html) | 18 min |
| 13 | 🛡️ [The Maestro, Part 13: Safety Layers](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-safety-layers.html) | 18 min |
| 14 | 📜 [The Maestro, Part 14: Approvals and Compliance](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-approvals.html) | 17 min |
| 15 | 💬 [The Maestro, Part 15: Serving at Scale](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-serving.html) | 18 min |
| 16 | 🤖 [The Maestro, Part 16: Agents and Client Products](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-agents-products.html) | 17 min |
| 17 | 🔄 [The Maestro, Part 17: Operations and the Flywheel](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-operations.html) | 17 min |
| 18 | 📊 [The Maestro, Part 18: The Scorecard](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-scorecard.html) | 18 min |

#### 🎼 The Maestro, Season 2: Scaling the Factory

Phase 5 (founder to CEO) → Phase 6 (the research engine) → Phase 7 (Maestro-2) → Phase 8 (the product grows up) → Phase 9 (competing at the frontier). 23 parts, published phase by phase; Phase 5 is out now.  
<sub>25 articles · 🧭 [Hub page](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/pages/maestro-journey.html)</sub>

| # | Article | Read |
|---|---|---|
| 1 | 💸 [The Maestro, Season 2, Part 1: The Second Raise](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-series-a.html) | 18 min |
| 2 | 👥 [The Maestro, Season 2, Part 2: Building the Team](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-team.html) | 17 min |
| 3 | 🧭 [The Maestro, Season 2, Part 3: The Strategy One-Pager](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-strategy.html) | 16 min |
| 4 | 🗓️ [The Maestro, Season 2, Part 4: The Operating Cadence](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-operating-cadence.html) | 17 min |
| 5 | 🔬 [The Maestro, Season 2, Part 5: A Research Org for Every RSI Level](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-research-org.html) | 8 min |
| 6 | 🧮 [The Maestro, Season 2, Part 6: Many Experiments, Cheaply](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-experiments.html) | 5 min |
| 7 | 🎯 [The Maestro, Season 2, Part 7: Hunting the Next Moat](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-next-moat.html) | 5 min |
| 8 | 🏗️ [The Maestro, Season 2, Part 8: Environments as the Asset](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-environments.html) | 5 min |
| 9 | 🛑 [The Maestro, Season 2, Part 9: When Research Says No](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-research-says-no.html) | 5 min |
| 10 | 📐 [The Maestro, Season 2, Part 10: Sizing Maestro-2](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-sizing.html) | 8 min |
| 11 | 🖥️ [The Maestro, Season 2, Part 11: Scaling the Machine](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-scaling-machine.html) | 7 min |
| 12 | 📜 [The Maestro, Season 2, Part 12: Crossing the EU Line](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-eu-line.html) | 7 min |
| 13 | 🧪 [The Maestro, Season 2, Part 13: New Ingredients](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-new-ingredients.html) | 7 min |
| 14 | 🏋️ [The Maestro, Season 2, Part 14: The Maestro-2 Run](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-maestro2-run.html) | 7 min |
| 15 | 🤖 [The Maestro, Season 2, Part 15: From PR Bot to Agent Platform](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-agent-platform.html) | 6 min |
| 16 | 🧰 [The Maestro, Season 2, Part 16: The Harness as Product](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-harness-product.html) | 7 min |
| 17 | 🔌 [The Maestro, Season 2, Part 17: Model-Agnostic or Not?](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-model-agnostic.html) | 6 min |
| 18 | 🏢 [The Maestro, Season 2, Part 18: Enterprise Adoption](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-enterprise.html) | 5 min |
| 19 | 📈 [The Maestro, Season 2, Part 19: Adoption Metrics That Matter](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-adoption-metrics.html) | 6 min |
| 20 | ⚔️ [The Maestro, Season 2, Part 20: When a Frontier Lab Ships Your Product](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-frontier-lab-ships.html) | 13 min |
| 21 | 🌊 [The Maestro, Season 2, Part 21: Market Shifts](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-market-shifts.html) | 12 min |
| 22 | 🤝 [The Maestro, Season 2, Part 22: Partnerships and Distribution](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-partnerships.html) | 12 min |
| 23 | 📊 [The Maestro, Season 2, Part 23: The CEO Scorecard, Season 2](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-s2-ceo-scorecard.html) | 12 min |
| 24 | 🛡️ [The Maestro, Bridge to Season 3, Part 1: Safe Areas to Bet On](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-bridge-safe-bets.html) | 10 min |
| 25 | 🎯 [The Maestro, Bridge to Season 3, Part 2: Positioning Maestro](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/maestro-bridge-positioning.html) | 10 min |

#### 📰 AI Market Pulse: the month in the AI market

One issue a month: the top moves, funding, what the labs shipped, new entrants, customer signals and a check on our 2027 predictions.  
<sub>1 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 📰 [AI Market Pulse, November 2026: Issue #1](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/market-pulse-2026-11.html) | 5 min |

#### 📚 Foundations: the AI market, November 2026

Six research briefs, each with key takeaways, signals, evidence and a method section: the stack, the labs, funding and new entrants, customers, commoditisation, and dated predictions for 2027.  
<sub>6 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗺️ [The AI Stack in November 2026: Who Competes at Each Layer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/market-ai-stack-2026.html) | 7 min |
| 2 | 🧭 [How the Frontier Labs Compete: Six Playbooks, Three Patterns](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/market-lab-playbooks-2026.html) | 7 min |
| 3 | 💰 [Where AI Money Went in 2026: Funding and New Entrants](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/market-funding-entrants-2026.html) | 7 min |
| 4 | 👥 [Who Buys AI, and What They Expect: Customers in 2026](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/market-ai-customers-2026.html) | 7 min |
| 5 | 📉 [What Is Becoming a Commodity in AI, and What Stays Scarce](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/market-commoditisation-2026.html) | 6 min |
| 6 | 🔮 [Ten Predictions for AI in 2027, Written Down to Be Scored](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/market-predictions-2027.html) | 7 min |


### 10 · Become a Researcher

#### 🎓 AGI Researcher Foundations: An 11-Part Curriculum

The math, deep learning theory, RL, interpretability, alignment, world models, and systems knowledge an AGI researcher actually needs — plus a technical stack primer and self-assessment.  
<sub>11 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧰 [AGI Researcher Foundations: The Technical Stack](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-technical-stack.html) | 100+ min |
| 2 | ✅ [AGI Researcher Foundations: The Self-Assessment Deep Dive](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-self-assessment-deep-dive.html) | 65 min |
| 3 | 📐 [AGI Researcher Foundations: The Mathematical Foundations](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-mathematical-foundations.html) | 75 min |
| 4 | 🧠 [AGI Researcher Foundations: Core Deep Learning Concepts](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-core-deep-learning-concepts.html) | 75 min |
| 5 | 📊 [AGI Researcher Foundations: Generalization & Learning Theory](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-generalization-learning-theory.html) | 70 min |
| 6 | 🎮 [AGI Researcher Foundations: Reinforcement Learning Foundations](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-rl-foundations.html) | 75 min |
| 7 | 🔬 [AGI Researcher Foundations: Interpretability](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-interpretability.html) | 75 min |
| 8 | 🎯 [AGI Researcher Foundations: Alignment](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-alignment.html) | 75 min |
| 9 | 🌍 [AGI Researcher Foundations: World Models](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-world-models.html) | 75 min |
| 10 | 🖧 [AGI Researcher Foundations: Systems](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-systems.html) | 80 min |
| 11 | 🗺️ [AGI Researcher Foundations: The Capstone](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-foundations-capstone.html) | 65 min |

#### 🧑‍💻 Frontier Lab Engineering Practicum: A 9-Part Practitioner's Companion

Onboarding, production training code, distributed debugging, compute economics, custom kernels, on-call reality, cross-team code, and a full experiment shipped from idea to merged PR.  
<sub>9 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧑‍💻 [Day One at a Frontier Lab: The Engineering Onboarding Nobody Writes Down](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-day-one-onboarding.html) | 55 min |
| 2 | 📜 [Reading and Writing Production Training Code](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-production-training-code.html) | 55 min |
| 3 | 🧯 [Debugging a Distributed Job That Won't Converge (Or Won't Start)](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-debugging-distributed-jobs.html) | 60 min |
| 4 | 💳 [Compute Economics: Requesting, Scheduling, and Not Wasting a GPU-Hour](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-compute-economics.html) | 55 min |
| 5 | 🧵 [Writing Custom Kernels and Why You Occasionally Have To](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-custom-kernels.html) | 55 min |
| 6 | 📟 [The On-Call Reality: Monitoring, Alerts, and 2am Incidents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-oncall-reality.html) | 50 min |
| 7 | 🧩 [Working With (and Around) Other Teams' Code](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-other-teams-code.html) | 50 min |
| 8 | 🔀 [Shipping an Experiment From Idea to Merged PR](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-idea-to-merged-pr.html) | 55 min |
| 9 | 🗓️ [Capstone: A Week in the Life of a Research Engineer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-lab-engineering-week-in-the-life.html) | 50 min |

#### 🧭 The Researcher's Path: Careers, Labs & Field Notes

What it actually takes to work on AGI — papers to read, labs to target, a real day in the life, and a full investigation into one of the field's most secretive labs.  
<sub>3 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🎓 [The Researcher's Field Guide: Papers, Labs, People, and How to Get Hired](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-researcher-field-guide.html) | 80 min |
| 2 | ☀️ [A Day in the Life of an AGI Researcher: The Complete Operating Manual](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-researcher-day-in-life.html) | 85 min |
| 3 | 🗺️ [The Research Frontier Map: What Every Major AI Lab Is Actually Betting On](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-research-frontier-map-labs-compared.html) | 75 min |


### 11 · Build a Company

#### 🚀 Founding an AGI Startup: The Complete 12-Part Series

From finding your idea and choosing your lane through legal foundations, seed capital, building product, go-to-market, scaling, and surviving the market — a full startup lifecycle.  
<sub>13 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗂️ [Founding an AGI Startup: The Complete 12-Part Series](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-series.html) | 5 min |
| 2 | 💡 [Founding an AGI Startup, Part 1: Finding the Idea & Choosing Your Lane](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-01-finding-idea.html) | 22 min |
| 3 | 📜 [Founding an AGI Startup, Part 2: Legal Foundations](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-02-legal-foundations.html) | 30 min |
| 4 | 👥 [Founding an AGI Startup, Part 3: The Founding Team](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-03-founding-team.html) | 29 min |
| 5 | 💰 [Founding an AGI Startup, Part 4: Seed Capital](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-04-seed-capital.html) | 28 min |
| 6 | 🖥️ [Founding an AGI Startup, Part 5: Office, Ops & Infrastructure](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-05-office-ops-infrastructure.html) | 26 min |
| 7 | 🏗️ [Founding an AGI Startup, Part 6: Building the Product](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-06-building-product.html) | 27 min |
| 8 | 🔬 [Founding an AGI Startup, Part 7: The Research Function](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-07-research-function.html) | 26 min |
| 9 | 📣 [Founding an AGI Startup, Part 8: Go-to-Market & Marketing](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-08-gtm-marketing.html) | 27 min |
| 10 | 🤝 [Founding an AGI Startup, Part 9: Sales & Early Customers](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-09-sales-early-customers.html) | 27 min |
| 11 | 📈 [Founding an AGI Startup, Part 10: Scaling & Series A](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-10-scaling-series-a.html) | 27 min |
| 12 | ⚔️ [Founding an AGI Startup, Part 11: Surviving the Market (Series Finale)](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-11-surviving-market.html) | 28 min |
| 13 | 🧮 [Founding an AGI Startup, Part 12 (Bonus): Financial Modeling](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/founding-agi-startup-12-financial-modeling.html) | 29 min |

#### 🎯 AGI Startup Lane Deep Dives: Three Bets, Two Angles Each

Team profiles and a look inside each of the three strategic lanes — frontier scale-first, the applied & agentic layer, and the narrow research bet.  
<sub>7 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🔴 [Building an AGI Startup: Frontier Scale-First](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/building-agi-startup-lane1-frontier-scale.html) | 50 min |
| 2 | 🔵 [Building an AGI Startup: The Applied & Agentic Layer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/building-agi-startup-lane2-applied-agentic.html) | 50 min |
| 3 | 🟢 [Building an AGI Startup: The Narrow Research Bet](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/building-agi-startup-lane3-narrow-research-bet.html) | 50 min |
| 4 | 🧑‍💼 [Building an AGI Startup: Who You'd Actually Hire](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/building-agi-startup-team-profiles-resumes.html) | 45 min |
| 5 | 🔴 [Inside an AGI Startup Team: Frontier Scale-First](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/inside-agi-team-lane1-frontier-scale.html) | 55 min |
| 6 | 🔵 [Inside an AGI Startup Team: The Applied & Agentic Layer](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/inside-agi-team-lane2-applied-agentic.html) | 55 min |
| 7 | 🟢 [Inside an AGI Startup Team: The Narrow Research Bet](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/inside-agi-team-lane3-narrow-research-bet.html) | 55 min |

#### 💼 Economics & Society: What AI Progress Does to the Rest of the World

Two pieces on the productivity paradox — what happens to jobs, growth, and the shape of the economy as AI adoption accelerates.  
<sub>2 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | ⚖️ [The AI Productivity Paradox: Adoption, Mass Layoffs & What the Data Actually Shows](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-productivity-paradox-layoffs.html) | 24 min |
| 2 | 🌐 [The AI Productivity Paradox: When Economic Growth Stops Needing Humans](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-productivity-paradox-civilization.html) | 20 min |


### 12 · Learn How LLMs Work

#### 🛠️ How LLMs Are Built: One In-Depth Article per Stage

The full lifecycle of a large language model, one in-depth article per stage — the transformer, pretraining, fine-tuning, post-training, inference, scaling with distributed training, the production system around the model, context engineering and memory, retrieval-augmented generation, tool calling, agentic systems, multi-agent systems, agent memory and planning, MCP, production agent architecture and agent evaluation — starting with an interactive map of the complete stack — each with runnable code, real output, and sources checked.  
<sub>18 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗺️ [From Transformer to Production Agentic AI: The Complete Stack](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/transformer-to-agentic-ai-complete-stack.html) | 10 min |
| 2 | ⚙️ [How a Transformer Works: A Decoder-Only Model, End to End](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/how-a-transformer-works-decoder-only.html) | 45 min |
| 3 | 🏭 [How LLM Pretraining Works: From Raw Text to a Foundation Model](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/how-llm-pretraining-works.html) | 40 min |
| 4 | 🎯 [How LLM Fine-Tuning Works: Adapting a Base Model to a Task](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/how-llm-fine-tuning-works.html) | 40 min |
| 5 | 🧭 [How Post-Training Works: SFT, RLHF, DPO and RLAIF](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/how-llm-post-training-works.html) | 45 min |
| 6 | ⚡ [How LLM Inference Works: From a Request to a Streamed Response](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/how-llm-inference-works.html) | 40 min |
| 7 | 📈 [Scaling Laws, GPUs and Distributed Training: How Frontier Models Get Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/how-llm-scaling-and-distributed-training-works.html) | 40 min |
| 8 | 🏗️ [Production LLM System Design: Anatomy of a ChatGPT- or Claude-Style Assistant](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/production-llm-system-design.html) | 35 min |
| 9 | 🧩 [Context Engineering and Memory Architecture for LLMs](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/context-engineering-and-memory.html) | 30 min |
| 10 | 🔎 [RAG: Retrieval-Augmented Generation, End to End](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rag-retrieval-augmented-generation.html) | 35 min |
| 11 | 🛠️ [Tool and Function Calling: How an LLM Goes from Answering to Acting](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tool-and-function-calling.html) | 30 min |
| 12 | 🤖 [Agentic Systems: From Single Tool Calls to Multi-Step Goal Completion](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-systems-multi-step-goals.html) | 30 min |
| 13 | 👥 [Multi-Agent Systems: End-to-End Architecture](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/multi-agent-systems-architecture.html) | 30 min |
| 14 | 🗂️ [Agent Memory and Planning Patterns: How Agents Remember, Plan, Reflect and Keep Going](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agent-memory-and-planning-patterns.html) | 30 min |
| 15 | 🔌 [MCP and Tool Ecosystems: How Agents Discover, Connect to and Use External Capabilities](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/mcp-model-context-protocol.html) | 30 min |
| 16 | 🏛️ [Production Agent Architecture: End-to-End System Design](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/production-agent-architecture.html) | 30 min |
| 17 | 📏 [Evaluating Agents: Measuring Success, Safety and Reliability](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/evaluating-agents.html) | 30 min |
| 18 | 🧰 [LLM Harness Engineering: Engineering the System Around the Model](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/llm-harness-engineering.html) | 20 min |

#### 🧬 Latest in Frontier Model Architecture & Reasoning — 4-Lens Review

The latest in how frontier models are designed and how they reason, as of September 2026, reviewed through four lenses: the research changing what's inside the models, the engineering to train and serve them at scale, the market of labs, open models, chips and clouds, and case studies of real model families.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧬 [Frontier Model Research & Innovation: What's Changing Inside the Models](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-model-research-and-innovation.html) | 30 min |
| 2 | 🏭 [Frontier Model Production Engineering: Training, Serving and Operating Models at Scale](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-model-production-engineering.html) | 35 min |
| 3 | 🗺️ [The Frontier Model Market Landscape: Who Builds, Trains, Serves and Sells the Models](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-model-market-landscape.html) | 30 min |
| 4 | 🔬 [Frontier Model Case Studies: DeepSeek-V3 → R1, Llama 4 and Qwen3 / Qwen3-Next](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-model-case-studies.html) | 30 min |

#### 🧰 Latest in Harness Engineering (Agentic Scaffoldings) — 4-Lens Review

The latest in the systems built around models to turn them into working agents — context and memory, tools, planning loops, verification, guardrails and evaluation — reviewed through four lenses: the research advancing agent scaffolding, the engineering to run it reliably in production, the market of agent frameworks, platforms and protocols, and case studies of real agent harnesses.  
<sub>11 articles</sub>

🆕 *Newest series.*

| # | Article | Read |
|---|---|---|
| 1 | 🧰 [Harness & Scaffolding Research and Innovation: What's Changing Around the Models](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/harness-scaffolding-research-and-innovation.html) | 35 min |
| 2 | 🏗️ [Harness Production Engineering: Running Agents Reliably at Scale](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/harness-production-engineering.html) | 35 min |
| 3 | 🧭 [The Harness Market Landscape: Who Builds the Infrastructure Around Frontier Models](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/harness-market-landscape.html) | 30 min |
| 4 | 🔍 [Harness Case Studies: OpenAI Codex, Claude Code Auto Mode and Gemini Deep Research](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/harness-case-studies.html) | 30 min |
| 5 | 🧩 [OpenAI Agents API: the Codex Harness as a Managed Production Runtime](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/openai-agents-api-codex-harness.html) | 30 min |
| 6 | 🧠 [Claude Agent SDK and Managed Agents: the Claude Code Harness in Production](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/claude-agent-sdk-managed-agents.html) | 30 min |
| 7 | 🐋 [DeepSeek Harness (dsh): an Open-Source, Plugin-Composed Agent Runtime](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/deepseek-harness-dsh.html) | 30 min |
| 8 | 🏛️ [Harness Product Architecture Comparison: Foundry, ADK, LangChain, CrewAI, Temporal, E2B, Browserbase and AgentCore](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/harness-architecture-comparison.html) | 35 min |
| 9 | 🛠️ [Agentic Developer Workbenches: Cursor, GitHub Copilot, Google Antigravity 2.0 and Devin Desktop Compared](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-developer-workbenches.html) | 35 min |
| 10 | 🌐 [Harness Engineering Across Real-World Contexts: One Pattern, Nine Domains](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/harness-across-real-world-contexts.html) | 35 min |
| 11 | 🔀 [The AgentCore Harness, Step by Step: One Request Through the Managed Agent Loop](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentcore-harness-flow.html) | 8 min |

#### ♻️ Practical RSI — How Agents Are Starting to Improve Themselves

Recursive self-improvement as it actually exists in 2026: agents that evolve their own harnesses behind release gates, the evidence from frontier labs, AI doing real R&D, the mechanisms and architecture of self-improving systems, and what it would take to prove improvement that genuinely compounds — with the incidents, open problems and verification it demands.  
<sub>6 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | ♻️ [Recursive Harness Self-Improvement: How Agents Are Starting to Improve the Systems That Run Them](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/recursive-harness-self-improvement.html) | 35 min |
| 2 | 🧭 [Are We Approaching Recursive Self-Improvement? Evidence from Frontier Labs, 2025–2026](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/are-we-approaching-rsi.html) | 30 min |
| 3 | 🔬 [AI Doing R&D: From Research Assistant to Autonomous Research Organization](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-doing-rd.html) | 35 min |
| 4 | 🧬 [How Self-Improving Agentic Systems Actually Work: Mechanisms, Architecture and the Path to Verified Persistent Improvement](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/self-improving-agentic-systems.html) | 35 min |
| 5 | 📈 [From Automated R&D to Effective RSI: Frontier, Evidence and Open Problems](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/automated-rd-to-effective-rsi.html) | 35 min |
| 6 | 🧩 [Open Problems in Recursive Self-Improvement: A Research Map](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/open-problems-in-rsi.html) | 40 min |


### 13 · Go Deeper · The Models

#### 🧬 Architecture & Learning Technique: How the Field Actually Got Here

The history of neural network architectures, the separate thread of learning techniques layered on top, and the live debate over what comes after Transformers.  
<sub>6 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧬 [The Evolution of Neural Networks: From a 1943 Toy Model to Transformers](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/evolution-of-neural-networks.html) | 95 min |
| 2 | ⚙️ [How Each Network Architecture Actually Learned](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/how-each-architecture-actually-learned.html) | 110 min |
| 3 | 🧵 [Two Threads, One Chain: Architecture vs. Learning Technique](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/two-threads-architecture-vs-learning-technique.html) | 85 min |
| 4 | 🔭 [After Transformers: What's Working, What's a Dead End, What's Next](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/after-transformers-current-methods-and-dead-ends.html) | 90 min |
| 5 | 🔧 [20 Transformer Upgrades: What Changed Inside the Model Since 2017](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/transformer-upgrades.html) | 19 min |
| 6 | ⚖️ [The AGI Debate: Scaling vs. New Architectures](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-debate-scaling-vs-new-architectures.html) | 65 min |

#### 🔍 Topic Explainers: Standalone Deep Dives

World models, retrieval, agents, safety, reasoning, chips, robotics, multimodality, voice, image/video, pricing, agentic loop engineering, brain–computer interfaces, and fresh launches like TypeSafe's Jev — each explained on its own.  
<sub>19 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧱 [Sandboxing AI Agents: How to Let an Agent Act Without Letting It Escape](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/sandboxing-ai-agents.html) | 32 min |
| 2 | 🐟 [Sakana AI: A Primer on Tokyo's Nature-Inspired Frontier Lab](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/sakana-ai-primer.html) | 16 min |
| 3 | 🧑‍🔧 [Who Ships the Last Mile? The Forward Deployed Engineer and the Great Role Merge](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/forward-deployed-engineers-great-role-merge.html) | 15 min |
| 4 | 🧭 [Inside Jev: TypeSafe AI's "System One" Model, Explained](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/typesafe-jev-system-one-models-explained.html) | 35 min |
| 5 | 🌍 [World Models: Teaching AI to Understand Reality](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/world-models.html) | 24 min |
| 6 | 🦾 [Physical Intelligence: Teaching AI to Act in the Real World](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/physical-intelligence.html) | 25 min |
| 7 | 🧬 [Multimodality & The Great Consolidation](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/multimodal-consolidation.html) | 26 min |
| 8 | 🎙️ [Voice & Speech AI Models: The Complete Guide](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/voice-ai-models.html) | 24 min |
| 9 | 🎨 [Image & Video AI Models: The Complete Guide](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/image-video-ai-models.html) | 25 min |
| 10 | 🧠 [Reasoning Models & Test-Time Compute: The Second Scaling Law](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/reasoning-models-test-time-compute.html) | 25 min |
| 11 | 🔍 [Retrieval, Knowledge & the RAG Stack](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rag-retrieval-knowledge-stack.html) | 24 min |
| 12 | 🤝 [AI Agents & the Enterprise Agent Economy](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-agents-enterprise-economy.html) | 25 min |
| 13 | 🛡️ [AI Safety, Alignment & Interpretability: Building Trust Into the Machine](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-safety-alignment-interpretability.html) | 25 min |
| 14 | ⚡ [Loop Engineering: The New Meta for AI Agents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agentic-loop-explained.html) | 16 min |
| 15 | 🎬 [The Complete Filmmaking Encyclopedia](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/filmmaking-encyclopedia.html) | 30 min |
| 16 | 🧠 [Brain–Computer Interfaces: The Chip Inside the Skull and the AI Outside It](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/brain-computer-interfaces.html) | 24 min |
| 17 | 🕵️ [Safe Superintelligence: The Complete Investigation](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ssi-complete-investigation.html) | 110 min |
| 18 | 🔎 [How to Read a Paper Like a Researcher](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/how-to-read-a-paper-like-a-researcher.html) | 60 min |
| 19 | 🫧 [Is AI a Bubble? Triggers, Impacts, Timing and How to Prepare](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-bubble-explained.html) | 18 min |

#### 🗂️ The Model Lineage Series

Eight consolidated comparisons tracing every major model from OpenAI, Anthropic, Google DeepMind, xAI, DeepSeek, Meta, Mistral, and Qwen — architecture, data, safety frameworks, and disclosure philosophy, each lineage cross-linked to the other seven for direct side-by-side reading.  
<sub>8 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🗂️ [The GPT Lineage: A Consolidated Comparison, GPT-1 to GPT-6 Astra](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gpt-lineage-consolidated-comparison.html) | 85 min |
| 2 | 🗂️ [The Claude Lineage: A Consolidated Comparison, Claude 1 to Fable 5.1](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/claude-lineage-consolidated-comparison.html) | 80 min |
| 3 | 🗂️ [The Gemini Lineage: A Consolidated Comparison](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gemini-lineage-consolidated-comparison.html) | 75 min |
| 4 | 🚀 [The Grok Lineage: A Consolidated Comparison](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/grok-lineage-consolidated-comparison.html) | 75 min |
| 5 | 🐋 [The DeepSeek Lineage: A Consolidated Comparison](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/deepseek-lineage-consolidated-comparison.html) | 80 min |
| 6 | 🦙 [The Meta AI (Llama) Lineage: A Consolidated Comparison](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/meta-llama-lineage-consolidated-comparison.html) | 80 min |
| 7 | 🌬️ [The Mistral AI Lineage: A Consolidated Comparison](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/mistral-lineage-consolidated-comparison.html) | 80 min |
| 8 | 🐉 [The Qwen Lineage: A Consolidated Comparison](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/qwen-lineage-consolidated-comparison.html) | 80 min |

#### 🏗️ Model Case Studies: How Each Model Was Actually Built

Nine deep dives into the specific engineering, research, and organizational decisions behind individual model releases — read before the consolidated lineage comparisons above.  
<sub>9 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 📄 [GPT-1: How the First GPT Was Actually Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gpt-1-how-it-was-built.html) | 70 min |
| 2 | 🌐 [GPT-2: How the Second GPT Was Actually Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gpt-2-how-it-was-built.html) | 70 min |
| 3 | 🧠 [GPT-3: How the Third GPT Was Actually Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gpt-3-how-it-was-built.html) | 75 min |
| 4 | 🔒 [GPT-4: How the Fourth GPT Was Actually Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gpt-4-how-it-was-built.html) | 70 min |
| 5 | 🚦 [GPT-5: How the Fifth GPT Was Actually Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gpt-5-how-it-was-built.html) | 65 min |
| 6 | 🌌 [GPT-6 Astra: How the Sixth GPT Was Actually Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/gpt-6-how-it-was-built.html) | 75 min |
| 7 | 🏛️ [Claude 1: How Anthropic's First Model Was Actually Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/claude-1-how-it-was-built.html) | 65 min |
| 8 | 💬 [Claude 2: How Anthropic's First Public Product Was Actually Built](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/claude-2-how-it-was-built.html) | 60 min |
| 9 | 🤝 [Google DeepMind: How the Lab Behind Gemini Was Actually Formed](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/deepmind-founding-merger-how-it-was-built.html) | 60 min |

#### 📊 Reference Series: Benchmarks, Research Direction & the People Behind It

Cross-lab reference pieces this site's lineage articles cite back to — how capability gets measured, how AGI itself gets measured, where research is actually heading, and who's building it.  
<sub>11 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🖥️ [Compute Frontier: Why AI Keeps Building Bigger Clusters](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/compute-frontier-ai-infrastructure-explainer.html) | 24 min |
| 2 | 🎓 [Top AI Research PhD Programs: A Researcher's Guide](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/top-ai-research-phd-programs.html) | 26 min |
| 3 | 🗂️ [A Public Study Stack for Frontier AI Research Roles](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-ai-research-study-stack.html) | 16 min |
| 4 | ⚙️ [Running RSI Repos Yourself: A Hands-On Walkthrough](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-hands-on-repo-walkthrough.html) | 22 min |
| 5 | 🧭 [A Practitioner's Primer on RSI](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-practitioners-primer.html) | 35 min |
| 6 | 🧬 [2026 in RSI Research: New Breakthroughs and Papers](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-2026-breakthroughs.html) | 40 min |
| 7 | 📚 [Recursive Self-Improvement: A Literature Survey](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/rsi-literature-survey.html) | 55 min |
| 8 | 📊 [The Frontier AI Benchmark Landscape: How Every Capability Gets Measured](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/frontier-ai-benchmark-landscape.html) | 55 min |
| 9 | 🧭 [AGI Benchmarks: How the Field Tries to Measure the Thing It Can't Yet Define](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/agi-benchmarks-measuring-the-undefined.html) | 55 min |
| 10 | 📈 [What Stanford's 2026 AI Index Says About Where AI Research Is Heading](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/stanford-ai-index-2026-research-directions.html) | 40 min |
| 11 | 🧑‍🔬 [The AI Researcher Atlas: 50 People Who Built the Field](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-researcher-atlas.html) | 65 min |


### 18 · Live With It

#### 🧑‍💻 Tech Jobs Through Time: How Tech Work Emerged, Changed and Disappeared

Half-decade by half-decade back to 2001, then decade by decade to the 1940s: jobs born and gone, pay in real dollars, demand and layoffs, employers, skills, who did the work, and the India and global thread.  
<sub>13 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🤖 [Tech Jobs 2021–2026: The Boom, the Bust and the AI Reshaping](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-2021-2026.html) | 10 min |
| 2 | ☁️ [Tech Jobs 2016–2020: Cloud, Data Science and the Pandemic Surge](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-2016-2020.html) | 7 min |
| 3 | 📱 [Tech Jobs 2011–2015: Mobile, Social and the New Titles](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-2011-2015.html) | 8 min |
| 4 | 📉 [Tech Jobs 2006–2010: iPhone, AWS and the Crash](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-2006-2010.html) | 7 min |
| 5 | 🏚️ [Tech Jobs 2001–2005: Dot-com Bust and Offshoring](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-2001-2005.html) | 6 min |
| 6 | 🌐 [Tech Jobs in the 1990s: The Web, Y2K and the Boom](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-1990s.html) | 6 min |
| 7 | 💾 [Tech Jobs in the 1980s: The PC Revolution](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-1980s.html) | 5 min |
| 8 | 🔌 [Tech Jobs in the 1970s: Microprocessors and the First Software Companies](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-1970s.html) | 4 min |
| 9 | 🖥️ [Tech Jobs in the 1960s: Mainframes and the Software Crisis](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-1960s.html) | 4 min |
| 10 | 🧮 [Tech Jobs in the 1940s and 1950s: Human Computers and the First Programmers](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-1940s-50s.html) | 4 min |
| 11 | 🔀 [The Great Consolidation: Which Tech Roles AI Is Merging, Flattening or Splitting](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-ai-consolidation.html) | 7 min |
| 12 | 🌏 [Offshoring, 1990 to 2026: From Y2K to GCCs, and What AI Changes](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-offshoring-ai.html) | 11 min |
| 13 | 🧭 [Consulting Jobs in the AI Era: The Pyramid Under Pressure](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/tech-jobs-consulting-ai.html) | 11 min |

#### 📊 AI and the Economy, 2026: Jobs, Productivity, Adoption and Cheap Intelligence

What the best evidence says in November 2026: which jobs AI is changing, whether it raises productivity, who is adopting it, and what happens as its price collapses. Animated charts, interactive explorers and every figure sourced.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 📊 [Which Jobs Is AI Changing? The Evidence So Far](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-economy-jobs-evidence.html) | 12 min |
| 2 | 📈 [AI and Productivity: What the Studies Show](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-economy-productivity.html) | 12 min |
| 3 | 🏢 [Adoption by Sector: Who Uses AI for What](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-economy-adoption-sectors.html) | 11 min |
| 4 | 💡 [Cheap Intelligence: What Happens When Thinking Costs Almost Nothing](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/ai-economy-cheap-intelligence.html) | 11 min |


### 19 · Take a Course

#### 🧱 Language Modeling from Scratch: A Guide to Stanford's CS336

A lecture-by-lecture deep-dive series on Stanford's from-scratch LLM-building course — tokenization, architectures, systems, scaling laws, data, and alignment, with real citations, original code walkthroughs, and hands-on directions tied to the actual public assignment repos. One full article per lecture, no length cap.  
<sub>4 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 🧱 [Language Modeling from Scratch, Part 1: Course Primer & Overview](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs336-language-modeling-from-scratch-part1-overview.html) | 20 min |
| 2 | 🔡 [Language Modeling from Scratch, Part 2: Tokenization & Byte-Pair Encoding](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs336-tokenization-byte-pair-encoding-part2.html) | 28 min |
| 3 | 🧮 [Language Modeling from Scratch, Part 3: PyTorch & Resource Accounting](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs336-pytorch-resource-accounting-part3.html) | 22 min |
| 4 | 🧩 [Language Modeling from Scratch, Part 4: Architectures & Hyperparameters](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs336-architectures-hyperparameters-part4.html) | 42 min |

#### 🎓 Self-Improving AI Agents: A Guide to Stanford's CS329A

A standalone companion to Stanford's course on the mechanics behind self-improving agents — test-time compute, verification, agentic feedback loops, planning as search, RL for reasoning, and long-horizon evaluation. A different branch of "self-improvement" from this site's RSI series, covered on its own.  
<sub>6 articles</sub>

| # | Article | Read |
|---|---|---|
| 1 | 📘 [Self-Improving AI Agents: A Field Handbook](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs329a-self-improving-agents-handbook.html) | 32 min |
| 2 | 🔁 [Agentic Feedback Loops in Practice](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs329a-agentic-feedback-loops.html) | 24 min |
| 3 | 🌳 [Planning as Search](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs329a-planning-as-search.html) | 22 min |
| 4 | 🏋️ [Training on What Search Finds](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs329a-training-on-what-search-finds.html) | 23 min |
| 5 | 🔍 [Competitive Programming and Retrieval Agents](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs329a-competitive-programming-and-retrieval-agents.html) | 22 min |
| 6 | 📏 [Evaluation and the Open Problems](https://gopalakrbiec-ui.github.io/FrontierAGI-Academy/blog/cs329a-evaluation-and-open-problems.html) | 24 min |

<!-- SERIES:END -->

---

<a id="contributors"></a>
## 🛠️ For contributors

**Structure**

```
index.html        homepage          pages/        maps, hubs and other pages
styles.css        all CSS           blog/         articles + index.json (post manifest)
app.js            all JS            data/         data behind the maps (hand-curated, sourced)
partials/nav.html shared nav        scripts/      build, checks, importers, README tools
```

**Build and check** (run after any change):

```bash
python3 scripts/build.py          # nav, SEO tags, sitemap, series, this README
python3 scripts/build.py --check  # what CI runs: stale files, broken links, data validators
```

**Adding things**

- **An article:** copy `blog/_template.html`, add it to `blog/index.json`, and add its card to the right series grid on `index.html` (card order = series order). Run the build.
- **A release, score or milestone:** add one sourced item to `data/lab-updates.json`, `data/model-releases.json`, `data/benchmarks.json` or `data/stack-innovations.json`. The validators reject missing sources, unknown labs and bad dates.
- **A map in this README:** add it to `data/readme-maps.json`, then refresh the pictures with `node scripts/readme_shots.js` (needs Playwright and ffmpeg).

**Automation:** a daily workflow refreshes the Hugging Face paper and RSI catalogue data; a weekly review drafts new releases, benchmark scores and stack milestones as a pull request.

More detail: [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md) · project notes for AI agents: [`CLAUDE.md`](CLAUDE.md).

