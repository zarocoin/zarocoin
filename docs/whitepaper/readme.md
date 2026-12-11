# Zaro Coin (ZARO) Whitepaper

*How Zaro Coin was issued and how it works.*

## No minter. No admin. Launch liquidity on Ethereum locked until 2281. Check it yourself.

**Version 2.1, 11 December 2026**
ZaroVerse Ltd · zarocoin.xyz

*Version 2.1 corrects the description of the founder's purchase and adds detail on the company treasury, bridges and the legal status of this paper.*

[Read the Zaro Coin Whitepaper (PDF)](./whitepaper.pdf)

---

No one can create new Zaro Coin on its Ethereum contract, including its founder and ZaroVerse Ltd. Bridged versions on other chains are issued by third-party bridges (see section 2). The minter role was given up about 42 minutes after the Ethereum contract was deployed on 29 June 2025. The admin role was given up the next day, and no role can ever be granted again. On 30 June 2025 the launch liquidity tokens of the Ethereum Uniswap V2 pool were locked at UNCX with an unlock date of 30 June 2281. Section 3 shows how to check each of these claims on public records in a few minutes.

**What this does not mean.** The lock covers only the launch liquidity tokens of the Ethereum Uniswap V2 pool, which opened with 300,000,000 ZARO and 6 ETH. It stops those pool tokens being withdrawn before the unlock date. It does not make the pool deep, it does not cover any other pool or any other chain, and it does not stop anyone selling Zaro Coin. At launch the founder bought 195,000,000 ZARO, which is 19.5% of the total supply, and ZaroVerse Ltd kept 505,000,000 ZARO, which is 50.5%. Neither holding had a lock or vesting, and Zaro Coin held by either could be sold at any time.

---

## 1. What Zaro Coin is

Zaro Coin (ticker ZARO) is an ERC-20 token on Ethereum with a total supply of 1,000,000,000 ZARO that can never increase. The minter and admin roles each have zero members, and the contract has no upgrade function.

| | |
|---|---|
| Name and ticker | Zaro Coin, ZARO |
| Standard | ERC-20 on Ethereum |
| Ethereum contract | `0xc311FD6DA9686507F33991543d8158EF5FaDd5E7` |
| Total supply | 1,000,000,000 ZARO, can never increase |
| Token transfer fee | None in the contract. Network and exchange fees still apply. |
| Decimals | 18 on Ethereum |
| Contract basis | thirdweb TokenERC20 template, unmodified. This deployment has not been audited. |
| Upgradeable | No. Minimal proxy (EIP-1167) with a fixed implementation |
| Contract deployed | 29 June 2025 |
| Minter role renounced | 29 June 2025, about 42 minutes after deployment |
| Admin role renounced | 30 June 2025 |
| Minter and admin roles | 0 members each; no role can ever be granted again |
| Transfer role | Held by the zero address, so transfers are open to every holder and no one can close them |
| Ethereum liquidity | Uniswap V2 pair created on 30 June 2025; its launch liquidity tokens locked at UNCX, unlock date 30 June 2281 |

## 2. Official contracts and bridged versions

Zaro Coin's canonical contract is on Ethereum. The versions on other chains are bridged. Each bridge is designed to hold Zaro Coin on Ethereum and issue the same amount on the other chain, so that bridging does not add to the total supply. The bridged tokens are issued and removed by the bridge contracts, which are run by third parties and are not controlled by ZaroVerse Ltd. The supply rules above apply only to the Ethereum contract. Each bridged version depends on its bridge working as designed (see section 7).

| Chain | Role | Contract address |
|---|---|---|
| Ethereum | Canonical contract | `0xc311FD6DA9686507F33991543d8158EF5FaDd5E7` |
| Base | Bridged via the OP Standard Bridge | `0x1d4CeA73e212829d06B9a774d2e06be9DEe5AAB0` |
| BNB Chain | Bridged via Wormhole | `0xa9D72F6C1490647DF20E8Fad3C136cA6AC42c2fc` |
| Solana | Bridged via Wormhole | `AbzXS6NfGvCtg5B1rqZ1JSfoDHkwTAeEYJkWkHhCe38W` |

On Solana, wallets and explorers may show the name "Zaro Coin (Wormhole)". The Wormhole bridge writes that name, and ZaroVerse Ltd cannot change it.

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
The Uniswap V2 pair is `0x53085839a2ee860e58108665825fc7ef5e061213`. It opened with 300,000,000 ZARO, 30% of the supply, and 6 ETH. Its launch liquidity tokens were locked at UNCX with an unlock date of 30 June 2281. The lock relies on the UNCX locker contract, a third-party contract that ZaroVerse Ltd does not control. Search the pair address on UNCX to see the lock record.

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

- The founder bought from the company, not from the pool, in one private purchase at the pool's opening price. Because the purchase did not go through the pool, it did not move the pool price. The pool opened at that same price, but each purchase from a pool raises its price, so buying the same amount through the pool would have cost much more. This was a transaction between the company and its own founder.
- The company used the proceeds of that purchase for listing and registration costs, for example the CoinMarketCap listing. Zaro Coin is not listed on any centralized exchange.
- There was no presale, no ICO and no public sale. No venture capital and no vesting schedule.

**The company treasury.** At launch 505,000,000 ZARO, 50.5% of the supply, stayed with ZaroVerse Ltd, with no lock or vesting. Zaro Coin held by ZaroVerse Ltd can be held, moved, used or sold, and sales could lower the price. This section describes the launch. Current balances can differ, so check the holder list on a block explorer.


## 5. Issuer and contact

Zaro Coin was deployed in June 2025, while ZaroVerse Ltd was being formed. The company was incorporated in the British Virgin Islands in August 2025.

| | |
|---|---|
| Company | ZaroVerse Ltd, British Virgin Islands |
| Token site | zarocoin.xyz |
| Public documents | github.com/zarocoin/zarocoin |
| Contact | core@zaroverse.com |

## 6. Rights Zaro Coin does not carry

Holding Zaro Coin gives you the tokens themselves and none of the following:

- **No equity.** Zaro Coin is not a share and gives no ownership in ZaroVerse Ltd or any other company.
- **No profit rights.** Holding Zaro Coin gives no right to company profits, revenue, interest, dividends or distributions.
- **No voting or governance.** The template includes vote-delegation functions, but no governance system uses them, and holding Zaro Coin gives no say over ZaroVerse Ltd or the token.
- **No intellectual property rights.** Holding Zaro Coin gives no rights in any intellectual property of ZaroVerse Ltd.
- **No promised returns.** No one promises that Zaro Coin will gain value or reach any price.
- **No claim on the company.** ZaroVerse Ltd has no obligation to redeem, buy back or exchange Zaro Coin.


## 7. Risks and disclaimer

### Risks

- **Loss of value.** Crypto prices can move fast and far. Zaro Coin can lose some or all of its value, and there may be times when it is hard to buy or sell.
- **Liquidity.** Trading pools can be small. A lock does not make a pool deep, and large trades can move the price sharply.
- **Concentration.** At launch the founder bought 19.5% of the total supply and ZaroVerse Ltd kept 50.5%, so the founder and the company together held 70%. Neither holding had a lock or vesting. Large sales by any holder could push the price down sharply, especially in a small pool. Check the current holder list on a block explorer.
- **Bridges.** Zaro Coin on Base, BNB Chain and Solana depends on the bridge that carries it (the OP Standard Bridge for Base, Wormhole for BNB Chain and Solana). A failure or exploit in a bridge could leave bridged tokens without backing, frozen or worthless, even though the Ethereum contract is unaffected. ZaroVerse Ltd does not control any of the bridges and cannot fix or reverse a bridge failure.
- **Wallets and fakes.** Lost keys cannot be recovered, and copycat tokens and phishing sites exist. Always check the contract address against section 2.
- **Code.** The Ethereum contract has not been audited as deployed and has no upgrade function, so a defect could not be fixed. With no admin, no one can freeze, reverse or recover tokens that are lost, stolen or sent to the wrong address.
- **Rules.** Laws on crypto differ by country and can change. A regulator could take a different view of Zaro Coin from the one in this paper, and exchanges or wallets could restrict access to it. You may owe tax. You are responsible for following the rules where you live.
- **Third parties and support.** Zaro Coin trades only on decentralized exchanges run by third parties, and ZaroVerse Ltd does not control them. ZaroVerse Ltd has no obligation to support Zaro Coin, provide liquidity or keep its website and documents online.


### Disclaimer

This paper is for information only. It describes how Zaro Coin was issued and how its Ethereum contract works at the version date shown above.

It is not a prospectus or an offering document, and it is not a crypto-asset white paper under the EU Markets in Crypto-Assets Regulation (Regulation (EU) 2023/1114). The word "Whitepaper" in the title is used in its ordinary industry sense. No regulator in any country has reviewed or approved this paper or Zaro Coin.

It is not financial, investment, legal or tax advice, and it is not an offer or an invitation to buy, sell or hold Zaro Coin or any other asset. ZaroVerse Ltd does not offer Zaro Coin for sale to the public. Zaro Coin trades only on decentralized exchanges run by third parties, which ZaroVerse Ltd does not operate or control.

This paper is not directed at anyone in a country where publishing it, or buying, holding or selling Zaro Coin, would be against the law or would need a registration or licence that is not in place. It is not directed at anyone who is subject to sanctions. You are responsible for checking the rules where you live.

ZaroVerse Ltd makes no promise about the price, value, liquidity or future of Zaro Coin, and has made no commitment to develop, support, list or promote it.

Statements that something "cannot" or "can never" happen describe the Ethereum contract as deployed and the public records at the version date. They are not statements about bridges, exchanges, other contracts or the networks themselves.

Speak to a qualified adviser before making any decision.

The English version of this paper is the only official version.

This paper may be updated. It is published at github.com/zarocoin/zarocoin/blob/main/docs/whitepaper/whitepaper.pdf, with verification checks at zarocoin.xyz/verify.

---

*Zaro Coin (ZARO) Whitepaper · v2.1, 11 December 2026 · ZaroVerse Ltd · zarocoin.xyz*
