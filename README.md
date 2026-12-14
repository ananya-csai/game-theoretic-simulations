<div align="center">

# 🎯 Game Theory of Online Ad Competition

**Five game-theoretic models of how firms fight over customers with ad budgets and ad auctions, each solved exactly, checked by simulation and compared with published theory.**

![Python](https://img.shields.io/badge/Python-3.10%2B-264653?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/dashboard-Streamlit-e76f51?style=flat-square&logo=streamlit&logoColor=white)
![Tests](https://img.shields.io/badge/tests-20%20passed-2a9d8f?style=flat-square&logo=pytest&logoColor=white)
![Course](https://img.shields.io/badge/course-Game%20Theory-457b9d?style=flat-square)
![MUJ](https://img.shields.io/badge/B.Tech%20CSE-Manipal%20University%20Jaipur-f4a261?style=flat-square)

<img src="assets/slide_title.png" width="720" alt="Title slide of the project presentation">

📄 [Report (PDF)](docs/Project_Report.pdf) · 📊 [Slides (PDF)](docs/Presentation.pdf) · 🖥️ [Dashboard](#dashboard) · ✅ [Tests](#tests)

</div>

---

## 💡 The question

> How do competing firms choose advertising budgets and bids, what outcome does this competition reach, and how do the platform's auction rules change who gains and who loses?

Every rupee a firm spends on ads is worth more or less depending on what its rivals spend and bid. That makes it a strategic problem, which is exactly what game theory is built for.

## 🧩 The five models

| # | Model | Concepts | Key result |
|:-:|---|---|---|
| 1 | **Advertising war**: 2 firms, Low or High budget | Normal-form game, dominance, Nash equilibrium, Pareto efficiency | A **Prisoner's Dilemma**: both spend High and lose **50% of joint profit** |
| 1b | **Repeated advertising war**: the same game every month | Repeated games, trigger strategies, discount factor | Low budgets survive without any agreement if **δ ≥ 0.20** |
| 2 | **Budget contest**: any budget, *n* firms | Tullock contest, best-response dynamics | Total spend = **(n−1)/n** of customer value; with 10 firms, **90%** goes to the platform |
| 3 | **Keyword auctions**: Google / Meta-style ad slots | Mechanism design: GSP, VCG, GFP | Truthful bidding is **not stable under GSP**, yet GSP in equilibrium earns **exactly the VCG revenue** |
| 4 | **Bidding dynamics**: how bids move over time | Best-response dynamics, balanced bidding | First-price bidding never settles (**saw-tooth war**); GSP converges in **20 / 20** runs |
| 5 | **Display-ad auctions**: real-time bidding | Bayesian Nash equilibrium, revenue equivalence, optimal reserve | Best bid = **(n−1)/n** of value; a reserve of **0.5** adds **+25%** revenue |

Every result matches the published theory it is tested against ([see tests](#tests)).

## 🚀 Quick start

```bash
git clone https://github.com/ananya-csai/game-theoretic-simulations.git
cd game-theoretic-simulations
pip install -r requirements.txt

python main.py            # every experiment (~5 s): prints results, saves figures and tables
python main.py --quick    # fewer simulation trials, for a fast demo
python -m pytest -v       # the 20 automated tests
streamlit run app.py      # the interactive dashboard
```

On Windows you can also double-click **`run_all.bat`** (experiments + tests) or **`run_dashboard.bat`** (dashboard). All simulations use fixed seeds, so every run reproduces the numbers in the report exactly.

## 📊 Results

### Model 1: the advertising war is a Prisoner's Dilemma

<p align="center"><img src="outputs/figures/fig01_payoff_matrix.png" width="440" alt="Payoff matrix: (Low, Low) 40,40; (Low, High) 15,45; (High, Low) 45,15; (High, High) 20,20 is the Nash equilibrium"></p>

High is better whatever the rival does (45 > 40 and 20 > 15), so both firms spend High and earn 20 each instead of 40. The wasted ₹40 lakh goes to the ad platform.

**When does it happen?** Across 5,670 versions of the game, overspending happens when ads mainly *steal* customers (growth g < 1). When ads *create* demand (g > 1), spending High is good for both.

<p align="center"><img src="outputs/figures/fig02_game_type_map.png" width="640" alt="Game-type map by High budget and market growth"></p>

<details>
<summary><b>Model 1b: repeated play keeps budgets low</b></summary>
<br/>
<p align="center"><img src="outputs/figures/fig03_repeated_tournament.png" width="620" alt="200-month round-robin tournament results"></p>

Reciprocal strategies beat "Always High" in a 200-month round-robin tournament.
</details>

<details>
<summary><b>Model 2: more competitors, more value lost to the platform</b></summary>
<br/>
<p align="center">
<img src="outputs/figures/fig04_best_response_convergence.png" width="430" alt="Best-response dynamics converge to the Nash equilibrium">
<img src="outputs/figures/fig05_rent_dissipation.png" width="430" alt="Rent dissipation as the number of firms grows">
</p>
</details>

<details>
<summary><b>Model 3: GSP in equilibrium earns exactly the VCG revenue</b></summary>
<br/>
<p align="center"><img src="outputs/figures/fig06_mechanism_revenue.png" width="700" alt="Revenue under VCG, truthful GSP and equilibrium GSP"></p>

| Mechanism (worked example, 5 bidders, 3 slots) | Price per click, slots 1–3 (₹) | Revenue per search | Stable? |
|---|---|---|---|
| VCG, truthful bids | 8.0, 7.0, 6.0 | ₹4.40 | Yes |
| GSP, truthful bids | 10.0, 8.0, 6.0 | ₹5.20 | **No**: Brand A earns more by bidding ≈ ₹8 |
| GSP, equilibrium bids (12, 8, 7, 6, 4) | 8.0, 7.0, 6.0 | ₹4.40 | Yes |
</details>

<details>
<summary><b>Model 4: first-price bidding never settles; GSP does</b></summary>
<br/>
<p align="center">
<img src="outputs/figures/fig07_gfp_sawtooth.png" width="430" alt="Saw-tooth bidding war in a first-price auction">
<img src="outputs/figures/fig08_gsp_convergence.png" width="430" alt="GSP balanced bidding converges to the equilibrium">
</p>
</details>

<details>
<summary><b>Model 5: display-ad auctions and platform design</b></summary>
<br/>
<p align="center">
<img src="outputs/figures/fig09_bid_shading.png" width="285" alt="Optimal bid shading">
<img src="outputs/figures/fig10_revenue_equivalence.png" width="285" alt="Revenue equivalence">
<img src="outputs/figures/fig11_reserve_price.png" width="285" alt="Optimal reserve price">
</p>
</details>

<a id="dashboard"></a>

## 🖥️ Interactive dashboard

`streamlit run app.py` opens one page per model, and every slider re-solves the game live.

<p align="center"><img src="assets/dashboard/advertising_war.png" width="720" alt="Advertising war page of the dashboard"></p>

<details>
<summary><b>See all dashboard pages</b></summary>
<br/>

| | |
|---|---|
| <img src="assets/dashboard/repeated_game.png" alt="Repeated game page"> | <img src="assets/dashboard/budget_contest.png" alt="Budget contest page"> |
| **Repeated game**: tournament of 7 strategies, with a mistakes slider | **Budget contest**: set firms and costs; equilibrium budgets and convergence |
| <img src="assets/dashboard/keyword_auctions.png" alt="Keyword auctions page"> | <img src="assets/dashboard/bidding_dynamics.png" alt="Bidding dynamics page"> |
| **Keyword auctions**: GSP vs VCG vs GFP, with automatic deviation checks | **Bidding dynamics**: the first-price saw-tooth and GSP convergence |
| <img src="assets/dashboard/display_auctions.png" alt="Display auctions page"> | <img src="assets/dashboard/overview.png" alt="Overview page"> |
| **Display auctions**: bid shading, reserve price, revenue equivalence | **Home page**: a short guide to each model |

</details>

<a id="tests"></a>

## ✅ Testing

Every model has at least one test comparing the program's answer with a published result. All **20 tests pass** ([log](outputs/pytest_output.txt)).

<details>
<summary><b>What the tests check</b></summary>
<br/>

| Test | Theory it checks |
|---|---|
| Ad war is a Prisoner's Dilemma with δ* = 0.20 | Standard repeated-game result |
| Mixed equilibria match `nashpy` on 3 games | Support enumeration is correct |
| Tullock NE matches the closed form; no firm gains from any other budget | Equilibrium condition |
| Truthful bidding is a NE under VCG | VCG is truthful |
| Truthful GSP fails on the textbook example (profit 1,200 vs 1,592) | Edelman, Ostrovsky & Schwarz (2007) |
| EOS bids are a NE and earn VCG revenue | Edelman et al. (2007); Varian (2007) |
| Balanced bidding converges to VCG revenue | Cary et al. (2007) |
| Best shading factor is (n−1)/n | First-price Bayesian NE |
| First- and second-price revenue equal (n−1)/(n+1) | Revenue equivalence |
| Optimal reserve is 0.5 | Myerson (1981) |

The game solvers are written from scratch; `nashpy` is used only inside the tests, to cross-check the mixed-equilibrium solver.

</details>

## 📁 Project structure

```
adgame/
  normal_form.py        two-player solver: pure & mixed NE, dominance, IESDS, Pareto check
  ad_spend_game.py      Model 1:  payoffs, game classification, critical discount factor
  repeated_game.py      Model 1b: seven strategies and the round-robin tournament
  budget_contest.py     Model 2:  closed-form Tullock equilibrium, best-response dynamics
  position_auctions.py  Model 3:  GSP, VCG, GFP, EOS equilibrium bids, deviation checker
  dynamics.py           Model 4:  GFP saw-tooth dynamics, GSP balanced bidding
  auction_design.py     Model 5:  bid shading, revenue equivalence, reserve prices
  plotting.py           all figures
main.py                 runs all experiments, writes outputs/
app.py                  Streamlit dashboard
tests/test_models.py    20 tests against theory
outputs/                figures, CSV tables, results.json, screenshots, logs
docs/                   report and presentation (PDF + Office files)
```

## ⚠️ Limitations

- Money values are illustrative, chosen to show the mechanisms, not fitted to real market data
- Players are rational and, in Models 1–4, fully informed
- Clicks depend only on slot position and a quality score
- No daily budget limits inside the auctions

## 👥 Team

Ananya Shukla · Ansh · Aryan Tyagi · Shaurya Singh · Rohit Kumar Yadav

<sub>Game Theory course project, B.Tech CSE (5th semester), Manipal University Jaipur</sub>

<details>
<summary><b>📚 References</b></summary>
<br/>

1. B. Edelman, M. Ostrovsky, M. Schwarz, "Internet advertising and the generalized second-price auction," *American Economic Review*, 97(1), 242–259, 2007.
2. H. R. Varian, "Position auctions," *International Journal of Industrial Organization*, 25(6), 1163–1178, 2007.
3. M. Cary et al., "Greedy bidding strategies for keyword auctions," *ACM Conference on Electronic Commerce*, 262–271, 2007.
4. B. Edelman, M. Ostrovsky, "Strategic bidder behavior in sponsored search auctions," *Decision Support Systems*, 43(1), 192–198, 2007.
5. G. Tullock, "Efficient rent seeking," in *Toward a Theory of the Rent-Seeking Society*, 97–112, 1980.
6. R. B. Myerson, "Optimal auction design," *Mathematics of Operations Research*, 6(1), 58–73, 1981.
7. W. Vickrey, "Counterspeculation, auctions, and competitive sealed tenders," *Journal of Finance*, 16(1), 8–37, 1961.
8. J. F. Nash, "Equilibrium points in n-person games," *PNAS*, 36(1), 48–49, 1950.
9. R. Axelrod, *The Evolution of Cooperation*, Basic Books, 1984.
10. Google, "Rolling out first price auctions to Google Ad Manager partners," Google Ad Manager blog, 2019.

</details>
