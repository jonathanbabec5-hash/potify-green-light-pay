# Green Light Pay Consumer

## Find your way in

| If you are… | Start here | Try this |
| --- | --- | --- |
| A shopper or merchant | [Inspect a sample receipt](#a-tee-purchase-in-demo-usd) | Walk through a fictional basket and confirmation. |
| A developer | [Inspect the demo checks](tests/demo.test.cjs) | Follow the journal entries and duplicate-confirmation behavior. |
| A wallet builder | [Explore wallet connection](https://github.com/jonathanbabec5-hash/potify-glp-wallet-connect) | Review the separate balance-reading component and mock tests. |

[Complete repository directory tree](docs/DIRECTORY.md)

## A tee purchase in demo USD

After a fictional $12 send, the [demo fixture](tests/demo.test.cjs) buys one POTIFY Field Tee. Its shop price is $28.00 with USD selected.

| Receipt line | Amount |
| --- | ---: |
| Shopper balance before purchase | $113.00 |
| Consumer journal entry | −$28.00 USD |
| Demo merchant journal entry | +$28.00 USD |
| Shopper balance after purchase | $85.00 |

The two journal entries sum to **$0.00**. Confirming the finished purchase again leaves the balance at **$85.00** and the purchase count at **one**. To try the keypad and shop yourself, follow the [local setup](#setup-and-usage).

## Which balance did the receipt change?

A shopper should be able to put a finger on the confirmation screen and say what moved. Green Light Pay Consumer gives a product team a fictional basket and a keypad so that question can be asked before anyone brings real money to the counter.

Follow a simulated purchase in the [consumer demo](GreenLight_Pay_Consumer_Demo.html) beside the [journal checks](tests/demo.test.cjs). Separate what the keypad displays from the asset debited and the journal entries that must balance. A wallet balance read is another operation again.

Try the same fictional confirmation twice and account for the resulting entries. Quote the label that made this clear or propose one better label. Provider clearance, settlement and custody remain unverified. Green Light Pay has separate finances, contracts and governance from POTIFY.

**Working sandbox and reference source.** Let a shopper try a keypad, send to a handle and buy a sample item in one flow.

### Setup and usage

Use Node.js 24 for the included checks. Use Python 3 for the local static preview. The dependencies for the separately scoped Next.js reference are in nextjs-reference/package.json.

```sh
python3 -m http.server 8000 --bind 127.0.0.1 --directory .
```

Complete the sample basket. Open http://127.0.0.1:8000/GreenLight_Pay_Consumer_Demo.html in a browser. 

### Developer entry points

The consumer demo posts balanced fictional journal entries. A separate wallet reader shows balances. The Next.js reference illustrates provider boundaries. Explore `nextjs-reference/`, `reference/`, `tests/` in the full tree.

### Verification

The fixture tests covered keypad entry, simulated purchases and sends, a balanced journal, duplicate confirmation prevention, mock wallets and source/embed parity.

```sh
node tests/demo.test.cjs
node tests/wallet.test.cjs
node tests/embed.test.cjs
```

### Release scope

Production funding, provider approval, custody, conversion and settlement remain unverified. GLP has separate finances and governance. GreenLight_Pay_Consumer_Starter.zip, November 24. Includes the AmountPad component from the original archive and the distinct simulated consumer and read-only wallet paths. The nested Next.js project is an engineering reference. Main website public-facing GLP integration screen recovered from potify-website at b40b28683e548a04619f1e018814dd91aec1256d. July reference server is a separate non-canonical historical project.

[Technical whitepaper](docs/WHITEPAPER.md) · [Marketing and sales plan](docs/MARKETING.md) · [Dated developer log](docs/BUILD-LOG.md)

Existing asset and code terms remain applicable. Public access to a recording, illustration, brand or manuscript does not itself grant commercial reuse rights.
