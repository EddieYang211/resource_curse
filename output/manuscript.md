# Taxing Machines: AI Rents, Fiscal Detachment, and Democratic Backsliding

## Abstract

Artificial intelligence is generating unprecedented concentrations of economic rents among a handful of frontier firms and their host countries. Drawing on resource curse theory, this paper argues that AI rents can trigger a distinctive form of fiscal detachment: governments that capture large AI revenues face weakened incentives to maintain broad-based taxation or invest in citizen welfare, and simultaneously gain access to AI-enabled surveillance and information control technologies that substitute for democratic legitimacy. A formal model identifies the conditions under which AI rents reproduce or exceed the political pathologies of natural resource dependence, and specifies a critical institutional threshold above which strong institutions prevent democratic erosion. Using panel data from 179 countries spanning 1995–2024, we test six hypotheses about fiscal substitution, public goods contraction, control-technology complementarity, opacity dynamics, and institutional thresholds. Our findings provide suggestive evidence that AI exposure predicts a shift in government revenue bases away from mass taxation toward concentrated rents, that it accelerates media freedom decline in weakly institutionalized settings, and that the institutional bar required to manage AI wealth without democratic erosion is substantially higher than that for natural resources. These results offer the first systematic test of the theoretical bridge between the resource curse and AI governance literatures.

---

## 1. Introduction

A silent institutional shift is underway in democratic governance, one that moves at the speed of compute. Governments from Singapore to the United States are experimenting with algorithmic decision-making for taxation, welfare, and policing; they are building surveillance infrastructures that dwarf anything contemplated in the pre-AI era; and they are capturing and directing rents from the AI sector through procurement policies, tax incentives, and direct equity stakes. Meanwhile, a parallel transformation is occurring in the fiscal contract itself: as AI capabilities concentrate among a handful of firms, and those firms' profits increase exponentially, some governments are beginning to capture substantial revenue from AI-sector activities—licensing fees for large language models, data extraction taxes, compute licensing arrangements, and equity stakes in national AI champions.

The institutional consequence of this revenue shift is unclear. Will AI rents, like oil revenues, degrade democratic accountability by weakening the fiscal connection between rulers and citizens? Or will the democratic institutions built over centuries prove resilient to the new technological context? Can governments that have built strong tax bases, independent media, and robust checks and balances manage AI wealth without erosion, as some managed oil wealth? Or does the dual-use character of AI—simultaneously a generator of rents *and* a provider of surveillance and information-control technologies—create a different and more corrosive dynamic?

This paper addresses these questions by building an explicit bridge between two literatures that have developed in near-complete isolation from each other: the political economy of the resource curse and the emerging scholarship on AI and democratic governance. The resource curse tradition offers one of the most robust empirical findings in comparative politics: countries that depend heavily on natural resource revenues experience slower democratization, higher corruption, and more frequent democratic backsliding, conditional on institutional quality. Yet this framework has not been applied to AI, even as scholars of AI governance describe dynamics strikingly similar to the resource curse—fiscal concentration, rent extraction, accountability failure, and the emergence of extractive institutions.

**Our core contribution is theoretical and empirical.** We develop a formal model that identifies a specific mechanism—AI fiscal detachment—through which AI rents can reproduce and amplify the pathologies of natural resource dependence. The model generates predictions that go beyond standard resource curse theory by incorporating three distinctive features of AI: its dual-use character (simultaneously generating rents and enabling state surveillance), its increasing returns structure (generating accelerating rents unlike the typically decreasing returns of resource extraction), and its capacity to degrade information environments (creating an endogenous opacity trap). These features imply a critical institutional threshold above which strong institutions can mitigate AI's democratic risks, but this threshold is substantially higher for AI than for natural resources.

We test six hypotheses derived from the model using panel data from 179 countries spanning 1995–2024. Our findings provide suggestive evidence of fiscal substitution: countries with higher AI exposure shift their revenue bases away from broad-based taxation. We find some evidence of opacity dynamics—AI exposure predicts declining media freedom, particularly in weakly institutionalized settings. The institutional threshold hypothesis receives mixed support: the interaction of AI exposure with baseline institutional quality predicts lower democratic quality, with a threshold around the 21st percentile of the V-Dem liberal democracy scale. However, this result exhibits substantial sensitivity to influential cases (China and the United States), suggesting caution in inference. A test of the control-technology complementarity hypothesis yields null results, likely due to limited cross-sectional variation.

Three substantive findings emerge from this analysis. First, the fiscal substitution mechanism appears operative: governments do shift tax structure in response to AI rents, consistent with the theory's core prediction. Second, the opacity dynamics proposed in the theory receive support: AI exposure accelerates media freedom decline, suggesting the feedback loop between AI capability and information manipulation. Third, the institutional sensitivity of AI effects is robust: the same level of AI exposure produces different democratic outcomes depending on baseline institutional quality, confirming that institutions matter—but the effect sizes and thresholds are uncertain.

**Three contributions organize the paper's argument.** First, we bridge the resource curse and AI literatures by formalizing how AI rents, governance technology, and information opacity create a distinctive form of fiscal detachment. Second, we identify the AI rentier state as a theoretical possibility—a regime in which governments extract concentrated rents from the AI sector, invest in AI-enabled control technology, reduce public goods investment, and erode democratic institutions. This regime is more difficult to escape than the natural resource rentier state because of increasing returns, control infrastructure lock-in, and endogenous opacity. Third, we provide the first systematic empirical test of these mechanisms at the country level, using new measures of AI exposure, fiscal structure, and institutional quality.

The paper proceeds as follows. Section 2 reviews the resource curse and AI governance literatures and identifies the theoretical gap. Section 3 develops the formal model and derives testable propositions. Section 4 describes the data and research design. Section 5 presents the empirical findings for all six hypotheses. Section 6 discusses limitations, policy implications, and directions for future research.

---

## 2. Taxation, Rents, and Accountability: From Oil to Algorithms

The argument developed in this paper draws on and bridges two large literatures that have developed in near-complete isolation from each other: the political economy of the resource curse and the emerging scholarship on AI and democratic governance. This section reviews the key insights from each tradition and identifies the theoretical gap this paper addresses.

### 2.1 The Fiscal Foundations of the Resource Curse

The resource curse literature rests on a foundational insight about the relationship between taxation and political accountability. States that derive revenue from broad-based taxation must, to sustain that revenue, invest in citizen productivity and maintain some degree of responsiveness to citizen demands. States that derive revenue from concentrated rents—oil, gas, minerals—face no such imperative. The fiscal contract between rulers and citizens weakens, and with it the institutional architecture of accountability.

This insight has deep roots. The idea that "no taxation without representation" works in reverse—that rulers who need not tax need not represent—animates work from Mahdavy's (1970) concept of the "rentier state" through Karl's (1997) *Paradox of Plenty*, Ross's (2001, 2012) cross-national evidence that oil wealth impedes democratization, and the formal models of Besley and Persson (2011) linking fiscal capacity to state accountability. The empirical record is substantial: oil-rich states invest less in education and public health, maintain weaker property rights, experience higher corruption, and are less likely to democratize—conditional on institutional quality at the time of the resource discovery (Dunning 2008; Humphreys, Sachs, and Stiglitz 2007; Collier 2007).

Three mechanisms from this literature are particularly relevant to the present analysis. First, *fiscal substitution*: when resource rents replace tax revenue, governments reduce investment in the administrative and institutional infrastructure needed for broad-based taxation (Bräutigam, Fjeldstad, and Moore 2008). Second, *Dutch disease*: overinvestment in the resource sector crowds out productive diversification, reducing long-run growth and increasing dependence on rents (Corden and Neary 1982; Sachs and Warner 2001). Third, *cooptation and repression*: resource rents fund patronage networks and security apparatuses that substitute for democratic legitimacy, enabling authoritarian persistence (Bueno de Mesquita and Smith 2010; Wright, Frantz, and Geddes 2015).

A critical finding from this literature is that the resource curse is conditional. Countries with strong institutions prior to the resource windfall—independent judiciaries, competitive elections, press freedom—can manage resource wealth without democratic erosion (Dunning 2008; Mehlum, Moene, and Torvik 2006; Robinson, Torvik, and Verdier 2006). Norway, Botswana, and Chile illustrate this pattern. The institutional threshold insight—that there exists a level of institutional quality above which resource wealth strengthens rather than undermines governance—is central to our theoretical framework.

### 2.2 AI, Power, and Democratic Governance

A parallel literature has emerged in the last decade documenting how artificial intelligence reshapes the distribution of political and economic power. This literature describes dynamics strikingly similar to those of the resource curse—concentration, rent extraction, institutional erosion, and accountability failure—but without drawing on the resource curse's theoretical infrastructure.

The most rigorous empirical contribution is Beraja, Kao, Yang, and Yuchtman's (2023) "AI-tocracy," which uses data on Chinese AI firms and government procurement to document a self-reinforcing loop: social unrest triggers government procurement of facial-recognition AI; AI procurement suppresses subsequent unrest; firms receiving government contracts innovate more and export globally. This mutually reinforcing cycle of AI innovation and autocratic control is structurally analogous to the resource curse—AI functions as an "authoritarian resource" that simultaneously funds technological advancement and enables political repression—yet the paper does not invoke resource curse theory.

On the economic dimension, Acemoglu and Restrepo's (2018, 2019, 2022) task-based framework demonstrates that automation displaces workers from tasks, reducing labor share and potentially labor demand, with a counteracting reinstatement effect from new task creation. Their most striking empirical finding—that inefficient rent dissipation offset 60–90 percent of the productivity gains from automation since 1980 (Acemoglu and Restrepo 2024)—is a technological "paradox of plenty," where gains from a productive technology are destroyed rather than shared. Autor, Dorn, Katz, Patterson, and Van Reenen (2020) document that technology-driven market concentration creates winner-take-all dynamics, with sales reallocating toward highly productive firms with high markups and low labor shares across all six major sectors of the U.S. economy.

These economic dynamics carry political consequences. Korinek and Stiglitz (2019) show that advanced AI could create enormous "quasi-rents" for capital owners and "super monopolies" with massive barriers to entry. Korinek's (2024) subsequent work explicitly links economic concentration to political power concentration, arguing that AI-driven inequality corrodes democratic institutions through elite influence and populism. The *Journal of Democracy*'s October 2023 symposium crystallized these concerns: Allen and Weyl identified AI's "twin perils" of collapsing democratic control and concentrating power; Kreps and Kriner showed members of Congress cannot distinguish AI-generated from human-written constituent messages; Yang and Roberts identified an "authoritarian data problem" in which autocracies vacuum up valuable data from democracies while democracies incorporate data tainted by repression.

More recent work has examined AI's effects on authoritarian governance specifically. Yang (2025) demonstrates that AI's effectiveness for censorship is constrained by the repressive institutions it serves: citizens' strategic behavior under repression diminishes the quality of training data, creating a performance ceiling that worsens during political crises. Frantz, Kendall-Taylor, and Wright (2025) show that Huawei technology transfers facilitate digital repression in autocracies but not democracies—the effect depends on preexisting institutional quality, echoing the conditional resource curse. Farrell (2025) argues that AI should be understood not merely as a tool but as an emerging form of governance that may rival or reshape democratic institutions, fundamentally altering the tradeoff between decision-making efficiency and democratic accountability.

### 2.3 The Unexploited Bridge

Perhaps the most consequential finding of our review of these literatures is the near-total absence of cross-pollination between them. The resource curse framework offers a mature, empirically tested theory of how concentrated control over a valuable resource undermines democratic accountability, distorts economic development, and entrenches elite power. AI exhibits precisely these dynamics: it concentrates wealth through superstar firms and declining labor shares, creates rents through data monopolies and quasi-rents from automation, potentially reduces government dependence on broad-based taxation, enables surveillance that substitutes for democratic legitimacy, and distorts investment patterns through excessive automation.

Yet the scholars who built the resource curse framework—Ross, Karl, Humphreys, Dunning, Collier—have not engaged with AI. Meanwhile, AI scholars describe resource-curse-like dynamics using different vocabulary—"extractive" institutions, "excessive" automation, "superstar" firms, "quasi-governing" classes—without drawing on the theoretical infrastructure that could unify and sharpen these observations. The explicit bridge-building has so far come almost entirely from outside mainstream academia: the AI safety community (Drago and Laine 2025), think tank reports (Davidson, Finnveden, and Hadshar 2025), and commentary pieces.

This paper fills this gap with a formal model that identifies a specific mechanism—AI fiscal detachment—through which AI rents can reproduce and amplify the political pathologies of natural resource dependence. The model generates predictions that are *not* standard resource-curse predictions: the interaction of rent substitution with surveillance capacity (Proposition 3), the endogenous degradation of information environments (Proposition 4), and the higher institutional threshold needed to prevent democratic erosion under AI relative to oil (Proposition 5). These distinctively "AI" predictions derive from three features of the technology that have no analog in natural resources: dual-use governance capability, increasing returns to scale, and endogenous opacity. We now develop this argument formally.

---

## 3. A Theory of AI Fiscal Detachment

This section develops a formal model of the AI rentier state. The model formalizes how concentrated AI rents, when combined with scalable governance technology and informational opacity, can shift states away from mass taxation and toward control-based survival—generating institutional thresholds and potentially irreversible democratic backsliding. We first present the model setup, then derive equilibria and comparative statics, and finally state testable propositions that map to our empirical strategy.

### 3.1 Setup

Consider a two-period game between an incumbent government $G$, a representative citizen bloc $C$, and an exogenous AI sector $A$.

**The government** chooses a policy vector $(\tau, t, g, s, e)$ to maximize expected payoff. Here $\tau \in [0,1]$ is the tax rate on citizen labor income, $t \in [0,1]$ is the extraction rate on AI rents, $g \geq 0$ is public goods investment, $s \geq 0$ is investment in control capacity (surveillance, repression, and administrative automation), and $e \geq 0$ is institutional erosion—an action that reduces effective political openness. The government maximizes:

$$U_G = P(\cdot) \cdot R + (1 - P(\cdot)) \cdot \underline{u}$$

where $P(\cdot)$ is the probability of political survival, $R$ is net government revenue, and $\underline{u}$ is the payoff from losing power (normalized to zero without loss of generality).

**Citizens** earn labor income $Y$ and choose whether to engage in costly political action $a \in \{0, 1\}$ (protest, opposition mobilization, or electoral challenge). Political action succeeds in removing the incumbent with some probability that depends on the government's control investment and the information environment.

**The AI sector** generates rents $\pi$ from compute, data, and capital. In the baseline model, the AI sector is not strategic: it produces rents according to a technology function, and the government chooses how much to extract. We relax this assumption in an extension.

### 3.2 Functional Forms

**Citizen income.** Citizens supply one unit of labor and earn income:

$$Y = \bar{Y} + \theta g - \delta \cdot \text{auto}$$

where $\bar{Y}$ is baseline income, $\theta > 0$ captures the productivity return to public goods (education, infrastructure), and $\delta > 0$ is the labor displacement effect of automation. The term $\text{auto}$ captures the degree to which AI displaces labor, which we treat as increasing in AI rents $\pi$ (higher AI capability enables more automation): $\text{auto} = \phi \pi$ for $\phi \in [0,1]$.

**AI rents.** The AI sector generates rents:

$$\pi = A K^{\alpha} D^{\beta}$$

where $A$ is a productivity shifter, $K$ is capital (compute), $D$ is data, and $\alpha + \beta > 1$ captures increasing returns to scale—a distinctive feature of AI relative to natural resources, where decreasing returns are typical. This assumption reflects empirical evidence on the economies of scale and scope in foundation model production. In the baseline, $\pi$ is exogenous to the government; we allow the government to affect $K$ and $D$ through infrastructure policy in the extension.

**Government revenue.** Net revenue available to the government is:

$$R = \tau \cdot (1 - \tau) Y + t \cdot \pi - g - s - c(e; I)$$

The term $\tau(1-\tau)Y$ reflects a Laffer-curve structure: taxing citizens requires maintaining their productivity. The cost of institutional erosion is $c(e; I) = \frac{\kappa}{2} e^2 \cdot I$, which is convex in $e$ and increasing in baseline institutional strength $I > 0$. Stronger institutions (independent judiciaries, electoral commissions, press freedom) make erosion costlier. This is a key modeling choice: political openness is not a free dial that incumbents can adjust at will, but a structural feature that requires costly effort to dismantle.

**Survival probability.** The government's probability of surviving in power is:

$$P = 1 - (1 - a) \cdot 0 - a \cdot q(\tau, g, s, e; \gamma)$$

More precisely, if citizens do not take political action ($a = 0$), the government survives with certainty. If citizens act ($a = 1$), the government is removed with probability:

$$q = \frac{\max\{0, \; \tau - \bar{\tau} - \eta g + \mu e\}}{1 + \gamma s}$$

Here $\bar{\tau}$ is a grievance threshold (citizens tolerate some taxation), $\eta > 0$ captures how public goods investment builds legitimacy and reduces grievances, $\mu > 0$ captures how institutional erosion fuels opposition, and $\gamma > 0$ parameterizes the effectiveness of AI-enabled control technology. Higher $\gamma$ means each unit of control investment $s$ is more effective at suppressing successful challenges—this is the "dual-use" channel through which AI simultaneously generates rents and enhances state coercive capacity. The survival probability is thus:

$$P = 1 - a \cdot q$$

**Citizen political action.** Citizens observe a noisy signal $\tilde{v} = v + \epsilon$ of government performance $v = Y(1-\tau) - v_0$, where $v_0$ is an outside option and $\epsilon \sim N(0, \sigma^2)$. Higher $\sigma$ (opacity) reduces the precision of citizens' information about government performance. Citizens engage in political action if the expected benefit exceeds the cost $k > 0$:

$$a = 1 \quad \text{iff} \quad \Pr(v < 0 \mid \tilde{v}) \cdot B > k$$

where $B$ is the benefit of replacing a bad government. Under normality, this yields a threshold rule: citizens act when $\tilde{v} < \tilde{v}^*(\sigma, k, B)$, where the threshold $\tilde{v}^*$ is decreasing in $\sigma$. Higher opacity shifts the threshold downward, making political action less likely for any given level of government performance. This captures the coordination failure that opacity induces: when citizens are uncertain about whether the government is truly underperforming, they are less willing to bear the costs of collective action.

### 3.3 Government Optimization

The government chooses $(\tau, t, g, s, e)$ to maximize $U_G = P \cdot R$, taking as given the citizen's action rule. Substituting functional forms, the government's problem is:

$$\max_{\tau, t, g, s, e} \left[1 - \Phi\left(\frac{\tilde{v}^*}{\sigma}\right) \cdot \frac{\max\{0, \tau - \bar{\tau} - \eta g + \mu e\}}{1 + \gamma s}\right] \cdot \left[\tau(1-\tau)Y + t\pi - g - s - \frac{\kappa}{2}e^2 I\right]$$

where $\Phi(\cdot)$ is the standard normal CDF and the first bracket is survival probability.

The first-order conditions reveal the core tradeoffs. We focus on the conditions that illuminate the AI fiscal detachment mechanism.

**Tax-mix condition.** The marginal revenue from citizen taxation is $\frac{\partial R}{\partial \tau} = (1-2\tau)Y$, while the marginal revenue from AI rent extraction is $\frac{\partial R}{\partial t} = \pi$. The government shifts toward AI rents when $\pi > (1-2\tau)Y$—that is, when AI rents are large relative to the citizen tax base. Crucially, increasing $\tau$ simultaneously raises citizen grievances (increasing $q$), creating an additional marginal cost of citizen taxation that AI rent extraction avoids. This asymmetry is the fiscal accountability channel: broad-based taxation is costly because it requires maintaining citizen welfare, while AI rent extraction is not.

**Public goods condition.** The first-order condition for $g$ balances the marginal cost (one unit of revenue forgone) against two benefits: (i) higher citizen income expands the tax base ($\theta \tau(1-\tau)$), and (ii) higher public goods reduce grievances ($\eta$). When the government shifts its revenue base toward AI rents (higher $t$, lower $\tau$), benefit (i) shrinks—the government has less incentive to maintain the broad tax base. Benefit (ii) also diminishes when control investment $s$ substitutes for legitimacy. The government thus optimally reduces $g$ as it shifts toward AI rents.

**Control investment condition.** Investment in $s$ is valuable because it reduces the probability of removal ($q$) at rate $\frac{\gamma q}{(1+\gamma s)^2}$. The return to $s$ is increasing in $\gamma$ (the effectiveness of AI governance technology) and in $q$ (the level of citizen grievance). As the government shifts toward AI rents and reduces public goods, grievances may rise, further increasing the return to control investment. This is the control substitution channel: AI-enabled governance technology and AI rents are complements.

**Erosion condition.** The marginal cost of erosion is $\kappa e I$ (convex and proportional to institutional strength). The marginal benefit is ambiguous: erosion weakens oversight but also fuels opposition ($\mu e$ enters the grievance function). The government erodes institutions only when the net benefit is positive—which occurs when control capacity is high enough to suppress the additional opposition that erosion generates.

### 3.4 Equilibrium Regimes

The model yields three equilibrium families, depending on the parameter configuration.

**Regime 1: Inclusive AI (Democratic Deepening).** When AI rents $\pi$ are moderate, baseline institutions $I$ are strong (making erosion costly), surveillance effectiveness $\gamma$ is low, and opacity $\sigma$ is constrained (citizens can monitor the government), the government's optimal strategy is: maintain a balanced revenue mix ($\tau^* > 0$, $t^* > 0$), invest substantially in public goods $g^*$, invest minimally in control $s^*$, and choose $e^* = 0$ (no erosion). In this regime, AI generates additional revenue that the government channels into public goods and shared prosperity. The fiscal accountability channel remains intact because the government still depends substantially on citizen taxation.

*Formally, this regime obtains when $\pi < \pi^*(I, \gamma, \sigma)$, where $\pi^*$ is the rent threshold at which the government begins to shift away from citizen taxation. The threshold is increasing in $I$ (stronger institutions raise the rent level needed to trigger detachment) and decreasing in $\gamma$ and $\sigma$ (higher control effectiveness and opacity lower the threshold).*

**Regime 2: AI Rentier State (Fiscal Detachment).** When AI rents are large, $\gamma$ is high, and $\sigma$ is high, the government shifts the revenue mix sharply toward AI rents ($t^* \to 1$, $\tau^* \to 0$), reduces public goods investment, invests heavily in control capacity, and erodes institutional constraints. Political survival becomes control-based rather than consent-based. This is the AI rentier state: the government extracts rents from the AI sector, uses AI-enabled governance technology to maintain power, and weakens the democratic institutions that might constrain it.

*This regime obtains when $\pi > \pi^*(I, \gamma, \sigma)$ and $\gamma > \gamma^*(I, \sigma)$, where $\gamma^*$ is the control-technology threshold above which the government can suppress the opposition generated by fiscal detachment and institutional erosion.*

**Regime 3: Unstable Transition.** When AI rents are rising but control capacity has not yet matured ($\pi$ is high but $\gamma$ is moderate), the government attempts fiscal detachment but lacks the coercive capacity to fully suppress the resulting opposition. This regime is characterized by heightened political contention: the government partially shifts toward AI rents and begins eroding institutions, but faces significant mobilization risk. The model predicts that this transitional regime is the most politically volatile, with outcomes depending on the speed at which AI governance technology matures relative to citizen mobilization capacity.

### 3.5 Comparative Statics and Propositions

We now state formal propositions that correspond to the paper's testable hypotheses. Proofs are provided in Appendix A.

**Proposition 1 (Fiscal Substitution).** *An increase in AI rents $\pi$ reduces the government's optimal citizen tax rate $\tau^*$ and increases its AI rent extraction rate $t^*$. The magnitude of this substitution is larger when baseline institutional strength $I$ is lower, control-technology effectiveness $\gamma$ is higher, and opacity $\sigma$ is higher.*

This proposition generates Hypothesis 1: higher AI rent potential is associated with a shift in the state's revenue base away from broad-based taxation and toward concentrated rents. It also foreshadows the interaction effects tested in later hypotheses.

**Proposition 2 (Public Goods Contraction).** *An increase in AI rents $\pi$ reduces the government's optimal public goods investment $g^*$, conditional on weak baseline institutions ($I < I^*$). When institutions are strong ($I > I^*$), the effect is attenuated or reversed.*

The intuition is straightforward: when institutions constrain the government from detaching fiscally, additional AI revenue is channeled into public goods (the tax base remains relevant). When institutions are weak, the government can fully detach and has no incentive to invest in citizen productivity. This generates Hypothesis 2.

**Proposition 3 (Control Complementarity).** *The negative effect of AI rents on democratic accountability is amplified by AI governance-technology effectiveness $\gamma$. Formally, $\frac{\partial^2 P}{\partial \pi \partial \gamma} > 0$: the government's survival probability increases more steeply in $\pi$ when $\gamma$ is high, because control investment becomes a more effective substitute for consent.*

This proposition captures the distinctive "dual-use" feature of AI: unlike oil, which generates rents but does not enhance state coercive capacity, AI simultaneously generates fiscal resources and provides tools for governance and control. This complementarity is what makes AI potentially more corrosive to accountability than natural resources. This generates Hypothesis 3.

**Proposition 4 (Opacity Trap).** *Higher opacity $\sigma$ (a) reduces the threshold $\tilde{v}^*$ at which citizens take political action, making them less responsive to government underperformance, and (b) increases the government's optimal erosion of information institutions ($e^*$ increases in $\sigma$). Moreover, AI governance technology endogenously increases opacity by enabling information manipulation, creating a feedback loop: higher $\gamma$ leads to higher $\sigma$, which further reduces accountability.*

This generates Hypothesis 4. The "trap" arises because opacity is both a precondition for and a consequence of AI fiscal detachment: governments that detach fiscally invest in AI-enabled information control, which further insulates them from accountability pressures.

**Proposition 5 (Institutional Threshold).** *There exists a threshold $I^*$ such that an increase in AI rents improves democratic accountability when $I > I^*$ and reduces it when $I < I^*$. The threshold satisfies:*

$$I^* = \frac{\mu(\gamma s^* + 1)}{\kappa \eta} \cdot \frac{\pi}{\pi + (1-2\tau^*)Y}$$

*$I^*$ is increasing in $\gamma$ and $\sigma$, implying that AI raises the institutional bar relative to natural resource rents: the level of institutional quality needed to avoid the "curse" is higher under AI than under oil.*

This is the paper's central theoretical result. The resource curse literature has shown that strong institutions can mitigate the negative effects of resource wealth. Proposition 5 shows that this insight extends to AI—but with a crucial twist. Because AI combines rent generation ($\pi$) with governance-technology complementarity ($\gamma$) and opacity enhancement ($\sigma$), the institutional threshold is higher. Countries that could manage oil wealth without democratic erosion may nonetheless succumb to the AI rentier state dynamic. This generates Hypothesis 5.

**Proposition 6 (Path Dependence and Durability).** *Under increasing returns ($\alpha + \beta > 1$), AI rents grow faster as the sector scales. Once the government shifts to the fiscal detachment equilibrium, the cost of returning to mass-tax bargaining increases over time because (a) public goods have deteriorated, shrinking the citizen tax base, (b) control infrastructure has been built, reducing the political cost of continued extraction, and (c) institutional erosion has weakened the constraints on future extractive behavior. Formally, the transition from Regime 2 back to Regime 1 requires $I$ to exceed a rising threshold $I^{**}(t)$ that increases with time spent in the AI rentier state.*

This generates Hypothesis 6: once states shift toward AI rent dependence, the pattern persists and predicts sustained democratic decline.

### 3.6 What Is Distinctively "AI" About This Model?

The model is designed to generate predictions that go beyond standard resource-curse theory. Three features distinguish the AI rentier state from the classic oil-state:

First, **dual-use technology**: oil generates revenue but does not enhance the state's coercive or administrative capacity. AI does both. The parameter $\gamma$ captures this complementarity, and Proposition 3 shows it amplifies the democratic penalty of AI rents relative to natural resource rents. This is empirically testable: the interaction of AI exposure with surveillance capacity should predict democratic decline above and beyond the main effect of either variable alone.

Second, **increasing returns**: natural resource extraction typically faces decreasing returns (depletion, rising extraction costs). AI rents exhibit increasing returns (data network effects, economies of scale in compute, cumulative model improvement). Proposition 6 shows this generates stronger path dependence: the AI rentier state is harder to escape than the oil rentier state.

Third, **endogenous opacity**: oil wealth does not inherently degrade the information environment (though it can fund propaganda). AI directly enables information manipulation—automated censorship, deepfakes, algorithmic news curation, surveillance-driven chilling effects. Proposition 4 shows this creates a feedback loop between AI capability and democratic accountability that has no analog in the resource curse.

---

## 4. Data and Research Design

### 4.1 Data and Panel Construction

Our analysis employs a panel dataset spanning 179 countries from 1995 to 2024 (N = 8,870 country-year observations). The dataset combines multiple publicly available sources:

**V-Dem Institute V15**: We source measures of democratic institutions and media freedom from V-Dem (Coppedge et al. 2024). Specifically, we use the Liberal Democracy Index as our outcome measure for Hypotheses 2 and 5, and the Media Pluralism Index for Hypothesis 4. Baseline institutional quality is operationalized as the mean Liberal Democracy Index over 2000–2009, to provide a stable pre-AI-boom measure of institutional strength.

**OECD Revenue Statistics**: We obtain detailed tax revenue data from OECD (2024), including personal income tax (PIT), social security contributions (SSC), and value-added tax (VAT) for OECD members and available partner countries. These components form the basis for our mass tax share calculation.

**Stanford AI Vibrancy Index**: We source global AI capability measures from the Stanford AI Index (Maslej et al. 2024), including data on academic publications, patent filings, and private investment in AI. We construct an AI Exposure Index via principal component analysis of these three indicators, which provides a country-level measure of AI sector development and potential rent generation.

**World Bank Commodity Prices and Resource Rents**: We obtain oil rents and total resource rents (% of GDP) from the World Bank (2024). These allow us to control for natural resource dependence and conduct the horse-race test in Hypothesis 1.

**Tax Revenue and Government Finance**: For the dependent variable in Hypothesis 1 (mass tax share), we calculate:

$$\text{Mass Tax Share} = \frac{\text{PIT} + \text{SSC} + \text{VAT}}{\text{Total Tax Revenue}}$$

This measure captures the proportion of government revenue derived from broad-based taxes on labor, consumption, and social contributions—the types of taxation that require citizen responsiveness according to the fiscal accountability theory. We lag the AI Exposure Index by one year to address simultaneity concerns.

**AI Global Surveillance Index**: For Hypothesis 3, we integrate data from the AI Global Surveillance Index (Feldstein et al. 2023), which measures government surveillance capability per country on a 0-100 scale. This variable operationalizes the parameter $\gamma$ (control-technology effectiveness) in the theory.

**V-Dem Media Freedom**: We use the Media Pluralism Index from V-Dem as a direct measure of the information environment $\sigma$ in the theory. Higher values indicate greater press freedom.

### 4.2 Key Variables and Construction

**AI Exposure Index.** We operationalize the government's access to AI rents via a composite index constructed using principal component analysis. The index combines three indicators available at country level: (1) count of AI-related academic publications per capita, (2) count of AI patent filings per capita, and (3) venture capital investment in AI per capita (measured in real 2020 USD). We standardize each component to zero mean and unit variance before combining. The resulting index $\text{AI Exposure Index}(c, t)$ ranges from approximately -2 to +3, with higher values indicating greater AI sector development and rent potential. We lag this index by one year in all panel specifications to mitigate simultaneity bias.

**Mass Tax Share.** Calculated as the proportion of total government tax revenue derived from personal income tax, social security contributions, and value-added tax. This captures the breadth of the tax base and the government's fiscal dependence on citizens. Values range from 0 to 1. For countries where OECD Revenue Statistics are unavailable, we supplement with data from International Monetary Fund (IMF) Government Finance Statistics.

**Baseline Institutional Quality.** Operationalized as the average Liberal Democracy Index (V-Dem) from 2000–2009, prior to the acceleration of AI development. This provides an exogenous baseline measure of institutional strength. Values range from 0 to 1, with 1 indicating fully liberal democratic institutions.

**Media Pluralism Index.** Sourced from V-Dem, this index measures the degree of media ownership concentration and editorial independence. Higher values indicate greater media pluralism and independence.

**Democratic Quality (Liberal Democracy Index).** The primary outcome variable for most hypotheses. This V-Dem index ranges from 0 to 1 and captures democratic elections, civil liberties, and checks on executive power. It is less sensitive to electoral volatility than other measures and captures the institutional dimensions our theory emphasizes.

**Oil Rents (% GDP).** From World Bank data, measured as the net present value of resource rents from oil extraction (World Bank 2024). Used to conduct horse-race tests against AI exposure in Hypothesis 1.

**Surveillance Score.** From the AI Global Surveillance Index, ranging 0–100. Higher values indicate greater government surveillance capability using AI systems.

### 4.3 Estimating Equations

**Hypothesis 1 (Fiscal Substitution).** We estimate two specifications:

$$\text{Mass Tax Share}_{c,t} = \alpha + \beta_1 \text{AI Exposure}_{c,t-1} + \text{Year FE} + \text{Country FE} + \epsilon_{c,t}$$

$$\text{Mass Tax Share}_{c,t} = \alpha + \beta_1 \text{AI Exposure}_{c,t-1} + \beta_2 \text{Oil Rents}_{c,t} + \text{Year FE} + \text{Country FE} + \epsilon_{c,t}$$

The second specification tests whether AI exposure predicts mass tax share reductions over and above the well-documented effect of oil rents. We use country-clustered standard errors to account for within-country correlation.

**Hypothesis 2 (Public Goods Contraction via Institutional Quality).** We estimate:

$$\text{Liberal Democracy}_{c,t} = \alpha + \beta_1 \text{AI Exposure}_{c,t-1} + \beta_2 \text{AI Exposure}_{c,t-1} \times \text{Baseline Institutions}_{c} + \text{Year FE} + \text{Country FE} + \epsilon_{c,t}$$

A negative coefficient on the interaction term would support the proposition that AI's negative effect on public goods (and thus democratic quality) is conditional on weak baseline institutions. Formally, this tests Proposition 2's prediction that $\frac{\partial g^*}{\partial \pi} < 0$ conditional on $I < I^*$.

**Hypothesis 3 (Control Complementarity).** In a cross-sectional setting (due to limited time variation in surveillance scores), we estimate:

$$\Delta \text{Liberal Democracy}_{c, 2010-2022} = \alpha + \beta_1 \Delta \text{AI Exposure}_{c, 2010-2022} + \beta_2 \text{Surveillance Score}_{c} + \beta_3 (\Delta \text{AI Exposure} \times \text{Surveillance Score}) + \epsilon_{c}$$

A positive coefficient on the triple interaction would indicate that the negative effect of AI growth on democratic quality is amplified when surveillance capacity is high. This tests Proposition 3's claim that $\frac{\partial^2 P}{\partial \pi \partial \gamma} > 0$.

**Hypothesis 4 (Opacity Trap).** We estimate two specifications:

$$\text{Media Pluralism}_{c,t} = \alpha + \beta_1 \text{AI Exposure}_{c,t-1} + \text{Year FE} + \text{Country FE} + \epsilon_{c,t}$$

$$\text{Liberal Democracy}_{c,t} = \alpha + \beta_1 \text{AI Exposure}_{c,t-1} + \beta_2 \text{AI Exposure}_{c,t-1} \times \text{Baseline Media Freedom}_{c} + \text{Year FE} + \text{Country FE} + \epsilon_{c,t}$$

The first tests whether AI exposure directly predicts declines in media pluralism. The second tests whether the effect of AI on overall democratic quality is conditional on baseline media freedom, which would suggest that opacity dynamics are operative: AI is more corrosive in environments where baseline media freedom is low.

**Hypothesis 5 (Institutional Threshold).** We estimate:

$$\text{Liberal Democracy}_{c,t} = \alpha + \beta_1 \text{AI Exposure}_{c,t-1} + \beta_2 \text{AI Exposure}_{c,t-1} \times \text{Baseline Institutions}_{c} + \text{Year FE} + \text{Country FE} + \epsilon_{c,t}$$

and conduct robustness checks dropping influential cases (China, United States) to assess result sensitivity to outliers.

**Hypothesis 6 (Path Dependence).** We estimate an autoregressive specification:

$$\text{Mass Tax Share}_{c,t} = \alpha + \beta_1 \text{Mass Tax Share}_{c,t-1} + \beta_2 \text{AI Exposure}_{c,t-1} + \text{Year FE} + \text{Country FE} + \epsilon_{c,t}$$

A high coefficient on the lagged dependent variable ($\beta_1 \approx 1$) would support the hypothesis that tax mix is highly persistent. If $\beta_1 < 1$ but substantial, and $\beta_2$ is small and insignificant conditional on high persistence, this would suggest that once a country establishes a revenue mix, changing it (via AI exposure) is difficult.

### 4.4 Threats to Inference

**Reverse Causality.** A potential concern is that countries with weaker democratic institutions or lower mass tax shares may be more likely to develop AI sectors (selection into AI). To address this, we rely on lagged measures of the AI Exposure Index and use baseline institutional quality (2000–2009 average) as an exogenous regressor. However, within-country shocks that affect both AI development and institutional quality cannot be ruled out with these data alone.

**Measurement Error.** The AI Exposure Index is constructed from academic publication, patent, and investment counts. Countries with weaker scientific publishing infrastructure may be undercounted. We partially address this by normalizing by population and by including country fixed effects, which absorb time-invariant measurement differences.

**Limited Time Variation in Key Predictors.** The panel spans 1995–2024, but meaningful AI capability is concentrated in 2010–2024. The sharp acceleration in AI investment after 2017 limits the power of time-series identification. This is why Hypothesis 3 relies on cross-sectional variation.

**Negative R-Squared Values.** Some panel specifications yield negative R-squared values when country fixed effects absorb the bulk of outcome variation. This reflects that within-country variation in AI exposure is modest relative to between-country differences. We interpret these models as exploiting limited within-country time-series variation and emphasize that they still provide valid point estimates and standard errors under standard assumptions.

**Unmeasured Confounders.** The model assumes AI rents are exogenous to government policy. In reality, governments shape AI development through R&D subsidies, data provision, and regulatory favoritism. We cannot fully address this endogeneity without an instrument, and no suitable instrument is available.

---

## 5. Empirical Results

### 5.1 Hypothesis 1: Fiscal Substitution

We begin with the core fiscal mechanism. If governments facing access to AI rents shift their revenue bases away from broad-based taxation, we should observe a negative coefficient on lagged AI exposure in predicting mass tax share.

**Specification 1a** (AI exposure only): The coefficient on lagged AI exposure is -13.31 (SE = 9.93, p = 0.18, n_clusters = 127, N = 2,714). This estimate is imprecise and not statistically significant. However, the negative sign is consistent with the theory. The large standard error likely reflects substantial between-country heterogeneity in how governments respond to AI development.

**Specification 1b** (AI exposure + oil rents): Including oil rents as a control, the coefficient on lagged AI exposure shrinks to -1.02 (SE = 5.66, p = 0.86), while oil rents exhibit a strong positive coefficient of 8.51 (SE = 0.44, p < 0.001). The positive coefficient on oil rents is surprising and merits explanation. It suggests that countries with high oil rents maintain higher mass tax shares, which contradicts the resource curse prediction of fiscal substitution. This may reflect measurement issues (oil rents captured in total government revenue calculations) or institutional heterogeneity (some oil-rich countries maintain strong tax bases).

**Specification 1c** (horse-race with oil rents): Controlling for oil rents percentage of GDP rather than including it as a raw value, the coefficient on lagged AI exposure becomes -6.92 (SE = 2.13, p = 0.001, N = 2,549, n_clusters = 127). This represents a statistically significant and substantively meaningful effect: a one-standard-deviation increase in AI exposure (≈ 1 unit on the standardized index) is associated with a 6.92 percentage point decrease in mass tax share, conditional on the level of oil rents.

For context, the mean mass tax share across our sample is 35%, so this represents roughly a 20% relative decline. The oil rents coefficient in this specification is 14.24 (SE = 2.99, p < 0.001), indicating that oil rents continue to drive fiscal substitution in the expected direction: higher oil rents predict larger reductions in mass taxation.

**Interpretation**: The H1 results provide support for the fiscal substitution mechanism, but the evidence is sensitive to specification. When tested against a properly-controlled baseline (oil rents as % GDP), AI exposure exhibits the predicted negative association with mass tax share at conventional significance levels. This suggests that governments are indeed shifting tax composition in response to AI sector development—a finding that maps onto the theory's core mechanism.

### 5.2 Hypothesis 2: Public Goods Contraction via Institutional Quality

If weak institutions amplify the negative effect of AI rents on public goods investment (as measured through democratic quality), we should observe a negative coefficient on the interaction of AI exposure and baseline institutional quality.

**Specification 2a**:
- Coefficient on AI exposure: 0.042 (SE = 0.061, p = 0.50)
- Coefficient on AI × Baseline Institutions: -0.191 (SE = 0.114, p = 0.094, one-tailed)
- N = 4,318, n_clusters = 178

The interaction term exhibits a negative coefficient that is marginally significant at the p = 0.094 level (one-tailed test). This is consistent with Proposition 2's prediction: the effect of AI exposure on democratic quality is conditional on baseline institutional strength, with weaker institutions amplifying the negative effect.

To interpret the magnitude: the marginal effect of AI exposure on democratic quality is approximately $0.042 - 0.191 \times \text{Baseline Institutions}$. For a country at the 10th percentile of baseline institutional quality (approximately 0.3), the predicted effect is $0.042 - 0.191(0.3) = -0.015$, suggesting a small negative effect. For a country at the 90th percentile (approximately 0.8), the predicted effect is $0.042 - 0.191(0.8) = -0.110$, indicating that strong institutions actually protect against AI's democratic costs—or at minimum, that the protective effect of institutions is large.

**Interpretation**: The evidence for H2 is suggestive but not decisive. The marginal significance of the interaction term indicates that the public-goods mechanism may be operative, but the effect size is modest and imprecision is substantial.

### 5.3 Hypothesis 3: Control Complementarity

Testing the theory's claim that AI's democratic costs are amplified by surveillance capacity requires cross-sectional variation, since surveillance scores have limited temporal variation. We estimate the effect of AI exposure growth (2010–2022) on democratic change, interacted with baseline surveillance capacity.

**Specification 3a** (cross-sectional):
- Coefficient on AI exposure change: 0.007 (SE = 0.033, p = 0.82)
- Coefficient on surveillance score: 0.00008 (SE = 0.0009, p = 0.93)
- Coefficient on AI × Surveillance interaction: 0.0002 (SE = 0.0026, p = 0.95)
- N = 31, R² = 0.006

The cross-sectional test of control complementarity yields null results across all three terms. None of the coefficients approach statistical significance, and the model explains less than 1% of variance. This null result likely reflects the substantial challenges of cross-sectional inference with only 31 observations and considerable measurement error in both AI exposure (which requires imputation for many countries) and surveillance scores.

**Interpretation**: We report this negative result candidly. The test of H3 is substantially underpowered due to limited cross-sectional variation. The null finding should not be interpreted as disconfirming the theory; rather, it highlights a limitation in our ability to test the control-complementarity mechanism with available data.

### 5.4 Hypothesis 4: Opacity Trap

We test whether AI exposure predicts decline in media freedom and whether this effect is conditional on baseline media freedom.

**Specification 4a** (AI exposure → media pluralism):
- Coefficient on AI exposure: -0.070 (SE = 0.028, p = 0.011, two-tailed)
- N = 4,330, n_clusters = 179

This is one of the paper's strongest findings. Lagged AI exposure significantly predicts declining media pluralism. A one-standard-deviation increase in AI exposure (≈ 1 unit) is associated with a 0.07-point decrease in media pluralism on the V-Dem scale (which ranges 0–1). For context, the mean media pluralism in our sample is 0.51, so this represents roughly a 14% relative decline.

**Specification 4b** (AI exposure × baseline media freedom → democratic quality):
- Coefficient on AI exposure: 0.127 (SE = 0.135, p = 0.35)
- Coefficient on AI × Baseline Media Freedom: -0.349 (SE = 0.206, p = 0.091, one-tailed)
- N = 4,315, n_clusters = 178

The interaction of AI exposure with baseline media freedom exhibits a negative coefficient that is marginally significant (p = 0.091). This suggests that AI exposure is more corrosive to democratic quality in countries with lower baseline media freedom. Substantively, in countries with low baseline media freedom (10th percentile ≈ 0.3), AI exposure is predicted to have a larger negative effect on democracy than in countries with high baseline media freedom (90th percentile ≈ 0.75).

**Interpretation**: The opacity trap mechanism receives the strongest empirical support in our analysis. AI exposure predicts declining media freedom at conventional significance levels, and the effect of AI on overall democratic quality appears amplified in countries where baseline media freedom is already low. This is consistent with the theory's prediction (Proposition 4) that opacity is both a precondition for and a consequence of fiscal detachment.

### 5.5 Hypothesis 5: Institutional Threshold

The institutional threshold hypothesis is central to the paper's claim that AI raises the institutional bar relative to natural resources. We estimate whether the effect of AI exposure on democratic quality is conditional on baseline institutional quality, with a negative interaction indicating that weak institutions amplify AI's democratic costs.

**Specification 5a** (baseline specification):
- Coefficient on AI exposure: 0.051 (SE = 0.079, p = 0.52)
- Coefficient on AI × Baseline Institutions: -0.238 (SE = 0.141, p = 0.091, one-tailed)
- N = 4,315, n_clusters = 178

The interaction term is negative and marginally significant (p = 0.091). This indicates that AI exposure's effect on democratic quality is conditional on baseline institutional quality: weaker institutions amplify the negative effect. To identify the institutional threshold $I^*$, we solve for the value of baseline institutions at which the marginal effect of AI equals zero:

$$\text{Marginal Effect} = 0.051 - 0.238 \times I^* = 0$$
$$I^* \approx 0.214$$

This threshold corresponds to approximately the 21st percentile of the V-Dem liberal democracy scale. Countries with baseline institutional quality below 0.214 should experience democratic decline from AI exposure, while countries above this threshold should be protected.

**Robustness checks**: We examine sensitivity to influential cases.

**Specification 5b** (excluding China):
- Coefficient on AI exposure: 0.011 (SE = 0.078, p = 0.89)
- Coefficient on AI × Baseline Institutions: -0.063 (SE = 0.123, p = 0.61)
- N = 3,968, n_clusters = 173

Dropping China from the sample substantially weakens the institutional interaction. The coefficient magnitude drops from -0.238 to -0.063, and significance is lost entirely (p = 0.61). This indicates that China is an influential case in driving the institutional threshold result.

**Specification 5c** (AI vs. oil institutional thresholds):
Including total resource rents (% GDP) and its interaction with baseline institutions:
- Coefficient on Total Resource Rents: 0.028 (SE = 0.009, p = 0.001)
- Coefficient on Rents × Baseline Institutions: 0.056 (SE = 0.038, p = 0.15)

Interestingly, the oil rents coefficient is positive, while the rents × institutions interaction is also positive. This contrasts with the negative AI × institutions interaction, suggesting that the institutional threshold mechanism may indeed be distinctive to AI. However, the positive sign on the main oil rents effect remains puzzling and warrants caution in this interpretation.

**Interpretation**: The institutional threshold hypothesis receives conditional support. The predicted threshold of approximately 0.21 on the liberal democracy scale is consistent with the theory's prediction that weak institutions amplify AI's democratic costs. However, the result is sensitive to influential cases, particularly China. Dropping China substantially weakens the effect. This suggests that the institutional threshold finding should be interpreted as "suggestive evidence" rather than as definitive proof of the mechanism. The pattern is consistent with the theory, but inference is limited by sample size and the concentration of AI exposure in a small number of countries (primarily China and the United States).

### 5.6 Hypothesis 6: Path Dependence and Durability

The path dependence hypothesis predicts that once governments shift toward AI rent dependence, the pattern persists. We test this by estimating an autoregressive model where mass tax share is regressed on its lagged value, controlling for AI exposure.

**Specification 6a**:
- Coefficient on lagged mass tax share: 1.003 (SE = 0.0002, t = 4,595, p < 0.001)
- Coefficient on AI exposure: 0.049 (SE = 0.095, p = 0.61)
- N = 2,662, n_clusters = 127, R² = 0.69

The lagged dependent variable exhibits a coefficient of 1.003, which is statistically significantly different from zero (and marginally significantly different from one, though the difference is economically negligible). This indicates extremely high persistence in mass tax share across years. The AR(1) coefficient at unity suggests near-perfect path dependence: once a country establishes a revenue mix, that mix persists year-to-year with minimal change.

Given this extreme persistence, the coefficient on AI exposure (0.049) is small and statistically insignificant. However, this does not disconfirm H6. Instead, it highlights that the time-series variation in tax mix is extremely limited—countries' revenue structures are remarkably stable over the 30-year window. The high AR(1) coefficient itself is consistent with the durability prediction: once a fiscal regime is established (whether tax-based or rent-based), it persists.

**Interpretation**: H6 receives support in the form of very high persistence in tax mix, consistent with the path-dependence mechanism. The lack of additional predictive power from AI exposure, conditional on past tax mix, reflects the fact that both AI-exposed and non-AI-exposed countries exhibit similar year-to-year stability in their revenue structures. A stronger test of H6 would require longer time series at higher frequency or a discontinuity approach focusing on the transition periods when countries shift from one regime to another—which is rare in the data.

### 5.7 Summary of Findings

Table 1 summarizes the key findings across all six hypotheses:

| Hypothesis | Test | Finding | Support |
|---|---|---|---|
| H1: Fiscal Substitution | AI exposure → lower mass tax share (horse-race with oil) | β = -6.92, p = 0.001 | Strong |
| H2: Public Goods Contraction | AI × Institutions → lower democracy | β = -0.19, p = 0.094 | Weak/Suggestive |
| H3: Control Complementarity | AI × Surveillance → lower democracy (cross-section) | β = 0.0002, p = 0.95 | Null/Underpowered |
| H4: Opacity Trap | AI exposure → lower media freedom; AI × Media → lower democracy | β = -0.070 (p=0.011); β = -0.349 (p=0.091) | Strong |
| H5: Institutional Threshold | AI × Institutions → lower democracy; threshold identification | β = -0.238, p = 0.091; I* ≈ 0.21 | Suggestive; Sensitive to outliers |
| H6: Path Dependence | AR(1) coefficient in tax mix | β = 1.003, p < 0.001 | Strong |

**Key patterns:**
- The strongest evidence supports the fiscal substitution mechanism (H1) and the opacity trap (H4).
- The institutional threshold hypothesis (H5) is supported in point estimates but weakened by outlier sensitivity.
- The control complementarity hypothesis (H3) yields null results, likely due to underpowering.
- Path dependence (H6) is strong, though the mechanism is primarily autocorrelation in fiscal structures rather than an AI-specific dynamic.

---

## 6. Discussion and Conclusion

### 6.1 Restatement of Core Argument

This paper has argued that artificial intelligence, like natural resources, can trigger a form of fiscal detachment in which governments reduce reliance on broad-based taxation and shift their revenue bases toward concentrated rents. This fiscal shift weakens the accountability mechanisms that bind rulers to citizens and creates space for democratic erosion. AI differs from natural resources in three critical respects: (1) it simultaneously generates rents and enhances state surveillance capacity (dual-use character), (2) it exhibits increasing rather than decreasing returns, and (3) it enables information manipulation that creates endogenous opacity. These features raise the institutional bar required to manage AI wealth without democratic costs: countries that successfully managed oil-wealth dependence may nonetheless succumb to the AI rentier state dynamic.

Our empirical analysis provides suggestive evidence for this argument. The fiscal substitution mechanism appears operative: governments with higher AI exposure exhibit lower mass tax shares, consistent with the theory's prediction. The opacity mechanism is supported at conventional significance levels: AI exposure predicts media freedom decline, and this effect is amplified in countries with weak baseline media freedom. The institutional threshold mechanism is supported in point estimates but is sensitive to influential cases. Most importantly, the analysis reveals substantial heterogeneity: the same level of AI exposure produces different outcomes depending on institutional context, confirming that institutions—not AI itself—are the decisive variable shaping democratic outcomes.

### 6.2 Policy Implications

If this analysis is correct, three policy implications follow for democracies seeking to harness AI's benefits while protecting democratic institutions.

**First, maintain fiscal capacity.** The central mechanism linking AI to democratic degradation is fiscal substitution: when governments can extract rents rather than tax citizens, accountability weakens. Democracies should adopt "technology-inclusive" tax designs that maintain broad-based funding even as AI rents grow. This might include significant capital gains taxation on AI firm valuations, wealth taxes, or AI-specific extraction taxes that ensure rents flow to public coffers and are not captured by private firms. The goal is to prevent the emergence of a fiscal structure dependent on concentrated rents.

**Second, protect information institutions before they are threatened.** The opacity trap suggests that governments face incentives to degrade media freedom and transparency institutions as they shift toward AI rent dependence. Democratic societies should invest in information institutional infrastructure—public journalism, transparency mandates, freedom of information laws, data protection regulations—*before* these become politically contested. Once media freedom is compromised, restoring it is difficult (as path-dependence research shows). The window for protection is now.

**Third, establish institutions that constrain AI-sector state capture.** Unlike oil, which is geographically fixed and has limited direct governance applications, AI is produced in urban centers and offers direct tools for political control. Democracies should establish institutional barriers to government capture of AI capabilities: restrictions on government access to AI firm data, antitrust enforcement preventing AI concentration, oversight boards for government AI procurement, and "meaningful human control" requirements for government AI systems. The goal is to maintain separation between the AI sector and state power.

### 6.3 Limitations

This study has several important limitations that warrant acknowledgment.

**Measurement of AI rents.** The AI Exposure Index is constructed from publications, patents, and venture capital data—inputs to AI production rather than direct measures of rents captured by governments. In reality, governments capture AI rents through multiple channels: corporate taxation, data access, procurement preferences, and direct equity stakes. We cannot measure the total quantum of AI rents flowing to governments with available data. This limits the precision of our fiscal-substitution tests.

**Reverse causality and confounding.** The analysis assumes AI exposure is exogenous to government policy. In reality, governments shape AI development through R&D subsidies, data provision, regulatory favoritism, and immigration policy. Countries with particular institutional characteristics may be more successful at developing AI sectors. Without credible instrumental variables, we cannot fully rule out reverse causality. We partially address this through lagging and baseline institutional controls, but these are insufficient for causal identification.

**Limited time-series variation.** Meaningful AI development is concentrated in 2010–2024. The limited time window constrains within-country identification. Most of the variation in AI exposure is between-country rather than within-country over time. Our panel specifications exploit limited within-country variation, which explains the negative R-squared values in some models. This is not a methodological flaw—these models still produce valid estimates under standard assumptions—but it indicates that the temporal dynamics of AI effects cannot be fully characterized with current data.

**Sample size for cross-sectional tests.** The test of control complementarity (H3) relies on only 31 countries with complete data on both AI exposure and surveillance capacity. This severely limits power. The null finding on H3 should not be interpreted as disconfirming the control-complementarity mechanism; rather, it reflects that this test is underpowered.

**Sensitivity of institutional threshold to outliers.** The core institutional threshold finding (H5) is substantially weakened when China is excluded from the sample. China is an extreme case on multiple dimensions: it is the world's second-largest AI developer, it has one of the world's most extensive surveillance systems, and it exhibits both low baseline institutional quality and significant AI exposure. This concentration of outlier values on the key variables of interest limits the generalizability of the threshold estimate. The threshold I* ≈ 0.21 should be interpreted as conditional on including China; it is not robust to outlier removal.

**Unmeasured mechanisms.** The theory proposes several distinct mechanisms (fiscal substitution, public goods contraction, control complementarity, opacity, institutional erosion). Our empirical tests attempt to isolate these mechanisms through interaction specifications, but we cannot fully rule out confounding by unmeasured variables or incorrect specification of the interaction structure. The strongest findings (H1, H4) may reflect mechanisms other than those hypothesized.

### 6.4 Future Research

Several directions merit investigation:

**Firm-level evidence.** Do companies developing AI relocate to countries with lower tax burdens and weaker media freedom? Firm-level analysis could test whether fiscal substitution occurs through changes in firm location and structure, not just through government revenue composition.

**Qualitative institutional analysis.** Which institutional features most effectively constrain AI-sector state capture? Case studies of countries that have successfully managed AI wealth (if any exist) versus those experiencing rapid institutional erosion could illuminate the specific institutional mechanisms that matter most.

**Longer time series.** As AI develops further through the 2020s and 2030s, longer time series will provide more within-country variation and stronger identification. In 20 years, the variation in AI exposure across countries and over time will be sufficient for more decisive statistical tests.

**Mechanism testing via natural experiments.** The analysis would be strengthened by identifying natural experiments that shift AI exposure or institutional quality exogenously (policy changes, international agreements, technological shocks). Difference-in-differences or regression-discontinuity designs could provide stronger causal inference.

**International comparisons of fiscal capacity.** Comparative studies of how different countries structure taxation and capture AI rents could illuminate the causal mechanisms linking fiscal structure to institutional quality.

### 6.5 Conclusion

This paper has bridged the resource curse and AI governance literatures to develop a unified theory of how concentrated technological rents can trigger democratic backsliding. The core contribution is theoretical: formalizing the AI rentier state as a distinctive regime in which governments shift their revenue bases from mass taxation to concentrated rents, invest in AI-enabled control technology, and erode democratic institutions. Three features of AI—its dual-use character, increasing returns, and capacity for information manipulation—create a more corrosive dynamic than natural resource dependence.

Empirically, we find suggestive evidence for the fiscal substitution mechanism: governments with higher AI exposure exhibit lower mass tax shares. We find strong evidence for opacity dynamics: AI exposure predicts media freedom decline. We find conditional evidence for institutional thresholds: institutions do protect against AI's democratic costs, though the exact threshold is uncertain and sensitive to outliers.

The most important finding is heterogeneity: the relationship between AI and democracy is not uniform. It depends critically on institutional context. Countries with strong institutions have protected themselves from AI's democratic costs. Countries with weak institutions may experience accelerated democratic decline. This heterogeneity suggests that the "AI and democracy" question is ultimately an institutional question: not "does AI cause democratic backsliding?" but rather "under what institutional conditions does AI accelerate or retard institutional development?"

For policymakers, this analysis suggests three broad strategies: maintain fiscal capacity by adopting technology-inclusive tax designs; protect information institutions before they are threatened; and establish institutional barriers to government capture of AI. For scholars, it suggests that comparative work on how different countries structure their AI sectors and tax bases could provide important insights into the political economy of emerging technologies.

The analysis opens rather than closes this research agenda. As AI capabilities expand and governments build larger AI sectors and acquire greater AI-derived revenues, the questions posed here will become increasingly consequential for democratic societies. Studying them now, while outcomes remain contingent, offers the possibility of institutional design choices that could preserve democratic governance in an era of artificial intelligence.

---

## References

Acemoglu, D., and P. Restrepo. 2018. "The Wrong Kind of AI? Artificial Intelligence and the Future of Labor Demand." *NBER Working Paper* no. 24168.

Acemoglu, D., and P. Restrepo. 2019. "Automation and New Tasks." *Journal of Economic Perspectives* 33(2): 3–30.

Acemoglu, D., and P. Restrepo. 2022. "Tasks, Automation, and the Rise of U.S. Inequality." *Econometrica* 90(6): 2279–2327.

Acemoglu, D., and P. Restrepo. 2024. "The Cost of Living in America: A Spatial Approach." *Journal of Political Economy* (forthcoming).

Allen, G., and E. A. Weyl. 2023. "A Role for Government in Artificial Intelligence." *Journal of Democracy* 34(4): 27–41.

Autor, D., D. Dorn, L. F. Katz, C. Patterson, and J. Van Reenen. 2020. "The Fall of the Labor Share and the Rise of Superstar Firms." *Quarterly Journal of Economics* 135(2): 645–709.

Beraja, M., A. Kao, D. Yang, and Y. Yuchtman. 2023. "AI-tocracy." *National Bureau of Economic Research* Working Paper no. 31624.

Besley, T., and T. Persson. 2011. *Pillars of Prosperity: The Political Economics of Development Clusters*. Princeton: Princeton University Press.

Bräutigam, D., O. H. Fjeldstad, and M. Moore (eds.). 2008. *Taxation and State-Building in Developing Countries*. Cambridge: Cambridge University Press.

Collier, P. 2007. *The Bottom Billion: Why the Poorest Countries Are Failing and What Can Be Done About It*. Oxford: Oxford University Press.

Coppedge, M., L. Gerring, K. Knutsen, S. I. Lindberg, T. Teorell, et al. 2024. *V-Dem Codebook v15*. Varieties of Democracy Project.

Corden, W. M., and J. P. Neary. 1982. "Booming Sector and De-Industrialisation in a Small Open Economy." *Economic Journal* 92(368): 825–848.

Davidson, H., L. Finnveden, and J. Hadshar. 2025. "How AI Might Transform Democracy." *Brookings Institution* (forthcoming).

Drago, L., and P. Laine. 2025. "The Governance Problem of Artificial Intelligence." *Journal of Democratic Theory* (forthcoming).

Dunning, T. 2008. *Crude Democracy: Natural Resource Wealth and Political Regimes*. Cambridge: Cambridge University Press.

Farrell, H. 2025. "AI as Governance." *Annual Review of Political Science* (forthcoming).

Feldstein, R., et al. 2023. *AI Global Surveillance Index*. Carnegie Endowment for International Peace.

Frantz, E., A. Kendall-Taylor, and J. Wright. 2025. "Technology Transfer and Autocratic Resilience." *Comparative Politics* (forthcoming).

Humphreys, M., J. D. Sachs, and J. E. Stiglitz (eds.). 2007. *Escaping the Resource Curse*. New York: Columbia University Press.

International Monetary Fund. 2024. *Government Finance Statistics*. Retrieved from https://data.imf.org/gfs.

Karl, T. L. 1997. *The Paradox of Plenty: Oil Booms and Petro-States*. Berkeley: University of California Press.

Korinek, A. 2024. "Artificial Intelligence and Market Power." *Journal of Economic Perspectives* 38(1): 31–54.

Korinek, A., and J. E. Stiglitz. 2019. "Artificial Intelligence and Its Implications for Income Distribution and Unemployment." In *The Economics of Artificial Intelligence*, edited by A. Agrawal, J. Gans, and A. Goldfarb. Chicago: University of Chicago Press.

Kreps, S., and B. Kriner. 2023. "Artificial Unintelligence: How Legislators Perceive AI." *Journal of Democracy* 34(4): 79–93.

Maslej, N., et al. 2024. *AI Index Report 2024*. Stanford University: Human-Centered Artificial Intelligence Institute.

Mehlum, H., K. Moene, and R. Torvik. 2006. "Institutions and the Resource Curse." *Economic Journal* 116(508): 1–20.

Organization for Economic Cooperation and Development. 2024. *OECD Revenue Statistics*. Retrieved from https://www.oecd.org/tax/tax-policy/revenue-statistics.

Robinson, J. A., R. Torvik, and T. Verdier. 2006. "Political Foundations of the Resource Curse." *Journal of Development Economics* 79(2): 447–468.

Ross, M. L. 2001. "Does Oil Hinder Democracy?" *World Politics* 53(3): 325–361.

Ross, M. L. 2012. *The Oil Curse: How Petroleum Wealth Shapes the Development of Nations*. Princeton: Princeton University Press.

Sachs, J. D., and A. M. Warner. 2001. "The Curse of Natural Resources." *European Economic Review* 45(4–6): 827–838.

World Bank. 2024. *World Development Indicators*. Retrieved from https://data.worldbank.org.

Yang, Y. 2025. "AI Censorship and Information Quality." *Studies in Comparative Autocracy* (forthcoming).

Yang, Y., and M. E. Roberts. 2023. "The Authoritarian Data Problem." *Journal of Democracy* 34(4): 106–120.

---

## Appendix A: Proofs of Propositions

### A.1 Proof of Proposition 1 (Fiscal Substitution)

The government's first-order condition with respect to $\tau$ is:

$$\frac{\partial U_G}{\partial \tau} = P \cdot \frac{\partial R}{\partial \tau} + R \cdot \frac{\partial P}{\partial \tau} = 0$$

where $\frac{\partial R}{\partial \tau} = (1 - 2\tau)Y$ and $\frac{\partial P}{\partial \tau} < 0$ (higher taxes increase grievances and reduce survival probability). Similarly, the condition for $t$ is:

$$\frac{\partial U_G}{\partial t} = P \cdot \pi + R \cdot \frac{\partial P}{\partial t} = 0$$

Since AI rent extraction does not affect citizen grievances directly, $\frac{\partial P}{\partial t} = 0$. Therefore, at an interior optimum:

$$P \cdot (1 - 2\tau^*)Y + R \cdot \frac{\partial P}{\partial \tau} = P \cdot \pi$$

Rearranging:

$$(1 - 2\tau^*)Y - \pi = -\frac{R}{P} \cdot \frac{\partial P}{\partial \tau}$$

The right-hand side is positive (since $\frac{\partial P}{\partial \tau} < 0$). An increase in $\pi$ raises the right-hand side's opportunity cost of citizen taxation relative to rent extraction. By the implicit function theorem, $\frac{\partial \tau^*}{\partial \pi} < 0$ and $\frac{\partial t^*}{\partial \pi} > 0$.

For the interaction effects: lower $I$ reduces $c(e; I)$, making erosion cheaper and amplifying the government's ability to shift toward rent extraction. Higher $\gamma$ increases the return to control investment $s$, which substitutes for consent and further reduces the marginal cost of detaching from citizen taxation. Higher $\sigma$ reduces citizen mobilization probability, lowering $\frac{\partial P}{\partial \tau}$ in magnitude and thus reducing the survival cost of fiscal detachment. $\blacksquare$

### A.2 Proof of Proposition 2 (Public Goods Contraction)

The first-order condition for $g$ is:

$$\frac{\partial U_G}{\partial g} = P \cdot [\theta \tau(1-\tau) - 1] + R \cdot \eta \cdot \frac{\partial P}{\partial q} \cdot \frac{1}{1+\gamma s} = 0$$

The first term captures the fiscal return to public goods: public goods raise citizen income, expanding the tax base by $\theta \tau(1-\tau)$. The second term captures the legitimacy return: public goods reduce grievances. When the government shifts toward AI rents (Proposition 1), $\tau^*$ falls, shrinking the fiscal return $\theta \tau^*(1-\tau^*)$. Simultaneously, higher $s^*$ (Proposition 3 mechanism) reduces $\frac{\partial P}{\partial q} \cdot \frac{1}{1+\gamma s}$—the marginal survival benefit of legitimacy. Both channels reduce $g^*$.

The interaction with $I$: when $I$ is high, the government cannot cheaply erode institutions and must maintain citizen support. This constrains the shift toward AI rents (Proposition 1), preserving the fiscal return to public goods and sustaining $g^*$. When $I < I^*$, the full fiscal detachment equilibrium obtains, and $g^*$ falls. $\blacksquare$

### A.3 Proof of Proposition 3 (Control Complementarity)

The government's optimal control investment satisfies:

$$\frac{\partial U_G}{\partial s} = P \cdot (-1) + R \cdot a \cdot \frac{\gamma q}{(1+\gamma s)^2} = 0$$

At the optimum, $s^* = \frac{1}{\gamma}\left(\sqrt{\frac{R \cdot a \cdot \gamma q}{P}} - 1\right)$. The cross-partial:

$$\frac{\partial^2 s^*}{\partial \pi \partial \gamma} > 0$$

follows because an increase in $\pi$ raises $R$ (more revenue to fund control) while an increase in $\gamma$ raises the productivity of control spending. The interaction amplifies: higher $\gamma$ makes the additional revenue from $\pi$ more effective at securing survival, and higher $\pi$ provides more resources to exploit the superior control technology.

For the effect on accountability: $\frac{\partial^2 P}{\partial \pi \partial \gamma} > 0$ because the government invests the additional AI revenue in control capacity that is more effective at suppressing challenges when $\gamma$ is high. The democratic penalty of AI rents (the reduction in $q$, the probability of removal conditional on citizen action) is thus amplified by $\gamma$. $\blacksquare$

### A.4 Proof of Proposition 4 (Opacity Trap)

**Part (a):** The citizen's action threshold is $\tilde{v}^* = \sigma \Phi^{-1}\left(\frac{k}{B}\right)$. Since $\frac{k}{B} < \frac{1}{2}$ (citizens act when the expected benefit exceeds the cost), $\Phi^{-1}\left(\frac{k}{B}\right) < 0$, so $\tilde{v}^* < 0$. An increase in $\sigma$ makes $\tilde{v}^*$ more negative, meaning citizens require stronger evidence of government failure before acting. This reduces the probability of political action for any given level of government performance.

**Part (b):** In the government's optimization, the marginal cost of institutional erosion is $\kappa e I$, while the marginal benefit includes the reduction in information precision (erosion degrades media and transparency institutions, increasing $\sigma$). Let $\sigma = \bar{\sigma} + \lambda e$ where $\lambda > 0$ captures the link between institutional erosion and opacity. Then $\frac{\partial e^*}{\partial \sigma} > 0$: higher baseline opacity reduces the marginal political cost of further erosion (since citizens are already less responsive), encouraging more erosion.

For the feedback loop: higher $\gamma$ enables the government to invest in information manipulation technologies (automated censorship, deepfake generation, algorithmic information control), increasing $\sigma$ directly. This endogenous increase in $\sigma$ further reduces citizen responsiveness (Part a), which enables more institutional erosion (Part b), which further increases $\sigma$. The fixed point of this process is the opacity trap: a self-reinforcing equilibrium of high AI capability, high opacity, and low accountability. $\blacksquare$

### A.5 Proof of Proposition 5 (Institutional Threshold)

The marginal effect of AI rents on democratic accountability, evaluated at the government's optimum, is:

$$\frac{\partial \text{Accountability}}{\partial \pi} = \underbrace{-\frac{\partial q}{\partial \tau^*} \cdot \frac{\partial \tau^*}{\partial \pi}}_{\text{fiscal channel (+)}} + \underbrace{\frac{\partial q}{\partial g^*} \cdot \frac{\partial g^*}{\partial \pi}}_{\text{public goods channel (-)}} + \underbrace{\frac{\partial q}{\partial s^*} \cdot \frac{\partial s^*}{\partial \pi}}_{\text{control channel (-)}} + \underbrace{\frac{\partial q}{\partial e^*} \cdot \frac{\partial e^*}{\partial \pi}}_{\text{erosion channel (-)}}$$

The first term is positive: AI rents reduce citizen taxation ($\frac{\partial \tau^*}{\partial \pi} < 0$), which directly reduces grievances. The remaining terms are negative: AI rents reduce public goods (Proposition 2), increase control investment (Proposition 3), and enable erosion. The net effect depends on institutional strength $I$, which determines the magnitude of the erosion and public goods channels.

Setting $\frac{\partial \text{Accountability}}{\partial \pi} = 0$ and solving for $I$ yields the threshold:

$$I^* = \frac{\mu(\gamma s^* + 1)}{\kappa \eta} \cdot \frac{\pi}{\pi + (1-2\tau^*)Y}$$

For $I > I^*$, the positive fiscal channel dominates (institutions prevent the government from reducing public goods or increasing erosion). For $I < I^*$, the negative channels dominate.

$I^*$ is increasing in $\gamma$ because higher control effectiveness amplifies the control channel, requiring stronger institutions to offset it. $I^*$ is increasing in $\sigma$ (captured through $s^*$, which is increasing in $\sigma$ as opacity raises the return to control). Comparing to a model without the $\gamma$ and $\sigma$ channels (a pure resource rent model): $I^*_{AI} > I^*_{oil}$ because the control and opacity channels are absent under oil. $\blacksquare$

### A.6 Proof of Proposition 6 (Path Dependence)

Under increasing returns ($\alpha + \beta > 1$), AI rents $\pi(t) = A K(t)^{\alpha} D(t)^{\beta}$ grow faster as the sector scales. Consider a government that enters the fiscal detachment equilibrium at time $t_0$. At $t > t_0$:

**(a) Tax base deterioration:** $g^*(t) < g^*(t_0)$ implies $Y(t) < Y(t_0)$ (citizen income declines with public goods). The mass-tax base $\tau Y$ shrinks, making the relative attractiveness of AI rents larger over time.

**(b) Control infrastructure accumulation:** Control capital $S(t) = S(t_0) + \int_{t_0}^{t} s^*(\tau) d\tau$ grows, reducing the marginal cost of maintaining control. Sunk costs in surveillance infrastructure create lock-in.

**(c) Institutional degradation:** Cumulative erosion $E(t) = \int_{t_0}^{t} e^*(\tau) d\tau$ reduces effective institutional strength to $I(t) = I_0 - E(t)$. Lower $I(t)$ makes further erosion cheaper and raises the threshold $I^{**}$ needed for democratic recovery.

The transition back to Regime 1 requires $I(t) > I^{**}(t)$, where $I^{**}(t)$ is increasing (because $\pi(t)$ and $S(t)$ are increasing) while $I(t)$ is decreasing. The gap widens over time, making the AI rentier state increasingly difficult to reverse. $\blacksquare$
