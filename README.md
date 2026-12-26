# 7 days to die server rental: 7D2D.net plans, real costs, refund rules, crossplay and which tier to choose

If you want a **7 Days to Die server rental** that specializes in the game rather than treating it as one item on a huge hosting catalogue, **7D2D.net is a credible option for PC groups, modded worlds and small console crossplay groups**. Its appeal is not simply the advertised $5.99 starting price. You also get a purpose-built control panel, one-click installers for several overhaul packs, FTP, Telnet and RCON access, backups, DDoS protection and a choice of North American, European, UK and Australian locations.

There are catches worth knowing before you pay. The refund window is short and more restrictive than “two-day money-back guarantee” makes it sound. Crossplay has a strict console-safe configuration. And while the company advertises responsive specialist support, its terms explicitly describe support as “best effort” with no response-time SLA.

**My short buying advice:**

- **Cheapest ordinary PC server:** start with the $5.99/month S plan.
- **PC plus PS5 or Xbox players:** use the $9.99/month M plan, but limit the server to eight players and an 8K or smaller world.
- **Mods, imported saves or Darkness Falls:** start at M, as 7D2D.net itself recommends, and check that your chosen mod build supports the game version you intend to run.
- **Very large worlds or bigger public servers:** compare L and XL, but confirm per-server RAM with support before treating a higher player-slot limit as proof of sufficient memory.

*Affiliate disclosure: the purchase links in this article are my 7D2D.net referral links. I may earn a commission if you buy through them, at no additional cost to you. That gives me a reason to recommend the service, but it also gives me a reason to steer you away from a plan you would end up refunding—or struggling to refund.*

## 7D2D.net plans and current prices

All four plans below are billed in US dollars. The published figures are monthly prices; its billing terms allow billing periods of **1, 3, 6 or 12 months**, with automatic billing at the start of each period through the Stripe or PayPal account connected to your Supercraft account.

The “maximum world size” figures mean the largest world you can generate or upload, not a promise that a particular map or mod set will run smoothly at that size.

| Plan | Listed price | Slots and tier limits | Key differences and best fit | Buy |
| --- | ---: | --- | --- | --- |
| **S** | **$5.99/month** | **8 slots**; entry plan | Cheapest entry point for a small vanilla PC group. The public plan summary does not give the same world-size, support-tier and CPU-priority figures shown for the larger plans. | [ Rent the 8-slot S plan](https://7d2d.net/server-hosting-plan-S?fpr=li-878011) |
| **M** | **$9.99/month** | **16 slots**; support tier 3; CPU priority tier 3; **10K maximum world** | 7D2D.net’s recommended starting point for mod support, save imports and crossplay. Also its suggested starting point for Darkness Falls. | [ Rent the M plan for mods or crossplay](https://7d2d.net/server-hosting-plan-M?fpr=li-878011) |
| **L** | **$17.99/month** | **32 slots**; support tier 2; CPU priority tier 2; **12K maximum world** | More slots, a larger world ceiling, higher CPU-priority tier and better support priority than M. Useful for a growing PC group, not a way to raise the eight-player console recommendation. | [ Rent the L plan for a larger PC group](https://7d2d.net/server-hosting-plan-L?fpr=li-878011) |
| **XL** | **$29.99/month** | **64 slots**; support tier 1; CPU priority tier 1; **16K maximum world** | Highest slot limit, largest supported world size and top-listed CPU and support priority tiers. Aimed at large or public PC servers rather than casual co-op. | [ Rent the XL plan for a large server](https://7d2d.net/server-hosting-plan-XL?fpr=li-878011) |

One unusual extra is included with every plan: **a server for one additional game on Supercraft’s platform at no extra cost**, accessed with the same login. It is a genuine bonus if you also play games such as Valheim, Rust, Palworld or Project Zomboid, but it should not persuade you to buy more 7 Days to Die capacity than your group needs.

There is no contract or minimum term. You can buy a month, test the actual workload and decide from experience rather than committing to a long discount.

## Which plan should you buy?

### Choose S for eight or fewer PC players with a simple world

At $5.99/month, S is difficult to dismiss for a small private world where nobody is importing a huge mod pack. You are buying the lowest entry tier, so treat it as a starting configuration rather than assuming it has the same headroom as M.

The sensible use case is straightforward: eight friends, a modest world, ordinary base building and no requirement to support console players through a heavily customized setup. If you already know you want save imports or regular overhaul mods, spending the extra **$4/month to move from S to M** is easier to justify than migrating or upgrading after running into limits.

[👉 Start with the S plan if your group fits eight PC slots](https://7d2d.net/server-hosting-plan-S?fpr=li-878011)

### Choose M for the widest range of realistic use cases

M is the least awkward recommendation on this page. At **$9.99/month**, it costs less than many single-player games and sits at the tier 7D2D.net itself identifies for mod support, save imports and crossplay.

It also gives you a 10K maximum world size and better support priority than S. Those numbers do not mean every 10K map with a large overhaul will be effortless, but M gives you more room than the entry plan without jumping straight to $17.99 or $29.99.

For **Darkness Falls**, 7D2D.net recommends M or above. Its pitch is that you can get a working Darkness Falls server for under $10, which matches M’s $9.99 monthly price. Just do not confuse the low plan price with low hardware demand: the company describes Darkness Falls as a harder, longer and heavier mod pack, and recommends it from M upward for that reason.

### Use L and XL for capacity, not as a cure-all for poor mod compatibility

L raises the slot limit to 32 and the world-size ceiling to 12K. XL goes to 64 slots and 16K. Their CPU-priority and support-tier rankings also improve as you move up.

What the public summary does **not** provide is a clean per-plan RAM figure. The site advertises bare-metal Intel Xeon and AMD EPYC machines with up to 384GB RAM and NVMe storage, but 384GB is a description of the host infrastructure, not memory allocated to your individual server.

That distinction matters for a 10km or larger world running a substantial overhaul. Before buying L or XL primarily for memory headroom, ask support what RAM allocation your specific configuration receives. Player slots and maximum map size are useful capacity limits; they are not a substitute for memory specifications.

## Crossplay works, but the console-safe setup is deliberately narrow

7 Days to Die supports dedicated-server crossplay between **PC, PlayStation 5 and Xbox Series X|S**. That is good news for mixed groups. It does not mean a 32-slot, modded, EAC-disabled PC server becomes console-compatible.

7D2D.net’s own crossplay guidance is conservative, and you should follow it:

- Keep the server **vanilla**.
- Leave **EasyAntiCheat enabled**.
- Cap it at **8 players**, even if you buy a plan advertising 16, 32 or 64 slots.
- Use an **8K world, meaning 8192, or smaller**.
- Make sure every player is on a compatible game version.

For a new setup, the crossplay configuration check should include `ServerAllowCrossplay=true`, `EACEnabled=true`, `IgnoreEOSSanctions=false` and `ServerMaxPlayerCount` at eight or below. Missing one of these can prevent console players from finding or joining the server.

Console players cannot install client-side mods. A server-side-only modlet is a different case, but if you want the smoothest console setup, vanilla is the option with the fewest variables.

Plan M is the sensible crossplay starting point because 7D2D.net explicitly lists it among the plans suitable for vanilla console crossplay and recommends it for the surrounding backup and administration workflow. You are not paying for 16 console slots; you are buying the tier and management features, then setting the player limit appropriately.

If console players cannot see your server, work through the boring checks first: matching game version, selected region, active server-browser filters, crossplay settings and EAC. Avoid changing five settings at once or you will not know which one fixed it.

## Mods and overhaul packs: convenient installation, real version caveats

7D2D.net advertises one-click installation for **Darkness Falls, War3zuk, Asylum and Undead Legacy**, plus server-side options including **PROJECT Z and Vanilla Plus**. It says supported packs are version-pinned so the server build can match the 7 Days to Die build your group is running.

That is more useful than a generic FTP upload promise. It also lists the currently supported game builds as **V3.5 stable**, with **2.6, 3.2, 3.3 and 3.4 retained for pinned mod packs**. The existence of older branches is a strong hint that “supports V3.5” and “every overhaul runs on V3.5” are not the same statement.

A few practical rules will save you grief:

1. **Check the mod’s required game branch before ordering around it.** War3zuk is explicitly described as version-sensitive. Undead Legacy has shipped different lines for different game generations. Even a mod’s continued development does not make every old save or every release interchangeable.
2. **Assume a total overhaul belongs on a fresh world.** Installing a major overhaul into a treasured existing save is not a routine configuration change. Back up the old world and generate a new one where required.
3. **Know what players must install.** A server-side-only mod such as PROJECT Z needs nothing on clients. A total overhaul generally must be installed on the server and matched on every PC client.
4. **Expect EAC changes for some mods.** Mods containing DLL components commonly require EasyAntiCheat to be disabled, which also pushes you away from the recommended console crossplay configuration.
5. **Back up before changing the game build.** A version-pinned mod pack and an automatically updated game server can be working in opposite directions if nobody is paying attention to branches.

The good news is that 7D2D.net gives you the tools needed to manage this properly: a file manager, FTP access, mod and modpack loaders, configuration editing, backups and a web console. You are not locked into the one-click installer if a particular release needs manual handling.

## What the control panel and hosting package actually give you

The service runs its servers on dedicated infrastructure and advertises automatic installation, configuration and startup within **about three minutes after payment**. Instant setup also applies to the supported mod packs. That is a provider claim about provisioning, not a guarantee that generating a large random world or uploading a multi-gigabyte save will finish just as quickly.

The practical feature set is solid:

- Custom 7 Days to Die control panel
- File manager, plus FTP, Telnet and RCON access
- Mod, modlet and modpack management
- Game settings editor and configuration management
- Ability to add additional administrators
- Scheduled snapshots and restore options
- DDoS filtering on every server
- Bare-metal host infrastructure with NVMe storage
- Five worldwide regions across North America, Europe, the UK and Australia

Because backups are listed as scheduled snapshots, still make a deliberate backup before patching, replacing an overhaul or importing a save. An automated snapshot schedule is not a reason to overwrite your only known-good backup with the broken state you just created.

Its DDoS protection is provided through its hosting infrastructure, with OVH protection referenced on the site. Every server gets filtering; you do not need to buy it as an add-on.

For groups that do not want to operate Windows or Linux administration themselves, this is the main reason to rent. Running the free Dedicated Server Tool through SteamCMD is entirely possible, but your own machine must stay online, you must handle ports and firewall rules, and updates and mod branches become your responsibility. A rented server also keeps the world available when the friend who normally hosts it is offline.

## The refund policy is fair only if you read it as a strict claims window

This is the part I would want every referred buyer to read twice.

7D2D.net advertises a **2-day money-back guarantee** and a **2-day refund policy** in its terms. The detailed rules narrow that considerably:

- It applies to **new customers during their first two days as customers**, inclusive of the first day.
- It does **not** apply to recurring payments.
- A customer is entitled to **one refund only**.
- Later refunds for new subscriptions, including upgrades, can be rejected.
- Refund requests submitted **more than one day after cancellation** can be rejected.
- The refunded amount may be reduced by payment-processing operating fees that PayPal or Stripe do not return to the company.
- Refunded services may be terminated immediately, and the company is no longer obliged to support them.
- Refunds are not guaranteed where the customer has violated the terms.

Approval is only part of the timeline. The terms say processing by the payment vendor usually takes **1–5 working days**.

Cancellation itself is your responsibility. The service does not stop billing merely because you stopped playing. You need to cancel inside the customer area, check that the subscription status actually changed and keep the confirmation email. The terms specifically reject refund requests based on forgetting to cancel.

Also back up your world, configuration files and uploaded mods before cancelling. Do not treat a cancelled rental as free long-term storage, and do not assume backups will remain available indefinitely.

My practical suggestion is simple: **test on day one, not on the evening of day two**. Upload the save you actually intend to use, invite the real group, generate or load the intended map, and test the mod combination before calling the purchase a success. Set a calendar reminder well before renewal.

## Support and review scores: why expectations should be realistic

7D2D.net’s sales pages emphasize specialist support through Discord and describe help with setup, mods, saves, backups, updates and configuration. Its terms provide a more measured picture.

Support is offered by **email and Discord**, typically on a “best effort” basis. The terms say responses can take minutes or hours, but there is **no defined support-response SLA**. Priority depends on both the plan tier and the issue. Service faults receive the highest priority; game-tweaking questions from S-plan subscribers can receive the lowest priority. That lines up with the support tiers shown in the plan table.

There is also a noticeable difference between the company’s own review figure and independent feedback. Its site displays **4.3 out of 5 from 346 customer reviews**. The Trustpilot profile checked for this article showed **2.4 out of 5 from 13 reviews**, a much smaller sample.

The critical independent reviews are not all about server performance. Recurring complaints concern a cluttered control-panel layout, slow or unsatisfying support and disagreement over refund handling. A few positive comments on the company’s own site describe upgrades and helpful assistance. Neither source proves what your individual experience will be.

The sensible conclusion is not “avoid because of 13 reviews,” nor “trust the 4.3 score on the seller’s page.” It is to treat the rental as a **low-cost service with good feature depth but limited support guarantees**, and to protect yourself with prompt testing, clean backups and strict attention to cancellation.

## How it compares with other rental options

Prices below are public advertised rates and should not be compared by currency symbol alone. Some include VAT where applicable, while others are quoted in pounds or dollars. Hardware allocation also differs between slot-based and RAM-based plans.

| Provider | Entry pricing and configuration | Where it makes sense | How 7D2D.net compares |
| --- | --- | --- | --- |
| **7D2D.net** | $5.99/month for 8 slots; $9.99/month for 16 slots | Game-specific administration, pinned mod packs, FTP/Telnet/RCON and modest crossplay setups | Strong specialist tooling and an extra game server; strict two-day refund terms and limited published per-plan RAM information |
| **GTX Gaming** | From £8.80/month for 8 slots, with up to 10GB RAM and 100GB NVMe included free | Buyers wanting published memory and storage allowances, London hosting, slot changes and a 24-hour refund window | GTX is easier to evaluate on included RAM and has a shorter refund window by hours but broader terminology—24 hours versus 7D2D’s detailed two-day claims rules; 7D2D has the lower entry price and deeper one-click modpack positioning |
| **Space-Node** | From €6.60/month for 6GB RAM and 25GB NVMe; €8.80 for 8GB; larger tiers reach 16GB | Buyers who want every tier’s memory stated plainly, or who prefer RAM-led plan selection | Space-Node publishes more storage and memory detail per tier and offers annual discounts; 7D2D counters with its specialist modpack workflow and bundled second-game server |
| **Now-Heberg** | €7.49 including VAT/month for 8GB RAM, 3 vCores and 50GB NVMe; €13.99 for 16GB | European groups wanting transparent RAM, Pterodactyl, save imports and substantial backup/automation features | Now-Heberg’s hardware table is clearer for judging overhaul capacity; 7D2D’s US-dollar entry price is lower and its modpack-specific positioning is stronger |
| **Nexthosting** | Basic at €18.99/month with 12GB RAM, 4 vCores and 40GB NVMe; slots are not capped | Buyers who prefer paying for hardware rather than slots, and want Germany hosting | Nexthosting costs more but offers unusually clear resource-based sizing; 7D2D is better suited to a small group watching monthly cost |

Two competitors deserve particular mention if 7D2D.net’s weaknesses bother you.

**GTX Gaming** is a good fit when you value transparent included memory, UK infrastructure and full mod/config support. Its starting price is higher in the quoted currency, but you are not trying to infer capacity from slots alone.

**Now-Heberg or Space-Node** can make more sense for a RAM-heavy overhaul when their published memory allocations let you buy the amount you actually need. Neither advantage eliminates the need to verify mod compatibility. Hardware capacity cannot make a build designed for another game branch run correctly.

## A sensible first hour after renting

Once your server is deployed, use this order rather than inviting everyone immediately and troubleshooting in public.

**Match the game build first.** The server and clients need compatible versions. If you are pinning an older build for a mod pack, make sure everyone knows that updating Steam automatically may take them out of your group’s version.

**Choose the world deliberately.** Navezgane, a pregenerated world and a random generated world have different size and resource implications. For a random map, a world size around 6144, 8192 or 10240 corresponds to the familiar 6K, 8K and 10K choices. A new random-world generation can take several minutes.

**Set the world and save identity correctly.** Keep `GameName` simple and alphanumeric. Make sure `GameWorld` and `GameName` match the save you are importing. If you upload an existing PC game, you generally need both its save data and, for a generated map, its generated-world files.

**Use SandboxCode for current gameplay rules where required.** In V3 builds, settings that used to be edited as separate XML lines—including difficulty, day length, loot abundance and parts of Blood Moon configuration—are consolidated into `SandboxCode`. Build the rules in the game’s Sandbox Options menu, copy the resulting code, paste it into the `SandboxCode` value through your configuration editor and restart. Recreating an older save’s rules after moving it to V3 may require doing this again rather than expecting every legacy XML property to carry over.

**Lock down administration.** Set a private password if the server is not meant for strangers. Give friends admin rights only through proper administrator configuration rather than sharing the master control-panel login. Keep Telnet and web dashboard access secured or disabled if you do not use them.

**Test from outside your own connection.** Have a friend join through the server browser or by IP and port. For crossplay, confirm the console settings before diagnosing everything else.

**Take a clean backup after it works.** Once the world loads, the right mods are active and players can join, save and back up that known-good state. Only then start making optional changes.

## My final recommendation

7D2D.net is a good buy when its strengths line up with what you want to do: **low-cost PC hosting, a control panel built around 7 Days to Die, one-click overhaul options, access to the underlying files and a starting point for small vanilla crossplay groups**.

It is less compelling if you want a long, forgiving refund process, guaranteed rapid support for every configuration question, or a public per-plan RAM figure before choosing a tier. None of those concerns is solved by buying a bigger plan on impulse.

For most people reading this, the decision is between **S at $5.99** and **M at $9.99**. Choose S when eight PC slots and a simple world genuinely describe your group. Choose M if there is any real chance you will want mods, save imports, Darkness Falls or crossplay. That extra $4 buys a more flexible starting point and a more suitable support tier.

[👉 Check the current 7D2D.net plans and start your server rental](https://7d2d.net?fpr=li-878011)

Whatever plan you choose, test the actual workload inside the first day, download your backups, and put renewal and cancellation reminders in your calendar. Those habits matter more to getting good value than finding the lowest advertised price.
