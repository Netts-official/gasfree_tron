# GasFree or TRON Energy for a USDT transfer?

Start with the address that holds your USDT. A wallet can show both an ordinary
TRON account and a GasFree account. Creating one does not move tokens between them.

| Question | GasFree permit transfer | Ordinary TRC-20 transfer |
| --- | --- | --- |
| Where are the tokens? | GasFree account | Ordinary sending address |
| Who submits the transfer? | A provider acts on a signed authorization | The wallet broadcasts the signed transaction |
| What does the sender pay? | The quoted service fee in a supported token, plus any applicable activation charge | Energy and Bandwidth from available resources, plus any TRX burned and any rental cost |
| What if the sender has no TRX? | Check support and the full token amount including fees | Verify enough of both resources are available and that any other charges are covered |

## When the funds are in a GasFree account

1. Check the network, token, amount and recipient in the wallet.
2. Read the activation fee and transfer fee in the quote. Compare the total
   with the available token balance. A first permit transfer can include activation.
3. Review the fee limit, provider and validity of the authorization. Check
   the provider status and the on-chain result before retrying a pending transfer.

The [unofficial developer reference](../index.html) describes the permit fields.
The [TronLink user guide](https://support.tronlink.org/hc/en-us/articles/38903684778393-GasFree-User-Guide)
shows the wallet flow. Other wallets can differ.

## When the funds are at an ordinary address

A standard USDT transfer calls a contract. Energy pays for computation and
Bandwidth covers transaction bytes. If the destination currently holds USDT,
the Energy estimate can be lower than when it holds zero USDT. A previously
used address can have zero USDT today. Check the balance at the time of estimation.

- Estimate the transfer in the wallet or with the [Netts USDT calculator](https://netts.io/tools/converter/).
  Only share public addresses if you are comfortable disclosing the pair to the service.
- Check the sending account's available Energy and Bandwidth, including delegation.
  If both resources already cover the transaction, buying more may be unnecessary.
- If renting, confirm delegation to the **sending address** before signing.
  Energy alone cannot pay for Bandwidth. Moving funds into a GasFree account
  from an ordinary account is itself a transaction that may require resources.

## Compare like for like

Suppose a wallet estimates 64,285 Energy and the sender has 60,000 available.
At an illustrative 100 SUN per missing unit, the uncovered 4,285 units cost
0.4285 TRX if the sender has enough TRX and the fee limit permits execution.
A 65,000-unit package at an illustrative 30 SUN per unit costs 1.95 TRX.
In this example the rental costs more for one call. With no Energy available,
the same call would burn 6.4285 TRX for Energy alone.

Add Bandwidth and any other charges separately. Compare the two routes in
one currency at the same time, including any extra transfer required to move
funds. Never treat a GasFree quote in USDT as a price in TRX.

For ordinary transfers see [TRON resource charging rules](https://developers.tron.network/docs/paying-for-resources)
and [the Netts guide to Energy estimates](https://doc.netts.io/tron/how-to-find-out-how-much-energy-is-needed-for-a-transaction).
Netts offers Energy rental. Its [published prices](https://netts.io/pricing.php) are provider quotes and can change.
