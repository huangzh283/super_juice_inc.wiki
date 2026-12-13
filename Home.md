# Super Juice INC.

Super Juice INC. is a small juice-company management game that runs in the
terminal. Buy fruit, turn it into juice, set your prices, and keep customers
happy while wages and taxes eat into your margins.

This wiki is the player and contributor reference. The main repository has the
source and the latest `README.md`.

## Quick start

```sh
git clone https://github.com/huangzh283/super_juice_inc.git
cd super_juice_inc
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python terminal_prototype.py
```

The game reads `names.txt` and writes saves into `saves/`, so run it from the
project directory.

## The core loop

1. **Buy fruit** in SuperCart.
2. **Make juice** from the fruit in your inventory.
3. **Set prices** or sell stock directly from the Sell menu.
4. **Hire staff** to cook and serve automatically.
5. **Open the shop** in Settings so customers can arrive.
6. **Advance the month** when you are ready to pay wages and taxes.

Every action advances the world: staff work or rest, customers lose patience,
and new customers may arrive.

## Main menu

| Option | What it does |
| --- | --- |
| 1. Main Menu | Business snapshot: balance, stock, prices, staff, customers |
| 2. SuperCart | Buy fruit and manage the cart |
| 3. Make Juice | Turn fruit into made juice |
| 4. Sell | Sell stock directly or set retail prices |
| 5. Saves | Save or load a slot |
| 6. Staff | Hire, pay, fire, and view staff |
| 7. Customers | View waiting customers or fill an order manually |
| 8. Settings | Open/close the shop and advance the month |
| 9. Help | One-screen price, stock, cost, and wage reference |
| 10. Exit | Quit the game |

## Juice reference

Every recipe is profitable at its default price.

| Juice | Recipe | Cost | Default price | Profit |
| --- | --- | ---: | ---: | ---: |
| Apple Juice | 1 apple | $1.00 | $3.00 | $2.00 |
| Banana Juice | 2 bananas | $1.00 | $3.00 | $2.00 |
| Orange Juice | 2 oranges | $1.50 | $4.00 | $2.50 |
| Grape Juice | 3 grapes | $6.00 | $12.00 | $6.00 |
| Watermelon Juice | 2 watermelons | $6.00 | $12.00 | $6.00 |
| Fruit Punch | 1 of each fruit | $7.25 | $15.00 | $7.75 |

Fruit market prices:

| Fruit | Price each |
| --- | ---: |
| Apple | $1.00 |
| Banana | $0.50 |
| Orange | $0.75 |
| Grapes | $2.00 |
| Watermelon | $3.00 |

You can change juice prices in **Sell → Set Juice Prices**. The game warns you
if a price drops below the ingredient cost.

## Staff

| Role | Hiring fee | Monthly salary | Effect |
| --- | ---: | ---: | --- |
| Amateur Chef | $10.00 | $50.00 | Cooks orders; rests 4 turns |
| Intermediate Chef | $24.50 | $100.00 | Cooks faster; rests 1 turn |
| Expert Chef | $40.00 | $150.00 | Cooks fastest; rests 1 turn |
| Cashier | $20.75 | $60.00 | +20% sales, rests 3 turns after a sale |

- Chefs pull ingredients from inventory to fill waiting orders.
- Cashiers sell made juice to waiting customers.
- The cashier bonus stacks, up to **2x** sales.
- If a chef is missing ingredients, they create a purchase request instead of
  buying on their own. Approve or deny it in **Staff → Staff Status**.
- **Staff Status** shows an overall roster, per-employee activity, and pending
  requests.

## Customers

- Orders are 1–6 juice.
- Patience is 8–14 turns; customers leave when it runs out.
- New customers arrive every 3–7 actions while the shop is open.
- Up to 5 customers wait at once.

Keep the shop open and check **Customers** if orders are piling up. Chefs and
cashiers only work while the shop is open.

## Money, taxes, and bankruptcy

- You start with **$150.00**.
- Tax starts at **10%** and grows **10% per month**, capped at **30%**.
- **Advance Month** pays staff wages and taxes from your balance.
- If you cannot cover monthly expenses, the balance drops to zero, staff quit,
  customers leave, the shop closes, and tax resets to 10%.

## Saving

- Use **Saves** to save or load one of the available slots.
- Saves live in `saves/` and are ignored by git.
- Save format version 3; older saves still load.

## Tips

- Use **Help (9)** instead of switching tabs when you need prices or stock.
- Hire a cashier early; the 20% boost pays for itself quickly.
- Keep a mix of fruit so chefs can fill whatever customers order.
- Check **Staff Status** when production stalls — a blocked chef is usually
  waiting for approval or missing fruit.
- Raise prices gradually; very high prices still sell, but orders are per juice
  and cash flow matters.

## Repository

- Source: https://github.com/huangzh283/super_juice_inc
- Issues: https://github.com/huangzh283/super_juice_inc/issues

## License

MIT. See the repository's `LICENSE` file.