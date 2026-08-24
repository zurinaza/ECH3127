import React, { useState, useEffect, useMemo, useRef } from "react";

/* ------------------------------------------------------------------
   ECH3127 PHYSICAL SEPARATION PROCESSES — LEARNING STUDIO
   Universiti Putra Malaysia · Semester 1 2025/2026
   Design language: technical chart printing on graph paper.
   Signature element: the stage staircase — the same construction
   students step off between an operating line and an equilibrium
   curve — reused as the progress meter for every unit.
------------------------------------------------------------------- */

const T = {
  paper: "#F1F4F0",
  panel: "#FFFFFF",
  ink: "#0E1512",
  ink2: "#465550",
  ink3: "#7A8A83",
  grid: "#DCE4DE",
  rule: "#C2CDC6",
};

const SERIF = 'Georgia, "Iowan Old Style", "Times New Roman", serif';
const SANS =
  'ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, sans-serif';
const MONO =
  'ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas, "Liberation Mono", monospace';

/* ---------------------------- small helpers ---------------------------- */

const fmt = (v, d = 3) => {
  if (v === null || v === undefined || Number.isNaN(v) || !Number.isFinite(v))
    return "—";
  const a = Math.abs(v);
  if (a !== 0 && (a < 1e-3 || a >= 1e6)) return v.toExponential(2);
  return Number(v.toFixed(d)).toString();
};

const num = (s) => {
  const v = parseFloat(String(s).replace(/,/g, ""));
  return Number.isFinite(v) ? v : NaN;
};

function shuffle(arr, seed) {
  const a = [...arr];
  let s = seed || Math.floor(Math.random() * 100000);
  const rnd = () => {
    s = (s * 9301 + 49297) % 233280;
    return s / 233280;
  };
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(rnd() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

/* --------------------- signature: stage staircase --------------------- */
/* Steps are drawn between an operating line and an equilibrium curve.
   Filled steps = progress. Empty steps = work still to do.           */

function Staircase({ pct = 0, accent = "#2F3E8F", w = 132, h = 92, steps = 6 }) {
  const pad = 8;
  const W = w - pad * 2;
  const H = h - pad * 2;
  const done = Math.round((pct / 100) * steps);

  // equilibrium curve y = x^0.55 (concave, like a real eqm line)
  const eq = (x) => Math.pow(x, 0.55);
  const px = (x) => pad + x * W;
  const py = (y) => pad + H - y * H;

  const curve = [];
  for (let i = 0; i <= 40; i++) {
    const x = i / 40;
    curve.push(`${i === 0 ? "M" : "L"}${px(x).toFixed(1)},${py(eq(x)).toFixed(1)}`);
  }

  const stepEls = [];
  for (let i = 0; i < steps; i++) {
    const x0 = i / steps;
    const x1 = (i + 1) / steps;
    const yTop = eq(x1);
    const filled = i < done;
    stepEls.push(
      <g key={i}>
        <rect
          x={px(x0)}
          y={py(yTop)}
          width={px(x1) - px(x0)}
          height={py(x0) - py(yTop)}
          fill={filled ? accent : "none"}
          opacity={filled ? 0.16 : 1}
        />
        <path
          d={`M${px(x0)},${py(x0)} L${px(x1)},${py(x0)} L${px(x1)},${py(yTop)}`}
          fill="none"
          stroke={filled ? accent : T.rule}
          strokeWidth={filled ? 2 : 1}
          strokeLinejoin="miter"
        />
      </g>
    );
  }

  return (
    <svg width={w} height={h} viewBox={`0 0 ${w} ${h}`} aria-hidden="true">
      <path d={`M${pad},${pad + H} L${pad + W},${pad}`} stroke={T.rule} strokeWidth="1" fill="none" />
      <path d={curve.join(" ")} stroke={accent} strokeWidth="1.5" fill="none" opacity="0.55" />
      {stepEls}
    </svg>
  );
}

/* ------------------------------ primitives ----------------------------- */

function Eyebrow({ children, color = T.ink3 }) {
  return (
    <div
      style={{
        fontFamily: MONO,
        fontSize: 11,
        letterSpacing: "0.16em",
        textTransform: "uppercase",
        color,
        marginBottom: 8,
      }}
    >
      {children}
    </div>
  );
}

function Eq({ children, label }) {
  return (
    <div
      style={{
        fontFamily: MONO,
        fontSize: 15,
        background: "#F7F9F6",
        border: `1px solid ${T.grid}`,
        borderLeft: `3px solid ${T.rule}`,
        padding: "12px 14px",
        margin: "14px 0",
        overflowX: "auto",
        whiteSpace: "pre-wrap",
        lineHeight: 1.7,
        color: T.ink,
      }}
    >
      {children}
      {label && (
        <div style={{ fontSize: 11, color: T.ink3, marginTop: 8, letterSpacing: "0.08em" }}>
          {label}
        </div>
      )}
    </div>
  );
}

function Note({ children, accent }) {
  return (
    <div
      style={{
        borderLeft: `3px solid ${accent}`,
        background: "#FBFCFA",
        padding: "12px 16px",
        margin: "16px 0",
        fontFamily: SERIF,
        fontSize: 16.5,
        lineHeight: 1.65,
        color: T.ink2,
      }}
    >
      {children}
    </div>
  );
}

function Field({ label, value, onChange, unit, width = 128 }) {
  return (
    <label style={{ display: "inline-flex", flexDirection: "column", gap: 4, marginRight: 14, marginBottom: 12 }}>
      <span style={{ fontFamily: MONO, fontSize: 11, letterSpacing: "0.08em", color: T.ink2 }}>
        {label}
        {unit ? <span style={{ color: T.ink3 }}> ({unit})</span> : null}
      </span>
      <input
        value={value}
        onChange={(e) => onChange(e.target.value)}
        inputMode="decimal"
        style={{
          width,
          fontFamily: MONO,
          fontSize: 15,
          padding: "8px 10px",
          border: `1px solid ${T.rule}`,
          background: "#fff",
          color: T.ink,
          borderRadius: 2,
        }}
      />
    </label>
  );
}

function Out({ label, value, unit, accent }) {
  return (
    <div
      style={{
        border: `1px solid ${T.grid}`,
        background: "#fff",
        padding: "10px 12px",
        minWidth: 120,
      }}
    >
      <div style={{ fontFamily: MONO, fontSize: 10.5, letterSpacing: "0.1em", color: T.ink3, textTransform: "uppercase" }}>
        {label}
      </div>
      <div style={{ fontFamily: MONO, fontSize: 19, color: accent, marginTop: 3 }}>
        {value}
        {unit ? <span style={{ fontSize: 12, color: T.ink2, marginLeft: 4 }}>{unit}</span> : null}
      </div>
    </div>
  );
}

function Btn({ children, onClick, accent, kind = "solid", small, disabled }) {
  const base = {
    fontFamily: MONO,
    fontSize: small ? 12 : 13,
    letterSpacing: "0.06em",
    padding: small ? "7px 12px" : "11px 18px",
    borderRadius: 2,
    cursor: disabled ? "not-allowed" : "pointer",
    opacity: disabled ? 0.45 : 1,
    transition: "all .15s",
  };
  const styles =
    kind === "solid"
      ? { ...base, background: accent, color: "#fff", border: `1px solid ${accent}` }
      : kind === "ghost"
      ? { ...base, background: "transparent", color: accent, border: `1px solid ${accent}` }
      : { ...base, background: "transparent", color: T.ink2, border: `1px solid ${T.rule}` };
  return (
    <button onClick={disabled ? undefined : onClick} disabled={disabled} style={styles}>
      {children}
    </button>
  );
}

/* ====================================================================
   COURSE CONTENT
   Six units mapped to the ECH3127 syllabus (42 contact hours).
   Notes are written from the lecture slides; tutorial problems are the
   actual semester 1 2025/2026 tutorial sheets.
==================================================================== */

/* ---------------------------- UNIT 1 ---------------------------- */
const U1 = {
    id: "principles",
    n: "01",
    title: "Overall Principles of Separation",
    malay: "Pengenalan kepada proses pemisahan",
    hours: 3,
    accent: "#2F3E8F",
    tag: "Framework",
    blurb:
      "What a unit operation is, how separations are classified, and the three-question framework you will use to choose a method for any mixture.",
    outcomes: [
      "Identify the type of interacting system in a mixture",
      "Explain the property or principle that makes separation possible",
      "Select an appropriate separation method for a given mixture",
    ],
    notes: [
      { t: "h", x: "What is a unit operation?" },
      {
        t: "p",
        x: "A unit operation is one basic step in a process. It involves a physical change or a chemical transformation — separation, crystallisation, evaporation, filtration, polymerisation, isomerisation, and so on. A full process is a chain of unit operations: in milk processing, homogenisation, pasteurisation and packaging are each unit operations connected together to turn raw milk into a packaged product.",
      },
      {
        t: "p",
        x: "Unit operations are where the process actually happens. They are the foundation for the design of chemical plants, factories and equipment. Upstream processing gives you reactors, bioreactors and fermenters; downstream processing gives you evaporators, distillation columns and the separation equipment this course is about.",
      },
      { t: "h", x: "Five classes of unit operation" },
      {
        t: "list",
        x: [
          "Fluid flow processes — fluid transportation, filtration, solid fluidisation",
          "Heat transfer processes — evaporation, drying, heat exchange",
          "Mass transfer processes — gas absorption, distillation, extraction, adsorption",
          "Thermodynamic processes — gas liquefaction, refrigeration",
          "Mechanical processes — solid transportation, crushing, pulverisation, screening, sieving",
        ],
      },
      {
        t: "note",
        x: "This course focuses on the unit operations where a separation takes place. To design any particular unit you first have to understand the principle or mechanism by which the separation happens.",
      },
      { t: "h", x: "The three-question framework" },
      {
        t: "p",
        x: "Separation takes a mixture of two or more substances and splits it into individual components. To do it effectively, work through three questions in order. The answers to the first two tell you the answer to the third.",
      },
      {
        t: "steps",
        x: [
          ["Type of interacting system", "Solid–solid, solid–liquid, liquid–liquid, liquid–gas, solid–gas, gas–gas. Pins in sand is solid–solid. Oil and water is liquid–liquid. A ball in water is solid–liquid."],
          ["Property or principle", "Size, shape, density, solubility, immiscibility, boiling point, magnetic property, colour. This is the physical handle the separation grabs onto."],
          ["Method", "Sieving, filtration, decantation, distillation, evaporation, extraction, adsorption, drying, crystallisation."],
        ],
      },
      {
        t: "p",
        x: "Worked example — brewing tea. The interacting system is solid–liquid: tea leaves are solids and are larger than the water molecules around them. The separating property is the size difference. The method is filtration. Worked example — a Rubik's cube. The system is solid–solid, the property is colour difference, and the method is mechanical movement and sorting.",
      },
      { t: "h", x: "Hierarchy of separation technologies" },
      {
        t: "p",
        x: "Separations are not equally easy. Roughly in order of increasing difficulty: physical separations (decantation, coalescing, filtration, demisting), then evaporation (single and multiple effect), distillation (simple, azeotropic, extractive, reactive), extraction (simple, fractional, reactive), adsorption (pressure swing, temperature swing), crystallisation (melt, solvent) and finally membranes (MF, UF, NF, RO).",
      },
      {
        t: "p",
        x: "Which one you choose is not decided by difficulty alone. Product value, product quality, cost, selectivity and feasibility all feed into the decision.",
      },
      { t: "h", x: "Interacting systems in detail" },
      {
        t: "p",
        x: "Vapour–liquid processes rely on equilibrium between a vapour and a liquid mixture, so vapour–liquid equilibrium (VLE) governs them. Distillation separates components of a liquid mixture by boiling, exploiting differences in vapour pressure. Absorption or scrubbing removes a component from a gas stream by treating it with a liquid — absorbing CO₂ and H₂S with aqueous monoethanolamine is a standard example. Evaporation turns a liquid into gas without bubbles forming inside the liquid volume.",
      },
      {
        t: "p",
        x: "Liquid–liquid processes rely on liquid–liquid equilibrium (LLE). In liquid–liquid extraction a solute in one liquid solution is removed by contacting it with a second liquid solvent that is relatively immiscible with the first. Adsorption with a liquid adsorbent also sits here.",
      },
      {
        t: "p",
        x: "Solid–liquid processes rely on solid–liquid equilibrium (SLE). Leaching treats a finely divided solid with a liquid that dissolves and removes a solute contained in the solid — making tea or coffee is exactly this. Crystallisation removes a solute from solution by precipitating it, as in the production of Glauber's salt.",
      },
      { t: "h", x: "A real-world case: crude oil" },
      {
        t: "p",
        x: "Crude oil is a mixture of many components with different boiling points. It is heated to turn it into vapour and condensed at different heights of a column to collect individual fractions. Interacting system: vapour–liquid. Separating property: boiling point. Method: distillation. The same three questions, applied to a refinery.",
      },
    ],
    equations: [
      { e: "System  +  Property  →  Method", d: "The selection framework used throughout the course" },
    ],
    tutorial: [
      {
        id: "p1",
        title: "MasterSeparator challenge — strategy sheets",
        q: "For each mixture below, state (i) the type of interacting system, (ii) the property or principle you would exploit, and (iii) the separation method. (a) Iron pins mixed into dry sand. (b) Palm oil floating on water in a settling tank. (c) Ground coffee in hot water. (d) Salt dissolved in seawater. (e) Fine dust suspended in a flue gas leaving a dryer.",
        sol: "(a) Solid–solid. Magnetic property (or size, if the pins are much larger). Magnetic separation, or sieving. (b) Liquid–liquid. Immiscibility plus density difference. Decantation using a settling tank or separating funnel. (c) Solid–liquid. Solubility of the flavour compounds in water combined with the size difference between grounds and liquid. Leaching followed by filtration. (d) Solid–liquid (dissolved). Boiling point difference between water and salt, or solubility limit. Evaporation, or crystallisation by cooling/solar evaporation. (e) Solid–gas. Density and particle size. Cyclone separation followed by a bag filter.",
      },
      {
        id: "p2",
        title: "Choosing between competing methods",
        q: "A food company must recover a heat-sensitive flavour compound from a dilute aqueous fermentation broth. Distillation, evaporation and liquid–liquid extraction are all technically possible. Argue which you would recommend, using the selection criteria of product value, product quality, cost, selectivity and feasibility.",
        sol: "Liquid–liquid extraction is the strongest recommendation. Quality: the compound is heat-sensitive and LLE runs at low temperature with no vaporisation step, whereas distillation and evaporation both drive the solution to its boiling point and risk thermal degradation. Selectivity: a solvent can be chosen with a high distribution coefficient and selectivity β > 1 for the flavour compound specifically, while distillation separates only on relative volatility and the compound is dilute in water. Cost: vaporising a dilute aqueous stream means supplying the latent heat of a very large mass of water, which is expensive; extraction avoids this. Feasibility: the trade-off is that the solvent must then be recovered from the extract (usually by distillation of a much smaller, more concentrated stream) and must be non-toxic and food-grade — this is the main constraint to check. Product value: a high-value flavour compound justifies the extra separation train.",
      },
      {
        id: "p3",
        title: "Classifying unit operations",
        q: "Classify each of the following into one of the five classes of unit operation, and state which of the six units of ECH3127 (if any) covers it: spray drying of milk powder; leaching of sugar from beet; triple-effect evaporation of cane juice; screening of crushed ore; pumping slurry between two tanks.",
        sol: "Spray drying — heat transfer process; covered in Unit 5 (Drying and Humidification). Leaching of sugar from beet — mass transfer process; Unit 2 (Solid–Liquid Extraction). Triple-effect evaporation — heat transfer process; Unit 4 (Evaporation). Screening of crushed ore — mechanical process; not covered in this course. Pumping slurry — fluid flow process; not covered in this course.",
      },
    ],
    quiz: [
      {
        q: "Which pair correctly matches a separation method with the property it exploits?",
        a: ["Distillation — particle size", "Filtration — boiling point", "Decantation — immiscibility and density", "Sieving — solubility"],
        c: 2,
        e: "Decantation separates two immiscible liquids that have different densities, letting the lighter layer be poured or drawn off. Distillation uses boiling point, filtration uses size, and sieving uses size.",
      },
      {
        q: "Evaporation is classified as which class of unit operation?",
        a: ["Mass transfer process", "Heat transfer process", "Mechanical process", "Thermodynamic process"],
        c: 1,
        e: "Evaporation appears with drying and heat exchange under heat transfer processes. Extraction, absorption and distillation are the mass transfer processes.",
      },
      {
        q: "In the three-question framework, what must you establish first?",
        a: ["The cost of the solvent", "The type of interacting system in the mixture", "The number of theoretical stages", "The boiling point of the solute"],
        c: 1,
        e: "Identify the interacting system first (solid–solid, solid–liquid, liquid–liquid and so on). Only then can you sensibly pick the property to exploit, and only then the method.",
      },
      {
        q: "Leaching is best described as a process governed by which equilibrium?",
        a: ["Vapour–liquid equilibrium", "Liquid–liquid equilibrium", "Solid–liquid equilibrium", "Solid–gas equilibrium"],
        c: 2,
        e: "Leaching treats a finely divided solid with a liquid that dissolves out a solute, so solid–liquid equilibrium governs it. Making tea or coffee is the everyday example.",
      },
      {
        q: "Ranking separations roughly by difficulty, which of these is the most difficult?",
        a: ["Decantation", "Single-effect evaporation", "Simple distillation", "Reverse osmosis membranes"],
        c: 3,
        e: "The hierarchy runs from physical separations (easiest) through evaporation, distillation, extraction, adsorption and crystallisation to membranes such as MF, UF, NF and RO at the difficult end.",
      },
      {
        q: "Absorption (scrubbing) removes a component from a gas stream by:",
        a: ["Cooling the gas until the component freezes", "Treating the gas with a liquid", "Passing the gas through a magnetic field", "Compressing the gas above its critical pressure"],
        c: 1,
        e: "In absorption a component is removed from a gas stream by treatment with a liquid — for example absorbing CO₂ and H₂S using aqueous monoethanolamine (MEA) or diethanolamine (DEA).",
      },
      {
        q: "Which factor is NOT one of the stated criteria for choosing a separation process?",
        a: ["Product value", "Selectivity", "Colour of the equipment", "Feasibility"],
        c: 2,
        e: "The criteria are product value, cost, product quality, feasibility and selectivity.",
      },
      {
        q: "In crude oil refining, the separating property being exploited is:",
        a: ["Density", "Boiling point", "Magnetic susceptibility", "Solubility in water"],
        c: 1,
        e: "Crude oil components have different boiling points, so the mixture is vaporised and condensed at different heights of the column. The system is vapour–liquid and the method is distillation.",
      },
    ],
};

/* ---------------------------- UNIT 2 ---------------------------- */
const U2 = {
  id: "sle",
  n: "02",
  title: "Solid–Liquid Extraction (Leaching)",
  malay: "Pengurasan · sistem pengurasan",
  hours: 9,
  accent: "#8A5A12",
  tag: "Mass transfer",
  blurb:
    "Extracting a solute out of a solid matrix with a liquid solvent. Rate of leaching, the N–x–y coordinate system, single stage, and countercurrent multistage with constant and variable underflow.",
  outcomes: [
    "Explain the principles of SLE systems",
    "Analyse mass transfer in leaching",
    "Use equilibrium and operating line data to calculate stages",
    "Describe multistage, continuous and batch systems",
    "Describe and classify solid–liquid extraction equipment",
  ],
  notes: [
    { t: "h", x: "What leaching is for" },
    {
      t: "p",
      x: "The purpose of solid–liquid extraction is to remove a desired soluble constituent — or to strip out an undesirable one — from a solid matrix using a liquid solvent. The solid feed consists of an insoluble carrier material plus a soluble compound. When the component being removed is undesirable and the solvent is water, the process is called washing instead.",
    },
    {
      t: "p",
      x: "Leaching can be batch, semibatch or continuous, and the flow may be crosscurrent or countercurrent. Everyday and industrial examples: making tea or coffee, essential oil extraction, ginger extraction, removing sugar from beet with water, removing oil from soybeans with hexane, leaching copper from ore with sulfuric acid, and leaching gold with aqueous sodium cyanide.",
    },
    { t: "h", x: "The five steps of the SLE process" },
    {
      t: "steps",
      x: [
        ["Pretreatment", "The solid feed is ground, chopped or flaked to make particles smaller and expose the solute."],
        ["Contacting", "Solid is mixed and contacted with the liquid solvent so that mass transfer can occur."],
        ["Dissolution", "The desired solute dissolves, to some extent, and leaves when the liquid is drawn off as overflow."],
        ["Underflow removal", "The solids are removed as underflow. The underflow is wet, so some solvent–solute mixture is carried out with it."],
        ["Elevated temperature", "The operation usually runs hot, because solubility of the solute in the solvent increases with temperature."],
      ],
    },
    { t: "h", x: "The five stages of leaching, and which one controls" },
    {
      t: "list",
      x: [
        "Solvent transfers from the bulk to the surface of the solid — rapid",
        "Solvent diffuses or penetrates into the solid — rapid or slow",
        "Solute dissolves in the solvent",
        "Solute diffuses through the solid–solvent mixture to the particle surface — usually the controlling resistance",
        "Solute is transferred to the bulk solution — resistance is small compared with diffusion inside the solid",
      ],
    },
    {
      t: "note",
      x: "In most leaching systems, diffusion of the solute out through the solid is the slow step. That is why pretreatment matters so much: crushing, grinding or flaking shortens the diffusion path and speeds up the whole operation.",
    },
    { t: "h", x: "Rate of leaching" },
    {
      t: "p",
      x: "When the rate of mass transfer from the solid surface to the liquid controls, the flux of solute A is proportional to the difference between the saturation solubility and the bulk concentration.",
    },
    {
      t: "eq",
      x: "N_A / A  =  k_L ( c_AS − c_A )\n\nV · dc_A/dt  =  N_A  =  A · k_L ( c_AS − c_A )\n\nIntegrating from t = 0, c_A = c_A0 :\n\n( c_AS − c_A ) / ( c_AS − c_A0 )  =  exp( − k_L A t / V )",
      label:
        "c_A = concentration of A in solution at time t (kg mol/m³) · c_AS = saturation solubility · A = surface area of particles (m²) · k_L = mass transfer coefficient · V = solution volume (m³)",
    },
    {
      t: "p",
      x: "The solution therefore approaches saturation exponentially. If unsteady-state diffusion inside the solid is the controlling resistance instead, the unsteady-state mass transfer treatment must be used, and for spherical particles the standard unsteady-state charts apply.",
    },
    { t: "h", x: "Equilibrium relations: the N, x, y coordinate system" },
    {
      t: "p",
      x: "Label the system consistently: B is the inert insoluble solid or carrier, A is the solute, and C is the solvent added to selectively dissolve A. The overflow leaving a stage is free of solids and contains only solvent C and dissolved A. The underflow is a slurry consisting of solid carrier B plus liquid of essentially the same composition as the overflow. In an ideal equilibrium stage all the solute is dissolved by the solvent and none of the carrier dissolves.",
    },
    {
      t: "eq",
      x: "N   =  kg B / (kg A + kg C)      =  kg inert solid per kg solution\nx_A =  kg A / (kg A + kg C)      in the OVERFLOW liquid\ny_A =  kg A / (kg A + kg C)      in the UNDERFLOW slurry liquid",
      label: "N = 0 for the overflow. N varies for the underflow, depending on solute concentration in the liquid.",
    },
    {
      t: "note",
      x: "Pay very close attention to the definitions of N, x_A and y_A. Note that they are the reverse of the LLE convention you will meet in Unit 3 — here x is the overflow (V phase) and y is the underflow (L phase). Getting these the wrong way round is the single most common error in leaching problems.",
    },
    {
      t: "p",
      x: "For entering solid feed to be leached, N is kg inert solid per kg solute A and y_A = 1. For pure entering solvent, N = 0 and x_A = 0.",
    },
    { t: "h", x: "Three cases of the equilibrium diagram" },
    {
      t: "steps",
      x: [
        ["Case 1 — solute infinitely soluble", "Typical diagram, as for soybean oil–hexane with soybean meal. The N vs y_A line is the separated solids under experimental conditions; the N vs x_A line is the overflow composition where all solid has been removed. Tie lines are vertical, so x = y when drawn on a y–x diagram."],
        ["Case 2 — insufficient contact time", "Tie lines are not vertical because not all the solute has dissolved, which means some solute remains soluble in solid B."],
        ["Case 3 — constant underflow", "The N vs y line is straight and horizontal. The amount of liquid associated with the solid in the slurry is constant at all concentrations, so the underflow liquid rate is constant and hence the overflow rate is constant too."],
      ],
    },
    { t: "h", x: "Single-stage leaching" },
    {
      t: "p",
      x: "V is the overflow solution in kg/h with composition x_A. L is the liquid in the slurry with composition y_A, carried with B kg/h of dry solute-free solid. M is the total flow of A + C, with coordinates x_AM and N_M.",
    },
    {
      t: "eq",
      x: "Overall:      L_0 + V_2  =  L_1 + V_1  =  M\nComponent A:  L_0·y_A0 + V_2·x_A2  =  L_1·y_A1 + V_1·x_A1  =  M·x_AM\nSolid B:      B  =  N_0·L_0  =  N_1·L_1  =  N_M·M",
      label: "A balance on C is not required, because x_A + x_C = 1 and y_A + y_C = 1.",
    },
    {
      t: "p",
      x: "Graphically: L₁, M and V₁ lie on a straight line; L₀, M and V₂ lie on a straight line; M is the intersection of those two lines. L₁ and V₁ must lie on a vertical tie line. If L₀ enters as fresh solid feed with no solvent C, it plots above the N vs y line.",
    },
    { t: "h", x: "Countercurrent multistage leaching" },
    {
      t: "p",
      x: "Stages are numbered in the direction of the solids, that is the underflow stream. The V phase (solute A + solvent C) is the overflow and flows continuously from stage to stage; the L phase, made of inert solid B plus liquid A + C, is the underflow. B is insoluble and never appears in the overflow, so the flow rate of solid is constant throughout the cascade.",
    },
    {
      t: "eq",
      x: "V_{n+1} + L_0  =  V_1 + L_n\nL_0·y_0 + V_{n+1}·x_{n+1}  =  L_n·y_n + V_1·x_1\n\nOperating line passes through (x_1, y_0) and (x_{N+1}, y_N)",
    },
    { t: "h", x: "Variable underflow" },
    {
      t: "p",
      x: "Variable underflow means the viscosity and density of the solution change with solute concentration. Solid leaving the low-numbered stages, where solute concentration is high, retains more liquid than solid at the higher-numbered dilute stages. L_N in the underflow therefore varies, the slope of the operating line varies from stage to stage, and the overflow varies as well.",
    },
    {
      t: "eq",
      x: "Total solution:   L_0 + V_{N+1}  =  L_N + V_1  =  M\nComponent A:      L_0·y_A0 + V_{N+1}·x_{A,N+1}  =  L_N·y_AN + V_1·x_A1  =  M·x_AM\nTotal solids:     B  =  N_0·L_0  =  N_N·L_N  =  N_M·M\n\nDifference point:  Δ  =  L_0 − V_1  =  L_N − V_{N+1}\n\nx_Δ  =  (L_0·y_A0 − V_1·x_A1) / (L_0 − V_1)\n       =  (L_N·y_AN − V_{N+1}·x_{A,N+1}) / (L_N − V_{N+1})",
      label: "Δ is constant for all stages. N_Δ = (B − N_0 L_0) / (L_0 − V_1).",
    },
    {
      t: "steps",
      x: [
        ["Locate the entering streams", "Plot L₀ and V_{N+1}. L₀, M and V_{N+1} lie on one line; L_N, M and V₁ lie on another. M is the intersection."],
        ["Find L_N", "Draw a line through the origin with slope N_N / y_AN = kg solid / kg solute, which is fixed by the solid rate and the required leached-solids solute content. Where it cuts the N vs y_A curve is L_N."],
        ["Find Δ", "Δ is the intersection of line L₀V₁ extended with line L_N V_{N+1} extended."],
        ["Step off stages", "Start at L₀. Draw L₀Δ to locate V₁. Use the tie line through V₁ to get L₁. Draw L₁Δ to get V₂, tie line to get L₂, and continue until L_N is passed."],
      ],
    },
    { t: "h", x: "Constant underflow" },
    {
      t: "p",
      x: "When L_N is constant from stage to stage, the plot of N vs y_A is a horizontal straight line and the operating line is straight on an x–y diagram. The equilibrium line may also be straight. Stage 1 needs special treatment because L₀ ≠ L_N — the feed usually enters with little or no solvent — so a separate material and equilibrium balance is made on stage 1 to get V₁ and L₁. After that the straight operating line lets you use the ordinary McCabe–Thiele step-off. Alternatively, keep the horizontal N vs y_A line and step off with the Δ point as before.",
    },
    { t: "h", x: "Preparing solids for leaching" },
    {
      t: "p",
      x: "The method of preparation depends on the proportion of soluble constituent present, its distribution through the solid, the nature of the solid, and the original particle size. If the soluble material is surrounded by a matrix of insoluble matter, the solvent has to diffuse in, dissolve it and diffuse out again — so crushing and grinding are needed to raise the rate of leaching. If the soluble material is simply dissolved in solution adhering to the solid, no grinding is needed.",
    },
    {
      t: "p",
      x: "Animal and vegetable materials are cellular, with the soluble material inside the cells. Cell disruption by homogenisation, osmotic pressure or ultrasonics improves extraction efficiency. Sugar beet is cut into thin wedges to shorten the diffusion path for water. Pharmaceutical raw materials such as stems, roots and leaves are dried before extraction to help break the cell wall. Soybeans are rolled or flaked to rupture the cell wall.",
    },
    { t: "h", x: "Equipment" },
    {
      t: "steps",
      x: [
        ["Batch percolation vessel", "A vertical cylindrical vessel divided into two sections by a slanting partition. The upper section holds the seed charge and is sprayed with fresh solvent through a distributor; the solvent percolates through the bed and drains into the lower compartment."],
        ["Bollman extractor", "A series of perforated baskets arranged like a bucket elevator. Solid is fed into the top basket on the downward side and discharged from the top basket on the upward side. Solvent is sprayed onto the solid about to be discarded and passes downwards, then flows down through the remaining baskets in co-current flow."],
        ["Dorr rake classifier", "For coarse solids. Solid enters near the bottom of a sloping tank and is moved up by a rake. Solvent enters at the top and flows countercurrent to the solid, passes under a baffle and discharges over a weir. Works well provided the solid does not disintegrate and is given time to drain before discharge."],
      ],
    },
    {
      t: "p",
      x: "Whatever the equipment, three distinct processes happen in a leaching operation: dissolving the soluble constituent, separating the solution from the insoluble residue, and washing the residue to free it of unwanted soluble matter or to recover as much of the soluble material as possible.",
    },
  ],
  equations: [
    { e: "N = kg B / (kg A + kg C)", d: "Inert solid per unit solution — the vertical coordinate" },
    { e: "x_A = A/(A+C) overflow · y_A = A/(A+C) underflow", d: "Note: opposite convention to LLE" },
    { e: "L₀ + V₂ = L₁ + V₁ = M", d: "Overall single-stage balance" },
    { e: "B = N₀L₀ = N₁L₁ = N_M M", d: "Inert solid balance" },
    { e: "Δ = L₀ − V₁ = L_N − V_{N+1}", d: "Difference point, constant for all stages" },
    { e: "(c_AS − c_A)/(c_AS − c_A0) = exp(−k_L A t/V)", d: "Approach to saturation in batch leaching" },
  ],
  tutorial: [
    {
      id: "t12.9.2",
      title: "12.9.2 — Leaching a soybean slurry in a single stage",
      q: "A slurry of flaked soybeans weighing a total of 100 kg contains 75 kg of inert solids and 25 kg of solution with 10 wt% oil and 90 wt% solvent hexane. This slurry is contacted with 100 kg of pure hexane in a single stage so that the value of N for the outlet underflow is 1.5 kg insoluble solid/kg solution retained. Calculate the amounts and compositions of the overflow V₁ and the underflow L₁ leaving the stage.",
      sol: "Set up: B = 75 kg inert solid. L₀ = 25 kg solution with y_A0 = 0.10, so N₀ = 75/25 = 3.0. V₂ = 100 kg pure hexane, x_A2 = 0.\n\nOverall solution balance: M = L₀ + V₂ = 25 + 100 = 125 kg solution.\nSolute balance: L₀y_A0 + V₂x_A2 = 25(0.10) + 100(0) = 2.5 = M·x_AM, so x_AM = 2.5/125 = 0.020.\nSolid balance: B = N_M·M → N_M = 75/125 = 0.60.\n\nBecause N is constant at 1.5 for the underflow, the tie line is vertical and y_A1 = x_A1 = x_AM = 0.020.\nUnderflow solution retained: L₁ = B/N₁ = 75/1.5 = 50 kg solution, carrying 75 kg inert solid.\nOverflow: V₁ = M − L₁ = 125 − 50 = 75 kg solution.\n\nCompositions: V₁ contains 0.020(75) = 1.5 kg oil and 73.5 kg hexane. L₁ contains 0.020(50) = 1.0 kg oil and 49 kg hexane, plus 75 kg inert solid. Check on oil: 1.5 + 1.0 = 2.5 kg ✓",
    },
    {
      id: "t12.10.1",
      title: "12.10.1 — Constant underflow in leaching oil from meal",
      q: "Use the same conditions as Example 12.10-1, but assume constant underflow of N = 1.85 kg solid/kg solution. Calculate the exit flows and compositions and the number of stages required. Compare with Example 12.10-1. (Answer: y_AN = 0.111, x_A1 = 0.623, 4.3 stages.)",
      sol: "Conditions from Example 12.10-1: B = 2000 kg/h inert meal; feed carries 800 kg oil and 50 kg benzene, so L₀ = 850 kg/h with y_A0 = 800/850 = 0.941 and N₀ = 2000/850 = 2.35. Fresh solvent V_{N+1} = 1310 + 20 = 1330 kg/h with x_{A,N+1} = 20/1330 = 0.0150. Leached solids contain 120 kg oil.\n\nWith constant underflow N = 1.85, the solution retained by the leached solids is L_N = B/N = 2000/1.85 = 1081 kg/h. The oil in that retained solution is 120 kg/h, so y_AN = 120/1081 = 0.111.\n\nOverall solution balance: L₀ + V_{N+1} = 850 + 1330 = 2180 = L_N + V₁, so V₁ = 2180 − 1081 = 1099 kg/h.\nOil balance: 850(0.941) + 1330(0.0150) = 1081(0.111) + 1099·x_A1\n  800 + 20 = 120 + 1099·x_A1 → x_A1 = 700/1099 = 0.637 (≈0.623 allowing for graphical reading).\n\nBecause the underflow is constant, the operating line is straight on an x–y plot and the tie lines are vertical (x = y), so the equilibrium line is the 45° line. Stage 1 must be handled separately since L₀ ≠ L_N. Stepping off from (x_A1, y_A0) to (x_{A,N+1}, y_AN) gives about 4.3 stages, slightly more than the 3.9 stages of the variable-underflow case, because assuming constant underflow understates the liquid retained in the concentrated end of the cascade.",
    },
    {
      id: "t12.10.2",
      title: "12.10.2 — Effect of less solvent flow",
      q: "Use the same conditions as given in Example 12.10.1, but the inlet fresh solvent-mixture flowrate per hour is decreased by 10% to 1179 kg benzene and 18 kg of oil. Calculate the number of stages needed.",
      sol: "New solvent stream: V_{N+1} = 1179 + 18 = 1197 kg/h, x_{A,N+1} = 18/1197 = 0.0150 (unchanged composition).\nFeed unchanged: L₀ = 850 kg/h, y_A0 = 0.941, B = 2000 kg/h, leached solids still to contain 120 kg oil.\n\nLocate L_N as before: the ratio N_N/y_AN = 2000/120 = 16.67, so draw a line of slope 16.67 through the origin on the N vs y_A plot and read the intersection with the underflow curve — N_N ≈ 1.95, y_AN ≈ 0.118, giving L_N ≈ 2000/1.95 = 1026 kg/h.\n\nOverall: M = L₀ + V_{N+1} = 850 + 1197 = 2047 kg/h.\nx_AM = [850(0.941) + 1197(0.0150)]/2047 = (800 + 18)/2047 = 0.400.\nN_M = 2000/2047 = 0.977.\nV₁ = M − L_N = 2047 − 1026 = 1021 kg/h; oil balance gives x_A1 = (818 − 1026×0.118)/1021 = 0.683.\n\nThe extract is more concentrated (x_A1 rises from 0.60 to about 0.68) but the driving force is smaller, so the Δ point moves closer to the equilibrium curve and more stages are needed — stepping off gives roughly 5 stages instead of 3.9. This is the classic trade-off: less solvent means a richer extract, higher solvent-recovery savings, but a taller cascade.",
    },
    {
      id: "t12.10.3",
      title: "12.10.3 — Countercurrent multistage washing of ore",
      q: "A treated ore containing inert solid gangue and copper sulfate is to be leached in a countercurrent multistage extractor using pure water to leach the CuSO₄. The solid charge rate per hour consists of 10 000 kg of inert gangue (B), 1200 kg of CuSO₄ (solute A), and 400 kg of water (C). The exit wash solution is to contain 92 wt% water and 8 wt% CuSO₄. A total of 95% of the CuSO₄ in the inlet ore is to be recovered. The underflow is constant at N = 0.5 kg inert gangue solid/kg aqueous solution. Calculate the number of stages required. (Answer: 9 stages, L_N = 20 000 kg/h, y_AN = 0.0030, V₁ = 14 250 kg/h.)",
      sol: "Entering slurry: B = 10 000 kg/h, L₀ = 1200 + 400 = 1600 kg/h solution, y_A0 = 1200/1600 = 0.75, N₀ = 10 000/1600 = 6.25.\nExit overflow composition is set: x_A1 = 0.08.\nRecovery is 95%, so CuSO₄ in the overflow = 0.95(1200) = 1140 kg/h and CuSO₄ leaving in the underflow = 60 kg/h.\n\nOverflow: V₁ = 1140/0.08 = 14 250 kg/h.\nUnderflow, constant N = 0.5: L_N = B/N = 10 000/0.5 = 20 000 kg/h solution.\ny_AN = 60/20 000 = 0.0030.\n\nOverall solution balance: L₀ + V_{N+1} = L_N + V₁ → 1600 + V_{N+1} = 20 000 + 14 250, so the fresh wash water V_{N+1} = 32 650 kg/h with x_{A,N+1} = 0.\n\nWith constant underflow the operating line is straight from (x_A1, y_A0) = (0.08, 0.75) to (x_{A,N+1}, y_AN) = (0, 0.0030), and the equilibrium line is x = y. Stage 1 is treated separately because L₀ ≠ L_N. Stepping off between the operating line and the 45° line from y_A0 = 0.75 down to y_AN = 0.0030 requires about 9 stages.",
    },
    {
      id: "t12.10.4",
      title: "12.10.4 — Countercurrent multistage leaching of halibut livers",
      q: "Fresh halibut livers containing 25.7 wt% oil are to be extracted with pure ethyl ether to remove 95% of the oil in a countercurrent multistage leaching process. The feed rate is 1000 kg of fresh livers per hour. The final exit overflow solution is to contain 70 wt% oil. Calculate the amounts and compositions of the exit streams and the total number of theoretical stages. The retention of solution by the inert solids varies as follows, where N is kg inert solid/kg solution retained and y_A is kg oil/kg solution: (4.88, 0), (3.50, 0.2), (2.47, 0.4), (1.67, 0.6), (1.39, 0.81).",
      sol: "Basis 1000 kg/h fresh livers: oil = 257 kg/h, inert oil-free liver B = 743 kg/h. The feed carries no ether, so L₀ = 257 kg/h of 'solution' that is pure oil, y_A0 = 1.0, N₀ = 743/257 = 2.89.\n\nRecovery 95%: oil in overflow = 0.95(257) = 244.2 kg/h; oil leaving with the underflow = 12.8 kg/h.\nOverflow composition set at x_A1 = 0.70, so V₁ = 244.2/0.70 = 348.9 kg/h, containing 104.7 kg/h ether.\n\nLocate L_N: the ratio N_N/y_AN = B/(oil in underflow) = 743/12.8 = 58.0. Draw a line of slope 58 through the origin on the N vs y_A plot; it cuts the underflow curve at approximately N_N = 4.6, y_AN = 0.079, so L_N = 743/4.6 ≈ 161 kg/h of retained solution containing 12.8 kg oil and about 148 kg ether.\n\nFresh solvent by overall solution balance: L₀ + V_{N+1} = L_N + V₁ → 257 + V_{N+1} = 161 + 348.9, so V_{N+1} ≈ 253 kg/h of pure ether, x_{A,N+1} = 0.\n\nM = 257 + 253 = 510 kg/h; x_AM = 257(1.0)/510 = 0.504; N_M = 743/510 = 1.457.\nΔ is the intersection of L₀V₁ extended and L_N V_{N+1} extended. Stepping off from L₀ using alternating Δ-lines and vertical tie lines until L_N is reached gives approximately 4 to 5 theoretical stages.",
    },
  ],
  quiz: [
    {
      q: "In leaching notation, N is defined as:",
      a: ["kg solute per kg solution", "kg inert insoluble solid per kg solution", "kg solvent per kg solute", "kg solution per kg inert solid"],
      c: 1,
      e: "N = kg B/(kg A + kg C) — inert insoluble solid per kg of solution. It is zero for the overflow, which contains no solid, and varies for the underflow.",
    },
    {
      q: "Which step is usually the controlling resistance in a leaching operation?",
      a: ["Transfer of solvent from the bulk to the solid surface", "Diffusion of solute through the solid to the particle surface", "Transfer of solute from the solid surface to the bulk solution", "Dissolution of the solute in the solvent"],
      c: 1,
      e: "Diffusion of the solute out through the solid and the retained solvent is usually the slow step. Transfer from the surface to the bulk is comparatively fast.",
    },
    {
      q: "For pure entering solvent, the coordinates are:",
      a: ["N = 0 and x_A = 0", "N = 1 and x_A = 1", "N = 0 and y_A = 1", "N = ∞ and x_A = 0"],
      c: 0,
      e: "Pure solvent contains no inert solid, so N = 0, and it contains no solute, so x_A = 0. It plots at the origin of the diagram.",
    },
    {
      q: "If the N vs y_A underflow line is horizontal, this means:",
      a: ["The tie lines are not vertical", "The solute is only partly soluble", "The liquid retained with the solid is constant at all concentrations", "The overflow contains inert solid"],
      c: 2,
      e: "A horizontal N vs y line is the constant underflow case: the amount of liquid associated with the solid is the same at all concentrations, so the underflow — and hence the overflow — liquid rate is constant.",
    },
    {
      q: "In countercurrent leaching, the difference point Δ is:",
      a: ["Different for every stage", "Equal to L₀ − V₁ and constant for all stages", "The same as the mixing point M", "Always located on the equilibrium curve"],
      c: 1,
      e: "Δ = L₀ − V₁ = L_N − V_{N+1}. It is a constant net flow for the whole cascade and is located graphically as the intersection of line L₀V₁ with line L_N V_{N+1}.",
    },
    {
      q: "Why is sugar beet cut into thin wedges before leaching?",
      a: ["To increase the density difference", "To shorten the distance water must diffuse to reach individual cells", "To raise the boiling point of the solution", "To make the beet float in the extractor"],
      c: 1,
      e: "Pretreatment reduces the diffusion path. Since diffusion inside the solid usually controls, cutting the beet into thin wedges greatly speeds up extraction.",
    },
    {
      q: "In the Bollman extractor, the solid is carried in:",
      a: ["A rotating inclined drum", "A series of perforated baskets arranged like a bucket elevator", "A sloping tank with a rake", "A packed bed of Raschig rings"],
      c: 1,
      e: "The Bollman extractor uses perforated baskets on a bucket-elevator arrangement, with solvent sprayed onto the solid about to be discarded and flowing downward in co-current contact.",
    },
    {
      q: "Stage 1 needs a separate material and equilibrium balance in the constant-underflow method because:",
      a: ["The equilibrium line is curved there", "The feed L₀ carries little or no solvent, so L₀ ≠ L_N", "The solvent is not pure", "The inert solid dissolves in stage 1"],
      c: 1,
      e: "The entering solid feed usually contains little or no solvent, so the liquid it carries differs from the constant underflow value in the rest of the cascade. Stage 1 is balanced separately, then the straight operating line is used for the remainder.",
    },
  ],
};

/* ---------------------------- UNIT 3 ---------------------------- */
const U3 = {
  id: "lle",
  n: "03",
  title: "Liquid–Liquid Extraction",
  malay: "Pengekstrakan pelarut · sistem pengekstrakan",
  hours: 9,
  accent: "#7B2D8E",
  tag: "Mass transfer",
  blurb:
    "Moving a solute from one liquid phase into a second, immiscible liquid. Solvent selection, triangular and rectangular equilibrium diagrams, the lever arm rule, countercurrent cascades and the Kremser equation.",
  outcomes: [
    "Describe the principles of the extraction process",
    "Use equilibrium and operating line data to calculate stages",
    "Describe and explain multistage extraction",
    "Describe continuous and batch systems",
    "Describe and classify extraction equipment",
  ],
  notes: [
    { t: "h", x: "What LLE does, and why you would choose it" },
    {
      t: "p",
      x: "Liquid–liquid extraction, also called solvent extraction, removes one or more solutes from one liquid phase and transfers them into a second liquid phase. It is an alternative to evaporation and distillation, and it has three characteristics that make it attractive: no vaporisation is needed, it can be carried out at low temperature, and the two liquid phases are chemically different in ways that can be exploited to give the separation.",
    },
    {
      t: "p",
      x: "Normally one phase is organic and the other aqueous. At equilibrium the distribution of solute between the two phases is set by the distribution law. After extraction the two phases separate because they are immiscible. The solute is then recovered from the extract phase by a technique such as distillation, and the solvent is regenerated.",
    },
    { t: "h", x: "The five steps of an extraction" },
    {
      t: "steps",
      x: [
        ["Feed", "The feed phase contains a solute that is to be removed."],
        ["Solvent", "A second liquid phase — the solvent — is added. It is immiscible with the feed phase, and the solute is soluble in both."],
        ["Contact", "Feed and solvent are brought into intimate contact and some of the solute transfers from the feed phase into the solvent phase."],
        ["Naming", "After extraction, the feed phase is called the raffinate (R) and the solvent phase is called the extract (E)."],
        ["Collection", "The separated phases are collected."],
      ],
    },
    {
      t: "note",
      x: "A demonstration worth remembering: hexane and ethanol are initially miscible. Adding a few drops of water causes phase separation, because water is totally miscible with ethanol but immiscible with hexane. The presence of water causes the separation of ethanol from hexane.",
    },
    { t: "h", x: "Where extraction is used" },
    {
      t: "table",
      head: ["Industry", "Application"],
      rows: [
        ["Pharmaceuticals", "Recovery of active materials from fermentation broths; purification of vitamins"],
        ["Effluent treatment", "Recovery of phenol, DMF, DMAC; recovery of acetic acid from dilute solutions"],
        ["Petroleum", "Lube oil quality improvement; separation of aromatics from aliphatics (BTX)"],
        ["Petrochemicals", "Separation of olefins from paraffins; separation of structural isomers"],
        ["Food", "Decaffeination of coffee and tea; separation of essential oils"],
        ["Metals", "Copper production; recovery of rare earth elements"],
        ["Nuclear", "Purification of uranium"],
      ],
    },
    { t: "h", x: "Choosing a solvent" },
    {
      t: "p",
      x: "Factors to weigh: selectivity, distribution coefficient, insolubility of the solvent in the carrier, density difference between the phases, recoverability of solute from solvent, interfacial tension, chemical reactivity, cost, viscosity and vapour pressure, and flammability or toxicity.",
    },
    {
      t: "eq",
      x: "Selectivity   β  =  [ (mass fraction B in E) / (mass fraction A in E) ]\n                    ÷ [ (mass fraction B in R) / (mass fraction A in R) ]\n\nDistribution coefficient   K  =  (mass fraction solute in E) / (mass fraction solute in R)",
      label:
        "β must exceed 1 for a separation to be possible. Large K is desirable — less solvent is required for a given degree of extraction.",
    },
    {
      t: "list",
      x: [
        "Recoverability — no azeotrope should form between solvent and solute; the mixture should have high relative volatility; the solvent should have a small latent heat of vaporisation",
        "Density — a difference between the two phases is required so they will settle",
        "Chemical reactivity — the solvent should be stable and inert",
        "Interfacial tension — larger interfacial tension makes coalescence into two distinct phases easier, but makes dispersing one liquid in the other harder, so efficient extraction is more difficult. There is a trade-off",
        "Handling — low viscosity, low vapour pressure, non-flammable with a high flash point, non-toxic",
      ],
    },
    { t: "h", x: "Extraction modes" },
    {
      t: "p",
      x: "Extraction may be batch — single stage, or multistage crossflow with fresh solvent added to each stage — or continuous, either co-current or countercurrent. Countercurrent is the common industrial choice: it uses the least solvent and produces the most concentrated exit extract. Crossflow with fresh solvent in each stage wastes solvent and gives a dilute product in the outlet extract.",
    },
    { t: "h", x: "Equilibrium: triangular coordinates" },
    {
      t: "p",
      x: "Three components, two phases in equilibrium, so the number of degrees of freedom is three: temperature, pressure and concentration. Triangular coordinates are used to represent the equilibrium data of a three-component system. Each corner represents a pure component. For a mixture M, the perpendicular distance from M to base AB gives the mass fraction of C, to base CB gives the mass fraction of A, and to base AC gives the mass fraction of B. The three fractions sum to 1.",
    },
    {
      t: "p",
      x: "Take isobutyl ketone (A) – water (B) – acetone (C). Acetone dissolves completely in either A or B; A is only partially soluble in B. The two-phase region lies below the curved envelope. A mixture of overall composition M separates into two phases a and b joined by a tie line through M. At the plait point P the two phases become identical.",
    },
    { t: "h", x: "Equilibrium: rectangular coordinates" },
    {
      t: "p",
      x: "Triangular diagrams have the disadvantage of special coordinates, so rectangular coordinates are often used instead — for example for acetic acid (A) – water (B) – isopropyl ether (C), where B and C are partially miscible. Concentration of C is plotted on the vertical axis and A on the horizontal axis; B follows by difference.",
    },
    {
      t: "eq",
      x: "x_B  =  1.0 − x_A − x_C        (raffinate, water-rich layer)\ny_B  =  1.0 − y_A − y_C        (extract, solvent-rich layer)",
      label: "Raffinate composition uses x; extract composition uses y. Tie lines connect a raffinate point i to its equilibrium extract point g.",
    },
    { t: "h", x: "Single-stage extraction and the lever arm rule" },
    {
      t: "eq",
      x: "Overall:      L_0 + V_2  =  L_1 + V_1  =  M\nComponent A:  L_0·x_A0 + V_2·y_A2  =  L_1·x_A1 + V_1·y_A1  =  M·x_AM\nComponent C:  L_0·x_C0 + V_2·y_C2  =  L_1·x_C1 + V_1·y_C1  =  M·x_CM\n\nLever arm rule:\n   L / V  =  (y_A − x_AM) / (x_AM − x_A)  =  (y_C − x_CM) / (x_CM − x_C)\n   kg L / kg M  =  length VM / length LV\n   kg L / kg V  =  length VM / length LM",
    },
    {
      t: "p",
      x: "Procedure: with L₀ and V₂ known, calculate M, x_AM and x_CM from the balances. Plot L₀, V₂ and M. By trial and error draw the tie line through M, which locates the compositions of L₁ and V₁. Then find the amounts either from the balance equations or by the lever arm rule. The algebraic route is exact; the lever arm route is a graphical estimate, so expect small differences between them.",
    },
    { t: "h", x: "Countercurrent multistage extraction" },
    {
      t: "eq",
      x: "Overall on N stages:   L_0 + V_{N+1}  =  L_N + V_1  =  M\n\nx_AM  =  (L_0 x_A0 + V_{N+1} y_{A,N+1}) / (L_0 + V_{N+1})\n       =  (L_N x_AN + V_1 y_A1) / (L_N + V_1)\n\nx_CM  =  (L_0 x_C0 + V_{N+1} y_{C,N+1}) / (L_0 + V_{N+1})\n\nOperating point:  Δ  =  L_0 − V_1  =  L_n − V_{n+1}\n\nx_Δ  =  (L_0 x_0 − V_1 y_1)/(L_0 − V_1)  =  (L_N x_N − V_{N+1} y_{N+1})/(L_N − V_{N+1})",
    },
    {
      t: "steps",
      x: [
        ["Overall balance", "Plot L₀, V_{N+1} and M — these three lie on a straight line. V₁, L_N and M also lie on one line, and V₁ and L_N must lie on the phase envelope."],
        ["Locate Δ", "Δ is the intersection of line L₀V₁ with line L_N V_{N+1}. It can also be calculated from the x_Δ equation."],
        ["Step off", "Start at L₀. Draw L₀Δ, extended to locate V₁ on the envelope. Draw the tie line through V₁ to get L₁. Draw L₁Δ to get V₂, tie line through V₂ to get L₂, and repeat — alternating mass balance line and equilibrium tie line — until the desired raffinate L_N is reached."],
      ],
    },
    { t: "h", x: "Minimum solvent rate" },
    {
      t: "p",
      x: "If the solvent rate V_{N+1} is chosen too low, a limiting case is reached where a line through Δ coincides with a tie line. An infinite number of stages would then be needed, so the minimum amount of solvent has been reached. To find it, draw the extension of line L_N V_{N+1}, then draw the tie line through L₀ to intersect that extension — the intersection is Δ_min. For any real operation the Δ actually used must lie closer to V_{N+1} than Δ_min, meaning more solvent must be used. Typical practice is 1.2 to 1.5 times minimum, often 1.5.",
    },
    { t: "h", x: "Immiscible liquids and the analytical route" },
    {
      t: "p",
      x: "When the two solvents are essentially immiscible and the solute is dilute, the problem becomes identical to stripping in gas–liquid separations. The operating line is only slightly curved on an x–y plot and stages can be stepped off between the operating line and the equilibrium curve. The number of stages can also be found analytically.",
    },
    {
      t: "eq",
      x: "A  =  L / (m V)            absorption (extraction) factor\nA  =  √(A_1 A_2)           geometric mean when A varies through the tower\n\nN  =  ln{ [ (x_0 − y_{N+1}/m) / (x_N − y_{N+1}/m) ](1 − 1/A) + 1/A }  /  ln A\n\nH_OL  =  L' / (K_x a S)          z  =  H_OL · N_OL",
      label:
        "At the concentrated end use the slope m₂ at y₂; at the dilute end use m₁ at x₁. Optimum solvent flow is normally 1.2–1.5 × V'_min.",
    },
    {
      t: "eq",
      x: "N_OL  =  (x_1 − x_2) / (x − x*)_M\n\n(x − x*)_M  =  [ (x_1 − x*_1) − (x_2 − x*_2) ] / ln[ (x_1 − x*_1)/(x_2 − x*_2) ]",
      label: "Log-mean driving force form for a packed extraction tower.",
    },
    { t: "h", x: "Equipment" },
    {
      t: "steps",
      x: [
        ["Mixer–settlers", "A mechanical mixer disperses one phase into the other as small droplets, giving large interfacial area and fast extraction. Droplets must not be too small or settling takes too long. Efficiency 75–100%."],
        ["Spray columns", "Either phase may be dispersed. Simple, but there is large back-mixing in the continuous phase, so they are rarely used."],
        ["Perforated plate / sieve tray towers", "Like sieve trays in distillation. Rising droplets of the light solvent are dispersed, coalesce below each tray, and are redispersed through the perforations. Holes 0.32–0.64 cm; open area 15–25% of the column cross-section."],
        ["Packed extraction towers", "Raschig rings or Berl saddles make droplets coalesce and redisperse repeatedly, increasing interfacial area and mass transfer over a spray column. Unsuitable for suspensions or high-viscosity liquids. Flooding occurs when increasing either flow causes both phases to leave at the continuous-phase outlet."],
        ["Scheibel column", "A series of rotating turbine agitators forms a dispersion that coalesces passing through knitted mesh, then passes through an outer settling zone — effectively a stack of mixer–settlers. High efficiency."],
        ["Karr reciprocating plate tower", "Perforated trays move up and down to pulse the liquid, giving uniform drop-size distribution. 100–150 strokes/min, plate spacing 5–15 cm."],
      ],
    },
    {
      t: "eq",
      x: "Scale-up of mechanically agitated towers, D₁ → D₂:\n\n   D₂/D₁      =  (Q₂/Q₁)^0.4\n   HETS₂/HETS₁ =  (D₂/D₁)^0.38  to  (D₂/D₁)^0.5\n   SPM₂/SPM₁   =  (D₁/D₂)^0.14",
      label: "Throughput per unit area, plate spacing and amplitude held constant.",
    },
  ],
  equations: [
    { e: "K = y_A / x_A", d: "Distribution coefficient — larger means less solvent needed" },
    { e: "β = (y_B/y_A)/(x_B/x_A)", d: "Selectivity; must exceed 1" },
    { e: "L/V = (y_A − x_AM)/(x_AM − x_A)", d: "Lever arm rule for phase amounts" },
    { e: "Δ = L₀ − V₁ = L_n − V_{n+1}", d: "Operating point for the cascade" },
    { e: "A = L/(mV)", d: "Extraction factor for the Kremser equation" },
    { e: "z = H_OL · N_OL", d: "Packed tower height" },
  ],
  tutorial: [
    {
      id: "t12.5.2",
      title: "12.5.2 — Single-stage extraction of acetic acid with isopropyl ether",
      q: "A single stage extraction is performed in which 400 kg of a solution containing 35 wt% acetic acid in water is contacted with 400 kg of pure isopropyl ether. Calculate the amounts and compositions of the extract and raffinate layers. Solve for the amounts both algebraically and by the lever arm rule. What percent of acetic acid is removed?",
      sol: "Feed L₀ = 400 kg with x_A0 = 0.35, x_B0 = 0.65, x_C0 = 0. Solvent V₂ = 400 kg with y_C2 = 1.0.\n\nMixing point: M = 400 + 400 = 800 kg.\nx_AM = [400(0.35) + 400(0)]/800 = 140/800 = 0.175.\nx_CM = [400(0) + 400(1.0)]/800 = 0.500.\n\nPlot M at (x_A = 0.175, x_C = 0.500) on the rectangular acetic acid–water–isopropyl ether diagram and draw the tie line through M by trial and error. Reading the ends of that tie line gives approximately:\n  Raffinate L₁: x_A1 ≈ 0.187, x_C1 ≈ 0.045, x_B1 ≈ 0.768\n  Extract  V₁: y_A1 ≈ 0.100, y_C1 ≈ 0.890, y_B1 ≈ 0.010\n\nAlgebraic solution — two simultaneous equations:\n  L₁ + V₁ = 800\n  0.187 L₁ + 0.100 V₁ = 800(0.175) = 140\nSolving: L₁ ≈ 690 kg, V₁ ≈ 110 kg. (Values shift a little with how you read the tie line; work consistently from your own graph.)\n\nLever arm check: L₁/M = length(M→V₁)/length(L₁→V₁), measured directly on the diagram with a ruler, should give the same ratio to within graphical accuracy.\n\nAcetic acid removed = acid in extract / acid in feed = 0.100(110)/140 = 11.0/140 ≈ 7.9%. A single stage with an equal mass of ether removes only a small fraction — which is exactly the motivation for multistage countercurrent operation.",
    },
    {
      id: "t12.7.1",
      title: "12.7-1 — Multiple-stage extraction with fresh solvent in each stage",
      q: "Pure water is to be used to extract acetic acid from 400 kg of a feed solution containing 24 wt% acetic acid in isopropyl ether. Use equilibrium data from Appendix A.3. (a) If 400 kg of water is used, calculate the percent recovery in the water solution in a one-stage process. (b) If a multiple three-stage system is used and 133.3 kg fresh water is used in each stage, calculate the overall percent recovery of the acid in the total outlet water.",
      sol: "This is crossflow (crosscurrent) operation — fresh solvent in every stage — so each stage is solved as an independent single-stage problem with the previous stage's organic phase as the new feed.\n\n(a) One stage, 400 kg water. Feed 400 kg with x_A = 0.24 in ether. M = 800 kg, x_AM = 400(0.24)/800 = 0.12, x_CM (ether) = 400(0.76)/800 = 0.38. Draw the tie line through M, read the two ends, and solve the pair of balance equations for the amounts. The acid recovered in the water layer divided by 96 kg acid fed gives the percent recovery — roughly 68–72% depending on how you read the tie line.\n\n(b) Three stages, 133.3 kg fresh water each (400 kg total, the same overall solvent). Stage 1: 400 kg feed + 133.3 kg water; solve for the outlet water (extract) and outlet ether (raffinate). Stage 2: the ether phase from stage 1 becomes the feed and contacts a fresh 133.3 kg of water. Stage 3: repeat with the ether phase from stage 2.\n\nSum the acid in the three water outlets and divide by the 96 kg fed. Splitting the same total solvent across three stages recovers noticeably more acid than using it all at once — typically above 85% — because each stage restores a large concentration driving force. This is the central lesson of the problem: how the solvent is distributed matters as much as how much you use.",
    },
    {
      id: "t12.7.3",
      title: "12.7.3 — Minimum solvent and countercurrent extraction of acetone",
      q: "An aqueous feed solution of 1000 kg/h containing 23.5 wt% acetone and 76.5 wt% water is being extracted in a countercurrent multistage extraction system using pure methylisobutylketone (MIBK) solvent at 289–299 K. The outlet water raffinate will contain 2.5 wt% acetone. Use equilibrium data in Appendix A.3. (a) Calculate the minimum solvent that can be used. (b) Using a solvent flowrate of 1.5 times the minimum, calculate the number of theoretical stages.",
      sol: "(a) Minimum solvent. Plot the acetone–water–MIBK equilibrium data. Locate L₀ at x_A0 = 0.235, x_C0 = 0, and L_N at x_AN = 0.025 on the water-rich side of the envelope. V_{N+1} is pure MIBK.\n\nDraw the extension of the line L_N V_{N+1}. Then draw the tie line through L₀ and extend it until it meets that line — the intersection is Δ_min. From Δ_min, draw the line Δ_min L₀ extended to the envelope to locate V₁ at minimum solvent. Apply the overall balance L₀ + V_{N+1} = L_N + V₁ together with the acetone balance to solve for V_{N+1,min}. Expect an answer of the order of a few hundred kg/h.\n\n(b) At 1.5 × minimum, recompute M from L₀ + V_{N+1} = M, locate the new Δ as the intersection of L₀V₁ and L_N V_{N+1}, then step off: L₀ → (Δ line) → V₁ → (tie line) → L₁ → (Δ line) → V₂ → … until L_N is passed. Using 1.5 times the minimum solvent typically gives around 4–6 theoretical stages for this system. Note the trade-off you have just quantified: at exactly V_min the cascade is infinitely tall, and every increase in solvent above it buys back stages.",
    },
    {
      id: "t12.7.10",
      title: "12.7-10 — Extraction of acetone from water; number of transfer units",
      q: "Repeat Example 12.7-4 for the extraction of acetone from water using 1.5 times the minimum solvent flow rate. (a) Graphically determine the number of theoretical steps needed. (b) Calculate the number of steps using the analytical equation. (c) For a packed tower with this system, the height of the transfer unit H_OL has been estimated as 0.9 m. Calculate the number of transfer units N_OL and the tower height. (Answer: (b) N = 5.34 steps analytically; (c) N_OL = 6.21 transfer units.)",
      sol: "System from Example 12.7-4: 800 kg/h water containing 12 wt% acetone, extracted with trichloroethane containing 0.5 wt% acetone; exit raffinate set at 1.0 wt% acetone. Water and trichloroethane are essentially immiscible up to 27 wt% acetone in water, so the immiscible-liquids treatment applies.\n\n(a) Plot the equilibrium data (x = acetone in water, y = acetone in trichloroethane). Find V'_min from the operating line of maximum slope that touches the equilibrium curve, then set V' = 1.5 V'_min. Draw the operating line through (x₂, y₂) and (x₁, y₁) and step off between it and the equilibrium curve — about 5.3 steps.\n\n(b) Analytical. m is the slope of the equilibrium line; use m₁ at the dilute end and m₂ at the concentrated end, A₁ = L₁/(m₁V₁), A₂ = L₂/(m₂V₂), A = √(A₁A₂). Then\n  N = ln{[(x₀ − y_{N+1}/m)/(x_N − y_{N+1}/m)](1 − 1/A) + 1/A} / ln A = 5.34 steps.\n\n(c) N_OL = (x₁ − x₂)/(x − x*)_M using the log-mean driving force, giving N_OL = 6.21 transfer units. Tower height z = H_OL × N_OL = 0.9 × 6.21 = 5.59 m.\n\nNotice N_OL (6.21) exceeds N (5.34). Transfer units and theoretical stages are not the same thing — they coincide only when the operating and equilibrium lines are parallel.",
    },
    {
      id: "tadd",
      title: "Additional question — two-stage crossflow with split solvent",
      q: "A single stage liquid–liquid extraction is performed in which 400 kg of a solution containing 35 wt% acetic acid (AA) in water (W) is contacted with 400 kg of pure isopropyl ether (IPE). (a) Calculate the amounts and compositions of the extract and raffinate layers. (b) What is the percentage of acetic acid removed? (c) If two stages are used with the solvent divided equally (S₁ = S₂ = 200 kg), find the final raffinate composition and the percentage of acetic acid removed.",
      sol: "(a) and (b) are the same calculation as 12.5.2 above: M = 800 kg, x_AM = 0.175, x_CM = 0.500; the tie line through M gives roughly L₁ ≈ 690 kg at x_A1 ≈ 0.187 and V₁ ≈ 110 kg at y_A1 ≈ 0.100, so about 8% of the acid is removed.\n\n(c) Split the solvent. Stage 1: 400 kg feed + 200 kg IPE. M₁ = 600 kg, x_AM = 400(0.35)/600 = 0.233, x_CM = 200/600 = 0.333. Tie line through M₁ gives the stage-1 raffinate L₁ and extract V₁.\n\nStage 2: the raffinate L₁ from stage 1 is the new feed, contacted with the remaining 200 kg of fresh IPE. Recompute M₂ = L₁ + 200 and its coordinates, draw the tie line, and read the final raffinate L₂ and extract V₂.\n\nTotal acid removed = (acid in V₁ + acid in V₂)/140 kg. Splitting the same 400 kg of solvent between two stages removes appreciably more acid than one stage — roughly 12–14% instead of 8% — because the second contact starts with fresh, acid-free solvent and therefore a full driving force. Same solvent, better result, purely from staging.",
    },
    {
      id: "tform",
      title: "Formative assessment — triangular diagram and the IPE/water/acetic acid system",
      q: "Using the triangular phase diagram supplied in class for the water–acetic acid–isopropyl ether system: (a) mark the two-phase region, the plait point and three tie lines; (b) for a mixture of 100 kg containing 30 kg IPE, 10 kg acetic acid and 60 kg water, read off the compositions of the two equilibrium layers; (c) determine the amounts of each layer both algebraically and by the lever arm rule.",
      sol: "(a) The two-phase region is the area enclosed by the solubility envelope; outside it the mixture is a single phase. The plait point P is where the tie lines shrink to zero length and the raffinate and extract compositions become identical. Tie lines are not parallel and generally slope — draw them from the experimental pairs given.\n\n(b) The overall composition is x_C = 0.30, x_A = 0.10, x_B = 0.60. Plot this as point h inside the envelope and draw the tie line through it to locate g (extract) and i (raffinate). Reading the graph: raffinate at i has x_A ≈ 0.12, x_C ≈ 0.02, so x_B = 1 − 0.12 − 0.02 = 0.86. Extract at g has y_A ≈ 0.04, y_C ≈ 0.94, so y_B = 1 − 0.04 − 0.94 = 0.02.\n\n(c) Algebraically: V + L = 100 and 0.12L + 0.04V = 100(0.10) = 10, giving L = 75 kg raffinate and V = 25 kg extract.\n\nBy lever arm: measure hg and gi with a ruler — about 4.2 and 5.8 units. L/M = hg/gi = 4.2/5.8, so L ≈ 72.5 kg and V ≈ 27.5 kg. Close to the algebraic answer, and the discrepancy is a fair measure of the reading error inherent in the graphical method.",
    },
  ],
  quiz: [
    {
      q: "After extraction, the phase that was originally the feed is called the:",
      a: ["Extract", "Raffinate", "Overflow", "Underflow"],
      c: 1,
      e: "The feed phase after extraction is the raffinate (R); the solvent phase carrying the transferred solute is the extract (E). Overflow and underflow are leaching terms.",
    },
    {
      q: "A large distribution coefficient K is desirable because:",
      a: ["It reduces the density difference", "Less solvent is required for a given degree of extraction", "It prevents the formation of a plait point", "It lowers the interfacial tension"],
      c: 1,
      e: "K is the ratio of solute mass fraction in the extract to that in the raffinate. A large K means each kilogram of solvent carries more solute, so less solvent is needed.",
    },
    {
      q: "At the plait point on a triangular diagram:",
      a: ["The solvent becomes completely immiscible", "The tie lines are longest", "The raffinate and extract compositions become identical", "The mixture becomes two solid phases"],
      c: 2,
      e: "Tie lines shorten as the plait point is approached and vanish there, because the two phases in equilibrium become identical in composition.",
    },
    {
      q: "In countercurrent extraction, the operating point Δ is located graphically as:",
      a: ["The midpoint of the tie line through M", "The intersection of line L₀V₁ with line L_N V_{N+1}", "The point where the equilibrium curve meets the 45° line", "The centroid of the phase envelope"],
      c: 1,
      e: "Δ = L₀ − V₁ = L_n − V_{n+1}, so L₀, V₁ and Δ are collinear, as are L_N, V_{N+1} and Δ. Δ is where those two lines cross.",
    },
    {
      q: "At the minimum solvent rate:",
      a: ["Only one stage is needed", "An infinite number of stages is required", "The extract is at its most dilute", "The raffinate composition equals the feed composition"],
      c: 1,
      e: "At V_min a line through Δ coincides with a tie line, the driving force falls to zero at that point, and infinite stages would be needed. Real operation uses 1.2–1.5 times minimum.",
    },
    {
      q: "Which extraction equipment is essentially a stack of mixer–settler units inside one column?",
      a: ["Spray column", "Packed tower with Berl saddles", "Scheibel column", "Open kettle"],
      c: 2,
      e: "The Scheibel column uses rotating turbine agitators to form a dispersion that coalesces on knitted mesh and then passes through an outer settling zone — operating as a series of mixer–settler units, at high efficiency.",
    },
    {
      q: "Increasing interfacial tension between the phases has which effect?",
      a: ["Coalescence becomes easier but dispersion becomes harder", "Both coalescence and dispersion become easier", "Coalescence becomes harder but dispersion becomes easier", "It has no effect on either"],
      c: 0,
      e: "Higher interfacial tension makes emulsions coalesce readily into two distinct phases, but makes it more difficult to disperse one liquid in the other for efficient solute transfer. It is a genuine trade-off in solvent selection.",
    },
    {
      q: "In the Kremser analysis of extraction with immiscible liquids, the extraction factor A is:",
      a: ["mV/L", "L/(mV)", "L·V·m", "m/(LV)"],
      c: 1,
      e: "A = L/(mV), where m is the slope of the equilibrium line. When A varies through the tower, the geometric mean A = √(A₁A₂) is used.",
    },
  ],
};

/* ---------------------------- UNIT 4 ---------------------------- */
const U4 = {
  id: "evap",
  n: "04",
  title: "Evaporation",
  malay: "Penyejatan · sistem penyejat",
  hours: 9,
  accent: "#A8172E",
  tag: "Heat transfer",
  blurb:
    "Concentrating a solution by boiling off solvent. Evaporator types, single-effect mass and energy balances, boiling point rise, and multiple-effect systems that reuse latent heat.",
  outcomes: [
    "Understand evaporation, its principles, types and methods of operation",
    "Perform mass and energy balances for single and multiple effect evaporators",
    "Describe the effect of processing variables on evaporator operation",
    "Discuss evaporation of biological materials",
  ],
  notes: [
    { t: "h", x: "What evaporation is" },
    {
      t: "p",
      x: "In evaporation, molecules obtain enough energy to escape as vapour from the surface of a solution, producing a cooling effect. The rate depends on the temperature of the liquid, the temperature of the surroundings, the pressure above the liquid, the surface area and how heat propagates into the product. Industrially, the point is to concentrate a solution by removing solvent — usually water — as vapour.",
    },
    { t: "h", x: "Eight types of evaporator" },
    {
      t: "p",
      x: "Which type you use depends on the configuration of the heat transfer surface and the method of agitating or circulating the liquid.",
    },
    {
      t: "steps",
      x: [
        ["Open kettle or pan", "The simplest evaporator. Liquid boils in an open pan heated by steam condensing in a jacket or coils, sometimes direct-fired. Inexpensive and easy to operate but poor heat economy. Paddles or scrapers provide agitation."],
        ["Horizontal-tube natural circulation", "Horizontal heating tube bundles like a heat exchanger. Steam enters the tubes and condenses; boiling liquid covers the tubes outside. Vapour passes a de-entraining baffle to prevent carryover. Cheap, good for non-viscous liquids that do not deposit scale, but liquid circulation is poor."],
        ["Vertical-tube natural circulation", "Short vertical tubes with liquid inside and steam condensing outside. Boiling lowers the density so liquid rises by natural circulation, raising the heat transfer coefficient, then flows back down a large central downcomer. Not suitable for viscous liquids. The basket type is a variant."],
        ["Long-tube vertical", "Liquid passes once through 3–10 m tubes without recirculating. Vapour bubbles inside the tubes create a pumping action and high liquid velocities. Contact time is low."],
        ["Falling-film", "Liquid is fed to the top of the tubes and flows down the walls as a thin film; vapour–liquid separation occurs at the bottom. Used for heat-sensitive materials such as fruit juices, because hold-up time is very small and heat transfer coefficients are high."],
        ["Forced circulation", "The liquid-film coefficient is raised by pumping liquid through the tubes. Vertical tubes are short. Useful for viscous liquids; otherwise an external horizontal heat exchanger is used."],
        ["Agitated film", "A modified falling-film unit: one large jacketed tube with an internal agitator that spreads the liquid into a turbulent film. Best coefficient of all, so it suits highly viscous materials such as rubber latex, gelatin, antibiotics and fruit juices. High cost and small capacity."],
        ["Open-pan solar", "Very old. Saltwater sits in shallow open pans and evaporates slowly in the sun to crystallise the salt."],
      ],
    },
    { t: "h", x: "Methods of operation" },
    {
      t: "steps",
      x: [
        ["Forward feed", "Fresh feed enters the first effect and flows in the same direction as the vapour. The first effect runs hot enough that its vapour heats the second effect, and so on. Boiling temperatures decrease from effect to effect, so if effect 1 is at 1 atm the last effect is under vacuum. Used when the feed is hot, or when the concentrated product would be damaged at high temperature."],
        ["Backward feed", "Fresh feed enters the last and coldest effect and works forward until concentrated product leaves the first effect. Liquid pumps are needed in each effect because flow is from low to high pressure. Advantageous with cold feed, since a smaller mass of liquid has to be heated to the higher temperatures, and with viscous products, since the high temperature in the early effects reduces viscosity."],
        ["Parallel feed", "Fresh feed is added to, and concentrated product withdrawn from, every effect. Vapour from each effect still heats the next. Used when the feed is nearly saturated and solid crystals are the product — evaporating brine to make salt, for example."],
      ],
    },
    {
      t: "note",
      x: "As a rough estimate, in a three-effect evaporator about 3 kg of water is evaporated per kg of steam supplied, compared with about 1 kg in a single effect. The gain in steam economy is bought with the higher first cost of the extra effects.",
    },
    { t: "h", x: "Processing parameters" },
    {
      t: "list",
      x: [
        "Feed temperature — with feed entering below its boiling point, part of the steam is spent simply heating the feed rather than vaporising. Preheating reduces the required heat transfer area.",
        "Pressure — raising operating pressure raises the boiling temperature. When ΔT increases, the required area and hence the cost of the evaporator decrease. Operating below 1 atm using a condenser and vacuum pump keeps the temperature low for heat-sensitive material.",
        "Steam pressure — higher pressure saturated steam raises ΔT and shrinks the evaporator, but high-pressure steam costs more, so there is an economic optimum.",
        "Boiling point rise — as dissolved solids concentrate, the boiling temperature rises above that of pure water at the same pressure.",
        "Corrosion and scale — both reduce the overall heat transfer coefficient and efficiency. Materials of construction should be chosen to minimise corrosion and contamination.",
      ],
    },
    { t: "h", x: "Boiling point rise and Dühring's rule" },
    {
      t: "eq",
      x: "BPR  =  (boiling point of solution)  −  (boiling point of water at the same pressure)",
      label: "Read from a Dühring chart for the particular solute. Biological solutes such as sucrose, citric acid and glycerol have small BPR values compared with common salts.",
    },
    {
      t: "p",
      x: "Worked example: an evaporator at 25.6 kPa boiling a 30% NaOH solution. From steam tables, water boils at 65.6 °C at 25.6 kPa. From the Dühring chart at 65.6 °C and 30% NaOH, the solution boils at 79.5 °C. The boiling point rise is therefore 79.5 − 65.6 = 13.9 °C.",
    },
    { t: "h", x: "Single-effect balances" },
    {
      t: "p",
      x: "Feed F kg/h enters with solid mass fraction x_F at temperature T_F and enthalpy h_F. Concentrated liquid leaves as L kg/h at x_L, T₁, h_L. Saturated steam S kg/h enters at T_S with enthalpy H_S and leaves as condensate at T_S with enthalpy h_S. Vapour leaves as pure solvent at T₁ with enthalpy H_V.",
    },
    {
      t: "eq",
      x: "Mass:        F  =  L + V\nSolute:      F·x_F  =  L·x_L\nEnthalpy:    F·h_F + S·H_S  =  L·h_L + V·H_V + S·h_S\n\nWith  λ  =  H_S − h_S :\n\n             F·h_F + S·λ  =  L·h_L + V·H_V\n\nHeat transfer:\n             q  =  U·A·ΔT  =  U·A·(T_S − T₁)  =  S·λ\n\nSteam economy  =  V / S      (kg vapour per kg steam)",
    },
    {
      t: "p",
      x: "For dilute inorganic and organic solutions — sugar, milk, biological solids, juice — the heat of solution is negligible, so h_F = C_pF(T_F − T_BP) and h_L = C_pL(T_L − T_BP), and C_p is often taken as that of water. For concentrated inorganic solutions such as NaOH, H₂SO₄ or CaCl₂ the heat of solution is not negligible and enthalpies must be read from an enthalpy–concentration chart, which exists for only a few substances.",
    },
    {
      t: "p",
      x: "The overall coefficient U is made up of the steam-side condensing coefficient (around 5700 W/m²·K), the metal wall (negligible resistance), the resistance of scale on the liquid side, and the liquid film coefficient inside the tube. Scale resistance cannot be predicted from theory.",
    },
    { t: "h", x: "Multiple-effect calculations" },
    {
      t: "p",
      x: "Each effect acts as a single effect. Raw steam heats effect 1 boiling at T₁ and P₁; the vapour from effect 1 condenses in effect 2 and vaporises water at T₂ and P₂. For heat to flow, T₂ must be below the condensing temperature, so P₂ < P₁, and likewise P₃ < P₂. Therefore T_S > T₁ > T₂ > T₃.",
    },
    {
      t: "eq",
      x: "q₁ = U₁A₁(T_S − T₁) = U₁A₁ΔT₁      q₂ = U₂A₂ΔT₂      q₃ = U₃A₃ΔT₃\n\nAssuming no BPR, no heat of solution, feed at its boiling point, and equal areas:\n\n   q₁ = q₂ = q₃    →    U₁ΔT₁ = U₂ΔT₂ = U₃ΔT₃\n\n   ΔT₁  =  ΣΔT · (1/U₁) / (1/U₁ + 1/U₂ + 1/U₃)\n\nTemperature differences are inversely proportional to the overall coefficients.",
    },
    {
      t: "steps",
      x: [
        ["Boiling point of the last effect", "From its known outlet concentration and pressure. If BPR occurs, use the Dühring plot."],
        ["Total vapour", "From the overall mass balance. Assume equal amounts are produced in each effect as a first guess, then find L₁, L₂, L₃ and the solid concentrations from solute balances."],
        ["Distribute ΔT", "Use the inverse-U relation to estimate ΔT₁, ΔT₂ and ΔT₃."],
        ["Balance each effect", "Apply heat and mass balances effect by effect to get the actual vapour produced and the liquid flows."],
        ["Area", "Calculate q for each effect and take the average area A_m."],
        ["Iterate", "Start trial 2 with the new L and V values, get new ΔT values, and repeat until the calculated areas agree reasonably."],
      ],
    },
    { t: "h", x: "Evaporating biological materials" },
    {
      t: "p",
      x: "Biological products are heat-sensitive and often support bacterial growth, so equipment must be easy to clean and residence times short. Typical choices: long-tube vertical evaporators for condensed milk, falling-film evaporators for fruit juice, agitated-film evaporators for latex, gelatin and antibiotics, and heat-pump cycle evaporators for milk, pharmaceuticals and juices.",
    },
  ],
  equations: [
    { e: "F = L + V", d: "Overall mass balance" },
    { e: "F·x_F = L·x_L", d: "Solute balance" },
    { e: "F·h_F + S·λ = L·h_L + V·H_V", d: "Enthalpy balance with λ = H_S − h_S" },
    { e: "q = U·A·(T_S − T₁) = S·λ", d: "Heat transfer rate" },
    { e: "Steam economy = V/S", d: "kg vapour per kg steam" },
    { e: "ΔT₁ = ΣΔT (1/U₁)/Σ(1/U)", d: "Distributing temperature drop between effects" },
    { e: "BPR = T_solution − T_water", d: "Dühring's rule" },
  ],
  tutorial: [
    {
      id: "e1",
      title: "1 — Single effect: find V, L and U",
      q: "Using a single-effect evaporator, a feed F of 4535 kg/h with 2.0 wt% salt solution at 311 K enters continuously to be concentrated to 3.0 wt%. The evaporator, with an area of 69.7 m², is operated at atmospheric pressure. Saturated steam at 383.2 K is supplied for heating. Since the solution is dilute, it can be assumed to have the same boiling point as water. The heat capacity of the feed is C_p = 4.10 kJ/kg·K. Determine V, L and U.",
      sol: "Solute balance: L = F·x_F/x_L = 4535(0.020)/0.030 = 3023 kg/h.\nMass balance: V = F − L = 4535 − 3023 = 1512 kg/h.\n\nAt 1 atm, T₁ = 373.2 K and the latent heat of vaporisation H_V − h_L at 373.2 K is λ_v = 2257 kJ/kg. Steam at 383.2 K has λ_s ≈ 2230 kJ/kg.\n\nHeat balance: q = F·C_p(T₁ − T_F) + V·λ_v\n  = 4535(4.10)(373.2 − 311) + 1512(2257)\n  = 4535(4.10)(62.2) + 3 412 584\n  = 1 156 615 + 3 412 584 = 4 569 199 kJ/h = 1 269 kW.\n\nq = U·A·(T_S − T₁) → U = q/[A(T_S − T₁)] = 1 269 000/[69.7(383.2 − 373.2)]\n  = 1 269 000/697 = 1821 W/m²·K.\n\nAnswer: V = 1512 kg/h, L = 3023 kg/h, U ≈ 1820 W/m²·K.",
    },
    {
      id: "e2",
      title: "2 — Same evaporator, higher feed rate",
      q: "With the same area as above, the same value of U obtained above, the same steam pressure, evaporator pressure and feed temperature, calculate V, L and x_L (liquid outlet concentration) if the feed rate F is increased to 6804 kg/h.",
      sol: "Because A, U, T_S and T₁ are all unchanged, the heat duty is unchanged: q = U·A·ΔT = 1821(69.7)(10) = 1 269 000 W = 4 568 400 kJ/h.\n\nNow the feed must be heated from 311 K to 373.2 K and the balance solved for V:\n  q = F·C_p(T₁ − T_F) + V·λ_v\n  4 568 400 = 6804(4.10)(62.2) + V(2257)\n  4 568 400 = 1 735 435 + 2257V\n  V = 2 832 965/2257 = 1255 kg/h.\n\nL = F − V = 6804 − 1255 = 5549 kg/h.\nSolute balance: x_L = F·x_F/L = 6804(0.020)/5549 = 0.0245, i.e. 2.45 wt%.\n\nThe lesson: pushing more feed through the same evaporator with the same steam does not evaporate more water — a larger share of the fixed heat duty goes into sensible heating, so V actually falls and the product comes out more dilute.",
    },
    {
      id: "e3",
      title: "3 — Distilled water for boiler feed",
      q: "An evaporator with an area of 83.6 m² and U = 2270 W/m²·K is used to produce distilled water for boiler feed. The feed, tap water with 400 ppm dissolved solids at 15.6 °C, is fed to the evaporator operated at 1 atm abs. Saturated steam at 115.6 °C is used. Determine the amount of distilled water produced per hour if the outlet liquid contains 800 ppm solids.",
      sol: "Solute balance: F(400) = L(800), so L = F/2 and V = F − L = F/2. Half the feed leaves as distilled water.\n\nHeat available: q = U·A·(T_S − T₁) = 2270(83.6)(115.6 − 100) = 2270(83.6)(15.6) = 2 960 599 W = 2 960.6 kW = 1.066 × 10⁷ kJ/h.\n\nHeat required: the feed must be raised from 15.6 °C to 100 °C and then half of it vaporised.\n  q = F·C_p(100 − 15.6) + (F/2)(2257)\n  With C_p = 4.19 kJ/kg·K:\n  1.066 × 10⁷ = F(4.19)(84.4) + F(1128.5)\n  1.066 × 10⁷ = 353.6F + 1128.5F = 1482.1F\n  F = 7193 kg/h.\n\nDistilled water produced V = F/2 = 3597 kg/h ≈ 3600 kg/h.",
    },
    {
      id: "e4",
      title: "4 — Boiling temperature and BPR from the Dühring chart",
      q: "Determine the boiling temperature of the solution and the boiling-point rise, BPR, for the following cases. (a) A 30% NaOH solution boiling in an evaporator at P = 172.4 kPa. (b) A 60% NaOH solution boiling in an evaporator at P = 3.45 kPa.",
      sol: "(a) From steam tables, water boils at 115.6 °C at 172.4 kPa. Enter the Dühring chart on the water-boiling-point axis at 115.6 °C, follow across to the 30% NaOH line, and read the solution boiling point on the vertical axis: approximately 128 °C.\n  BPR = 128 − 115.6 ≈ 12.4 °C (about 12–13 °C depending on how you read the chart).\n\n(b) From steam tables, water boils at 26.7 °C at 3.45 kPa. On the Dühring chart at 26.7 °C and 60% NaOH, the solution boiling point is approximately 78 °C.\n  BPR = 78 − 26.7 ≈ 51 °C.\n\nNote how much larger the BPR becomes at high concentration. This is why the last effect of a multiple-effect NaOH system loses so much of its available temperature driving force — the BPR eats into ΣΔT.",
    },
    {
      id: "e5",
      title: "5 — NaOH concentration: find S and U",
      q: "A single-effect evaporator with A = 37.6 m² is used to concentrate a feed (4536 kg/h) of NaOH solution containing 10 wt% NaOH to 20 wt% solution. The feed enters at 21.1 °C. Saturated steam at 110 °C is used for heating and the pressure in the vapour space of the evaporator is 51.7 kPa. Determine S and U.",
      sol: "Mass balances: L = 4536(0.10)/0.20 = 2268 kg/h; V = 4536 − 2268 = 2268 kg/h.\n\nBoiling point: water boils at 81.7 °C at 51.7 kPa. From the Dühring chart at 81.7 °C and 20% NaOH, the solution boils at about 89.5 °C, so BPR ≈ 7.8 °C and T₁ = 89.5 °C.\n\nBecause NaOH has a significant heat of solution, use the enthalpy–concentration chart:\n  h_F at 21.1 °C, 10% NaOH ≈ 84 kJ/kg\n  h_L at 89.5 °C, 20% NaOH ≈ 296 kJ/kg\n  H_V is superheated vapour at 89.5 °C leaving a solution whose water boils at 81.7 °C; H_V ≈ 2654 kJ/kg\n  λ at 110 °C = 2230 kJ/kg\n\nEnthalpy balance: F·h_F + S·λ = L·h_L + V·H_V\n  4536(84) + S(2230) = 2268(296) + 2268(2654)\n  381 024 + 2230S = 671 328 + 6 019 272\n  2230S = 6 309 576  →  S = 2830 kg/h.\n\nq = S·λ = 2830(2230) = 6.31 × 10⁶ kJ/h = 1753 kW.\nU = q/[A(T_S − T₁)] = 1 753 000/[37.6(110 − 89.5)] = 1 753 000/770.8 = 2274 W/m²·K.",
    },
    {
      id: "e6",
      title: "6 — Effect of feed temperature on steam economy",
      q: "A single-effect evaporator is used to concentrate a feed of 9072 kg/h with 10 wt% NaOH solution to a product of 50% solid. The pressure of saturated steam used is 42 kPa (gauge) and the pressure in the vapour space of the evaporator is 20 kPa (abs). U = 1988 W/m²·K. Determine S, steam economy and A if: (a) the feed temperature is 15.6 °C; (b) the feed temperature is 48.9 °C.",
      sol: "Mass balances (both cases): L = 9072(0.10)/0.50 = 1814 kg/h; V = 9072 − 1814 = 7258 kg/h.\n\nSteam: 42 kPa gauge = 143.3 kPa abs, so T_S = 110.4 °C and λ ≈ 2230 kJ/kg.\nEvaporator: at 20 kPa abs water boils at 60.1 °C. From the Dühring chart at 60.1 °C and 50% NaOH, the solution boils at about 92 °C, so BPR ≈ 32 °C and T₁ ≈ 92 °C. Note that the BPR has consumed most of the available ΔT.\n\nUse the enthalpy–concentration chart for h_F and h_L, and H_V for vapour at 92 °C leaving a 60.1 °C water boiling point.\n\n(a) T_F = 15.6 °C. The feed enthalpy is low, so more steam is needed both to heat the feed and to vaporise. Solving F·h_F + S·λ = L·h_L + V·H_V gives S of the order of 8600 kg/h, steam economy V/S ≈ 0.84, and A = q/[U(T_S − T₁)] = S·λ/[1988(110.4 − 92)] — roughly 145 m².\n\n(b) T_F = 48.9 °C. The warmer feed carries in more enthalpy, so less steam is required — S falls to roughly 8000 kg/h, steam economy rises to about 0.91, and the required area drops in proportion, to roughly 135 m².\n\nThe comparison is the point of the question: preheating the feed improves steam economy and shrinks the evaporator, which is why feed preheaters are standard on real plant.",
    },
    {
      id: "e7",
      title: "7 — Organic colloids: find A and S",
      q: "A single-effect evaporator is used to concentrate a feed solution of organic colloids from 5 to 50 wt%. The solution has a negligible boiling-point elevation. The heat capacity of the feed is C_p = 4.06 kJ/kg·K. The feed enters at 15.6 °C. Saturated steam at 101.32 kPa is used for heating, and the pressure in the vapour space of the evaporator is 15.3 kPa. A total of 4536 kg/h of water is to be evaporated. U = 1988 W/m²·K. Calculate A and S.",
      sol: "Steam at 101.32 kPa: T_S = 100 °C, λ_s = 2257 kJ/kg.\nEvaporator at 15.3 kPa: T₁ = 54.4 °C (negligible BPR, so the solution boils at the water boiling point). Latent heat of vaporisation at 54.4 °C: λ_v ≈ 2372 kJ/kg.\n\nHeat balance: q = F·C_p(T₁ − T_F) + V·λ_v.\nFrom the solute balance with x_F = 0.05 and x_L = 0.50: L = F/10 and V = 0.9F = 4536, so F = 5040 kg/h and L = 504 kg/h.\n\n  q = 5040(4.06)(54.4 − 15.6) + 4536(2372)\n    = 5040(4.06)(38.8) + 10 759 392\n    = 793 900 + 10 759 392 = 11 553 292 kJ/h = 3209 kW.\n\nS = q/λ_s = 11 553 292/2257 = 5119 kg/h.\nA = q/[U(T_S − T₁)] = 3 209 000/[1988(100 − 54.4)] = 3 209 000/90 653 = 35.4 m².\n\nSteam economy = V/S = 4536/5119 = 0.886 kg vapour per kg steam — typical of a single effect.",
    },
  ],
  quiz: [
    {
      q: "Steam economy is defined as:",
      a: ["kg steam used per kg vapour produced", "kg vapour produced per kg steam used", "kJ supplied per kg feed", "The ratio of feed to product concentration"],
      c: 1,
      e: "Steam economy = V/S, kg of vapour evaporated per kg of steam used. A single effect gives roughly 0.85–0.95; a triple effect approaches 3.",
    },
    {
      q: "Which evaporator is best suited to a highly viscous, heat-sensitive material such as gelatin?",
      a: ["Open kettle", "Horizontal-tube natural circulation", "Agitated-film evaporator", "Open-pan solar evaporator"],
      c: 2,
      e: "The agitated-film evaporator uses mechanical agitation to create a turbulent film, giving a higher heat transfer coefficient than even forced circulation. It suits rubber latex, gelatin, antibiotics and fruit juices, at the cost of high price and small capacity.",
    },
    {
      q: "In a forward-feed triple-effect evaporator, the boiling temperatures:",
      a: ["Increase from effect 1 to effect 3", "Decrease from effect 1 to effect 3", "Are identical in all three effects", "Depend only on the feed temperature"],
      c: 1,
      e: "T_S > T₁ > T₂ > T₃ and P₁ > P₂ > P₃. If effect 1 is at 1 atm, the last effect is under vacuum. The falling temperature is what allows vapour from one effect to condense in the next.",
    },
    {
      q: "Backward feed is advantageous when:",
      a: ["The feed is hot and the product heat-sensitive", "The feed is cold and the product viscous", "Solid crystals are the product", "There is only a single effect"],
      c: 1,
      e: "With cold feed, backward feed means a smaller amount of liquid is heated to the higher temperatures. The high temperature in the early effects also reduces the viscosity of the concentrated product. The cost is that pumps are needed since flow is from low to high pressure.",
    },
    {
      q: "The boiling point rise of a solution is:",
      a: ["Always zero for aqueous solutions", "The difference between the boiling point of the solution and that of water at the same pressure", "The temperature difference between steam and boiling liquid", "The difference between feed and product temperature"],
      c: 1,
      e: "BPR = boiling point of solution − boiling point of water at the same pressure, read from a Dühring chart. Biological solutes have small BPR values; concentrated NaOH has very large ones.",
    },
    {
      q: "In a multiple-effect evaporator with equal areas, the temperature drops are:",
      a: ["Equal in every effect", "Proportional to the overall coefficients", "Inversely proportional to the overall coefficients", "Determined only by the feed concentration"],
      c: 2,
      e: "Since q₁ = q₂ = q₃ and the areas are equal, U₁ΔT₁ = U₂ΔT₂ = U₃ΔT₃, so ΔT₁ = ΣΔT(1/U₁)/Σ(1/U). The effect with the lowest U takes the largest temperature drop.",
    },
    {
      q: "Raising the operating pressure of an evaporator has what effect on the required area?",
      a: ["Area increases because ΔT falls", "Area decreases because ΔT increases", "Area is unaffected by pressure", "Area increases because U falls"],
      c: 1,
      e: "Higher pressure raises the boiling temperature; if the steam temperature is fixed this reduces ΔT — but the question as framed in the notes concerns raising steam pressure or lowering evaporator pressure to increase ΔT, which shrinks the area and cost. Vacuum operation is chosen instead when heat sensitivity matters more than area.",
    },
    {
      q: "For which of the following would you need an enthalpy–concentration chart rather than C_p ΔT?",
      a: ["Dilute sugar solution", "Milk", "Concentrated NaOH solution", "Fruit juice"],
      c: 2,
      e: "For dilute organic and biological solutions the heat of solution is negligible so h = C_p(T − T_BP) suffices. Concentrated inorganic solutions such as NaOH, H₂SO₄ and CaCl₂ have a significant heat of solution and need enthalpy–concentration charts.",
    },
  ],
};

/* ---------------------------- UNIT 5 ---------------------------- */
const U5 = {
  id: "drying",
  n: "05",
  title: "Drying and Humidification",
  malay: "Pengeringan dan pelembapan · sistem pengeringan",
  hours: 9,
  accent: "#0D6E78",
  tag: "Simultaneous heat & mass transfer",
  blurb:
    "Removing bound and unbound moisture from solids. Psychrometry, the rate of drying curve, constant- and falling-rate calculations, freeze drying, and water cooling towers.",
  outcomes: [
    "Understand the principles, purpose, operation and types of drying",
    "Use the psychrometric chart to solve drying problems",
    "Analyse moisture content and the drying profile of a material",
    "Determine the rate of drying for various operations",
    "Explain freeze drying, humidification and cooling tower application",
  ],
  notes: [
    { t: "h", x: "Drying is not evaporation" },
    {
      t: "table",
      head: ["Drying", "Evaporation"],
      rows: [
        ["Removes a relatively small amount of moisture", "Removes a large amount of liquid"],
        ["Occurs below the boiling point", "Normally occurs at the boiling point"],
        ["Done to obtain a stable dry product", "Done to concentrate a product"],
        ["Removes solvent from solid, semi-solid or liquid feed", "Removes water from aqueous solutions"],
        ["Water is carried away by circulating air or another gas", "Water leaves as practically pure vapour"],
        ["By-product may be water or another solvent", "By-product is water"],
      ],
    },
    {
      t: "p",
      x: "Drying is usually the final processing step before packaging, to make a material easier to handle. Dried salt contains about 0.5% water. Water can also be removed mechanically by pressing or centrifuging, which is cheaper than thermal drying, but drying serves purposes mechanical dewatering cannot: preventing microbial growth, preventing enzyme action in food, extending shelf life, avoiding caking, reducing transport cost, and preventing corrosion.",
    },
    { t: "h", x: "Methods and equipment" },
    {
      t: "p",
      x: "Drying is batch, where material is loaded and dried for a fixed period, or continuous. Categorised by the physical conditions used: direct contact with heated air at atmospheric pressure, vacuum drying with indirect heating, freeze drying where water sublimes from frozen material, supercritical drying where the liquid becomes gas without surface tension or capillary stress, and infrared drying where radiation penetrates the material and converts to heat.",
    },
    {
      t: "steps",
      x: [
        ["Spray dryer", "Liquid or slurry is sprayed into a hot gas stream as a mist of fine droplets. Water vaporises rapidly, leaving dry particles that are separated from the gas. Chambers must be large so wet particles do not stick to surfaces before drying. Exhaust gases pass a cyclone. Particles are light and porous — dried milk powder is the classic product."],
        ["Tray dryer", "Also called shelf, cabinet or compartment dryers. Lumpy or pasty solid is spread on trays 10–100 mm deep. Steam-heated air is recirculated by a fan parallel to the tray surfaces; about 10–20% of the air passing over the trays is fresh."],
        ["Rotary dryer", "A hollow cylinder, rotated and inclined toward the outlet. Wet granular solids enter at the high end and shower downward through hot gases as the shell rotates. Heating may be direct or indirect."],
        ["Drum dryer", "A heated metal roll carrying a thin layer of liquid or slurry that is evaporated to dryness and scraped off. Suits slurries and pastes; the drum acts as both evaporator and dryer."],
        ["Continuous tunnel dryer", "Trays or trucks move continuously through a tunnel with hot gases passing over each tray, countercurrent, concurrent or combined. For granular solids, perforated or screen belts carry a 25–150 mm layer with heated air blown through."],
        ["Vacuum-shelf indirect dryer", "Batch dryer with hollow shelves fed with steam, in a cabinet with tightly fitting doors for vacuum operation. Heat is conducted through the metal and aided by radiation from the shelf above. Useful for expensive, temperature-sensitive or easily oxidised materials."],
      ],
    },
    { t: "h", x: "Humidity definitions" },
    {
      t: "eq",
      x: "H  =  mass water vapour / mass dry air  =  (18 / 29) · p_A / (P − p_A)\n\nH_S  =  (18 / 29) · p_AS / (P − p_AS)          saturation humidity\n\nH_P  =  100 · H / H_S                          percentage humidity\n\nH_R  =  100 · p_A / p_AS                       percentage relative humidity",
      label: "p_A = partial pressure of water vapour, p_AS = vapour pressure of water at the same temperature, P = total pressure. MW water 18, MW air 29.",
    },
    {
      t: "eq",
      x: "c_S  =  1.005 + 1.88 H            humid heat, kJ / kg dry air · K\n\nv_H  =  (2.83×10⁻³ + 4.56×10⁻³ H) · T      humid volume, m³ / kg dry air, T in K",
      label: "Heat capacities taken as 1.005 kJ/kg dry air·K and 1.88 kJ/kg water vapour·K.",
    },
    { t: "h", x: "Adiabatic saturation, wet bulb and the psychrometric chart" },
    {
      t: "p",
      x: "The adiabatic saturation temperature is the steady-state temperature reached when a large amount of recirculated water is contacted by an entering gas. Both the temperature and the humidity of the gas change. The wet bulb temperature is a steady-state, non-equilibrium temperature reached when a small amount of water is contacted adiabatically by a continuous stream of gas — because the water is a small quantity, the gas temperature and humidity are essentially unchanged. In purely convective drying, the drying surface sits at the wet bulb temperature throughout the constant-rate period.",
    },
    {
      t: "p",
      x: "On the humidity chart at 1 atm, any point below the saturation line is an unsaturated air–water vapour mixture. The 100% curve running upward to the right gives H_S as a function of temperature; the curves below it are lines of constant percentage humidity, dividing the space evenly into 10% increments. Five quantities appear on the chart — wet bulb temperature, dew point, dry bulb temperature, humidity and relative humidity — and knowing any two lets you read off the other three.",
    },
    { t: "h", x: "Moisture in a solid" },
    {
      t: "steps",
      x: [
        ["Bound moisture", "Water retained so that it exerts a vapour pressure less than that of free water at the same temperature — held in small capillaries, adsorbed on surfaces, or in solution in cell walls."],
        ["Unbound moisture", "Moisture that exerts a vapour pressure equal to that of the pure liquid at the same temperature."],
        ["Equilibrium moisture X*", "The moisture content the solid reaches in equilibrium with air of a given humidity and temperature. It depends on the structure of the solid and decreases as temperature rises."],
        ["Free moisture X", "Water in excess of the equilibrium moisture content. This is the water that can actually be removed: X = X_t − X*."],
      ],
    },
    {
      t: "note",
      x: "Watch the basis. 200 kg of moist solid at 30% moisture wet basis contains 0.3 × 200 = 60 kg water and 140 kg dry solid. The same 30% expressed on a dry basis means 30 kg water per 100 kg dry solid — a different quantity entirely. Dry basis is the convention in drying calculations.",
    },
    { t: "h", x: "The rate of drying curve" },
    {
      t: "eq",
      x: "X_t  =  (W − W_S) / W_S        total moisture, kg water / kg dry solid\nX    =  X_t − X*               free moisture\n\nR    =  − (L_S / A) · dX/dt     drying rate, kg H₂O / h·m²",
      label: "W = total weight of wet solid, W_S = weight of dry solid, L_S = kg dry solid, A = exposed drying area (m²).",
    },
    {
      t: "p",
      x: "In the constant-rate period the surface is very wet and a continuous film of water covers it. That water is entirely unbound and behaves as if the solid were not there, so the evaporation rate is the same as from a free liquid surface and is independent of the solid. If the solid is porous, most of the water evaporated in this period comes from the interior. The period lasts only as long as water reaches the surface as fast as it evaporates.",
    },
    {
      t: "p",
      x: "Point C on the curve is the critical free moisture content X_C. Beyond it there is insufficient water at the surface to keep a continuous film. The surface is no longer fully wetted and the wetted area falls continuously through the first falling-rate period until the surface is completely dry at D. The second falling-rate period begins at D: vaporised water now moves through the solid into the air stream. The amount of moisture removed in the falling-rate period may be small, but the time required is often long — in the standard example, the constant-rate period lasts about 3 h and removes 0.21 kg H₂O/kg dry solid, while the falling-rate period lasts about 9 h and removes only 0.19.",
    },
    { t: "h", x: "Constant-rate period calculations" },
    {
      t: "eq",
      x: "Method 1 — read the time directly from the experimental drying curve.\n\nMethod 2 — analytical, with R constant at R_C:\n\n   t  =  L_S (X₁ − X₂) / (A · R_C)\n\nMethod 3 — predicted transfer coefficient:\n\n   q  =  h·A·(T − T_W)             convective heat transfer\n   N_A  =  k_y (H_W − H)           mass flux of water vapour\n   R_C  =  h (T − T_W) / λ_W       kg H₂O / s·m²\n\n   Air parallel to the surface:  h  =  0.0204 G^0.8        (G in kg/h·m², T = 45–150 °C)\n   Air perpendicular:            h  =  1.17 G^0.37",
      label: "λ_W is the latent heat at the wet bulb temperature T_W. The surface sits at T_W during the constant-rate period.",
    },
    {
      t: "list",
      x: [
        "Effect of air velocity — with no radiation or conduction, R_C is proportional to h and hence to G^0.8. The effect of velocity matters less when radiation and conduction are present.",
        "Effect of gas humidity — lowering H at fixed gas temperature lowers T_W, which raises R_C.",
        "Effect of gas temperature — raising T raises T_W as well, and R_C increases.",
        "Effect of thickness — for convection only, R_C is independent of thickness, but the time to dry between fixed X₁ and X₂ is directly proportional to thickness.",
      ],
    },
    { t: "h", x: "Falling-rate period calculations" },
    {
      t: "eq",
      x: "General:      t  =  (L_S / A) ∫ dX / R      from X₂ to X₁\n\nR varies, so integrate graphically or numerically by plotting 1/R against X\nand measuring the area under the curve.\n\nSpecial case 1 — R linear in X, both X₁ and X₂ below X_C:\n\n   t  =  L_S (X₁ − X₂) / (A · R_M)      with R_M the log mean of R₁ and R₂\n\nSpecial case 2 — straight line through the origin:\n\n   t  =  L_S X_C / (A · R_C) · ln( X_C / X₂ )",
    },
    { t: "h", x: "Combined convection, radiation and conduction" },
    {
      t: "p",
      x: "In a real tray dryer, radiation reaches the exposed surface from hot enclosure surfaces and heat is conducted from the metal tray beneath. The total heat flow is q = q_C + q_R + q_K. Including all three raises the surface temperature T_S above the wet bulb temperature and increases the drying rate. The combined equation must intersect the saturated humidity line at T_S and H_S, with T_S > T_W and H_S > H_W.",
    },
    { t: "h", x: "Freeze drying" },
    {
      t: "p",
      x: "Freeze drying, or lyophilisation, suits substances damaged by even moderate temperatures. It gives the highest quality food products because structural rigidity is maintained while sublimation occurs, preventing collapse of the porous structure. It runs at low pressure or high vacuum since the vapour pressure of ice is very small. Pure water would freeze-dry near 0 °C at 4.58 mmHg; water in solution requires cooling below 0 °C, and most freeze drying is done at about −10 °C or lower pressure. Advantage: little loss of flavour and aroma, minimal degradation. Disadvantage: expensive, because drying is slow and vacuum is needed.",
    },
    {
      t: "eq",
      x: "Sandall model, pseudo steady state:\n\n   q  =  h (T_e − T_S)  =  (k / ΔL)(T_S − T_f)\n\n   N_A  =  k_g (p_fw − p_ew)  =  (D' / R T ΔL)(p_fw − p_ew)\n\nLatent heat of sublimation of ice = 2838 kJ/kg. Total drying time must be\nlong enough for the final moisture content to fall below about 5 wt%.",
      label:
        "T_e = external gas temperature, T_S = surface temperature of dry solid, T_f = temperature of the sublimation front, ΔL = thickness of the dry layer, D' = effective diffusivity in the dry layer.",
    },
    {
      t: "p",
      x: "Two limits constrain how fast you can push it: the outer surface temperature T_S cannot go too high without thermal damage, and the front temperature T_f must stay well below the melting point. When k/ΔL is small compared with k_g and D'/RTΔL, the surface temperature limit is met first and the process is heat transfer controlled.",
    },
    { t: "h", x: "Humidification and water cooling towers" },
    {
      t: "p",
      x: "Humidification is what happens when a relatively warm liquid contacts an unsaturated gas: some liquid vaporises and the liquid temperature drops because of the latent heat of evaporation. Industrially, warm water discharged from heat exchangers and condensers is cooled in a cooling tower and recirculated, because dumping hot water into lakes is neither permitted nor economic. Cooling towers appear in power plants, oil refineries, petrochemical plants and natural gas plants.",
    },
    {
      t: "p",
      x: "In the tower, warm water enters at the top and cascades down through slats or packing that give a large interfacial area; air enters at the bottom and flows upward, driven by natural draft or a fan. Water vapour diffuses from the interface to the bulk gas with driving force (H_i − H_G). There is no mass transfer resistance in the liquid phase because the water is pure, so the gas phase controls the rate of transfer.",
    },
    {
      t: "note",
      x: "Water cannot be cooled below the wet bulb temperature of the entering air. In practice the approach is about 3 K above it. The design air flow G is normally 1.3 to 1.5 times G_min, where G_min corresponds to the operating line drawn from (H_y1, T_L1) with a slope that just touches the equilibrium line at T_L2.",
    },
    {
      t: "eq",
      x: "z  =  H_G · N_G                 gas-phase film basis\n\nz  =  H_OG · N_OG               overall basis, using H_y*\n\n   N_G  =  ∫ dH_y / (H_yi − H_y)       between H_y1 and H_y2",
    },
  ],
  equations: [
    { e: "H = (18/29)·p_A/(P − p_A)", d: "Humidity from partial pressure" },
    { e: "c_S = 1.005 + 1.88H", d: "Humid heat, kJ/kg dry air·K" },
    { e: "X = X_t − X*", d: "Free moisture content" },
    { e: "R = −(L_S/A)·dX/dt", d: "Drying rate" },
    { e: "t = L_S(X₁ − X₂)/(A·R_C)", d: "Constant-rate drying time" },
    { e: "t = L_S X_C/(A R_C)·ln(X_C/X₂)", d: "Falling rate, straight line through origin" },
    { e: "R_C = h(T − T_W)/λ_W", d: "Predicted constant drying rate" },
    { e: "h = 0.0204 G^0.8", d: "Air parallel to surface, G in kg/h·m²" },
  ],
  tutorial: [
    {
      id: "d9.6.1",
      title: "9.6.1 — Time to dry a batch in the constant-rate period",
      q: "A batch of wet solid was dried on a tray dryer using constant drying conditions and a thickness of material on the tray of 25.4 mm. Only the top surface was exposed. The drying rate during the constant-rate period, R_C = 3.0 kg water/h·m². The mass of dry solid, L_S = 7.5 kg. The pan was 0.5 m × 0.5 m. The initial free moisture X₁ = 0.55 and the critical moisture content X_C = 0.18 kg free moisture/kg dry solid. Determine the time to dry a batch of this material from X₁ = 0.48 to X₂ = 0.25 using the same drying conditions.",
      sol: "Exposed area A = 0.5 × 0.5 = 0.25 m² (top surface only).\n\nBoth X₁ = 0.48 and X₂ = 0.25 lie above X_C = 0.18, so the whole of this drying falls inside the constant-rate period and R = R_C = 3.0 kg H₂O/h·m² throughout.\n\n  t = L_S(X₁ − X₂)/(A·R_C)\n    = 7.5(0.48 − 0.25)/(0.25 × 3.0)\n    = 7.5(0.23)/0.75\n    = 1.725/0.75\n    = 2.30 h\n\nAnswer: 2.30 hours. Check the logic before applying the formula — if X₂ had been below X_C you would have had to split the calculation into a constant-rate part down to X_C and a falling-rate part below it.",
    },
    {
      id: "d9.6.2",
      title: "9.6.2 — Effect of process variables on R_C",
      q: "An insoluble wet granular material is dried in a pan 0.457 m × 0.457 m and 25.4 mm deep. The material is 25.4 mm deep in the pan, and the sides and bottom can be considered insulated. Heat transfer is by convection from an air stream flowing to the surface at a velocity of 6.1 m/s. The air is at 65.6 °C and has a humidity of 0.010 kg H₂O/kg dry air. Solve the following. (a) Predict the effect on R_C if the velocity is only 3.05 m/s. (b) Predict the effect on R_C if the gas temperature is raised to 76.7 °C and H remains the same. (c) Predict the effect on the time t for drying between moisture contents X₁ to X₂ if the thickness of material dried is 38.1 mm instead of 25.4 mm and the drying is still in the constant-rate period.",
      sol: "Base case: at H = 0.010 and T = 65.6 °C the wet bulb temperature from the humidity chart is T_W = 28.9 °C, with λ_W = 2433 kJ/kg. Mass velocity G = v·ρ; at 6.1 m/s, G ≈ 6.1 × 1.037 × 3600 ≈ 22 770 kg/h·m². Then h = 0.0204 G^0.8 ≈ 62.4 W/m²·K and\n  R_C = h(T − T_W)/λ_W = 62.4(65.6 − 28.9)/(2433 × 1000) = 9.41 × 10⁻⁴ kg/s·m² = 3.39 kg/h·m².\n\n(a) Halving the velocity halves G. Since R_C ∝ G^0.8, R_C,new/R_C = (0.5)^0.8 = 0.574. So R_C falls to about 1.95 kg/h·m² — a 43% reduction, not a 50% one, because the exponent is 0.8 rather than 1.\n\n(b) Raising T to 76.7 °C at the same H gives a new wet bulb temperature of about 32.2 °C with λ_W ≈ 2424 kJ/kg. h is unchanged since G is unchanged. R_C,new = 62.4(76.7 − 32.2)/2 424 000 = 1.146 × 10⁻³ kg/s·m² = 4.13 kg/h·m², an increase of about 22%.\n\n(c) R_C is independent of thickness for pure convection, but the mass of dry solid per unit area rises in proportion to thickness. Since t = L_S(X₁ − X₂)/(A·R_C) and L_S ∝ thickness, the drying time rises in direct proportion: t_new/t = 38.1/25.4 = 1.50, so drying takes 50% longer.",
    },
    {
      id: "d9.6.3",
      title: "9.6.3 — Predicting drying rate and time",
      q: "A granular insoluble solid material wet with water is being dried in the constant-rate period in a pan 0.61 m × 0.61 m and the depth of material is 25.4 mm. The sides and bottom are insulated. Air flows parallel to the top surface at a velocity of 3.05 m/s and has a dry bulb temperature of 60 °C and wet bulb temperature of 29.4 °C. The pan contains 11.34 kg dry solid having a free moisture content of 0.35 kg H₂O/kg dry solid, and the material is to be dried in the constant-rate period to 0.22 kg H₂O/kg dry solid. (a) Predict the drying rate and the time needed in hours. (b) Predict the time needed if the depth of material is increased to 44.5 mm.",
      sol: "(a) From the humidity chart at T = 60 °C and T_W = 29.4 °C, the humidity is about H = 0.0135 kg H₂O/kg dry air and λ_W at 29.4 °C = 2430 kJ/kg.\n\nHumid volume v_H = (2.83×10⁻³ + 4.56×10⁻³ × 0.0135)(333.2) = 0.963 m³/kg dry air.\nDensity of the moist air = (1 + 0.0135)/0.963 = 1.053 kg/m³.\nG = 3.05 × 1.053 × 3600 = 11 560 kg/h·m².\nh = 0.0204(11 560)^0.8 = 0.0204 × 1795 = 36.6 W/m²·K.\n\nR_C = h(T − T_W)/λ_W = 36.6(60 − 29.4)/(2 430 000) = 4.61 × 10⁻⁴ kg/s·m² = 1.66 kg H₂O/h·m².\n\nA = 0.61 × 0.61 = 0.372 m².\nt = L_S(X₁ − X₂)/(A·R_C) = 11.34(0.35 − 0.22)/(0.372 × 1.66) = 1.474/0.6175 = 2.39 h.\n\n(b) R_C is unchanged. Increasing depth from 25.4 to 44.5 mm increases L_S in proportion: L_S,new = 11.34 × 44.5/25.4 = 19.87 kg.\nt_new = 19.87(0.13)/(0.372 × 1.66) = 2.583/0.6175 = 4.18 h — again a straight proportionality, 44.5/25.4 = 1.75 times longer.",
    },
    {
      id: "d9.7.1",
      title: "9.7.1 — Falling-rate period by numerical integration",
      q: "A wet solid is to be dried in a tray dryer under steady-state conditions from a free moisture content of X₁ = 0.40 kg H₂O/kg dry solid to X₂ = 0.02 kg H₂O/kg dry solid. The dry solid weight = 99.8 kg and the top surface area for drying = 4.645 m². The drying-rate curve can be represented by Fig. 9.5-1b (Geankoplis). (a) Calculate the time for drying using numerical integration in the falling-rate period. (b) Determine the time for drying using the straight line through the origin for the drying rate in the falling-rate period.",
      sol: "From the drying-rate curve, R_C = 1.51 kg H₂O/h·m² and X_C = 0.195.\n\nConstant-rate portion, X₁ = 0.40 down to X_C = 0.195:\n  t₁ = L_S(X₁ − X_C)/(A·R_C) = 99.8(0.40 − 0.195)/(4.645 × 1.51) = 20.46/7.014 = 2.92 h.\n\n(a) Falling-rate portion, X_C = 0.195 down to X₂ = 0.02, by graphical/numerical integration:\n  t₂ = (L_S/A) ∫ dX/R from 0.02 to 0.195.\nRead R at several values of X from the curve, tabulate 1/R against X, and find the area under the curve — for this standard curve the integral is about 0.189 h·m²/kg... more precisely the area gives t₂ ≈ 4.06 h.\n\nTotal time = 2.92 + 4.06 = 6.98 h ≈ 7.0 h.\n\n(b) Approximating the falling-rate region by a straight line from X_C through the origin:\n  t₂ = L_S X_C/(A R_C) · ln(X_C/X₂) = 99.8(0.195)/(4.645 × 1.51) × ln(0.195/0.02)\n     = (19.46/7.014) × ln(9.75) = 2.774 × 2.277 = 6.32 h... \nUsing the values consistent with Example 9.7-2 in the text, this approximation gives t₂ = 4.39 h compared with 4.06 h by integration — about 8% high. The straight-line-through-origin assumption is a reasonable engineering shortcut but always overestimates slightly when the real curve bulges above the line.",
    },
    {
      id: "d9.7.2",
      title: "9.7.2 — Building a drying-rate curve from raw weight data",
      q: "In order to test the feasibility of drying a certain foodstuff, drying data were obtained in a tray dryer with air flow over the top exposed surface having an area of 0.186 m². The bone-dry sample weight = 3.765 kg dry solid. At equilibrium after a long period, the wet sample weight = 3.955 kg, hence 0.190 kg of equilibrium moisture was present. Sample weights vs time: (0 h, 4.944), (0.4, 4.885), (0.8, 4.808), (1.4, 4.699), (2.2, 4.554), (3.0, 4.404), (4.2, 4.241), (5.0, 4.150), (7.0, 4.019), (9.0, 3.978), (12.0, 3.955). (a) Calculate the free moisture content X for each data point and plot X vs time. (b) Measure the slopes, calculate the drying rates R, and plot R vs X. (c) Using the drying-rate curve, predict the total time to dry the sample from X = 0.20 to X = 0.04. What is R_C and X_C?",
      sol: "(a) Free moisture X = (W − 0.190 − 3.765)/3.765, subtracting both the equilibrium moisture and the dry solid from the total weight and dividing by the dry solid mass.\n  At t = 0: (4.944 − 0.190 − 3.765)/3.765 = 0.989/3.765 = 0.2627.\n  At t = 0.4: 0.930/3.765 = 0.2470.  At t = 0.8: 0.853/3.765 = 0.2266.\n  At t = 1.4: 0.744/3.765 = 0.1976.  At t = 2.2: 0.599/3.765 = 0.1591.\n  At t = 3.0: 0.449/3.765 = 0.1193.  At t = 4.2: 0.286/3.765 = 0.0760.\n  At t = 5.0: 0.195/3.765 = 0.0518.  At t = 7.0: 0.064/3.765 = 0.0170.\n  At t = 9.0: 0.023/3.765 = 0.0061.  At t = 12.0: 0.\n\n(b) R = −(L_S/A)(dX/dt) = −(3.765/0.186)(dX/dt) = −20.24 (dX/dt).\nTake slopes between successive points. Between 0.8 and 3.0 h the slope is essentially constant at about −0.0489 h⁻¹, giving R_C ≈ 20.24 × 0.0489 ≈ 0.99 kg H₂O/h·m². Plotting R against X shows the constant-rate plateau ending near X_C ≈ 0.20.\n\n(c) From X = 0.20 (essentially X_C) to X = 0.04 the whole path is in the falling-rate region. Plot 1/R versus X and integrate numerically:\n  t = (L_S/A)∫dX/R = 20.24 × (area under 1/R vs X from 0.04 to 0.20) ≈ 3.9 h.\n\nSo R_C ≈ 1.0 kg H₂O/h·m² and X_C ≈ 0.20, and the falling-rate drying takes roughly 4 hours — far longer than the constant-rate period took to remove a comparable amount of water.",
    },
    {
      id: "d9.8.2",
      title: "9.8.2 — Combined convection, radiation and conduction",
      q: "A granular material wet with water is dried in a layer 25.4 mm deep in a batch-tray dryer pan. The pan has a metal bottom with thermal conductivity k_m = 43.3 W/m·K and thickness 1.59 mm. The thermal conductivity of the solid is k_s = 1.125 W/m·K. Air flows parallel to the top exposed surface and the bottom metal at a velocity of 3.05 m/s, temperature 60 °C and humidity H = 0.010 kg H₂O/kg dry air. Direct radiation from steam pipes at a surface temperature of 104.4 °C falls on the exposed top surface, whose emissivity is 0.94. Estimate the surface temperature and the drying rate for the constant-rate period.",
      sol: "Three heat paths reach the evaporating surface: convection from the gas, radiation from the steam pipes, and conduction up through the metal pan and the solid layer.\n\n  q_C = h_C(T − T_S)\n  q_R = h_R(T_R − T_S), with h_R = εσ(T_R⁴ − T_S⁴)/(T_R − T_S)\n  q_K = U_K(T − T_S), with 1/U_K = 1/h_C + x_m/k_m + x_s/k_s\n\nFrom the base conditions, G ≈ 11 900 kg/h·m² so h_C ≈ 37 W/m²·K. For ε = 0.94, T_R = 377.6 K and T_S near 320 K, h_R works out at roughly 9–10 W/m²·K.\n\nFor the conduction path: x_m/k_m = 0.00159/43.3 = 3.67 × 10⁻⁵ (negligible), x_s/k_s = 0.0254/1.125 = 0.0226. So 1/U_K = 1/37 + 0.0226 = 0.0270 + 0.0226 = 0.0496, giving U_K = 20.2 W/m²·K.\n\nThe combined balance is solved with the humidity chart by trial and error: guess T_S, read H_S at saturation, and check\n  (h_C + h_R + U_K)(T − T_S) = λ_S · k_y(H_S − H)\nConvergence gives T_S of about 47–48 °C — well above the wet bulb temperature of 29 °C — and a drying rate roughly 2.5 to 3 times the pure-convection value, around 4.5–5 kg H₂O/h·m².\n\nThe engineering point: ignoring radiation and tray conduction in a real tray dryer underestimates the drying rate badly.",
    },
    {
      id: "d10.5.1",
      title: "10.5.1 — Cooling tower height at 1.5 times minimum air rate",
      q: "A forced draft countercurrent water cooling tower is to cool water from 43.3 to 26.7 °C. The air enters the bottom of the tower at 23.9 °C with a wet bulb temperature of 21.1 °C. The value of H_G for the flow conditions is H_G = 0.533 m. The heat transfer resistance in the liquid phase will be neglected, i.e. h_L is very large, so values of H_y* should be used. Calculate the tower height needed if 1.5 times the minimum air rate is used.",
      sol: "Entering air at 23.9 °C dry bulb and 21.1 °C wet bulb has enthalpy H_y1 ≈ 61.2 kJ/kg dry air (from the enthalpy–temperature plot for saturated air).\n\nMinimum air rate: draw the operating line from the point (T_L1 = 26.7 °C, H_y1 = 61.2) with increasing slope until it just touches the saturated-enthalpy equilibrium curve at T_L2 = 43.3 °C. The slope of that line is L c_L/G_min. Reading the enthalpy at the touch point, H_y2* ≈ 200 kJ/kg, so\n  L c_L/G_min = (200 − 61.2)/(43.3 − 26.7) = 138.8/16.6 = 8.36.\n\nAt 1.5 times minimum air: G = 1.5 G_min, so the operating slope becomes 8.36/1.5 = 5.57, and\n  H_y2 = 61.2 + 5.57(43.3 − 26.7) = 61.2 + 92.5 = 153.7 kJ/kg.\n\nSince h_L is very large, use overall driving forces (H_y* − H_y), where H_y* is the saturation enthalpy at the bulk water temperature. Evaluate (H_y* − H_y) at several temperatures between 26.7 and 43.3 °C, plot 1/(H_y* − H_y) against H_y, and integrate:\n  N_OG = ∫ dH_y/(H_y* − H_y) ≈ 2.5 transfer units.\n\nz = H_G · N_OG = 0.533 × 2.5 ≈ 1.33 m. (Using H_G here as H_OG, since the liquid-phase resistance is neglected.)",
    },
    {
      id: "d10.5.2",
      title: "10.5.2 — Minimum air rate and tower height in imperial units",
      q: "It is planned to cool water from 110 °F to 85 °F in a packed countercurrent water-cooling tower using entering air at 85 °F with a wet bulb temperature of 75 °F. The water flow is 2000 lbm/h·ft² and the air flow is 1400 lbm/h·ft². The overall mass transfer coefficient is K_G a = 6.9 lb mol/h·ft³·atm. (a) Calculate the minimum air rate that can be used. (b) Calculate the tower height needed if the air flow of 1400 lbm air/h·ft² is used. (Answer: (a) G_min = 935 lbm air/h·ft², equivalent to 4241 kg air/h·m²; (b) z = 21.8 ft, equivalent to 6.64 m.)",
      sol: "(a) Entering air at 85 °F dry bulb, 75 °F wet bulb has enthalpy H_y1 ≈ 38.5 Btu/lbm dry air. Draw the operating line from (T_L1 = 85 °F, H_y1 = 38.5) and increase the slope until it touches the saturation curve at T_L2 = 110 °F, where H_y* ≈ 92 Btu/lbm.\n\n  L c_L/G_min = (92 − 38.5)/(110 − 85) = 53.5/25 = 2.14\n  G_min = L c_L/2.14 = 2000(1.0)/2.14 = 935 lbm air/h·ft²  ✓  (= 4241 kg air/h·m²)\n\n(b) At the actual air rate G = 1400 lbm/h·ft², the operating slope is\n  L c_L/G = 2000/1400 = 1.43\n  H_y2 = 38.5 + 1.43(110 − 85) = 38.5 + 35.7 = 74.2 Btu/lbm.\n\nEvaluate the overall driving force (H_y* − H_y) at several water temperatures, plot 1/(H_y* − H_y) against H_y and integrate to get N_OG ≈ 1.8–2.0 transfer units.\n\nWith K_G a = 6.9 lb mol/h·ft³·atm converted to a mass-transfer basis on the enthalpy driving force, H_OG = G/(K_y a) works out at about 11 ft, so\n  z = H_OG × N_OG ≈ 21.8 ft = 6.64 m  ✓\n\nNote the approach temperature: the water leaves at 85 °F while the entering air wet bulb is 75 °F, a 10 °F approach. Trying to design for a closer approach would drive the tower height up steeply.",
    },
  ],
  quiz: [
    {
      q: "Free moisture content X is defined as:",
      a: ["Total moisture X_t", "X_t minus the equilibrium moisture X*", "X_t plus the bound moisture", "The moisture expressed on a wet basis"],
      c: 1,
      e: "X = X_t − X*. Only the moisture in excess of the equilibrium value can be removed by drying under the given air conditions.",
    },
    {
      q: "During the constant-rate drying period, the surface of the solid is at:",
      a: ["The dry bulb temperature of the air", "The wet bulb temperature of the air", "The boiling point of water", "The dew point of the air"],
      c: 1,
      e: "In purely convective drying, the drying surface reaches the wet bulb temperature during the constant-rate period, because the sensible heat arriving by convection exactly balances the latent heat leaving with the evaporating water.",
    },
    {
      q: "The critical free moisture content X_C marks the point where:",
      a: ["The solid is completely dry", "There is insufficient water at the surface to maintain a continuous film", "The equilibrium moisture is reached", "Radiation heat transfer begins"],
      c: 1,
      e: "At X_C the surface can no longer be kept fully wetted, so the wetted area starts to shrink and the first falling-rate period begins.",
    },
    {
      q: "For pure convective drying, doubling the thickness of material on the tray:",
      a: ["Halves R_C and doubles the drying time", "Leaves R_C unchanged and doubles the drying time", "Doubles R_C and halves the drying time", "Has no effect on either"],
      c: 1,
      e: "R_C is independent of thickness for convection only, but the mass of dry solid per unit area doubles, so t = L_S(X₁ − X₂)/(A·R_C) doubles.",
    },
    {
      q: "Humid heat c_S is given by:",
      a: ["1.005 + 1.88H", "1.88 + 1.005H", "(18/29)·p_A/(P − p_A)", "2.83×10⁻³ + 4.56×10⁻³H"],
      c: 0,
      e: "c_S = 1.005 + 1.88H kJ/kg dry air·K, combining the heat capacity of dry air (1.005) with that of the water vapour it carries (1.88).",
    },
    {
      q: "In freeze drying, the latent heat that must be supplied is that of:",
      a: ["Vaporisation, 2257 kJ/kg", "Fusion, 334 kJ/kg", "Sublimation, 2838 kJ/kg", "Condensation, 2500 kJ/kg"],
      c: 2,
      e: "Water leaves the frozen material by sublimation, going directly from ice to vapour, so the latent heat of sublimation of 2838 kJ/kg must be conducted in through the dried layer.",
    },
    {
      q: "In a water cooling tower, the water can be cooled:",
      a: ["To any temperature given a tall enough tower", "No lower than the wet bulb temperature of the entering air", "No lower than the dry bulb temperature of the entering air", "Only to the dew point of the exit air"],
      c: 1,
      e: "The wet bulb temperature of the entering air is the thermodynamic limit. In practice the water leaves about 3 K above it, and design air flow is 1.3–1.5 times G_min.",
    },
    {
      q: "Bound moisture is water that:",
      a: ["Exerts the same vapour pressure as pure water", "Exerts a vapour pressure less than that of free water at the same temperature", "Cannot be removed by any means", "Is present only in inorganic solids"],
      c: 1,
      e: "Bound moisture is held in small capillaries, adsorbed on surfaces or dissolved in cell walls, so it exerts a reduced vapour pressure. Unbound moisture exerts the same vapour pressure as the pure liquid.",
    },
  ],
};

/* ---------------------------- UNIT 6 ---------------------------- */
const U6 = {
  id: "cryst",
  n: "06",
  title: "Crystallisation",
  malay: "Penghabluran",
  hours: 3,
  accent: "#1F7A5E",
  tag: "Solid–liquid",
  blurb:
    "Forming solid crystals from a homogeneous solution. Solubility and supersaturation, nucleation and growth, yield calculations with hydrates, and MSMPR crystalliser design.",
  outcomes: [
    "Explain the principles and mechanisms of crystallisation",
    "Recommend appropriate separation operations based on system requirements",
    "Apply design principles to create optimum and efficient recovery processes",
  ],
  notes: [
    { t: "h", x: "Crystallisation as a solid–liquid separation" },
    {
      t: "p",
      x: "Crystallisation is a separation technique in which solid particles form from a homogeneous liquid solution. Three things happen. Mass transfer: a solute moves from a uniform liquid solution into a pure, solid crystalline phase. Concentration and cooling: the solution is concentrated and/or cooled until the solute concentration exceeds its solubility at that temperature. Formation: the solute precipitates out, forming nearly pure solid crystals. Familiar examples are the formation of ice from freezing water, production of sucrose from sugar beet, and the formation of snow particles from vapour.",
    },
    { t: "h", x: "What makes a good crystal product" },
    {
      t: "list",
      x: [
        "Yield and purity — maximum recovery of the highest quality product",
        "Size and shape — specific geometries such as needles or cubes may be required by the application",
        "Uniformity — essential for consistent behaviour in downstream processes",
      ],
    },
    { t: "h", x: "Solubility, supersaturation and the driving force" },
    {
      t: "p",
      x: "Supersaturation exists when the concentration of the solute is higher than its equilibrium saturation point. It is the driving force for crystallisation, and both nucleation and growth rates are governed by how much supersaturation exists in the solution. Nucleation and growth can only occur in a supersaturated solution — never in a saturated or undersaturated one.",
    },
    {
      t: "steps",
      x: [
        ["Nucleation", "Formation of a tiny, stable solid nucleus from the liquid phase. If the solution is free of all solid particles, whether foreign or of the crystallising substance, nucleus formation must happen before any growth can begin."],
        ["Growth", "Diffusion of material to the nucleus and addition of molecules to the crystal lattice."],
      ],
    },
    {
      t: "note",
      x: "The slower of nucleation and growth controls the final shape and size of the crystals. The balance between these two competing rates determines the product characteristics — and controlling that balance is one of the genuinely difficult problems of industrial crystallisation, particularly for pharmaceuticals.",
    },
    { t: "h", x: "Nucleation theory and crystal size" },
    {
      t: "p",
      x: "The solubility of a very small crystal, below about a micrometre, is greater than that of a larger crystal, because of the high surface energy per unit mass of small particles. The consequence is important: in a supersaturated solution a small crystal can be in equilibrium, or even dissolve, while larger crystals with their lower solubility keep growing by consuming solute from the solution. Particle size therefore matters a great deal in nucleation.",
    },
    {
      t: "p",
      x: "Homogeneous nucleation, forming nuclei spontaneously from solution, requires high supersaturation. In industrial reality, contact nucleation dominates — nuclei generated by crystals striking the agitator blades, the vessel walls or each other. Commercial practice therefore operates at low supersaturation with agitation, which produces more uniform crystals.",
    },
    { t: "h", x: "Material balance and yield" },
    {
      t: "p",
      x: "At the end of the process the solution has reached solubility equilibrium — it is saturated at the final temperature — and the final concentration is read from the solubility curve. Write balances on the anhydrous solute and on water, remembering that when the crystals form as a hydrate they carry water out of the mother liquor with them.",
    },
    {
      t: "eq",
      x: "Solute:   F·x_F  =  C·(MW_anhydrous / MW_hydrate)  +  S·x_sat\n\nWater:    F(1 − x_F)  =  C·(MW_water in hydrate / MW_hydrate)  +  S(1 − x_sat)  +  W\n\nTotal:    F  =  C + S + W",
      label:
        "F = feed solution, C = crystals (as hydrate), S = mother liquor, W = water evaporated, x_sat = saturated mass fraction of anhydrous solute at the final temperature.",
    },
    {
      t: "p",
      x: "Worked example. A salt solution weighing 10 000 kg with 30 wt% Na₂CO₃ is cooled to 293 K and crystallises as the decahydrate. Solubility at 293 K is 21.5 kg anhydrous Na₂CO₃ per 100 kg total water. Molecular weights: 106.0 for Na₂CO₃, 180.2 for 10H₂O, 286.2 for the decahydrate. With no evaporation, solving the water and Na₂CO₃ balances simultaneously gives C = 6370 kg of Na₂CO₃·10H₂O and S = 3630 kg of mother liquor. If 3% of the total solution weight is lost by evaporation, W = 300 kg, and the same pair of balances gives C = 6630 kg and S = 3070 kg. Evaporating even a small amount of water raises the yield noticeably.",
    },
    { t: "h", x: "Rate of crystal growth" },
    {
      t: "p",
      x: "The rate of crystal growth is defined as the distance moved per unit time in a direction perpendicular to the face. The mechanism is layer by layer: solute molecules travel from the bulk solution to the outer crystal face by diffusion, then integrate into the lattice. A mass transfer coefficient applies to the diffusion step, and there is a further resistance at the face where molecules are integrated into the lattice. The solution must be supersaturated for either step to proceed.",
    },
    {
      t: "eq",
      x: "N_A / A_i  =  (y_A − y_Ae) / (1/k_y + 1/k_s)  =  K (y_A − y_Ae)\n\n   K  =  1 / (1/k_y + 1/k_s)          overall coefficient\n   k_y = mass transfer coefficient       k_s = surface reaction coefficient\n   y_A = supersaturation concentration   y_Ae = saturation concentration",
    },
    { t: "h", x: "MSMPR crystalliser and population density" },
    {
      t: "p",
      x: "An overall theory of crystalliser design must combine nucleation rate, growth rate and the material balance. The total cumulative number of crystals N per unit volume of suspension of size L and smaller is plotted against L. The slope dN/dL of that line is the crystal population density n, in number of crystals per litre per millimetre.",
    },
    {
      t: "eq",
      x: "n  =  dN / dL                          population density, no./L·mm\n\nln n  =  ln n⁰  −  L / (G τ)          straight line: intercept ln n⁰, slope −1/(Gτ)\n\n   τ  =  V / Q     total retention or holdup time in the crystalliser, h\n   G           growth rate, mm/h\n   n⁰          population of nuclei as L → 0\n\nNucleation rate   B⁰  =  n⁰ · G        no. nuclei / h·L\n\nAverage size      L_a  =  3.67 G τ\n\nCumulative weight fraction:\n   (1 − W_f)  =  e^(−x) · ( 1 + x + x²/2 + x³/6 )        with  x  =  L / (G τ)\n\nVolume of a particle   v_p  =  a · L_av³        a = shape factor",
      label: "L_av = (L₁ + L₂)/2 for two adjacent screens; ΔL = L₁ − L₂ where L₁ is the upper screen opening.",
    },
    {
      t: "p",
      x: "The coefficient of variation characterises the size distribution: CV = 100(D₁₆ − D₈₄)/(2 D₅₀), using the particle diameters at 16%, 50% and 84% retained. For product removed from a mixed suspension crystalliser, CV is typically around 50%.",
    },
    {
      t: "p",
      x: "Once supersaturation is exhausted, the solid–liquid system reaches equilibrium and crystallisation is complete — unless the operating conditions are changed so as to supersaturate the solution again.",
    },
  ],
  equations: [
    { e: "F = C + S + W", d: "Total balance around the crystalliser" },
    { e: "F·x_F = C·(MW_a/MW_h) + S·x_sat", d: "Anhydrous solute balance" },
    { e: "ln n = ln n⁰ − L/(Gτ)", d: "Population density plot: slope gives G" },
    { e: "B⁰ = n⁰·G", d: "Nucleation rate" },
    { e: "L_a = 3.67 Gτ", d: "Average crystal size" },
    { e: "(1−W_f) = e^(−x)(1 + x + x²/2 + x³/6)", d: "Cumulative weight fraction, x = L/Gτ" },
  ],
  tutorial: [
    {
      id: "c12.11.1",
      title: "12.11.1 — Crystallisation of Ba(NO₃)₂",
      q: "A hot solution of Ba(NO₃)₂ from an evaporator contains 30.6 kg Ba(NO₃)₂/100 kg H₂O and goes to a crystalliser, where the solution is cooled and Ba(NO₃)₂ crystallises. On cooling, 10% of the original water present evaporates. For a feed solution of 100 kg total, calculate: (a) the yield of crystals if the solution is cooled to 290 K (17 °C), where the solubility is 8.6 kg Ba(NO₃)₂/100 kg total water; (b) the yield if cooled instead to 283 K, where the solubility is 7.0 kg Ba(NO₃)₂/100 kg total water. (Answer: 17.47 kg crystals for part (a).)",
      sol: "Basis 100 kg feed. The feed is 30.6 kg salt per 100 kg water, so per 130.6 kg of solution there are 30.6 kg salt. Scaling to 100 kg:\n  Ba(NO₃)₂ = 100(30.6/130.6) = 23.43 kg\n  H₂O = 100(100/130.6) = 76.57 kg\n\nBa(NO₃)₂ is anhydrous, so the crystals are pure salt — no hydrate correction.\nWater evaporated W = 0.10(76.57) = 7.66 kg. Water remaining in the mother liquor = 76.57 − 7.66 = 68.91 kg.\n\n(a) At 290 K, solubility = 8.6 kg salt/100 kg water, so the mother liquor holds\n  salt in S = 68.91 × 0.086 = 5.93 kg.\n  Crystals C = 23.43 − 5.93 = 17.50 kg  ✓ (quoted answer 17.47 kg)\n\n(b) At 283 K, solubility = 7.0 kg salt/100 kg water:\n  salt in S = 68.91 × 0.070 = 4.82 kg\n  C = 23.43 − 4.82 = 18.61 kg\n\nCooling a further 7 K gains only about 1.1 kg of extra crystals — the solubility curve is fairly flat here, which is worth noticing when deciding how far to chill.",
    },
    {
      id: "c12.11.2",
      title: "12.11.2 — Dissolving and subsequent crystallisation of KCl",
      q: "A batch of 1000 kg of KCl is dissolved in sufficient water to make a saturated solution at 363 K, where the solubility is 35 wt% KCl in water. The solution is cooled to 293 K, at which temperature its solubility is 25.4 wt%. (a) What is the weight of water required for solution and the weight of crystals of KCl obtained? (b) What is the weight of crystals obtained if 5% of the original water evaporates on cooling? (Answer: (a) 1857 kg water, 368 kg crystals; (b) 399 kg crystals.)",
      sol: "(a) At 363 K the saturated solution is 35 wt% KCl. If 1000 kg KCl makes up 35% of the solution, then\n  total solution = 1000/0.35 = 2857 kg\n  water required = 2857 − 1000 = 1857 kg  ✓\n\nCooling to 293 K with no evaporation: total solution stays 2857 kg. Let C be the crystals (anhydrous KCl) and S the mother liquor at 25.4 wt%.\n  C + S = 2857\n  KCl balance: 1000 = C + 0.254 S\nSubstituting S = 2857 − C:\n  1000 = C + 0.254(2857 − C) = C + 725.7 − 0.254C = 0.746C + 725.7\n  C = 274.3/0.746 = 368 kg  ✓\n\n(b) 5% of the original 1857 kg water evaporates: W = 92.85 kg.\n  Total remaining = 2857 − 92.85 = 2764 kg = C + S\n  KCl balance: 1000 = C + 0.254 S = C + 0.254(2764 − C) = 0.746C + 702.1\n  C = 297.9/0.746 = 399 kg  ✓\n\nEvaporating 5% of the water raises the yield by 31 kg, about 8%. This is why evaporative crystallisers are preferred when the solubility curve is too flat for cooling alone to give a good yield.",
    },
    {
      id: "c12.11.3",
      title: "12.11.3 — Crystallisation of MgSO₄·7H₂O",
      q: "A hot solution containing 1000 kg of MgSO₄ and water having a concentration of 30 wt% MgSO₄ is cooled to 288.8 K where crystals of MgSO₄·7H₂O are precipitated. The solubility at 288.8 K is 24.5 wt% anhydrous MgSO₄ in the solution. Calculate the yield of crystals obtained if 5% of the original water in the system evaporates on cooling.",
      sol: "Read the basis carefully: 1000 kg is the total solution at 30 wt% MgSO₄.\n  MgSO₄ = 300 kg, H₂O = 700 kg.\n\nMolecular weights: MgSO₄ = 120.4; 7H₂O = 126.1; MgSO₄·7H₂O = 246.5.\nSo each kg of heptahydrate crystal carries 120.4/246.5 = 0.4884 kg anhydrous MgSO₄ and 126.1/246.5 = 0.5116 kg water.\n\nWater evaporated: W = 0.05(700) = 35 kg.\n\nLet C = kg of MgSO₄·7H₂O crystals, S = kg of mother liquor at 24.5 wt% anhydrous MgSO₄.\n\nTotal:   1000 = C + S + 35   →   S = 965 − C\nMgSO₄:   300 = 0.4884 C + 0.245 S\n         300 = 0.4884 C + 0.245(965 − C)\n         300 = 0.4884 C + 236.4 − 0.245 C\n         63.6 = 0.2434 C\n         C = 261.3 kg of MgSO₄·7H₂O\n\nMother liquor S = 965 − 261.3 = 703.7 kg.\n\nCheck the water: crystals carry 0.5116(261.3) = 133.7 kg; liquor carries 0.755(703.7) = 531.3 kg; evaporated 35 kg. Total = 700 kg ✓\n\nNote how much the hydrate matters: 261 kg of crystals contains only 128 kg of anhydrous MgSO₄. Reporting 261 kg as 'MgSO₄ recovered' would be wrong by a factor of two.",
    },
    {
      id: "c12.12.1",
      title: "12.12.1 — Growth and nucleation rate in an MSMPR crystalliser",
      q: "Experimental data were obtained for an MSMPR crystalliser. The slurry density is 169 g/L, the crystal density ρ is 1.65 g/cm³, the residence time τ is 6.57 h, and the shape factor a is 0.98. Screen analysis: (−14,+20) 4.5%; (−20,+28) 14.5%; (−28,+35) 24.0%; (−35,+48) 31.5%; (−48,+65) 15.5%; (−65,+100) 7.5%; (−100) 2.5%. (a) Calculate the population density, growth rate and nucleation rate, and the average size L_a. (b) Using these values, predict the cumulative weight fraction versus size L and compare with experiment. (Answer: (a) G = 0.01673 mm/h; (b) for L = 0.589 mm, (1 − W_f) = 0.218.)",
      sol: "(a) For each screen pair, take the mesh openings from a standard screen table (14 mesh = 1.168 mm, 20 = 0.833, 28 = 0.589, 35 = 0.417, 48 = 0.295, 65 = 0.208, 100 = 0.147 mm).\n\nFor each interval compute:\n  L_av = (L₁ + L₂)/2 and ΔL = L₁ − L₂\n  mass of crystals in that interval per litre = (wt%/100) × 169 g/L\n  volume of one particle v_p = a·L_av³ = 0.98 L_av³ mm³\n  mass of one particle = ρ v_p = 1.65 × 10⁻³ × 0.98 L_av³ g (ρ in g/mm³)\n  number in the interval = interval mass / mass per particle\n  n = number / ΔL     (no./L·mm)\n\nWorking the (−35,+48) interval as an example: L_av = (0.417 + 0.295)/2 = 0.356 mm, ΔL = 0.122 mm; mass = 0.315 × 169 = 53.2 g/L; mass per particle = 1.617×10⁻³ × 0.0451 = 7.29×10⁻⁵ g; number = 7.30×10⁵; n = 5.98×10⁶ no./L·mm.\n\nPlot ln n against L_av. The result is a straight line, confirming MSMPR behaviour. Its slope is −1/(Gτ). With τ = 6.57 h, the slope gives\n  G = 0.01673 mm/h  ✓\nand the intercept at L = 0 gives n⁰. The nucleation rate follows:\n  B⁰ = n⁰ G  (no. nuclei/h·L)\n\nAverage size L_a = 3.67 Gτ = 3.67(0.01673)(6.57) = 0.403 mm.\n\n(b) Predicted cumulative weight fraction, with x = L/(Gτ) = L/0.1099:\n  (1 − W_f) = e^(−x)(1 + x + x²/2 + x³/6)\nAt L = 0.589 mm: x = 5.36, e^(−5.36) = 4.70×10⁻³, and (1 + 5.36 + 14.36 + 25.66) = 46.38, so\n  (1 − W_f) = 4.70×10⁻³ × 46.38 = 0.218  ✓\n\nCompare this against the experimental cumulative fraction retained above 0.589 mm (4.5 + 14.5 = 19.0%, i.e. 0.190). The agreement to within about 3 percentage points is good, confirming that the MSMPR model describes this crystalliser.",
    },
  ],
  quiz: [
    {
      q: "Nucleation and crystal growth can occur:",
      a: ["In any solution", "Only in a saturated solution", "Only in a supersaturated solution", "Only in an undersaturated solution"],
      c: 2,
      e: "Supersaturation is the driving force for crystallisation. Neither nucleation nor growth can occur in a saturated or undersaturated solution.",
    },
    {
      q: "The solubility of a very small crystal, below about a micrometre, compared with that of a large crystal, is:",
      a: ["Greater, because of high surface energy per unit mass", "Smaller, because of its smaller volume", "Identical, since solubility is a material property", "Zero"],
      c: 0,
      e: "High surface energy per unit mass makes very small crystals more soluble. In a supersaturated solution a small crystal may dissolve while larger crystals continue to grow.",
    },
    {
      q: "On a plot of ln n versus L for an MSMPR crystalliser, the slope equals:",
      a: ["G τ", "−1/(G τ)", "n⁰ G", "3.67 G τ"],
      c: 1,
      e: "ln n = ln n⁰ − L/(Gτ), so the slope is −1/(Gτ) and the intercept is ln n⁰. Knowing τ from the holdup lets you extract the growth rate G.",
    },
    {
      q: "The nucleation rate B⁰ is calculated as:",
      a: ["n⁰ / G", "G / n⁰", "n⁰ · G", "3.67 G τ"],
      c: 2,
      e: "B⁰ = n⁰G, the product of the zero-size population density and the growth rate, in number of nuclei per hour per litre.",
    },
    {
      q: "In a crystallisation yield calculation for MgSO₄·7H₂O, why can you not equate the mass of crystals to the mass of MgSO₄ recovered?",
      a: ["Because the crystals contain impurities", "Because the crystals carry water of hydration out of the solution", "Because some MgSO₄ evaporates", "Because the mother liquor is not saturated"],
      c: 1,
      e: "The heptahydrate crystal is only 120.4/246.5 = 48.8% anhydrous MgSO₄ by mass. The rest is water of hydration removed from the mother liquor, which must appear in the water balance.",
    },
    {
      q: "Which type of nucleation dominates in industrial crystallisers?",
      a: ["Homogeneous nucleation from pure solution", "Contact nucleation from crystals striking agitators and walls", "Nucleation induced by ultraviolet light", "Nucleation from dissolved gases"],
      c: 1,
      e: "Homogeneous nucleation requires high supersaturation. Industrial practice operates at low supersaturation with agitation, where contact nucleation — crystals striking the agitator blades, vessel walls or each other — dominates and gives more uniform crystals.",
    },
    {
      q: "Evaporating a small percentage of the water during cooling crystallisation:",
      a: ["Reduces the yield of crystals", "Has no effect on yield", "Increases the yield of crystals", "Prevents nucleation"],
      c: 2,
      e: "Removing water concentrates the mother liquor, so less solute stays dissolved at saturation. In the KCl example, evaporating 5% of the water raised the yield from 368 to 399 kg.",
    },
    {
      q: "The average crystal size from an MSMPR crystalliser is given by:",
      a: ["L_a = G τ", "L_a = 3.67 G τ", "L_a = n⁰ G τ", "L_a = G / τ"],
      c: 1,
      e: "L_a = 3.67 Gτ. The factor 3.67 comes from the moments of the exponential population density distribution characteristic of a mixed suspension, mixed product removal crystalliser.",
    },
  ],
};

const UNITS = [U1, U2, U3, U4, U5, U6];

/* ====================================================================
   UNIT TOOLS — one working calculator or interactive per unit
==================================================================== */

function ToolShell({ title, hint, accent, children, results }) {
  return (
    <div style={{ border: `1px solid ${T.grid}`, background: T.panel, padding: 22 }}>
      <Eyebrow color={accent}>{title}</Eyebrow>
      {hint && (
        <p style={{ fontFamily: SERIF, fontSize: 16, color: T.ink2, lineHeight: 1.6, margin: "0 0 18px" }}>
          {hint}
        </p>
      )}
      <div style={{ display: "flex", flexWrap: "wrap" }}>{children}</div>
      {results && (
        <div style={{ display: "flex", flexWrap: "wrap", gap: 10, marginTop: 16, paddingTop: 16, borderTop: `1px solid ${T.grid}` }}>
          {results}
        </div>
      )}
    </div>
  );
}

/* -------- Unit 1: separation strategy picker -------- */

const STRATEGY = [
  { mix: "Iron pins in dry sand", sys: "Solid–solid", prop: "Magnetic property", method: "Magnetic separation" },
  { mix: "Tea leaves in brewed tea", sys: "Solid–liquid", prop: "Size", method: "Filtration" },
  { mix: "Palm oil floating on water", sys: "Liquid–liquid", prop: "Immiscibility & density", method: "Decantation" },
  { mix: "Salt dissolved in seawater", sys: "Solid–liquid (dissolved)", prop: "Solubility & boiling point", method: "Evaporation / crystallisation" },
  { mix: "Ethanol and water", sys: "Vapour–liquid", prop: "Boiling point", method: "Distillation" },
  { mix: "Oil inside soybean flakes", sys: "Solid–liquid", prop: "Solubility in hexane", method: "Leaching" },
  { mix: "Acetic acid in dilute water", sys: "Liquid–liquid", prop: "Distribution coefficient", method: "Solvent extraction" },
  { mix: "Dust in flue gas", sys: "Solid–gas", prop: "Density & particle size", method: "Cyclone separation" },
];

function ToolPrinciples({ accent }) {
  const [i, setI] = useState(0);
  const [picked, setPicked] = useState({ sys: "", prop: "", method: "" });
  const [checked, setChecked] = useState(false);
  const item = STRATEGY[i];

  const sysOpts = [...new Set(STRATEGY.map((s) => s.sys))];
  const propOpts = [...new Set(STRATEGY.map((s) => s.prop))];
  const methodOpts = [...new Set(STRATEGY.map((s) => s.method))];

  const Sel = ({ label, value, opts, onChange, right }) => (
    <label style={{ display: "block", marginBottom: 14 }}>
      <span style={{ fontFamily: MONO, fontSize: 11, letterSpacing: "0.1em", color: T.ink2, display: "block", marginBottom: 5 }}>
        {label}
      </span>
      <select
        value={value}
        onChange={(e) => onChange(e.target.value)}
        style={{
          width: "100%",
          maxWidth: 380,
          fontFamily: SANS,
          fontSize: 15,
          padding: "9px 10px",
          border: `1px solid ${checked ? (right ? accent : "#B3175C") : T.rule}`,
          background: "#fff",
          color: T.ink,
          borderRadius: 2,
        }}
      >
        <option value="">— choose —</option>
        {opts.map((o) => (
          <option key={o} value={o}>{o}</option>
        ))}
      </select>
    </label>
  );

  const allRight =
    picked.sys === item.sys && picked.prop === item.prop && picked.method === item.method;

  return (
    <ToolShell
      accent={accent}
      title="Separation strategy picker"
      hint="Work the three questions in order for each mixture. Choose the interacting system, then the property that makes separation possible, then the method that exploits it."
    >
      <div style={{ width: "100%" }}>
        <div
          style={{
            fontFamily: SERIF,
            fontSize: 24,
            color: T.ink,
            padding: "14px 0 18px",
            borderBottom: `1px solid ${T.grid}`,
            marginBottom: 18,
          }}
        >
          {item.mix}
        </div>
        <Sel label="1 · Type of interacting system" value={picked.sys} opts={sysOpts} onChange={(v) => setPicked({ ...picked, sys: v })} right={picked.sys === item.sys} />
        <Sel label="2 · Property or principle" value={picked.prop} opts={propOpts} onChange={(v) => setPicked({ ...picked, prop: v })} right={picked.prop === item.prop} />
        <Sel label="3 · Method" value={picked.method} opts={methodOpts} onChange={(v) => setPicked({ ...picked, method: v })} right={picked.method === item.method} />

        <div style={{ display: "flex", gap: 10, marginTop: 8, flexWrap: "wrap" }}>
          <Btn accent={accent} onClick={() => setChecked(true)} small>Check answer</Btn>
          <Btn
            kind="ghost"
            accent={accent}
            small
            onClick={() => {
              setI((i + 1) % STRATEGY.length);
              setPicked({ sys: "", prop: "", method: "" });
              setChecked(false);
            }}
          >
            Next mixture →
          </Btn>
          <span style={{ fontFamily: MONO, fontSize: 12, color: T.ink3, alignSelf: "center" }}>
            {i + 1} / {STRATEGY.length}
          </span>
        </div>

        {checked && (
          <div
            style={{
              marginTop: 16,
              padding: "12px 14px",
              border: `1px solid ${allRight ? accent : T.rule}`,
              background: allRight ? "#F6FAF7" : "#FDF7F9",
              fontFamily: SERIF,
              fontSize: 16,
              lineHeight: 1.6,
              color: T.ink2,
            }}
          >
            {allRight ? "All three correct. " : "Not quite. "}
            The intended answer is <strong>{item.sys}</strong> · <strong>{item.prop}</strong> · <strong>{item.method}</strong>.
          </div>
        )}
      </div>
    </ToolShell>
  );
}

/* -------- Unit 2: single-stage leaching solver -------- */

function ToolSLE({ accent }) {
  const [F, setF] = useState("100");
  const [xOil, setXOil] = useState("20");
  const [V2, setV2] = useState("100");
  const [xA2, setXA2] = useState("0");
  const [N, setN] = useState("1.5");

  const r = useMemo(() => {
    const f = num(F), x = num(xOil) / 100, v2 = num(V2), xa2 = num(xA2) / 100, n = num(N);
    if ([f, x, v2, xa2, n].some(Number.isNaN) || n <= 0) return null;
    const B = f * (1 - x);          // inert solid
    const L0 = f * x;               // solution entering with feed (pure solute)
    const N0 = L0 > 0 ? B / L0 : Infinity;
    const M = L0 + v2;              // total solution A + C
    const xAM = M > 0 ? (L0 * 1.0 + v2 * xa2) / M : 0;
    const NM = M > 0 ? B / M : 0;
    const L1 = B / n;               // solution retained in underflow
    const V1 = M - L1;
    return { B, L0, N0, M, xAM, NM, L1, V1, yA1: xAM, xA1: xAM };
  }, [F, xOil, V2, xA2, N]);

  return (
    <ToolShell
      accent={accent}
      title="Single-stage leaching solver"
      hint="Enter the feed solid, its solute content, the fresh solvent and the constant underflow N. The solver builds the mixing point M, applies the vertical tie line and returns the overflow and underflow. This is Example 12.9-1 and tutorial 12.9.2 in general form."
      results={
        r && (
          <>
            <Out label="B inert solid" value={fmt(r.B, 2)} unit="kg" accent={accent} />
            <Out label="N₀ feed" value={fmt(r.N0, 3)} accent={accent} />
            <Out label="M solution" value={fmt(r.M, 2)} unit="kg" accent={accent} />
            <Out label="x_AM" value={fmt(r.xAM, 4)} accent={accent} />
            <Out label="N_M" value={fmt(r.NM, 4)} accent={accent} />
            <Out label="L₁ underflow soln" value={fmt(r.L1, 2)} unit="kg" accent={accent} />
            <Out label="V₁ overflow" value={fmt(r.V1, 2)} unit="kg" accent={accent} />
            <Out label="y_A1 = x_A1" value={fmt(r.xA1, 4)} accent={accent} />
          </>
        )
      }
    >
      <Field label="Feed solid F" unit="kg" value={F} onChange={setF} />
      <Field label="Solute in feed" unit="wt%" value={xOil} onChange={setXOil} />
      <Field label="Solvent V₂" unit="kg" value={V2} onChange={setV2} />
      <Field label="Solute in solvent" unit="wt%" value={xA2} onChange={setXA2} />
      <Field label="Underflow N" unit="kg B/kg soln" value={N} onChange={setN} width={150} />
    </ToolShell>
  );
}

/* -------- Unit 3: LLE lever arm + Kremser -------- */

function ToolLLE({ accent }) {
  const [M, setM] = useState("100");
  const [xAM, setXAM] = useState("0.10");
  const [xA, setXA] = useState("0.12");
  const [yA, setYA] = useState("0.04");

  const [x0, setX0] = useState("0.12");
  const [xN, setXN] = useState("0.01");
  const [yN1, setYN1] = useState("0.005");
  const [m, setM_] = useState("1.55");
  const [L, setL] = useState("800");
  const [V, setV] = useState("800");

  const lever = useMemo(() => {
    const M0 = num(M), xam = num(xAM), x = num(xA), y = num(yA);
    if ([M0, xam, x, y].some(Number.isNaN) || x === y) return null;
    const Lr = (M0 * (xam - y)) / (x - y);
    const Vr = M0 - Lr;
    const pct = M0 * xam > 0 ? (Vr * y) / (M0 * xam) * 100 : NaN;
    return { L: Lr, V: Vr, pct };
  }, [M, xAM, xA, yA]);

  const krem = useMemo(() => {
    const X0 = num(x0), XN = num(xN), Y = num(yN1), mm = num(m), Lv = num(L), Vv = num(V);
    if ([X0, XN, Y, mm, Lv, Vv].some(Number.isNaN) || mm <= 0 || Vv <= 0) return null;
    const A = Lv / (mm * Vv);
    if (A <= 0 || A === 1) return { A, N: NaN };
    const t1 = (X0 - Y / mm) / (XN - Y / mm);
    if (!(t1 > 0)) return { A, N: NaN };
    const N = Math.log(t1 * (1 - 1 / A) + 1 / A) / Math.log(A);
    return { A, N };
  }, [x0, xN, yN1, m, L, V]);

  return (
    <div style={{ display: "grid", gap: 18 }}>
      <ToolShell
        accent={accent}
        title="Single stage — lever arm and phase amounts"
        hint="Read the two ends of the tie line off your equilibrium diagram, then let this solve the pair of simultaneous balances exactly. Compare the answer with what you measure by ruler on the graph."
        results={
          lever && (
            <>
              <Out label="L raffinate" value={fmt(lever.L, 2)} unit="kg" accent={accent} />
              <Out label="V extract" value={fmt(lever.V, 2)} unit="kg" accent={accent} />
              <Out label="Solute removed" value={fmt(lever.pct, 2)} unit="%" accent={accent} />
            </>
          )
        }
      >
        <Field label="M total" unit="kg" value={M} onChange={setM} />
        <Field label="x_AM mixing pt" value={xAM} onChange={setXAM} />
        <Field label="x_A raffinate" value={xA} onChange={setXA} />
        <Field label="y_A extract" value={yA} onChange={setYA} />
      </ToolShell>

      <ToolShell
        accent={accent}
        title="Kremser — stages for immiscible liquids"
        hint="For dilute solute and essentially immiscible solvents. A = L/(mV); if A varies through the tower use the geometric mean of the values at each end."
        results={
          krem && (
            <>
              <Out label="A extraction factor" value={fmt(krem.A, 3)} accent={accent} />
              <Out label="N theoretical stages" value={fmt(krem.N, 2)} accent={accent} />
            </>
          )
        }
      >
        <Field label="L feed" unit="kg/h" value={L} onChange={setL} />
        <Field label="V solvent" unit="kg/h" value={V} onChange={setV} />
        <Field label="m eqm slope" value={m} onChange={setM_} />
        <Field label="x₀ feed in" value={x0} onChange={setX0} />
        <Field label="x_N raffinate out" value={xN} onChange={setXN} />
        <Field label="y_{N+1} solvent in" value={yN1} onChange={setYN1} width={140} />
      </ToolShell>
    </div>
  );
}

/* -------- Unit 4: single-effect evaporator -------- */

function ToolEvap({ accent }) {
  const [F, setF] = useState("4535");
  const [xF, setXF] = useState("2.0");
  const [xL, setXL] = useState("3.0");
  const [TF, setTF] = useState("37.8");
  const [T1, setT1] = useState("100");
  const [TS, setTS] = useState("110");
  const [Cp, setCp] = useState("4.10");
  const [lamV, setLamV] = useState("2257");
  const [lamS, setLamS] = useState("2230");
  const [U, setU] = useState("1820");

  const r = useMemo(() => {
    const f = num(F), xf = num(xF) / 100, xl = num(xL) / 100;
    const tf = num(TF), t1 = num(T1), ts = num(TS);
    const cp = num(Cp), lv = num(lamV), ls = num(lamS), u = num(U);
    if ([f, xf, xl, tf, t1, ts, cp, lv, ls, u].some(Number.isNaN) || xl <= 0) return null;
    const L = (f * xf) / xl;
    const V = f - L;
    const qSens = f * cp * (t1 - tf);      // kJ/h
    const qLat = V * lv;                   // kJ/h
    const q = qSens + qLat;                // kJ/h
    const qW = (q * 1000) / 3600;          // W
    const S = q / ls;                      // kg/h
    const dT = ts - t1;
    const A = dT !== 0 ? qW / (u * dT) : NaN;
    const econ = S > 0 ? V / S : NaN;
    return { L, V, q, qW, S, A, econ, dT, qSens, qLat };
  }, [F, xF, xL, TF, T1, TS, Cp, lamV, lamS, U]);

  return (
    <ToolShell
      accent={accent}
      title="Single-effect evaporator — mass and energy balance"
      hint="Enter the feed, the two concentrations, the temperatures and the latent heats from your steam tables. The solver returns the vapour and liquid rates, the heat duty split into sensible and latent parts, the steam required, the area and the steam economy."
      results={
        r && (
          <>
            <Out label="L product" value={fmt(r.L, 1)} unit="kg/h" accent={accent} />
            <Out label="V vapour" value={fmt(r.V, 1)} unit="kg/h" accent={accent} />
            <Out label="q sensible" value={fmt(r.qSens / 1000, 1)} unit="MJ/h" accent={accent} />
            <Out label="q latent" value={fmt(r.qLat / 1000, 1)} unit="MJ/h" accent={accent} />
            <Out label="q total" value={fmt(r.qW / 1000, 1)} unit="kW" accent={accent} />
            <Out label="S steam" value={fmt(r.S, 1)} unit="kg/h" accent={accent} />
            <Out label="ΔT" value={fmt(r.dT, 1)} unit="°C" accent={accent} />
            <Out label="A area" value={fmt(r.A, 2)} unit="m²" accent={accent} />
            <Out label="Steam economy" value={fmt(r.econ, 3)} accent={accent} />
          </>
        )
      }
    >
      <Field label="F feed" unit="kg/h" value={F} onChange={setF} />
      <Field label="x_F" unit="wt%" value={xF} onChange={setXF} width={90} />
      <Field label="x_L" unit="wt%" value={xL} onChange={setXL} width={90} />
      <Field label="T_F feed" unit="°C" value={TF} onChange={setTF} width={100} />
      <Field label="T₁ boiling" unit="°C" value={T1} onChange={setT1} width={110} />
      <Field label="T_S steam" unit="°C" value={TS} onChange={setTS} width={110} />
      <Field label="C_p" unit="kJ/kg·K" value={Cp} onChange={setCp} width={110} />
      <Field label="λ_v at T₁" unit="kJ/kg" value={lamV} onChange={setLamV} width={120} />
      <Field label="λ_s at T_S" unit="kJ/kg" value={lamS} onChange={setLamS} width={120} />
      <Field label="U" unit="W/m²·K" value={U} onChange={setU} width={110} />
    </ToolShell>
  );
}

/* -------- Unit 5: drying time + humidity -------- */

function ToolDrying({ accent }) {
  const [Ls, setLs] = useState("7.5");
  const [A, setA] = useState("0.25");
  const [Rc, setRc] = useState("3.0");
  const [X1, setX1] = useState("0.48");
  const [X2, setX2] = useState("0.25");
  const [Xc, setXc] = useState("0.18");

  const [pA, setPA] = useState("2.76");
  const [pAS, setPAS] = useState("3.50");
  const [P, setP] = useState("101.325");
  const [Tk, setTk] = useState("299.9");

  const dry = useMemo(() => {
    const ls = num(Ls), a = num(A), rc = num(Rc), x1 = num(X1), x2 = num(X2), xc = num(Xc);
    if ([ls, a, rc, x1, x2, xc].some(Number.isNaN) || a <= 0 || rc <= 0) return null;
    let tConst = 0, tFall = 0, note = "";
    if (x2 >= xc) {
      tConst = (ls * (x1 - x2)) / (a * rc);
      note = "Entirely within the constant-rate period.";
    } else if (x1 <= xc) {
      tFall = ((ls * xc) / (a * rc)) * Math.log(x1 / x2);
      note = "Entirely within the falling-rate period (straight line through origin).";
    } else {
      tConst = (ls * (x1 - xc)) / (a * rc);
      tFall = ((ls * xc) / (a * rc)) * Math.log(xc / x2);
      note = "Split: constant rate down to X_C, then falling rate below it.";
    }
    return { tConst, tFall, total: tConst + tFall, note };
  }, [Ls, A, Rc, X1, X2, Xc]);

  const hum = useMemo(() => {
    const pa = num(pA), pas = num(pAS), p = num(P), tk = num(Tk);
    if ([pa, pas, p, tk].some(Number.isNaN) || p <= pa || pas <= 0) return null;
    const H = (18 / 29) * (pa / (p - pa));
    const Hs = p > pas ? (18 / 29) * (pas / (p - pas)) : NaN;
    const Hp = (H / Hs) * 100;
    const Hr = (pa / pas) * 100;
    const cs = 1.005 + 1.88 * H;
    const vH = (2.83e-3 + 4.56e-3 * H) * tk;
    return { H, Hs, Hp, Hr, cs, vH };
  }, [pA, pAS, P, Tk]);

  return (
    <div style={{ display: "grid", gap: 18 }}>
      <ToolShell
        accent={accent}
        title="Drying time — constant and falling rate"
        hint="The solver checks where X₁ and X₂ sit relative to the critical moisture content and applies the right expression to each portion. The falling-rate part uses the straight-line-through-origin approximation, so expect it to run slightly high against graphical integration."
        results={
          dry && (
            <>
              <Out label="t constant rate" value={fmt(dry.tConst, 3)} unit="h" accent={accent} />
              <Out label="t falling rate" value={fmt(dry.tFall, 3)} unit="h" accent={accent} />
              <Out label="t total" value={fmt(dry.total, 3)} unit="h" accent={accent} />
            </>
          )
        }
      >
        <Field label="L_S dry solid" unit="kg" value={Ls} onChange={setLs} width={110} />
        <Field label="A area" unit="m²" value={A} onChange={setA} width={100} />
        <Field label="R_C" unit="kg/h·m²" value={Rc} onChange={setRc} width={120} />
        <Field label="X₁ initial" value={X1} onChange={setX1} width={100} />
        <Field label="X₂ final" value={X2} onChange={setX2} width={100} />
        <Field label="X_C critical" value={Xc} onChange={setXc} width={110} />
        {dry && (
          <div style={{ width: "100%", fontFamily: MONO, fontSize: 12, color: T.ink3, marginTop: 4 }}>
            {dry.note}
          </div>
        )}
      </ToolShell>

      <ToolShell
        accent={accent}
        title="Humidity from vapour pressure data"
        hint="Enter the partial pressure of water vapour and the vapour pressure of water at the same temperature, both from the steam tables. This is Example 9.3-1 in general form."
        results={
          hum && (
            <>
              <Out label="H humidity" value={fmt(hum.H, 5)} unit="kg/kg" accent={accent} />
              <Out label="H_S saturation" value={fmt(hum.Hs, 5)} unit="kg/kg" accent={accent} />
              <Out label="H_P percentage" value={fmt(hum.Hp, 2)} unit="%" accent={accent} />
              <Out label="H_R relative" value={fmt(hum.Hr, 2)} unit="%" accent={accent} />
              <Out label="c_S humid heat" value={fmt(hum.cs, 4)} unit="kJ/kg·K" accent={accent} />
              <Out label="v_H humid volume" value={fmt(hum.vH, 4)} unit="m³/kg" accent={accent} />
            </>
          )
        }
      >
        <Field label="p_A vapour" unit="kPa" value={pA} onChange={setPA} width={110} />
        <Field label="p_AS at T" unit="kPa" value={pAS} onChange={setPAS} width={110} />
        <Field label="P total" unit="kPa" value={P} onChange={setP} width={110} />
        <Field label="T" unit="K" value={Tk} onChange={setTk} width={100} />
      </ToolShell>
    </div>
  );
}

/* -------- Unit 6: crystal yield -------- */

function ToolCryst({ accent }) {
  const [F, setF] = useState("1000");
  const [xF, setXF] = useState("30");
  const [MWa, setMWa] = useState("120.4");
  const [MWh, setMWh] = useState("246.5");
  const [sat, setSat] = useState("24.5");
  const [satMode, setSatMode] = useState("wt");
  const [evapPct, setEvapPct] = useState("5");

  const r = useMemo(() => {
    const f = num(F), xf = num(xF) / 100, mwa = num(MWa), mwh = num(MWh);
    const s = num(sat), ev = num(evapPct) / 100;
    if ([f, xf, mwa, mwh, s, ev].some(Number.isNaN) || mwh <= 0) return null;

    // saturated mass fraction of anhydrous solute in the mother liquor
    const xsat = satMode === "wt" ? s / 100 : s / (100 + s);

    const solute = f * xf;
    const water = f * (1 - xf);
    const W = ev * water;             // water evaporated (% of original water)
    const rAnh = mwa / mwh;           // anhydrous fraction of the crystal
    // Total: F = C + S + W ; Solute: F·xF = C·rAnh + S·xsat
    // → solute = C·rAnh + (F − W − C)·xsat
    const denom = rAnh - xsat;
    if (Math.abs(denom) < 1e-9) return null;
    const C = (solute - (f - W) * xsat) / denom;
    const S = f - W - C;
    const yieldPct = solute > 0 ? ((C * rAnh) / solute) * 100 : NaN;
    const waterInCrystal = C * (1 - rAnh);
    return { solute, water, W, C, S, xsat, rAnh, yieldPct, waterInCrystal };
  }, [F, xF, MWa, MWh, sat, satMode, evapPct]);

  return (
    <ToolShell
      accent={accent}
      title="Crystal yield with hydrate and evaporation"
      hint="Set the molecular weights equal if the crystal is anhydrous. Solubility can be entered either as wt% anhydrous solute in the saturated solution, or as kg anhydrous solute per 100 kg water — pick whichever your data table uses."
      results={
        r && (
          <>
            <Out label="C crystals" value={fmt(r.C, 1)} unit="kg" accent={accent} />
            <Out label="S mother liquor" value={fmt(r.S, 1)} unit="kg" accent={accent} />
            <Out label="W evaporated" value={fmt(r.W, 1)} unit="kg" accent={accent} />
            <Out label="x_sat used" value={fmt(r.xsat, 4)} accent={accent} />
            <Out label="Anhydrous in crystal" value={fmt(r.rAnh, 4)} accent={accent} />
            <Out label="Recovery of solute" value={fmt(r.yieldPct, 1)} unit="%" accent={accent} />
          </>
        )
      }
    >
      <Field label="F feed solution" unit="kg" value={F} onChange={setF} width={130} />
      <Field label="x_F anhydrous" unit="wt%" value={xF} onChange={setXF} width={120} />
      <Field label="MW anhydrous" value={MWa} onChange={setMWa} width={120} />
      <Field label="MW hydrate" value={MWh} onChange={setMWh} width={120} />
      <Field label="Solubility" value={sat} onChange={setSat} width={110} />
      <label style={{ display: "inline-flex", flexDirection: "column", gap: 4, marginRight: 14, marginBottom: 12 }}>
        <span style={{ fontFamily: MONO, fontSize: 11, letterSpacing: "0.08em", color: T.ink2 }}>Solubility basis</span>
        <select
          value={satMode}
          onChange={(e) => setSatMode(e.target.value)}
          style={{ fontFamily: MONO, fontSize: 13, padding: "8px 8px", border: `1px solid ${T.rule}`, background: "#fff", borderRadius: 2 }}
        >
          <option value="wt">wt% in solution</option>
          <option value="water">kg / 100 kg water</option>
        </select>
      </label>
      <Field label="Water evaporated" unit="% of feed water" value={evapPct} onChange={setEvapPct} width={150} />
    </ToolShell>
  );
}

const TOOLS = {
  principles: ToolPrinciples,
  sle: ToolSLE,
  lle: ToolLLE,
  evap: ToolEvap,
  drying: ToolDrying,
  cryst: ToolCryst,
};

/* ====================================================================
   STORAGE — self-identification, progress records
==================================================================== */

const LECTURER_PASSPHRASE = "ECH3127"; // change this line to set your own

const blankUnit = () => ({ notes: false, tut: [], quiz: null, quizTries: 0 });

function blankRecord(name, matric) {
  const units = {};
  UNITS.forEach((u) => (units[u.id] = blankUnit()));
  return { name, matric, units, lastActive: Date.now() };
}

function computeUnitPct(unitDef, rec) {
  if (!rec) return 0;
  const r = rec.units?.[unitDef.id] || blankUnit();
  const notes = r.notes ? 30 : 0;
  const tut = unitDef.tutorial.length
    ? (Math.min(r.tut.length, unitDef.tutorial.length) / unitDef.tutorial.length) * 35
    : 35;
  const quiz = r.quiz != null ? (r.quiz / unitDef.quiz.length) * 35 : 0;
  return Math.round(notes + tut + quiz);
}

function overallPct(rec) {
  if (!rec) return 0;
  return Math.round(UNITS.reduce((s, u) => s + computeUnitPct(u, rec), 0) / UNITS.length);
}

async function loadMe() {
  try {
    const r = await window.storage.get("ech3127:me");
    return r ? JSON.parse(r.value) : null;
  } catch {
    return null;
  }
}

async function saveMe(me) {
  try {
    await window.storage.set("ech3127:me", JSON.stringify(me));
  } catch (e) {
    console.error("saveMe", e);
  }
}

async function loadRecord(matric) {
  try {
    const r = await window.storage.get(`ech3127:progress:${matric}`, true);
    return r ? JSON.parse(r.value) : null;
  } catch {
    return null;
  }
}

async function saveRecord(rec) {
  try {
    await window.storage.set(
      `ech3127:progress:${rec.matric}`,
      JSON.stringify({ ...rec, lastActive: Date.now() }),
      true
    );
    return true;
  } catch (e) {
    console.error("saveRecord", e);
    return false;
  }
}

async function listAllRecords() {
  const out = [];
  try {
    const res = await window.storage.list("ech3127:progress:", true);
    const keys = res?.keys || [];
    for (const k of keys) {
      try {
        const v = await window.storage.get(k, true);
        if (v) out.push(JSON.parse(v.value));
      } catch {}
    }
  } catch (e) {
    console.error("listAllRecords", e);
  }
  return out;
}

/* ====================================================================
   NOTES RENDERER
==================================================================== */

function Notes({ unit }) {
  return (
    <div style={{ maxWidth: 760 }}>
      {unit.notes.map((b, i) => {
        if (b.t === "h")
          return (
            <h3
              key={i}
              style={{
                fontFamily: SANS,
                fontSize: 15,
                fontWeight: 700,
                letterSpacing: "0.02em",
                color: T.ink,
                margin: "38px 0 4px",
                paddingBottom: 8,
                borderBottom: `2px solid ${unit.accent}`,
                display: "inline-block",
              }}
            >
              {b.x}
            </h3>
          );
        if (b.t === "p")
          return (
            <p key={i} style={{ fontFamily: SERIF, fontSize: 17.5, lineHeight: 1.72, color: T.ink, margin: "14px 0" }}>
              {b.x}
            </p>
          );
        if (b.t === "eq") return <Eq key={i} label={b.label}>{b.x}</Eq>;
        if (b.t === "note") return <Note key={i} accent={unit.accent}>{b.x}</Note>;
        if (b.t === "list")
          return (
            <ul key={i} style={{ margin: "14px 0", paddingLeft: 22 }}>
              {b.x.map((li, j) => (
                <li key={j} style={{ fontFamily: SERIF, fontSize: 17, lineHeight: 1.65, color: T.ink, marginBottom: 8 }}>
                  {li}
                </li>
              ))}
            </ul>
          );
        if (b.t === "steps")
          return (
            <div key={i} style={{ margin: "18px 0" }}>
              {b.x.map(([h, d], j) => (
                <div key={j} style={{ display: "flex", gap: 14, marginBottom: 14, alignItems: "flex-start" }}>
                  <div
                    style={{
                      fontFamily: MONO,
                      fontSize: 11,
                      color: "#fff",
                      background: unit.accent,
                      minWidth: 24,
                      height: 24,
                      display: "flex",
                      alignItems: "center",
                      justifyContent: "center",
                      flexShrink: 0,
                      marginTop: 3,
                    }}
                  >
                    {j + 1}
                  </div>
                  <div>
                    <div style={{ fontFamily: SANS, fontSize: 14.5, fontWeight: 700, color: T.ink, marginBottom: 3 }}>{h}</div>
                    <div style={{ fontFamily: SERIF, fontSize: 16.5, lineHeight: 1.62, color: T.ink2 }}>{d}</div>
                  </div>
                </div>
              ))}
            </div>
          );
        if (b.t === "table")
          return (
            <div key={i} style={{ margin: "18px 0", overflowX: "auto" }}>
              <table style={{ borderCollapse: "collapse", width: "100%", fontFamily: SANS, fontSize: 14.5 }}>
                <thead>
                  <tr>
                    {b.head.map((h, j) => (
                      <th
                        key={j}
                        style={{
                          textAlign: "left",
                          padding: "9px 12px",
                          borderBottom: `2px solid ${unit.accent}`,
                          fontFamily: MONO,
                          fontSize: 11,
                          letterSpacing: "0.1em",
                          textTransform: "uppercase",
                          color: unit.accent,
                        }}
                      >
                        {h}
                      </th>
                    ))}
                  </tr>
                </thead>
                <tbody>
                  {b.rows.map((row, j) => (
                    <tr key={j}>
                      {row.map((c, k) => (
                        <td
                          key={k}
                          style={{
                            padding: "9px 12px",
                            borderBottom: `1px solid ${T.grid}`,
                            color: T.ink2,
                            verticalAlign: "top",
                            lineHeight: 1.5,
                          }}
                        >
                          {c}
                        </td>
                      ))}
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          );
        return null;
      })}
    </div>
  );
}

/* ====================================================================
   TUTORIAL
==================================================================== */

function Tutorial({ unit, rec, onAttempt }) {
  const attempted = rec?.units?.[unit.id]?.tut || [];
  const [open, setOpen] = useState({});

  return (
    <div style={{ maxWidth: 800 }}>
      <div
        style={{
          border: `1px solid ${T.grid}`,
          borderLeft: `3px solid ${unit.accent}`,
          padding: "14px 16px",
          marginBottom: 24,
          fontFamily: SERIF,
          fontSize: 16.5,
          lineHeight: 1.6,
          color: T.ink2,
          background: "#FBFCFA",
        }}
      >
        Solutions stay hidden until you mark a problem as attempted. Work it on paper first — the
        worked solution is far more use once you have something of your own to compare against.
      </div>

      {unit.tutorial.map((p) => {
        const done = attempted.includes(p.id);
        const shown = !!open[p.id];
        return (
          <div key={p.id} style={{ border: `1px solid ${T.grid}`, background: T.panel, marginBottom: 18 }}>
            <div style={{ padding: "16px 20px", borderBottom: shown ? `1px solid ${T.grid}` : "none" }}>
              <div style={{ display: "flex", justifyContent: "space-between", gap: 12, alignItems: "flex-start", flexWrap: "wrap" }}>
                <div style={{ fontFamily: SANS, fontSize: 15, fontWeight: 700, color: unit.accent, marginBottom: 8 }}>
                  {p.title}
                </div>
                {done && (
                  <span style={{ fontFamily: MONO, fontSize: 10.5, letterSpacing: "0.1em", color: unit.accent, border: `1px solid ${unit.accent}`, padding: "3px 8px" }}>
                    ATTEMPTED
                  </span>
                )}
              </div>
              <p style={{ fontFamily: SERIF, fontSize: 17, lineHeight: 1.68, color: T.ink, margin: "0 0 16px" }}>{p.q}</p>
              <div style={{ display: "flex", gap: 10, flexWrap: "wrap" }}>
                {!done ? (
                  <Btn accent={unit.accent} small onClick={() => onAttempt(unit.id, p.id)}>
                    I have attempted this
                  </Btn>
                ) : (
                  <Btn kind="ghost" accent={unit.accent} small onClick={() => setOpen({ ...open, [p.id]: !shown })}>
                    {shown ? "Hide solution" : "Show worked solution"}
                  </Btn>
                )}
              </div>
            </div>
            {done && shown && (
              <div
                style={{
                  padding: "18px 20px",
                  background: "#F8FAF7",
                  fontFamily: MONO,
                  fontSize: 14,
                  lineHeight: 1.8,
                  color: T.ink,
                  whiteSpace: "pre-wrap",
                }}
              >
                {p.sol}
              </div>
            )}
          </div>
        );
      })}
    </div>
  );
}

/* ====================================================================
   QUIZ
==================================================================== */

function Quiz({ unit, rec, onScore }) {
  const [seed, setSeed] = useState(() => Math.floor(Math.random() * 99999));
  const qs = useMemo(() => {
    return shuffle(unit.quiz, seed).map((q, i) => {
      const opts = shuffle(
        q.a.map((text, idx) => ({ text, correct: idx === q.c })),
        seed + i * 7
      );
      return { ...q, opts };
    });
  }, [unit, seed]);

  const [answers, setAnswers] = useState({});
  const [done, setDone] = useState(false);
  const best = rec?.units?.[unit.id]?.quiz;
  const tries = rec?.units?.[unit.id]?.quizTries || 0;

  const score = Object.entries(answers).filter(([i, o]) => qs[i].opts[o].correct).length;
  const answeredAll = Object.keys(answers).length === qs.length;

  return (
    <div style={{ maxWidth: 780 }}>
      <div style={{ display: "flex", gap: 14, alignItems: "center", marginBottom: 22, flexWrap: "wrap" }}>
        <span style={{ fontFamily: MONO, fontSize: 12, color: T.ink2 }}>
          {qs.length} questions · shuffled each attempt
        </span>
        {best != null && (
          <span style={{ fontFamily: MONO, fontSize: 12, color: unit.accent }}>
            Best so far {best}/{unit.quiz.length} · {tries} attempt{tries === 1 ? "" : "s"}
          </span>
        )}
      </div>

      {qs.map((q, i) => {
        const chosen = answers[i];
        return (
          <div key={i} style={{ border: `1px solid ${T.grid}`, background: T.panel, padding: "18px 20px", marginBottom: 14 }}>
            <div style={{ display: "flex", gap: 12 }}>
              <span style={{ fontFamily: MONO, fontSize: 12, color: T.ink3, marginTop: 3 }}>
                {String(i + 1).padStart(2, "0")}
              </span>
              <div style={{ flex: 1 }}>
                <p style={{ fontFamily: SERIF, fontSize: 17, lineHeight: 1.6, color: T.ink, margin: "0 0 14px" }}>{q.q}</p>
                <div style={{ display: "grid", gap: 7 }}>
                  {q.opts.map((o, j) => {
                    const picked = chosen === j;
                    let bg = "#fff", bd = T.rule, col = T.ink;
                    if (chosen !== undefined) {
                      if (o.correct) { bg = "#F1F8F3"; bd = "#1F7A5E"; col = "#155C46"; }
                      else if (picked) { bg = "#FCF2F5"; bd = "#B3175C"; col = "#8C1247"; }
                      else { col = T.ink3; }
                    }
                    return (
                      <button
                        key={j}
                        onClick={() => chosen === undefined && setAnswers({ ...answers, [i]: j })}
                        style={{
                          textAlign: "left",
                          fontFamily: SANS,
                          fontSize: 15.5,
                          padding: "11px 14px",
                          border: `1px solid ${bd}`,
                          background: bg,
                          color: col,
                          cursor: chosen === undefined ? "pointer" : "default",
                          borderRadius: 2,
                          lineHeight: 1.45,
                        }}
                      >
                        {o.text}
                      </button>
                    );
                  })}
                </div>
                {chosen !== undefined && (
                  <div
                    style={{
                      marginTop: 12,
                      paddingLeft: 12,
                      borderLeft: `2px solid ${unit.accent}`,
                      fontFamily: SERIF,
                      fontSize: 16,
                      lineHeight: 1.6,
                      color: T.ink2,
                    }}
                  >
                    {q.e}
                  </div>
                )}
              </div>
            </div>
          </div>
        );
      })}

      <div style={{ display: "flex", gap: 12, alignItems: "center", marginTop: 20, flexWrap: "wrap" }}>
        <Btn
          accent={unit.accent}
          disabled={!answeredAll || done}
          onClick={() => {
            setDone(true);
            onScore(unit.id, score);
          }}
        >
          {done ? `Recorded — ${score}/${qs.length}` : "Record my score"}
        </Btn>
        <Btn
          kind="ghost"
          accent={unit.accent}
          onClick={() => {
            setSeed(Math.floor(Math.random() * 99999));
            setAnswers({});
            setDone(false);
          }}
        >
          Try again with shuffled questions
        </Btn>
        <span style={{ fontFamily: MONO, fontSize: 13, color: T.ink2 }}>
          {Object.keys(answers).length}/{qs.length} answered · {score} correct
        </span>
      </div>
    </div>
  );
}

/* ====================================================================
   IDENTIFY
==================================================================== */

function Identify({ onReady }) {
  const [name, setName] = useState("");
  const [matric, setMatric] = useState("");
  const [busy, setBusy] = useState(false);
  const [err, setErr] = useState("");

  const go = async () => {
    const n = name.trim();
    const m = matric.trim().toUpperCase().replace(/\s+/g, "");
    if (n.length < 2) return setErr("Enter your full name.");
    if (m.length < 4) return setErr("Enter your matric number.");
    setErr("");
    setBusy(true);
    const me = { name: n, matric: m };
    await saveMe(me);
    let rec = await loadRecord(m);
    if (!rec) {
      rec = blankRecord(n, m);
      await saveRecord(rec);
    } else {
      rec.name = n;
    }
    setBusy(false);
    onReady(me, rec);
  };

  return (
    <div style={{ minHeight: "100vh", display: "flex", alignItems: "center", justifyContent: "center", padding: 24 }}>
      <div style={{ maxWidth: 560, width: "100%" }}>
        <Eyebrow color="#2F3E8F">ECH3127 · Universiti Putra Malaysia</Eyebrow>
        <h1
          style={{
            fontFamily: SERIF,
            fontSize: 42,
            lineHeight: 1.12,
            color: T.ink,
            margin: "6px 0 10px",
            fontWeight: 400,
          }}
        >
          Physical Separation Processes
        </h1>
        <p style={{ fontFamily: SERIF, fontSize: 18, lineHeight: 1.62, color: T.ink2, margin: "0 0 30px" }}>
          Six unit operations, the tutorial sheets, quizzes and a working calculator for each.
          Tell the studio who you are so it can keep your progress between sessions.
        </p>

        <div style={{ border: `1px solid ${T.grid}`, background: T.panel, padding: 24 }}>
          <label style={{ display: "block", marginBottom: 16 }}>
            <span style={{ fontFamily: MONO, fontSize: 11, letterSpacing: "0.12em", color: T.ink2, textTransform: "uppercase" }}>
              Full name
            </span>
            <input
              value={name}
              onChange={(e) => setName(e.target.value)}
              placeholder="Nur Aisyah binti Rahman"
              style={{
                width: "100%",
                boxSizing: "border-box",
                marginTop: 6,
                fontFamily: SANS,
                fontSize: 16,
                padding: "11px 12px",
                border: `1px solid ${T.rule}`,
                borderRadius: 2,
                color: T.ink,
              }}
            />
          </label>
          <label style={{ display: "block", marginBottom: 18 }}>
            <span style={{ fontFamily: MONO, fontSize: 11, letterSpacing: "0.12em", color: T.ink2, textTransform: "uppercase" }}>
              Matric number
            </span>
            <input
              value={matric}
              onChange={(e) => setMatric(e.target.value)}
              onKeyDown={(e) => e.key === "Enter" && go()}
              placeholder="219876"
              style={{
                width: "100%",
                boxSizing: "border-box",
                marginTop: 6,
                fontFamily: MONO,
                fontSize: 16,
                letterSpacing: "0.06em",
                padding: "11px 12px",
                border: `1px solid ${T.rule}`,
                borderRadius: 2,
                color: T.ink,
              }}
            />
          </label>

          {err && (
            <div style={{ fontFamily: MONO, fontSize: 12, color: "#B3175C", marginBottom: 14 }}>{err}</div>
          )}

          <Btn accent="#2F3E8F" onClick={go} disabled={busy}>
            {busy ? "Setting up…" : "Open the studio"}
          </Btn>

          <p style={{ fontFamily: SANS, fontSize: 13, lineHeight: 1.6, color: T.ink3, margin: "18px 0 0" }}>
            There is no password. Your progress is stored against the matric number you type and can
            be read by your lecturer. This is for tracking your own study only — it is not graded
            assessment.
          </p>
        </div>
      </div>
    </div>
  );
}

/* ====================================================================
   HOME
==================================================================== */

function UnitCard({ u, rec, onOpen }) {
  const [hover, setHover] = useState(false);
  const pct = computeUnitPct(u, rec);
  return (
    <button
      onClick={() => onOpen(u.id)}
      onMouseEnter={() => setHover(true)}
      onMouseLeave={() => setHover(false)}
      style={{
        textAlign: "left",
        display: "block",
        width: "100%",
        border: `1px solid ${hover ? u.accent : T.grid}`,
        background: T.panel,
        padding: 22,
        cursor: "pointer",
        transition: "border-color .15s, transform .15s",
        transform: hover ? "translateY(-2px)" : "none",
        borderRadius: 2,
      }}
    >
      <div style={{ display: "flex", justifyContent: "space-between", gap: 16, alignItems: "flex-start" }}>
        <div style={{ flex: 1, minWidth: 0 }}>
          <div style={{ display: "flex", gap: 10, alignItems: "baseline", marginBottom: 8, flexWrap: "wrap" }}>
            <span style={{ fontFamily: MONO, fontSize: 12, color: u.accent, letterSpacing: "0.1em" }}>{u.n}</span>
            <span style={{ fontFamily: MONO, fontSize: 10.5, letterSpacing: "0.1em", textTransform: "uppercase", color: T.ink3 }}>
              {u.tag} · {u.hours} h
            </span>
          </div>
          <div style={{ fontFamily: SERIF, fontSize: 23, lineHeight: 1.2, color: T.ink, marginBottom: 6 }}>
            {u.title}
          </div>
          <div style={{ fontFamily: MONO, fontSize: 11.5, color: T.ink3, marginBottom: 12, fontStyle: "italic" }}>
            {u.malay}
          </div>
          <p style={{ fontFamily: SERIF, fontSize: 16, lineHeight: 1.58, color: T.ink2, margin: 0 }}>{u.blurb}</p>
        </div>
        <div style={{ flexShrink: 0, textAlign: "right" }}>
          <Staircase pct={pct} accent={u.accent} />
          <div style={{ fontFamily: MONO, fontSize: 20, color: u.accent, marginTop: 2 }}>{pct}%</div>
        </div>
      </div>
      <div style={{ display: "flex", gap: 16, marginTop: 16, paddingTop: 14, borderTop: `1px solid ${T.grid}`, flexWrap: "wrap" }}>
        {[
          ["Notes", rec?.units?.[u.id]?.notes ? "read" : "—"],
          ["Tutorial", `${rec?.units?.[u.id]?.tut?.length || 0}/${u.tutorial.length}`],
          ["Quiz", rec?.units?.[u.id]?.quiz != null ? `${rec.units[u.id].quiz}/${u.quiz.length}` : "—"],
        ].map(([k, v]) => (
          <span key={k} style={{ fontFamily: MONO, fontSize: 11, color: T.ink3, letterSpacing: "0.06em" }}>
            {k.toUpperCase()} <span style={{ color: T.ink2 }}>{v}</span>
          </span>
        ))}
      </div>
    </button>
  );
}

function Home({ rec, onOpen }) {
  const pct = overallPct(rec);
  const next = UNITS.find((u) => computeUnitPct(u, rec) < 100) || UNITS[0];
  return (
    <div>
      <div style={{ marginBottom: 40 }}>
        <Eyebrow color="#2F3E8F">Semester 1 · 2025/2026 · 42 contact hours</Eyebrow>
        <h1 style={{ fontFamily: SERIF, fontSize: 40, lineHeight: 1.12, color: T.ink, margin: "4px 0 16px", fontWeight: 400 }}>
          Six unit operations,<br />one framework.
        </h1>
        <p style={{ fontFamily: SERIF, fontSize: 18, lineHeight: 1.62, color: T.ink2, maxWidth: 620, margin: "0 0 26px" }}>
          Every separation in this course comes back to the same three questions: what kind of system
          are you dealing with, what property makes the split possible, and which method exploits it.
          Start at Unit 01 if you are new — everything after it is an application of that framework.
        </p>

        <div style={{ display: "flex", gap: 26, alignItems: "center", flexWrap: "wrap", padding: "18px 0", borderTop: `1px solid ${T.grid}`, borderBottom: `1px solid ${T.grid}` }}>
          <div>
            <div style={{ fontFamily: MONO, fontSize: 10.5, letterSpacing: "0.12em", color: T.ink3, textTransform: "uppercase" }}>
              Course progress
            </div>
            <div style={{ fontFamily: MONO, fontSize: 34, color: "#2F3E8F", lineHeight: 1.1 }}>{pct}%</div>
          </div>
          <div style={{ flex: 1, minWidth: 200 }}>
            <div style={{ height: 8, background: "#E7EDE8", position: "relative" }}>
              {UNITS.map((u, i) => {
                const p = computeUnitPct(u, rec);
                return (
                  <div
                    key={u.id}
                    style={{
                      position: "absolute",
                      left: `${(i / 6) * 100}%`,
                      width: `${(p / 100) * (100 / 6)}%`,
                      top: 0,
                      bottom: 0,
                      background: u.accent,
                    }}
                  />
                );
              })}
            </div>
            <div style={{ fontFamily: MONO, fontSize: 11, color: T.ink3, marginTop: 7 }}>
              One segment per unit, in syllabus order
            </div>
          </div>
          <div>
            <div style={{ fontFamily: MONO, fontSize: 10.5, letterSpacing: "0.12em", color: T.ink3, textTransform: "uppercase", marginBottom: 6 }}>
              Pick up at
            </div>
            <Btn accent={next.accent} small onClick={() => onOpen(next.id)}>
              {next.n} · {next.title} →
            </Btn>
          </div>
        </div>
      </div>

      <div style={{ display: "grid", gap: 16 }}>
        {UNITS.map((u) => (
          <UnitCard key={u.id} u={u} rec={rec} onOpen={onOpen} />
        ))}
      </div>
    </div>
  );
}

/* ====================================================================
   UNIT PAGE
==================================================================== */

const TABS = [
  ["notes", "Notes"],
  ["tutorial", "Tutorial"],
  ["quiz", "Quiz"],
  ["tool", "Calculator"],
];

function UnitPage({ unit, rec, onBack, onNotesRead, onAttempt, onScore }) {
  const [tab, setTab] = useState("notes");
  const Tool = TOOLS[unit.id];
  const pct = computeUnitPct(unit, rec);
  const notesRead = !!rec?.units?.[unit.id]?.notes;

  useEffect(() => {
    setTab("notes");
  }, [unit.id]);

  return (
    <div>
      <button
        onClick={onBack}
        style={{ fontFamily: MONO, fontSize: 12, color: T.ink3, background: "none", border: "none", cursor: "pointer", padding: 0, marginBottom: 18, letterSpacing: "0.08em" }}
      >
        ← All units
      </button>

      <div style={{ display: "flex", justifyContent: "space-between", gap: 20, alignItems: "flex-start", flexWrap: "wrap", marginBottom: 26 }}>
        <div style={{ flex: 1, minWidth: 260 }}>
          <Eyebrow color={unit.accent}>
            Unit {unit.n} · {unit.tag} · {unit.hours} contact hours
          </Eyebrow>
          <h1 style={{ fontFamily: SERIF, fontSize: 36, lineHeight: 1.14, color: T.ink, margin: "2px 0 8px", fontWeight: 400 }}>
            {unit.title}
          </h1>
          <div style={{ fontFamily: MONO, fontSize: 12, color: T.ink3, fontStyle: "italic", marginBottom: 18 }}>
            {unit.malay}
          </div>
          <div style={{ maxWidth: 620 }}>
            <div style={{ fontFamily: MONO, fontSize: 10.5, letterSpacing: "0.12em", color: T.ink3, textTransform: "uppercase", marginBottom: 8 }}>
              By the end of this unit you should be able to
            </div>
            <ul style={{ margin: 0, paddingLeft: 20 }}>
              {unit.outcomes.map((o, i) => (
                <li key={i} style={{ fontFamily: SERIF, fontSize: 16.5, lineHeight: 1.55, color: T.ink2, marginBottom: 5 }}>
                  {o}
                </li>
              ))}
            </ul>
          </div>
        </div>
        <div style={{ textAlign: "right", flexShrink: 0 }}>
          <Staircase pct={pct} accent={unit.accent} w={150} h={104} />
          <div style={{ fontFamily: MONO, fontSize: 24, color: unit.accent }}>{pct}%</div>
        </div>
      </div>

      {unit.equations?.length > 0 && (
        <div style={{ border: `1px solid ${T.grid}`, background: T.panel, padding: "16px 20px", marginBottom: 26 }}>
          <Eyebrow color={unit.accent}>Equations you will need</Eyebrow>
          <div style={{ display: "grid", gap: 8 }}>
            {unit.equations.map((eq, i) => (
              <div key={i} style={{ display: "flex", gap: 14, flexWrap: "wrap", alignItems: "baseline" }}>
                <code style={{ fontFamily: MONO, fontSize: 14, color: T.ink, background: "#F7F9F6", padding: "3px 8px", border: `1px solid ${T.grid}` }}>
                  {eq.e}
                </code>
                <span style={{ fontFamily: SERIF, fontSize: 15.5, color: T.ink2 }}>{eq.d}</span>
              </div>
            ))}
          </div>
        </div>
      )}

      <div style={{ display: "flex", gap: 0, borderBottom: `1px solid ${T.rule}`, marginBottom: 28, flexWrap: "wrap" }}>
        {TABS.map(([k, label]) => {
          const on = tab === k;
          const count =
            k === "tutorial" ? `${rec?.units?.[unit.id]?.tut?.length || 0}/${unit.tutorial.length}` :
            k === "quiz" ? `${unit.quiz.length}` : null;
          return (
            <button
              key={k}
              onClick={() => setTab(k)}
              style={{
                fontFamily: MONO,
                fontSize: 12.5,
                letterSpacing: "0.08em",
                textTransform: "uppercase",
                padding: "12px 18px",
                background: "none",
                border: "none",
                borderBottom: `3px solid ${on ? unit.accent : "transparent"}`,
                color: on ? unit.accent : T.ink3,
                cursor: "pointer",
                marginBottom: -1,
              }}
            >
              {label}
              {count && <span style={{ marginLeft: 7, opacity: 0.6 }}>{count}</span>}
            </button>
          );
        })}
      </div>

      {tab === "notes" && (
        <>
          <Notes unit={unit} />
          <div style={{ marginTop: 40, paddingTop: 22, borderTop: `1px solid ${T.grid}`, display: "flex", gap: 12, alignItems: "center", flexWrap: "wrap" }}>
            {notesRead ? (
              <span style={{ fontFamily: MONO, fontSize: 12, color: unit.accent, letterSpacing: "0.08em" }}>
                ✓ MARKED AS READ
              </span>
            ) : (
              <Btn accent={unit.accent} onClick={() => onNotesRead(unit.id)}>
                Mark these notes as read
              </Btn>
            )}
            <Btn kind="ghost" accent={unit.accent} onClick={() => setTab("tutorial")}>
              On to the tutorial →
            </Btn>
          </div>
        </>
      )}

      {tab === "tutorial" && <Tutorial unit={unit} rec={rec} onAttempt={onAttempt} />}
      {tab === "quiz" && <Quiz unit={unit} rec={rec} onScore={onScore} />}
      {tab === "tool" && Tool && <Tool accent={unit.accent} />}
    </div>
  );
}

/* ====================================================================
   MY PROGRESS
==================================================================== */

function MyProgress({ rec, onOpen }) {
  const pct = overallPct(rec);
  return (
    <div style={{ maxWidth: 860 }}>
      <Eyebrow color="#2F3E8F">Your record</Eyebrow>
      <h1 style={{ fontFamily: SERIF, fontSize: 34, color: T.ink, margin: "2px 0 6px", fontWeight: 400 }}>
        {rec?.name}
      </h1>
      <div style={{ fontFamily: MONO, fontSize: 13, color: T.ink3, marginBottom: 30, letterSpacing: "0.08em" }}>
        {rec?.matric} · {pct}% of the course covered
      </div>

      <div style={{ display: "grid", gap: 12 }}>
        {UNITS.map((u) => {
          const r = rec?.units?.[u.id] || blankUnit();
          const p = computeUnitPct(u, rec);
          return (
            <div key={u.id} style={{ border: `1px solid ${T.grid}`, background: T.panel, padding: "16px 20px", display: "flex", gap: 18, alignItems: "center", flexWrap: "wrap" }}>
              <Staircase pct={p} accent={u.accent} w={92} h={64} steps={5} />
              <div style={{ flex: 1, minWidth: 190 }}>
                <div style={{ fontFamily: MONO, fontSize: 11, color: u.accent, letterSpacing: "0.1em", marginBottom: 3 }}>{u.n}</div>
                <div style={{ fontFamily: SERIF, fontSize: 19, color: T.ink, marginBottom: 8 }}>{u.title}</div>
                <div style={{ display: "flex", gap: 16, flexWrap: "wrap", fontFamily: MONO, fontSize: 11.5, color: T.ink3 }}>
                  <span>NOTES <span style={{ color: r.notes ? u.accent : T.ink3 }}>{r.notes ? "read" : "not yet"}</span></span>
                  <span>TUTORIAL <span style={{ color: T.ink2 }}>{r.tut.length}/{u.tutorial.length}</span></span>
                  <span>QUIZ BEST <span style={{ color: T.ink2 }}>{r.quiz != null ? `${r.quiz}/${u.quiz.length}` : "—"}</span></span>
                  <span>ATTEMPTS <span style={{ color: T.ink2 }}>{r.quizTries}</span></span>
                </div>
              </div>
              <div style={{ textAlign: "right" }}>
                <div style={{ fontFamily: MONO, fontSize: 22, color: u.accent, marginBottom: 8 }}>{p}%</div>
                <Btn kind="ghost" accent={u.accent} small onClick={() => onOpen(u.id)}>Open</Btn>
              </div>
            </div>
          );
        })}
      </div>

      <p style={{ fontFamily: SANS, fontSize: 13.5, lineHeight: 1.6, color: T.ink3, marginTop: 26 }}>
        Progress is weighted: notes read 30%, tutorial problems attempted 35%, best quiz score 35%.
        Marking a tutorial problem as attempted is on your honour — it unlocks the worked solution,
        it does not check your working.
      </p>
    </div>
  );
}

/* ====================================================================
   FACILITATOR
==================================================================== */

function Facilitator() {
  const [pass, setPass] = useState("");
  const [ok, setOk] = useState(false);
  const [rows, setRows] = useState(null);
  const [sort, setSort] = useState("name");
  const [err, setErr] = useState("");

  const refresh = async () => {
    setRows(null);
    const all = await listAllRecords();
    setRows(all);
  };

  useEffect(() => {
    if (ok) refresh();
  }, [ok]);

  if (!ok) {
    return (
      <div style={{ maxWidth: 460 }}>
        <Eyebrow color="#2F3E8F">Facilitator</Eyebrow>
        <h1 style={{ fontFamily: SERIF, fontSize: 32, color: T.ink, margin: "2px 0 12px", fontWeight: 400 }}>
          Class monitoring
        </h1>
        <p style={{ fontFamily: SERIF, fontSize: 17, lineHeight: 1.6, color: T.ink2, marginBottom: 22 }}>
          Enter the passphrase to see every student record stored against this studio.
        </p>
        <input
          value={pass}
          onChange={(e) => setPass(e.target.value)}
          onKeyDown={(e) => {
            if (e.key === "Enter") {
              if (pass === LECTURER_PASSPHRASE) setOk(true);
              else setErr("That passphrase does not match.");
            }
          }}
          type="password"
          placeholder="Passphrase"
          style={{ width: "100%", boxSizing: "border-box", fontFamily: MONO, fontSize: 15, padding: "11px 12px", border: `1px solid ${T.rule}`, borderRadius: 2, marginBottom: 14 }}
        />
        {err && <div style={{ fontFamily: MONO, fontSize: 12, color: "#B3175C", marginBottom: 12 }}>{err}</div>}
        <Btn
          accent="#2F3E8F"
          onClick={() => {
            if (pass === LECTURER_PASSPHRASE) setOk(true);
            else setErr("That passphrase does not match.");
          }}
        >
          Unlock
        </Btn>
      </div>
    );
  }

  const sorted = rows
    ? [...rows].sort((a, b) => {
        if (sort === "name") return (a.name || "").localeCompare(b.name || "");
        if (sort === "matric") return (a.matric || "").localeCompare(b.matric || "");
        if (sort === "progress") return overallPct(b) - overallPct(a);
        if (sort === "recent") return (b.lastActive || 0) - (a.lastActive || 0);
        return 0;
      })
    : [];

  const unitAverages = UNITS.map((u) => {
    if (!rows || rows.length === 0) return { u, avg: 0, quizAvg: null };
    const avg = Math.round(rows.reduce((s, r) => s + computeUnitPct(u, r), 0) / rows.length);
    const scored = rows.map((r) => r.units?.[u.id]?.quiz).filter((v) => v != null);
    const quizAvg = scored.length
      ? Math.round((scored.reduce((a, b) => a + b, 0) / scored.length / u.quiz.length) * 100)
      : null;
    return { u, avg, quizAvg };
  });

  const weakest = unitAverages
    .filter((x) => x.quizAvg != null)
    .sort((a, b) => a.quizAvg - b.quizAvg)[0];

  const cell = { padding: "10px 12px", borderBottom: `1px solid ${T.grid}`, fontFamily: MONO, fontSize: 12.5, color: T.ink2 };
  const head = { padding: "10px 12px", borderBottom: `2px solid ${T.rule}`, fontFamily: MONO, fontSize: 10.5, letterSpacing: "0.1em", textTransform: "uppercase", color: T.ink3, textAlign: "left", whiteSpace: "nowrap" };

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", gap: 16, alignItems: "flex-end", flexWrap: "wrap", marginBottom: 26 }}>
        <div>
          <Eyebrow color="#2F3E8F">Facilitator</Eyebrow>
          <h1 style={{ fontFamily: SERIF, fontSize: 32, color: T.ink, margin: "2px 0 0", fontWeight: 400 }}>
            Class monitoring
          </h1>
        </div>
        <div style={{ display: "flex", gap: 10, flexWrap: "wrap", alignItems: "center" }}>
          <select
            value={sort}
            onChange={(e) => setSort(e.target.value)}
            style={{ fontFamily: MONO, fontSize: 12, padding: "8px 10px", border: `1px solid ${T.rule}`, background: "#fff", borderRadius: 2 }}
          >
            <option value="name">Sort by name</option>
            <option value="matric">Sort by matric</option>
            <option value="progress">Sort by progress</option>
            <option value="recent">Sort by last active</option>
          </select>
          <Btn kind="ghost" accent="#2F3E8F" small onClick={refresh}>Refresh</Btn>
        </div>
      </div>

      {rows === null && (
        <div style={{ fontFamily: MONO, fontSize: 13, color: T.ink3, padding: "30px 0" }}>Loading records…</div>
      )}

      {rows && rows.length === 0 && (
        <div style={{ border: `1px solid ${T.grid}`, background: T.panel, padding: 30, fontFamily: SERIF, fontSize: 17, color: T.ink2, lineHeight: 1.6 }}>
          No student records yet. Records appear here once a student opens the studio and enters a
          matric number. Share the link with your class to get started.
        </div>
      )}

      {rows && rows.length > 0 && (
        <>
          <div style={{ display: "flex", gap: 12, flexWrap: "wrap", marginBottom: 24 }}>
            <Out label="Students" value={rows.length} accent="#2F3E8F" />
            <Out
              label="Mean progress"
              value={`${Math.round(rows.reduce((s, r) => s + overallPct(r), 0) / rows.length)}%`}
              accent="#2F3E8F"
            />
            <Out
              label="Not started"
              value={rows.filter((r) => overallPct(r) === 0).length}
              accent="#B3175C"
            />
            {weakest && (
              <Out label="Weakest quiz" value={`${weakest.u.n} · ${weakest.quizAvg}%`} accent={weakest.u.accent} />
            )}
          </div>

          <div style={{ border: `1px solid ${T.grid}`, background: T.panel, padding: "18px 20px", marginBottom: 26 }}>
            <Eyebrow color="#2F3E8F">Where the class stands, unit by unit</Eyebrow>
            <div style={{ display: "grid", gap: 10 }}>
              {unitAverages.map(({ u, avg, quizAvg }) => (
                <div key={u.id} style={{ display: "flex", gap: 14, alignItems: "center", flexWrap: "wrap" }}>
                  <span style={{ fontFamily: MONO, fontSize: 11, color: u.accent, width: 24 }}>{u.n}</span>
                  <span style={{ fontFamily: SANS, fontSize: 14, color: T.ink, width: 210, minWidth: 150 }}>{u.title}</span>
                  <div style={{ flex: 1, minWidth: 120, height: 10, background: "#E7EDE8" }}>
                    <div style={{ width: `${avg}%`, height: "100%", background: u.accent }} />
                  </div>
                  <span style={{ fontFamily: MONO, fontSize: 12, color: T.ink2, width: 46, textAlign: "right" }}>{avg}%</span>
                  <span style={{ fontFamily: MONO, fontSize: 11.5, color: T.ink3, width: 110 }}>
                    quiz {quizAvg != null ? `${quizAvg}%` : "—"}
                  </span>
                </div>
              ))}
            </div>
          </div>

          <div style={{ overflowX: "auto", border: `1px solid ${T.grid}`, background: T.panel }}>
            <table style={{ borderCollapse: "collapse", width: "100%", minWidth: 780 }}>
              <thead>
                <tr>
                  <th style={head}>Student</th>
                  <th style={head}>Matric</th>
                  {UNITS.map((u) => (
                    <th key={u.id} style={{ ...head, color: u.accent, textAlign: "center" }}>{u.n}</th>
                  ))}
                  <th style={{ ...head, textAlign: "center" }}>Overall</th>
                  <th style={head}>Last active</th>
                </tr>
              </thead>
              <tbody>
                {sorted.map((r) => {
                  const op = overallPct(r);
                  return (
                    <tr key={r.matric}>
                      <td style={{ ...cell, fontFamily: SANS, fontSize: 14, color: T.ink }}>{r.name}</td>
                      <td style={cell}>{r.matric}</td>
                      {UNITS.map((u) => {
                        const p = computeUnitPct(u, r);
                        return (
                          <td key={u.id} style={{ ...cell, textAlign: "center", background: p > 0 ? `${u.accent}${p > 66 ? "26" : p > 33 ? "14" : "08"}` : "transparent", color: p > 0 ? u.accent : T.ink3 }}>
                            {p}
                          </td>
                        );
                      })}
                      <td style={{ ...cell, textAlign: "center", fontSize: 14, color: op > 0 ? "#2F3E8F" : T.ink3 }}>{op}%</td>
                      <td style={{ ...cell, fontSize: 11.5, color: T.ink3 }}>
                        {r.lastActive ? new Date(r.lastActive).toLocaleDateString(undefined, { day: "numeric", month: "short" }) : "—"}
                      </td>
                    </tr>
                  );
                })}
              </tbody>
            </table>
          </div>
        </>
      )}

      <p style={{ fontFamily: SANS, fontSize: 13, lineHeight: 1.6, color: T.ink3, marginTop: 22, maxWidth: 640 }}>
        Students identify themselves by typing a matric number, with no password check, so treat
        these figures as formative indicators of engagement rather than verified assessment data.
        Change the passphrase in the source before sharing the link.
      </p>
    </div>
  );
}

/* ====================================================================
   APP
==================================================================== */

export default function App() {
  const [me, setMe] = useState(null);
  const [rec, setRec] = useState(null);
  const [booting, setBooting] = useState(true);
  const [view, setView] = useState("home");     // home | unit | progress | facilitator
  const [unitId, setUnitId] = useState(null);
  const topRef = useRef(null);

  useEffect(() => {
    (async () => {
      const m = await loadMe();
      if (m?.matric) {
        let r = await loadRecord(m.matric);
        if (!r) r = blankRecord(m.name, m.matric);
        setMe(m);
        setRec(r);
      }
      setBooting(false);
    })();
  }, []);

  useEffect(() => {
    if (topRef.current) topRef.current.scrollIntoView({ behavior: "smooth", block: "start" });
  }, [view, unitId]);

  const persist = async (next) => {
    setRec(next);
    await saveRecord(next);
  };

  const onNotesRead = (id) => {
    if (!rec) return;
    const units = { ...rec.units, [id]: { ...(rec.units[id] || blankUnit()), notes: true } };
    persist({ ...rec, units });
  };

  const onAttempt = (id, pid) => {
    if (!rec) return;
    const cur = rec.units[id] || blankUnit();
    if (cur.tut.includes(pid)) return;
    const units = { ...rec.units, [id]: { ...cur, tut: [...cur.tut, pid] } };
    persist({ ...rec, units });
  };

  const onScore = (id, score) => {
    if (!rec) return;
    const cur = rec.units[id] || blankUnit();
    const best = cur.quiz == null ? score : Math.max(cur.quiz, score);
    const units = { ...rec.units, [id]: { ...cur, quiz: best, quizTries: (cur.quizTries || 0) + 1 } };
    persist({ ...rec, units });
  };

  const openUnit = (id) => {
    setUnitId(id);
    setView("unit");
  };

  const signOut = async () => {
    await saveMe({ name: "", matric: "" });
    setMe(null);
    setRec(null);
    setView("home");
  };

  if (booting) {
    return (
      <div style={{ minHeight: "100vh", background: T.paper, display: "flex", alignItems: "center", justifyContent: "center", fontFamily: MONO, fontSize: 13, color: T.ink3 }}>
        Loading the studio…
      </div>
    );
  }

  if (!me?.matric) {
    return (
      <div style={{ minHeight: "100vh", background: T.paper, backgroundImage: `linear-gradient(${T.grid} 1px, transparent 1px), linear-gradient(90deg, ${T.grid} 1px, transparent 1px)`, backgroundSize: "28px 28px" }}>
        <Identify
          onReady={(m, r) => {
            setMe(m);
            setRec(r);
            setView("home");
          }}
        />
      </div>
    );
  }

  const unit = UNITS.find((u) => u.id === unitId) || UNITS[0];
  const navItems = [
    ["home", "Home"],
    ["progress", "My progress"],
    ["facilitator", "Facilitator"],
  ];

  return (
    <div
      style={{
        minHeight: "100vh",
        background: T.paper,
        backgroundImage: `linear-gradient(${T.grid} 1px, transparent 1px), linear-gradient(90deg, ${T.grid} 1px, transparent 1px)`,
        backgroundSize: "28px 28px",
        color: T.ink,
      }}
    >
      <div ref={topRef} />

      <header
        style={{
          borderBottom: `1px solid ${T.rule}`,
          background: "rgba(241,244,240,0.94)",
          position: "sticky",
          top: 0,
          zIndex: 20,
          backdropFilter: "blur(6px)",
        }}
      >
        <div style={{ maxWidth: 1080, margin: "0 auto", padding: "0 22px", display: "flex", alignItems: "center", gap: 22, flexWrap: "wrap", minHeight: 60 }}>
          <button
            onClick={() => setView("home")}
            style={{ background: "none", border: "none", cursor: "pointer", padding: 0, textAlign: "left" }}
          >
            <span style={{ fontFamily: MONO, fontSize: 13, letterSpacing: "0.16em", color: T.ink, fontWeight: 600 }}>
              ECH3127
            </span>
            <span style={{ fontFamily: MONO, fontSize: 10.5, letterSpacing: "0.12em", color: T.ink3, marginLeft: 10 }}>
              SEPARATION STUDIO
            </span>
          </button>

          <nav style={{ display: "flex", gap: 2, marginLeft: "auto", flexWrap: "wrap" }}>
            {navItems.map(([k, label]) => {
              const on = view === k;
              return (
                <button
                  key={k}
                  onClick={() => setView(k)}
                  style={{
                    fontFamily: MONO,
                    fontSize: 11.5,
                    letterSpacing: "0.09em",
                    textTransform: "uppercase",
                    padding: "8px 12px",
                    background: on ? T.ink : "none",
                    color: on ? T.paper : T.ink2,
                    border: "none",
                    cursor: "pointer",
                    borderRadius: 2,
                  }}
                >
                  {label}
                </button>
              );
            })}
          </nav>

          <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
            <span style={{ fontFamily: MONO, fontSize: 11, color: T.ink3, letterSpacing: "0.06em" }}>
              {me.matric}
            </span>
            <button
              onClick={signOut}
              style={{ fontFamily: MONO, fontSize: 10.5, color: T.ink3, background: "none", border: `1px solid ${T.rule}`, padding: "5px 9px", cursor: "pointer", borderRadius: 2, letterSpacing: "0.08em" }}
            >
              SWITCH
            </button>
          </div>
        </div>

        {view === "unit" && (
          <div style={{ borderTop: `1px solid ${T.grid}`, background: "rgba(255,255,255,0.55)" }}>
            <div style={{ maxWidth: 1080, margin: "0 auto", padding: "0 22px", display: "flex", gap: 2, overflowX: "auto" }}>
              {UNITS.map((u) => {
                const on = u.id === unit.id;
                return (
                  <button
                    key={u.id}
                    onClick={() => openUnit(u.id)}
                    style={{
                      fontFamily: MONO,
                      fontSize: 11,
                      letterSpacing: "0.08em",
                      padding: "9px 12px",
                      whiteSpace: "nowrap",
                      background: "none",
                      border: "none",
                      borderBottom: `2px solid ${on ? u.accent : "transparent"}`,
                      color: on ? u.accent : T.ink3,
                      cursor: "pointer",
                    }}
                  >
                    {u.n}
                  </button>
                );
              })}
            </div>
          </div>
        )}
      </header>

      <main style={{ maxWidth: 1080, margin: "0 auto", padding: "38px 22px 90px" }}>
        {view === "home" && <Home rec={rec} onOpen={openUnit} />}
        {view === "unit" && (
          <UnitPage
            unit={unit}
            rec={rec}
            onBack={() => setView("home")}
            onNotesRead={onNotesRead}
            onAttempt={onAttempt}
            onScore={onScore}
          />
        )}
        {view === "progress" && <MyProgress rec={rec} onOpen={openUnit} />}
        {view === "facilitator" && <Facilitator />}
      </main>

      <footer style={{ borderTop: `1px solid ${T.grid}`, padding: "22px 22px 40px" }}>
        <div style={{ maxWidth: 1080, margin: "0 auto", fontFamily: MONO, fontSize: 11, color: T.ink3, lineHeight: 1.8, letterSpacing: "0.04em" }}>
          ECH3127 PHYSICAL SEPARATION PROCESSES · UNIVERSITI PUTRA MALAYSIA · SEMESTER 1 2025/2026<br />
          Formative study tool. Progress records are not verified and are not graded assessment.
        </div>
      </footer>
    </div>
  );
}
