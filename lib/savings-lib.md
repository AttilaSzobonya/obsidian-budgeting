/**
 * Savings Calculator Library
 * Projection calculations with compound interest.
 *
 * FIXMÁP-style rate handling:
 * - Input yearly rate is treated as annual coupon (ga)
 * - Coupon payout frequency is quarterly (f = 4), reinvested automatically
 * - Quarterly rate:  r_q = ga / 4
 * - Monthly equiv.:  r_m = (1 + r_q)^(1/3) - 1
 *
 * Capital growth:    FV_c = C * (1 + r_m)^n
 * Savings growth:    FV_s = S * ((1 + r_m)^n - 1) / r_m   [ordinary annuity, end-of-month]
 *                    FV_s = S * n                            [when r_m = 0]
 */

// ── Formatters ────────────────────────────────────────────────────────────────

function formatFt(value) {
    return Math.round(value)
        .toString()
        .replace(/\B(?=(\d{3})+(?!\d))/g, "&nbsp;") + "&nbsp;Ft";
}

function formatPct(value, decimals) {
    return value.toFixed(decimals === undefined ? 4 : decimals) + "%";
}

// ── Language strings ───────────────────────────────────────────────────────────

const LANG = {
    hu: {
        summary_header:   "📋 Összefoglaló",
        interest_header:  "📊 Kamatlábak",
        capital_header:   "💰 Tőke növekedése",
        savings_header:   "📈 Havi megtakarítás felhalmozódása",
        total_header:     "🏆 Végösszeg",

        characteristic:   "Jellemző",
        value:            "Érték",
        scenario:         "Szcenárió",
        yearly_rate:      "Éves kupon",
        quarterly_rate:   "Negyedéves<br />kupon",
        monthly_rate:     "Havi kamat",
        final_value:      "Végérték",
        interest_gained:  "Kamatnyereség",
        accumulated:      "Felhalmozódott összeg",
        total_paid:       "Teljes befizetett",
        interest_gain:    "Kamatnyereség",
        gain_pct:         "Nyereség",
        total:            "Végösszeg",

        target_date:      "Cél dátum",
        months_left:      "Hátralévő hónapok",
        starting_capital: "Jelenlegi tőke",
        monthly_savings:  "Havi megtakarítás",
        months:           "hónap",

        worst:            "Pesszimista",
        expected:         "Várható",
        best:             "Optimista",

        target_header:       "🎯 Célösszeg elemzés",
        savings_target_row:  "Célösszeg",
        safety_margin_row:   "Biztonsági ráhagyás",
        adjusted_target_row: "Számolt célösszeg",
        capital_required:    "Szükséges tőke a célhoz",
        capital_withdrawable:"Kivehető / pótlólag szükséges tőke",
        monthly_required:    "Szükséges havi megtakarítás",
        capital_note:        "Mekkora jelenlegi tőkét kell befektetni, hogy a havi megtakarításokkal együtt elérjük a célt.",
        withdrawable_note:   "Pozitív érték: ennyi tőke kivehető most úgy, hogy a kamatveszteségekkel együtt is a cél továbbra is teljesüljön. Negatív érték: ennyi extra tőkét kell hozzáadni most a cél teljesüléséhez.",
        monthly_note:        "Mennyi havi megtakarítás szükséges a célhoz, ha az összes jelenlegi tőke be van fektetve.",

        assumptions: "> [!info]\n> **Számítási feltételezések:**\n> Az éves kamat FIXMÁP éves kuponként (ga) értelmezett. A kamat negyedéves kifizetésű (f=4) és automatikusan újrabefektetett. A számítás havi ekvivalens kamatlábbal fut. A havi megtakarítás hó végi befizetést feltételez (ordinary annuity), ezért ez óvatosabb becslés; hó eleji befizetés mellett a végeredmény kismértékben magasabb lenne."
    },
    en: {
        summary_header:   "📋 Summary",
        interest_header:  "📊 Interest Rates",
        capital_header:   "💰 Capital Growth",
        savings_header:   "📈 Monthly Savings Accumulation",
        total_header:     "🏆 Grand Total",

        characteristic:   "Characteristic",
        value:            "Value",
        scenario:         "Scenario",
        yearly_rate:      "Yearly Coupon",
        quarterly_rate:   "Quarterly<br />Coupon",
        monthly_rate:     "Monthly Rate",
        final_value:      "Final Value",
        interest_gained:  "Interest Gained",
        accumulated:      "Accumulated Amount",
        total_paid:       "Total Paid",
        interest_gain:    "Interest Gain",
        gain_pct:         "Gain %",
        total:            "Grand Total",

        target_date:      "Target Date",
        months_left:      "Months Left",
        starting_capital: "Starting Capital",
        monthly_savings:  "Monthly Savings",
        months:           "months",

        worst:            "Pessimistic",
        expected:         "Expected",
        best:             "Optimistic",

        target_header:       "🎯 Target Analysis",
        savings_target_row:  "Savings Target",
        safety_margin_row:   "Safety Margin",
        adjusted_target_row: "Adjusted Target",
        capital_required:    "Capital Required for Target",
        capital_withdrawable:"Withdrawable / Additional Capital Needed",
        monthly_required:    "Monthly Savings Required",
        capital_note:        "How much of the current capital needs to be invested so that, together with monthly savings, the target is reached.",
        withdrawable_note:   "Positive value: this much capital can be taken out now while still reaching the target after compounding. Negative value: this much extra capital must be added now to still reach the target.",
        monthly_note:        "How much monthly savings is needed to reach the target, assuming all current capital is invested.",

        assumptions: "> [!info]\n> **Calculation assumptions:**\n> Yearly rate is treated as FIXMÁP annual coupon (ga). Coupon payout is quarterly (f=4) and automatically reinvested. The projection runs with a monthly equivalent rate. Monthly savings assume end-of-month contributions (ordinary annuity), so this is a conservative estimate; beginning-of-month contributions would result in a slightly higher outcome."
    }
};

// ── Core calculation ───────────────────────────────────────────────────────────

function calculateSavings(config) {
    const {
        target_year, target_month,
        current_capital, monthly_savings,
        interest_expected, interest_worst, interest_best,
        savings_target,
        safety_margin_pct
    } = config;

    const baseTarget = savings_target || 0;
    const marginPct = safety_margin_pct || 0;
    const targetWithMargin = baseTarget * (1 + marginPct / 100);

    // Months left from today to the target month (inclusive of target month start)
    const today = new Date();
    const n = Math.max(
        0,
        (target_year - today.getFullYear()) * 12 + (target_month - (today.getMonth() + 1))
    );

    function scenarioCalc(yearly_rate_pct) {
        const r_q = (yearly_rate_pct / 100) / 4;
        const r_m = Math.pow(1 + r_q, 1 / 3) - 1;
        const growth_factor = Math.pow(1 + r_m, n);

        const fv_capital          = current_capital * growth_factor;
        const interest_on_capital = fv_capital - current_capital;

        const fv_savings = r_m > 0
            ? monthly_savings * (growth_factor - 1) / r_m
            : monthly_savings * n;

        const total = fv_capital + fv_savings;

        // --- Target analysis ---
        // capital_required: how much of current_capital must be invested so that,
        //   combined with monthly savings, the target is exactly met.
        //   = PV of (target - FV_savings), clamped to [0, current_capital]
        let capital_required = 0;
        if (targetWithMargin > 0 && n > 0) {
            const raw_cap = (targetWithMargin - fv_savings) / growth_factor;
            capital_required = Math.max(0, raw_cap);
        }

        // capital_withdrawable: how much can be taken out from current capital now
        //   while still meeting target with monthly savings + compounding.
        // Negative value means additional capital is required.
        const capital_withdrawable = current_capital - capital_required;

        // monthly_required: monthly contribution needed to reach target,
        //   assuming ALL current_capital is invested.
        //   = annuity payment for (target - FV_capital), clamped to 0
        let monthly_required = 0;
        if (targetWithMargin > 0 && n > 0) {
            const shortfall = targetWithMargin - fv_capital;
            if (shortfall > 0) {
                monthly_required = r_m > 0
                    ? shortfall * r_m / (growth_factor - 1)
                    : shortfall / n;
            }
        }

        return {
            yearly_rate_pct,
            r_q_pct: r_q * 100,
            r_m_pct: r_m * 100,
            fv_capital,
            interest_on_capital,
            fv_savings,
            total,
            capital_required,
            capital_withdrawable,
            monthly_required
        };
    }

    return {
        n,
        target_year,
        target_month,
        current_capital,
        monthly_savings,
        savings_target: baseTarget,
        safety_margin_pct: marginPct,
        target_with_margin: targetWithMargin,
        worst:    scenarioCalc(interest_worst),
        expected: scenarioCalc(interest_expected),
        best:     scenarioCalc(interest_best)
    };
}

// ── Rendering ─────────────────────────────────────────────────────────────────

async function renderSavings(dv, config, calc) {
    const lang = LANG[config.language] || LANG['hu'];

    const { n, target_year, target_month, current_capital, monthly_savings } = calc;
    const targetStr = target_year + "-" + String(target_month).padStart(2, '0');

    // ── Section 1: Summary ──
    dv.header(2, lang.summary_header);
    dv.table(
        [lang.characteristic, lang.value],
        [
            [lang.target_date,      targetStr],
            [lang.months_left,      n + " " + lang.months],
            [lang.starting_capital, formatFt(current_capital)],
            [lang.monthly_savings,  formatFt(monthly_savings)]
        ]
    );

    // ── Section 2: Interest Rates ──
    dv.paragraph("---");
    dv.header(2, lang.interest_header);
    dv.table(
        [lang.scenario, lang.yearly_rate, lang.quarterly_rate, lang.monthly_rate],
        [
            [lang.worst,    formatPct(calc.worst.yearly_rate_pct,    2), formatPct(calc.worst.r_q_pct,    4), formatPct(calc.worst.r_m_pct,    6)],
            [lang.expected, formatPct(calc.expected.yearly_rate_pct, 2), formatPct(calc.expected.r_q_pct, 4), formatPct(calc.expected.r_m_pct, 6)],
            [lang.best,     formatPct(calc.best.yearly_rate_pct,     2), formatPct(calc.best.r_q_pct,     4), formatPct(calc.best.r_m_pct,     6)]
        ]
    );

    // ── Section 3: Capital Growth ──
    dv.paragraph("---");
    dv.header(2, lang.capital_header);
    dv.table(
        [lang.scenario, lang.final_value, lang.interest_gained, lang.gain_pct],
        [
            [lang.worst,    formatFt(calc.worst.fv_capital),    formatFt(calc.worst.interest_on_capital),    current_capital > 0 ? formatPct((calc.worst.fv_capital / current_capital - 1) * 100, 2) : "0%"],
            [lang.expected, formatFt(calc.expected.fv_capital), formatFt(calc.expected.interest_on_capital), current_capital > 0 ? formatPct((calc.expected.fv_capital / current_capital - 1) * 100, 2) : "0%"],
            [lang.best,     formatFt(calc.best.fv_capital),     formatFt(calc.best.interest_on_capital),     current_capital > 0 ? formatPct((calc.best.fv_capital / current_capital - 1) * 100, 2) : "0%"]
        ]
    );

    // ── Section 4: Savings Accumulation ──
    dv.paragraph("---");
    dv.header(2, lang.savings_header);
    const total_paid_worst    = monthly_savings * n;
    const total_paid_expected = monthly_savings * n;
    const total_paid_best     = monthly_savings * n;
    dv.table(
        [lang.scenario, lang.total_paid, lang.interest_gain, lang.accumulated, lang.gain_pct],
        [
            [lang.worst,    formatFt(total_paid_worst),    formatFt(calc.worst.fv_savings - total_paid_worst),    formatFt(calc.worst.fv_savings),    total_paid_worst > 0 ? formatPct((calc.worst.fv_savings / total_paid_worst - 1) * 100, 2) : "0%"],
            [lang.expected, formatFt(total_paid_expected), formatFt(calc.expected.fv_savings - total_paid_expected), formatFt(calc.expected.fv_savings), total_paid_expected > 0 ? formatPct((calc.expected.fv_savings / total_paid_expected - 1) * 100, 2) : "0%"],
            [lang.best,     formatFt(total_paid_best),     formatFt(calc.best.fv_savings - total_paid_best),       formatFt(calc.best.fv_savings),     total_paid_best > 0 ? formatPct((calc.best.fv_savings / total_paid_best - 1) * 100, 2) : "0%"]
        ]
    );

    // ── Section 5: Grand Total ──
    dv.paragraph("---");
    dv.header(2, lang.total_header);
    dv.table(
        [lang.scenario, lang.total],
        [
            [lang.worst,    formatFt(calc.worst.total)],
            [lang.expected, formatFt(calc.expected.total)],
            [lang.best,     formatFt(calc.best.total)]
        ]
    );

    // ── Section 6: Target Analysis (only when savings_target is set) ──
    if (calc.target_with_margin > 0) {
        dv.paragraph("---");
        dv.header(2, lang.target_header);
        dv.paragraph("**" + lang.savings_target_row + ":** " + formatFt(calc.savings_target));
        dv.paragraph("**" + lang.safety_margin_row + ":** " + formatPct(calc.safety_margin_pct, 2));
        dv.paragraph("**" + lang.adjusted_target_row + ":** " + formatFt(calc.target_with_margin));
        dv.table(
            [lang.scenario, lang.capital_withdrawable, lang.monthly_required],
            [
                [lang.worst,    formatFt(calc.worst.capital_withdrawable),    formatFt(calc.worst.monthly_required)],
                [lang.expected, formatFt(calc.expected.capital_withdrawable), formatFt(calc.expected.monthly_required)],
                [lang.best,     formatFt(calc.best.capital_withdrawable),     formatFt(calc.best.monthly_required)]
            ]
        );
        dv.paragraph("> [!note]\n> **" + lang.capital_withdrawable + ":** " + lang.withdrawable_note + "\n> \n> **" + lang.monthly_required + ":** " + lang.monthly_note);
    }

    dv.paragraph(lang.assumptions);
}

// ── Exports ───────────────────────────────────────────────────────────────────

return {
    calculateSavings,
    renderSavings,
    formatFt
};
