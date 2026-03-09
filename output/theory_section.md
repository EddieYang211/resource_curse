## A Theory of AI Fiscal Detachment

This section develops a formal model of the AI rentier state. The model formalizes how concentrated AI rents, when combined with scalable governance technology and informational opacity, can shift states away from mass taxation and toward control-based survival—generating institutional thresholds and potentially irreversible democratic backsliding. We first present the model setup, then derive equilibria and comparative statics, and finally state testable propositions that map to our empirical strategy.

### Setup

Consider a two-period game between an incumbent government $G$, a representative citizen bloc $C$, and an exogenous AI sector $A$.

**The government** chooses a policy vector $(\tau, t, g, s, e)$ to maximize expected payoff. Here $\tau \in [0,1]$ is the tax rate on citizen labor income, $t \in [0,1]$ is the extraction rate on AI rents, $g \geq 0$ is public goods investment, $s \geq 0$ is investment in control capacity (surveillance, repression, and administrative automation), and $e \geq 0$ is institutional erosion—an action that reduces effective political openness. The government maximizes:

$$U_G = P(\cdot) \cdot R + (1 - P(\cdot)) \cdot \underline{u}$$

where $P(\cdot)$ is the probability of political survival, $R$ is net government revenue, and $\underline{u}$ is the payoff from losing power (normalized to zero without loss of generality).

**Citizens** earn labor income $Y$ and choose whether to engage in costly political action $a \in \{0, 1\}$ (protest, opposition mobilization, or electoral challenge). Political action succeeds in removing the incumbent with some probability that depends on the government's control investment and the information environment.

**The AI sector** generates rents $\pi$ from compute, data, and capital. In the baseline model, the AI sector is not strategic: it produces rents according to a technology function, and the government chooses how much to extract. We relax this assumption in an extension.

### Functional Forms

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

### Government Optimization

The government chooses $(\tau, t, g, s, e)$ to maximize $U_G = P \cdot R$, taking as given the citizen's action rule. Substituting functional forms, the government's problem is:

$$\max_{\tau, t, g, s, e} \left[1 - \Phi\left(\frac{\tilde{v}^*}{\sigma}\right) \cdot \frac{\max\{0, \tau - \bar{\tau} - \eta g + \mu e\}}{1 + \gamma s}\right] \cdot \left[\tau(1-\tau)Y + t\pi - g - s - \frac{\kappa}{2}e^2 I\right]$$

where $\Phi(\cdot)$ is the standard normal CDF and the first bracket is survival probability.

The first-order conditions reveal the core tradeoffs. We focus on the conditions that illuminate the AI fiscal detachment mechanism.

**Tax-mix condition.** The marginal revenue from citizen taxation is $\frac{\partial R}{\partial \tau} = (1-2\tau)Y$, while the marginal revenue from AI rent extraction is $\frac{\partial R}{\partial t} = \pi$. The government shifts toward AI rents when $\pi > (1-2\tau)Y$—that is, when AI rents are large relative to the citizen tax base. Crucially, increasing $\tau$ simultaneously raises citizen grievances (increasing $q$), creating an additional marginal cost of citizen taxation that AI rent extraction avoids. This asymmetry is the fiscal accountability channel: broad-based taxation is costly because it requires maintaining citizen welfare, while AI rent extraction is not.

**Public goods condition.** The first-order condition for $g$ balances the marginal cost (one unit of revenue forgone) against two benefits: (i) higher citizen income expands the tax base ($\theta \tau(1-\tau)$), and (ii) higher public goods reduce grievances ($\eta$). When the government shifts its revenue base toward AI rents (higher $t$, lower $\tau$), benefit (i) shrinks—the government has less incentive to maintain the broad tax base. Benefit (ii) also diminishes when control investment $s$ substitutes for legitimacy. The government thus optimally reduces $g$ as it shifts toward AI rents.

**Control investment condition.** Investment in $s$ is valuable because it reduces the probability of removal ($q$) at rate $\frac{\gamma q}{(1+\gamma s)^2}$. The return to $s$ is increasing in $\gamma$ (the effectiveness of AI governance technology) and in $q$ (the level of citizen grievance). As the government shifts toward AI rents and reduces public goods, grievances may rise, further increasing the return to control investment. This is the control substitution channel: AI-enabled governance technology and AI rents are complements.

**Erosion condition.** The marginal cost of erosion is $\kappa e I$ (convex and proportional to institutional strength). The marginal benefit is ambiguous: erosion weakens oversight but also fuels opposition ($\mu e$ enters the grievance function). The government erodes institutions only when the net benefit is positive—which occurs when control capacity is high enough to suppress the additional opposition that erosion generates.

### Equilibrium Regimes

The model yields three equilibrium families, depending on the parameter configuration.

**Regime 1: Inclusive AI (Democratic Deepening).** When AI rents $\pi$ are moderate, baseline institutions $I$ are strong (making erosion costly), surveillance effectiveness $\gamma$ is low, and opacity $\sigma$ is constrained (citizens can monitor the government), the government's optimal strategy is: maintain a balanced revenue mix ($\tau^* > 0$, $t^* > 0$), invest substantially in public goods $g^*$, invest minimally in control $s^*$, and choose $e^* = 0$ (no erosion). In this regime, AI generates additional revenue that the government channels into public goods and shared prosperity. The fiscal accountability channel remains intact because the government still depends substantially on citizen taxation.

*Formally, this regime obtains when $\pi < \pi^*(I, \gamma, \sigma)$, where $\pi^*$ is the rent threshold at which the government begins to shift away from citizen taxation. The threshold is increasing in $I$ (stronger institutions raise the rent level needed to trigger detachment) and decreasing in $\gamma$ and $\sigma$ (higher control effectiveness and opacity lower the threshold).*

**Regime 2: AI Rentier State (Fiscal Detachment).** When AI rents are large, $\gamma$ is high, and $\sigma$ is high, the government shifts the revenue mix sharply toward AI rents ($t^* \to 1$, $\tau^* \to 0$), reduces public goods investment, invests heavily in control capacity, and erodes institutional constraints. Political survival becomes control-based rather than consent-based. This is the AI rentier state: the government extracts rents from the AI sector, uses AI-enabled governance technology to maintain power, and weakens the democratic institutions that might constrain it.

*This regime obtains when $\pi > \pi^*(I, \gamma, \sigma)$ and $\gamma > \gamma^*(I, \sigma)$, where $\gamma^*$ is the control-technology threshold above which the government can suppress the opposition generated by fiscal detachment and institutional erosion.*

**Regime 3: Unstable Transition.** When AI rents are rising but control capacity has not yet matured ($\pi$ is high but $\gamma$ is moderate), the government attempts fiscal detachment but lacks the coercive capacity to fully suppress the resulting opposition. This regime is characterized by heightened political contention: the government partially shifts toward AI rents and begins eroding institutions, but faces significant mobilization risk. The model predicts that this transitional regime is the most politically volatile, with outcomes depending on the speed at which AI governance technology matures relative to citizen mobilization capacity.

### Comparative Statics and Propositions

We now state formal propositions that correspond to the paper's testable hypotheses. Proofs are provided in the appendix.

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

### What Is Distinctively "AI" About This Model?

The model is designed to generate predictions that go beyond standard resource-curse theory. Three features distinguish the AI rentier state from the classic oil-state:

First, **dual-use technology**: oil generates revenue but does not enhance the state's coercive or administrative capacity. AI does both. The parameter $\gamma$ captures this complementarity, and Proposition 3 shows it amplifies the democratic penalty of AI rents relative to natural resource rents. This is empirically testable: the interaction of AI exposure with surveillance capacity should predict democratic decline above and beyond the main effect of either variable alone.

Second, **increasing returns**: natural resource extraction typically faces decreasing returns (depletion, rising extraction costs). AI rents exhibit increasing returns (data network effects, economies of scale in compute, cumulative model improvement). Proposition 6 shows this generates stronger path dependence: the AI rentier state is harder to escape than the oil rentier state.

Third, **endogenous opacity**: oil wealth does not inherently degrade the information environment (though it can fund propaganda). AI directly enables information manipulation—automated censorship, deepfakes, algorithmic news curation, surveillance-driven chilling effects. Proposition 4 shows this creates a feedback loop between AI capability and democratic accountability that has no analog in the resource curse.

### Theory Figures

[Figure 1: The Government's Tax-Mix Choice]
*Shows the optimal citizen tax rate $\tau^*$ (y-axis) as a function of AI rent magnitude $\pi$ (x-axis), for three levels of institutional strength (high, medium, low). The curves slope downward, illustrating fiscal substitution, with sharper declines for weaker institutions.*

[Figure 2: Equilibrium Regions in ($\pi$, $\gamma$) Space]
*Plots the three equilibrium regimes as regions in the space of AI rents ($\pi$, x-axis) and control-technology effectiveness ($\gamma$, y-axis). The Inclusive AI regime occupies the lower-left region. The AI Rentier State occupies the upper-right region. The Unstable Transition zone lies between them. Boundary lines shift with institutional strength $I$: stronger institutions expand the Inclusive AI region.*

[Figure 3: The Institutional Threshold Under AI vs. Natural Resources]
*Plots the marginal effect of rent extraction on democratic accountability (y-axis) as a function of baseline institutional quality $I$ (x-axis). Two lines: one for natural resource rents (crossing zero at $I^*_{oil}$) and one for AI rents (crossing zero at $I^*_{AI} > I^*_{oil}$). The gap between the two thresholds illustrates the paper's central claim: AI raises the institutional bar.*
