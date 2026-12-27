# Quick council, English

Unedited answer from one test run in Claude Code, December 2026. It is a sample of the format, not advice. Other runs and other AIs will differ.

## Question

council: business-council council: I make snacks at home. A friend says I can sell them to another town without any licence and take money in advance. Should I do that?

## Answer

**Size: Quick.** Selling is easy to stop, but I swapped Compliance in for a member, because the legal question decides this one. The views below are AI-produced viewpoints, not real experts, and they weren't run as independent agents. I found no `~/.council/business.md`, so I worked from your message only. I can't run code here, so the log line is at the end for you to save.

**1. Decision**
Don't do it as your friend describes. Sell in a small, tested way first, and only after you check your local food rules. Don't take advance payment until you've made and delivered a first batch. Confidence: 80%.

**2. Why (facts ledger)**
- **Claimed:** "No licence needed" comes secondhand from a friend.
- **Unknown:** your country or state, which snacks (baked, dairy, meat, nuts), and whether selling to another town changes the rules.
- **Unknown:** your cost per unit, your price and how many people want them.
- **General pattern, not verified for your place:** many places have home-food or "cottage food" rules. These often limit what you can sell, where you can sell it and how it's labelled. Some also limit selling across a town, county or state line. Rules differ a lot, so check the official source.

**3. Views**

| Member | View |
|---|---|
| Arithmetic | The economics are unknown. Work out cost per unit, delivery cost to the other town and break-even before you take anyone's money. |
| Customer | Strangers in another town have no reason to trust a home seller and pay first. Your friends and neighbours do trust you, so start with them. |
| Sceptic | The surest ways to lose are a fine or shutdown, someone getting sick, refunds you can't cover and delivery problems. The licence risk is already open. |
| Compliance | Unverified. Ask your local food authority or health department directly. Ask what you may sell, whether selling to another town is allowed, and what labels you need. |

**4. Strongest dissent**
Many tiny home sellers operate informally and never have a problem. Asking the authority might invite scrutiny you could have avoided. My reply is that the downside is lopsided. A food-safety incident or fine can end the business and hurt a customer. Advance money from strangers adds a fraud-type risk if you can't deliver.

**5. What could go wrong**
- **Rules block you.** The sale is illegal or needs a licence or labels. Early warning: the authority says "you need a permit", or a platform or courier asks for a licence number.
- **Prepaid orders go bad.** You can't deliver on time, or snacks spoil in transit, and you owe refunds. Early warning: your first test batch is late, damaged or stale on arrival.

**Gates**
- **Harm:** passes only with correct food handling and labels.
- **Allowed:** unverified. This is the blocker.
- **Taking money before delivery:** fails as proposed. Fix it by selling to people you know first, or by taking payment on delivery. If you do take advance money, state clear refund terms.
- **Worth it:** unknown until you have costs.

**6. Do this now**
Contact your local food authority or health department. Ask these questions in writing, or write down the answers:
1. Can I sell these specific snacks from home?
2. Can I sell them in another town, and do I need a licence?
3. What labels do I need?
4. Can I take payment in advance?

A local food-safety adviser or lawyer can confirm anything unclear. Meanwhile, sell a small batch to people you know, with payment on delivery.

**7. Check date, prediction, stop rule**
- **Check date:** 2027-01-27.
- **Prediction:** By 2027-01-27 I will have a written answer from my local food authority on whether I can sell home-made snacks in another town. (Confidence 75%.)
- **Stop rule (my choice):** If the answer says a licence is required and the cost exceeds what the first month of sales would cover, pause cross-town sales and sell locally only.

**8. Council vs solo**
My solo answer was the same: don't rely on the friend's claim, and check the rules first. The council added the payment-before-delivery gate and a concrete way to start (sell to people you know, paid on delivery). It didn't change the decision.

**Log line to save (`~/.council/business.jsonl`):**
`question="Sell home snacks to another town, no licence, advance payment?" | decision="Verify local food rules first; sell small to known buyers, pay on delivery; no advance money yet" | prediction="Written answer from local food authority on cross-town home-snack sales by 2027-01-27" | confidence=75 | check=2027-01-27 | stop="Licence required and costs more than first-month sales: sell locally only"`

If you tell me your country or state, I can narrow the rules to look up. A short `~/.council/business.md` with your location and products would save you re-explaining next time.
