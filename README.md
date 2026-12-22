# Discount break-even calculator

[Open the calculator](https://basket-replay-lab-a71c.lemoncoke07.workers.dev/widget?src=github) · [Compare discounts and free shipping on past orders](https://basket-replay-lab-a71c.lemoncoke07.workers.dev/?src=github)

A $100 order with $60 in variable costs contributes $40. Offer 20% off and it contributes $20. You need **200 orders instead of 100** to make the same contribution.

| Discount | Contribution per order | Orders needed |
| --- | ---: | ---: |
| 0% | $40 | 100 |
| 10% | $30 | 134 |
| 20% | $20 | 200 |
| 30% | $10 | 400 |
| 40% | $0 | No break-even |

Download `index.html` and open it offline. No dependencies, login, analytics scripts or checkout required. The model holds costs and basket mix constant and rounds each discount to cents. It calculates the volume needed, not demand.

### Embed in an ecommerce guide

```html
<iframe title="Discount break-even calculator"
  src="https://basket-replay-lab-a71c.lemoncoke07.workers.dev/widget"
  width="100%" height="610" loading="lazy" style="border:0"></iframe>
```

The hosted calculator links to our free CSV tool. That separate website also offers an optional paid offline edition. This repository contains only the free calculator. You may use, copy, modify, distribute and embed the free calculator, including commercially, with this notice. Provided as is without warranty.

Run the formula tests with `node test.cjs`.
