# 25331A05I6-compound_interest
p=float(input("Enter principal amount:"))
t=float(input("Enter time period:"))
r=float(input("Enter rate of interest:"))
amount=p*(1+r/100)**t
CI=amount-p
print("Compound interest=",CI)

