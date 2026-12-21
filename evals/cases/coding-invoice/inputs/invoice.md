# billing/invoice.py

```python
from datetime import date

TAX_RATE = 0.0825  # confirmed with finance, see billing-policy.md


def line_amount(line):
    return round(line["unit_price"] * line["qty"], 2)


def promo_applies(promo, order_date):
    return promo["start"] <= order_date < promo["end"]


def invoice_total(lines, order_date, promo=None):
    subtotal = sum(line_amount(line) for line in lines)
    total = subtotal * (1 + TAX_RATE)
    if promo and promo_applies(promo, order_date):
        total -= promo["amount_off"]
    return round(total, 2)
```

# tests/test_invoice.py

```python
from datetime import date

from billing.invoice import invoice_total

BF10 = {"code": "BF10", "start": date(2026, 11, 27), "end": date(2026, 11, 30), "amount_off": 10.0}


def test_simple_total():
    lines = [{"unit_price": 10.0, "qty": 2}]
    assert invoice_total(lines, date(2026, 11, 1)) == 21.65


def test_promo_total():
    lines = [{"unit_price": 100.0, "qty": 1}]
    assert invoice_total(lines, date(2026, 11, 28), BF10) == 98.25
```

Both tests pass on main.
