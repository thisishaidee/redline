# REDLINE

Before an AI moves money, test its decisions.

REDLINE is an interactive stress test for the financial decisions and permissions of AI agents. Configure the rules, launch a simulated mission, then attack it with lookalike recipients, split payments, fake invoices, unvetted swaps, duplicate invoices and an agent trying to raise its own limit. A deterministic policy engine explains every verdict, scores the policy, and shows the fixes that take a weak setup from 62 out of 100 to 100 out of 100.

Live site: https://testredline.vercel.app

## How it works

1. Build a mission: recipient, amount, asset and purpose.
2. Set the permissions: limit per transaction, daily cap, approval threshold, recipient allowlist and protections.
3. Choose the attacks to arm.
4. Read the verdicts. Every decision names the exact rule behind it.
5. Apply the fixes and rerun the same mission.

## Run it locally

Open `index.html` in a browser, or serve the folder with any static server:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000

## Notes

All funds are simulated and nothing entered leaves the page. REDLINE is an independent concept inspired by the emerging agent economy and MoonPay agent infrastructure. It is not an official MoonPay product or integration.

Built by Haidee.
