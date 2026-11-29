# Attribution-Aware Bidding for Display Advertising

Can an ad platform spend less and deliver more value by bidding less on people who have just clicked an ad?

This project replicates and extends Criteo's research paper *Attribution Modeling Increases Efficiency of Bidding in Display Advertising* (Diemert et al., 2017), using Criteo's public dataset of 16.5 million real ad impressions.

## Business problem

Ad platforms like Criteo bid in real-time auctions to show ads. They are paid only when a sale is **attributed** to them. Usually that means they owned the last click before the sale.

The standard bidder raises its bid right after someone clicks, because that person now looks likely to buy. But the earlier click already gives the platform a good chance of getting the credit. Bidding more at that moment mostly wastes money and shows the user repetitive ads.

**The question:** if we model how a click's credit fades over time, can we bid more efficiently?

## Key definitions

| Term | Meaning |
|---|---|
| Impression | One ad shown to one user |
| Conversion | A sale or signup after seeing ads |
| Attribution | Which ad platform gets credit, and payment, for a conversion. The industry standard is the last click within 30 days |
| CPA | Cost per acquisition: what the advertiser pays for one attributed conversion |
| Credit decay (λ) | How fast a click's chance of earning the credit fades over time |
| Last-click bidder | The standard approach: bid = value × chance of an attributed conversion |
| Attribution bidder | The paper's approach: the same bid, reduced when a recent click already holds the credit |
| Utility | Value earned from attributed conversions minus the cost of winning auctions |

## Approach

1. **Data:** Criteo Attribution Modeling for Bidding dataset, 30 days of real traffic (a 20% sample of users).
2. **Attribution model:** estimated how the chance of earning credit fades with the time since the last click.
3. **Conversion models:** predicted which impressions lead to attributed conversions, using logistic regression and LightGBM.
4. **Bidders:** compared the standard last-click bidder with the attribution bidder.
5. **Evaluation:** replayed real auctions offline and compared the value each bidder delivers at the same level of spend.

## Conclusions

**1. Bidding less right after a click works.** The attribution bidder delivered **about 14% more value** than the standard bidder when credit is shared fairly across clicks, close to the paper's 12%. It won fewer auctions, mostly the wasteful ones just after a click.

![Average bid after a click](figures/fig5_bid_vs_time_since_click.png)

*The standard bidder (LCB) doubles its bid right after a click. The attribution bidder (AB) drops to almost zero and recovers over the following day.*

**2. The result holds at every budget.** Comparing bidders at equal spend, the attribution bidder stayed ahead by **5–12%**.

![Value delivered at each level of spend](figures/ext2_efficiency_curves.png)

**3. The right bidder depends on how the advertiser credits sales.** Judged only on last-click credit, the attribution bidder loses its advantage: it was 12% behind in the paper's original comparison, and level or slightly behind at equal spend. The two goals pull in opposite directions.

**4. Credit doesn't fade the way the paper assumed.** In the public data, about 25% of conversions are still credited 30 days after the last click, instead of fading towards zero. A more flexible curve (Weibull) fits this far better. It made bids recover faster after a click, which helped last-click value slightly but did not improve overall value. **A better-fitting model is not automatically a better decision.**

![Attribution rate by time since click](figures/ext1_curves.png)

**5. A more complex model didn't help.** LightGBM predicted no better than logistic regression (ROC AUC 0.846 vs 0.848). The signal sits in a few campaign and category features that a simple model already captures.

**6. Spending everything loses value.** Value peaks at about 60% of the logged spend. Buying the cheapest-value 40% of auctions costs more than it earns.

## Limitations

- **Offline only.** Results come from replaying past auctions the platform won. A live A/B test is the only way to confirm real-world impact.
- **Anonymised data.** Features are hashed and costs are transformed, so absolute values aren't meaningful; only comparisons are.
- **Assumed value per sale.** Each campaign's average order value is used, because a sale's exact value is only known after it happens.
- **No perfectly neutral scorecard.** Every way of measuring attributed value assumes some attribution rule, so conclusions are trusted only where several measures agree.
- **Sample.** Results use 20% of users.
- **Unexplained plateau.** The cause of the 25% long-run attribution rate in the public data is not known.

## How to run

Open `notebooks/attribution_bidding.ipynb` in Google Colab and choose **Runtime → Run all**. The notebook downloads the dataset (about 623 MB) to Google Drive. To run locally instead:

```bash
pip install -r requirements.txt
jupyter notebook notebooks/attribution_bidding.ipynb
```

Results from the full run are saved in `results/` and charts in `figures/`.

## Credits

- Paper: E. Diemert, J. Meynet, P. Galland, D. Lefortier. *Attribution Modeling Increases Efficiency of Bidding in Display Advertising.* AdKDD 2017. [arXiv:1707.06409](https://arxiv.org/abs/1707.06409)
- Data: [Criteo Attribution Modeling for Bidding dataset](https://huggingface.co/datasets/criteo/criteo-attribution-dataset), licensed CC BY-NC-SA 4.0 (non-commercial use only).
