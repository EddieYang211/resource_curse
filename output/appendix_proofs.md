## Appendix A: Proofs of Propositions

### Proof of Proposition 1 (Fiscal Substitution)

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

### Proof of Proposition 2 (Public Goods Contraction)

The first-order condition for $g$ is:

$$\frac{\partial U_G}{\partial g} = P \cdot [\theta \tau(1-\tau) - 1] + R \cdot \eta \cdot \frac{\partial P}{\partial q} \cdot \frac{1}{1+\gamma s} = 0$$

The first term captures the fiscal return to public goods: public goods raise citizen income, expanding the tax base by $\theta \tau(1-\tau)$. The second term captures the legitimacy return: public goods reduce grievances. When the government shifts toward AI rents (Proposition 1), $\tau^*$ falls, shrinking the fiscal return $\theta \tau^*(1-\tau^*)$. Simultaneously, higher $s^*$ (Proposition 3 mechanism) reduces $\frac{\partial P}{\partial q} \cdot \frac{1}{1+\gamma s}$—the marginal survival benefit of legitimacy. Both channels reduce $g^*$.

The interaction with $I$: when $I$ is high, the government cannot cheaply erode institutions and must maintain citizen support. This constrains the shift toward AI rents (Proposition 1), preserving the fiscal return to public goods and sustaining $g^*$. When $I < I^*$, the full fiscal detachment equilibrium obtains, and $g^*$ falls. $\blacksquare$

### Proof of Proposition 3 (Control Complementarity)

The government's optimal control investment satisfies:

$$\frac{\partial U_G}{\partial s} = P \cdot (-1) + R \cdot a \cdot \frac{\gamma q}{(1+\gamma s)^2} = 0$$

At the optimum, $s^* = \frac{1}{\gamma}\left(\sqrt{\frac{R \cdot a \cdot \gamma q}{P}} - 1\right)$. The cross-partial:

$$\frac{\partial^2 s^*}{\partial \pi \partial \gamma} > 0$$

follows because an increase in $\pi$ raises $R$ (more revenue to fund control) while an increase in $\gamma$ raises the productivity of control spending. The interaction amplifies: higher $\gamma$ makes the additional revenue from $\pi$ more effective at securing survival, and higher $\pi$ provides more resources to exploit the superior control technology.

For the effect on accountability: $\frac{\partial^2 P}{\partial \pi \partial \gamma} > 0$ because the government invests the additional AI revenue in control capacity that is more effective at suppressing challenges when $\gamma$ is high. The democratic penalty of AI rents (the reduction in $q$, the probability of removal conditional on citizen action) is thus amplified by $\gamma$. $\blacksquare$

### Proof of Proposition 4 (Opacity Trap)

Part (a): The citizen's action threshold is $\tilde{v}^* = \sigma \Phi^{-1}\left(\frac{k}{B}\right)$. Since $\frac{k}{B} < \frac{1}{2}$ (citizens act when the expected benefit exceeds the cost), $\Phi^{-1}\left(\frac{k}{B}\right) < 0$, so $\tilde{v}^* < 0$. An increase in $\sigma$ makes $\tilde{v}^*$ more negative, meaning citizens require stronger evidence of government failure before acting. This reduces the probability of political action for any given level of government performance.

Part (b): In the government's optimization, the marginal cost of institutional erosion is $\kappa e I$, while the marginal benefit includes the reduction in information precision (erosion degrades media and transparency institutions, increasing $\sigma$). Let $\sigma = \bar{\sigma} + \lambda e$ where $\lambda > 0$ captures the link between institutional erosion and opacity. Then $\frac{\partial e^*}{\partial \sigma} > 0$: higher baseline opacity reduces the marginal political cost of further erosion (since citizens are already less responsive), encouraging more erosion.

For the feedback loop: higher $\gamma$ enables the government to invest in information manipulation technologies (automated censorship, deepfake generation, algorithmic information control), increasing $\sigma$ directly. This endogenous increase in $\sigma$ further reduces citizen responsiveness (Part a), which enables more institutional erosion (Part b), which further increases $\sigma$. The fixed point of this process is the opacity trap: a self-reinforcing equilibrium of high AI capability, high opacity, and low accountability. $\blacksquare$

### Proof of Proposition 5 (Institutional Threshold)

The marginal effect of AI rents on democratic accountability, evaluated at the government's optimum, is:

$$\frac{\partial \text{Accountability}}{\partial \pi} = \underbrace{-\frac{\partial q}{\partial \tau^*} \cdot \frac{\partial \tau^*}{\partial \pi}}_{\text{fiscal channel (+)}} + \underbrace{\frac{\partial q}{\partial g^*} \cdot \frac{\partial g^*}{\partial \pi}}_{\text{public goods channel (-)}} + \underbrace{\frac{\partial q}{\partial s^*} \cdot \frac{\partial s^*}{\partial \pi}}_{\text{control channel (-)}} + \underbrace{\frac{\partial q}{\partial e^*} \cdot \frac{\partial e^*}{\partial \pi}}_{\text{erosion channel (-)}}$$

The first term is positive: AI rents reduce citizen taxation ($\frac{\partial \tau^*}{\partial \pi} < 0$), which directly reduces grievances. The remaining terms are negative: AI rents reduce public goods (Proposition 2), increase control investment (Proposition 3), and enable erosion. The net effect depends on institutional strength $I$, which determines the magnitude of the erosion and public goods channels.

Setting $\frac{\partial \text{Accountability}}{\partial \pi} = 0$ and solving for $I$ yields the threshold:

$$I^* = \frac{\mu(\gamma s^* + 1)}{\kappa \eta} \cdot \frac{\pi}{\pi + (1-2\tau^*)Y}$$

For $I > I^*$, the positive fiscal channel dominates (institutions prevent the government from reducing public goods or increasing erosion). For $I < I^*$, the negative channels dominate.

$I^*$ is increasing in $\gamma$ because higher control effectiveness amplifies the control channel, requiring stronger institutions to offset it. $I^*$ is increasing in $\sigma$ (captured through $s^*$, which is increasing in $\sigma$ as opacity raises the return to control). Comparing to a model without the $\gamma$ and $\sigma$ channels (a pure resource rent model): $I^*_{AI} > I^*_{oil}$ because the control and opacity channels are absent under oil. $\blacksquare$

### Proof of Proposition 6 (Path Dependence)

Under increasing returns ($\alpha + \beta > 1$), AI rents $\pi(t) = A K(t)^{\alpha} D(t)^{\beta}$ grow faster as the sector scales. Consider a government that enters the fiscal detachment equilibrium at time $t_0$. At $t > t_0$:

(a) **Tax base deterioration:** $g^*(t) < g^*(t_0)$ implies $Y(t) < Y(t_0)$ (citizen income declines with public goods). The mass-tax base $\tau Y$ shrinks, making the relative attractiveness of AI rents larger over time.

(b) **Control infrastructure accumulation:** Control capital $S(t) = S(t_0) + \int_{t_0}^{t} s^*(\tau) d\tau$ grows, reducing the marginal cost of maintaining control. Sunk costs in surveillance infrastructure create lock-in.

(c) **Institutional degradation:** Cumulative erosion $E(t) = \int_{t_0}^{t} e^*(\tau) d\tau$ reduces effective institutional strength to $I(t) = I_0 - E(t)$. Lower $I(t)$ makes further erosion cheaper and raises the threshold $I^{**}$ needed for democratic recovery.

The transition back to Regime 1 requires $I(t) > I^{**}(t)$, where $I^{**}(t)$ is increasing (because $\pi(t)$ and $S(t)$ are increasing) while $I(t)$ is decreasing. The gap widens over time, making the AI rentier state increasingly difficult to reverse. $\blacksquare$
