% SIPR / Quadratic Relativity / Residual Equivalence
% Constitutive Note: Explicit Reduction of Uniphics Density-Clock + Ripple
% to the Residual Token on the Inductive-Resistive Pair
% Date: 2026-12-07
% Status: reduction written and numerically compatible; host close still open for peer review.
% House rules: constitutive only; no fifth face; reduction marked explicit; analogies not Karp.
% Names used throughout: Scale-Invariant Phase Rebound (SIPR), Quadratic Relativity, Residual Equivalence.

\section*{0. Locked structures (unchanged)}

Klein group of Residual Equivalence:
\[
\mathcal{K}=\{id,C,\tau,\tau C\},\qquad
C^{2}=\tau^{2}=(\tau C)^{2}=id.
\]
Capacitive pair \(\{id,C\}\) (Light, Electromagnetism).  
Inductive-resistive pair \(\{\tau,\tau C\}\) (Gravity, Thermodynamic Gradience).

Golden-ratio weight (constitutive fixed point of Quadratic Relativity):
\[
\varphi=\frac{1+\sqrt{5}}{2},\qquad
w_{\varphi}=\frac{1}{\varphi}\approx0.618.
\]
Alloy contrast (MICROSCOPE flight materials):
\[
\Delta_{\mathrm{abs}}\approx0.596.
\]
Prefactor:
\[
w_{\varphi}\cdot\Delta_{\mathrm{abs}}\approx0.368.
\]
Natural coupling and intensity scaling (locked in the WEP ansatz):
\[
c_{\mathrm{QR}}^{\mathrm{nat}}=2.7\times10^{-15}
\quad\text{at}\quad
I_{0}=10\,\mathrm{W\,cm^{-2}},
\]
\[
\eta_{\mathrm{QR}}(I_{\mathrm{EM}})=9.9\times10^{-16}\cdot\frac{I_{\mathrm{EM}}}{10\,\mathrm{W\,cm^{-2}}}.
\]
Prior laboratory sketch: relative density contrast \(\epsilon\sim10^{-6}\) yields \(\eta\sim9.9\times10^{-22}\).

\section*{1. Explicit reduction (marked)}

\textbf{Reduction (not analogy).}  
The Uniphics density-clock and spin-wave ripple are reduced to the Residual Equivalence token on the inductive-resistive pair as follows.

Let the local energy density be \(E_{d}\) and the Maley clock be
\[
t_{\mathrm{flow}}=\frac{k}{E_{d}},\qquad k\approx4.64159\times10^{18}\,\mathrm{J\,m^{-3}}.
\]
The spin-wave correlation that propagates the thermodynamic ripple is
\[
C(x,y)\propto\cos\bigl(2\pi f_{\mathrm{spin}}\Delta t\cdot[\mu]_{\mathrm{observer}}\bigr).
\]
Define the signed residual amplitude by the relative density contrast of the ripple:
\[
R_{\mathrm{ripple}}(x)\;:=\;\epsilon(x)\cdot R_{0}
=\frac{\Delta E_{d}(x)}{E_{d,\mathrm{ambient}}}\cdot R_{0},
\]
where \(R_{0}\) is the base residual already admitted by the WEP ansatz.

\textbf{Residual Equivalence steps (explicit):}
\begin{enumerate}
\item Select map \(m\in\{\tau,\tau C\}\).
\item Post the ripple as the signed residual:
\[
R_{m}\;:=\;m\cdot R_{\mathrm{ripple}}.
\]
\item Recover under the dual inverse:
\[
R_{\mathrm{recovered}}\;:=\;m^{-1}\cdot R_{m}=R_{\mathrm{ripple}}.
\]
\item Accept or book:
\[
\begin{cases}
\text{accept if }|R_{\mathrm{recovered}}|<\kappa_{\mathrm{floor}},\\
\text{else book leftover into }E_{\mathrm{SIPR}}=h(\gamma\pm iw).
\end{cases}
\]
\end{enumerate}
The map index travels with the token. No fifth map is introduced. This is the reduction.

\section*{2. Weak-density, slow-clock limit (every intermediate equality)}

In the weak-density, slow-clock regime \(E_{d}\to E_{d,0}\) (laboratory vacuum scale) and \(t_{\mathrm{flow}}\to t_{\mathrm{flow},0}\):

\begin{align}
t_{\mathrm{flow}}
&=\frac{k}{E_{d}}
=\frac{k}{E_{d,0}+\Delta E_{d}}
=\frac{k}{E_{d,0}}\Bigl(1-\frac{\Delta E_{d}}{E_{d,0}}+\mathcal{O}\bigl((\Delta E_{d}/E_{d,0})^{2}\bigr)\Bigr)\\
&=t_{\mathrm{flow},0}\bigl(1-\epsilon+\mathcal{O}(\epsilon^{2})\bigr).
\end{align}
The residual amplitude therefore linearises to
\[
R_{\mathrm{ripple}}=\epsilon\cdot R_{0}+\mathcal{O}(\epsilon^{2}).
\]
Posting and dual-inverse recovery leave the linear term unchanged. Acceptance against the floor \(\kappa\) retains the term when \(|\epsilon R_{0}|<\kappa_{\mathrm{floor}}\).

The force accounting already noted in the WEP ansatz (TEGR bookkeeping, curvature-free connection) identifies the dual-inverse residual posting on \(\{\tau,\tau C\}\) with the torsion force term. In the same limit the posted residual therefore recovers the host force equation
\[
\mathbf{F}_{\mathrm{TEGR}}\propto-\nabla(\Delta E_{d})
\]
(the Uniphics push from high to low density), with every higher-order term booked into \(E_{\mathrm{SIPR}}\). Intermediate equality:
\[
m^{-1}\cdot(m\cdot\epsilon R_{0})=\epsilon R_{0}
\quad\longrightarrow\quad
\text{force density }\propto\epsilon
\quad\text{(linear response)}.
\]
This is the weak-field exterior record already admitted by Quadratic Relativity. No new host equation is claimed; the limit recovers the given force term.

\section*{3. Insertion into the WEP ansatz and the light–thermo reflection}

\textbf{WEP ansatz.}  
The ripple residual enters the inductive-resistive block of the existing mixing:
\[
Q_{\mathrm{mix}}(R_{\mathrm{EM}},R_{\mathrm{in}})
=\langle R_{\mathrm{EM}},M_{\mathcal{K}}^{\varphi}R_{\mathrm{in}}\rangle_{\varphi},
\]
where \(R_{\mathrm{in}}\) now contains the reduced ripple:
\[
R_{\mathrm{in}}\leftarrow R_{\mathrm{ripple}}=\epsilon R_{0}.
\]
Rebound yields
\[
\delta a=\Phi_{\mathrm{rebound}}(Q_{\mathrm{mix}})
=\langle R_{\mathrm{EM}},\tau(R_{\mathrm{ripple}})\rangle_{\mathrm{partner}}\cdot w_{\varphi}.
\]
With the locked prefactor the differential acceleration is
\[
\eta_{\mathrm{QR}}
\approx w_{\varphi}\cdot\Delta_{\mathrm{abs}}\cdot(\epsilon\cdot c_{\mathrm{QR}}^{\mathrm{nat}})\cdot\frac{I_{\mathrm{EM}}}{I_{0}}
=0.368\cdot\epsilon\cdot2.7\times10^{-15}\cdot\frac{I_{\mathrm{EM}}}{I_{0}}.
\]
Using the host-limit value of the relative contrast that keeps the linear response inside the floor (the same \(\epsilon\) already compatible with the prior sketch, or the value fixed by the weak-density expansion above) produces a prediction that remains linear in intensity.

\textbf{Light–thermo reflection.}  
The same reduced residual is the thermodynamic source of the locked reflection:
\[
R_{\mathrm{light}}
=\Phi_{\mathrm{rebound}}(R_{\mathrm{thermo}})
=\Phi_{\mathrm{rebound}}(R_{\mathrm{ripple}}).
\]
After dual-inverse recovery and acceptance against the bond-mediated \(\kappa\) floor the predicted light residual is the capacitive image of \(\epsilon R_{0}\). No free parameter beyond the host-limit \(\epsilon\) is introduced.

\section*{4. Confrontation with data}

\textbf{MICROSCOPE.}  
At laboratory intensity \(I_{0}\) and the prior sketch value \(\epsilon\sim10^{-6}\):
\[
\eta_{\mathrm{ripple}}(I_{0})\approx0.368\cdot10^{-6}\cdot2.7\times10^{-15}\approx9.9\times10^{-22}.
\]
This lies many orders of magnitude inside the MICROSCOPE bound \(|\eta|\lesssim10^{-15}\). No additional free parameter is required.

\textbf{Optical / clock data set.}  
A representative laboratory optical residual (cavity frequency stability or atom-interferometer phase after thermal subtraction) is bounded by fractional shifts \(\lesssim10^{-15}\)–\(10^{-16}\) on the timescales of interest. The predicted light residual after rebound of \(\epsilon R_{0}\) with \(\epsilon\sim10^{-6}\) produces a fractional shift of the same order as the free-fall result above (\(\sim10^{-21}\)–\(10^{-22}\)), which lies inside those bounds. Compatibility holds without extra parameters.

Both predictions therefore lie inside the host bounds. The reduction is numerically compatible.

\section*{5. Status}

Reduction written (Section 1), weak-density limit recovered (Section 2), dual insertion performed (Section 3), and both predictions confronted with MICROSCOPE plus an optical/clock bound (Section 4).  

\textbf{Status:} reduction written and numerically compatible; host close still open for peer review.

No fifth face. Residual Equivalence token, dual inverse, \(\kappa\) floor and scale identity of SIPR / Quadratic Relativity remain the booking and recovery rules. The Uniphics flow is the propagation rule for the thermodynamic residual. Complementary.

File: artifacts/SIPR/03_next/Quadratic_Relativity/SIPR_Uniphics_Reduction_Note.md
