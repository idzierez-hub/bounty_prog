# bounty_prog
cash_back
import csv
from decimal import Decimal, ROUND_HALF_UP
from collections import defaultdict
from datetime import datetime
from typing import Dict

def parse_decimal(s: str) -> Decimal:
    return Decimal(s.strip()) if s and s.strip() != '' else Decimal('0')

def compute_cashback_for_transaction(amount: Decimal, ttype: str, tvalue: Decimal) -> Decimal:
    """
    amount: сумма транзакции (отрицательная для расхода)
    ttype: 'percent', 'fixed', 'none'
    tvalue: процент (если percent) или фикс. сумма (если fixed)
    """
    if ttype == 'percent':
        # cashback = abs(amount) * percent / 100
        cb = (abs(amount) * tvalue / Decimal('100')).quantize(Decimal('0.01'), rounding=ROUND_HALF_UP)
        return cb
    elif ttype == 'fixed':
        # фиксированный кэшбэк за транзакцию (например, 0.5)
        return tvalue.quantize(Decimal('0.01'), rounding=ROUND_HALF_UP)
    else:
        return Decimal('0.00')

def summarize_cashback_from_csv(csv_path: str):
    monthly_totals: Dict[str, Decimal] = defaultdict(lambda: Decimal('0.00'))
    overall_total = Decimal('0.00')

    with open(csv_path, newline='', encoding='utf-8') as f:
        reader = csv.DictReader(f)
        for row in reader:
            # ожидаем поля: date, amount, cashback_type, cashback_value, card (опционально)
            date_str = row.get('date', '')
            try:
                date = datetime.fromisoformat(date_str)
            except Exception:
                # альтернативный парсер: %Y-%m-%d
                date = datetime.strptime(date_str, '%Y-%m-%d')

            amount = parse_decimal(row.get('amount', '0'))
            cb_type = (row.get('cashback_type') or 'none').strip().lower()
            cb_value = parse_decimal(row.get('cashback_value', '0'))

            cb_amount = compute_cashback_for_transaction(amount, cb_type, cb_value)

            month_key = date.strftime('%Y-%m')
            monthly_totals[month_key] += cb_amount
            overall_total += cb_amount

    # вывод
    print("Cashback by month:")
    for mo in sorted(monthly_totals.keys()):
        print(f" {mo}: {monthly_totals[mo]:.2f} USD")
    print(f"Overall cashback: {overall_total:.2f} USD")
    return monthly_totals, overall_total

if __name__ == "__main__":
    csv_file = "transactions.csv"
    summarize_cashback_from_csv(csv_file)
