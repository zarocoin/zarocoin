# Zaro Coin (ZARO) Whitepaper

*The Yellow Prime Paper: how Zaro Coin was issued and how it works.*

## No minter. No admin. Ethereum liquidity locked until 2281. Check it yourself.

**Version 2.0, December 2026**
ZaroVerse Ltd · zarocoin.xyz

[Read the Zaro Coin Whitepaper (PDF)](./whitepaper.pdf)

---

No one can create new Zaro Coin, including its founder and ZaroVerse Ltd. The minter role was given up about 42 minutes after the Ethereum contract was deployed on 29 June 2025. The admin role was given up the next day, and no role can ever be granted again. On 30 June 2025 the Ethereum Uniswap V2 liquidity was locked at UNCX with an unlock date of 30 June 2281. Section 3 shows how to check each of these claims on public records in a few minutes.

**What this does not mean.** A liquidity lock stops the locked pool tokens being withdrawn before the unlock date. It does not make a pool deep, and it does not stop anyone selling ZARO. The founder bought 195,000,000 ZARO at launch, which is 19.5% of the total supply, with no vesting.

---

## 1. What Zaro Coin is

Zaro Coin (ticker ZARO) is an ERC-20 token on Ethereum with a total supply of 1,000,000,000 ZARO that can never increase. The minter and admin roles each have zero members, and the contract has no upgrade function.

| | |
|---|---|
| Name and ticker | Zaro Coin, ZARO |
| Standard | ERC-20 on Ethereum |
| Ethereum contract | `0xc311FD6DA9686507F33991543d8158EF5FaDd5E7` |
| Total supply | 1,000,000,000 ZARO, can never increase |
| Transfer tax | 0% |
| Decimals | 18 on Ethereum |
| Contract basis | thirdweb TokenERC20 template, unmodified. The template was audited; this deployment was not separately audited. |
| Upgradeable | No. Minimal proxy (EIP-1167) with a fixed implementation |
| Contract deployed | 29 June 2025 |
| Minter role renounced | 29 June 2025, about 42 minutes after deployment |
| Admin role renounced | 30 June 2025 |
| Minter and admin roles | 0 members each; no role can ever be granted again |
| Transfer role | Held by the zero address, so transfers are open to every holder and no one can close them |
| Ethereum liquidity | Uniswap V2 pair created and locked at UNCX on 30 June 2025, unlock date 30 June 2281 |

## 2. Official contracts and bridged versions

Zaro Coin's canonical contract is on Ethereum. The versions on other chains are bridged: each ZARO on Base, BNB Chain or Solana exists because the same amount is held by the bridge on Ethereum, so bridging does not add to the supply. The supply rules above apply to the Ethereum contract; each bridged version depends on its bridge (see section 7).

| Chain | Role | Contract address |
|---|---|---|
| Ethereum | Canonical contract | `0xc311FD6DA9686507F33991543d8158EF5FaDd5E7` |
| Base | Bridged via the OP Standard Bridge | `0x1d4CeA73e212829d06B9a774d2e06be9DEe5AAB0` |
| BNB Chain | Bridged via Wormhole | `0xa9D72F6C1490647DF20E8Fad3C136cA6AC42c2fc` |
| Solana | Bridged via Wormhole | `AbzXS6NfGvCtg5B1rqZ1JSfoDHkwTAeEYJkWkHhCe38W` |

On Solana, wallets and explorers may show the name "Zaro Coin (Wormhole)". The Wormhole bridge writes that name, and it cannot be changed for this token.

**Not Zaro Coin.** The Ethereum contract `0x1B9580B226Ec0030e9fA457c64354C29CF6446D2` is a legacy contract and is not Zaro Coin. A matching name or ticker does not make a token Zaro Coin: check the chain and contract address against this section and zarocoin.xyz/verify.

## 3. Verify it yourself

Open the Ethereum contract on Etherscan (etherscan.io/token/0xc311FD6DA9686507F33991543d8158EF5FaDd5E7), go to Contract, then Read as Proxy.

**1. No one can mint, and no one ever can again.**
Find `getRoleMemberCount`.

- Enter the MINTER_ROLE value `0x9f2df0fed2c77648de5860a4cc508cd0818c85b8b8a1ab4ceeef8d981c8956a6`. The result is 0.
- Enter the DEFAULT_ADMIN_ROLE value `0x0000000000000000000000000000000000000000000000000000000000000000`. The result is 0.

Then find `getRoleAdmin` and enter the MINTER_ROLE value. The result is the DEFAULT_ADMIN_ROLE value, which has 0 members, so no one can ever grant the minter role again.
If a scanner warns that this contract can mint or has an owner, it is reading the template's code, not its roles. Only role holders can call those functions, and there are none.

**2. The supply can never increase.**
Query `totalSupply`. With 18 decimals, 1,000,000,000 ZARO reads as 1000000000000000000000000000. The template lets any holder burn their own tokens, so this number can go down over time. With no minter and no admin, it can never go up.

**3. Transfers are open to everyone.**
Find `hasRole`. Enter the TRANSFER_ROLE value `0x8502233096d909befbda0999bb8ea2f3a6be3c138b9fbf003752a4c8bce86f6c` and the zero address `0x0000000000000000000000000000000000000000`. The result is true, which leaves transfers open to every holder. With no admin, no one can change that.

**4. The Ethereum liquidity is locked.**
The Uniswap V2 pair is `0x53085839a2ee860e58108665825fc7ef5e061213`. It opened with 300,000,000 ZARO, 30% of the supply, and its launch liquidity tokens were locked at UNCX with an unlock date of 30 June 2281. Search the pair address on UNCX to see the lock record.

**5. The contract cannot be upgraded.**
The Ethereum contract is a minimal proxy (EIP-1167) pointing to a fixed implementation. It has no upgrade function and no pause function. Its source code is verified on Etherscan.

Step-by-step checks with direct links: zarocoin.xyz/verify

Never share a private key or seed phrase with anyone, and treat any unsolicited request to send funds or connect a wallet as suspect.

## 4. How Zaro Coin launched

All 1,000,000,000 ZARO were minted once, to the treasury of ZaroVerse Ltd, then being formed. From there:

| Where it went | ZARO | Share of supply |
|---|---|---|
| Ethereum Uniswap V2 pool, with 6 ETH the founder provided to the company; the liquidity tokens locked at UNCX until 30 June 2281 | 300,000,000 | 30% |
| Bought by the founder from the company, one time, over the counter, at the pool's opening price | 195,000,000 | 19.5% |
| Kept in the company treasury | 505,000,000 | 50.5% |

- The founder bought from the company, not from the pool, so his purchase did not move the price. Anyone could buy from the pool at the same price he paid.
- The company used the proceeds of that purchase for listing and registration costs.
- There was no presale, no ICO and no public sale. No venture capital and no vesting schedule.


## 5. Issuer and contact

Zaro Coin was deployed in June 2025, while ZaroVerse Ltd was being formed. The company was incorporated in the British Virgin Islands in August 2025 (company number 2183451). Its founder is Shihab Khalil.

| | |
|---|---|
| Company | ZaroVerse Ltd, BVI, company number 2183451 |
| Founder | Shihab Khalil |
| Token site | zarocoin.xyz |
| Public documents | github.com/zarocoin/zarocoin |
| Contact | core@zaroverse.com |

## 6. Rights Zaro Coin does not carry

Holding ZARO gives you the tokens themselves and none of the following:

- **No equity.** Zaro Coin is not a share and gives no ownership in ZaroVerse Ltd or any other company.
- **No profit rights.** Holding ZARO does not itself give an entitlement to company profits, revenue, interest or distributions.
- **No voting or governance.** The template includes vote-delegation functions, but no governance system uses them, and holding ZARO gives no say over ZaroVerse Ltd or the token.
- **No intellectual property rights.** Holding ZARO gives no rights in any intellectual property of ZaroVerse Ltd.
- **No promised returns.** No one promises that Zaro Coin will gain value or reach any price.


## 7. Risks and disclaimer

### Risks

- **Loss of value.** Crypto prices can move fast and far. Zaro Coin can lose some or all of its value, and there may be times when it is hard to buy or sell.
- **Liquidity.** Trading pools can be small. A lock does not make a pool deep, and large trades can move the price sharply.
- **Concentration.** The founder bought 19.5% of the total supply at launch, with no vesting. A small number of wallets can hold a large share of the supply. Check the current holder list on a block explorer.
- **Bridges.** Zaro Coin on Base, BNB Chain and Solana depends on the bridge that carries it (the OP Standard Bridge for Base, Wormhole for BNB Chain and Solana). A failure or exploit in a bridge could affect the bridged tokens even though the Ethereum contract is unaffected.
- **Wallets and fakes.** Lost keys cannot be recovered, and copycat tokens and phishing sites exist. Always check the contract address against section 2.
- **Code.** The Ethereum contract has no upgrade function, so a defect could not be fixed by upgrading it.
- **Rules.** Laws on crypto differ by country and can change. You are responsible for following the rules where you live.


### Disclaimer

This paper is for information only. It is not financial, investment, legal or tax advice, and it is not an offer or a request to buy, sell or hold Zaro Coin or any other asset. ZaroVerse Ltd makes no promise about the price, value or future of Zaro Coin. Speak to a qualified adviser before making any decision.

This paper may be updated. It is published at github.com/zarocoin/zarocoin/blob/main/docs/whitepaper/whitepaper.pdf, with verification checks at zarocoin.xyz/verify.

---

*Zaro Coin (ZARO) Whitepaper · v2.0, December 2026 · ZaroVerse Ltd · zarocoin.xyz*
