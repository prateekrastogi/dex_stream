# Chapter 2: Markets, orders and rules

*Sources: H1, H2, H3, H4, H5, H6, H7, B1, B3, C1, G2, L0, L2*

The same offer has a different meaning in an opening auction, a continuous book and a private message to a bond investor. The first can trade at a common clearing price, the second joins a priority queue, and the third may be an indication that the dealer will revise once it knows the requested size. A fill model must start with the commitment each message creates. [H4 pp. 68–73; H5 pp. 89–96; H6 pp. 116–126; B3 pp. 44–46; C1 pp. 21–25; G2 pp. 30–34; L0 pp. 9–11]

## 2.1 What can be transferred

When a railway issues a share, the company receives capital. A later buyer pays the departing shareholder and leaves the construction funds in place. Resale lets a saver finance a project that outlasts the saver’s own holding period. An underwriter acting on best efforts searches for subscribers. One guaranteeing the issue price takes the unsold securities into inventory. [H3 p. 39; C1 pp. 17–19; G2 pp. 15–17]

Ordinary shares convey votes and a residual claim after creditors. A bond promises interest and principal, subject to default and the value of collateral. Preferred shares can rank ahead of ordinary dividends but below debt in liquidation. A convertible gives its holder a right to exchange debt for shares. The issuer’s name alone cannot establish that a trade in one instrument hedges another. [H3 pp. 39–44; C1 pp. 17–18; G2 pp. 30–32]

Closed-end fund shares trade against a fixed asset pool, so their price can diverge from net asset value, the fund’s assets less its liabilities, divided by shares outstanding. An open-end mutual fund issues or redeems at the net asset value struck after the close. Exchange-traded fund shares trade continuously, while creation and redemption against the underlying basket require blocks. An individual share and a redeemable block thus have different exits. A hedge fund can restrict ownership to accredited investors while trading its own portfolio publicly. [H3 pp. 39–40; C1 pp. 17–19]

A spot contract specifies what is deliverable. Commodity grade and agreed quality adjustments make separate units interchangeable. A warehouse receipt can transfer title without moving the metal or grain. A forward binds both sides to a future exchange. A standardized, centrally cleared future can be closed by trading with a different counterparty. Daily variation margin means price changes can create cash needs well before delivery. [H1 pp. 4–5; H3 pp. 38–42; C1 pp. 18–19; L0 p. 11]

A call grants a right to buy at the strike and a put a right to sell. The writer owes performance on exercise. European exercise occurs at expiry, American exercise can occur earlier, and settlement may deliver the underlying or its cash equivalent. A swap exchanges payment streams. Traders can create long and short derivative positions in pairs, while only the issuer creates new company shares. A grower’s short future offsets its crop exposure; the same contract sold without a crop creates exposure. [H3 pp. 39–44; C1 p. 19]

Early exchanges enforced promises by making valuable floor membership conditional on compliance. Public oversight helped rebuild confidence after the Depression. Protected national exchanges could also charge high fees, prompting institutions to seek competing dealers and press for changes to commissions. Communications technology and competition eventually let one share trade on multiple venues. Listing identifies the security, while the execution venue determines its matching rules. [H1 pp. 4–5; C1 p. 17; G2 pp. 15–22]

## 2.2 Writing the instruction

An order delegates authority over instrument, side, quantity, price, time and disclosure. A market buy authorizes the available price on arrival. A limit caps a purchase or sets a floor on a sale. Eligibility conditions can be enforced immediately by the engine. A cancellation sent after the trader changes its mind leaves the original order exposed until the cancellation arrives. [H4 pp. 68–71; B3 pp. 44–46; C1 pp. 21–24; G2 pp. 23–24]

With AT&T at \$19.83 bid and \$19.85 offered, a customer bids \$19.80 for 200 shares for the day. After the broker checks authority and routes to the NYSE specialist, a large sale exhausts better bids and reaches hers. The exchange reports the fill, the broker confirms it and shares are delivered against payment at settlement. When she instead sells 100 Microsoft shares at market, her broker routes to a Nasdaq dealer paying for order flow. While the \$55.97 best bid holds, that dealer can match it and buy the shares itself. Price protection still leaves discretion over the counterparty (§17.2). [H2 pp. 11–15; H4 pp. 69–71]

A sell stop activates after a fall through its trigger and remains active if the move reverses. A cotton future can gap from 72 to 67 cents past a 70-cent stop and sell at 66.90. A stop-limit instruction protects the final price at the cost of missing the sale. Simultaneous sell stops consume bids precisely when falling prices have depleted them. A buy stop triggers on a rise. A sell market-if-touched also activates on a rise, releasing a market sale that leans against the preceding move. [H4 pp. 78–80; B3 pp. 54–55]

A buy-on-downtick instruction permits a purchase below the last different transaction price, including repeats after the downtick. Sell-on-uptick reverses the test. Market-not-held delegates timing: a broker can expose a small piece, wait for buyers and sell more, leaving the client exposed to an intervening fall. Electronic discretion can be narrower, for example an undisclosed executable price more aggressive than the displayed price. [H4 pp. 81–82; C1 pp. 23–24]

Orders can expire at session end, at a named time or on cancellation subject to broker limits. They can start later or trade only in the opening or closing event. A closing instruction needs separate terms to guarantee a price. All-or-none requires a complete fill together. A minimum fill size limits the number of uneconomic settlements. Here immediate-or-cancel (IOC) takes the quantity immediately available and withdraws the balance. Fill-or-kill (FOK) requires the full quantity immediately. Venues’ terminology differs (§2.9). [H4 pp. 82–85; B3 pp. 54–55; C1 pp. 23–24; G2 p. 24]

An iceberg exposes a slice and replenishes it from reserve. A refreshed slice can lose priority to displayed orders. Fully hidden orders expose no size. A peg follows a reference price and a non-routable order stays at its venue. A spread order conditions one leg on the other, such as a futures roll limited by its net premium. A substitution order permits different securities with acceptable exposure. Nonstandard settlement can change the rights purchased: expedited delivery may secure a distribution that ordinary delivery would miss. [H4 pp. 84–86; B3 pp. 54–55; C1 pp. 23–24]

## 2.3 Reading what the book can execute

At time $t$ the highest firm bid $b_t$ and lowest firm ask $a_t$ bound a continuous book. Depth is remaining quantity at each price. Once all compatible displayed orders match, $b_t<a_t$, the full spread is $s_t=a_t-b_t$ and the midpoint $m_t=(a_t+b_t)/2$. A consolidated touch can combine prices on different venues. An indicative price requires confirmation. [H4 pp. 69–71; B3 pp. 44–48; C1 pp. 21–23; G2 pp. 22–24]

A buy limit below the best bid adds depth at a worse price. At the bid it joins the queue, inside the spread it improves the bid without trading, and at or above the ask it consumes eligible offers from cheapest to dearest. A permitted remainder rests at its limit. The customer submitted one price-limited instruction. The feed may record aggressive buying followed by a new passive bid. Selling reverses the inequalities. [H4 pp. 71–73; B3 pp. 44–46; B3 pp. 50–54; C1 p. 21; G2 pp. 23–24]

At 10:16:12 on 15 June 2015 the CXE Siemens book showed 340 bid at €93.30, 740 offered at €93.32 and 1,064 at €93.33. A 1,000-share buy against that display pays $(740\times93.32+260\times93.33)/1000=93.3226$ per share. It leaves 804 offered at €93.33. The bid is unchanged, so the spread widens one cent and the midpoint rises half a cent. At unchanged bond quotes of 100 and 102, a small round trip instead costs two points: one per execution against midpoint 101. [G2 pp. 23–24; B3 pp. 47–48; B3 pp. 51–53; C1 pp. 21–22; H4 pp. 71–73]

Cap the Siemens buy at €93.32. An IOC fills 740 and cancels 260, a full-quantity FOK fills nothing, and an ordinary day order can leave 260 bid at €93.32. Buying at €93.32 with a client cap of €93.33 improves on the *limit*. Improvement over the *prevailing ask* needs a price inside the touch. The published benchmark matters to any assessment of the broker. [G2 pp. 23–24; B3 pp. 45–46; B3 pp. 51–55; H4 pp. 71–73; C1 p. 24]

With price-time priority, earlier orders at a price fill first. Pro-rata venues share the next trade by posted size, and some futures markets combine the rules. Individual order identifiers can locate a withdrawal in the queue. An identical decline in price-level depth can come from ahead of or behind the maker. The reconstruction in §6.1 shows what each feed permits. [B3 pp. 44–45; B3 pp. 51–55; C1 pp. 21–24; G2 pp. 23–24]

A lot is the minimum size increment and a tick the minimum price increment. Empty levels can put the next offer many ticks away. Removing the best ask therefore has different consequences in a densely occupied book and a sparse one, as the HPQ and FARO examples show (§6.1). The execution price is then adjusted for the venue fee or rebate. [B3 pp. 47–49; B3 pp. 51–53; C1 pp. 21–24; H4 pp. 71–73]

## 2.4 Deciding when orders can meet

A continuous session permits immediate matching during trading hours. A call assembles interested traders at an appointed time, by security in rotation or for several securities together. Most calls match a batch, though a call can also convene bilateral trading. The timetable decides when orders meet. The execution system decides who trades and who sets the price. [H5 pp. 89–92; H6 p. 116; B1 pp. 6–10]

A call lets an early buyer meet a later seller directly. A continuous session lets the buyer pay someone already holding the stock. London SETS used opening and closing calls around its continuous session. Bids could cross offers during collection, and traders could revise orders in response to an indicative clearing price. Calls can also reopen trading after halts. After-hours access and sessions aligned with another time zone change how long a dealer must wait to offset a fill. [H5 pp. 90–92; H6 pp. 120–121; H6 p. 130; B3 pp. 55–56; C1 p. 22; G2 pp. 21–22]

In a dealer market the client chooses a dealer that commits capital and can screen for credit or information. An anonymous interdealer broker can subsequently find an offset. In an order-driven auction the rules select the counterparty, including other customers, and settlement safeguards substitute for individual screening. In a brokered market an agent searches for a willing counterparty, sometimes eliciting interest that had never been submitted. The same security may support an auction for small trades but require a broker for a block. [H5 pp. 92–96; B1 pp. 8–10]

Harris’s NYSE combined a public auction with a specialist expected to supply missing liquidity. Nasdaq dealers displayed and sometimes executed public limits. Brokers arranged blocks in both markets. A floor can require screens and a dealer market can use telephones. The forum identifies neither the counterparty nor the applicable priority. [H5 pp. 89–90; H5 pp. 93–96]

In an oral auction traders gather at an instrument’s pit, announce bids and offers and accept publicly. The crowd can hear a better price or an improper preference. The first person improving price may keep priority by maintaining the quote, while followers at the same price can tie. Public customers sometimes rank ahead of members. A crossing network also allocates by rule but imports the price, discovering the quantity willing to trade there. [H5 pp. 94–95; H6 pp. 112–116; H6 p. 132]

## 2.5 Allocating executions and setting prices

Rank bids from highest to lowest and asks from lowest to highest, with unrestricted market orders first on their side. Match compatible heads for the smaller quantity. The larger order retains its unfilled balance. Stop when the best remaining bid is below the best remaining ask. This procedure chooses the quantities. A separate rule prices the executions. [H6 pp. 116–120; B1 pp. 6–8; B3 pp. 55–57]

Strict time priority ranks tied orders by arrival. On a floor only the first may be protected. Display and size rules give precedence to different orders at the same price (§18.5). Pro rata against bids of 10 and 20 contracts distributes an 18-contract sale as 6 and 12. Minimum-size and all-or-none limits can lose precedence when the available remainder cannot satisfy them. A small tick makes it cheap to displace earlier orders by improving the price. [H6 pp. 113–118; B3 pp. 53–55; C1 pp. 21–22; G2 p. 23]

For a candidate call price $p$, sum eligible buy shares into $Q_b(p)$ and eligible sells into $Q_a(p)$, including unrestricted orders. Raising $p$ removes buyers and admits sellers. Each match takes one share from both sides, so choose a price maximizing $\min\{Q_b(p),Q_a(p)\}$. Continuous curves can intersect exactly. On a grid there can be excess quantity at the maximum or several maximizing prices, requiring price tie-breaks and a rationing rule (§18.5). [B1 pp. 6–8; B3 p. 56; H6 pp. 120–122]

Harris’s buyers want four at market, two at 20.1, three and then two at 20.0, and seven at 19.8. Sellers offer one at 19.8, six at 20.0, two at 20.1 and five at 20.2. At 20.0 the sides are 11 versus 7, at 20.1 they are 6 versus 9. Below 20.0 at most one can sell. Above 20.0 at most six can buy. Seven therefore trade at 20.0: four to the market buyer, two to the better bid and one to the earlier bid at the clearing price. [H6 pp. 118–122; B1 pp. 7–8]

In continuous trading the same market buyer finds two shares at 20.1 and two at 20.2, paying 20.15 on average. A later 20.0 sell limit trades two at the resting 20.1 bid and four at 20.0. A maker thus pays for improving its resting price. In a uniform-price call a small price-taker can bid its true maximum, secure priority and pay the common clearing price. Shading its bid could lose an otherwise desirable trade. A participant large enough to affect clearing faces a different incentive. [H6 pp. 124–130]

Combined gain per matched unit equals buyer valuation less seller valuation because price cancels. Value the market buyer’s shares at 20.3 and all other units at their limit. The call’s seven shares generate 1.6 in surplus. Continuous trading moves eleven shares for 1.0: the market buyer met expensive sellers before the cheaper six-share offer arrived. An intermediary bridging the arrivals could earn the 0.6 difference. The comparison fixes the orders and assigns no independent benefit to early execution. [H6 pp. 122–125; H6 pp. 128–132]

## 2.6 What a quote or a trade report tells its recipient

A feed can broadcast each revision, only the touch, or a snapshot on request. Vendors may aggregate venues or delay information for some subscribers. Under the US display rule described by Harris, consolidation made smaller venues’ competitive prices visible to otherwise unreachable investors. The identifiers must agree on the instrument, including futures delivery month and option strike and expiry. [H5 pp. 97–102; L0 pp. 11–12]

Pretrade information describes possible executions. Nasdaq order identifiers linked fills and cancellations to specific orders. Toronto members could see individual orders while the public saw aggregate quantities at the best five levels, leaving different evidence about queue rank. Posttrade reports establish the price and size actually executed. They help evaluate an illiquid bond sale but do not establish the size still executable. [H5 pp. 97–102; B3 pp. 51–54; C1 pp. 21–24; L2 pp. 190–191]

Showing a parent order can raise its cost by inviting others to anticipate the remaining trades. Hidden execution may attract interest that would otherwise stay with a broker. Under Guéant’s European example, a large order can reach undisplayed reserves after exhausting visible quantity at the price. A dealer holding a broker’s instruction learns about future interest and may receive later market orders. All three arrangements separate visible from potential supply. [H5 pp. 106–110; B3 pp. 54–55; C1 p. 24; G2 pp. 28–29; L0 pp. 9–11]

Quote dissemination, order entry, cancellation and acknowledgement each take time. A fast feed is worth less with a slow outbound route. Standard messages reduce transcription delays. Colocation can equalize cable lengths inside a facility while outside traders face a longer round trip. Telephone instructions can express contingencies absent from the engine. On a floor, hand signals, repetition and conventions for price and quantity reduce mismatched reports. A bulletin board can spread an indication broadly while leaving execution to bilateral negotiation. [H5 pp. 102–109; H7 pp. 142–144; C1 pp. 22–24; L0 pp. 9–11]

## 2.7 Choosing between a book and a dealer quote

One company’s bonds differ in maturity, coupon and seniority. Large denominations and buy-and-hold investors further reduce the chance of two opposite orders meeting in one issue. Of 37,000 US bonds eligible for trade reporting through TRACE in 2012, 38% went the entire year without a trade and only 1% traded every day. A dealer can buy from a pension fund before finding the next buyer, but the issue occupies its balance sheet in the meantime. Guéant connects reduced willingness to warehouse blocks with Basel III capital requirements. [H5 pp. 92–93; G2 pp. 30–33; L2 pp. 190–191]

On Guéant’s multidealer bond platform the customer sees indications for reference size, then sends its actual side and quantity to selected dealers. Each sees the client, number competing and a composite of competing indications. Each chooses whether and where to reply. The customer can accept the best firm response or decline them all. Respondents learn whether a trade occurred, and the winner usually learns competing prices when available. Reference indications, private responses and the eventual print have different evidentiary value. [G2 pp. 33–34; L0 pp. 9–11; L2 pp. 190–191]

A dealer can screen for information and credit using its relationship with the client. A broker’s guarantee can admit a customer the dealer would otherwise refuse. With last look, the dealer may decline even after the customer tries to trade. Explaining a miss requires the bilateral request, response and acceptance conditions. On a continuous book the corresponding question is which trade or cancellation reached the engine first. [H5 pp. 92–94; G2 pp. 30–34; L0 pp. 9–11]

An anonymous interdealer broker lets a dealer dispose of its position without disclosing to rivals which desk needs an offset. US Treasury primary dealers gained access to the Federal Reserve’s desk in exchange for firm size when the Fed wanted to trade, auction participation and market reports. In Guéant’s European examples corporate customer trading had moved online faster than interdealer trading. Government interdealer business was further advanced, though MTS’s central book attracted relatively little activity compared with its other facilities. [H3 pp. 58–59; H5 pp. 92–93; G2 pp. 32–34; L2 pp. 190–191]

Futures activity concentrates in recognized liquid hours. Coarse ticks can create deep queues and transaction-price bounce. Index futures or their constituents can lead price discovery as conditions change. In options, dealers usually post and asset managers take, even when both may post. Competing US venues could trade the same option. Separate European clearinghouses could each require collateral even when the two positions offset economically. A better execution price could therefore tie up additional margin. [H3 pp. 41–42; L0 pp. 11–12; L2 pp. 189–190]

US corporate-bond TRACE reports help clients evaluate their own execution at a comparable time and size. Requests and responses alongside prints let desks examine available alternatives and regulators reconstruct suspicious sequences. Guéant’s discussion of European MiFID II transparency was prospective. The date and reporting regime determine which opportunities can actually be reconstructed. [H5 pp. 97–102; G2 pp. 32–35; L2 pp. 190–191]

## 2.8 From a match to a settled position

In Harris’s 30,000-share Cisco purchase, pension beneficiaries own the outcome, the custodian holds cash, the adviser chooses the security, its trader instructs the broker and a dealer supplies stock. Broker commission pays for agency; the principal’s inventory changes. The fund is a buy-side customer of trading services even when it sells. Trade reports and settlement instructions must reach the institutions holding cash and shares. [H3 pp. 32–38; H1 p. 8; H7 pp. 139–141; L2 pp. 190–191]

A broker can supply membership access, credit, monitoring or a private introduction to a holder who has posted nothing. A block broker can limit disclosure to the size necessary to attract that holder. More contacts yield more matches and attract clients whose orders help with the next match. Only some of this agency work appears in the public book. [H7 pp. 139–146; H5 pp. 94–96]

Clearing compares the records of instrument, price, quantity and counterparties. An engine can generate both records from one match. Settlement exchanges securities for payment, often through a common agent that nets securities and cash obligations. A depository or custodian holds and releases the assets. Execution confirmation precedes delivery. [H1 p. 8; H3 pp. 34–38; H7 pp. 140–142; L0 pp. 11–12]

One million traders screening every possible direct counterparty would face $1{,}000{,}000(1{,}000{,}000-1)$ directional assessments. With 100 guaranteeing brokers and one broker per trader, potential assessments fall to a million in each client–broker direction plus $100(99)$ among brokers, or 2,009,900. Actual checks depend on expected dealings. Sponsored electronic access keeps the broker’s settlement guarantee and credit limit even when the client enters its own orders. [H7 pp. 141–143; H3 pp. 35–37]

A central counterparty buys from each seller and sells to each buyer. A trader can offset a standardized future with a different participant. If a customer defaults, its clearing member must perform. Other members can bear losses from a member default. Margin, position limits and daily settlement constrain the unpaid exposure, including when an insolvent client is tempted to gamble at the guarantor’s expense. Separate clearing can still require collateral on both legs. [H3 pp. 36–38; H3 pp. 40–42; H7 pp. 141–143; L0 pp. 11–12]

The front office takes and executes orders. The back office reconciles, maintains accounts and settles. In street name, a broker or nominee holds legal title while the customer receives dividends, corporate actions and sale proceeds. Credit against securities can require borrowing stock for delivery or selling collateral to recover an advance. Standard messages link those systems. Shares bought on screen need not yet be available to deliver. [H3 pp. 35–38; H7 pp. 141–143; H7 pp. 147–150]

## 2.9 Across the five books

**Overlap.** Harris, Bouchaud, Cartea and Guéant distinguish the client’s price limit from the event it causes. The same limit can rest, improve the quote or consume standing orders, depending on arrival state. Lehalle and Laruelle distinguish what was displayed from what the client could still reach. Price selects the level, and local priority determines which maker gets paid. [H4 pp. 68–73; H6 pp. 116–119; B3 pp. 44–54; C1 pp. 21–25; G2 pp. 22–24; L0 pp. 9–11]

**Extension.** Bouchaud’s intersecting supply and demand specify call volume. Harris supplies priority, rationing and pricing, then shows what changes when the same orders arrive sequentially. Guéant’s bond platform gives the dealer information an anonymous book withholds, including identity and the number invited. Lehalle and Laruelle show how later reporting lets the client evaluate a fill despite this private negotiation. [H5 pp. 89–96; H6 pp. 116–132; B1 pp. 6–10; B3 pp. 54–56; C1 pp. 21–25; G2 pp. 22–24; G2 pp. 32–34; L2 pp. 190–191]

**Disagreement and gaps.** Harris describes Paris markets where “fill or kill” could take the available quantity and cancel the remainder. Bouchaud, Cartea and Guéant use the term for immediate execution of the entire requested amount. A translation error leaves a partially hedged position. A missed displayed quote is equally ambiguous: it can be a canceled firm order in a book or a private indication that never bound a dealer for the requested size. [H4 pp. 83–85; B3 pp. 54–55; C1 p. 24; G2 p. 24; G2 pp. 32–34; L0 pp. 9–11]

## 2.10 Summary for the market maker

- Identify the claim, denomination, expiry and unit of trade before comparing prices for two instruments. (§2.1)
- Specify the price protection, quantity constraints, trigger, validity and disposition of any unfilled remainder. (§2.2)
- Calculate the attainable quantity level by level, then identify the event that would change the best quote. (§2.3)
- Choose a session that fits the cost of waiting and the benefit of concentrating interest. (§2.4)
- Apply the matching rule, then the pricing rule and the rule for rationing tied orders. (§2.5)
- Establish whether each observation is a firm quote, an indication or a completed trade, and how long it took to reach the trader. (§2.6)
- In a dealer market, condition the price on who requested it, the requested size and the cost of carrying the position. (§2.7)
- Check that the broker can guarantee the order, the instruments can net and the resulting position can settle. (§2.8)
