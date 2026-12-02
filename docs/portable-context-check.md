# Portable DCF and J-Space check

This check uses only public source and a temporary workspace. It verifies that DCF can index and navigate an independent Git repository and compile a read-only J-Space context capsule. It makes zero model calls.

## Run

Use Git, Python 3.11 or newer and a shell. The package install uses the dependencies declared by DCF.

```sh
set -eu
work=$(mktemp -d)
git clone https://github.com/nokiyliao/deep-context-federation.git "$work/dcf"
git -C "$work/dcf" checkout --detach 08eb3665a07c2c26d0e8dc119a13e72764e8e724
git clone --depth 1 --branch 8.1.8 https://github.com/pallets/click.git "$work/click"
test "$(git -C "$work/click" rev-parse HEAD)" = 934813e4d421071a1b3db3973c02fe2721359a6e
python3 -m venv "$work/venv"
"$work/venv/bin/python" -m pip install "$work/dcf"

mkdir -p "$work/click/config/contracts"
cp "$work/dcf/examples/runtime_v2/dcf_v2_contract.json" \
   "$work/dcf/examples/runtime_v2/repo_surface_boundary_governance_v1.json" \
   "$work/click/config/contracts/"
export CHECK_ROOT="$work"
"$work/venv/bin/python" - <<'PY'
import json
import os
from pathlib import Path

root = Path(os.environ["CHECK_ROOT"])
example = root / "dcf/examples/runtime_v2/action.read.json"
action = json.loads(example.read_bytes())
action["read_scopes"] = ["src/click/core.py"]
action["mission"]["objective"] = "Inspect Click command dispatch"
(root / "action.json").write_text(json.dumps(action) + "\n", encoding="utf-8")
PY

dcf="$work/venv/bin/dcf"
"$dcf" runtime refresh --repo-root "$work/click" --runtime-root "$work/index" \
    --json > "$work/refresh.json"
"$dcf" runtime query --repo-root "$work/click" --runtime-root "$work/index" \
    --capability source-navigation --target src/click/core.py \
    --json > "$work/navigation.json"
"$dcf" runtime verify --repo-root "$work/click" --runtime-root "$work/index" \
    --json > "$work/verify.json"
"$dcf" runtime compile-jspace --repo-root "$work/click" --runtime-root "$work/index" \
    --surface-id application_source --action-json "$work/action.json" \
    --output "$work/jspace.json" --capsule-output "$work/capsule.json" \
    --json > "$work/compile.json"
git -C "$work/click" diff --exit-code

"$work/venv/bin/python" - <<'PY'
import json
import os
from pathlib import Path

root = Path(os.environ["CHECK_ROOT"])
refresh, navigation, verify, compiled, capsule = (
    json.loads((root / name).read_bytes())
    for name in ("refresh.json", "navigation.json", "verify.json", "compile.json", "capsule.json")
)
if (
    refresh["status"] != "published"
    or navigation["domain_verdict"] != "pass"
    or navigation["target"] != "src/click/core.py"
    or verify["status"] != "pass"
    or compiled["status"] != "compiled"
    or capsule["schema_version"] != "task_context_capsule_v1"
    or capsule["dcf_generation"]["repo_head"] != "934813e4d421071a1b3db3973c02fe2721359a6e"
    or refresh["generation_id"] != navigation["generation_id"]
    or refresh["generation_id"] != compiled["dcf_generation_id"]
    or refresh["generation_id"] != capsule["dcf_generation"]["generation_id"]
):
    raise SystemExit("Portable context check did not pass")
print(json.dumps({
    "fixture": "pallets/click",
    "fixture_commit": "934813e4d421071a1b3db3973c02fe2721359a6e",
    "dcf_commit": "08eb3665a07c2c26d0e8dc119a13e72764e8e724",
    "target": "src/click/core.py",
    "status": "pass",
    "capsule_schema": capsule["schema_version"],
    "model_calls": 0,
}, indent=2))
PY
```

The final JSON is the shareable result. The raw generation, navigation, and capsule files stay in the temporary workspace because they can contain absolute paths and local generation identities.

## Reference result

Click 8.1.8 at the pinned commit completed refresh, source navigation, generation verification and compilation in an isolated checkout. The capsule used `task_context_capsule_v1`. The two public example contracts were the only project setup. This check measures portability of the context pipeline. Evaluation of model time, quality and token use requires a separate paired coding workload.
