MAURICE AGONSI EMPLID: 24642382 
Project Proposal: Financial Literacy and Saving Habits 
Table of Contents 
1. Summary 
2. Motivation & Background 
3. Literature Insights 
4. Data Sources 
5. Research Questions 
6. Empirical Strategy 
7. Conclusion 
8. References 
Appendix (GitHub)

1. Summary 
This project investigates how financial literacy influences household saving behavior using 
multiple publicly available microdata sources, including the NFCS, SCF, PSID, RAND ALP, 
CE, OECD/INFE, and PISA. The central goal is to understand whether and how knowledge 
of basic financial concepts shapes emergency saving, retirement planning, and wealth 
accumulation, and portfolio diversification. 
The project will evaluate: 
1. Whether individuals with higher financial literacy save more, contribute more 
regularly to retirement accounts, hold more liquid assets, and build more diversified 
portfolios. 
2. How mediators such as education, income, demographic factors, and cognitive 
skills attenuate or amplify the literacy–saving relationship. 
3. Which components of financial literacy—numeracy, interest compounding, inflation 
knowledge, risk diversification—are most predictive of saving behaviors, such as 
emergency fund creation, retirement participation, or debt reduction?

2. Motivation & Background 
Financial literacy is increasingly recognized as a cornerstone of household financial well-being.
As financial markets grow more complex, understanding inflation, interest 
compounding, and risk diversification becomes essential for effective decision-making. 
Deficits in financial literacy are strongly associated with: 
• under-saving for emergencies and retirement 
• overuse of high-cost credit 
• poor portfolio diversification 
• lower total wealth accumulation 
Yet there is still considerable debate over why literacy matters. For some households, 
behavioral tendencies—such as present bias, inattention, or overconfidence—interact with 
knowledge in shaping decisions. For others, liquidity constraints or limited access to 
financial products may dominate the role of literacy. By identifying which dimensions of 
literacy matter most and for whom, this project can guide more effective financial 
education, policy design, and behavioral interventions.

4. Literature Insights 
3.1 Seminal Studies on Financial Literacy and Saving Behavior 
Lusardi & Mitchell (2007) 
• Introduced the “Big Three” questions (numeracy, inflation, diversification), now 
standard in NFCS, HRS, OECD, and PISA. 
• Documented strikingly low U.S. financial literacy, especially among women, younger 
adults, older adults, and those with limited education. 
• Found strong links between literacy and: 
o retirement planning 
o saving behavior 
o wealth accumulation 
o reduced high-cost borrowing. 
Retirement planning serves as an important mediating factor in the relationship between 
literacy and wealth inequality. 
Lusardi & Mitchell (2014) 
• Provided a conceptual model of how literacy influences financial decision quality. 
• Across countries and data sources, they showed that financial literacy strongly 
predicts: 
o saving and wealth accumulation 
o retirement preparedness 
o Stock market participation. 
• The returns to financial knowledge are comparable in size to returns to formal education 
education. 
Van Rooij, Lusardi & Alessie (2011) 
• Differentiated basic versus advanced financial literacy. 
• Found that advanced literacy strongly predicts stock-market participation and 
portfolio diversification. 
• Using instrumental variables (IV), they proved a causal effect of financial literacy on 
stock-market participation. 
Key themes across Seminal Papers 
1. Financial literacy is low and unequal across demographic groups. 
2. Literacy is a strong predictor of saving, wealth accumulation, and financial 
resilience. 
3. Credible causal evidence shows literacy influences actual financial behavior. 
4. Savings behavior spans multiple dimensions: liquid savings, retirement accounts, 
investments, and debt reduction. 
5. NFCS and SCF literacy modules are directly built from these foundational studies. 
3.2 Meta-Analyses: Evidence on Financial Education and Behavioral Change 
Kaiser, Lusardi, Menkhoff & Urban (2020) 
• Reviewed more than 170 studies and more than 500 effect sizes, including RCTs and 
quasi-experiments. 
• They found: 
o 0.2–0.3 SD improvement in financial knowledge 
o 0.1–0.2 SD improvement in financial behavior 
• Strongest effects for: 
o school-based programs. 
o intensive or sustained interventions 
• They concluded that financial education works, but behavior changes are moderate 
and often require reinforcement. 
Fernandes, Lynch & Netemeyer (2014) 
• Meta-analysis of 168 studies. 
• Found small behavioral effects (0.02–0.06 SD) once study quality and controls are 
considered. 
• Behavior is heavily influenced by: 
o income 
o self-control 
o financial shocks 
o structural factors 
• The implication is that Literacy is important but not a panacea; context and 
constraints matter. 
Shared Conclusions from Both Meta-Analyses 
• Low-quality or one-time interventions are ineffective. 
• Better-designed studies detect smaller but real effects. 
• Behavioral complements (defaults, reminders, simpler products) improve 
outcomes. 
• Knowledge is necessary but insufficient for sustained behavioral change. 
The implications for my Regressions 
• Expect positive but moderate literacy coefficients. 
• Interpret estimates primarily as correlations, not pure causality. 
• Including controls (income, education, demographics, state FE) helps address 
critiques from Fernandes et al.
 
4. Data Sources 
1. NFCS (National Financial Capability Study) 
• “Big Three” and diversification questions 
• Savings and credit behavior 
• Emergency funds, retirement contributions 
• Micro-level demographics and state identifiers 
• Ideal for modeling saving behavior directly 
2. SCF (Survey of Consumer Finances) 
• Gold-standard U.S. balance sheet survey 
• Detailed data on assets, liabilities, and net worth 
• Allows mapping literacy proxies to tangible wealth outcomes. 
• Uses replicate weights for accuracy. 
3. PSID (Panel Study of Income Dynamics) 
• Longitudinal wealth, income, consumption, and saving. 
• Supports fixed-effects and life cycle dynamics. 
4. RAND American Life Panel (ALP) 
• Panel structure with Lusardi–Mitchell literacy modules 
• Ideal for studying behavior over time. 
5. Consumer Expenditure Survey (CE) 
• Consumption flows and inferred savings 
• Useful for short-run savings dynamics 
6. OECD/INFE & PISA Literacy Assessments 
• International comparisons 
• Benchmarking U.S. literacy levels globally.
 
5. Research Questions 
Primary Research Questions 
A. Do higher financial literacy scores predict: 
• higher saving rates? 
• precautionary (emergency) savings? 
• retirement account participation? 
B. To what extent is this association explained by: 
• education 
• income 
• demographics 
• cognitive skills? 
C. Which components of literacy—numeracy, interest compounding, inflation knowledge, 
risk diversification—matter most? 
Secondary Research Questions 
D. Do financial education interventions produce medium-run behavioral change? 
E. Do state-level retirement policies (e.g., auto-IRA programs) moderate the literacy–saving 
relationship?

7. Empirical Strategy 
1. Descriptive Analysis 
• Use NFCS to document literacy distributions and savings behaviors by demographic 
group. 
• Use SCF to map literacy proxies to assets, liabilities, and net worth. 
2. Multivariate Regression Models 
Baseline specification: 
�
�𝑎𝑣𝑖𝑛𝑔𝑠𝑖 = 𝛼 +𝛽𝐿𝑖𝑡𝑒𝑟𝑎𝑐𝑦𝑖 +𝛾𝑋𝑖 +𝛿𝑠𝑡𝑎𝑡𝑒 +𝜀𝑖 
Where: 
• Savings_i = emergency fund, retirement account participation, liquid assets, etc. 
• Literacy_i = score from Big Three or literacy proxy 
• X_i = income, education, age, gender, race, marital status 
• δ_state = state fixed effects (NFCS) 
• Survey-weighted models for SCF. 
Models will include: 
• OLS for continuous savings 
• Logit/Probit for binary outcomes 
• Survey-weighted regressions (SCF) 
• Optional FE models (PSID), IV models using financial education mandates.

7. Conclusion 
The evidence across datasets and prior research leaves little doubt that financial 
Education meaningfully increases financial knowledge and improves real financial 
behaviors—often more than previously assumed. These effects are especially pronounced 
When educational interventions are intensive and targeted toward individuals with low 
baseline literacy. 
Foundational contributions by Lusardi & Mitchell and Van Rooij et al. firmly establish 
financial literacy as a central determinant of household economic behavior. Individuals 
with stronger knowledge of key concepts—such as compounding, inflation, and risk 
diversification—consistently achieve better financial outcomes across countries, surveys, 
and methodological approaches. Their work also demonstrates that financial literacy not 
only correlates with improved savings and planning but also plays an independent role 
even after controlling for income, education, and demographic characteristics. 
The broad set of public microdata sources used in this project—NFCS, SCF, PSID, ALP, CE, 
OECD/INFE and PISA enable a robust, multidimensional analysis of how literacy 
shapes saving behavior. These data allow exploration of which components of literacy 
matter most, how demographic and structural factors mediate the relationship, and how 
Policy interventions can alter financial trajectories. 
Overall, the literature shows a strong and meaningful association between financial literacy 
and saving behavior, though the question of causality is still complex. The findings suggest 
that increasing literacy alone is not sufficient; durable improvements in financial well-being 
require coupling education with behavioral insight, simplified financial products, and 
supportive institutional frameworks. Nevertheless, the accumulated research and the 
Analyses conducted here highlight the substantial potential for well-designed financial 
education and policy reforms to strengthen household financial resilience and long-term 
savings outcomes.

References 
1. Lusardi, A., & Mitchell, O. S. (2007). Financial literacy and retirement 
preparedness: Evidence and implications for financial education. Journal of 
Monetary Economics, 54(1), 107–135. 
2. Lusardi, A., & Mitchell, O. S. (2014). The economic importance of financial literacy: 
Theory and evidence. Journal of Economic Literature, 52(1), 5–44. 
3. Van Rooij, M., Lusardi, A., & Alessie, R. (2011). Financial literacy and the stock market 
participation. Journal of Financial Economics, 101(2), 449–472. 
4. Kaiser, T., Lusardi, A., Menkhoff, L., & Urban, C. (2020). Financial education 
affects financial knowledge and downstream behaviors. Journal of Financial 
Economics, 149(2), 352–378. 
5. Fernandes, D., Lynch, J. G., & Netemeyer, R. G. (2014). Financial literacy, financial 
education, and downstream financial behaviors. Management Science, 60(8), 
1861–1883.
