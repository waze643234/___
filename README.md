import taxes_database
base_salary1 = 41200
rate1 = 1
accrued_salary1 = base_salary1 * rate1

base_salary2 = 10600
rate2 = 0.35
accrued_salary2 = base_salary2 * rate2

base_salary3 = 255000
rate3 = 1.0
accrued_salary3 = base_salary3 * rate3


print(f"Нараховано з/п (Працівний 1): {round(accrued_salary1)} грн")
print(f"Нараховано з/п (Працівний 2): {round(accrued_salary2)} грн")
print(f"Нараховано з/п (Працівний 3): {round(accrued_salary3)} грн")

personal_income_tax_amount1 = accrued_salary1 * 0.18 #personal_income_tax_rate
personal_income_tax_amount2 = accrued_salary2 * 0.18 #personal_income_tax_rate 
personal_income_tax_amount3 = accrued_salary3 * 0.18 #personal_income_tax_rate 

print(f"Сума ПДФО (Працівний 1): {round(personal_income_tax_amount1)} грн")
print(f"Сума ПДФО (Працівний 2): {round(personal_income_tax_amount2)} грн")
print(f"Сума ПДФО (Працівний 3): {round(personal_income_tax_amount3)} грн")

military_tax_amount1 = accrued_salary1 * 0.015 #military_tax_rate
military_tax_amount2 = accrued_salary2 * 0.015 #military_tax_rate
military_tax_amount3 = accrued_salary3 * 0.015 #military_tax_rate



print(f"Сума ВЗ (Працівний 1): {round(military_tax_amount1)} грн")
print(f"Сума ВЗ (Працівний 2): {round(military_tax_amount2)} грн")
print(f"Сума ВЗ (Працівний 3): {round(military_tax_amount3)} грн")

single_contribution_amount1 = accrued_salary1 * 0.22 #single_contribution_rate
single_contribution_amount2 = accrued_salary2 * 0.22 #single_contribution_rate
single_contribution_amount3 = accrued_salary3 * 0.22 #single_contribution_rate

print(f"Сума ЄСВ (Працівний 1): {round(single_contribution_amount1)} грн")
print(f"Сума ЄСВ (Працівний 2): {round(single_contribution_amount2)} грн")
print(f"Сума ЄСВ (Працівний 3): {round(single_contribution_amount3)} грн")


net_salary1 = accrued_salary1 - (personal_income_tax_amount1 + military_tax_amount1)
net_salary2 = accrued_salary2 - (personal_income_tax_amount2 + military_tax_amount2)
net_salary3 = accrued_salary3 - (personal_income_tax_amount3 + military_tax_amount3)

print(f"Зарплату до виплати (Працівний 1): {round(net_salary1)} грн")
print(f"Зарплату до виплати (Працівний 2): {round(net_salary2)} грн")
print(f"Зарплату до виплати (Працівний 3): {round(net_salary3)} грн")

employee_cost1 = accrued_salary1 + single_contribution_amount1
employee_cost2 = accrued_salary2 + single_contribution_amount2
employee_cost3 = accrued_salary3 + single_contribution_amount3

print(f"Загальні витрати підприємства на оплату праці цього працівника (Працівний 1): {round(employee_cost1)} грн")
print(f"Загальні витрати підприємства на оплату праці цього працівника (Працівний 2): {round(employee_cost1)} грн")
print(f"Загальні витрати підприємства на оплату праці цього працівника (Працівний 3): {round(employee_cost1)} грн")
