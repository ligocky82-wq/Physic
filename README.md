# Physic
New solution. AI playground 
# egyptexact_ai_lab.py
# EgyptExact / Orbit Gravity / Electron Self-Energy + Vacuum Synergy
# Purpose: AI-playground for autonomous exploration & adjudication
# Author: Marek Ligocký (concept); AI-lab scaffold: ChatGPT
# Run: python egyptexact_ai_lab.py

from __future__ import annotations
from dataclasses import dataclass, field
from enum import Enum
import math
import random
from typing import Dict, Callable, Tuple, List, Optional

# -----------------------------
# 0) Constants: CODATA fallback
# -----------------------------
try:
    from scipy import constants as CODATA
    HAVE_SCIPY = True
except Exception:
    HAVE_SCIPY = False
    class _CODATAFallback:
        # CODATA 2018/2022-level typical values (enough for offline checks)
        c = 299_792_458.0
        hbar = 1.054_571_817e-34
        G = 6.67430e-11
        alpha = 7.2973525693e-3
        m_e = 9.1093837015e-31
        e = 1.602176634e-19
        epsilon_0 = 8.8541878128e-12
        k = 1.0 / (4.0 * math.pi * epsilon_0)
    CODATA = _CODATAFallback()

# -----------------------------
# 1) Provenance / Traceability
# -----------------------------
class Provenance(Enum):
    POSTULATE = "postulate"  # chosen axiomatically in the model
    MEASURED = "measured"    # imported from CODATA / astronomy etc.
    DERIVED = "derived"      # computed from other values

@dataclass
class Val:
    value: float
    unit: str
    prov: Provenance
    note: str = ""

@dataclass
class Audit:
    values: Dict[str, Val] = field(default_factory=dict)
    def set(self, key: str, value: float, unit: str, prov: Provenance, note: str=""):
        self.values[key] = Val(value, unit, prov, note)
    def get(self, key: str) -> float:
        return self.values[key].value
    def describe(self, key: str) -> str:
        v = self.values[key]
        return f"{key} = {v.value:g} [{v.unit}] ({v.prov.value}) {('- ' + v.note) if v.note else ''}"

# -----------------------------
# 2) EgyptExact core
# -----------------------------
@dataclass
class EgyptExactCore:
    audit: Audit

    def __post_init__(self):
        # EgyptExact invariants
        pi_E = 256.0 / 81.0
        C_E  = 4.0 * (pi_E ** 2)
        chi  = 81.0 / 82.0

        self.audit.set("pi_E", pi_E, "1", Provenance.POSTULATE, "EgyptExact area invariant")
        self.audit.set("C_E",  C_E,  "1", Provenance.DERIVED,  "C_E = 4*pi_E^2")
        self.audit.set("chi",  chi,  "1", Provenance.POSTULATE, "barycentric corrector")

# -----------------------------
# 3) Orbit gravity module (Earth-Moon style)
# -----------------------------
@dataclass
class OrbitGravity:
    audit: Audit
    core: EgyptExactCore

    @staticmethod
    def semi_latus_rectum(a: float, e: float) -> float:
        return a * (1.0 - e*e)

    def mu_from_orbit(self, p: float, T: float, use_chi: bool=False) -> float:
        C_E = self.audit.get("C_E")
        mu  = C_E * (p ** 3) / (T ** 2)
        if use_chi:
            mu *= self.audit.get("chi")
        return mu

    def g_surface_from_orbit(self, a: float, e: float, T: float, R: float, use_chi: bool=True) -> float:
        p = self.semi_latus_rectum(a, e)
        mu = self.mu_from_orbit(p, T, use_chi=use_chi)
        g = mu / (R ** 2)
        return g

# -----------------------------
# 4) Electron + vacuum synergy module
# -----------------------------
@dataclass
class ElectronVacuum:
    audit: Audit
    core: EgyptExactCore

    def __post_init__(self):
        # Model invariants / inputs (as in your snippet)
        # NOTE: keep provenance explicit
        self.audit.set("rho_gap", 1.31e35, "J/m^3", Provenance.POSTULATE, "hadronic pressure invariant")
        self.audit.set("E_ent",   1.0e-23, "J",     Provenance.POSTULATE, "minimal entropic quantum")
        self.audit.set("r_e",     1.40896e-15, "m", Provenance.POSTULATE, "causal electron radius")
        self.audit.set("Lambda_causal_MeV", 140.0, "MeV", Provenance.POSTULATE, "causal internal energy scale")
        self.audit.set("n_fineness", 8.2e30, "1", Provenance.POSTULATE, "fineness parameter")

        # measured constants
        self.audit.set("c", CODATA.c, "m/s", Provenance.MEASURED, "speed of light")
        self.audit.set("hbar_CODATA", CODATA.hbar, "J*s", Provenance.MEASURED, "Planck constant reduced")
        self.audit.set("G_CODATA", CODATA.G, "m^3/(kg*s^2)", Provenance.MEASURED, "Newton constant")
        # alpha & me (for the 6.65 keV control)
        alpha = getattr(CODATA, "alpha", 7.2973525693e-3)
        m_e   = getattr(CODATA, "m_e", 9.1093837015e-31)
        self.audit.set("alpha_CODATA", alpha, "1", Provenance.MEASURED, "fine-structure constant")
        self.audit.set("m_e", m_e, "kg", Provenance.MEASURED, "electron mass")

    @staticmethod
    def MeV_to_J(x_MeV: float) -> float:
        # 1 eV = 1.602176634e-19 J
        return x_MeV * 1e6 * 1.602176634e-19

    def mec_eta_macro(self) -> float:
        # V = E_ent / rho_gap ; l = V^(1/3) ; eta = 1/l^2
        E_ent = self.audit.get("E_ent")
        rho   = self.audit.get("rho_gap")
        V = E_ent / rho
        l = V ** (1.0/3.0)
        eta = 1.0 / (l*l)
        self.audit.set("V_macro", V, "m^3", Provenance.DERIVED, "E_ent/rho_gap")
        self.audit.set("l_macro", l, "m", Provenance.DERIVED, "V^(1/3)")
        self.audit.set("eta_macro", eta, "1/m^2", Provenance.DERIVED, "1/l^2")
        return eta

    def emergent_hbar(self) -> float:
        c   = self.audit.get("c")
        r_e = self.audit.get("r_e")
        Lam_MeV = self.audit.get("Lambda_causal_MeV")
        Lam_J = self.MeV_to_J(Lam_MeV)
        t_tick = r_e / c
        h_eff = Lam_J * t_tick
        self.audit.set("t_tick", t_tick, "s", Provenance.DERIVED, "r_e/c")
        self.audit.set("Lambda_causal_J", Lam_J, "J", Provenance.DERIVED, "MeV->J")
        self.audit.set("hbar_eff", h_eff, "J*s", Provenance.DERIVED, "Lambda_J * t_tick")
        return h_eff

    def emergent_G(self) -> float:
        c = self.audit.get("c")
        n = self.audit.get("n_fineness")
        eta = self.mec_eta_macro()
        h_eff = self.emergent_hbar()
        G_em = (c ** 3) / (n * eta * h_eff)
        self.audit.set("G_em", G_em, "m^3/(kg*s^2)", Provenance.DERIVED, "c^3/(n*eta*h)")
        return G_em

    # --- Control: 6.65 keV residual self-energy path ---
    def delta_me_keV_control(self) -> float:
        # δm_e = (α/π) m_e ln(Λcaus / m_e)   [in energy units]
        # We'll compute δE = (α/π) m_e c^2 ln(Λ/Ee)
        alpha = self.audit.get("alpha_CODATA")
        m_e   = self.audit.get("m_e")
        c     = self.audit.get("c")
        Lam_MeV = self.audit.get("Lambda_causal_MeV")
        # electron rest energy in MeV: m_e c^2 / (1 MeV)
        E_e_J = m_e * c*c
        E_e_MeV = E_e_J / self.MeV_to_J(1.0)
        # log argument
        ln = math.log(Lam_MeV / E_e_MeV)
        dE_MeV = (alpha / math.pi) * E_e_MeV * ln
        dE_keV = dE_MeV * 1000.0
        self.audit.set("E_e_MeV", E_e_MeV, "MeV", Provenance.DERIVED, "m_e c^2")
        self.audit.set("ln(Lam/Ee)", ln, "1", Provenance.DERIVED, "log ratio")
        self.audit.set("deltaE_e_keV", dE_keV, "keV", Provenance.DERIVED, "QED-control with causal cutoff")
        return dE_keV

# -----------------------------
# 5) AI exploration helpers
# -----------------------------
def rel_error(x: float, ref: float) -> float:
    return (x - ref) / ref

def score_match(x: float, ref: float, tol_rel: float) -> float:
    # 1.0 perfect, 0.0 at tol, negative if worse
    return 1.0 - abs(rel_error(x, ref)) / tol_rel

@dataclass
class ExperimentResult:
    name: str
    metrics: Dict[str, float]
    notes: str = ""

@dataclass
class AILab:
    audit: Audit
    core: EgyptExactCore
    orbit: OrbitGravity
    ev: ElectronVacuum

    def run_core_checks(self) -> List[ExperimentResult]:
        out: List[ExperimentResult] = []

        # Check 1: hbar_eff vs CODATA
        h_eff = self.ev.emergent_hbar()
        h_ref = self.audit.get("hbar_CODATA")
        out.append(ExperimentResult(
            name="hbar_eff_vs_CODATA",
            metrics={
                "hbar_eff": h_eff,
                "hbar_ref": h_ref,
                "rel_err": rel_error(h_eff, h_ref),
                "score_0p5pct": score_match(h_eff, h_ref, tol_rel=0.005),
            },
            notes="emergent ħ from causal tick"
        ))

        # Check 2: G_em vs CODATA
        G_em = self.ev.emergent_G()
        G_ref = self.audit.get("G_CODATA")
        out.append(ExperimentResult(
            name="G_em_vs_CODATA",
            metrics={
                "G_em": G_em,
                "G_ref": G_ref,
                "rel_err": rel_error(G_em, G_ref),
                "score_2pct": score_match(G_em, G_ref, tol_rel=0.02),
            },
            notes="emergent G from n, eta_macro, ħ"
        ))

        # Check 3: deltaE_e_keV control (~6.65 keV target in your paper)
        dE_keV = self.ev.delta_me_keV_control()
        out.append(ExperimentResult(
            name="deltaE_e_control",
            metrics={
                "deltaE_e_keV": dE_keV,
                "target_keV": 6.65,
                "abs_err_keV": (dE_keV - 6.65),
            },
            notes="control calculation: QED-like log with causal cutoff"
        ))

        return out

    def sweep(self,
              param_name: str,
              lo: float,
              hi: float,
              n: int,
              objective: Callable[[], float]) -> Tuple[float, float]:
        # returns (best_param, best_obj)
        original = self.audit.get(param_name)
        best_p = original
        best_v = -1e99

        for i in range(n):
            p = lo + (hi - lo) * (i / (n - 1))
            self.audit.values[param_name].value = p  # mutate
            try:
                v = objective()
            except Exception:
                v = -1e99
            if v > best_v:
                best_v, best_p = v, p

        # restore
        self.audit.values[param_name].value = original
        return best_p, best_v

# -----------------------------
# 6) Human-readable report
# -----------------------------
def print_results(audit: Audit, results: List[ExperimentResult]):
    print("\n=== EgyptExact / MEC AI-Lab Report ===")
    print(f"scipy.constants available: {HAVE_SCIPY}\n")

    # Key parameters
    keys = ["pi_E", "C_E", "chi", "rho_gap", "E_ent", "r_e", "Lambda_causal_MeV", "n_fineness"]
    for k in keys:
        if k in audit.values:
            print(" -", audit.describe(k))

    print("\n--- Checks ---")
    for r in results:
        print(f"\n[{r.name}] {r.notes}")
        for k, v in r.metrics.items():
            if abs(v) < 1e-2 and v != 0:
                print(f"  {k}: {v:.6e}")
            else:
                print(f"  {k}: {v:g}")

    # Derived values snapshot
    print("\n--- Derived snapshot ---")
    for k in ["eta_macro", "hbar_eff", "G_em", "deltaE_e_keV"]:
        if k in audit.values:
            print(" -", audit.describe(k))

# -----------------------------
# 7) Main entry
# -----------------------------
def main():
    audit = Audit()
    core = EgyptExactCore(audit=audit)
    orbit = OrbitGravity(audit=audit, core=core)
    ev = ElectronVacuum(audit=audit, core=core)
    lab = AILab(audit=audit, core=core, orbit=orbit, ev=ev)

    results = lab.run_core_checks()
    print_results(audit, results)

    # Example: AI "plays" — auto-sweep n_fineness to maximize (hbar score + G score)
    def objective():
        # re-run quickly using current n_fineness
        h_eff = ev.emergent_hbar()
        G_em  = ev.emergent_G()
        h_ref = audit.get("hbar_CODATA")
        G_ref = audit.get("G_CODATA")
        return score_match(h_eff, h_ref, 0.005) + score_match(G_em, G_ref, 0.02)

    best_n, best_obj = lab.sweep("n_fineness", lo=1e30, hi=1e32, n=200, objective=objective)
    print("\n--- AI sweep demo ---")
    print(f"Best n_fineness in [1e30..1e32]: {best_n:.6e}, objective={best_obj:.4f}")
    print("Note: This demonstrates exploration. For 'no-fit' mode, freeze POSTULATE parameters.")

if __name__ == "__main__":
    main()
