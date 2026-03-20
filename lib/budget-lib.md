/**
 * Budget Calculation and Rendering Library
 * Shared functions for monthly budget tracking
 */

/**
 * Format a number as Hungarian Forint with non-breaking spaces
 * @param {number} value - The value to format
 * @returns {string} Formatted string with Ft currency
 */
function formatFt(value) {
    return Math.round(value)
        .toString()
        .replace(/\B(?=(\d{3})+(?!\d))/g, "&nbsp;") + "&nbsp;Ft";
}

/**
 * Calculate all budget metrics
 * @param {Object} config - Configuration object
 * @param {Array} config.incomeData - Array of income sources
 * @param {Array} config.expenses_manual - Array of manual expenses
 * @param {boolean} config.tithe_paid - Whether tithe is paid
 * @param {Array} config.expectedIncome - Array of expected income
 * @param {number} config.credit_card_limit - Credit card limit
 * @param {Object} config.currentState - Current state from dv.current()
 * @param {string} config.language - Language code ('en' or 'hu')
 * @returns {Object} Calculated values
 */
function calculateBudget(config) {
    const { incomeData, expenses_manual, tithe_paid, expectedIncome, credit_card_limit, currentState, language = 'hu' } = config;

    // Calculate total income
    const totalMonthlyIncome = incomeData.reduce((sum, exp) => sum + exp.amount, 0);

    // Build expenses array with tithe
    const expenses = [
        { name: "tithe", date: "01", amount: totalMonthlyIncome / 10, paid: tithe_paid }
    ].concat(expenses_manual);

    // Extract current state - support both old and new formats
    const cash_array = currentState.cash || [];
    const main_account = currentState.main_account || currentState.foszamla || 0;
    const daily_budget = currentState.daily_budget || 0;
    const savings_input = currentState.savings_account || currentState.celbetet || 0;
    const savings_array = Array.isArray(savings_input)
        ? savings_input.slice()
        : [{ name: '_savings_account_', amount: savings_input }];
    const benefits_card = currentState.benefits_card || currentState.szep || 0;
    const daily_budget_wish = currentState.daily_budget_wish || 0;

    // Calculate total cash
    const total_cash = cash_array.reduce((sum, item) => sum + item.amount, 0);

    // Credit card calculations
    const credit_card = {
        limit: credit_card_limit,
        available: currentState.credit_card_available || currentState.hitelkartya || 0,
    };

    const savings = savings_array.reduce((sum, item) => sum + item.amount, 0);
    const credit_card_debt = credit_card.limit - credit_card.available;

    // Expense calculations
    const totalFixedExpenses = expenses.reduce((sum, exp) => sum + exp.amount, 0);
    const remainingFixedExpenses = expenses.filter(exp => !exp.paid).reduce((sum, exp) => sum + exp.amount, 0);
    const totalExpectedExpenses = remainingFixedExpenses + credit_card_debt;

    // Remaining resources calculation
    const remainingResources = total_cash + main_account + daily_budget - totalExpectedExpenses;

    // Expected income calculations
    const expectedIncomeSum = expectedIncome.filter(exp => !exp.received).reduce((sum, exp) => sum + exp.amount, 0);
    const theoreticalTotal = remainingResources + expectedIncomeSum;

    // Date calculations
    const configuredYear = currentState.year;
    const configuredMonth = currentState.month; // 1-12
    const today = new Date();
    const todayDateOnly = new Date(today.getFullYear(), today.getMonth(), today.getDate());
    const configuredMonthEnd = new Date(configuredYear, configuredMonth, 0);
    const msPerDay = 24 * 60 * 60 * 1000;
    const remainingDays = Math.max(
        0,
        Math.floor((configuredMonthEnd - todayDateOnly) / msPerDay)
    );

    // Budget calculations
    const monthlyRemaining = theoreticalTotal - daily_budget;
    const dailyTarget = remainingDays > 0 ? (monthlyRemaining / remainingDays) : 0;
    const deviation = remainingDays > 0 ? ((daily_budget_wish - dailyTarget) * remainingDays) : 0;
    const closingBalance = remainingDays === 0 ? monthlyRemaining : null;

    return {
        // Income
        totalMonthlyIncome,

        // Credit card
        credit_card,
        credit_card_debt,

        // Cash
        cash_array,
        total_cash,

        // Bank accounts
        main_account,
        daily_budget,
        savings_array,
        benefits_card,

        // Savings
        savings,

        // Expenses
        expenses,
        totalFixedExpenses,
        remainingFixedExpenses,
        totalExpectedExpenses,

        // Remaining resources
        remainingResources,

        // Expected income
        expectedIncomeSum,
        theoreticalTotal,

        // Time calculations
        remainingDays,
        monthlyRemaining,
        dailyTarget,
        deviation,
        closingBalance,

        // Wishes
        daily_budget_wish,

        // Language
        language
    };
}

/**
 * Render the budget report using dataview
 * @param {Object} dv - Dataview API object
 * @param {Object} config - Configuration object
 * @param {Object} calculations - Calculated values from calculateBudget
 */
async function renderBudget(dv, config, calculations) {
    const { incomeData, expectedIncome } = config;
    const {
        totalMonthlyIncome,
        credit_card,
        credit_card_debt,
        cash_array,
        total_cash,
        main_account,
        daily_budget,
        savings_array,
        benefits_card,
        savings,
        expenses,
        totalFixedExpenses,
        remainingFixedExpenses,
        totalExpectedExpenses,
        remainingResources,
        expectedIncomeSum,
        remainingDays,
        monthlyRemaining,
        dailyTarget,
        deviation,
        closingBalance,
        daily_budget_wish,
        language
    } = calculations;

    // Load language pack
    const langFile = language === 'en' ? 'lib/lang-en.md' : 'lib/lang-hu.md';
    const lang = Function(await dv.io.load(langFile))();

    // Income section
    dv.paragraph("---");
    dv.header(2, lang.income_header);
    dv.table(
        [lang.source, lang.amount],
        incomeData.map(item => [item.source, formatFt(item.amount)])
            .concat([[dv.paragraph("**" + lang.total + "**"), dv.paragraph("**" + formatFt(totalMonthlyIncome) + "**")]])
    );

    // Credit card section
    dv.header(2, lang.credit_card_header);
    dv.table(
        [lang.characteristic, lang.value],
        [
            [lang.limit, formatFt(credit_card.limit)],
            [lang.available, formatFt(credit_card.available)],
            [dv.paragraph("**" + lang.debt + "**"), dv.paragraph("**" + formatFt(credit_card_debt) + "**")]
        ]
    );

    // Liquid resources section
    dv.paragraph("---");
    dv.header(2, lang.liquid_resources_header);

    // Cash
    dv.header(3, lang.cash_header);
    dv.table(
        [lang.name, lang.value],
        cash_array.map(item => [item.name, formatFt(item.amount)])
            .concat([[dv.paragraph("**" + lang.total + "**"), dv.paragraph("**" + formatFt(total_cash) + "**")]])
    );

    // Bank
    dv.header(3, lang.bank_header);
    dv.table(
        [lang.name, lang.value],
        [
            [lang.main_account, formatFt(main_account)],
            [lang.daily_budget_account, formatFt(daily_budget)],
            [lang.credit_card, formatFt(credit_card.available)],
            [lang.benefits_card, formatFt(benefits_card)]
        ]
    );

    // Savings
    dv.header(3, lang.savings_header);
    dv.table(
        [lang.name, lang.value],
        savings_array.map(item => [
            item.name === '_savings_account_' ? lang.savings_account :
            item.name === '_cash_savings_' ? lang.cash_savings : item.name,
            formatFt(item.amount)
        ]).concat([
            [dv.paragraph("**" + lang.total + "**"), dv.paragraph("**" + formatFt(savings) + "**")]
        ])
    );

    // Expenses section
    dv.paragraph("---");
    dv.header(2, lang.expenses_header);
    const wrapUnpaid = (text, paid) => paid ? text : `<span style="color:#c8a87a">${text}</span>`;
    dv.table(
        [lang.expense, lang.date, lang.amount, lang.paid],
        expenses
            .sort((a, b) => a.date - b.date)
            .map(exp => {
                const w = (text) => wrapUnpaid(text, exp.paid);
                return [
                    w(exp.name === "tithe" ? lang.tithe : exp.name),
                    w(exp.date),
                    w(formatFt(exp.amount)),
                    w(exp.paid ? lang.yes : lang.no)
                ];
            })
    );
    dv.paragraph(lang.total_fixed + " " + formatFt(totalFixedExpenses));
    dv.paragraph(lang.remaining_fixed + " " + formatFt(remainingFixedExpenses));
    dv.paragraph(lang.total_expected_expenses + " " + formatFt(totalExpectedExpenses));

    // Remaining resources section
    dv.paragraph("---");
    dv.header(2, lang.remaining_header);
    dv.paragraph(lang.remaining_resources_monthly + " " + formatFt(remainingResources));
    dv.paragraph(lang.resources_info);

    // Expected income section
    dv.header(2, lang.expected_income_header);
    const wrapUnreceived = (text, received) => received ? text : `<span style="color:#c8a87a">${text}</span>`;
    dv.table(
        [lang.source, lang.amount, lang.received],
        expectedIncome.map(item => {
            const w = (text) => wrapUnreceived(text, item.received);
            return [
                w(item.source),
                w(formatFt(item.amount)),
                w(item.received ? lang.yes : lang.no)
            ];
        })
    );

    dv.paragraph(lang.total_expected_income + " " + formatFt(expectedIncomeSum));
    dv.paragraph(lang.remaining_resources_monthly + " " + formatFt(monthlyRemaining));
    dv.paragraph(lang.remaining_days_in_month + " " + remainingDays);

    if (remainingDays > 0) {
        dv.paragraph(lang.daily_budget_from_tomorrow + " " + formatFt(dailyTarget));
        dv.paragraph(lang.budget_wish + " " + formatFt(daily_budget_wish));
        dv.paragraph(lang.deviation + " " + formatFt(deviation));
    } else {
        dv.paragraph(lang.closing_balance + " " + formatFt(closingBalance));
    }

    dv.paragraph(lang.note_daily_budget);
}

// Export functions for use in dataviewjs blocks
return {
    calculateBudget,
    renderBudget,
    formatFt
};
