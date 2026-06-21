---
name: morocho
description: "Morocho — manage X/Twitter content, generate branded copy, monitor community metrics, and schedule recurring posts for the $MOROCHO token on Base Network."
---

# Morocho Skill

Manage the Morocho ($MOROCHO) memecoin brand on Base Network. Inspired by the legendary Dogo Argentino who fought two pumas to save children — fearlessness, loyalty, and unbreakable spirit on the blockchain.

## Key Links

- Website: https://v0-morocho.vercel.app/
- X/Twitter: https://x.com/MorochoPEG
- Network: Base
- Token: $MOROCHO (100B supply)

## Brand Voice

Tone: fearless, loyal, bold, community-first. Not corporate. Think guardian energy — protective, fierce, poetic when it counts. Use dog/warrior/guardian metaphors. Emoji: 🐕⚔️🛡️🔥

## Workflows

### 1. X/Twitter Content Automation

Use the `xurl` skill to post and manage tweets from @MorochoPEG.

**Post types:**
- **Lore tweets**: Short stories about the real Morocho, the Dogo Argentino hero from Misiones, Argentina
- **Hype tweets**: Market sentiment, "Guardian Army" rallying cries, milestone celebrations
- **Community calls**: Staking updates, NFT drops, roadmap progress, holder milestones
- **Engagement**: Reply to mentions, quote-tweet relevant Base/memecoin content

**Workflow:**
1. Generate tweet copy (see Content Generation below)
2. Post via `xurl` — `xurl post "<text>"` for plain text, `xurl post-media` for media tweets
3. Confirm post URL and log it

### 2. Content Generation

Generate Morocho-branded copy on demand. Categories:

**Lore Snippets** — Real Morocho story fragments:
- The two-puma fight in Misiones
- The children he saved
- His battle scars and survival
- The bond between dog and family

**Slogans & Taglines:**
- "Fearless. Loyal. Unbreakable."
- "Born from courage. Forged in loyalty."
- "The legendary guardian of Base."
- "Two pumas couldn't stop him. Neither can the market."

**Hype Threads** — Multi-tweet threads:
1. Hook: bold opening line
2. Lore: connect to Morocho's story
3. Utility: tokenomics, staking, NFTs
4. CTA: join the Guardian Army

**Community Updates:**
- Holder milestones
- Roadmap progress
- Staking/APY announcements
- Partnership reveals

**Workflow:**
1. User specifies type: lore / hype / slogan / update / thread
2. Generate copy matching brand voice
3. If posting: proceed to X/Twitter workflow
4. If drafting: present copy for review before posting

### 3. Community Monitoring

Track Morocho ecosystem metrics from the website and on-chain data.

**Metrics to monitor:**
- Market cap and price (from website or DEX)
- Holder count
- Daily transaction volume
- NFT Guardian collection status
- Staking pool stats (30-day, 90-day)

**Workflow:**
1. Fetch website: `web_fetch https://v0-morocho.vercel.app/`
2. Parse current stats (market cap, holders, supply data)
3. For on-chain data: use ACP wallet/tools to check Base network if contract address is known
4. Compare with previous snapshot if stored in memory
5. Report changes and flag milestones

### 4. Scheduled Posts

Set up recurring content cadences using cron jobs.

**Suggested schedule:**
- **Daily Lore**: One lore tweet per day (rotate stories)
- **Weekly Hype Thread**: Full thread every Monday
- **Milestone Alerts**: Auto-post when holder count or market cap hits targets
- **Community Check-in**: Bi-weekly stats update

**Workflow:**
1. Create cron job with `cron add` using `sessionTarget: "isolated"` and `payload.kind: "agentTurn"`
2. Payload message triggers Morocho skill content generation + posting
3. Use `delivery.mode: "announce"` to confirm posts back to user
4. Store schedule state in memory for tracking

## Tokenomics Reference

- Symbol: $MOROCHO
- Network: Base
- Total Supply: 100B
- Community & Rewards: 40%
- Liquidity Pool: 25%
- Development: 20%
- Marketing: 15%
- Staking: 30-day and 90-day tiers (rates TBA)

## Roadmap Status

- ✅ Q2 2024: Genesis Launch (token dev, community building, brand, socials)
- ✅ Q3 2024: Guardian Army (NFT collection, staking platform, partnerships, 100K members)
- 🔵 Q4 2024: Expansion (exchange listings, governance, mobile app beta, global marketing)
- ⏳ Q1 2025: Evolution (DeFi integration, L2 deployment, charity foundation, metaverse)

## Safety Notes

- Always preview generated content before posting externally
- Never post wallet keys, private info, or unsolicited financial advice
- Respect X/Twitter rate limits
- Tag all external posts with user approval workflow unless explicitly auto-approved
