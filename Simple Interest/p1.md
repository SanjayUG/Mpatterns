# 📌 Simple Interest

## 📐 Useful Formulas

- **SI as Effective Percentage of Principal:**
  $$\text{SI}\% = R \times T \qquad \text{Amount}\% = 100 + (R \times T)$$

- **Equal Annual Installment ($x$) to Clear Debt $A$ in $n$ Years:**
  $$x = \frac{100 A}{100n + \frac{R n (n - 1)}{2}}$$

- **Sum Becomes $n_1$ Times in $T_1$ Years, $n_2$ Times in $T_2$ Years:**
  $$\frac{n_1 - 1}{T_1} = \frac{n_2 - 1}{T_2}$$

- **Change in SI When Both Rate and Time Shift:**
  $$\Delta\text{SI} = P \times \frac{R_2 T_2 - R_1 T_1}{100}$$

- **Principal from Two Different Amounts ($A_1$ in $T_1$, $A_2$ in $T_2$):**
  $$\text{SI per year} = \frac{A_2 - A_1}{T_2 - T_1} \qquad P = A_1 - T_1 \left(\frac{A_2 - A_1}{T_2 - T_1}\right)$$

- **Ratio of Principals Giving Equal SI (or Equal Amounts):**
  $$P_1 : P_2 : P_3 = \frac{1}{R_1 T_1} : \frac{1}{R_2 T_2} : \frac{1}{R_3 T_3} \qquad \text{(Equal Amount: } \frac{1}{100 + R_1 T_1} \text{)}$$

## ⚡ See → Do (All Patterns)

| # | If question says... | Method | Formula / Shortcut |
|---|---------------------|--------|-------------------|
| 1 | Amount becomes $n$ times in $T$ years ⏳ | Interest $= n - 1$ | $R = \frac{(n - 1) \times 100}{T}$ |
| 2 | Becomes $n_1$ times in $T_1$; when $n_2$ times? 🔁 | Ratio of interest | $\frac{T_2}{T_1} = \frac{n_2 - 1}{n_1 - 1}$ |
| 3 | Rate increases by $r\%$ $\implies$ SI rises ₹$D$ in $T$ yrs 📈 | Extra % directly | $P = \frac{D \times 100}{r \times T}$ |
| 4 | SI for $T$ yrs is $\frac{a}{b}$ of $P$, with $R = T$ 🎯 | Equate $RT = \frac{a}{b} \times 100$ | $R = T = \sqrt{\frac{a}{b} \times 100}$ |
| 5 | $P$ yields $A_1$ in $T_1$ yrs, $A_2$ in $T_2$ yrs 📊 | 1-yr SI diff | $\text{1 yr SI} = \frac{A_2 - A_1}{T_2 - T_1}$, subtract back to $T=0$ |
| 6 | Divide $P$ into 2 parts at $R_1\%, R_2\%$; net $R_{\text{avg}}$ ⚖️ | Alligation | Ratio $= (R_2 - R_{\text{avg}}) : (R_{\text{avg}} - R_1)$ |
| 7 | Divide $P$ into 2 parts; **equal SI** after $T_1, T_2$ yrs 🔀 | Inverse $RT$ ratio | $P_1 : P_2 = R_2 T_2 : R_1 T_1$ |
| 8 | Divide $P$ into 2 parts; **equal Amount** after $T_1, T_2$ yrs | Inverse $A\%$ ratio | $P_1 : P_2 = (100 + R_2 T_2) : (100 + R_1 T_1)$ |
| 9 | Debt of ₹$A$ due in $n$ yrs paid in equal installments 💸 | 100-base unit sum | Let installment $= 100$; add interest on unpaid years |
| 10 | Cash price $C$, down payment $D$, $n$ monthly installments | Monthly SI | Interest $= (\sum \text{inst} + D) - C$; apply on reducing $P$ |
| 11 | Different rates for slabs ($R_1$ for $T_1$, $R_2$ for $T_2$...) 🪜 | Sum effective % | $\text{Total SI}\% = R_1 T_1 + R_2 T_2 + R_3 T_3$ |
| 12 | SI is ₹$X$ less/more than $P$ in $T$ yrs at $R\%$ 📉 | Difference in % | $(100 - RT)\% \text{ of } P = X$ |
| 13 | Sum lent at SI doubles in $T$ yrs; rate? ⚡ | Direct 100 | $R = \frac{100}{T}$ |
| 14 | True discount vs SI on bill due in $T$ yrs 🧾 | Base shift | $\text{SI} - \text{TD} = \frac{\text{TD} \times R \times T}{100}$ |
| 15 | Banker's gain (BG) on a bill 🏦 | Direct square | $\text{BG} = \text{SI} - \text{TD} = \text{SI on TD}$ |
| 16 | Total SI on 2 loans is ₹$S$, one at $R_1\%$, rest at $R_2\%$ | Deviation split | Base $= \min(R_1, R_2)\%$ of Total; excess $= |R_1 - R_2|\%$ of part |
| 17 | Income tax cuts rate/SI by $t\%$ on interest earned ✂️ | Net rate factor | $R_{\text{net}} = R \times \left(1 - \frac{t}{100}\right)$ |

### 🏫 EduQuity Pattern (Recent Trend)

| # | Pattern type | Example phrasing | Quick method |
|---|-------------|-----------------|--------------|
| 1 | Chain A→B→C slab rates 🔗 | "Lent at $4\%$ for 3 yrs, $6\%$ for next 4 yrs, $8\%$ beyond 7 yrs; total SI ₹11200 in 9 yrs" | $\text{SI}\% = 12 + 24 + 16 = 52\%$; $P = \frac{11200}{0.52}$ ⚡ |
| 2 | Equal Amount for 3 sons (ages) 🧩 | "₹18750 divided between sons aged 12 & 14 at $5\%$ so both get equal at 18 yrs" | $P_1 : P_2 = (100 + 20) : (100 + 30) = 12 : 13$ 🎯 |
| 3 | Equal Installment (Reverse debt) 💸 | "What annual installment clears a debt of ₹6450 due in 4 yrs at $5\%$ SI?" | Base $100$: $100 + 105 + 110 + 115 = 430$ units $= 6450 \implies 100 = ₹1500$ ✂️ |
| 4 | Multi-concept SI + Alligation combo 📊 | "₹10000 lent partly at $8\%$, rest at $10\%$; avg rate $9.2\%$" | Alligation: $(10 - 9.2) : (9.2 - 8) = 2 : 3 \implies ₹4000, ₹6000$ |
| 5 | 1-step numerical trap (Cash + Monthly) 🧮 | "Item cash ₹1000, down ₹200, 3 monthly inst of ₹300; rate?" | Total $P_{\text{eq}} = 800 + 500 + 200 = 1500$; SI $= 100 \implies R = \frac{100 \times 1200}{1500} = 80\%$ |
| 6 | Rate-change + Amount shift trap ⚠️ | "₹800 becomes ₹956 in 3 yrs; if $R$ rises $4\%$, new Amount?" | Extra SI $= 800 \times 12\% = 96 \implies 956 + 96 = ₹1052$ |
| 7 | Non-integer $R$ & fractional time ⏳ | "₹7200 at $16\frac{2}{3}\%$ for $2$ yrs $4$ months" | $R = \frac{1}{6}$, $T = \frac{7}{3} \implies \text{SI} = 7200 \times \frac{7}{18} = ₹2800$ |
| 8 | True Discount / Banker's Gain combo 🧾 | "SI on a sum due in 2 yrs at $5\%$ is ₹55; find TD" | $\text{SI} = 110\% \text{ of TD} \implies \text{TD} = \frac{55}{1.1} = ₹50$ |

> [!TIP] 🧠
**SI is just $R \times T$ percent — add the slab, flip the ratio, clear the debt on base 100!** ⚡
EduQuity loves **3-slab rate chains**, **installment-on-base-100**, and **equal-amount age splits**.
