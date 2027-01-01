# Trading Journal

Broker: Coinbase · **Paper trading 2026-12-16 → 2026-12-29** · Paper account: $250 · Risk per trade: ~1% (about $2.50)

One entry per trading day, newest first. Filled in at the 2:00 PM MT end-of-day review.

## Paper trade log

| # | Opened | Ticker | Direction | Label | Entry | Stop | Target 1 | Target 2 | Size ($) | Closed | Exit | Fees ($) | Result after fees ($) | Paper balance ($) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| — | start | — | — | — | — | — | — | — | — | — | — | — | — | 250.00 |
| 1 | 12-16 1:07 PM limit order — **CANCELLED 12-17 7:07 AM, never filled** (lowest trade $24.3248 at 2:15 PM 12-16, 2.5¢ above the limit) | VVV-USD | Long | MODERATE | 24.30 limit | 23.55 | 25.60 (half) | 27.15 (half) | 61.00 | — | — | 0.00 | 0.00 | 250.00 |
| 2 | 12-17 9:07 AM limit zone — **CANCELLED 12-17 11:07 AM, never filled** (lowest trade $1,463.22; ETH ran to $1,506.60, past Target 1) | ETH-USD | Long | MODERATE | 1,436–1,442 | 1,418 | 1,505 (half) | 1,538 (half) | 94.00 | — | — | 0.00 | 0.00 | 250.00 |
| 3 | 12-18 7:34 AM limit zone — **CANCELLED 12-18 8:34 AM, never filled** (VVV hit Target 1 zone: high $27.887 at 7:45 AM; lowest trade after order $27.03) | VVV-USD | Long | MODERATE | 26.20–26.35 | 25.60 | 27.65 (half) | 29.20 (half) | 65.00 | — | — | 0.00 | 0.00 | 250.00 |
| 4 | 12-21 7:07 AM limit zone — **FILLED 8:31 AM MT at $29.40** (1-min low $29.3983). **STOPPED OUT 8:34 AM MT at $28.95** (1-min low $28.7076 in the 15:34 UTC minute; VVV then fell to $28.10 at 8:43 AM) | VVV-USD | Long | MODERATE | 29.40 (zone 29.25–29.40) | 28.95 | 31.00 (half) | 32.50 (half) | 99.08 (3.37 VVV) | 12-21 8:34 AM | 28.95 (stop) | 0.98 | **−2.50** | **247.50** |

## Paper trading summary (2026-12-16 → 2026-12-29)

Written 2026-12-29 at the 2:00 PM MT review. All figures come from the trade log above and the daily entries below. Every price is a real Coinbase price.

### Results

| Measure | Result |
|---|---|
| Trading days scanned | 10 weekdays (12-16 to 12-18, 12-21 to 12-25, 12-28 and 12-29), about 60 scheduled scans |
| Opportunities analyzed | 59 (0 STRONG, 4 MODERATE, the rest WEAK or NO TRADE) |
| Paper orders logged | 4 (all MODERATE, all limit orders) |
| Orders filled | 1 (#4 VVV). 3 were cancelled unfilled: #1 missed by 2.5¢; #2 and #3 ran to Target 1 before filling |
| Wins / losses | **0 wins, 1 loss** |
| Fees paid | $0.98 (on the one round trip) |
| **Net result after fees** | **−$2.50 (−1.0%)** |
| Final paper balance | **$247.50** |
| Largest loss | −$2.50, exactly the planned 1% risk |
| Real Coinbase account | $0 in USD and USDC (rechecked 12-29). Nothing was deposited and no real orders were placed |
| Fee tier (rechecked 12-29) | Intro, maker 0.5% / taker 0.9%. The next tier needs $10,000 of 30-day spot volume |

### Biggest mistakes

1. **Order #4 (12-21) went against the market.** It was a VVV dip-buy logged as MODERATE while BTC and ETH were in 1-hour downtrends. I named the falling market as the main risk and logged it anyway. It filled and was stopped out 3 minutes later. **Fix adopted:** the market filter (an altcoin long is at most WEAK while BTC is below its 1h 20 EMA with negative MACD).
2. **The stop on #4 was too tight.** 45¢ was inside VVV's normal hourly swing of 50¢–$1.00. **Fix:** put the stop below real support plus a noise buffer, then size the position from that distance.
3. **Reporting errors by the assistant:**
   - 12-21: called #4's stop "not hit" while the 1-minute candle was still forming. Corrected at the next scan.
   - 12-28: stated AERO had hit its stop before checking the candles. Corrected at the next scan.
   - **Fix:** check fills and stops only on completed candles, and verify before claiming anything.
4. **Friday weekend ideas weren't logged** (12-18). Both VVV and ETH would have worked over the weekend, but they didn't count. **Fix:** log weekend ideas as full conditional paper orders.

### Rule adherence

- **Followed throughout:**
  - planned risk about 1% per trade, with the one loss exactly $2.50;
  - stop honored, no averaging down, no moving the stop;
  - no revenge trade after the 12-21 loss;
  - no chasing; meme and no-news pump coins skipped (ZEC, PEPE, MON, FARTCOIN, DOGE);
  - fills recorded only at prices that really traded, at the worse end of the zone;
  - no invented support or targets to make the 1.5:1 math pass;
  - real fees used every time.
- **Broken once:** trade selection on #4 (against the market trend), as described above.
- **Never decided:** the daily loss limit (stop after 1 or 2 losses) and whether to allow breakout entries. Both are still open.

### What the 2 weeks showed (facts)

1. **One trade is too few to judge the method.** With 1 fill there's no evidence it makes money, and no evidence it loses money beyond that one planned loss. A typical minimum to say anything about a method is 20–30 completed trades.
2. **Fees are the main obstacle at this size.**
   - A limit-order round trip costs about 1% (market orders about 1.8%).
   - Most nearest targets were 2–4% away, so fees took a quarter to half of the possible gain.
   - That's the main reason 55 of 59 ideas failed the 1.5:1 after-fee test.
   - On $250, the $10,000 volume needed for lower fees would mean trading the whole account about 40 times a month.
3. **Most of the big moves came as breakouts, not pullbacks.** Examples: the 12-17 rebound, the 12-19/20 weekend rally, the 12-22 BTC breakout, the 12-28 VVV breakout. Pullback-only rules caught few of them. But breakouts also failed often: BTC was rejected at $50,000–$50,350 three times (12-24, 12-25, 12-27).
4. **The market filter: 1 loss avoided (12-25 AERO, about −$2.50), 1 small win missed (12-28 VVV, about +1.8%).** Too few cases to judge.
5. **The market over the period:** BTC went from about $45,000–$46,000 (12-16) to a $44,605 low (12-21), up to $50,681 (12-25), and back to about $48,000 (12-29). Daily ranges of 3–5% are normal for BTC, and 5–15% for small coins like VVV.

### Real-money decision: facts to weigh (your decision)

**Facts that support waiting:**
- Only 1 completed trade, so there's no track record yet.
- Two rule decisions are still open.
- The fee drag at $250 is heavy.
- The method traded rarely: 4 orders in 10 days.

**Facts that support a small start:**
- The risk rules worked as designed: the one loss was exactly 1%, with no emotional trades after it.
- Real money adds things paper can't test: actual fills, slippage, and how a real loss feels.
- At 1% risk, a $250 account loses about $2.50 per losing trade. Ten losses in a row would be about −$24 (−9.6%).

**Options:**
- **A. Extend paper trading** (for example 2–4 more weeks) after settling the loss limit and breakout rules, aiming for 20+ filled trades before deciding.
- **B. Start real money small**, with the same 1% rule ($2.50 risk on $250). Every order would be shown to you with a Coinbase preview and placed only after your explicit approval.
- **C. Change the timeframe:** swing trades held for days with farther targets (8–15%), so the 1% fee is a smaller share of each gain. Fewer, larger trades.

Nothing will be deposited, bought or sold without your explicit authorization.

## Entry template

### YYYY-MM-DD

- **Account value (start → end):**
- **Market conditions:**
- **Opportunities identified:** (count, with labels: STRONG / MODERATE / WEAK / NO TRADE)
- **Best potential setup:**
- **Setups that should have been avoided:**
- **Trades taken (if any):** ticker, entry, stop, exit, result, fees paid
- **Did I follow my rules?** (stop-loss respected, 1% risk, no revenge trades)
- **Lessons learned:**
- **Improvements for next session:**

---

<!-- New entries go below this line, newest first. -->

### 2027-01-01 (Fri, New Year's Day) — After the paper period (observation only)

The paper balance stays at $247.50. No paper orders were logged while the user's choice of next step (A, B or C) is pending.

- **Market:** a thin holiday session. BTC's 24h volume was 6.7K, the lowest in the 2+ weeks of scans.
  - **BTC** dipped to $48,629 at the 7:30 open, just below the $48,950 floor. It recovered to about $49,000–$49,100 for most of the day, then slid to **$48,357 (−1.7%) by 2 PM**. It's still below the $50,000 line lost on 12-31.
  - **VVV** was the day's leader. It broke its 12-29 high of $38.94 in the 9 AM hour (high $39.98, on 71K VVV, about 2–3× normal), made two hourly closes above it, then faded back to **$37.62 (+7.7%) by 2 PM**. That's below the level again, so the breakout is failing.
  - **HYPE** made new highs at about $73.40, then eased to $72.19. **ENA** reached +8.6% and was $0.1283 (+5.4%) at 2 PM.
  - **ZEC** cooled (−1.8%, $1,012).
- **Opportunities:** 6 looked at. 4 WEAK (VVV at its high, VVV retest at $38.00–$38.40 about 1.1:1, HYPE and ENA extended), 2 NO TRADE (BTC on thin volume, BTC at its floor). None would have qualified.
- **Outcome check:** the WEAK VVV retest zone ($38.00–$38.40) traded at 11 AM. By 2 PM neither its stop ($37.40; low $37.585) nor its target ($39.98) had been hit, and price was at $37.62, below the entry. This was another breakout above a prior high that reversed within hours.
- **Lessons:**
  - Holiday volume is thin, and breakouts on thin volume faded again.
  - Across 12-25, 12-31 and 01-01, breakouts that showed 2 or more hourly closes above resistance have reversed each time.

---

### 2026-12-31 (Thu) — After the paper period (observation only)

The paper balance stays at $247.50. No paper orders were logged while the user's choice of next step (A, B or C) is pending.

- **Market:**
  - **BTC broke out on 12-30 starting at 3 PM MT.** It went $48,816 → $51,656 in 4 hours on about 6,600 BTC (roughly 5–6× normal volume), then held $50,600–$51,400 for 14 hours.
  - **The breakout failed this morning.** After a test to $51,170 at 7:30, the 8 AM hour closed at $49,581 on 1,726 BTC, the heaviest hour of the day. BTC made a low of $48,800 and spent the afternoon in $48,950–$49,340. It was $49,204 at 2 PM (+2.1% over 24h).
  - That's **the fourth rejection at $50,000–$51,650 in 8 days** (12-24, 12-25, 12-27, 12-31).
  - **AERO** broke above its $0.432 high overnight (high about $0.4448). It failed the retest at 8 AM and was back at $0.3966 by 2 PM.
  - **HYPE** was the day's relative-strength leader: it held its $69 breakout level through the BTC drop and was $71.02 at 2 PM (+10.2%).
  - **ZEC** pump continued to $1,031 (about +65% since 12-22). Skipped.
- **Opportunities:** 7 looked at. 4 WEAK (BTC retest about 0.6–0.9:1, AERO retest, HYPE at $69 twice, both under 1:1), 3 NO TRADE (ZEC pump, the BTC failed breakout, AERO after losing its retest). None would have qualified.
- **Breakout-entry test (hypothetical, not logged):**
  - Rule tested: buy after 2 hourly closes above $50,350 (12-30 evening), entry about $50,800–$51,000, stop about $49,700.
  - The stop was hit on 12-31 (low $49,342 by the 9 AM scan). That's about −2.5% plus about 1% fees, or about −$2.50 at 1% risk.
  - Together with 12-25 (5 hourly closes above $50,000, failed within about 10 hours), the breakout rule is now **0 for 2 at this level**.
- **Lesson:** a level that has rejected price several times can fail again even after a strong, high-volume break. Two cases aren't proof, but so far the evidence doesn't support allowing breakout entries at this resistance.

---

### 2026-12-30 (Wed) — After the paper period (observation only)

The paper period ended 12-29, and the paper balance stays at $247.50. No paper orders were logged today while the user's choice of next step (A, B or C in the summary) is pending.

- **Market:**
  - **BTC** double-bottomed overnight at $47,640 (Sunday's low was $47,646). It made its first hourly close above the $48,900–$48,950 ceiling in the 7 AM hour ($49,073, high $49,191), then fell back below it at 8 AM ($48,834) and faded all day. It was $48,199 (+0.4%) at 2 PM, the fourth failed breakout near these levels in a week.
  - **TAO** fell from $176 (12-28) to $149.97 (−13.8% over 24h) with no news available. **ZEC** kept pumping, to $956 (+11.4%; about +60% since 12-22).
  - **AERO** reclaimed $0.400 at the open (high $0.4075), then lost it three times and was $0.3899 at 2 PM.
  - **SUI** slipped to $0.5326 (−2.5%) on about 2× volume.
- **Opportunities:** 6 looked at. 3 WEAK (BTC range bottom about 0.8:1, BTC double-bottom bounce under 1:1, AERO at $0.400), 3 NO TRADE (ZEC pump, TAO falling, BTC mid-range). None would have qualified under the rules.
- **Observation:** waiting for a confirmed breakout (2 or more hourly closes above the level, not 1) would have avoided today's false move. That's another data point for the open breakout-entry decision.

---

### 2026-12-29 (Tue) — Paper trading day 10 (final day)

- **Account value (start → end):** $247.50 → $247.50 (no trades). Real Coinbase balance rechecked: $0 in both USD and USDC. Fee tier rechecked: Intro, maker 0.5% / taker 0.9%.
- **Market conditions:** a slow BTC downtrend, a VVV run that stalled, a HYPE breakdown, and a ZEC pump.
  - **BTC** made lower highs all day ($49,240 overnight, then $48,588 at the 7:30 open). It broke Monday's $48,170 floor at 8:15 AM and made a low of $47,676 at noon, just above Sunday's $47,646. It closed the review at $48,013 (−1.4%). The market filter was negative all day.
  - **VVV** ran overnight to $38.94 (about +25% from Sunday's $31.10). It pulled back to $35.88–$35.95 and closed the review at $36.41 (+0.1% over 24h).
  - **HYPE** broke down from its $67–$69 range to $64.39 (−5.6%) on about 2.5× volume.
  - **ZEC** went above its 12-22 pump high of about $844, reaching $859.81 ($859.63 at 2 PM, +6.0%). No news is available.
  - **Close of review (2:07 PM):**

    | Coin | Price |
    |---|---|
    | ETH | $1,536.63 |
    | SOL | $59.11 |
    | XRP | $0.7481 |
    | AERO | $0.3813 |
    | ENA | $0.1173 |
    | SUI | $0.546 |
    | LINK | $7.391 |
    | ONDO | $0.1455 |

- **Opportunities identified:** 6. 3 WEAK, 3 NO TRADE.
  - VVV at its high (7 AM): WEAK, no target above $38.94.
  - VVV pullback to $36.60–$36.80 (8:30 / 9 AM): WEAK, about 0.8:1. The zone traded, then the idea was invalidated by a close at $36.40. No stop or target was hit.
  - VVV at $36.20 (1 PM): WEAK. The math was about 2:1 to $38.94, but the BTC filter was negative and momentum had stalled.
  - BTC (all day): falling trend.
  - ZEC: no-news pump.
  - HYPE: a breakdown, and a spot account can't short.
- **Best potential setup:** none qualified. The 1 PM VVV idea had the best math (about 2:1) but was capped by the filter.
- **Setups that should have been avoided:** buying the 7:30 BTC pop (it faded within the hour), and buying ZEC at its new high.
- **Trades taken:** none.
- **Did I follow my rules?** Yes: the market filter, no chasing, no pump coins, and no counting unlogged zones as fills.
- **Lessons learned:**
  1. A run of lower highs ($50,352 → $49,240 → $48,914 → $48,588) told the story of the market better than any single indicator. In that kind of market, waiting is a position.
  2. Strong coins cool off too: VVV gave back about 7% from its high in one session.
- **Paper trading summary:** see "Paper trading summary (2026-12-16 → 2026-12-29)" near the top of this journal.

---

### 2026-12-28 (Mon) — Paper trading day 9

- **Account value (start → end):** $247.50 → $247.50 (no trades). Real Coinbase balance rechecked: $0 in both USD and USDC. Fee tier rechecked: Intro, maker 0.5% / taker 0.9%. The next tier needs $10,000 of 30-day spot volume.
- **Market conditions:** the weekend's third failed run at $50,000, a broad altcoin sell-off, and one standout coin (VVV).
  - **Weekend (crypto trades 24/7):**
    - Christmas evening: BTC briefly back to $50,240, then down to $48,620.
    - Saturday: a quiet range, $49,100–$49,700.
    - Sunday morning to 1 PM MT: up to **$50,352**, the third rejection at $50,000–$50,350 since 12-24.
    - Sunday 5–7 PM MT: sold to $48,475 on 1,128–1,639 BTC per hour, then a low of **$47,646** at 10 PM MT.
  - **Monday:** BTC was capped at $48,900–$48,914 twice (6 AM and 8 AM). It traded between $48,170 and $48,900 all day and never closed an hour above about $48,900. It stayed below its 1h 50 SMA (about $49,190) and around or under its 20 EMA, so the **market filter was negative all day**.
  - **Altcoins:** mostly −4% to −8% over 24h. AERO broke its $0.400 base (low $0.38556). ENA and ONDO were each down about 7%.
  - **VVV went the other way: +11.5%.**
    - It broke its 4-day range top (about $33.5–$33.8) at the open.
    - It broke its 12-24 high of $34.53 in the 10 AM hour on 51K volume.
    - It **retested $34.47 in the 11 AM hour and held**.
    - It ran to $37.00 at 12 PM on 62K volume, peaked at $37.53, and was $36.28 at 2 PM.
  - **Close of review (2:07 PM):**

    | Coin | Price |
    |---|---|
    | BTC | $48,689 (−2.0%) |
    | ETH | $1,558.15 |
    | VVV | $36.28 |
    | AERO | $0.3889 |
    | XRP | $0.7648 |
    | SOL | $59.36 |
    | HYPE | $68.13 |
    | ENA | $0.1218 |
    | SUI | $0.5442 |
    | LINK | $7.454 |
    | TAO | $175.83 |
    | ONDO | $0.1462 |

  - No news is available from Coinbase.
- **Opportunities identified:** 9. 4 WEAK, 5 NO TRADE.
  - BTC (7 AM / 9 AM): below its averages after a failed breakout.
  - AERO (7 AM): invalidated by the loss of $0.400.
  - VVV relative strength (7 AM): no pullback level yet.
  - Unusual-activity scan (7:30): nothing beyond VVV.
  - **VVV pullback to $33.20–$33.50 (8:30 / 9 AM): WEAK**, about 0.5:1. That zone traded at 9 AM (low $33.32). Price then went to $35.58, through the $34.45 target.
  - **VVV after the new high (11 AM): WEAK**, no verifiable target above $35.58.
  - **VVV retest of $34.40–$34.60 (sketched at 11 AM): WEAK.** It traded ($34.47) and hit $35.58, about +1.8% after fees.
  - VVV at $36.76 (1 PM): chasing. The pullback idea to $35.15–$35.50 was about 0.8:1, so WEAK.
- **Best potential setup:** the VVV retest of its old high at about $34.50. It was the textbook pattern: break the high, come back to test it, hold, and go. It would have paid about +1.8% after fees. That's a small gain, but a real one. It was WEAK for two reasons: the BTC filter was negative, and the planned reward to risk was under 1:1.
- **Missed-outcome check (WEAK ideas, never logged; recorded for honesty, not counted in results):**
  - **12-25 AERO** (about 1.7:1, filter-capped): its zone traded on Sunday evening (12-27, low $0.39949), then hit the $0.3920 stop (low $0.38632, then $0.38556), with no target touched first. **It would have lost about $2.50, and the filter avoided that.**
  - **12-28 VVV retest:** it would have gained about +1.8% after fees (about $1.30–$1.80 depending on size). **The filter cost that.**
  - Net from the filter over the two cases: it saved about $2.50 and missed about $1.50.
- **Setups that should have been avoided:**
  - Buying BTC on Sunday's run to $50,352, the third failure at that level.
  - Buying AERO or other altcoins "on the dip" while BTC was falling. They kept falling.
  - Buying VVV at $36.76–$37.00 after a 7% two-hour run. It's already off to $36.28.
- **Trades taken:** none.
- **Did I follow my rules?** Yes:
  - the market filter;
  - no breakout entries (none are authorized);
  - no invented targets above VVV's highs;
  - no chasing;
  - a correction posted at 7:30 for an unverified statement I made at 7:00.
- **Lessons learned:**
  1. **Relative strength stands out.** VVV rose while BTC and almost every other altcoin fell 2–8%, and it's the second time in a week (12-23 too). A coin that holds up in a weak market is often the one that leads when the market turns.
  2. **The BTC filter cuts both ways:** it saved one loss (AERO) and cost one small win (VVV). Two cases are too few to judge. Keep it for now, and track every filtered idea's outcome.
  3. **Verify before claiming.** At 7:00 I stated AERO had hit its stop without checking the candles. It turned out to be true, but I hadn't verified it. Rule: check the candles first, and say "unverified" if not.
  4. **Fees again:** VVV's retest move was +2.8%. After the 1% round trip, only about 1.8% was left. On this account size and fee tier, moves under about 3% are barely worth taking.
- **Improvements for next session (Tue 12-29, the last paper day):**
  1. Run the scans, then write the **paper trading summary**: number of trades, wins and losses, net after fees, the biggest mistakes, rule adherence, and a fact-based look at whether to start real money.
  2. Levels to watch:
     - BTC: $48,900 ceiling; $48,170 and $47,646 floors.
     - VVV: $37.00–$37.53 high; $35.50 and $34.50 supports.
  3. The user's open decisions (daily loss limit, breakout entries) should be settled before any real-money trading.

---

### 2026-12-25 (Fri, Christmas Day) — Paper trading day 8

- **Account value (start → end):** $247.50 → $247.50 (no trades). Real Coinbase balance and fee tier not rechecked today; the last check (12-23) showed $0 and the Intro tier (maker 0.5%, taker 0.9%). US stock markets were closed.
- **Market conditions:** an overnight breakout above $50,000 that failed, then a flat, very thin holiday range.
  - **Overnight (12-24, after the 2 PM review):**
    - BTC got its first hourly close above the $49,926 ceiling at 7 PM MT, at $50,040.
    - It peaked at $50,681 at about 10 PM and made 5 hourly closes above $50,000.
    - AERO broke out at about 4 PM MT, from $0.3926 to $0.4086 on 1.73M volume (about 5× normal), and peaked at $0.4322 at 10 PM.
  - **Morning:** BTC fell to $49,383 at 6 AM, then broke that low at 8 AM, down to $49,090. That's **a failed breakout**: back below $49,926 and below its 1h 20 EMA, with MACD below its signal line, so the market filter was negative all day.
  - **7:30 AM:** a volume burst in SUI (about 2.4× its 24h volume), DOGE (about 1.9×) and LINK (about 1.8×), with almost no price change. It turned into small declines by 8:30, so it was selling, not buying.
  - **9 AM–2 PM:** BTC stayed pinned between $49,240 and $49,535. Hourly closes stayed just under $49,500 and its 20 EMA. Volume was 17–290 BTC per hour.
  - **Close of review (2:07 PM):**

    | Coin | Price |
    |---|---|
    | BTC | $49,404 |
    | ETH | $1,573.51 |
    | AERO | $0.4117 |
    | XRP | $0.8121 |
    | SOL | $60.86 |
    | HYPE | $69.60 |
    | SUI | $0.5804 |
    | LINK | $7.834 |
    | ENA | $0.1273 |
    | VVV | $32.50 |
    | ZEC | $803.57 |

  - No news is available from Coinbase.
- **Opportunities identified:** 8. 2 WEAK, 6 NO TRADE.
  - BTC retest of $49,600–$49,800 (7 / 7:30 AM): WEAK, about 0.3:1. The overnight high was only 1.8% above.
  - SUI / LINK volume burst (7:30): no direction.
  - AERO at its high (7:30): chasing.
  - BTC failed breakout (8:30 / 9 AM).
  - SUI / LINK / ENA drifting lower (9 AM).
  - ZEC: pump risk.
  - **AERO pullback (9 AM / 11 AM): WEAK.** Entry $0.4000–$0.4020, stop $0.3920, Target 1 $0.4300: **about 1.7:1 after fees**. Size if it had qualified: about $72. It was capped at WEAK only by the negative BTC filter.
  - AERO bounce (1 PM): about 0.9:1 from $0.4077. That would have been chasing.
- **Best potential setup:** the AERO pullback to its breakout base. It was the first idea in days to pass the 1.5:1 after-fee test.
  - AERO's lows were $0.40249 and $0.40266, within about 0.1% of the zone, but **the zone never traded**. Then it bounced to $0.4117.
  - It was never logged, so there's no fill. And the zone wasn't touched anyway.
- **Setups that should have been avoided:**
  - Buying BTC above $50,000 overnight, or on the first retest of $49,926. It failed by 8 AM.
  - Treating the SUI / DOGE / LINK volume burst as a buy signal.
- **Trades taken:** none.
- **Did I follow my rules?** Yes:
  - the market filter capped AERO at WEAK;
  - no chasing the AERO bounce;
  - no counting a visit to an unlogged zone as a fill;
  - no meme coins (DOGE).
- **Lessons learned:**
  1. **A confirmed hourly close above resistance is not enough by itself.** BTC made 5 hourly closes above $50,000 and still failed within about 10 hours. If a breakout rule is added, it needs a stop just below the breakout level, and on holiday or thin-volume days it may be better skipped.
  2. **The AERO level was right**: support held within about 0.1% of the planned zone. Real support levels plus limit orders do work for picking the spot. The trade-off is that a zone set exactly at support can be missed by a hair.
  3. **Holiday sessions (12-24, 12-25):** almost all the volume came in short bursts, and the moves mostly reversed. 2 days, 16 candidates, 0 qualifying trades.
- **Improvements for next session (Mon 12-28; the scans run on weekdays only, so none on the weekend):**
  1. Crypto trades all weekend, so Monday's 7 AM scan should first review what happened Saturday and Sunday.
  2. Levels to watch:
     - BTC: $49,926 / $50,681 above; $49,090 and then $48,100 below.
     - AERO: $0.400 floor and $0.4322 high.
  3. Only 2 paper days remain (12-28 and 12-29). The 12-29 summary will have to note that the method produced 4 orders and 1 fill (−$2.50) over 10 days. That's too few trades to judge the method by results. The real evidence is the rule adherence and the fee math.
  4. Still waiting for the user's decisions: the daily loss limit, and breakout entries.

---

### 2026-12-24 (Thu, Christmas Eve) — Paper trading day 7

- **Account value (start → end):** $247.50 → $247.50 (no trades). Real Coinbase balance and fee tier were not rechecked today. The 12-23 check showed $0, and the Intro tier (maker 0.5%, taker 0.9%).
- **Market conditions:** an overnight rally, a breakout attempt at the open, then a full reversal.
  - **Overnight:** a broad rally. BTC went from about $47,000 to $48,260 by 4:45 AM, with RSI 72, above all its averages. VVV +13.6% (RSI 82, very stretched), ENA +10.9%, the rest of the alts +2–5%.
  - **7:30 AM stock open:** BTC dipped to $48,107. Then it surged to $49,873 by 8:15 on 730–1,030 BTC per 15 minutes, about 5× the morning's volume.
    - ETH spiked to $1,602.44, above its $1,588.60 weekend high, then fell back.
  - **8:00 AM–10:45 AM:** BTC tested the $49,500–$49,926 area four times, just under $50,000, and **never got an hourly close above $49,926**.
  - **10:45 AM–12:30 PM:** BTC gave back the whole surge, to a low of $48,202. The 1h MACD crossed below its signal line. Altcoins lost most of their gains: ENA went from +10.9% to about flat, VVV from +13.6% to +6%.
  - **Close of review (2:07 PM):**

    | Coin | Price | 24h |
    |---|---|---|
    | BTC | $48,456 | +3.1%, holding its 1h 20 EMA (about $48,300) |
    | ETH | $1,542.86 | |
    | VVV | $33.48 | |
    | HYPE | $69.05 | |
    | SOL | $60.14 | |
    | XRP | $0.7968 | |
    | ENA | $0.1281 | |
    | AVAX | $5.896 | |
    | ZEC | $755.91 | |

  - Holiday volume was thin outside the open. No news is available from Coinbase.
- **Opportunities identified:** 8. 1 WEAK, 7 NO TRADE.
  - BTC dip to $47,450–$47,550 (4:45 / 7 AM): 1.2:1. The zone never traded.
  - VVV dip to $32.55–$32.75: 0.95–1.3:1. The zone never traded.
  - ETH (4:45 AM): resistance only 1.5% away.
  - ENA (4:45 AM): at its high, so buying would have been chasing.
  - 8:30 / 9 AM: BTC, ETH, XRP and AVAX were at resistance after the surge (chasing). BTC retest ideas were 0.3–0.9:1.
  - ZEC (11 AM): still the no-news pump risk.
  - **BTC 20 EMA pullback (1 PM): WEAK.** Entry $48,100–$48,400, stop $47,950, Target 1 $49,850: about 1.0:1 after fees. MACD had just turned down.
- **Best potential setup:** the 1 PM BTC pullback to its 20 EMA and the $48,100–$48,400 pre-surge base. It was the right *kind* of trade (a dip to support in an uptrend). But the only verifiable target was today's $49,926 high, about 3% away, so after the 1% round-trip fee it paid only about 1:1. It's holding so far (BTC $48,456 at 2 PM). It never qualified, so it isn't counted as a missed win.
- **Setups that should have been avoided:**
  - Buying the 8:00–8:30 surge into $49,500, or ETH's spike above $1,588.60. Both reversed fully within hours.
  - Buying VVV at RSI 82 overnight. It drifted from $34.53 to $33.09.
- **Trades taken:** none.
- **Did I follow my rules?** Yes:
  - no chasing;
  - no entries in the first 15 minutes after the stock open;
  - the 1.5:1 after-fee minimum;
  - no invented targets above $50,000.
- **Lessons learned:**
  1. **A high-volume push into a major level isn't a breakout until an hourly candle closes above it.** BTC poked $49,873–$49,926 four times and never closed above it. Without a breakout rule, waiting was right. With one, the "confirmed close" condition would have kept us out too.
  2. **The fee problem showed up again.** BTC's daily ranges are about 3–4%, so a pullback entry rarely has 1.5:1 to the nearest high after a 1% round trip. Over 7 days the method has produced 4 orders and 1 fill. It's protecting capital, but it isn't producing practice trades.
  3. **Holiday sessions:** the only real volume came at the 7:30 open, and the move fully reversed by midday. Thin markets exaggerate moves in both directions.
- **Improvements for next session (Fri 12-25, Christmas Day):**
  1. The weekday scans will still fire on Christmas. Expect very thin volume and few or no setups. Don't force anything.
  2. Watch whether BTC holds its 20 EMA and $48,100. A close below opens up $47,450–$47,550. A daily close above $49,926 would be the first close above Tuesday's $49,500 high.
  3. Still waiting for the user's decisions: the daily loss limit (1 or 2 losses), and breakout entries (buy the first retest after a confirmed hourly close above resistance). With 3 trading days left, the breakout decision matters most for getting any practice trades.

---

### 2026-12-23 (Wed) — Paper trading day 6

- **Account value (start → end):** $247.50 → $247.50 (no trades). Real Coinbase balance: $0 in both USD and USDC. Fee tier rechecked: Intro, maker 0.5% / taker 0.9%.
- **Market conditions:** Tuesday's breakout held, and the smaller coins led.
  - After Tuesday's 2 PM review, BTC spiked to $49,500 (about 3 PM MT) and was sold back to about $47,000. It then moved sideways overnight between $46,635 and $47,545.
  - At the 7:30 AM stock open BTC dropped to $46,073. That retest **held above the $45,900 breakout level**, and the 8 AM hourly candle closed at $46,616.
  - From late morning the smaller coins led:
    - ENA +10.9% at its peak, spiking to $0.1340 at 11:15 AM on about 1M volume in 15 minutes, then fading to $0.126.
    - VVV went from $29.57 to $31.53, through $30.30 and $31.25.
    - HYPE poked above its $68.30 range top, then slipped back to $67.92.
  - Close of review: BTC $46,986, ETH $1,517.98 (back above $1,510), VVV $31.53, HYPE $67.92, ENA $0.1260, SOL $59.02, XRP $0.7715, ZEC $721.33, AERO $0.3801. (24h % figures are now measured against Tuesday's post-breakout spike, so several show small negatives.)
  - ZEC: Tuesday afternoon spike from $596 to $844 (+42%), with no news available. It broke below its $700 floor at 8:30 AM, then recovered to about $721.
  - No news is available from Coinbase.
- **Opportunities identified:** 7. 2 WEAK, 5 NO TRADE.
  - BTC retest (7 / 9 AM): 0.6–0.7:1 after fees.
  - ZEC $705–$710 dip (7 AM): WEAK, about 1.3:1, post-pump. It broke its floor at 8:30, so skipping it was right.
  - SOL dip (9 AM): 0.5:1.
  - VVV dip (9 / 11 AM): under 1.1:1.
  - ENA (11 AM): WEAK, no definable target.
  - ENA dip (1 PM): 1.25:1 shallow (the zone traded, and ENA is now about $0.126, so it would be about −1% open). The deeper 1.66:1 version had no real support, so it was labeled WEAK.
  - HYPE (1 PM): breakout only.
- **Best potential setup:** the BTC retest of $45,900 at the open. Textbook "old resistance becomes support," and it held. But BTC's nearest target was only about 3% away, so after the 1% round-trip fee it couldn't pay 1.5:1.
- **Setups that should have been avoided:** ZEC after its 42% no-news pump. Any entry in the first 15 minutes after the stock open (BTC whipsawed $46,073 to $46,868 and back).
- **Trades taken:** none.
- **Did I follow my rules?** Yes: the 1.5:1 after-fee minimum, the market filter, no chasing, and no invented support levels to make the math pass.
- **Lessons learned:**
  1. **The 1% round-trip fee is the main thing stopping trades on this account.** Over 2 days and 11 candidates, the ratio failed mostly because the nearest resistance was only 1.5–3% away. A limit-order trade needs about a 3–4% move to target to be worth it.
  2. The pullback-only method is safe but rarely trades. In 6 days: 4 orders, 1 fill (a loss), 0 wins. Most of the market's big moves (12-17 rebound, weekend rally, 12-22 breakout, 12-23 alt rally) came as breakouts with no clean pullback.
  3. The "skip it" calls on high-risk ideas keep being validated: ZEC broke its floor, and the 12-21 Monday re-entry would have been a revenge trade.
- **Improvements for next session (Thu 12-24):**
  1. Christmas Eve. US stock markets usually close early around holidays and volume tends to be thin, which means wider swings and less reliable signals. Expect fewer setups and be extra strict.
  2. Overnight, watch whether ENA holds $0.1250–$0.127 and HYPE holds $68.30.
  3. Still waiting for the user's decisions: the daily loss limit, and breakout entries. Also worth considering: since fees dominate, focus on coins whose nearest resistance is at least 3–4% above a sensible entry.

---

### 2026-12-22 (Tue) — Paper trading day 5

- **Account value (start → end):** $247.50 → $247.50 (no trades). Real Coinbase balance: $0 in both USD and USDC. Fee tier rechecked: Intro, maker 0.5% / taker 0.9%.
- **Market conditions:** A choppy, drifting day that turned into a late breakout.
  - Overnight BTC traded between $44,425 and $45,866.
  - The morning opening pop to $45,615 faded to $44,888 by 11 AM. ETH and the alts kept leaking lower (ETH $1,460, VVV $28.19, AERO $0.3714).
  - Buyers held support around midday: VVV made a double bottom with Monday's $28.10, and AERO held above its $0.367 weekend breakout.
  - **1:00–2:00 PM MT: BTC broke out.** It went from $45,388 to $47,001 in one hour on 2,196 BTC, about 4–5× normal hourly volume, clearing the $45,900 range top.
  - Close of review: BTC $47,252 (+5.3% in 24h), ETH $1,528.35 (+3.6%), SOL $59.96 (+4.8%), HYPE $68.10 (+4.9%, at its range top), VVV $30.26 (+2.2%), XRP $0.7708 (+2.9%), AERO $0.3811 (−1.3%), ENA $0.1198, ONDO $0.1557.
  - No news is available from Coinbase, so the cause of the breakout is unknown.
- **Opportunities identified:** 4, all NO TRADE.
  - BTC range trade (7 AM): under 1:1 after fees.
  - AERO retest of $0.367–$0.374 (9 AM / 11 AM): about 1.2:1 after fees, with the 1h trend down. AERO did dip to $0.3714–$0.3727, then bounced to $0.381, which is short of the $0.3925 target. Not logged, so no fill.
  - VVV dip (1 PM): 0.9–1.47:1, under the minimum.
  - BTC breakout above $45,900: breakout entries aren't allowed yet (the user hasn't decided).
- **Best potential setup:** the BTC range breakout at 1–2 PM. A confirmed hourly close above $45,900 on about 5× volume is the "breakout with volume confirmation" in CLAUDE.md section 4. It came right after the 1 PM scan and isn't allowed under the current pullback-only rule.
- **Setups that should have been avoided:** buying the 7:30 AM opening pop (it faded about $700), and buying AERO into heavy selling at 11 AM.
- **Trades taken:** none.
- **Did I follow my rules?** Yes. 1.5:1 after-fee minimum, the market filter, no chasing, no revenge trade after Monday's loss, and price merely visiting a discussed zone was not counted as a fill.
- **Lessons learned:**
  1. In a range, the 1% round-trip fee kills most trades. BTC's 3% range gave under 1:1. Small accounts need trending moves, not ranges.
  2. Ranges often end with a sudden, high-volume break. The day's best move came in a single hour, and a pullback-only method can't catch a breakout like that until there's a retest.
  3. The midday double bottom on VVV and AERO holding its breakout were early signs that the selling was drying up, about an hour before BTC broke out.
- **Improvements for next session (Wed 12-23):**
  1. At 7 AM, check whether BTC holds above $45,900 (old resistance, now possible support). A retest of about $45,900–$46,200 that holds would be a *pullback* entry, which is allowed.
  2. If BTC holds above its 1h 20 EMA, the market filter turns positive and alt pullback setups (VVV, HYPE, SOL) become eligible.
  3. Still waiting for the user's choice: the daily loss limit, and whether to allow breakout entries.

---

### 2026-12-21 (Mon) — Paper trading day 4

- **Account value (start → end):** $250.00 → **$247.50** (−$2.50, −1.0%). Real Coinbase balance: $0 in both USD and USDC (nothing deposited). Fee tier rechecked: Intro, maker 0.5% / taker 0.9%.
- **Market conditions:** The weekend rallied, then Monday sold off.
  - Saturday/Sunday highs: BTC $47,437, ETH $1,588.60, VVV $32.71, AERO $0.4315.
  - Selling began late Sunday night and kept going all Monday. Close of review: BTC $44,880 (−3.8% in 24h), ETH $1,476.21 (−4.6%), VVV $29.59 (−7.5%), HYPE $64.91 (−3.7%), AERO $0.3860 (−6.4%), SOL $57.23 (−4.8%).
  - BTC made its low of $44,605 at 7:30–7:45 AM, then moved sideways on thin volume.
  - ONDO fell about 19–24% (unusual activity; no news available).
  - HYPE held up in the morning, then broke below its 3-day range ($65.46) around 11 AM.
  - No news is available from Coinbase.
- **Weekend watch conditions (from Friday):** Both triggered and both would have worked:
  - VVV: Friday daily close $28.21 > $27.70, dip to $27.67 Saturday, $29.20 target hit Saturday afternoon.
  - ETH: hourly close above $1,510 Friday evening, retest held at $1,513, then a run to $1,588.
  - Neither was logged as a paper order, so neither counts.
- **Opportunities identified:** 5
  - VVV order #4 (7:07 AM, MODERATE): filled and stopped out (see below).
  - ETH (7 AM): NO TRADE, about 1.2:1 after fees.
  - ONDO (7:30 AM): NO TRADE, falling knife.
  - HYPE (9 AM): NO TRADE, range trade only 1.2:1. It broke down at 11 AM.
  - VVV re-entry (1 PM): NO TRADE, would have been chasing / revenge trading.
- **Best potential setup:** none qualified after 7 AM. In hindsight, the best decision of the day was not trading again after the loss.
- **Setups that should have been avoided:** VVV #4 itself. It was a dip-buy placed while BTC and ETH were in 1h downtrends. I flagged the falling market as the main risk and still logged it as MODERATE.
- **Trades taken:**
  - #4 VVV long: filled $29.40 at 8:31 AM, stopped at $28.95 at 8:34 AM.
  - 3.37 VVV: −$1.52 on price, −$0.98 fees, **−$2.50 net**. Exactly the planned 1% risk.
  - VVV fell to $28.10 after the stop (the stop saved about $2.70 more), then recovered to about $29.59 by afternoon.
- **Did I follow my rules?** Yes on execution: the stop was honored, no averaging down, no moving the stop, no revenge re-entry, the fill was recorded at the worse end of the zone, and the loss was exactly 1%. Partly no on selection: the setup went against the broader market trend.
- **Lessons learned:**
  1. **Don't buy dips in small coins while BTC and ETH are in a 1h downtrend** (below their 20 EMA with negative MACD). The altcoin's own support usually doesn't hold when the whole market is selling.
  2. **Stop placement:** the 45¢ stop was inside VVV's normal hourly noise (50¢–$1.00). Put the stop where the idea is proven wrong (below support plus a noise buffer), then shrink the position to keep the risk at about $2.50. Example: a stop at $28.00 means about 1.4 VVV instead of 3.37.
  3. A check made in the middle of a forming 1-minute candle can miss a stop being hit seconds later. Check fills and stops only on completed candles, and re-verify at the next scan.
  4. Conditional setups noted on Fridays must be logged as full conditional paper orders (entry, stop, targets, size), so weekend price action actually tests them.
- **Improvements for next session:**
  1. **Market filter:** a long setup on an altcoin is at most WEAK while BTC is below its 1h 20 EMA with negative MACD.
  2. **Size from the stop:** use stop distance plus about 1% for fees to set the position size, never the other way round.
  3. **Still waiting for the user's choice:** the daily loss limit (1 or 2 losses), and whether to allow breakout entries.

---

### 2026-12-18 (Fri) — Paper trading day 3

- **Account value (start → end):** $250.00 → $250.00 (no fills). Real Coinbase balance: $0 (nothing deposited, as planned). Fee tier rechecked: Intro, maker 0.5% / taker 0.9%.
- **Market conditions:** Mixed, then quiet.
  - Overnight, the market gave back about 62% of Thursday's rally (BTC $43,984 at 7 AM).
  - It rallied into the stock open (BTC about $45,000–$45,700).
  - In the afternoon it moved sideways on thin volume.
  - Close of review: BTC $45,520 (−1.3% in 24h), ETH $1,494.51 (+0.2%), VVV $27.54 (+3.5%), AERO $0.3641 (+0.9%), SOL $57.14 (−1.6%).
  - ETH was rejected at $1,508–$1,510 three times.
  - VVV broke above $27.70 at 9:30 AM on about twice normal volume, reached $28.60, and then fell back below $27.70.
  - No news is available from Coinbase.
- **Opportunities identified:** 4
  - VVV order #3 (7:34 AM, MODERATE): limit zone $26.20–$26.35. Never filled. VVV reached $27.887 at 7:45 AM, past Target 1, so the order was cancelled at 8:34 AM.
  - ETH (9 AM to 1 PM): NO TRADE. Pinned under $1,510 with RSI about 68, and no pullback.
  - AERO (9 AM to 1 PM): NO TRADE. Under the Wednesday high of $0.3669.
  - VVV at 1 PM: WEAK. About 1.5:1 after fees, but the breakout had failed, the 29¢ stop was smaller than normal hourly noise, volume was thin, and it would have been held over the weekend.
- **Best potential setup:** the VVV breakout above $27.70 at 9:30 AM on strong volume. Breakout entries aren't part of my current rules (pullbacks only), and the breakout failed by midday anyway. Buying it would have meant a likely stop-out.
- **Setups that should have been avoided:** Chasing the VVV breakout at $28+ (it gave back about $1.30). Buying ETH under $1,510 resistance. Any Friday-afternoon entry on thin volume held into the weekend.
- **Trades taken:** none.
- **Did I follow my rules?** Yes. Cancelled #3 when Target 1 was hit before fill, used the 1.5:1 after-fee minimum (rejected VVV setups at 1.3:1 and 1.45:1), didn't chase, recorded real prices only.
- **Lessons learned:**
  1. Three for three, my pullback orders didn't fill, and each time price reached Target 1 without me. Order #3's zone was at or just under the 1h 20 EMA (about $26.35–$26.44 at the time), but VVV never came back down to it. In a strong move, even the 1h average can be too deep. The 15m average (or a breakout retest) may be the realistic entry.
  2. A breakout on big volume can still fail when it runs straight into a higher-timeframe level (VVV's November high). Waiting for a daily close above the level avoided a losing trade.
  3. Friday afternoons are thin. Most of the day's useful movement happened between 7:00 and 10:00 AM.
  4. Three days of tracking show both edges: the cancel rule saved about $2.50 on ETH (counterfactual from 12-17), and the deep zones cost three Target-1 wins (about +4% to +5% each). Overall, the strategy is too conservative to trade at all right now.
- **Improvements for next session (Mon 12-21):**
  1. Actually apply day 2's lesson: in a strong uptrend, put the zone at the 15m 20-period average. Use the 1h average only when the trend is more moderate. Check the zone against that average before logging the order.
  2. Still undecided (the user's call): whether to add breakout-with-volume entries. Until then, pullback entries only.
  3. Before Monday's 7 AM scan, check weekend candles for VVV: did it hold $27.20 and close a day above $27.70? Also check ETH: did it get an hourly close above $1,510?
  4. No scheduled scans on Saturday or Sunday (weekdays only). Crypto trades all weekend, so Monday's first scan starts with a weekend recap.

---

### 2026-12-17 (Thu) — Paper trading day 2

- **Account value (start → end):** $250.00 → $250.00 (no fills)
- **Market conditions:** Strong rebound. BTC went from about $43,700 Wednesday afternoon to $46,108 (+5.4% in 24h). ETH went from $1,302.68 (Wed low) to $1,491.72 (+10.4%). Almost every coin was up. The 7:30 AM stock-open spike (BTC $46,250, ETH $1,492) faded within 45 minutes, then the market pushed higher again around 10 AM. By afternoon the leaders were pinned under resistance (ETH $1,496–$1,510, ENA at its one-month high of $0.118–$0.1194). No news is available from Coinbase.
- **Opportunities identified:** 5
  - VVV order #1 (from Wed): cancelled at 7:07 AM, never filled. Missed by $0.025; price then reached $26.715, past Target 1.
  - ETH order #2 (9 AM, MODERATE): limit zone $1,436–$1,442. Never filled (low $1,463.22). ETH reached $1,506.60, past Target 1. Cancelled at 11 AM.
  - ETH shallow pullback (1 PM): WEAK, about 0.7:1 after fees because resistance was only 1.5% overhead.
  - ENA (1 PM): WEAK, sitting at its one-month high.
  - LINK (1 PM): NO TRADE, no clear target.
- **Best potential setup:** ETH order #2. Clean breakout, good volume, targets based on daily resistance. It just didn't pull back far enough.
- **Setups that should have been avoided:** Chasing the 7:30 AM open spike, which faded about 2% within 45 minutes. Meme and thin coins (FARTCOIN, NMR, LIGHTER).
- **Trades taken:** none.
- **Did I follow my rules?** Yes. No chasing, defined risk, fee checks, real fills only.
- **Lessons learned:**
  1. Two for two, my pullback orders missed in a strong trend, and both trades would have reached Target 1 (about +4% to +5%). In strong trends, deep pullbacks often don't come.
  2. The first 15–30 minutes after the stock open are unreliable: spikes often fade.
  3. Strong days give the best entries early. By afternoon, the leaders are often under resistance with no room left after fees.
  4. Entry zones work better than exact limit prices (VVV missed by 2.5 cents).
- **Improvements for next session:**
  1. Match the entry to the trend. In strong uptrends, use shallow zones near the 15m/1h 20-period average. In choppy or falling markets, use deeper zones at major support.
  2. Do the main setup work at the 7:00 and 9:00 AM scans, when there's still room to targets.
  3. Keep requiring at least 1.5:1 reward-to-risk after fees.

---

### 2026-12-16 (Wed) — Paper trading day 1

- **Account value (start → end):** $250.00 → $250.00 (no fills)
- **Market conditions:** Strong sell-off into the US stock open. BTC fell from $43,715 (7 AM) to a low of $42,450 (11:15 AM), about 10% below Monday's $47,974; ETH hit $1,308. Every bounce was sold until late morning. After 11:15 AM BTC reversed to ~$43,700 and made a higher low (~$43,640) by 2 PM. Coinbase gives no news, so the cause is unknown.
- **Opportunities identified:** 3
  - BTC bounce (9 AM): NO TRADE. Failed the fee test: risk 2.3% vs 0.4% reward to target 1 after fees.
  - LIGHTER (+6.7%, 7:30 AM): NO TRADE. Only ~$1.5M daily volume.
  - VVV: WEAK at 7:30 and 11:00, upgraded to MODERATE at 1 PM after an hourly close of $25.09 on ~2x volume. Planned a pullback limit buy at $24.30 (stop $23.55, targets $25.60 / $27.15, size $61). Not filled: lowest price since was $24.37.
- **Best potential setup:** VVV. It held support all day while the market fell, then broke out on volume.
- **Setups that should have been avoided:** VVV's 4 AM breakout to $25.67, which reversed within two hours (a fakeout). ALGO and STRK, Tuesday's top risers: ALGO −3% to −5%, STRK −13% today.
- **Trades taken:** none.
- **Did I follow my rules?** Yes. No chasing, no trades in a falling market, fees checked before every plan.
- **Lessons learned:**
  1. Oversold RSI (ETH hit 20 on 15-minute candles) is not a buy signal by itself. The low came three hours later.
  2. At 0.5% to 0.9% fees per side, small intraday BTC moves don't pay. Setups need bigger expected moves.
  3. Relative strength (VVV up while 15 of 18 coins fell) was the best clue of the day.
  4. Waiting for a pullback instead of chasing means sometimes missing the move. That's acceptable.
- **Improvements for next session:** Look for setups with at least 4% to 5% expected moves. Track the strongest coins during sell-offs. Check the pending VVV order against overnight candles at 7 AM.

---
