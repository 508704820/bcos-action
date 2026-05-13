# BCOS v2 GitHub Action

Run [Beacon Certified Open Source](https://rustchain.org/bcos) verification on any repository.

## Usage

```yaml
steps:
  - uses: actions/checkout@v4
  
  - name: BCOS v2 Scan
    id: bcos
    uses: Scottcjn/bcos-action@v1
    with:
      tier: 'L1'           # Certification tier: L0, L1, L2
      reviewer: 'your-name' # Optional reviewer identifier
      path: '.'            # Path to scan
    
  - name: Use results
    run: |
      echo "Trust Score: ${{ steps.bcos.outputs.trust_score }}"
      echo "Tier Met: ${{ steps.bcos.outputs.tier_met }}"
      echo "Certificate ID: ${{ steps.bcos.outputs.cert_id }}"
```

## Inputs

| Input | Description | Required | Default |
|-------|-------------|----------|---------|
| `tier` | Certification tier (L0, L1, L2) | No | `L0` |
| `reviewer` | Reviewer name or identifier | No | `''` |
| `node-url` | RustChain node URL for on-chain anchoring | No | `''` |
| `path` | Path to scan | No | `'.'` |
| `fail-on-tier` | Fail if minimum tier not met | No | `'false'` |

## Outputs

| Output | Description |
|--------|-------------|
| `trust_score` | BCOS trust score (0-100) |
| `cert_id` | Certificate ID (BLAKE2b hash) |
| `tier_met` | Achieved tier (L0, L1, L2) |

## Trust Score Breakdown

| Category | Max Points |
|----------|-----------|
| License Compliance | 20 |
| Vulnerability Scan | 25 |
| Static Analysis | 20 |
| SBOM Completeness | 10 |
| Dependency Freshness | 5 |
| Test Evidence | 10 |
| Review Attestation | 10 |
| **Total** | **100** |

## Tier Thresholds

- **L0** ≥ 40 — Basic certification
- **L1** ≥ 60 — Standard certification (+ human Ed25519 signature)
- **L2** ≥ 80 — Gold certification (+ human Ed25519 signature)

## PR Comment

When run on a pull request, the action automatically posts a comment with the scan results:

```
## BCOS v2 Scan Results

| Metric | Value |
|--------|-------|
| Trust Score | 72/100 |
| Tier Met | L1 |
| Certificate ID | abc123... |
```

## Full Workflow Example

```yaml
name: BCOS Certification

on:
  pull_request:
    branches: [main]

jobs:
  certify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: BCOS v2 Scan
        id: bcos
        uses: Scottcjn/bcos-action@v1
        with:
          tier: 'L1'
          reviewer: ${{ github.actor }}
          fail-on-tier: 'true'
      
      - name: Anchor to RustChain
        if: steps.bcos.outputs.cert_id
        run: |
          echo "Anchoring ${{ steps.bcos.outputs.cert_id }} to RustChain..."
          # Add your RustChain anchoring logic here
```

## License

MIT
