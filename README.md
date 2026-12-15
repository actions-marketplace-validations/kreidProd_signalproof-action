# SignalProof Checkout Tracker & PCI 4.0.1 Check

External CI/CD regression check for ecommerce checkouts. Detects:

- Pre-consent marketing trackers firing before visitor opt-in
- Trackers still firing after opt-out or `Sec-GPC: 1`
- Checkout scripts missing PCI DSS 4.0.1 Req 6.4.3 / 11.6.1 SRI hashes

Powered by [`signalproof-scan`](https://www.npmjs.com/package/signalproof-scan) and [SignalProof](https://reports.rebootmedia.us).

## GitHub Actions Usage

```yaml
- name: Checkout Tracker & PCI 4.0.1 Script Regression Check
  uses: kreidProd/signalproof-action@v1.0.0
  with:
    domain: yourstore.com
    fail-on-exposure: "true"
```

## CLI Usage

```bash
npx signalproof-scan yourstore.com --fail-on-exposure
```

## Remediation Guides

See [50 Checkout Tracker, GPC & PCI 4.0.1 Fix Guides](https://reports.rebootmedia.us/guides).
