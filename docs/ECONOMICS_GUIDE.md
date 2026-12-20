# How Viet Bake Shop Simulator works: every economic idea and mechanic

Every number below comes from the game's code (`src/engine/`, `src/data/config.ts`). For each system the guide gives three things:

- **What you see:** what the player does or sees on screen.
- **How it works:** what the simulation actually calculates.
- **The idea:** the economic or business concept it models.

---

## 1. A day in the bakery

Each in-game day runs in four phases:

1. **Morning.** Buy ingredients at the Market, bake trays in the Kitchen, set prices and the menu, hire staff, and answer any event card.
2. **Service.** The shop opens at 7 am and runs 12 in-game hours (720 minutes). Customers walk in, queue, order and pay. You make orders by hand at the counter, or your staff do.
3. **Closing.** Decide what happens to leftovers: keep them, sell them as day-old tomorrow, donate them, or bin them.
4. **Report.** Stars, money, what went wrong, and a forecast for tomorrow. Overnight the economy moves, rivals react, regulars come or drift away, and bills are paid.

A year is 12 months of 30 days. Day 1 falls in month 12, so the first Tết (Lunar New Year) arrives on day 24.

---

## 2. Customers and demand

### Willingness to pay

- **What you see:** customers buy, or walk away saying "Đắt quá…" ("too expensive").
- **How it works:**
  - Every customer who walks in gets a private **willingness to pay (WTP)** for each item: the most they would pay today. They buy if the price is at or below it.
  - WTP starts from the item's reference price and is multiplied by:
    - the customer's group (students have 0.78× the income, for example);
    - the neighbourhood's income level;
    - real spending power: incomes divided by prices, both drifting with the economy;
    - the quality of that item (0.8× at quality 0, up to 1.2× at quality 100);
    - your reputation (0.9× to 1.12×);
    - festivals: Tết lifts it for heritage customers, and mooncakes at Mid-Autumn;
    - the glass display case (+8% for pastries);
    - eco-minded shoppers, who pay more if your eco score is high;
    - being a loyal regular (+8%).
  - The random part of each customer's budget is drawn from a **lognormal distribution**, a bell curve on a log scale with a long right tail. That is a standard way to model incomes and budgets.
- **The idea:** a demand curve is just everyone's willingness to pay lined up from highest to lowest. Raise the price and you lose the customers whose WTP sat between the old price and the new one. The formal version is Q(p) = N · (1 − F(p)): the number of buyers is the number of shoppers times the share whose WTP is above the price.

### Price elasticity: habits versus treats

- **What you see:** raising the price of iced coffee loses few customers; raising the price of cake loses many.
- **How it works:**
  - Each item has an elasticity value.
  - The spread of customers' WTP is divided by √elasticity × the group's price sensitivity × the economy's price sensitivity.
  - **Habit goods** (cà phê sữa đá) get a "habit factor" of up to +45%. Most buyers' WTP sits well above the price, so a small rise loses few of them.
  - **Treats** (cake) have WTPs bunched close to the price, so a small rise pushes many of them under it.
- **The idea:** elasticity ε = %ΔQuantity ÷ %ΔPrice.
  - If |ε| < 1 (inelastic), raising the price raises revenue.
  - If |ε| > 1 (elastic), raising the price lowers revenue.
  - The **Lerner rule**, (p − MC)/p = −1/ε, says a seller should put the biggest markups on the least elastic items. The game computes the point elasticity at your current price (`elasticityAt`) for the Analytics charts.

### Customer groups and neighbourhoods

- **What you see:** six neighbourhoods (Saigon Street, Little Saigon Plaza, University Hill, Downtown Offices, Riverside Promenade, Lotus Grove Mall), each with its own crowd.
- **How it works:**
  - Customers belong to **segments**: students, office workers, Vietnamese families, tourists, budget shoppers, premium shoppers, event crowds and others.
  - Each segment has its own income, price sensitivity, favourite items, loyalty, patience, time of day, eco-mindedness, heritage and how many items it buys.
  - Each neighbourhood has its own mix of segments, rent, foot traffic, income level, weekday pattern and seasonal pattern.
  - The mix shifts during the game:
    - Tết and Mid-Autumn bring 1.5× more heritage customers.
    - Weekends and festivals double the event crowd.
    - Hot season brings 1.3× more tourists.
    - In a recession, budget shoppers rise 1.4× and premium shoppers fall to 0.6×.
  - Each of a group's top three favourite items on your menu draws 12% more of that group.
- **The idea:** **market segmentation.** Different groups want different things at different prices. Choosing a location is choosing your customers, which is a trade-off between rent and traffic (an opportunity cost).

### How many people walk in

- **How it works:** walk-ins per day start at 24, plus 6 for each level you have reached. That number is multiplied by:
  - the neighbourhood's traffic, weekday and season;
  - the weather (sunny 1.1×, cloudy 1×, hot 0.95×, rainy 0.75×);
  - consumer confidence (0.7× when the economy is gloomy, up to 1.3× when it is euphoric);
  - festivals and events (street festival, going viral, road works);
  - how well your menu covers what people love;
  - your reputation (0.72× to 1.28×);
  - **momentum:** if you served most of the last three days' customers, more come (up to +12%); if many left unserved, fewer come;
  - renovations (+3% to +15%), the coffee corner, the loft, a website, some decorations;
  - marketing campaigns, which add people on top.
- **The idea:** **demand shifts.** Weather, holidays and the economy move the whole demand curve, not just your place on it.

### Consumer surplus

- **What you see:** hearts above customers show how good a deal they felt they got.
- **How it works:** for every served customer the game adds up WTP minus price and reports the day's total.
- **The idea:** **consumer surplus** is the area under the demand curve and above the price. Lowering a price gives existing buyers more surplus and brings in new ones. Raising it moves surplus to the seller but loses some buyers entirely, and that loss is a **deadweight loss** nobody gets.

### The demand meter and price guesses

- **What you see:** a meter on each price ("great", "good", "meh", "bad"). When you change a price you are asked to guess what will happen.
- **How it works:**
  - The meter tests your price against a fixed panel of simulated shoppers from today's mix and shows the share who would accept it.
  - When you change a price, the game records units sold and the purchase rate before the change. A day later it compares them with the result and tells you if your guess was right (+10 XP if it was).
  - Separately, the report shows "out of every 100 shoppers, X bought it before and Y today".
- **The idea:** **testing a hypothesis with data**, and the difference between predicting and observing.

---

## 3. Pricing tools

- **Daily special.** From day 3, one menu item sells at 1.5× its price, and customers accept it because it is the special. It shows how a **promotion or framing** changes what people will pay.
- **Combo deal.** Cà phê sữa đá plus bánh mì at 15% off together; 35% of people buying one add the other. This is **bundling**, a form of **price discrimination**: the coffee lover and the sandwich lover value the two parts differently, and one bundle price collects some surplus from both.
- **Drink sizes.**
  - Small (0.85× the price), medium (1×) and large (1.25×). About 20% choose small, 55% medium and 25% large.
  - All sizes use the same ingredients, so sizes change revenue only.
  - The idea is **anchoring and the decoy effect**: the large makes the medium feel sensible. The game's own notes say the research on this is mixed and the effect is small.
- **Last call.** From 5 pm, pastries can sell at 40% off so fewer go to waste. This is **marginal pricing**: a tray already baked has no further cost, so any price above what you would get for it tomorrow beats binning it.
- **Day-old.** Pastries kept overnight sell the next morning at 30% off. This is **perishability**: goods lose value over time.
- **Price limits.** Prices move in $0.25 steps, between 0.4× and 2.5× the item's reference price.

---

## 4. Making things: capacity, quality and leftovers

### Ovens and hands

- **What you see:** "Ovens can bake X trays. Your team can prepare Y trays. So each morning you get the smaller of the two."
- **How it works:**
  - The **oven** limits trays. The starting oven holds 4; a deck oven adds 6; a rack oven adds 10 and needs a kitchen renovation first.
  - **Labour** limits trays too. You prepare 4 a morning. A baker adds 2, plus 0.6 per skill level. A stand mixer makes bakers 30% more productive.
- **The idea:** **capacity constraints**, and the "binding constraint" in production. More ovens are useless without hands, and more hands are useless without ovens.

### Diminishing returns

- **How it works:** in one kitchen, the k-th worker works at 1 − 0.15 × (k − 1) of full output, never below 40%. The second baker gives 85%, the third 70%. A kitchen renovation halves the crowding.
- **The idea:** the **law of diminishing marginal returns**. With fixed capital (one kitchen), each extra worker adds less than the one before. The production function is concave.

### Opportunity cost and product mix

- **What you see:** four oven slots; flan or bánh bò?
- **How it works:** each tray you bake is a tray of something else you didn't bake. Analytics shows profit per product and per tray.
- **The idea:**
  - **Opportunity cost:** the value of the best alternative you gave up.
  - **Product mix:** the best seller is not always the most profitable item. When ovens or hands are scarce, favour what earns most per tray.

### Quality

- **What you see:** the oven mini-game, where you take the tray out in the golden zone. Order grades at the counter. Ingredient quality varies by supplier.
- **How it works:**
  - The quality of a baked item is 50% how well you baked it, 40% ingredient quality, plus 6 points, plus bonuses (capped between 5 and 100).
  - Bonuses come from **recipe mastery** (bronze, silver and gold medals at 40, 120 and 300 sold), a pastry chef (+8) and some Dream team members.
  - Quality raises WTP (up to 1.2×), customers' satisfaction and therefore your **reputation**.
- **The idea:** **hidden quality and reputation**. Customers can't taste before buying (information asymmetry), so they rely on reputation. Reputation updates slowly, like a moving average of satisfaction. Switch to cheap ingredients and the damage shows up days later. Quality pays because the game is repeated: today's cut corner is tomorrow's lost regular.

### Leftovers and the newsvendor problem

- **What you see:** at closing, choose for each leftover: keep it, donate it, or bin it.
- **How it works:**
  - Kept pastries sell as day-old.
  - Cakes and flan need a working fridge to keep.
  - Donated food helps the community score.
  - Binned food is a cost on the books ("Unsold & donated food") and hurts the eco score.
- **The idea:** the **newsvendor problem**, how much to stock when demand is uncertain. The best amount Q* satisfies F(Q*) = (p − c)/(p − s), where p is the price, c is the cost and s is what a leftover is worth. High margins and cheap leftovers justify baking more; perishable, costly goods justify baking less.

### Storage and spoilage

- **How it works:**
  - Dry goods (flour, sugar, coffee) go on a 260-unit shelf.
  - Fresh goods (eggs, milk, meat, herbs) go in a 40-unit fridge; a refrigerator or walk-in cooler adds more.
  - Fresh ingredients slowly go off. If the fridge is over-full they spoil three times as fast.
- **The idea:** **inventory and holding costs.** Stock is cash turned into goods that can lose value. Buying more is only cheaper if you use it in time.

---

## 5. The supply side: ingredients and suppliers

### Market prices

- **How it works:**
  - Each ingredient's price follows a **random walk that pulls back toward normal** (mean reversion), staying between 0.78× and 1.3× of its usual price. Daily noise grows with difficulty.
  - On top of that come **supply shocks**: a coffee price spike (days 6 to 9), an egg shortage (days 8 to 10, +70%), cheap fruit in a good harvest, sugar and coconut up 20% before Tết, lotus seeds up 30% at Mid-Autumn, plus event shocks such as "Flour prices are about to spike".
  - Everything is multiplied by the economy-wide price index (inflation).
- **The idea:** **supply shocks and pass-through.** A cost shock shifts the supply curve up. How much you can pass on to customers depends on how elastic their demand is. Switching recipes is substitution.

### Four suppliers

| Supplier | Price | Quality | Eco | Reliability | Delivery |
| --- | --- | --- | --- | --- | --- |
| Wet market | 0.9× | 55 | 30 | 99% | Today |
| Đà Lạt farm co-op | 1.15× | 85 | 92 | 82% (sometimes sold out) | Tomorrow |
| Saigon Fine Foods | 1.35× | 96 | 65 | 100% | Tomorrow |
| Mekong Food Distributors | 0.78× | 62 | 40 | 96% | In 2 days, minimum 5 packs |

- **The idea:** **trade-offs** between cost, quality, sustainability, reliability and **lead time**. Ordering ahead is planning under uncertainty.

### Bulk buying and loyalty

- **How it works:**
  - Buying 5, 10 or 20 packs at once gives 5%, 10% or 15% off.
  - Every 10 packs from one supplier earns a loyalty point, up to 8% off.
- **The idea:** **economies of scale.** Average cost falls as fixed costs and per-order costs spread over more units. Scale stops paying when a constraint binds: storage space, or food spoiling before you use it.

### Price locks, contracts and auto-reorder

- **How it works:**
  - A **price lock** costs $15 and freezes an ingredient's price for 7 days.
  - A **supply contract** fixes a price and quantity for weeks.
  - **Auto-reorder** buys automatically when stock falls below a level.
- **The idea:**
  - A price lock is **hedging**: pay a small certain cost to avoid a large uncertain one.
  - A contract protects you if prices rise and costs you if they fall or you need less, which is **risk transfer**.
  - Auto-reorder is a **reorder point** in inventory management.

### Forecasts

- **How it works:** a seven-day forecast blends the model's expected demand with recent history, adjusted for weekday, known weather and festivals. Its error band widens with difficulty. A paid forecast can be bought, and the team's baking plan uses the forecast to suggest trays.
- **The idea:** **forecasting** uses past demand, not just past sales: a sold-out item hides how many people wanted it. Forecasts are ranges, not promises.

---

## 6. The counter

- **What you see:** customers queue with orders. You tap an order and build it step by step: bread, pâté, pickles, herbs, chili for a bánh mì; coffee, condensed milk, ice for cà phê sữa đá.
- **How it works:**
  - Each order gets a score: **accuracy 45%, speed 35%, quality 20%**, turned into 1 to 5 stars (90, 75, 60 and 40 points are the cut-offs).
  - **Tips** follow the grade: up to 15% of the bill for a great order, capped at $1.50, plus a little more from regulars.
  - Customers have **patience**. It is shorter on hot days unless you have a ceiling fan, longer with an awning or a cooler, and longer in your first three weeks. If they wait too long they leave, and you lose the sale and some goodwill.
  - **Special requests** ("no chili", "extra herbs") pay a bigger tip if you get them right.
  - **The Food Critic** grades harder than anyone; a great or bad visit moves your reputation.
  - **Big orders** (from level 2) buy several items with a generous tip.
  - When something has sold out, 55% of customers pick a substitute instead of leaving.
- **The idea:** **service quality as a product**, and **queueing**: customers' time has a cost, and slow service loses sales.

---

## 7. Staff and the labour market

### Roles and wages

- **Roles:**
  - Part-time helper ($9/hour, serves anything, slower)
  - Cashier ($16, pastries)
  - Barista ($17, drinks)
  - Sandwich maker ($17, bánh mì)
  - Baker ($18, extra trays)
  - Pastry chef ($25, better quality)
  - Delivery rider ($16, needs a bike)
  - Manager ($27, keeps the team happy, can run a shop)
  - Marketer ($22, makes campaigns work harder)
- **How it works:**
  - The **going wage** for a role equals its base wage × the economy's wage index × skill (0.85× to 1.1×).
  - When unemployment is below 4%, wages are 8% higher; above 7%, they are 7% lower.
  - Every shift is 8 hours, plus 10% payroll overhead. Hiring costs a $150 fee.
- **The idea:** a **labour market**. When workers are scarce (low unemployment), wages rise.

### Applicants

- **How it works:** a new pool arrives every Monday. The number of applicants is 2 + unemployment × 40, so high unemployment means more people looking for work. Skill levels are random and lean low.
- **The idea:** the **supply of labour** moves with the economy.

### Morale and quitting

- **How it works:**
  - Each worker's morale drifts toward a target of 60 + 120 × (their wage ÷ the going wage − 1). Paying 10% over the going rate raises the target by 12 points.
  - A manager adds 10. A bakery in money trouble takes away 20. Overwork (more than 85% busy) wears morale down.
  - Below 25 morale, a worker has a 10% chance each day of quitting.
- **The idea:** **efficiency wages**. Paying a little above market keeps people, and replacing them costs a hiring fee and training time.

### Training

- **How it works:** training costs $220 and takes 3 days, then makes a worker faster and better for as long as they stay.
- **The idea:** **human capital**. Skills are an investment, just like an oven.

### Who does what

- **How it works:** you can assign staff to the jobs they do relatively best. The Staff tab also shows each applicant's estimated daily cost against what they would add ("about 5 more happy customers a day").
- **The idea:**
  - Assigning by relative skill is **comparative advantage**: put each person where their opportunity cost is lowest, even if one person is better at everything.
  - Weighing cost against what a hire adds is **marginal analysis**: hire while the next person adds more than they cost.

### Team days

- **How it works:** "Let the team run today" plays the day instantly. Bà (or a manager) covers the counter at a fixed, middling quality, and nobody tips her.
- **The idea:** **delegation** trades quality for your time, and a **baking plan** tells the team what to bake.

---

## 8. Rival bakeries

### How shoppers choose

- **How it works:** when a customer wants an item that rivals also sell, they pick a bakery using a **logit choice model**. Each bakery gets a score from:
  - price (on a log scale, weighted most heavily);
  - quality;
  - reputation;
  - marketing;
  - a "home advantage" for the shop they walked into;
  - a loyalty bonus for regulars.

  Your chance is e^(your score) ÷ the sum of e^(each bakery's score). The report shows how many shoppers went to rivals.
- **The idea:** **competition and differentiation.** With identical goods, price wars push price down to cost (**Bertrand competition**). Differences in quality, reputation and loyalty let a shop charge more (**Hotelling's model**). The logit model is the standard way economists model choices between products.

### Five rival strategies

Every week rivals near you may react to your prices:

- **Discounter:** undercuts you by 4% when you are cheaper.
- **Matcher:** copies your price.
- **Premium:** invests $1,500 in better ingredients when your quality beats theirs.
- **Copycat:** starts selling your best-seller just below your price.
- **Chain:** keeps raising its marketing.

There is also a "Price war!" event. The idea is **strategic interaction**, a small taste of game theory: your best price depends on what rivals do, and theirs on you.

### Rivals open and close

- **How it works:**
  - Monthly, each rival earns or loses money from its share of the street's traffic minus its rent.
  - Rivals raise prices with inflation.
  - A rival that falls below −$4,000 **closes**, and its customers look for a new favourite.
  - If your operating margin stays above 20% and you hold over half the street's shoppers, a **new bakery may open** nearby: a discounter or copycat priced just under you on your best-seller ("Your profits attracted competition").
- **The idea:** **market entry and exit.** High profits attract new firms, and losses drive firms out. Over time this pushes profits toward normal, which is the long-run **equilibrium** of a competitive market.

---

## 9. Regulars, reputation and marketing

### Loyal customers and churn

- **How it works:**
  - Happy customers can become **regulars**. Each day about 22% of your regulars come back.
  - Regulars pay 8% more, choose you over rivals more often, and ignore rivals' sales.
  - About 1.4% of regulars drift away every day, roughly one in seventy. More leave when yesterday's customers were unhappy.
  - A neighbourhood can only support about four days' worth of its foot traffic as regulars.
- **The idea:** **customer loyalty and churn**, and **customer lifetime value**. Keeping a customer is cheaper than winning a new one, but every customer base slowly leaks.

### Named regulars

- **How it works:** characters such as the Office Worker, the Coffee Fan and Grandma Next Door have favourite items and habits. Serving them well earns hearts, and enough hearts earn bronze, silver and gold badges, which make them visit more.
- **The idea:** **relationship marketing**.

### Community

- **How it works:** a community score rises with donations, good service and community events. A high score unlocks **community bonds**: cheap loans from neighbours at 4%, up to $120 per community point.
- **The idea:** **social capital**. Goodwill has real economic value.

### Marketing campaigns

- **How it works:** flyers, social media, community events, influencers, loyalty cards and partnerships. Each has a reach and conversion rate that depend on the neighbourhood (students respond to social media; families to community events). The game tracks what each campaign cost and what it brought in.
- **The idea:**
  - **Customer acquisition cost (CAC)** = marketing spend ÷ new customers.
  - **Return on marketing** = (extra profit from new customers − campaign cost) ÷ campaign cost.
  - An ad is worth it only if each customer brings in more than they cost to win.

---

## 10. The economy (macroeconomics)

### Four regimes

The economy is always in one of four states:

| Regime | Inflation | Interest | Unemployment | Confidence | Growth |
| --- | --- | --- | --- | --- | --- |
| Steady | 3% | 4.5% | 4.5% | 60 | 2% |
| Boom | 4% | 5.5% | 3.5% | 76 | 6% |
| Recession | 1.5% | 2.5% | 8.5% | 34 | −6% |
| High inflation | 9% | 8% | 5% | 44 | −1% |

- **How it works:**
  - Each month the regime may switch, following a **Markov chain**: the chance of moving from one state to another depends only on the current state. Regimes are "sticky", and bad ones are likelier on harder difficulties.
  - Each month the indicators move 30% of the way toward the new regime's targets, plus some noise.
  - Each day:
    - prices rise by inflation ÷ 360;
    - wages rise with inflation, plus extra when unemployment is low;
    - incomes rise with inflation plus growth.
- **Effects on the bakery:**
  - **Confidence** sets foot traffic (0.7× to 1.3×).
  - **Real spending power** (incomes ÷ prices) sets WTP.
  - **Recessions** make shoppers 20% more price-sensitive, and high inflation 10% more; booms make them 8% less.
  - **Interest rates** set loan rates.
  - **Unemployment** sets wages and the number of applicants.
  - Ingredient prices, wages and rent all follow inflation.
- **The idea:** **the business cycle.** Inflation, interest rates, jobs and confidence move together. A business has to adapt to an economy it cannot control. Keeping menu prices in step with inflation protects your **real** margin.

---

## 11. The books: accounting

### Double-entry bookkeeping

- **How it works:** every dollar the game moves is recorded with its reason, so three statements always add up:
  - **Income statement:** sales (plus tips and other revenue), minus cost of goods sold (ingredients and packaging), equals **gross profit**. Minus operating costs (wages, rent, utilities, maintenance, marketing, waste, spoilage, depreciation, one-off costs) equals **operating profit**. Minus interest, plus prize money, equals **net profit**.
  - **Balance sheet:** assets (cash, the safety fund, inventory, equipment at book value, deposits, prepaid rent) equal liabilities (loans, the credit line, bonds, accrued interest) plus owner's equity. A test checks that this always balances.
  - **Cash flow statement:** cash from operations, from investing (buying equipment) and from financing (loans, investors).
- **There are two views:**
  - "Casual" shows sales, ingredients, running costs, one-off costs, prize money and what the bakery made.
  - "Business" shows the full statements.
- **The idea:** **financial accounting.** Owner's equity = assets − debts = money put in + profits kept.

### Fixed, variable and sunk costs

- **Fixed costs** (rent of $80 a day on Saigon Street, wages, utilities of $12 plus $0.80 per tray, maintenance) arrive every day whether you sell anything or not.
- **Variable costs** (ingredients, packaging) grow with every item sold.
- **Sunk costs** are money already spent that no decision can recover, like the steamer you bought. They should not change what you do next.
- **The idea:** average cost = fixed cost ÷ quantity + average variable cost. That is why busy days have fatter margins.

### Depreciation and capital spending

- **How it works:**
  - Equipment is **capital expenditure**: cash leaves today, but the cost is spread over its life (5 years for equipment, 10 for buildings, 3 for decor) as **depreciation**, about cost ÷ (years × 360) per day.
  - Selling equipment returns 60% of its book value. The gain or loss is booked.
- **The idea:** an oven isn't a cost of today; it's an **asset** that earns for years.

### Cash is not profit

- **How it works:** rent is paid a month ahead (**prepaid**), stock is bought before it is sold, and loan payments include principal, which is not an expense. The report and Finances page show both "what the bakery made" and "change in cash".
- **The idea:** **accrual accounting versus cash flow.** A profitable business can still run out of cash.

### Break-even

- **How it works:** the Finances page shows fixed costs per day, average price, cost per item and contribution per item (price minus cost per item). Break-even = fixed costs ÷ contribution per item. A "what if" panel changes prices, wages, rent and ingredient costs to see how break-even moves.
- **The idea:** **break-even analysis** and **contribution margin**.

### Ratios

Margins, return on assets and equity, revenue per employee, debt to equity and others, shown with plain-English tips (for example "$60k+ a year per person"). The idea is **financial ratio analysis**.

---

## 12. Money decisions: finance

### Safety fund

- **How it works:** move cash into a rainy-day fund, or set a savings rate so a share of each profitable day goes in automatically. Some events, such as a broken fridge, can be paid from it.
- **The idea:** an **emergency fund** turns a crisis into an inconvenience.

### Loans

- **How it works:**
  - The rate = the economy's interest rate + a spread for your **credit risk** (2.5% low, 4.5% medium, 8% high) + a difficulty spread.
  - Credit risk is scored from:
    - your track record (under 14 days is riskier);
    - recent profit;
    - debt to equity (above 1.5 is risky);
    - negative equity;
    - missed payments.
  - How much the bank will lend depends on monthly sales: 4× if low risk, 2.5× if medium, 1× if high.
  - Terms are 6, 12, 24 or 36 months. Payments are **amortised**, a fixed payment from the standard PMT formula, so each payment is part interest and part principal. The quote shows total interest before you sign.
  - A missed payment costs $75. Three misses and the loan is called in.
- **The idea:**
  - Interest is the **time value of money**.
  - **Credit risk** is priced into the rate.
  - **Net present value:** borrow for an oven only if the discounted extra profit it brings beats the price.

### Credit line

- **How it works:** a flexible overdraft of $500 plus 12% of your recent monthly sales, at the interest rate + 16%.
- **The idea:** short-term **working capital** finance is expensive.

### Investors

- **How it works:** from day 30 you can sell a stake. The stake = amount ÷ (pre-money value + amount), using the bakery's current valuation (at least $15,000). Investors may never own more than 49%.
- **The idea:** **equity financing and dilution.** There are no repayments, but you own a smaller slice of every future profit.

### Community bonds

- **How it works:** borrow from neighbours at 4% for 12 months. You need a community score of at least 50.
- **The idea:** **community finance**, and how reputation lowers the cost of capital.

### Co-op shares and dividends

- **How it works:**
  - You can buy shares in three co-ops: Highland Coffee, Mekong Dairy & Eggs, and Southern Fruit Growers.
  - Their share prices follow a random walk, plus a link to the prices of their ingredients. The dairy co-op does well when eggs and milk are scarce.
  - Each week they pay dividends of 1.5% of your holding's value.
- **The idea:**
  - **Dividends** and **investing**.
  - **Diversification:** a dairy share rises exactly when expensive eggs hurt your bakery, so owning it smooths your total income. It is a natural **hedge**.

### Valuation, buyout and retiring

- **How it works:**
  - The bakery's value is annual **EBITDA** (operating profit plus depreciation, over the last 90 days, scaled to a year) × a **multiple**.
  - The multiple starts at 2.5× and rises with sales growth, reputation, a boom and extra shops. It falls in a recession. It is kept between 1× and 8×.
  - Value is never below the assets' resale value (equipment at 60%, inventory at 50%, plus deposits). Add cash, subtract debt, and that is the owners' **equity value**.
  - Once the business is worth more than $60,000, buyers may make offers. From day 60 you can sell and retire.
- **The idea:** **business valuation using earnings multiples**: small owner-run shops sell for about 2 to 3 times earnings, because the profit includes the owner's own unpaid work.

### Bankruptcy

- **How it works:** if cash and credit run out, you have three days to recover. On some difficulty levels Bà can rescue you once.
- **The idea:** **insolvency**: running out of cash, not just making losses, ends a business.

---

## 13. Growing the bakery

- **Equipment:** refrigerator, ceiling fan, glass display case, ovens, stand mixer, steamer (unlocks bánh bao), coffee station, POS system, delivery bike, walk-in cooler, compost, solar, website and others. Each has a cost, a life, upkeep and sometimes a power bill, and must earn more than it costs. This is **investment** and **capital budgeting**.
- **Renovations:** five bakery levels, from $900 to $15,000, each bringing more walk-ins and reputation. **Rooms** (coffee corner, loft, kitchen renovation) add rent but raise capacity or traffic.
- **More shops:** open in another neighbourhood. You pay a fit-out and a deposit, and each shop has its own rent and staff. Branches run on the same demand equations, and a manager can run one. This is **expansion**: each location must earn its own fixed costs.

---

## 14. Sustainability

- **Eco score:** built from where you buy (supplier eco ratings), packaging, waste and green upgrades.
- **Packaging:** plastic ($0.06, eco 10), paper ($0.15, eco 55) or reusable cups and tins ($0.26, eco 95).
- **Eco-minded customers:** about 18% of customers (45% during Green Week) pay more when your eco score is high and less when it is low.
- **The idea:** an **externality** is a cost someone else pays. Plastic is cheapest for you, but the street and the canal pay for it later. The game shows a market partly pricing that in, through customers who care.
- **Food waste and donations:** binned food is money spent for nothing. Donating helps the neighbourhood and your community score.

---

## 15. Events and risk

On roughly one day in six (more on harder settings) an event card asks for a decision. Events include:

- coffee rumours, the rainy season, an egg shortage, a catering order, Green Week, a heatwave;
- a new bánh mì stand across the street, a broken fridge, a fruit festival, a street festival;
- a café wanting your pastries wholesale, a food vlogger, a supplier sale, a food critic, a flour price spike;
- supply-chain trouble, a lease renewal, a health inspection, going viral, road works, equipment breaking;
- a staff raise request, a price war, the economy changing, running out of money, and a buyout offer.

Each choice has a different cost and payoff, and some are a gamble. For example, the vlogger's video costs $300 and brings anywhere from 0 to 60 extra customers.

- **The idea:** **risk, expected value and diversification.**
  - Expected value = Σ probability × payoff.
  - A mixed menu smooths good and bad days, because items sell well in different weather.
  - Wholesale orders sell more at a thinner **margin**, and can crowd out regular customers when the oven is full (**capacity**).

---

## 16. Analytics: learning from your own numbers

- **"Why did this happen?"** compares this week with last week, or this month with last month. It splits the change in sales into:
  - **foot traffic**, naming the causes that point the same way: weather, the economy, reputation;
  - **volume versus price effects** for each product;
  - shoppers lost to rivals, and queues.

  It also explains the change in profit, line by line.
- **Test Kitchen:** replays yesterday with one change, such as a different price, using the same simulation, and shows what would have happened. This is a **counterfactual**, the idea behind **controlled experiments**: change one thing at a time.
- **Decisions are checked a week later:** each price or hiring decision is compared with the number it was meant to move.
- **Charts:** your own demand curve, revenue and profit by price, consumer surplus, waste and capacity.

---

## 17. Scenarios and goals

| Scenario | Start | Goal |
| --- | --- | --- |
| Family Business | $2,500, Bà's shop | Reach level 5 with community 75 |
| Startup | $10,000, empty shop, pick a neighbourhood | Build a business worth $1,000,000 |
| Survive the Recession | $1,200, owe $3,000 | Stay open two full years |
| Rapid Expansion | $15,000 | Run three shops within two years |
| Community Bakery | $2,500 | Community 90, eco 80, 10,000 customers served |
| Competitive Market | $12,000, three rivals | Hold 40% of the neighbourhood's shoppers for a month |

Two further goals exist: debt-free and steady (three profitable years with no debt), and twenty years open.

Difficulty changes the economy itself, not just prices: price volatility, how often events happen, how sticky bad regimes are, rival aggression, forecast error, loan spreads, customer patience, costs and churn.

**Guided mode** introduces about 30 systems one at a time over the first month, each with a short lesson. **Experienced mode** unlocks everything on day 1.

---

## 18. The Concepts notebook: every term in the game

The player collects these as they run into each idea. The longer entries also have a formal "professor" note and a real-world example.

| Concept | Where it shows up |
| --- | --- |
| Revenue | Today's sales |
| Profit | Report, Finances |
| Variable cost | Ingredients and packaging |
| Fixed, variable and sunk costs | Rent, wages, utilities; the steamer |
| Inventory and perishability (newsvendor problem) | Pantry, leftovers, day-old |
| Demand and price (willingness to pay) | Every customer's buy-or-leave choice |
| Price elasticity (Lerner rule) | Coffee versus cake |
| Supply shocks and pass-through | Egg shortage, coffee spike |
| Hedging | Price locks |
| Opportunity cost | Oven slots, neighbourhood choice |
| Capacity | Ovens and hands; big orders |
| Externality | Packaging |
| Competition and differentiation (Bertrand, Hotelling) | Rival bakeries |
| Emergency fund | Safety fund |
| Demand shift | Weather, festivals, holidays |
| Risk, expected value and diversification | Events, menu mix, weather forecast |
| Profit margin | Wholesale orders |
| Hidden quality and reputation | Suppliers, baking, reviews |
| Dividends | Co-op shares |
| Diversification | Co-op shares hedging ingredient prices |
| Interest, loans and investment (net present value) | Loans |
| Debt | Loans, bonds, credit line |
| Investment | Equipment |
| Customer loyalty and churn | Regulars |
| Customer acquisition cost | Marketing |
| Return on marketing | Marketing |
| Owner's equity | Balance sheet |
| Depreciation | Equipment |
| Capital expenditure | Equipment, rooms |
| Marginal thinking (MR = MC) | Hiring value, last tray, last call |
| Labour market and diminishing returns | Wages, crowding in the kitchen |
| Human capital | Training |
| The economy | Booms and recessions |
| Inflation | Rising prices, wages, rent |
| Valuation | Worth of the bakery, buyout |
| Cash flow (cash is not profit) | Finances |
| Economies of scale | Bulk discounts |
| Supply contract | Market contracts |
| Forecasting | Forecasts, price guesses |
| Leverage | Growing with borrowed money |
| Dilution | Investors |
| Product mix | Profit per tray |
| Expansion | Second shop |
| Community capital | Community score, bonds |
| Market entry (toward equilibrium) | New rivals opening |
| Food waste | Leftovers |
| Bundling and price discrimination | Combo deal |
| Comparative advantage | Assigning staff |
| Pricing psychology (anchoring) | Drink sizes |
| Consumer surplus | Hearts above customers |

---

## Simplifications the game makes

Worth knowing if you write about it:

- Customers know prices before they decide and never bargain.
- All drink sizes use the same ingredients.
- The anchoring effect is modelled as small, because the research on it is mixed.
- Rivals use simple rule-based strategies, not full game-theory optimisation.
- The economy has four regimes with fixed targets, not a full macroeconomic model.
- The valuation is a simple earnings multiple.
