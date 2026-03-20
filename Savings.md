---
target_year: 2030
target_month: 6
current_capital: 1500000
monthly_savings: 120000
savings_target: 14999998
safety_margin_pct: 10
interest_worst: 4.5
interest_expected: 5.5
interest_best: 6.5
language: hu
---

```dataviewjs
/* ----- LOAD SHARED LIBRARY ----- */
const lib = Function(await dv.io.load("lib/savings-lib.md"))();

/* ----- CONFIG ----- */
const config = {
  target_year:       dv.current().target_year,
  target_month:      dv.current().target_month,
  current_capital:   dv.current().current_capital,
  monthly_savings:   dv.current().monthly_savings,
  savings_target:    dv.current().savings_target || 0,
  safety_margin_pct: dv.current().safety_margin_pct || 0,
  interest_expected: dv.current().interest_expected,
  interest_worst:    dv.current().interest_worst,
  interest_best:     dv.current().interest_best,
  language:          dv.current().language || 'hu'
};

/* ----- CALCULATE AND RENDER ----- */
const calculations = lib.calculateSavings(config);
await lib.renderSavings(dv, config, calculations);
```


> [!info] Használt képletek
> $$
> T_{\text{számolt}} = T \cdot \left(1 + \frac{m}{100}\right)
> $$
> $$
> r_q = \frac{ga}{4}, \qquad r_m = (1+r_q)^{1/3}-1
> $$
> $$
> FV_c = C_0 \cdot (1+r_m)^n
> $$
> $$
> FV_s =
> \begin{cases}
> S \cdot \frac{(1+r_m)^n - 1}{r_m}, & r_m>0 \\
> S \cdot n, & r_m=0
> \end{cases}
> $$
> $$
> C_{\text{szüks}} = \max\left(0,\frac{T_{\text{számolt}}-FV_s}{(1+r_m)^n}\right),
> \qquad
> C_{\text{kivehető}} = C_0 - C_{\text{szüks}}
> $$
> $$
> S_{\text{szüks}} =
> \begin{cases}
> \max\left(0,\frac{(T_{\text{számolt}}-FV_c)\,r_m}{(1+r_m)^n-1}\right), & r_m>0 \\
> \max\left(0,\frac{T_{\text{számolt}}-FV_c}{n}\right), & r_m=0
> \end{cases}
> $$

> [!note] Jelölések és kapcsolódás a táblákhoz
> - A képletek mindenhol szcenáriónként értendők: $j \in \{\text{Pesszimista},\text{Várható},\text{Optimista}\}$.
> - $T$: alap célösszeg = `savings_target` → renderben: **Célösszeg**.
> - $m$: biztonsági ráhagyás (%) = `safety_margin_pct` → renderben: **Biztonsági ráhagyás**.
> - $T_{\text{számolt}}$: számolt célösszeg (ráhagyással) → renderben: **Számolt célösszeg**.
> - $ga_j$: éves kupon = `interest_worst` / `interest_expected` / `interest_best` → **Kamatlábak / Éves kupon**.
> - $r_{q,j}$: negyedéves kupon → **Kamatlábak / Negyedéves kupon**.
> - $r_{m,j}$: havi ekvivalens kamat → **Kamatlábak / Havi kamat**.
> - $C_0$: jelenlegi tőke = `current_capital` → **Összefoglaló / Jelenlegi tőke**.
> - $S$: havi megtakarítás = `monthly_savings` → **Összefoglaló / Havi megtakarítás**.
> - $n$: hátralévő hónapok száma → **Összefoglaló / Hátralévő hónapok**.
> - $FV_{c,j}$: tőke jövőértéke → **Tőke növekedése / Végérték**.
> - $FV_{s,j}$: havi megtakarítások jövőértéke → **Havi megtakarítás felhalmozódása / Felhalmozódott összeg**.
> - $C_{\text{kivehető},j}$: kivehető/pótlólag szükséges tőke → **Célösszeg elemzés / Kivehető / pótlólag szükséges tőke**.
> - $S_{\text{szüks},j}$: szükséges havi megtakarítás → **Célösszeg elemzés / Szükséges havi megtakarítás**.
> - Összefüggés: $\text{Végösszeg}_j = FV_{c,j} + FV_{s,j}$ → **Végösszeg / Végösszeg**.