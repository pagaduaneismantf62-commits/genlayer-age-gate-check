# AgeGateCheck

![logo](logo.svg)

Check whether a claimed minimum age matches the platform's official terms — with a GenLayer Intelligent Contract. The contract fetches the terms page itself (`gl.nondet.web.get`), **extracts the stated minimum age with snippet**, and **compares the claimed minimum age in contract code**. Verdict: **MATCHED / CLAIMED_HIGHER / CLAIMED_LOWER / UNRESOLVED**. The stored record contains the extracted evidence fields, not
just an agreed label. Deterministic parsing runs first; an LLM
extraction with a closed JSON schema is only a fallback. Fetched page
text is fenced as untrusted data in the prompt (prompt-injection
defence); leader and validators each re-fetch and re-extract, and
consensus (`gl.vm.run_nondet_unsafe` custom validator) is on the
extracted evidence plus the code-derived verdict. Storage writes
happen only after consensus.

## Contract

- Source: `contracts/age_gate_check.py` (pinned runner header, no `latest`/`test`)
- Network: GenLayer Studio Next / Studio-dev, chain ID **61997**, RPC `https://studio-dev.genlayer.com/api`, test GEN only
- Contract address: `0xf69509650C56325D0560ed65b79B3995043D737e`
- Explorer: https://explorer-studio-dev.genlayer.com/address/0xf69509650C56325D0560ed65b79B3995043D737e
- Deploy tx: `0xa9224e1e9e29dda277ad079f06e7bffeef2ac03c1a9a74c761fb3c993d956299`
- Write: `check_age_gate(record_id, terms_url, claimed_min_age) -> str` (the verdict label; `record_id` must be unique)
- Views: `get_record(record_id) -> str` (JSON with extracted evidence and comparison fields), `get_count() -> u256`, `list_ids() -> str` (JSON array)
- Demo frontend: `index.html` (GitHub Pages; contract address and demo inputs prefilled; reads are free without a wallet)

## Use it

1. Deploy in GenLayer Studio / with genlayer-js `deployContract` on `studioDevnet`, funding the wallet with free test GEN from the Studio faucet (`sim_fundAccount`), or open the demo page.
2. Call the write method with a fresh unique `record_id` and the official source page URL.
3. Wait for the transaction to be ACCEPTED/FINALIZED and check `txExecutionResult` is success — finalization alone does not prove execution succeeded.
4. Read back with `get_record(record_id)` and inspect the extracted evidence behind the verdict.

## Expected verification result

MATCHED when claimed equals extracted minimum age; CLAIMED_HIGHER / CLAIMED_LOWER when the claim is above/below the extracted age; UNRESOLVED when no minimum age can be extracted.

## Live demo records (Studio Next 61997, verified write + view)

Demo source is Discord's official Terms of Service (users confirm they are at least 13 years old).

| Record ID | Claimed inputs | Verdict | Write tx |
|---|---|---|---|
| `age-20261228-matched` | `https://discord.com/terms, 13` | **MATCHED** | `0x6610e31aba22b07017eded5831066c2e4e2f5ef60ac8723b2cdf91d7b3952c98` |
| `age-20261228-claimed-higher` | `https://discord.com/terms, 18` | **CLAIMED_HIGHER** | `0x5cec6896f3e44846f9f75d2403d2b177c26ce02231d9d9de93ec29adcbbb1caa` |

## Trust model & limits

No oracle and no trusted relayer: validators fetch the same public
source and must converge on the same extracted evidence and verdict.
The verdict is only as good as the source page; content behind a
login or rendered only in images cannot be seen by the fetch and
yields UNRESOLVED. A page that changes later does not rewrite the
stored record — it is a timestamped receipt of what the source showed.
