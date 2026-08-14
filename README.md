# ECH3127
Physical Separation

<!doctype html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<meta name="theme-color" content="#13212B" />
<title>ECH3127 Physical Separation Processes — Learning Studio</title>
<script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
</head>
<body style="margin:0">
<div id="root"></div>
<script type="text/babel" data-presets="react">

/* ============================================================
   ECH3127 — PHYSICAL SEPARATION PROCESSES
   Learning studio: notes, tutorials, quizzes, calculators,
   progress tracking + lecturer dashboard.
   ============================================================ */

const LECTURER_PASSPHRASE = "ECH3127"; // change this before sharing with students

/* ---------- storage layer (window.storage with in-memory fallback) ---------- */
const memStore = new Map();
const localKey = (key, shared) => `ech3127:${shared ? "shared:" : "local:"}${key}`;
const hasStore = () => typeof window !== "undefined" && window.storage;
const hasLocal = () => typeof window !== "undefined" && window.localStorage;

async function sGet(key, shared = false) {
  if (!hasStore()) {
    if (hasLocal()) return window.localStorage.getItem(localKey(key, shared));
    return memStore.has(key + shared) ? memStore.get(key + shared) : null;
  }
  try {
    const r = await window.storage.get(key, shared);
    return r ? r.value : null;
  } catch (e) {
    return null;
  }
}
async function sSet(key, value, shared = false) {
  if (!hasStore()) {
    try { if (hasLocal()) window.localStorage.setItem(localKey(key, shared), value); else memStore.set(key + shared, value); return true; }
    catch (e) { memStore.set(key + shared, value); return true; }
  }
  try { await window.storage.set(key, value, shared); return true; }
  catch (e) { return false; }
}
async function sList(prefix, shared = false) {
  if (!hasStore()) {
    if (hasLocal()) {
      const out = [];
      const prefixKey = localKey(prefix, shared);
      for (let i = 0; i < window.localStorage.length; i++) {
        const k = window.localStorage.key(i);
        if (k && k.startsWith(prefixKey)) out.push(k.slice((shared ? "ech3127:shared:" : "ech3127:local:").length));
      }
      return out;
    }
    return [...memStore.keys()].filter((k) => k.endsWith(String(shared)) && k.startsWith(prefix))
      .map((k) => k.slice(0, k.length - String(shared).length));
  }
  try { const r = await window.storage.list(prefix, shared); return r ? r.keys : []; }
  catch (e) { return []; }
}

/* ============================================================
   COURSE CONTENT
   ============================================================ */

const COURSE = {
  code: "ECH3127",
  title: "Physical Separation Processes",
  credits: "3 + 0",
  instructor: "Prof. Ts. Dr. Zurina binti Zainal Abidin",
  classes: "Wed 9–12 (BK16) · Fri 9–12 (BK14)",
  assessment: "Coursework 60% · Final exam 40%",
  outcomes: [
    "CO1 — Relate operating principles to the design of separation processes.",
    "CO2 — Propose a system for a specific separation process.",
    "CO3 — Identify the appropriate separation operation for the state of the system.",
  ],
};

const P = (t) => ({ k: "p", t });
const UL = (items) => ({ k: "ul", items });
const EQ = (t, note) => ({ k: "eq", t, note });
const KEY = (t) => ({ k: "key", t });
const TBL = (head, rows) => ({ k: "tbl", head, rows });

const UNITS = [
  /* ---------------------------------------------------------- 1 */
  {
    id: "principles",
    n: 1,
    short: "Principles",
    title: "Overall Principles of Separation",
    weeks: "Week 1",
    group: "Foundation",
    blurb:
      "How to read a mixture, choose the property that will separate it, and pick the operation that exploits that property.",
    outcomes: [
      "Identify the type of interacting system in a mixture (S–S, S–L, L–L and others).",
      "Explain the property or principle that drives the separation.",
      "Select an appropriate separation method for the mixture type.",
    ],
    notes: [
      {
        id: "p1",
        title: "What a separation process is",
        body: [
          P("Separation takes a mixture of two or more substances and resolves it into its individual components. Every method in this course does that by exploiting a difference in a physical property between the components."),
          KEY("Before choosing a method, answer two questions: (1) what is the interacting system? (2) what property or principle can be used to pull the components apart?"),
          P("These two answers together point to the method. Get them wrong and the design that follows is wrong no matter how careful the arithmetic is."),
        ],
      },
      {
        id: "p2",
        title: "Five classes of unit operation",
        body: [
          UL([
            "Fluid flow processes — fluid transportation, filtration, solid fluidisation.",
            "Heat transfer processes — evaporation, drying, heat exchange.",
            "Mass transfer processes — gas absorption, distillation, extraction, adsorption.",
            "Thermodynamic processes — gas liquefaction, refrigeration.",
            "Mechanical processes — solid transportation, crushing, pulverisation, screening, sieving.",
          ]),
          P("This course sits mainly in the heat transfer and mass transfer classes. Notice that drying and evaporation appear under heat transfer even though mass is clearly moving — the rate-limiting step is the supply of heat."),
        ],
      },
      {
        id: "p3",
        title: "System, property, method",
        body: [
          P("Work across this table from left to right. The interacting system narrows the property; the property names the method."),
          TBL(
            ["Interacting system", "Property / principle", "Method"],
            [
              ["Solid–solid (pins in sand)", "Size, shape, magnetic property, density", "Sieving, magnetic separation"],
              ["Solid–liquid (ball in water)", "Density, solubility, size", "Decantation, filtration, leaching"],
              ["Liquid–liquid (oil and water)", "Immiscibility, density, solubility", "Decantation, solvent extraction"],
              ["Liquid–vapour", "Boiling point, volatility", "Evaporation, distillation, drying"],
              ["Solution → solid", "Solubility vs temperature", "Crystallisation"],
            ]
          ),
        ],
      },
      {
        id: "p4",
        title: "Hierarchy and difficulty",
        body: [
          P("Separation technologies form a rough hierarchy from easy to difficult:"),
          UL([
            "Physical separations — decantation, coalescing, filtration, demisting (easiest).",
            "Evaporation — single effect, multiple effect.",
            "Distillation — simple, azeotropic, extractive, reactive.",
            "Extraction — simple, fractional, reactive.",
            "Adsorption — pressure swing, temperature swing.",
            "Crystallisation — melt, solvent.",
            "Membranes — MF, UF, NF, RO (most difficult).",
          ]),
          P("Work down the list only as far as you must. A decanter that does the job costs a fraction of a membrane plant."),
        ],
      },
      {
        id: "p5",
        title: "Choosing the process",
        body: [
          UL([
            "Product value — a high-value pharmaceutical justifies an expensive route; a bulk commodity does not.",
            "Cost — capital and operating, including solvent make-up and energy.",
            "Product quality — heat-sensitive materials rule out high-temperature routes.",
            "Feasibility — is the required difference in property actually there?",
            "Selectivity — how cleanly does the method discriminate between the components?",
          ]),
        ],
      },
      {
        id: "p6",
        title: "Map of this course",
        body: [
          UL([
            "Solid–liquid processes: leaching / solid–liquid extraction (Wk 2–4).",
            "Liquid–liquid processes: solvent extraction (Wk 5–8).",
            "Vapour–liquid processes: drying (Wk 9–10), evaporation (Wk 10–11).",
            "Solid formation from solution: crystallisation (Wk 12–14).",
          ]),
          KEY("Every one of these five operations is analysed the same way: an equilibrium relationship, a material balance that becomes an operating line, and a stage-by-stage construction between the two."),
        ],
      },
    ],
    tutorials: [
      { id: "t1", q: "MasterSeparator challenge — for the mixture given on the class sheet, write a separation strategy: name the interacting system, the property you will exploit, and the operation, in that order.", hint: "Give reasons, not just names. Three minutes in class, then discussion." },
      { id: "t2", q: "A slurry of fine catalyst particles in oil must be cleaned before the oil is reused. Propose a route and justify why you did not choose a membrane.", hint: "Work down the hierarchy from the easy end." },
      { id: "t3", q: "Classify each into one of the five classes of unit operation: (a) spray drying of milk, (b) sieving of rice grains, (c) absorption of CO2 into amine, (d) refrigeration of a gas stream, (e) triple-effect evaporation of juice.", hint: "Ask which transport phenomenon limits the rate." },
    ],
    quiz: [
      { q: "Before selecting a separation method, which two things must be identified first?", a: ["The cost and the supplier", "The interacting system type and the property to be exploited", "The reactor volume and the residence time", "The heat duty and the pressure drop"], c: 1, e: "The notes are explicit: identify the type of interacting system, then the property or principle to be used. Only then does the method follow." },
      { q: "Evaporation is classified under which class of unit operation?", a: ["Mechanical processes", "Mass transfer processes", "Heat transfer processes", "Thermodynamic processes"], c: 2, e: "Evaporation sits with drying and heat exchange under heat transfer processes — heat supply is the rate-limiting step." },
      { q: "Separating iron pins from sand exploits which property?", a: ["Boiling point", "Magnetic property", "Solubility", "Immiscibility"], c: 1, e: "Pins in sand is a solid–solid system; the magnetic property of iron discriminates it from silica." },
      { q: "Which of these is NOT a mass transfer process?", a: ["Gas absorption", "Distillation", "Crushing", "Adsorption"], c: 2, e: "Crushing is a mechanical process. Gas absorption, distillation, extraction and adsorption are the mass transfer group." },
      { q: "Which factor does NOT belong in the standard list of criteria for choosing a separation process?", a: ["Product value", "Selectivity", "Colour of the solvent", "Feasibility"], c: 2, e: "The criteria are product value, cost, product quality, feasibility and selectivity." },
      { q: "Leaching is an example of which interacting system?", a: ["Solid–solid", "Solid–liquid", "Liquid–liquid", "Gas–gas"], c: 1, e: "A solvent dissolves solute out of a solid carrier — a solid–liquid process." },
      { q: "At the easy end of the hierarchy of separation technologies you would find:", a: ["Reverse osmosis", "Azeotropic distillation", "Decantation and filtration", "Pressure swing adsorption"], c: 2, e: "Physical separations — decantation, coalescing, filtration, demisting — head the hierarchy as the easiest." },
      { q: "Oil and water are separated in a decanter principally because of:", a: ["A difference in boiling point", "Immiscibility combined with a density difference", "A difference in magnetic susceptibility", "A difference in particle size"], c: 1, e: "They form two liquid phases (immiscibility) and the density difference lets gravity stack them." },
    ],
    tool: "principles",
    toolTitle: "Separation route selector",
  },

  /* ---------------------------------------------------------- 2 */
  {
    id: "sle",
    n: 2,
    short: "Leaching",
    title: "Solid–Liquid Extraction (Leaching)",
    weeks: "Weeks 2–4",
    group: "Solid–liquid",
    blurb:
      "A solvent dissolves solute out of an inert solid carrier. The whole design turns on how much solution the solid retains.",
    outcomes: [
      "Explain the principles of SLE systems and analyse mass transfer in leaching.",
      "Use equilibrium and operating line data to calculate stages.",
      "Describe multistage, continuous and batch systems, and classify SL extraction equipment.",
    ],
    notes: [
      {
        id: "s1",
        title: "The three components",
        body: [
          P("A leaching system is always labelled with three components:"),
          UL([
            "A — the solute, the thing you want.",
            "B — the inert, insoluble solid carrier.",
            "C — the solvent added to selectively dissolve A.",
          ]),
          P("Two streams leave every stage. The overflow is free of solids: solvent C plus dissolved A. The underflow is a slurry: solid carrier B plus liquid of the same composition as the overflow liquid."),
          KEY("In an ideal leaching stage all the solute is dissolved and none of the carrier dissolves. The mass ratio of solid to liquid in the underflow depends on the equipment and on the properties of the two phases — it is measured, not assumed."),
        ],
      },
      {
        id: "s2",
        title: "N, x and y — get these right",
        body: [
          P("Everything downstream depends on three definitions. Learn them exactly."),
          EQ("N = kg B / (kg A + kg C) = kg inert solid / kg solution"),
          EQ("x_A = kg A / (kg A + kg C) in the OVERFLOW liquid"),
          EQ("y_A = kg A / (kg A + kg C) in the liquid retained with the slurry (UNDERFLOW)"),
          UL([
            "For the overflow, N = 0 — there is no solid in it.",
            "For the underflow, N varies with the solute concentration in the retained liquid unless the system is a constant-underflow one.",
            "For entering solid feed to be leached with no solvent present, N = kg inert solid / kg solute A and y_A = 1.",
            "For pure entering solvent, N = 0 and x_A = 0.",
          ]),
          KEY("Pay attention to the definition of N, x_A and y_A. Most lost marks in this topic are definition errors, not arithmetic errors."),
        ],
      },
      {
        id: "s3",
        title: "Equilibrium diagrams — three cases",
        body: [
          P("Plot N against composition. The N vs y_A line is the underflow (separated solids); N vs x_A is the overflow, which lies on the axis at N = 0."),
          UL([
            "Case 1 — the ideal case. Solute A is infinitely soluble in solvent C (soybean oil in hexane). Tie lines are vertical, so x = y and the equilibrium line on an x–y plot is the 45° diagonal.",
            "Case 2 — tie lines are not vertical, because contact time is insufficient or some solute stays associated with the solid. Not all solute dissolves.",
            "Case 3 — the N vs y line is straight and horizontal. The liquid retained with the solid is constant at all concentrations, so the underflow liquid rate is constant and the overflow rate is constant too.",
          ]),
        ],
      },
      {
        id: "s4",
        title: "Single-stage leaching",
        body: [
          P("Feed solid (B with L₀ solution at y₀, so N₀) meets solvent V₂ at x₂. Total solution M leaves as overflow V₁ and retained underflow liquid L₁."),
          EQ("L₀ + V₂ = M = L₁ + V₁", "solution basis, kg (A + C)"),
          EQ("L₀y₀ + V₂x₂ = M·x_AM = L₁y₁ + V₁x₁"),
          UL([
            "A balance on C is not needed, because x_A + x_C = 1 and y_A + y_C = 1.",
            "L₁ and V₁ lie on a vertical tie line, so for an ideal stage x₁ = y₁ = x_AM.",
            "L₁ is fixed by the retention: L₁ = B / N₁.",
            "L₁, M, V₁ lie on a straight line, and so do L₀, M, V₂. M is the intersection.",
          ]),
          KEY("If L₀ enters as fresh solid feed with no solvent, its point lies above the N vs y line."),
        ],
      },
      {
        id: "s5",
        title: "Countercurrent multistage",
        body: [
          P("Stages are numbered in the direction of the solids, i.e. the underflow."),
          UL([
            "V phase — overflow — flows continuously stage to stage, composition x.",
            "L phase — slurry underflow, inert B plus liquid A + C, composition y.",
            "B is insoluble and never appears in the overflow, so the solid flow rate is constant through the cascade.",
          ]),
          KEY("Composition of the V phase is x and of the L phase is y — the opposite convention to liquid–liquid extraction. Do not carry the LLE habit into this topic."),
          P("Overall and solute balances over the first n stages give the operating line:"),
          EQ("V_{n+1} + L₀ = V₁ + L_n"),
          EQ("L₀y₀ + V_{n+1}x_{n+1} = L_n y_n + V₁x₁"),
          P("On an x–y plot the operating line passes through (x₁, y₀) and (x_{N+1}, y_N). Stages are stepped between it and the equilibrium line."),
        ],
      },
      {
        id: "s6",
        title: "Constant underflow",
        body: [
          UL([
            "L is constant from stage to stage, so the N vs y_A plot is a horizontal straight line.",
            "The operating line is straight on the x–y diagram, and the equilibrium line may also be straight.",
            "Stage 1 needs separate treatment, because the entering solid L₀ carries little or no solvent, so L₀ ≠ L_N.",
          ]),
          P("Method: make a separate material and equilibrium balance on stage 1 to get V₁ and L₁, then step off the remaining stages with the straight operating line by the McCabe–Thiele construction. Alternatively use the horizontal N vs y_A line and step off with the Δ point."),
        ],
      },
      {
        id: "s7",
        title: "Variable underflow",
        body: [
          P("When the viscosity and density of the solution change with solute concentration, the amount of liquid retained changes too."),
          UL([
            "Solids from low-numbered stages, where solute concentration is high, retain more liquid than solids at high-numbered stages where the solute is dilute.",
            "L_N in the underflow varies, so the slope of the operating relationship differs at every stage, and the overflow varies as well.",
            "Work on the N vs y_A diagram with the Δ operating point rather than a straight x–y operating line.",
          ]),
          P("Construction: plot the underflow data as N vs y_A, locate L₀ and V_{N+1}, find M on the line joining them, draw L_N M extended to the abscissa to locate V₁, then find Δ as the intersection of lines L₀V₁ and L_N V_{N+1}. Step off stages alternating between tie lines and lines through Δ."),
        ],
      },
      {
        id: "s8",
        title: "Equipment",
        body: [
          UL([
            "Fixed-bed / percolation tanks — solvent percolates through a static bed; simple, batch.",
            "Moving-bed and countercurrent belt extractors — used for oilseeds.",
            "Bollman and Rotocel extractors — continuous, countercurrent, for large-scale vegetable oil.",
            "Agitated tanks with thickeners in series — the classic countercurrent decantation train for ores.",
            "Shanks system — a battery of tanks operated to simulate countercurrent contact.",
          ]),
        ],
      },
    ],
    tutorials: [
      { id: "t1", ref: "12.9.2", q: "Single-stage leaching of a soybean slurry. 100 kg of flaked soybean slurry contains 75 kg inert solids and 25 kg of solution that is 10 wt% oil, 90 wt% hexane. It is contacted in one stage with 100 kg of pure hexane. The outlet underflow has N = 1.5 kg insoluble solid per kg solution retained. Find the amounts and compositions of overflow V₁ and underflow L₁.", hint: "Total solution M = 125 kg. Solute in = 2.5 kg, so x_AM = 0.02. L₁ = B/N. Tie line is vertical." },
      { id: "t2", ref: "12.10.1", q: "Constant underflow, leaching oil from meal. Same conditions as the worked Example 12.10-1 but assume constant underflow at N = 1.85 kg solid/kg solution. Find the exit flows and compositions and the number of stages, then compare with the variable-underflow answer.", ans: "y_AN = 0.111, x_A1 = 0.623, 4.3 stages" },
      { id: "t3", ref: "12.10.2", q: "Effect of less solvent. Same conditions as 12.10.1 but the inlet fresh solvent mixture is reduced by 10% to 1179 kg benzene and 18 kg oil per hour. Find the number of stages needed.", hint: "Less solvent moves the operating line closer to equilibrium — expect more stages." },
      { id: "t4", ref: "12.10.3", q: "Countercurrent washing of ore. Feed per hour is 10 000 kg inert gangue, 1200 kg CuSO₄ and 400 kg water, washed with pure water. The exit wash solution is 92 wt% water, 8 wt% CuSO₄, and 95% of the CuSO₄ is recovered. Underflow is constant at N = 0.5 kg gangue/kg aqueous solution. Find the number of stages.", ans: "9 stages, L_N = 20 000 kg/h, y_AN = 0.0030, V₁ = 14 250 kg/h" },
      { id: "t5", ref: "12.10.4", q: "Countercurrent leaching of halibut livers. Fresh livers containing 25.7 wt% oil are extracted with pure ethyl ether to remove 95% of the oil. Feed rate 1000 kg/h of fresh livers, final overflow to contain 70 wt% oil. Retention data (N kg inert solid/kg solution vs y_A kg oil/kg solution) are given in the tutorial sheet. Find the exit stream amounts and compositions and the number of theoretical stages.", hint: "Variable underflow — plot N vs y_A and use the Δ point." },
    ],
    quiz: [
      { q: "In leaching, N is defined as:", a: ["kg solute A per kg solvent C", "kg inert solid B per kg solution (A + C)", "kg solution per kg inert solid", "kg solute A per kg total feed"], c: 1, e: "N = kg B / (kg A + kg C). It is a solid loading on a solution basis." },
      { q: "For the overflow stream leaving an ideal leaching stage, N equals:", a: ["1.0", "0", "The same as the underflow", "It depends on solute concentration"], c: 1, e: "The overflow is free of solids, so N = 0 and it lies on the abscissa of the N vs composition diagram." },
      { q: "In the SLE convention, the composition of the overflow V phase is denoted:", a: ["y, and the underflow liquid is x", "x, and the underflow liquid is y", "Both are called x", "Both are called y"], c: 1, e: "Overflow V is x, underflow liquid L is y — the opposite of the liquid–liquid extraction convention. This is a classic exam trap." },
      { q: "Which is an assumption of an ideal leaching equilibrium stage?", a: ["Some carrier dissolves into the solvent", "The underflow liquid is more concentrated than the overflow", "All solute dissolves and none of the carrier dissolves", "The solvent is partially miscible with the solute"], c: 2, e: "In an ideal stage all solute is dissolved, no carrier dissolves, and the liquid retained has the same composition as the overflow — the tie line is vertical." },
      { q: "Constant underflow means that on an N vs y_A plot the underflow line is:", a: ["A vertical straight line", "A horizontal straight line", "A curve of increasing slope", "Coincident with the equilibrium line"], c: 1, e: "N is constant at all concentrations, so the line is horizontal. Underflow liquid rate is constant and therefore so is the overflow." },
      { q: "Why does stage 1 need separate treatment in a constant-underflow calculation?", a: ["Because the solvent is impure", "Because L₀ enters with little or no solvent, so L₀ ≠ L_N", "Because the operating line is curved there", "Because equilibrium is not reached in stage 1"], c: 1, e: "The entering solid feed carries little or no solvent, so a separate material and equilibrium balance on stage 1 is required to get V₁ and L₁ before stepping off the rest." },
      { q: "A stage receives 75 kg of inert solid and the underflow leaves with N = 1.5 kg solid per kg solution. How much solution is retained in the underflow?", a: ["112.5 kg", "50 kg", "75 kg", "1.5 kg"], c: 1, e: "L₁ = B / N = 75 / 1.5 = 50 kg of retained solution." },
      { q: "Variable underflow arises because:", a: ["The inert solid partly dissolves", "The solvent evaporates between stages", "Viscosity and density of the solution change with solute concentration, so the liquid retained varies", "The stages are not at equilibrium"], c: 2, e: "Solids leaving concentrated stages retain more liquid than those leaving dilute stages, so both L and V vary from stage to stage." },
    ],
    tool: "sle",
    toolTitle: "Single-stage leaching balance",
  },

  /* ---------------------------------------------------------- 3 */
  {
    id: "lle",
    n: 3,
    short: "Extraction",
    title: "Liquid–Liquid Extraction",
    weeks: "Weeks 5–8",
    group: "Liquid–liquid",
    blurb:
      "Solute moves between two immiscible liquid phases. Ternary diagrams, tie lines and the Δ point construction.",
    outcomes: [
      "Describe the principles of the extraction process.",
      "Use equilibrium and operating line data to calculate stages.",
      "Describe and explain multistage extraction, batch and continuous systems.",
      "Describe and classify extraction equipment.",
    ],
    notes: [
      {
        id: "l1",
        title: "The principle in five steps",
        body: [
          UL([
            "The feed phase contains the solute to be removed.",
            "A second liquid phase — the solvent — is added. It is immiscible with the feed phase, and the solute is soluble in both.",
            "Feed and solvent are brought into intimate contact, and solute transfers from the feed phase to the solvent phase.",
            "After extraction the feed and solvent phases are called the raffinate (R) and the extract (E).",
            "The phases are separated because of their immiscibility, then the solute is recovered from the extract, usually by distillation, and the solvent is regenerated.",
          ]),
          P("Typically one phase is organic and one aqueous. Under equilibrium, the distribution of solute between the two phases is set by the distribution law."),
        ],
      },
      {
        id: "l2",
        title: "The ternary triangular diagram",
        body: [
          P("With partially miscible components — for example methyl isobutyl ketone (MIBK) / water / acetone — a triangular diagram is needed."),
          UL([
            "Each apex is 100% of one pure component.",
            "The two-phase region lies inside and below the curved envelope (the solubility curve or binodal curve).",
            "A mixture of overall composition M inside the envelope splits into two phases E and R, joined by the tie line through M.",
            "At the plait point P, the extract and raffinate compositions become identical and the tie line shrinks to a point.",
          ]),
          KEY("Lever rule: R / E = (length of line ME) / (length of line MR). The phase you have more of is the one whose point is closer to M."),
        ],
      },
      {
        id: "l3",
        title: "Rectangular coordinates",
        body: [
          P("The same equilibrium data can be plotted on rectangular coordinates, which is often easier to read."),
          UL([
            "The two-phase region is inside the envelope; single phase is outside.",
            "The water-rich layer is the raffinate (compositions x); the solvent-rich layer is the extract (compositions y).",
            "Tie lines connect a raffinate point to its equilibrium extract point.",
            "Read A and C off the curve; get B by difference from 1.",
            "The y_A vs x_A equilibrium line is generated by projecting the ends of each tie line.",
          ]),
        ],
      },
      {
        id: "l4",
        title: "Batch and cross-flow operation",
        body: [
          UL([
            "Batch single stage — feed and solvent contacted once, then settled and separated.",
            "Batch multistage cross-flow — the raffinate from each stage is contacted with fresh solvent in the next stage, and the extracts are combined at the end.",
            "Cross-flow gives higher recovery than a single stage with the same total solvent, but uses more solvent than countercurrent for the same duty.",
          ]),
          P("Continuous operation may be co-current or countercurrent. Countercurrent is almost always the industrial choice because it maintains a driving force along the whole cascade."),
        ],
      },
      {
        id: "l5",
        title: "Countercurrent staging with the Δ point",
        body: [
          P("The stage-to-stage construction on the ternary diagram:"),
          UL([
            "Plot V_{N+1}, L₀ and L_N. Locate the operating point Δ, or compute its coordinates.",
            "Plot M if needed from x_CM and x_AM.",
            "Draw line L₀Δ — where it cuts the phase boundary is V₁ (mass balance).",
            "Draw the tie line through V₁ to get L₁ (equilibrium).",
            "Draw L₁Δ to get V₂ (mass balance), then the tie line through V₂ to get L₂ (equilibrium).",
            "Repeat, alternating mass balance and equilibrium, until the desired raffinate L_N is reached. Count the stages.",
          ]),
          KEY("The rhythm is always: line through Δ = a material balance; tie line = an equilibrium stage. Every construction in this course alternates the two."),
        ],
      },
      {
        id: "l6",
        title: "Minimum solvent and immiscible liquids",
        body: [
          P("If the two solvents are essentially immiscible and the solute is relatively dilute, use the simpler operating-line approach on x–y coordinates with solute-free flow rates L′ and V′:"),
          EQ("L′[x₁/(1−x₁)] + V′[y_{n+1}/(1−y_{n+1})] = L′[x_n/(1−x_n)] + V′[y₁/(1−y₁)]"),
          UL([
            "The operating line is slightly curved on the x–y diagram unless mole ratios are used.",
            "Minimum solvent rate corresponds to the operating line touching the equilibrium curve — the pinch — which requires infinite stages.",
            "Design typically uses 1.3 to 1.5 times the minimum solvent rate.",
            "The number of theoretical stages can be stepped off graphically or computed from the Kremser equation.",
            "For packed towers, tower height = N_OL × H_OL.",
          ]),
          P("Real stages are not equilibrium stages: extraction efficiency is below 100%, so more actual stages are needed than the analysis suggests. Partial miscibility of the solvents must also be allowed for."),
        ],
      },
      {
        id: "l7",
        title: "Equipment",
        body: [
          UL([
            "Mixer–settlers — a mechanical mixer disperses one phase into the other as small droplets. Small droplets give a large interfacial area and faster extraction, but must not be so small that settling takes too long. Stage efficiency 75–100%.",
            "Spray, packed and sieve-tray towers — no mechanical agitation; simple but lower efficiency.",
            "Scheibel column — a series of rotating turbine agitators create a dispersion that coalesces on passing through knitted mesh, then passes through an outer settling zone. The tower behaves as a series of mixer–settler units and operates at high efficiency.",
            "Karr reciprocating plate tower — perforated trays move up and down to increase agitation and pulse the liquid. Uniform shear across the cross-section gives a uniform drop-size distribution. Typically 100–150 strokes/min, plate spacing 5–15 cm.",
            "Rotating disc contactor (RDC) — discs on a central shaft between stator rings.",
          ]),
        ],
      },
    ],
    tutorials: [
      { id: "t1", ref: "12.5.2", q: "Single-stage extraction. 400 kg of a solution of 35 wt% acetic acid in water is contacted with 400 kg of pure isopropyl ether. Find the amounts and compositions of the extract and raffinate layers, both algebraically and by the lever-arm rule. What percentage of the acetic acid is removed?", hint: "Locate M on the line joining feed and solvent, then read the tie line through M." },
      { id: "t2", ref: "12.7-1", q: "Cross-flow extraction with fresh solvent. Pure water extracts acetic acid from 400 kg of a feed containing 24 wt% acetic acid in isopropyl ether. (a) With 400 kg of water in one stage, find the percent recovery in the water. (b) With three stages using 133.3 kg fresh water each, find the overall percent recovery.", hint: "For (b), the organic outlet of each stage becomes the feed to the next." },
      { id: "t3", ref: "12.7.3", q: "Minimum solvent and countercurrent extraction of acetone. An aqueous feed of 1000 kg/h containing 23.5 wt% acetone is extracted countercurrently with pure MIBK at 289–299 K. The outlet raffinate is to contain 2.5 wt% acetone. (a) Find the minimum solvent rate. (b) Using 1.5 times the minimum, find the number of theoretical stages." },
      { id: "t4", ref: "12.7-10", q: "Extraction of acetone from water, with transfer units. Repeat the worked Example 12.7-4 using 1.5 times the minimum solvent rate. (a) Step off the theoretical stages graphically. (b) Compute the number of steps analytically. (c) For a packed tower with H_OL = 0.9 m, find N_OL and the tower height.", ans: "(b) N = 5.34 steps; (c) N_OL = 6.21 transfer units" },
      { id: "t5", ref: "Additional", q: "Single and two-stage extraction. 400 kg of a solution of 35 wt% acetic acid in water is contacted with 400 kg of pure isopropyl ether. (a) Find the amounts and compositions of extract and raffinate. (b) What percentage of the acetic acid is removed? (c) If two stages are used with the solvent split equally (200 kg each), find the final raffinate composition and the percentage removed.", hint: "Compare (b) and (c): splitting the same solvent across two cross-flow stages always recovers more." },
      { id: "t6", ref: "Formative", q: "Triangular diagram formative assessment and the IPE / water / acetic acid formative assignment — complete both on the sheets provided.", hint: "Plot carefully; a 1 mm error on the envelope becomes a whole stage." },
    ],
    quiz: [
      { q: "After extraction, the phase derived from the original feed is called the:", a: ["Extract", "Raffinate", "Underflow", "Overflow"], c: 1, e: "The feed phase leaves as raffinate; the solvent phase leaves as extract." },
      { q: "At the plait point on a ternary diagram:", a: ["The solvent becomes completely immiscible", "The extract and raffinate compositions become identical", "The solute concentration is zero", "Two tie lines cross"], c: 1, e: "The plait point is where the two phases become identical and the tie line shrinks to a point — the top of the two-phase envelope." },
      { q: "A tie line on a ternary diagram connects:", a: ["Two points of equal solute concentration", "The feed and the solvent", "Equilibrium raffinate and extract compositions", "The plait point and the mixing point"], c: 2, e: "A tie line joins a raffinate composition to the extract composition in equilibrium with it, passing through the mixing point M." },
      { q: "For a mixture of overall composition M splitting into extract E and raffinate R, the lever rule gives:", a: ["R/E = ME / MR", "R/E = MR / ME", "R/E = ER / EM", "R and E are always equal"], c: 0, e: "The ratio of amounts is the inverse ratio of the lever arms: R/E equals the length ME divided by MR." },
      { q: "The minimum solvent rate in countercurrent extraction corresponds to:", a: ["The smallest tower diameter", "The operating line touching the equilibrium curve, requiring infinite stages", "One theoretical stage", "The solvent becoming saturated with carrier"], c: 1, e: "At the pinch the driving force vanishes, so an infinite number of stages would be needed. Design uses 1.3–1.5 times this value." },
      { q: "In the Δ-point construction, immediately after drawing line L₀Δ to locate V₁, the next step is to:", a: ["Draw another line through Δ", "Draw the tie line through V₁ to find L₁", "Relocate M", "Read the plait point"], c: 1, e: "Lines through Δ are material balances; tie lines are equilibrium stages. The construction alternates strictly between the two." },
      { q: "The Kremser equation is appropriate when:", a: ["The solvents are partially miscible and the solute is concentrated", "The two solvents are essentially immiscible and the solute is dilute", "The system is at its plait point", "Only one stage is used"], c: 1, e: "It requires essentially immiscible carriers, dilute solute, and near-straight equilibrium and operating lines." },
      { q: "Increasing the solvent rate above the minimum will:", a: ["Increase the number of stages required", "Reduce the number of stages but increase solvent recovery duty", "Have no effect on the number of stages", "Move the plait point"], c: 1, e: "More solvent pulls the operating line away from equilibrium, so fewer stages — but a more dilute extract and a bigger solvent recovery load. That trade-off is the design decision." },
    ],
    tool: "lle",
    toolTitle: "Ternary mixing point & lever rule",
  },

  /* ---------------------------------------------------------- 4 */
  {
    id: "drying",
    n: 4,
    short: "Drying",
    title: "Drying and Humidification",
    weeks: "Weeks 9–10",
    group: "Vapour–liquid",
    blurb:
      "Removing moisture with hot gas. Humidity charts, the rate-of-drying curve, and the time to reach a target moisture.",
    outcomes: [
      "Use vapour pressure, humidity charts, adiabatic saturation and wet-bulb temperature.",
      "Distinguish bound, unbound, free and equilibrium moisture.",
      "Use rate-of-drying curves to compute drying time in the constant-rate and falling-rate periods.",
      "Select drying equipment.",
    ],
    notes: [
      {
        id: "d1",
        title: "Humidity terminology",
        body: [
          UL([
            "Humidity H — kg water vapour per kg dry air.",
            "Saturation humidity H_S — the humidity of air saturated at that temperature, given by the 100% curve on the chart.",
            "Percentage humidity H_P = 100 H / H_S.",
            "Humid heat c_S — the heat required to raise 1 kg dry air plus its vapour by 1 K.",
            "Humid volume v_H — the volume of 1 kg dry air plus its vapour.",
            "Dew point — the temperature at which the mixture becomes saturated on cooling at constant H.",
          ]),
        ],
      },
      {
        id: "d2",
        title: "Dry bulb, wet bulb, adiabatic saturation",
        body: [
          P("Dry-bulb temperature is the ordinary temperature read by a thermometer."),
          P("Wet-bulb temperature T_w is a steady-state, non-equilibrium temperature reached when a small amount of water is contacted adiabatically by a continuous stream of gas. Because the amount of water is small, the temperature and humidity of the gas are unchanged."),
          KEY("In purely convective drying, the drying surface sits at the wet-bulb temperature throughout the constant-rate period. This is why the constant-rate period is constant."),
          P("An adiabatic process is one in which no heat is transferred into or out of the system. For air–water at ordinary conditions the adiabatic saturation and wet-bulb temperatures are nearly equal, which is why one chart serves both."),
        ],
      },
      {
        id: "d3",
        title: "Reading the psychrometric chart",
        body: [
          P("The chart gives the properties of air–water vapour mixtures at 1 atm."),
          UL([
            "Any point below the saturation line is an unsaturated mixture.",
            "The 100% curve rising to the right is the saturation humidity H_S as a function of temperature.",
            "Curves below it are lines of constant percentage humidity; the vertical gap between saturation and H = 0 is divided into ten 10% increments.",
          ]),
          KEY("Five properties appear on the chart: dry-bulb temperature, wet-bulb temperature, dew point, humidity and percentage humidity. Fix any two and you can read the other three."),
        ],
      },
      {
        id: "d4",
        title: "Moisture in solids",
        body: [
          UL([
            "Equilibrium moisture X* — the moisture the solid retains in equilibrium with the surrounding air. It cannot be removed at those conditions and must be measured experimentally.",
            "Free moisture X = X_t − X* — this is the moisture that can actually be dried off, and it is the variable used in every rate calculation.",
            "Bound water exerts a vapour pressure below that of pure water at the same temperature; unbound water behaves as free liquid.",
          ]),
          EQ("X_t = (W − W_S) / W_S", "kg total water per kg dry solid"),
          EQ("X = X_t − X*", "kg free moisture per kg dry solid"),
        ],
      },
      {
        id: "d5",
        title: "The rate-of-drying curve",
        body: [
          P("Experimental procedure: the solid sits on a tray with only the top surface exposed, suspended from a balance in a cabinet through which air flows. Weight loss is recorded at intervals without interrupting the run, so the conditions closely resemble the large-scale operation."),
          EQ("R = − (L_S / A) · dX/dt", "kg H₂O / h·m²"),
          UL([
            "Plot X against time, take slopes of tangents, and replot as R against X — this is the rate-of-drying curve.",
            "Constant-rate period — surface is fully wetted, R is constant at R_C, and the surface stays at the wet-bulb temperature.",
            "Critical moisture content X_C — where the surface can no longer be kept fully wet and the rate begins to fall.",
            "Falling-rate period — R decreases as X falls, reaching zero at X = 0.",
          ]),
        ],
      },
      {
        id: "d6",
        title: "Calculating drying time",
        body: [
          P("Constant-rate period, between X₁ and X₂ both above X_C:"),
          EQ("t = L_S (X₁ − X₂) / (A · R_C)"),
          P("Falling-rate period, where R varies, must be integrated:"),
          EQ("t = (L_S / A) ∫ dX / R  from X₂ to X₁"),
          UL([
            "Integrate graphically by plotting 1/R against X and taking the area under the curve, or numerically.",
            "Special case — if the falling-rate line is straight through the origin, R = R_C X / X_C and the integral becomes t = L_S X_C ln(X₁/X₂) / (A R_C).",
          ]),
        ],
      },
      {
        id: "d7",
        title: "Effect of process variables on the constant rate",
        body: [
          UL([
            "Air velocity — with no conduction or radiation, R_C is proportional to h and therefore to G^0.8 for flow parallel to the surface. The effect is weaker when radiation and conduction are present.",
            "Gas humidity — lowering H at fixed gas temperature lowers T_w, which widens (T − T_w) and increases R_C.",
            "Gas temperature — raising T raises T_w a little but raises (T − T_w) more, so R_C increases.",
            "Thickness of solid — for convection only, R_C is independent of thickness, but the drying time between two fixed moisture contents is directly proportional to thickness.",
          ]),
          KEY("Doubling the bed depth does not change the drying rate. It doubles the drying time, because there is twice as much water behind the same surface."),
        ],
      },
      {
        id: "d8",
        title: "Dryer classification and selection",
        body: [
          P("Dryers are classified by the form in which material is handled:"),
          UL([
            "Sheets or masses on trays or conveyors — batch atmospheric compartment and vacuum tray dryers; continuous tunnel dryers.",
            "Granular or loose materials — rotary dryers (standard, turbo, Roto-Louvre), conveyor dryers, filter-dryer combinations.",
            "Continuous sheets — cylinder and festoon dryers.",
            "Pastes, sludges and caking crystals — agitator dryers, atmospheric or vacuum.",
            "Solutions and slurries — drum dryers and spray dryers.",
            "Special methods — infrared radiation, dielectric heating, freeze drying.",
          ]),
          P("Selection depends on feed presentation, heat sensitivity, whether agitation is acceptable (fines and dust hazard, fragile product), where the moisture sits, whether it is bound or free, product size, drying medium conditions, and dryer pressure. Stricter quality specifications, higher throughput, energy cost and environmental regulation all narrow the choice."),
          P("Spray dryer: liquid or slurry is sprayed as a fine mist into a hot gas stream through nozzles or a high-speed rotating disc. Water vaporises rapidly, leaving light, porous particles that leave the chamber bottom by screw conveyor while exhaust gas passes a cyclone. Drum dryer: a thin layer of liquid or slurry on a heated revolving roll is evaporated to dryness and scraped off — the drum acts as both evaporator and dryer."),
        ],
      },
    ],
    tutorials: [
      { id: "t1", ref: "9.6.1", q: "A batch of wet solid is dried on a tray 0.5 m × 0.5 m, 25.4 mm deep, top surface only. R_C = 3.0 kg water/h·m², L_S = 7.5 kg dry solid, X₁ = 0.55 and X_C = 0.18. Find the time to dry from X₁ = 0.48 to X₂ = 0.25 under the same conditions.", hint: "Both moisture contents are above X_C, so it is entirely constant-rate. Answer ≈ 2.3 h." },
      { id: "t2", ref: "9.6.2", q: "Wet granular material in a pan 0.457 m × 0.457 m, 25.4 mm deep, sides and bottom insulated. Air at 65.6 °C, H = 0.010 kg H₂O/kg dry air, flows over the surface at 6.1 m/s. Predict the effect on R_C of (a) halving the velocity to 3.05 m/s, (b) raising the gas temperature to 76.7 °C at the same H, and (c) the effect on drying time of increasing the depth to 38.1 mm." },
      { id: "t3", ref: "9.6.3", q: "Granular insoluble solid in a pan 0.61 m × 0.61 m, 25.4 mm deep, insulated sides and bottom. Air flows parallel to the surface at 3.05 m/s with dry bulb 60 °C and wet bulb 29.4 °C. The pan holds 11.34 kg dry solid at X = 0.35, to be dried to 0.22 in the constant-rate period. (a) Find the drying rate and the time. (b) Find the time if the depth increases to 44.5 mm." },
      { id: "t4", ref: "9.7.1", q: "A wet solid is dried in a tray dryer from X₁ = 0.40 to X₂ = 0.02. Dry solid weight 99.8 kg, drying area 4.645 m². The drying-rate curve is Fig. 9.5-1b. (a) Find the drying time using numerical integration in the falling-rate period. (b) Find the time using the straight line through the origin for the falling-rate period." },
      { id: "t5", ref: "9.7.2", q: "Tray-dryer feasibility test, exposed area 0.186 m², bone-dry sample 3.765 kg, equilibrium moisture 0.190 kg. Sample weights against time are tabulated on the sheet. (a) Calculate X for each point and plot X vs time. (b) Measure slopes, calculate R and plot R vs X. (c) Predict the total time to dry from X = 0.20 to X = 0.04, and state R_C and X_C." },
      { id: "t6", ref: "9.8.2", q: "Granular material 25.4 mm deep in a batch-tray pan; pan bottom k_m = 43.3 W/m·K, 1.59 mm thick; solid k_s = 1.125 W/m·K. Air at 60 °C, H = 0.010, flows over the top and under the bottom metal at 3.05 m/s. Radiation from steam pipes at 104.4 °C falls on the top surface, emissivity 0.94. Estimate the surface temperature and the constant-rate drying rate." },
    ],
    quiz: [
      { q: "Free moisture content X is defined as:", a: ["Total moisture X_t", "X_t − X*, the total minus the equilibrium moisture", "X* alone", "The bound water only"], c: 1, e: "Only the free moisture can be removed at the given air conditions, so X = X_t − X* is the variable used in every rate calculation." },
      { q: "During the constant-rate period of purely convective drying, the wetted surface sits at:", a: ["The dry-bulb temperature of the gas", "The dew point", "The wet-bulb temperature", "The boiling point of water"], c: 2, e: "Heat arriving by convection is exactly consumed by evaporation, holding the surface at T_w — which is why the rate stays constant." },
      { q: "The constant-rate period ends at:", a: ["The equilibrium moisture content", "The critical moisture content X_C", "The dew point", "Zero free moisture"], c: 1, e: "At X_C the surface can no longer be kept fully wetted and the falling-rate period begins." },
      { q: "In the falling-rate period the drying time is normally obtained by:", a: ["The same formula as the constant-rate period", "Graphical or numerical integration of 1/R against X", "Assuming R = 0", "Reading it off the humidity chart"], c: 1, e: "R varies with X, so t = (L_S/A)∫dX/R must be integrated — usually as the area under a plot of 1/R vs X." },
      { q: "For convective drying, doubling the thickness of material on the tray will:", a: ["Halve R_C and halve the time", "Leave R_C unchanged and double the drying time", "Double R_C and halve the time", "Have no effect on either"], c: 1, e: "R_C is independent of thickness for convection only, but the time between two fixed moisture contents is directly proportional to thickness." },
      { q: "If the humidity of the drying gas is decreased at constant gas temperature:", a: ["T_w rises and R_C falls", "T_w falls and R_C rises", "Both are unchanged", "R_C falls to zero"], c: 1, e: "Drier air has a lower wet-bulb temperature, so (T − T_w) widens and the constant drying rate increases." },
      { q: "How many properties must be known to fix a point on the humidity chart?", a: ["One", "Two", "Three", "Four"], c: 1, e: "Fix any two of dry bulb, wet bulb, dew point, humidity and percentage humidity, and the other three can be read off." },
      { q: "Bound water is distinguished by the fact that it:", a: ["Exerts a vapour pressure lower than pure water at the same temperature", "Cannot be removed by any means", "Is always on the surface of the solid", "Has a higher vapour pressure than pure water"], c: 0, e: "Bound water is held in the structure and exerts a reduced vapour pressure, which is why it dries slowly in the falling-rate period." },
    ],
    tool: "drying",
    toolTitle: "Drying time calculator",
  },

  /* ---------------------------------------------------------- 5 */
  {
    id: "evaporation",
    n: 5,
    short: "Evaporation",
    title: "Evaporation",
    weeks: "Weeks 10–11",
    group: "Vapour–liquid",
    blurb:
      "Concentrating a solution by boiling off solvent. Mass and energy balances, boiling point rise, and multiple-effect economy.",
    outcomes: [
      "Understand evaporation principles, evaporator types and methods of operation.",
      "Perform mass and energy balances for single- and multiple-effect evaporators.",
      "Describe the effect of processing variables on evaporator operation.",
      "Discuss the evaporation of biological materials.",
    ],
    notes: [
      {
        id: "e1",
        title: "Single-effect evaporator",
        body: [
          P("If the solution is dilute and behaves like water, roughly 1 kg of condensing steam evaporates 1 kg of vapour — provided the feed enters near its boiling point."),
          EQ("q = U A ΔT = U A (T_S − T₁)"),
          P("where q is the rate of heat transfer (W), U the overall heat transfer coefficient (W/m²·K), A the heat transfer area (m²), T_S the condensing steam temperature and T₁ the boiling point of the liquid."),
          P("Mass balance on the solute fixes the product rate; the energy balance then fixes the steam:"),
          EQ("F = L + V   and   F·x_F = L·x_L"),
          EQ("q = F·c_p (T₁ − T_F) + V·λ_v      S = q / λ_S"),
          KEY("A single effect is used when the required capacity is small and steam is cheap relative to the evaporator. Its weakness is that the latent heat of the vapour leaving is thrown away."),
        ],
      },
      {
        id: "e2",
        title: "Processing parameters",
        body: [
          UL([
            "Feed temperature — a cold feed spends part of the steam on sensible heating rather than vaporisation. Preheating the feed reduces the heat transfer area required.",
            "Pressure — raising operating pressure raises the boiling temperature. As ΔT increases, the area and cost of the evaporator decrease. Operating below 1 atm with a condenser and vacuum pump keeps the temperature low for heat-sensitive materials.",
            "Steam pressure — higher-pressure saturated steam increases ΔT and reduces evaporator size and cost, but high-pressure steam is expensive, so there is an economic optimum.",
            "Boiling point rise — as dissolved solids concentrate, the boiling temperature rises above that of pure water at the same pressure.",
          ]),
          EQ("Steam economy = V / S = kg vaporised per kg steam used"),
        ],
      },
      {
        id: "e3",
        title: "Boiling point rise",
        body: [
          P("BPR must be subtracted from the available temperature driving force. For strong solutions such as NaOH it is read from a Dühring plot, which is linear between the solution boiling point and the boiling point of pure water at the same pressure."),
          P("For some systems an empirical correlation is given, for example for sugar solutions:"),
          EQ("BPR (°C) = 1.78 x + 6.22 x²", "x = weight fraction of sugar"),
          KEY("Every degree of BPR is a degree of driving force lost. In a triple effect the BPR of all three effects is subtracted before the available ΔT is distributed."),
        ],
      },
      {
        id: "e4",
        title: "Multiple-effect: feeding arrangements",
        body: [
          P("Forward feed — fresh feed enters the first effect and flows in the same direction as the vapour."),
          UL([
            "The first effect runs hot enough that its vapour heats the second effect, and so on.",
            "Roughly 3 kg of water is evaporated per kg of steam in a three-effect unit, so steam economy rises — at the expense of the capital cost of the extra effects.",
            "Boiling temperatures fall from effect to effect: if P₁ is 1 atm, the last effect is under vacuum.",
            "Used when the feed is hot, or when the concentrated product would be damaged at high temperature.",
          ]),
          P("Backward feed — fresh feed enters the last and coldest effect and the concentrated product leaves the first."),
          UL([
            "Liquid pumps are needed at every effect because flow is from low to high pressure.",
            "Advantageous with a cold feed, since a smaller amount of liquid has to be heated to the higher temperatures.",
            "The high temperature in the early effects reduces the viscosity of the concentrated product and keeps the heat transfer coefficient reasonable.",
          ]),
          P("Parallel feed — fresh feed is added to each effect and product withdrawn from each. Common for crystallising salts."),
        ],
      },
      {
        id: "e5",
        title: "Multiple-effect calculation",
        body: [
          P("Each effect behaves as a single effect. Raw steam heats effect 1; the vapour from effect 1 condenses in effect 2, and so on, which requires T_S > T₁ > T₂ > T₃ and P₁ > P₂ > P₃."),
          EQ("q₁ = U₁A₁ΔT₁ = q₂ = U₂A₂ΔT₂ = q₃ = U₃A₃ΔT₃"),
          P("With equal areas this means the temperature drops distribute inversely with U:"),
          EQ("U₁ΔT₁ = U₂ΔT₂ = U₃ΔT₃"),
          P("The trial-and-error procedure:"),
          UL([
            "Find the boiling point in the last effect from its pressure and outlet concentration, allowing for BPR from the Dühring plot.",
            "Get the total vapour from an overall mass balance and assume it is split equally between effects; find L₁, L₂, L₃ and the solid concentrations.",
            "Estimate ΔT₁, ΔT₂, ΔT₃ from the inverse-U rule.",
            "Apply heat and mass balances to each effect to get the actual vapour and liquid flows.",
            "Calculate q and the average area A_m.",
            "Start trial 2 with the new L and V values, obtain new ΔT values, and repeat until the areas from the three effects agree reasonably.",
          ]),
        ],
      },
      {
        id: "e6",
        title: "Evaporation of biological materials",
        body: [
          UL([
            "Heat sensitivity is the controlling constraint — proteins denature, vitamins degrade, sugars caramelise.",
            "Operate under vacuum to keep the boiling temperature low, and keep residence time short.",
            "Falling-film and agitated-film evaporators give short contact time and are favoured for juices, milk and pharmaceutical liquors.",
            "Foaming, fouling and viscosity increase as the product concentrates, all of which degrade U.",
          ]),
        ],
      },
    ],
    tutorials: [
      { id: "t1", ref: "1", q: "A single-effect evaporator concentrates 4535 kg/h of a 2.0 wt% salt solution at 311 K to 3.0 wt%. Area 69.7 m², operated at atmospheric pressure, saturated steam at 383.2 K. The solution is dilute so its boiling point equals that of water. c_p = 4.10 kJ/kg·K. Determine V, L and U." },
      { id: "t2", ref: "2", q: "With the same area, the U obtained above, the same steam pressure, evaporator pressure and feed temperature, calculate V, L and the outlet concentration x_L if the feed rate is increased to 6804 kg/h." },
      { id: "t3", ref: "3", q: "An evaporator with A = 83.6 m² and U = 2270 W/m²·K makes distilled water for boiler feed. Tap water with 400 ppm dissolved solids at 15.6 °C is fed at 1 atm abs, heated with saturated steam at 115.6 °C. Find the distilled water produced per hour if the outlet liquid contains 800 ppm solids." },
      { id: "t4", ref: "4", q: "Determine the boiling temperature of the solution and the boiling point rise for (a) 30% NaOH boiling at 172.4 kPa, and (b) 60% NaOH boiling at 3.45 kPa.", hint: "Use the Dühring lines for NaOH." },
      { id: "t5", ref: "5", q: "A single-effect evaporator with A = 37.6 m² concentrates 4536 kg/h of 10 wt% NaOH to 20 wt%. Feed enters at 21.1 °C, saturated steam at 110 °C, vapour space at 51.7 kPa. Determine S and U.", hint: "Do not forget the BPR for NaOH." },
      { id: "t6", ref: "6", q: "A single-effect evaporator concentrates 9072 kg/h of 10 wt% NaOH to 50% solids. Steam at 42 kPa gauge, vapour space at 20 kPa abs, U = 1988 W/m²·K. Determine S, the steam economy and A for (a) feed at 15.6 °C and (b) feed at 48.9 °C.", hint: "Comparing (a) and (b) shows exactly what feed preheating buys you." },
      { id: "t7", ref: "7", q: "A single-effect evaporator concentrates an organic colloid solution from 5 to 50 wt% with negligible BPR. c_p = 4.06 kJ/kg·K, feed at 15.6 °C, saturated steam at 101.32 kPa, vapour space at 15.3 kPa, 4536 kg/h of water to be evaporated, U = 1988 W/m²·K. Calculate A and S." },
      { id: "t8", ref: "8.5.1", q: "Triple-effect forward-feed evaporator concentrating sugar solution from 10 to 50 wt% solids. BPR (°C) = 1.78x + 6.22x². Saturated steam at 205.5 kPa (121.1 °C), third-effect vapour space at 13.4 kPa, feed 22 680 kg/h at 26.7 °C, c_p = 4.19 − 2.35x, U₁ = 3123, U₂ = 1987, U₃ = 1136 W/m²·K. With equal areas, find the area, the steam rate and the steam economy.", hint: "Two trials are usually enough." },
    ],
    quiz: [
      { q: "Steam economy is defined as:", a: ["kg steam used per kg vapour evaporated", "kg vapour evaporated per kg steam used", "The ratio of areas of two effects", "The ratio of U values"], c: 1, e: "Economy = V/S. A triple effect achieves roughly 3, which is the whole point of multiple effects." },
      { q: "In a forward-feed triple-effect evaporator the pressures satisfy:", a: ["P₁ < P₂ < P₃", "P₁ = P₂ = P₃", "P₁ > P₂ > P₃", "P₂ is the highest"], c: 2, e: "Each effect's vapour must condense in the next, so temperature and pressure fall through the train: T_S > T₁ > T₂ > T₃." },
      { q: "Backward feed requires a pump at each effect because:", a: ["The liquid is too viscous to flow", "Flow is from low pressure to high pressure", "The vapour flows backwards", "The feed is cold"], c: 1, e: "Feed enters the last, lowest-pressure effect and must be moved forward against increasing pressure." },
      { q: "Boiling point rise is:", a: ["The rise in steam temperature between effects", "The increase in boiling temperature caused by dissolved solids", "The difference between condenser and evaporator temperature", "The temperature rise of the feed in the preheater"], c: 1, e: "As dissolved material concentrates, the solution boils above pure water at the same pressure. It is read from a Dühring plot and it eats into the available ΔT." },
      { q: "In q = UAΔT for a single-effect evaporator, ΔT is:", a: ["T_S − T_F", "T₁ − T_F", "T_S − T₁", "T_S − T_condenser"], c: 2, e: "The driving force is between the condensing steam and the boiling liquid: ΔT = T_S − T₁." },
      { q: "The main reason for using multiple-effect evaporators is that they:", a: ["Reduce the total heat transfer area required", "Recover the latent heat of the vapour and reuse it, raising steam economy", "Eliminate the boiling point rise", "Allow a lower U to be used"], c: 1, e: "The latent heat that a single effect discards becomes the heating medium for the next effect. The gain in economy is paid for in capital cost." },
      { q: "Operating an evaporator under vacuum is recommended chiefly to:", a: ["Increase the temperature driving force", "Reduce the steam pressure needed", "Keep the boiling temperature low for heat-sensitive material", "Increase the boiling point rise"], c: 2, e: "Vacuum lowers the boiling temperature, protecting biological and heat-sensitive products — at the cost of a smaller ΔT and therefore more area." },
      { q: "In a triple effect with equal areas in every effect, the temperature drops are distributed so that:", a: ["ΔT₁ = ΔT₂ = ΔT₃", "U₁ΔT₁ = U₂ΔT₂ = U₃ΔT₃", "ΔT is proportional to U", "ΔT₃ is always the smallest"], c: 1, e: "Equal areas and equal heat duties require UΔT to be the same in each effect, so the effect with the lowest U takes the largest temperature drop." },
    ],
    tool: "evaporation",
    toolTitle: "Single-effect evaporator balance",
  },

  /* ---------------------------------------------------------- 6 */
  {
    id: "crystallization",
    n: 6,
    short: "Crystallisation",
    title: "Crystallisation",
    weeks: "Weeks 12–14",
    group: "Solid formation",
    blurb:
      "Supersaturation drives nucleation and growth. Yields from solubility data, and crystal size distribution from MSMPR theory.",
    outcomes: [
      "Explain the mechanism of crystallisation from solution.",
      "Distinguish homogeneous, heterogeneous and contact nucleation.",
      "Calculate crystal yield from solubility data, allowing for hydrates and evaporation.",
      "Analyse an MSMPR crystalliser for population density, growth rate and nucleation rate.",
    ],
    notes: [
      {
        id: "c1",
        title: "Supersaturation is the driving force",
        body: [
          P("Supersaturation exists when the concentration of solute is higher than its equilibrium saturation value. Crystallisation is a solid-from-liquid process driven entirely by it."),
          UL([
            "Nucleation — formation of a tiny stable solid nucleus from the liquid phase.",
            "Growth — diffusion of material to the nucleus and addition to the crystal lattice.",
          ]),
          KEY("Nucleation and growth can only occur in a supersaturated solution. Neither happens in a saturated or undersaturated one. Once the supersaturation is exhausted the system reaches equilibrium and crystallisation stops, unless conditions are changed to supersaturate it again."),
          P("If the solution is free of all solid particles, nucleation must occur before growth can start. The slower of the two steps controls the final crystal shape and size, and the balance between the two competing rates is what makes crystal size control difficult in industry."),
        ],
      },
      {
        id: "c2",
        title: "Solubility and how supersaturation is generated",
        body: [
          P("The solubility curve plots equilibrium concentration against temperature. Above it lies the metastable zone, where growth occurs on existing crystals but spontaneous nucleation is slow; above that is the labile zone, where nucleation is rapid."),
          UL([
            "Cooling — for solutes whose solubility falls steeply with temperature.",
            "Evaporation — for solutes whose solubility is nearly independent of temperature, such as NaCl.",
            "Combined evaporative cooling — vacuum crystallisers do both at once.",
            "Anti-solvent or reactive precipitation — the solubility itself is changed.",
          ]),
          P("Many salts crystallise as hydrates, for example MgSO₄·7H₂O or Na₂CO₃·10H₂O. The water of crystallisation leaves with the crystals and must be accounted for in the balance."),
        ],
      },
      {
        id: "c3",
        title: "Nucleation mechanisms",
        body: [
          UL([
            "Homogeneous (primary) nucleation — spontaneous formation of nuclei in a clear solution. Requires high supersaturation and a critical cluster size to be exceeded, since small clusters redissolve.",
            "Heterogeneous nucleation — nuclei form on foreign surfaces such as dust or vessel walls, at lower supersaturation than the homogeneous route.",
            "Contact (secondary) nucleation — crystals collide with the impeller, the vessel wall and each other, shedding fragments that become new nuclei.",
          ]),
          KEY("Contact nucleation is the industrial reality. Commercial crystallisers operate at low supersaturation with agitation, which suppresses primary nucleation and produces more uniform crystals — but interference from agitator blades is then the main source of new nuclei."),
        ],
      },
      {
        id: "c4",
        title: "Material balance and yield",
        body: [
          P("At the end of the process, the mother liquor has reached solubility equilibrium — it is saturated at the final temperature, and its concentration is read from the solubility curve."),
          P("Write a solute balance and a water balance, remembering that hydrate crystals remove water as well as solute, and that some water may evaporate on cooling:"),
          EQ("Solute in feed = solute in crystals + solute in mother liquor"),
          EQ("Water in feed = water of crystallisation + water in mother liquor + water evaporated"),
          P("Combining them for crystals of a hydrate with ratio R = MW hydrate / MW anhydrous, feed solute S₀, feed water W₀, evaporated water E and solubility s expressed as kg anhydrous per 100 kg water:"),
          EQ("C = R[S₀ − (s/100)(W₀ − E)] / [1 − (s/100)(R − 1)]"),
          KEY("Evaporating water always increases the yield, because it removes solvent that would otherwise hold solute in the mother liquor."),
        ],
      },
      {
        id: "c5",
        title: "Crystal growth and the ΔL law",
        body: [
          UL([
            "Growth is a two-step process: diffusion of solute to the crystal face, then surface integration into the lattice.",
            "The ΔL law states that geometrically similar crystals of the same material growing in the same solution all grow at the same linear rate, independent of size.",
            "Growth rate G = dL/dt, usually in mm/h.",
          ]),
          P("Depending on conditions, either nucleation or growth predominates, so crystals of different sizes and shapes result. Controlling size and shape is one of the main challenges in industrial manufacturing, especially for pharmaceuticals."),
        ],
      },
      {
        id: "c6",
        title: "MSMPR crystalliser",
        body: [
          P("The mixed-suspension, mixed-product-removal model is the standard idealisation: perfectly mixed, steady state, no crystals in the feed, product withdrawn as a representative slurry sample."),
          EQ("n = n⁰ exp(−L / Gτ)", "population density, number per mm per litre"),
          UL([
            "A plot of ln n against L is a straight line of slope −1/(Gτ) and intercept ln n⁰.",
            "Knowing the residence time τ, the slope gives the growth rate G.",
            "Nucleation rate B⁰ = n⁰ G.",
            "Predominant or average crystal size L_a = 3.67 Gτ.",
            "The cumulative weight fraction can be predicted from G and τ and compared with the sieve analysis.",
          ]),
          P("Working from a screen analysis: convert mesh sizes to openings, take the mid-size of each fraction, and compute n for each interval from the mass fraction, the slurry density, the crystal density ρ and the shape factor α."),
          EQ("n = ΔW / (α ρ L³ ΔL)"),
        ],
      },
      {
        id: "c7",
        title: "Industrial crystallisers",
        body: [
          UL([
            "Tank and batch crystallisers — simplest, poor size control.",
            "Scraped-surface (Swenson–Walker) crystallisers — for viscous, fouling systems.",
            "Circulating-liquid (Oslo) crystallisers — supersaturated liquor circulated through a fluidised bed of growing crystals, giving good size control.",
            "Circulating-magma / draft-tube-baffle vacuum crystallisers — the workhorse for large tonnage; fines destruction and classified product removal are used to widen the mean size.",
          ]),
        ],
      },
    ],
    tutorials: [
      { id: "t1", ref: "12.11.1", q: "Crystallisation of Ba(NO₃)₂. A hot solution containing 30.6 kg Ba(NO₃)₂ per 100 kg H₂O is cooled; 10% of the original water evaporates. For a feed of 100 kg total, find the yield of crystals if cooled to (a) 290 K where solubility is 8.6 kg per 100 kg total water, and (b) 283 K where it is 7.0 kg per 100 kg total water.", ans: "(a) 17.47 kg Ba(NO₃)₂ crystals" },
      { id: "t2", ref: "12.11.2", q: "Dissolving and subsequent crystallisation. 1000 kg of KCl is dissolved in enough water to make a saturated solution at 363 K, where solubility is 35 wt% KCl. It is cooled to 293 K where solubility is 25.4 wt%. (a) Find the water required and the weight of KCl crystals. (b) Find the yield if 5% of the original water evaporates on cooling.", ans: "(a) 1857 kg water, 368 kg crystals; (b) 399 kg crystals" },
      { id: "t3", ref: "12.11.3", q: "Crystallisation of MgSO₄·7H₂O. A hot solution of 1000 kg total at 30 wt% MgSO₄ is cooled to 288.8 K, where crystals of MgSO₄·7H₂O precipitate. Solubility at 288.8 K is 24.5 wt% anhydrous MgSO₄ in solution. Find the yield if 5% of the original water evaporates on cooling.", hint: "Convert the solubility to kg anhydrous per 100 kg water before using the yield equation, and use R = 246.5/120.4." },
      { id: "t4", ref: "12.12.1", q: "Growth and nucleation rate in an MSMPR crystalliser. Slurry density 169 g/L, crystal density 1.65 g/cm³, residence time 6.57 h, shape factor 0.98, with the screen analysis tabulated on the sheet. (a) Calculate the population density, growth rate, nucleation rate and average size L_a. (b) Predict the cumulative weight fraction against size L and compare with experiment.", ans: "(a) G = 0.01673 mm/h; (b) for L = 0.589 mm, (1 − W_f) = 0.218" },
    ],
    quiz: [
      { q: "The driving force for crystallisation is:", a: ["Temperature difference", "Supersaturation", "Agitation intensity", "Pressure difference"], c: 1, e: "Both nucleation and growth rates are driven by the supersaturation present in the solution." },
      { q: "Nucleation and growth can occur:", a: ["In any solution", "Only in a supersaturated solution", "Only in a saturated solution", "Only in an undersaturated solution"], c: 1, e: "Neither can occur in a saturated or undersaturated solution. Once supersaturation is exhausted, crystallisation stops." },
      { q: "In commercial crystallisers operating at low supersaturation with agitation, the dominant source of new nuclei is:", a: ["Homogeneous nucleation", "Contact (secondary) nucleation", "Evaporation of solvent", "Dissolution of large crystals"], c: 1, e: "Crystal–impeller and crystal–crystal collisions shed fragments that act as nuclei. Low supersaturation suppresses the primary routes." },
      { q: "For a fixed feed, the crystal yield will be lower when:", a: ["The final temperature is lower", "The solubility at the final temperature is higher", "More water is evaporated", "The solution is more concentrated"], c: 1, e: "A higher final solubility means the mother liquor retains more solute, leaving less to crystallise out." },
      { q: "Evaporating some water during cooling crystallisation:", a: ["Reduces the yield", "Has no effect on the yield", "Increases the yield", "Only affects crystal shape"], c: 2, e: "Removing solvent removes the medium that would otherwise hold solute in the saturated mother liquor, so more solute must appear as crystals." },
      { q: "When crystals form as a hydrate, the material balance must account for the fact that:", a: ["The hydrate is more soluble than the anhydrous salt", "Water of crystallisation leaves with the crystals", "The crystals contain no solute", "Solubility becomes independent of temperature"], c: 1, e: "Water leaving in the lattice reduces the mother liquor water, which changes both the solute and water balances — hence the factor R = MW hydrate / MW anhydrous." },
      { q: "For an MSMPR crystalliser, a plot of ln n against crystal size L gives a straight line whose slope is:", a: ["−1/(Gτ)", "Gτ", "−Gτ", "n⁰"], c: 0, e: "From n = n⁰ exp(−L/Gτ), the slope of ln n vs L is −1/(Gτ), so knowing τ gives the growth rate G." },
      { q: "The nucleation rate in the MSMPR model is obtained from:", a: ["B⁰ = n⁰ G", "B⁰ = G / τ", "B⁰ = n⁰ / τ", "B⁰ = 3.67 Gτ"], c: 0, e: "The nucleation rate is the product of the zero-size population density and the growth rate. Note 3.67 Gτ is the average size L_a, not the nucleation rate." },
    ],
    tool: "crystallization",
    toolTitle: "Crystal yield calculator",
  },
];

const WEIGHTS = { notes: 0.35, tutorials: 0.2, quiz: 0.4, tool: 0.05 };

/* Each unit carries its own colour through the whole interface */
const ACCENT = {
  principles:     { a: "#6D4AC4", b: "#EFE9FC", name: "violet" },
  sle:            { a: "#C2410C", b: "#FCEAE0", name: "rust" },
  lle:            { a: "#0F7B8A", b: "#DCF0F3", name: "teal" },
  drying:         { a: "#C08A14", b: "#FBF0D6", name: "amber" },
  evaporation:    { a: "#B01E5F", b: "#FBE4EE", name: "magenta" },
  crystallization:{ a: "#1F7A4C", b: "#DEF2E7", name: "green" },
};

/* Figures rendered inside a given notes section, and the hero figure per unit */
const HERO_FIG = {
  principles: "sepMap", sle: "sleCascade", lle: "lleTri",
  drying: "dryCurve", evaporation: "evapTriple", crystallization: "crystSol",
};
const SECTION_FIGS = {
  "principles.p3": "sepMap",
  "principles.p4": "hierarchy",
  "sle.s2": "sleNxy",
  "sle.s5": "sleCascade",
  "sle.s8": "sleEquip",
  "lle.l2": "lleTri",
  "lle.l5": "lleCascade",
  "lle.l7": "lleEquip",
  "drying.d3": "dryPsych",
  "drying.d5": "dryCurve",
  "drying.d8": "dryEquip",
  "evaporation.e1": "evapSingle",
  "evaporation.e4": "evapTriple",
  "crystallization.c2": "crystSol",
  "crystallization.c6": "crystMsmpr",
  "crystallization.c7": "crystEquip",
};

/* Starter solutions. The facilitator can rewrite any of these in the Facilitator view. */
const DEFAULT_SOLUTIONS = {
  "sle.t1":
    "Solution basis (kg of A + C only; the 75 kg of inert solid B is carried separately).\n\n" +
    "1. Total solution entering: M = L₀ + V₂ = 25 + 100 = 125 kg.\n" +
    "2. Solute entering: 25(0.10) + 100(0) = 2.5 kg oil.\n" +
    "3. Mixing composition: x_AM = 2.5 / 125 = 0.020.\n" +
    "4. Solution retained in the underflow: L₁ = B / N₁ = 75 / 1.5 = 50 kg.\n" +
    "5. Overflow by difference: V₁ = 125 − 50 = 75 kg.\n" +
    "6. The tie line is vertical for an ideal stage, so x₁ = y₁ = 0.020.\n\n" +
    "Answer: V₁ = 75 kg of solution at 2.0 wt% oil. Underflow = 50 kg of solution at 2.0 wt% oil plus 75 kg inert solid, i.e. 125 kg total.\n" +
    "Check: oil out = 75(0.02) + 50(0.02) = 2.5 kg ✓. Recovery in the overflow = 1.5 / 2.5 = 60%.",
  "sle.t2":
    "Constant underflow, so N = 1.85 kg solid/kg solution at every stage and the N vs y line is horizontal.\n\n" +
    "1. Stage 1 must be treated separately, because the entering solid carries little solvent, so L₀ ≠ L₁. Write material and equilibrium balances on stage 1 alone to fix V₁ and L₁.\n" +
    "2. With L constant from stage 2 onwards, V is also constant, so the operating line on x–y coordinates is straight.\n" +
    "3. The equilibrium line is x = y (vertical tie lines), i.e. the 45° diagonal.\n" +
    "4. Step off stages by McCabe–Thiele between the straight operating line and the diagonal, starting from stage 2.\n\n" +
    "Answer: y_AN = 0.111, x_A1 = 0.623, 4.3 stages.\n" +
    "Compare with the variable-underflow answer of about 3.9 stages: assuming constant underflow overestimates the number of stages here, because it ignores the extra liquid retained in the concentrated early stages.",
  "sle.t3":
    "Same method as 12.10-1, but with the solvent reduced by 10%.\n\n" +
    "1. Recompute the overall balance with V_{N+1} = 1179 + 18 = 1197 kg/h instead of the original figure.\n" +
    "2. Locate M on the line joining L₀ and V_{N+1}; M shifts towards L₀ because there is less solvent.\n" +
    "3. Find V₁ and L_N as before, then locate the Δ point at the intersection of L₀V₁ and L_N V_{N+1}.\n" +
    "4. Step off stages.\n\n" +
    "Expect more stages than in 12.10-1. Less solvent moves the operating line closer to the equilibrium line, the driving force at each stage shrinks, and the cascade must be longer to reach the same recovery. This is the same trade-off as minimum solvent in extraction.",
  "sle.t4":
    "Constant underflow washing problem, N = 0.5 kg gangue/kg solution.\n\n" +
    "1. Solid B = 10 000 kg/h throughout, so the retained solution is L = B/N = 10 000/0.5 = 20 000 kg/h at every stage.\n" +
    "2. CuSO₄ recovered = 0.95(1200) = 1140 kg/h; CuSO₄ left in the underflow = 60 kg/h.\n" +
    "3. Exit underflow: L_N = 20 000 kg solution/h with y_AN = 60/20 000 = 0.0030.\n" +
    "4. Exit overflow is 8 wt% CuSO₄, so V₁ = 1140/0.08 = 14 250 kg/h.\n" +
    "5. Overall balance gives the wash water entering: V_{N+1} = V₁ + L_N − L₀, with L₀ = 1200 + 400 = 1600 kg solution/h.\n" +
    "6. Straight operating line through (x₁, y₀) and (x_{N+1}, y_N); equilibrium line is the diagonal. Step off, treating stage 1 separately.\n\n" +
    "Answer: 9 stages, L_N = 20 000 kg/h, y_AN = 0.0030, V₁ = 14 250 kg/h.",
  "sle.t5":
    "Variable underflow — the retention data must be plotted as N vs y_A.\n\n" +
    "1. Basis 1000 kg/h fresh livers: oil A = 257 kg/h, inert oil-free solid B = 743 kg/h.\n" +
    "2. Oil recovered = 0.95(257) = 244.2 kg/h; oil left with the solids = 12.8 kg/h.\n" +
    "3. Exit overflow is 70 wt% oil, so V₁ = 244.2/0.70 = 348.8 kg solution/h with x_A1 = 0.700.\n" +
    "4. Feed point: L₀ is pure oil-wet solid with no solvent, so y_A0 = 1.0 and N₀ = 743/257 = 2.89.\n" +
    "5. Locate M on line L₀V_{N+1}, draw L_N M extended to find V₁, then find Δ at the intersection of L₀V₁ and L_N V_{N+1}.\n" +
    "6. Step off, alternating vertical tie lines with lines through Δ, until y_AN is reached.\n\n" +
    "Read L_N and y_AN off the N vs y_A plot at the final stage. Expect a small number of stages because the solvent is pure and the required recovery, though high, is from a favourable equilibrium.",
  "lle.t1":
    "Use the acetic acid (A) – water (B) – isopropyl ether (C) data from Appendix A.3.\n\n" +
    "1. Feed: 400 kg at x_A0 = 0.35, x_B0 = 0.65, x_C0 = 0. Solvent: 400 kg pure IPE.\n" +
    "2. Mixing point: M = 800 kg. x_AM = 400(0.35)/800 = 0.175; x_CM = 400(1.0)/800 = 0.500; x_BM = 0.325.\n" +
    "3. Plot M on the ternary diagram. It falls inside the two-phase envelope, so it splits.\n" +
    "4. Interpolate the tie line through M. Read the raffinate composition x₁ at the water-rich end and the extract composition y₁ at the ether-rich end.\n" +
    "5. Amounts algebraically: L₁ + V₁ = 800 and L₁x_A1 + V₁y_A1 = 800(0.175) = 140 kg acetic acid. Solve the pair simultaneously.\n" +
    "6. Lever arm check: L₁/V₁ = length MV₁ / length ML₁, measured on the tie line. The two methods must agree.\n\n" +
    "Percent removed = (acetic acid in the extract) / 140 × 100. Report the extract and raffinate amounts and all three mass fractions in each.",
  "lle.t2":
    "Cross-flow extraction — each stage is a fresh single-stage problem.\n\n" +
    "(a) One stage with 400 kg water: locate M from 400 kg feed at 24 wt% acetic acid in IPE plus 400 kg water, read the tie line, and compute the acid in the water (extract) layer. Percent recovery = acid in extract / acid in feed.\n\n" +
    "(b) Three stages, 133.3 kg water each:\n" +
    "  · Stage 1 — 400 kg feed + 133.3 kg water. Locate M₁, read the tie line, get extract E₁ and raffinate R₁.\n" +
    "  · Stage 2 — R₁ (the organic phase from stage 1) + 133.3 kg fresh water. Repeat.\n" +
    "  · Stage 3 — R₂ + 133.3 kg fresh water. Repeat.\n" +
    "  · Overall recovery = (acid in E₁ + E₂ + E₃) / acid in the original feed.\n\n" +
    "The point of the comparison: the same total solvent split across three cross-flow stages recovers noticeably more than one stage, because each stage restores the driving force. Countercurrent contact with the same solvent would do better still.",
  "lle.t3":
    "Acetone (A) – water (B) – MIBK (C), data from Appendix A.3.\n\n" +
    "(a) Minimum solvent:\n" +
    "  1. Feed L₀ = 1000 kg/h at x_A0 = 0.235; required raffinate x_AN = 0.025.\n" +
    "  2. At minimum solvent the operating line touches equilibrium — the tie line through the feed, extended, passes through the Δ point.\n" +
    "  3. Extend the tie line through L₀ and the line L_N V_{N+1} until they meet: that intersection is Δ_min.\n" +
    "  4. Draw L₀Δ_min to the phase boundary to locate V₁ at minimum solvent, then use the overall balance V_{N+1,min} = V₁ + L_N − L₀ to get the minimum solvent rate.\n\n" +
    "(b) With V_{N+1} = 1.5 × minimum, recompute M, relocate V₁ and Δ, then step off stages alternating tie lines (equilibrium) and lines through Δ (material balance) until x_AN ≤ 0.025. Report the number of theoretical stages, including the fraction of the last one.",
  "lle.t4":
    "Immiscible-liquid treatment — water and trichloroethane are essentially immiscible over this range.\n\n" +
    "(a) Plot the equilibrium data as y vs x. Draw the operating line through (x₂, y₂) at the raffinate end. Minimum solvent corresponds to the operating line touching the equilibrium curve; with 1.5 times that rate the slope L′/V′ is 1/1.5 of the minimum slope. Step off stages between operating line and equilibrium curve.\n\n" +
    "(b) Analytically, use the Kremser equation with the absorption/stripping factor based on the average slope m of the equilibrium line: N = 5.34 steps.\n\n" +
    "(c) Transfer units: N_OL = 6.21. Tower height = N_OL × H_OL = 6.21 × 0.9 = 5.59 m.\n\n" +
    "Note that N_OL exceeds the number of theoretical steps here because the operating and equilibrium lines are close — the two measures only coincide when both lines are straight and parallel.",
  "lle.t5":
    "(a) and (b) are the same as tutorial 12.5-2 above: M = 800 kg, x_AM = 0.175, x_CM = 0.500. Read the tie line through M for the extract and raffinate compositions, then solve the two simultaneous balances for the amounts.\n\n" +
    "(c) Two cross-flow stages with 200 kg solvent each:\n" +
    "  · Stage 1 — 400 kg feed at 35 wt% acid + 200 kg IPE. M₁ = 600 kg, x_AM1 = 140/600 = 0.2333, x_CM1 = 200/600 = 0.3333. Read the tie line to get R₁ and E₁.\n" +
    "  · Stage 2 — R₁ (the water-rich raffinate from stage 1) + 200 kg fresh IPE. Locate M₂ and read the tie line to get the final raffinate R₂ and extract E₂.\n" +
    "  · Percent removed = (acid in E₁ + acid in E₂) / 140 × 100.\n\n" +
    "Splitting the same 400 kg of solvent across two stages always removes more acid than using it all at once. Explain why in one sentence in your answer: the second contact restores a fresh driving force against a raffinate that has already been partly stripped.",
  "lle.t6":
    "Worked in class on the formative sheets. Marking points: axes and apexes labelled with the correct component, the binodal envelope drawn through all the plotted data, tie lines drawn to the correct conjugate pairs, and the mixing point placed on the straight line joining feed and solvent. A tie line drawn parallel to a neighbouring one instead of interpolated is the most common error.",
  "drying.t1":
    "Both moisture contents are above X_C = 0.18, so the whole operation is in the constant-rate period.\n\n" +
    "1. Area exposed: only the top surface, A = 0.5 × 0.5 = 0.25 m².\n" +
    "2. t = L_S(X₁ − X₂)/(A·R_C) = 7.5(0.48 − 0.25)/(0.25 × 3.0)\n" +
    "3. t = 7.5(0.23)/0.75 = 1.725/0.75\n\n" +
    "Answer: t = 2.30 h.\n\n" +
    "Note that X₁ = 0.55 given in the problem statement is not used — the question asks for the time between 0.48 and 0.25. Read the question, not the data list.",
  "drying.t2":
    "All three parts are qualitative predictions from the constant-rate correlations.\n\n" +
    "(a) For air flowing parallel to the surface, R_C ∝ h ∝ G^0.8. Halving the mass velocity gives R_C2/R_C1 = (0.5)^0.8 = 0.574, so the rate falls to about 57% of its original value.\n\n" +
    "(b) Raising T from 65.6 to 76.7 °C at constant H raises T_w only slightly, so (T − T_w) widens. Read T_w for each condition from the humidity chart at H = 0.010, then take the ratio of (T − T_w) values. R_C rises roughly in that ratio.\n\n" +
    "(c) For convection only, R_C is independent of thickness. The time between fixed moisture contents is directly proportional to the depth, because L_S/A rises with depth while R_C does not:\n" +
    "  t₂/t₁ = 38.1/25.4 = 1.5, so the drying time increases by 50%.",
  "drying.t3":
    "(a) Read T_w = 29.4 °C and T = 60 °C, so T − T_w = 30.6 °C.\n" +
    "  1. Get λ_w at T_w from the steam table.\n" +
    "  2. Get h from the correlation for parallel flow, h = 0.0204 G^0.8, with G computed from the air velocity and the humid volume at 60 °C and the given humidity.\n" +
    "  3. R_C = h(T − T_w)/λ_w, converted to kg H₂O/h·m².\n" +
    "  4. A = 0.61 × 0.61 = 0.3721 m², L_S = 11.34 kg.\n" +
    "  5. t = L_S(0.35 − 0.22)/(A·R_C).\n\n" +
    "(b) R_C is unchanged by depth, and time is proportional to depth:\n" +
    "  t₂ = t₁ × 44.5/25.4 = 1.752 t₁.",
  "drying.t4":
    "The duty spans both periods, since X_C from Fig. 9.5-1b is about 0.20 and X₂ = 0.02.\n\n" +
    "(a) Numerical integration:\n" +
    "  1. Constant-rate portion, X₁ = 0.40 down to X_C: t = L_S(X₁ − X_C)/(A·R_C).\n" +
    "  2. Falling-rate portion: read R at several values of X between X_C and 0.02, tabulate 1/R, and integrate (L_S/A)∫dX/R by Simpson's rule or the trapezoidal rule.\n" +
    "  3. Add the two.\n\n" +
    "(b) Straight falling-rate line through the origin: t_falling = L_S·X_C·ln(X_C/X₂)/(A·R_C).\n\n" +
    "Compare the two answers. The straight-line assumption is a shortcut; state whether it over- or under-predicts for this curve and why, by looking at whether the real curve lies above or below the straight line.",
  "drying.t5":
    "(a) For each weight W: X = (W − 0.190 − 3.765)/3.765. Worked example for t = 0: (4.944 − 0.190 − 3.765)/3.765 = 0.989/3.765 = 0.2627. Tabulate all points and plot X against time.\n\n" +
    "(b) Take slopes dX/dt from tangents to that curve, then R = −(L_S/A)(dX/dt) = −(3.765/0.186)(dX/dt) = −20.24 (dX/dt), in kg H₂O/h·m². Plot R against X.\n\n" +
    "(c) From the R vs X plot, read R_C from the flat portion and X_C from where it breaks away. Then:\n" +
    "  · Constant-rate portion from X = 0.20 to X_C (if X_C < 0.20 this portion is zero).\n" +
    "  · Falling-rate portion from X_C to 0.04 by numerical integration of 1/R.\n" +
    "  · Total time = sum.\n\n" +
    "Expect R_C of order 1.5 kg H₂O/h·m² and X_C of order 0.19–0.20 from this data set; report the values you actually read.",
  "drying.t6":
    "Combined convection, conduction through the pan and radiation from the steam pipes. The surface temperature T_S is no longer the wet-bulb temperature.\n\n" +
    "1. Write the energy balance at the surface: convection from the air + radiation from the pipes + conduction through the metal bottom = latent heat of evaporation.\n" +
    "   (h_c + h_R + h_k)(T − T_S) = λ_S · R_C  in the appropriate form.\n" +
    "2. Get h_c from the parallel-flow correlation with the given velocity.\n" +
    "3. Get h_R from the radiation coefficient using ε = 0.94 and the pipe surface at 104.4 °C.\n" +
    "4. Get h_k from the series resistance of the metal (1.59 mm, k = 43.3) and the solid layer (25.4 mm, k = 1.125). The solid dominates.\n" +
    "5. Assume a value of T_S, evaluate both sides, and iterate until they balance. Start the trial at the wet-bulb temperature and work upwards, since radiation and conduction both raise the surface above T_w.\n" +
    "6. With T_S converged, compute R_C.",
  "evaporation.t1":
    "1. Solute balance: F·x_F = L·x_L → 4535(0.02) = L(0.03) → L = 3023.3 kg/h.\n" +
    "2. Overall balance: V = F − L = 4535 − 3023.3 = 1511.7 kg/h.\n" +
    "3. At 1 atm the solution boils at T₁ = 100 °C (dilute, so no BPR). Steam at 383.2 K = 110 °C.\n" +
    "4. Take λ_V at 100 °C = 2257 kJ/kg and λ_S at 110 °C = 2230 kJ/kg from the steam table.\n" +
    "5. Energy balance: q = F·c_p(T₁ − T_F) + V·λ_V, with T_F = 311 K = 37.8 °C.\n" +
    "   q = 4535(4.10)(100 − 37.8) + 1511.7(2257) = 1 156 700 + 3 411 900 ≈ 4 568 600 kJ/h = 1269 kW.\n" +
    "6. ΔT = 110 − 100 = 10 °C.\n" +
    "7. U = q/(A·ΔT) = 1 269 000 / (69.7 × 10) ≈ 1821 W/m²·K.\n\n" +
    "Answer: V ≈ 1512 kg/h, L ≈ 3023 kg/h, U ≈ 1820 W/m²·K.",
  "evaporation.t2":
    "Same A, U, steam and evaporator pressures, and feed temperature — so ΔT is unchanged at 10 °C and the heat duty is fixed by the equipment, not by the feed rate.\n\n" +
    "1. q = U·A·ΔT is the same as in Q1, about 1269 kW = 4 568 600 kJ/h.\n" +
    "2. Energy balance with the new F = 6804 kg/h: q = F·c_p(T₁ − T_F) + V·λ_V.\n" +
    "   4 568 600 = 6804(4.10)(62.2) + V(2257) → V = (4 568 600 − 1 735 400)/2257 ≈ 1255 kg/h.\n" +
    "3. L = 6804 − 1255 = 5549 kg/h.\n" +
    "4. Solute balance: x_L = F·x_F/L = 6804(0.02)/5549 = 0.0245, i.e. 2.45 wt%.\n\n" +
    "The lesson: pushing more feed through the same evaporator does not concentrate it as far. More of the fixed heat duty goes into sensible heating and less into vaporisation.",
  "evaporation.t3":
    "1. Solids balance on ppm: F(400) = L(800), so L = F/2 and therefore V = F/2 as well.\n" +
    "2. T₁ = 100 °C at 1 atm; steam at 115.6 °C; ΔT = 15.6 °C.\n" +
    "3. q = U·A·ΔT = 2270 × 83.6 × 15.6 = 2 960 400 W = 10 657 400 kJ/h.\n" +
    "4. Energy balance: q = F·c_p(100 − 15.6) + V·λ_V with c_p ≈ 4.19 kJ/kg·K, λ_V = 2257 kJ/kg and V = F/2.\n" +
    "   10 657 400 = F(4.19)(84.4) + 0.5F(2257) = F(353.6 + 1128.5) = 1482.1 F\n" +
    "   F ≈ 7191 kg/h, so V ≈ 3595 kg/h of distilled water.\n\n" +
    "Answer: about 3600 kg/h of distilled water.",
  "evaporation.t4":
    "Both parts are read from the Dühring lines for NaOH solutions.\n\n" +
    "(a) At P = 172.4 kPa, water boils at 115.6 °C. Enter the Dühring chart on the water-boiling-point axis at 115.6 °C, go up to the 30% NaOH line, and read the solution boiling point across — about 125 °C. BPR = 125 − 115.6 ≈ 9.4 °C.\n\n" +
    "(b) At P = 3.45 kPa, water boils at about 26.7 °C. Enter at 26.7 °C, go to the 60% NaOH line, and read across — about 80 °C. BPR ≈ 53 °C.\n\n" +
    "Note how much larger the BPR is for the strong solution. In a multiple-effect train with concentrated caustic, the BPR of every effect must be subtracted before the available ΔT is shared out, and it can consume a large fraction of the total.",
  "evaporation.t5":
    "1. Solute balance: 4536(0.10) = L(0.20) → L = 2268 kg/h, so V = 2268 kg/h.\n" +
    "2. At 51.7 kPa water boils at about 82.2 °C. For 20% NaOH the Dühring chart gives a BPR of about 5 °C, so T₁ ≈ 87.2 °C.\n" +
    "3. ΔT = T_S − T₁ = 110 − 87.2 = 22.8 °C.\n" +
    "4. Take λ_S at 110 °C = 2230 kJ/kg. Because NaOH has a significant heat of solution, use the enthalpy–concentration chart for the feed and product enthalpies rather than a simple c_p, then q = L·h_L + V·H_V − F·h_F.\n" +
    "5. S = q/λ_S.\n" +
    "6. U = q/(A·ΔT) with A = 37.6 m².\n\n" +
    "The marking point here is that you recognised NaOH needs the enthalpy–concentration chart and a BPR correction, not the dilute-solution shortcut used in Q1.",
  "evaporation.t6":
    "1. Solute balance: 9072(0.10) = L(0.50) → L = 1814.4 kg/h, V = 7257.6 kg/h. This is the same for both parts.\n" +
    "2. Steam at 42 kPa gauge = 143.3 kPa abs → T_S = 110 °C, λ_S = 2230 kJ/kg.\n" +
    "3. Vapour space at 20 kPa abs → water boils at 60.1 °C. For 50% NaOH the BPR is large, about 30 °C, so T₁ ≈ 90 °C. ΔT = 110 − 90 = 20 °C.\n" +
    "4. Use the enthalpy–concentration chart for NaOH to get h_F and h_L, and take H_V at the vapour saturation temperature of 60.1 °C, not at T₁.\n" +
    "5. q = L·h_L + V·H_V − F·h_F; S = q/λ_S; economy = V/S; A = q/(U·ΔT).\n\n" +
    "(a) Feed at 15.6 °C and (b) feed at 48.9 °C differ only in h_F. The warmer feed needs less sensible heating, so q falls, S falls, the economy rises and the required area drops. Quantify all four changes — that comparison is the whole point of the question.",
  "evaporation.t7":
    "1. V = 4536 kg/h is given. Solute balance: F(0.05) = L(0.50) and F = L + 4536.\n" +
    "   0.05(L + 4536) = 0.50L → 0.45L = 226.8 → L = 504 kg/h, F = 5040 kg/h.\n" +
    "2. Steam at 101.32 kPa → T_S = 100 °C, λ_S = 2257 kJ/kg.\n" +
    "3. Vapour space at 15.3 kPa → T₁ = 54.5 °C, λ_V ≈ 2372 kJ/kg. BPR is negligible.\n" +
    "4. ΔT = 100 − 54.5 = 45.5 °C.\n" +
    "5. q = F·c_p(T₁ − T_F) + V·λ_V = 5040(4.06)(54.5 − 15.6) + 4536(2372)\n" +
    "     = 795 900 + 10 759 400 ≈ 11 555 300 kJ/h = 3210 kW.\n" +
    "6. S = q/λ_S = 11 555 300/2257 ≈ 5120 kg/h. Economy = 4536/5120 = 0.886.\n" +
    "7. A = q/(U·ΔT) = 3 210 000/(1988 × 45.5) ≈ 35.5 m².\n\n" +
    "Answer: A ≈ 35.5 m², S ≈ 5120 kg/h. Note the economy is below 1 because the feed is cold and much of the steam goes into sensible heat.",
  "evaporation.t8":
    "Trial-and-error, two trials are normally enough.\n\n" +
    "Trial 1\n" +
    "1. Overall solids balance: 22 680(0.10) = L₃(0.50) → L₃ = 4536 kg/h, so total V = 18 144 kg/h.\n" +
    "2. Assume V₁ = V₂ = V₃ = 6048 kg/h; get L₁, L₂ and the solids fraction in each effect.\n" +
    "3. Third effect at 13.4 kPa → water boils at 51.67 °C. BPR₃ = 1.78(0.50) + 6.22(0.50)² = 0.89 + 1.555 = 2.44 °C, so T₃ = 54.11 °C. Compute BPR₁ and BPR₂ the same way from their solids fractions.\n" +
    "4. Available ΔT = T_S − T₃(sat) − ΣBPR = 121.1 − 51.67 − ΣBPR.\n" +
    "5. Distribute it inversely with U: ΔT₁ : ΔT₂ : ΔT₃ = (1/U₁) : (1/U₂) : (1/U₃), using U₁ = 3123, U₂ = 1987, U₃ = 1136.\n" +
    "6. Heat and mass balance each effect with c_p = 4.19 − 2.35x to get the real V and L in each.\n" +
    "7. Compute A₁, A₂, A₃ from q = U·A·ΔT and take A_m as the average.\n\n" +
    "Trial 2\n" +
    "8. Re-distribute the ΔT values in proportion to A_i/A_m, repeat steps 6 and 7, and stop when the three areas agree closely.\n\n" +
    "Expect an area of roughly 100 m² per effect, a steam rate near 8000 kg/h and a steam economy close to 2.2. Report your converged values and state the tolerance you accepted.",
  "crystallization.t1":
    "Basis 100 kg of feed solution.\n\n" +
    "1. The feed is 30.6 kg salt per 100 kg water, so in 100 kg of solution: solute S₀ = 100(30.6/130.6) = 23.43 kg and water W₀ = 76.57 kg.\n" +
    "2. Water evaporated: E = 0.10(76.57) = 7.66 kg. Water remaining = 68.91 kg.\n" +
    "3. Ba(NO₃)₂ is anhydrous, so R = 1 and the yield equation reduces to C = S₀ − (s/100)(W₀ − E).\n\n" +
    "(a) At 290 K, s = 8.6 kg/100 kg water:\n" +
    "  C = 23.43 − 0.086(68.91) = 23.43 − 5.93 = 17.50 kg crystals. ✓ (given answer 17.47 kg)\n\n" +
    "(b) At 283 K, s = 7.0 kg/100 kg water:\n" +
    "  C = 23.43 − 0.070(68.91) = 23.43 − 4.82 = 18.61 kg crystals.\n\n" +
    "Cooling a further 7 K gains about 1.1 kg of extra product per 100 kg of feed. That is the economic question a crystalliser designer actually faces: is the extra refrigeration worth it?",
  "crystallization.t2":
    "(a) Saturated solution at 363 K, 35 wt% KCl:\n" +
    "  1. 1000 kg KCl is 35% of the solution, so solution = 1000/0.35 = 2857 kg.\n" +
    "  2. Water required = 2857 − 1000 = 1857 kg. ✓\n" +
    "  3. Cool to 293 K where the solubility is 25.4 wt%. Let C = kg crystals (anhydrous, R = 1).\n" +
    "     Solute balance: 1000 − C = 0.254(2857 − C)\n" +
    "     1000 − C = 725.7 − 0.254C → 274.3 = 0.746C → C = 367.7 kg. ✓ (368 kg)\n\n" +
    "(b) With 5% of the original water evaporated: E = 0.05(1857) = 92.85 kg.\n" +
    "  Remaining solution before crystallisation = 2857 − 92.85 = 2764.2 kg.\n" +
    "  1000 − C = 0.254(2764.2 − C) → 1000 − C = 702.1 − 0.254C\n" +
    "  297.9 = 0.746C → C = 399.3 kg. ✓ (399 kg)\n\n" +
    "Evaporating 93 kg of water gains 32 kg of extra crystals.",
  "crystallization.t3":
    "Hydrate case — the crystals are MgSO₄·7H₂O, so water leaves with the solid.\n\n" +
    "1. Feed 1000 kg at 30 wt%: S₀ = 300 kg anhydrous MgSO₄, W₀ = 700 kg water.\n" +
    "2. Evaporation: E = 0.05(700) = 35 kg. Water available to the mother liquor plus crystals = 665 kg.\n" +
    "3. Convert the solubility to a per-100-kg-water basis: 24.5 wt% in solution means 24.5 kg salt per 75.5 kg water, i.e. s = 32.45 kg/100 kg water.\n" +
    "4. Hydrate ratio R = 246.5/120.4 = 2.047.\n" +
    "5. Apply the yield equation:\n" +
    "   C = R[S₀ − (s/100)(W₀ − E)] / [1 − (s/100)(R − 1)]\n" +
    "   C = 2.047[300 − 0.3245(665)] / [1 − 0.3245(1.047)]\n" +
    "   C = 2.047[300 − 215.8] / [1 − 0.3398]\n" +
    "   C = 2.047(84.2)/0.6602 = 172.4/0.6602\n\n" +
    "Answer: C ≈ 261 kg of MgSO₄·7H₂O crystals.\n\n" +
    "Check: anhydrous in the crystals = 261/2.047 = 127.6 kg; water of crystallisation = 133.4 kg; mother liquor water = 665 − 133.4 = 531.6 kg; mother liquor solute = 300 − 127.6 = 172.4 kg. Ratio = 172.4/531.6 = 32.4 per 100 ✓ matches the solubility.",
  "crystallization.t4":
    "(a) Population density, growth and nucleation rate:\n" +
    "  1. Convert each mesh range to screen openings in mm and take ΔL for each fraction and the mean size L of each fraction.\n" +
    "  2. For each fraction, n = ΔW/(α ρ L³ ΔL), where ΔW is the mass of crystals in that fraction per litre of slurry (mass fraction × 169 g/L), α = 0.98 and ρ = 1.65 g/cm³. Watch the units — convert ρ to g/mm³ or work consistently in mm and litres.\n" +
    "  3. Plot ln n against L. The points should fall on a straight line.\n" +
    "  4. Slope = −1/(Gτ). With τ = 6.57 h, G = −1/(slope × 6.57).\n" +
    "     Result: G = 0.01673 mm/h. ✓\n" +
    "  5. Intercept at L = 0 gives n⁰; nucleation rate B⁰ = n⁰G.\n" +
    "  6. Average size L_a = 3.67 Gτ = 3.67(0.01673)(6.57) = 0.403 mm.\n\n" +
    "(b) Predicted cumulative weight fraction:\n" +
    "  Use the MSMPR distribution with z = L/(Gτ):\n" +
    "  1 − W_f = e^(−z)(1 + z + z²/2 + z³/6)\n" +
    "  At L = 0.589 mm: z = 0.589/(0.01673 × 6.57) = 5.36, giving (1 − W_f) = 0.218 ✓\n\n" +
    "Tabulate predicted against experimental cumulative weight fractions for every screen and comment on the fit. Deviation at the coarse end usually means the crystalliser is not perfectly mixed or that classified product removal is operating.",
};

/* ============================================================
   PROGRESS HELPERS
   ============================================================ */

function blankRecord(name, matric) {
  const units = {};
  UNITS.forEach((u) => {
    units[u.id] = { notes: [], tut: {}, quizBest: 0, quizAttempts: 0, tool: false };
  });
  return { name, matric, units, created: Date.now(), updated: Date.now() };
}

function unitPct(rec, u) {
  const r = (rec.units && rec.units[u.id]) || { notes: [], tut: {}, quizBest: 0, tool: false };
  const notes = u.notes.length ? (r.notes || []).length / u.notes.length : 0;
  const tut = u.tutorials.length
    ? Object.values(r.tut || {}).filter(Boolean).length / u.tutorials.length
    : 0;
  const quiz = r.quizBest || 0;
  const tool = r.tool ? 1 : 0;
  return Math.min(1, notes * WEIGHTS.notes + tut * WEIGHTS.tutorials + quiz * WEIGHTS.quiz + tool * WEIGHTS.tool);
}
function overallPct(rec) {
  return UNITS.reduce((s, u) => s + unitPct(rec, u), 0) / UNITS.length;
}

/* ============================================================
   SIGNATURE: STAGE STAIRCASE
   ============================================================ */

/* ============================================================
   FIGURE LIBRARY — diagrams drawn as SVG so they stay sharp
   ============================================================ */

const C = {
  vio: "#6D4AC4", teal: "#0F7B8A", amb: "#C08A14", rust: "#C2410C",
  grn: "#1F7A4C", mag: "#B01E5F", ink: "#13212B", grey: "#8FA3B0",
  paper: "#FFFFFF", soft: "#EEF3F6",
};

function Arrow({ id, color }) {
  return (
    <defs>
      <marker id={id} viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
        <path d="M0,0 L10,5 L0,10 z" fill={color} />
      </marker>
    </defs>
  );
}
const Bx = ({ x, y, w, h, t, fill, stroke, sub }) => (
  <g>
    <rect x={x} y={y} width={w} height={h} rx="3" fill={fill} stroke={stroke} strokeWidth="1.6" />
    <text x={x + w / 2} y={y + h / 2 + (sub ? -2 : 4)} textAnchor="middle" className="f-box">{t}</text>
    {sub && <text x={x + w / 2} y={y + h / 2 + 12} textAnchor="middle" className="f-sub">{sub}</text>}
  </g>
);

const FIGS = {
  /* ---------- UNIT 1 ---------- */
  sepMap: {
    title: "From mixture to method",
    cap: "The three-step logic behind every selection in this course. Never skip to column three.",
    svg: (
      <svg viewBox="0 0 700 250">
        <Arrow id="a1" color={C.vio} />
        {[
          { y: 30, t: "Solid–solid", p: "Size · magnetism", m: "Sieving · magnetic sep." },
          { y: 82, t: "Solid–liquid", p: "Density · solubility", m: "Filtration · leaching" },
          { y: 134, t: "Liquid–liquid", p: "Immiscibility", m: "Decanting · extraction" },
          { y: 186, t: "Liquid–vapour", p: "Boiling point", m: "Evaporation · drying" },
        ].map((r, i) => (
          <g key={i}>
            <Bx x={16} y={r.y} w={160} h={40} t={r.t} fill="#EFE9FC" stroke={C.vio} />
            <Bx x={248} y={r.y} w={170} h={40} t={r.p} fill={C.soft} stroke={C.grey} />
            <Bx x={490} y={r.y} w={194} h={40} t={r.m} fill="#FBF0D6" stroke={C.amb} />
            <line x1={180} y1={r.y + 20} x2={242} y2={r.y + 20} stroke={C.vio} strokeWidth="1.6" markerEnd="url(#a1)" />
            <line x1={422} y1={r.y + 20} x2={484} y2={r.y + 20} stroke={C.vio} strokeWidth="1.6" markerEnd="url(#a1)" />
          </g>
        ))}
        <text x={96} y={20} textAnchor="middle" className="f-head">1 · Interacting system</text>
        <text x={333} y={20} textAnchor="middle" className="f-head">2 · Property used</text>
        <text x={587} y={20} textAnchor="middle" className="f-head">3 · Method</text>
      </svg>
    ),
  },
  hierarchy: {
    title: "Hierarchy of separation technologies",
    cap: "Start at the top. Only move down when the simpler operation cannot meet the specification — cost and complexity rise with every step.",
    svg: (
      <svg viewBox="0 0 700 260">
        {[
          ["Physical separations", "decantation · filtration · demisting", "#1F7A4C"],
          ["Evaporation", "single effect · multiple effect", "#4A8C3F"],
          ["Distillation", "simple · azeotropic · extractive", "#8C9B22"],
          ["Extraction", "simple · fractional · reactive", "#C08A14"],
          ["Adsorption", "pressure swing · temperature swing", "#C2410C"],
          ["Crystallisation", "melt · solvent", "#B0342F"],
          ["Membranes", "MF · UF · NF · RO", "#8C1F4A"],
        ].map((r, i) => (
          <g key={i}>
            <rect x={30 + i * 8} y={12 + i * 34} width={520 - i * 16} height={28} rx="3" fill={r[2]} opacity="0.14" stroke={r[2]} strokeWidth="1.4" />
            <text x={44 + i * 8} y={30 + i * 34} className="f-box" textAnchor="start" fill={r[2]}>{r[0]}</text>
            <text x={300 + i * 8} y={30 + i * 34} className="f-sub" textAnchor="start">{r[1]}</text>
          </g>
        ))}
        <line x1={600} y1={16} x2={600} y2={248} stroke={C.grey} strokeWidth="1.4" markerEnd="url(#a2)" />
        <Arrow id="a2" color={C.grey} />
        <text x={614} y={100} className="f-sub" transform="rotate(90 614 100)">increasing difficulty and cost</text>
      </svg>
    ),
  },

  /* ---------- UNIT 2 ---------- */
  sleCascade: {
    title: "Countercurrent leaching cascade",
    cap: "Stages numbered in the direction of the solids. Overflow V carries composition x; underflow L carries composition y — the reverse of the extraction convention.",
    svg: (
      <svg viewBox="0 0 700 240">
        <Arrow id="a3" color={C.rust} />
        <Arrow id="a4" color={C.teal} />
        {[0, 1, 2, 3].map((i) => (
          <Bx key={i} x={100 + i * 130} y={88} w={92} h={64} t={i === 3 ? "N" : `${i + 1}`} fill="#FCEAE0" stroke={C.rust} sub="stage" />
        ))}
        {[0, 1, 2].map((i) => (
          <g key={i}>
            <line x1={222 + i * 130} y1={108} x2={196 + i * 130} y2={108} stroke={C.teal} strokeWidth="2" markerEnd="url(#a4)" />
            <line x1={196 + i * 130} y1={134} x2={222 + i * 130} y2={134} stroke={C.rust} strokeWidth="2" markerEnd="url(#a3)" />
          </g>
        ))}
        <line x1={96} y1={108} x2={40} y2={108} stroke={C.teal} strokeWidth="2" markerEnd="url(#a4)" />
        <line x1={660} y1={108} x2={596} y2={108} stroke={C.teal} strokeWidth="2" markerEnd="url(#a4)" />
        <line x1={40} y1={134} x2={96} y2={134} stroke={C.rust} strokeWidth="2" markerEnd="url(#a3)" />
        <line x1={596} y1={134} x2={660} y2={134} stroke={C.rust} strokeWidth="2" markerEnd="url(#a3)" />
        <text x={36} y={98} textAnchor="end" className="f-lab" fill={C.teal}>V₁, x₁</text>
        <text x={36} y={128} textAnchor="end" className="f-sub">exit overflow</text>
        <text x={36} y={152} textAnchor="end" className="f-lab" fill={C.rust}>L₀, y₀, N₀</text>
        <text x={36} y={166} textAnchor="end" className="f-sub">feed solids + B</text>
        <text x={664} y={98} className="f-lab" fill={C.teal}>V_N+1, x_N+1</text>
        <text x={664} y={128} className="f-sub">fresh solvent</text>
        <text x={664} y={152} className="f-lab" fill={C.rust}>L_N, y_N, N_N</text>
        <text x={664} y={166} className="f-sub">leached solids</text>
        <text x={350} y={44} textAnchor="middle" className="f-head" fill={C.teal}>◀ overflow V — solution only, N = 0</text>
        <text x={350} y={210} textAnchor="middle" className="f-head" fill={C.rust}>underflow L — slurry, inert B constant ▶</text>
      </svg>
    ),
  },
  sleNxy: {
    title: "N against composition — the leaching equilibrium diagram",
    cap: "Underflow data plot as N vs y_A. The overflow lies on the axis at N = 0. For an ideal stage the tie line is vertical, so x = y.",
    svg: (
      <svg viewBox="0 0 700 300">
        <Arrow id="a5" color={C.grey} />
        <line x1={90} y1={250} x2={620} y2={250} stroke={C.ink} strokeWidth="1.6" />
        <line x1={90} y1={250} x2={90} y2={40} stroke={C.ink} strokeWidth="1.6" />
        <text x={355} y={282} textAnchor="middle" className="f-lab">composition of solute,  x_A  or  y_A</text>
        <text x={30} y={145} className="f-lab" transform="rotate(-90 30 145)">N = kg B / kg solution</text>
        <path d="M110,150 C 220,120 360,116 500,150 L 560,178" fill="none" stroke={C.rust} strokeWidth="2.6" />
        <text x={300} y={108} textAnchor="middle" className="f-lab" fill={C.rust}>underflow: N vs y_A (variable underflow)</text>
        <path d="M110,196 L 560,196" fill="none" stroke={C.amb} strokeWidth="2.2" strokeDasharray="7 4" />
        <text x={585} y={200} className="f-sub" fill={C.amb}>constant underflow</text>
        <line x1={90} y1={250} x2={600} y2={250} stroke={C.teal} strokeWidth="3.4" />
        <text x={330} y={266} textAnchor="middle" className="f-sub" fill={C.teal}>overflow: N = 0, no solid present</text>
        <line x1={330} y1={126} x2={330} y2={250} stroke={C.ink} strokeWidth="1.6" strokeDasharray="4 3" />
        <circle cx={330} cy={126} r="5.5" fill={C.rust} />
        <circle cx={330} cy={250} r="5.5" fill={C.teal} />
        <text x={342} y={120} className="f-lab">L (underflow)</text>
        <text x={342} y={244} className="f-lab">V (overflow)</text>
        <text x={342} y={190} className="f-sub">vertical tie line ⇒ x = y</text>
        <circle cx={196} cy={72} r="6" fill={C.mag} />
        <text x={208} y={68} className="f-lab" fill={C.mag}>Δ operating point</text>
        <text x={208} y={84} className="f-sub">intersection of L₀V₁ and L_N V_N+1</text>
      </svg>
    ),
  },
  sleEquip: {
    title: "Leaching equipment",
    cap: "Left: fixed-bed percolation tank, the simplest batch contactor. Right: a Rotocel-type continuous countercurrent extractor, where cells rotate past fixed solvent sprays.",
    svg: (
      <svg viewBox="0 0 700 250">
        <Arrow id="a6" color={C.rust} />
        <text x={150} y={22} textAnchor="middle" className="f-head">Percolation tank (batch)</text>
        <rect x={60} y={46} width={180} height={150} rx="4" fill={C.soft} stroke={C.ink} strokeWidth="2" />
        {[0, 1, 2, 3, 4, 5].map((i) => (
          <g key={i}>
            {[0, 1, 2, 3, 4, 5, 6].map((j) => (
              <circle key={j} cx={76 + j * 25 + (i % 2) * 8} cy={78 + i * 20} r="6" fill="#D9C6A8" stroke="#A98C60" strokeWidth="1" />
            ))}
          </g>
        ))}
        <line x1={150} y1={20} x2={150} y2={44} stroke={C.rust} strokeWidth="2" markerEnd="url(#a6)" />
        <text x={158} y={40} className="f-sub">solvent in</text>
        <line x1={60} y1={186} x2={240} y2={186} stroke={C.rust} strokeWidth="1.4" strokeDasharray="3 3" />
        <line x1={150} y1={196} x2={150} y2={228} stroke={C.rust} strokeWidth="2" markerEnd="url(#a6)" />
        <text x={158} y={222} className="f-sub">strong liquor out</text>
        <text x={150} y={62} textAnchor="middle" className="f-sub">bed of solid B + solute A</text>

        <text x={500} y={22} textAnchor="middle" className="f-head">Rotocel extractor (continuous)</text>
        <circle cx={500} cy={128} r="84" fill={C.paper} stroke={C.ink} strokeWidth="2" />
        <circle cx={500} cy={128} r="26" fill={C.soft} stroke={C.ink} strokeWidth="1.6" />
        {[0, 1, 2, 3, 4, 5, 6, 7].map((i) => {
          const a = (i * Math.PI) / 4;
          return <line key={i} x1={500 + 26 * Math.cos(a)} y1={128 + 26 * Math.sin(a)} x2={500 + 84 * Math.cos(a)} y2={128 + 84 * Math.sin(a)} stroke={C.ink} strokeWidth="1.4" />;
        })}
        {[0, 1, 2, 3, 4, 5, 6, 7].map((i) => {
          const a = (i * Math.PI) / 4 + Math.PI / 8;
          return <circle key={i} cx={500 + 56 * Math.cos(a)} cy={128 + 56 * Math.sin(a)} r="13" fill="#FCEAE0" stroke={C.rust} strokeWidth="1.3" />;
        })}
        {[0, 1, 2, 3].map((i) => (
          <line key={i} x1={430 + i * 46} y1={30} x2={430 + i * 46} y2={54} stroke={C.rust} strokeWidth="1.8" markerEnd="url(#a6)" />
        ))}
        <text x={500} y={228} textAnchor="middle" className="f-sub">cells rotate past fixed solvent sprays; liquor cascades backwards</text>
      </svg>
    ),
  },

  /* ---------- UNIT 3 ---------- */
  lleTri: {
    title: "Ternary diagram with tie lines and the plait point",
    cap: "A mixture at M splits into extract E and raffinate R at the ends of the tie line through M. The lever rule gives the amounts: R/E = ME/MR.",
    svg: (
      <svg viewBox="0 0 700 330">
        <polygon points="350,30 640,290 60,290" fill={C.paper} stroke={C.ink} strokeWidth="2" />
        <path d="M120,290 C 150,180 260,112 350,108 C 452,112 556,186 580,290" fill="#DCF0F3" stroke={C.teal} strokeWidth="2.6" />
        {[
          [163, 236, 505, 250], [196, 200, 470, 214], [232, 168, 436, 182], [272, 140, 400, 152],
        ].map((t, i) => (
          <g key={i}>
            <line x1={t[0]} y1={t[1]} x2={t[2]} y2={t[3]} stroke={C.grey} strokeWidth="1.3" strokeDasharray="4 3" />
            <circle cx={t[0]} cy={t[1]} r="3.4" fill={C.grey} />
            <circle cx={t[2]} cy={t[3]} r="3.4" fill={C.grey} />
          </g>
        ))}
        <line x1={196} y1={200} x2={470} y2={214} stroke={C.mag} strokeWidth="2.4" />
        <circle cx={196} cy={200} r="7" fill={C.mag} />
        <circle cx={470} cy={214} r="7" fill={C.amb} />
        <circle cx={330} cy={207} r="7.5" fill={C.ink} />
        <circle cx={350} cy={108} r="7.5" fill={C.rust} />
        <text x={182} y={192} textAnchor="end" className="f-lab" fill={C.mag}>R  raffinate</text>
        <text x={484} y={210} className="f-lab" fill={C.amb}>E  extract</text>
        <text x={330} y={230} textAnchor="middle" className="f-lab">M</text>
        <text x={350} y={98} textAnchor="middle" className="f-lab" fill={C.rust}>P  plait point</text>
        <text x={350} y={22} textAnchor="middle" className="f-head">A — solute</text>
        <text x={48} y={306} textAnchor="middle" className="f-head">B — carrier</text>
        <text x={652} y={306} textAnchor="middle" className="f-head">C — solvent</text>
        <text x={350} y={266} textAnchor="middle" className="f-sub">two-phase region — any mixture here splits</text>
        <text x={350} y={62} textAnchor="middle" className="f-sub">single phase</text>
      </svg>
    ),
  },
  lleCascade: {
    title: "Countercurrent extraction cascade",
    cap: "Feed enters one end, solvent the other. Lines through the Δ point are material balances; tie lines are equilibrium stages. The construction alternates strictly between the two.",
    svg: (
      <svg viewBox="0 0 700 220">
        <Arrow id="a7" color={C.teal} />
        <Arrow id="a8" color={C.amb} />
        {[0, 1, 2, 3].map((i) => (
          <Bx key={i} x={104 + i * 128} y={80} w={90} h={62} t={i === 3 ? "N" : `${i + 1}`} fill="#DCF0F3" stroke={C.teal} sub="stage" />
        ))}
        {[0, 1, 2].map((i) => (
          <g key={i}>
            <line x1={194 + i * 128} y1={98} x2={228 + i * 128} y2={98} stroke={C.teal} strokeWidth="2" markerEnd="url(#a7)" />
            <line x1={228 + i * 128} y1={126} x2={194 + i * 128} y2={126} stroke={C.amb} strokeWidth="2" markerEnd="url(#a8)" />
          </g>
        ))}
        <line x1={44} y1={98} x2={100} y2={98} stroke={C.teal} strokeWidth="2" markerEnd="url(#a7)" />
        <line x1={594} y1={98} x2={656} y2={98} stroke={C.teal} strokeWidth="2" markerEnd="url(#a7)" />
        <line x1={656} y1={126} x2={594} y2={126} stroke={C.amb} strokeWidth="2" markerEnd="url(#a8)" />
        <line x1={100} y1={126} x2={44} y2={126} stroke={C.amb} strokeWidth="2" markerEnd="url(#a8)" />
        <text x={40} y={90} textAnchor="end" className="f-lab" fill={C.teal}>L₀ feed</text>
        <text x={40} y={122} textAnchor="end" className="f-lab" fill={C.amb}>V₁ extract</text>
        <text x={660} y={90} className="f-lab" fill={C.teal}>L_N raffinate</text>
        <text x={660} y={122} className="f-lab" fill={C.amb}>V_N+1 solvent</text>
        <text x={350} y={44} textAnchor="middle" className="f-head" fill={C.teal}>raffinate phase L ▶ loses solute stage by stage</text>
        <text x={350} y={186} textAnchor="middle" className="f-head" fill={C.amb}>◀ extract phase V picks it up</text>
      </svg>
    ),
  },
  lleEquip: {
    title: "Extraction equipment",
    cap: "Mixer–settler stages give 75–100% efficiency but need floor space. Agitated columns — Scheibel, Karr, RDC — stack many stages into one shell.",
    svg: (
      <svg viewBox="0 0 700 260">
        <Arrow id="a9" color={C.teal} />
        <text x={175} y={22} textAnchor="middle" className="f-head">Mixer–settler stage</text>
        <rect x={60} y={44} width={96} height={96} rx="4" fill="#DCF0F3" stroke={C.teal} strokeWidth="2" />
        <line x1={108} y1={44} x2={108} y2={104} stroke={C.ink} strokeWidth="2.4" />
        <ellipse cx={108} cy={106} rx="26" ry="6" fill="none" stroke={C.ink} strokeWidth="2.4" />
        <line x1={84} y1={100} x2={132} y2={112} stroke={C.ink} strokeWidth="2" />
        <text x={108} y={158} textAnchor="middle" className="f-sub">mixer</text>
        <rect x={186} y={64} width={130} height={76} rx="4" fill={C.paper} stroke={C.teal} strokeWidth="2" />
        <rect x={186} y={64} width={130} height={34} fill="#FBF0D6" />
        <rect x={186} y={98} width={130} height={42} fill="#DCF0F3" />
        <line x1={186} y1={98} x2={316} y2={98} stroke={C.ink} strokeWidth="1.6" strokeDasharray="4 3" />
        <text x={251} y={84} textAnchor="middle" className="f-sub">extract (light)</text>
        <text x={251} y={124} textAnchor="middle" className="f-sub">raffinate (heavy)</text>
        <text x={251} y={158} textAnchor="middle" className="f-sub">settler</text>
        <line x1={158} y1={92} x2={182} y2={92} stroke={C.teal} strokeWidth="2" markerEnd="url(#a9)" />

        <text x={520} y={22} textAnchor="middle" className="f-head">Agitated column</text>
        <rect x={470} y={38} width={100} height={196} rx="6" fill={C.paper} stroke={C.ink} strokeWidth="2" />
        <line x1={520} y1={30} x2={520} y2={222} stroke={C.ink} strokeWidth="3" />
        {[0, 1, 2, 3, 4].map((i) => (
          <g key={i}>
            <line x1={472} y1={68 + i * 36} x2={568} y2={68 + i * 36} stroke={C.grey} strokeWidth="1.6" />
            <line x1={498} y1={86 + i * 36} x2={542} y2={86 + i * 36} stroke={C.teal} strokeWidth="4" />
          </g>
        ))}
        {[0, 1, 2, 3, 4, 5].map((i) => (
          <circle key={i} cx={492 + (i % 3) * 18} cy={58 + i * 28} r="4" fill={C.amb} opacity="0.85" />
        ))}
        <text x={596} y={104} className="f-sub">turbine or</text>
        <text x={596} y={118} className="f-sub">reciprocating</text>
        <text x={596} y={132} className="f-sub">plates</text>
        <text x={520} y={252} textAnchor="middle" className="f-sub">many stages in one shell</text>
      </svg>
    ),
  },

  /* ---------- UNIT 4 ---------- */
  dryCurve: {
    title: "The rate-of-drying curve",
    cap: "Left: free moisture against time. Right: the same run replotted as rate against free moisture. The break at X_C separates the constant-rate and falling-rate periods.",
    svg: (
      <svg viewBox="0 0 700 280">
        <line x1={62} y1={224} x2={310} y2={224} stroke={C.ink} strokeWidth="1.6" />
        <line x1={62} y1={224} x2={62} y2={40} stroke={C.ink} strokeWidth="1.6" />
        <path d="M62,56 L 190,150 C 236,184 268,206 302,214" fill="none" stroke={C.amb} strokeWidth="3" />
        <line x1={190} y1={150} x2={190} y2={224} stroke={C.grey} strokeWidth="1.2" strokeDasharray="4 3" />
        <text x={190} y={240} textAnchor="middle" className="f-sub">t at X_C</text>
        <text x={186} y={266} textAnchor="middle" className="f-lab">time, t</text>
        <text x={26} y={140} className="f-lab" transform="rotate(-90 26 140)">free moisture X</text>
        <text x={110} y={92} className="f-sub" fill={C.amb}>constant slope</text>

        <line x1={410} y1={224} x2={664} y2={224} stroke={C.ink} strokeWidth="1.6" />
        <line x1={410} y1={224} x2={410} y2={40} stroke={C.ink} strokeWidth="1.6" />
        <line x1={508} y1={72} x2={648} y2={72} stroke={C.teal} strokeWidth="3.4" />
        <path d="M410,224 C 448,150 480,96 508,72" fill="none" stroke={C.mag} strokeWidth="3.4" />
        <line x1={508} y1={72} x2={508} y2={224} stroke={C.grey} strokeWidth="1.2" strokeDasharray="4 3" />
        <line x1={410} y1={72} x2={508} y2={72} stroke={C.grey} strokeWidth="1.2" strokeDasharray="4 3" />
        <circle cx={508} cy={72} r="6" fill={C.ink} />
        <text x={508} y={240} textAnchor="middle" className="f-lab">X_C</text>
        <text x={398} y={76} textAnchor="end" className="f-lab">R_C</text>
        <text x={578} y={58} textAnchor="middle" className="f-sub" fill={C.teal}>constant rate — surface at T_w</text>
        <text x={452} y={168} textAnchor="middle" className="f-sub" fill={C.mag}>falling</text>
        <text x={452} y={182} textAnchor="middle" className="f-sub" fill={C.mag}>rate</text>
        <text x={536} y={266} textAnchor="middle" className="f-lab">free moisture X</text>
        <text x={378} y={140} className="f-lab" transform="rotate(-90 378 140)">rate R</text>
      </svg>
    ),
  },
  dryPsych: {
    title: "The humidity chart, schematically",
    cap: "Fix any two of dry bulb, wet bulb, dew point, humidity and percentage humidity, and the chart gives you the other three.",
    svg: (
      <svg viewBox="0 0 700 290">
        <line x1={80} y1={236} x2={640} y2={236} stroke={C.ink} strokeWidth="1.6" />
        <line x1={80} y1={236} x2={80} y2={36} stroke={C.ink} strokeWidth="1.6" />
        <path d="M80,224 C 240,214 400,168 540,52" fill="none" stroke={C.teal} strokeWidth="3.2" />
        <text x={470} y={70} className="f-lab" fill={C.teal}>100% saturation</text>
        {[0.75, 0.5, 0.25].map((f, i) => (
          <g key={i}>
            <path d={`M80,${236 - (236 - 224) * f} C 240,${236 - (236 - 214) * f} 400,${236 - (236 - 168) * f} 560,${236 - (236 - 44) * f}`} fill="none" stroke={C.grey} strokeWidth="1.3" />
            <text x={566} y={236 - (236 - 44) * f + 4} className="f-sub">{Math.round(f * 100)}%</text>
          </g>
        ))}
        <line x1={80} y1={150} x2={430} y2={150} stroke={C.mag} strokeWidth="1.8" strokeDasharray="5 4" />
        <line x1={430} y1={150} x2={430} y2={236} stroke={C.mag} strokeWidth="1.8" strokeDasharray="5 4" />
        <circle cx={430} cy={150} r="6" fill={C.mag} />
        <circle cx={286} cy={150} r="6" fill={C.amb} />
        <line x1={286} y1={150} x2={286} y2={236} stroke={C.amb} strokeWidth="1.6" strokeDasharray="5 4" />
        <text x={442} y={144} className="f-lab" fill={C.mag}>air condition</text>
        <text x={430} y={254} textAnchor="middle" className="f-sub">dry bulb T</text>
        <text x={286} y={254} textAnchor="middle" className="f-sub" fill={C.amb}>dew point</text>
        <text x={70} y={154} textAnchor="end" className="f-lab">H</text>
        <text x={360} y={274} textAnchor="middle" className="f-lab">temperature →</text>
        <text x={40} y={140} className="f-lab" transform="rotate(-90 40 140)">humidity H</text>
        <line x1={430} y1={150} x2={344} y2={190} stroke={C.rust} strokeWidth="2" />
        <text x={352} y={206} className="f-sub" fill={C.rust}>adiabatic saturation line → T_w</text>
      </svg>
    ),
  },
  dryEquip: {
    title: "Three ways to dry",
    cap: "Tray dryers for batch work on trays. Drum dryers for slurries — the drum evaporates and dries at once. Spray dryers for solutions, giving light porous particles.",
    svg: (
      <svg viewBox="0 0 700 250">
        <Arrow id="a10" color={C.amb} />
        <text x={110} y={22} textAnchor="middle" className="f-head">Tray dryer</text>
        <rect x={38} y={40} width={144} height={150} rx="4" fill={C.paper} stroke={C.ink} strokeWidth="2" />
        {[0, 1, 2, 3].map((i) => (
          <g key={i}>
            <rect x={56} y={60 + i * 32} width={108} height={12} fill="#FBF0D6" stroke={C.amb} strokeWidth="1.4" />
            <line x1={186} y1={66 + i * 32} x2={206} y2={66 + i * 32} stroke={C.amb} strokeWidth="1.6" markerEnd="url(#a10)" />
          </g>
        ))}
        <line x1={16} y1={110} x2={34} y2={110} stroke={C.amb} strokeWidth="2" markerEnd="url(#a10)" />
        <text x={110} y={212} textAnchor="middle" className="f-sub">hot air over static trays</text>

        <text x={350} y={22} textAnchor="middle" className="f-head">Drum dryer</text>
        <circle cx={350} cy={110} r="58" fill={C.soft} stroke={C.ink} strokeWidth="2" />
        <circle cx={350} cy={110} r="30" fill={C.paper} stroke={C.grey} strokeWidth="1.4" />
        <path d="M300,138 A 58,58 0 0 0 400,138" fill="none" stroke={C.amb} strokeWidth="6" />
        <rect x={318} y={182} width={64} height={16} rx="3" fill="#FBF0D6" stroke={C.amb} strokeWidth="1.4" />
        <text x={350} y={212} textAnchor="middle" className="f-sub">slurry trough</text>
        <line x1={410} y1={92} x2={438} y2={78} stroke={C.ink} strokeWidth="2.4" />
        <text x={444} y={76} className="f-sub">knife</text>

        <text x={578} y={22} textAnchor="middle" className="f-head">Spray dryer</text>
        <path d="M520,40 L 636,40 L 636,150 L 596,196 L 560,196 L 520,150 Z" fill={C.paper} stroke={C.ink} strokeWidth="2" />
        <circle cx={578} cy={56} r="7" fill={C.teal} />
        {[0, 1, 2, 3, 4, 5, 6, 7, 8].map((i) => (
          <circle key={i} cx={548 + (i % 4) * 20 + (i > 3 ? 8 : 0)} cy={82 + Math.floor(i / 3) * 26} r="3.2" fill={C.amb} />
        ))}
        <line x1={578} y1={196} x2={578} y2={222} stroke={C.amb} strokeWidth="2" markerEnd="url(#a10)" />
        <text x={578} y={238} textAnchor="middle" className="f-sub">dry powder</text>
      </svg>
    ),
  },

  /* ---------- UNIT 5 ---------- */
  evapSingle: {
    title: "Single-effect evaporator",
    cap: "Steam condenses in the tubes, the solution boils outside them. The latent heat of the vapour V leaves the system — which is exactly what a multiple effect recovers.",
    svg: (
      <svg viewBox="0 0 700 270">
        <Arrow id="a11" color={C.mag} />
        <path d="M250,50 L 450,50 L 450,180 Q 450,220 350,220 Q 250,220 250,180 Z" fill={C.paper} stroke={C.ink} strokeWidth="2.4" />
        <rect x={272} y={120} width={156} height={54} rx="3" fill="#FBE4EE" stroke={C.mag} strokeWidth="1.8" />
        {[0, 1, 2, 3, 4, 5].map((i) => (
          <line key={i} x1={286 + i * 26} y1={120} x2={286 + i * 26} y2={174} stroke={C.mag} strokeWidth="2" />
        ))}
        <text x={350} y={196} textAnchor="middle" className="f-sub">heating element</text>
        {[0, 1, 2, 3, 4].map((i) => (
          <circle key={i} cx={292 + i * 32} cy={96} r="5" fill={C.grey} opacity="0.7" />
        ))}
        <line x1={350} y1={48} x2={350} y2={16} stroke={C.mag} strokeWidth="2.4" markerEnd="url(#a11)" />
        <text x={358} y={26} className="f-lab" fill={C.mag}>V — vapour, λ_V lost</text>
        <line x1={180} y1={80} x2={248} y2={80} stroke={C.teal} strokeWidth="2.4" markerEnd="url(#a11)" />
        <text x={176} y={76} textAnchor="end" className="f-lab" fill={C.teal}>F, x_F, T_F</text>
        <text x={176} y={92} textAnchor="end" className="f-sub">feed</text>
        <line x1={176} y1={146} x2={268} y2={146} stroke={C.rust} strokeWidth="2.4" markerEnd="url(#a11)" />
        <text x={172} y={142} textAnchor="end" className="f-lab" fill={C.rust}>S, T_S</text>
        <text x={172} y={158} textAnchor="end" className="f-sub">steam</text>
        <line x1={432} y1={162} x2={520} y2={162} stroke={C.rust} strokeWidth="2.4" markerEnd="url(#a11)" />
        <text x={528} y={166} className="f-sub">condensate</text>
        <line x1={350} y1={222} x2={350} y2={252} stroke={C.teal} strokeWidth="2.4" markerEnd="url(#a11)" />
        <text x={360} y={248} className="f-lab" fill={C.teal}>L, x_L — thick liquor</text>
        <text x={560} y={60} className="f-lab">q = U A (T_S − T₁)</text>
        <text x={560} y={82} className="f-sub">F = L + V</text>
        <text x={560} y={100} className="f-sub">F x_F = L x_L</text>
        <text x={560} y={118} className="f-sub">economy = V / S</text>
      </svg>
    ),
  },
  evapTriple: {
    title: "Forward feed and backward feed",
    cap: "Forward feed flows with the vapour and needs no pumps, but the most concentrated liquor sits in the coldest effect. Backward feed reverses both.",
    svg: (
      <svg viewBox="0 0 700 300">
        <Arrow id="a12" color={C.mag} />
        <Arrow id="a13" color={C.teal} />
        <text x={40} y={30} className="f-head" fill={C.mag}>Forward feed</text>
        {[0, 1, 2].map((i) => (
          <g key={i}>
            <rect x={110 + i * 180} y={48} width={110} height={72} rx="4" fill="#FBE4EE" stroke={C.mag} strokeWidth="1.8" />
            <text x={165 + i * 180} y={80} textAnchor="middle" className="f-box">Effect {i + 1}</text>
            <text x={165 + i * 180} y={98} textAnchor="middle" className="f-sub">{["P₁ high", "P₂", "P₃ vacuum"][i]}</text>
          </g>
        ))}
        {[0, 1].map((i) => (
          <g key={i}>
            <path d={`M220,${60 + i * 0} ${""}`} />
            <line x1={220 + i * 180} y1={62} x2={288 + i * 180} y2={62} stroke={C.mag} strokeWidth="2" markerEnd="url(#a12)" />
            <line x1={220 + i * 180} y1={104} x2={288 + i * 180} y2={104} stroke={C.teal} strokeWidth="2" markerEnd="url(#a13)" />
          </g>
        ))}
        <line x1={50} y1={62} x2={106} y2={62} stroke={C.rust} strokeWidth="2" markerEnd="url(#a12)" />
        <text x={46} y={58} textAnchor="end" className="f-sub">steam</text>
        <line x1={50} y1={104} x2={106} y2={104} stroke={C.teal} strokeWidth="2" markerEnd="url(#a13)" />
        <text x={46} y={108} textAnchor="end" className="f-sub">feed</text>
        <line x1={470} y1={104} x2={540} y2={104} stroke={C.teal} strokeWidth="2" markerEnd="url(#a13)" />
        <text x={548} y={108} className="f-sub">product</text>
        <text x={253} y={54} textAnchor="middle" className="f-sub" fill={C.mag}>vapour</text>
        <text x={253} y={122} textAnchor="middle" className="f-sub" fill={C.teal}>liquor</text>

        <text x={40} y={190} className="f-head" fill={C.teal}>Backward feed</text>
        {[0, 1, 2].map((i) => (
          <g key={i}>
            <rect x={110 + i * 180} y={208} width={110} height={72} rx="4" fill="#DCF0F3" stroke={C.teal} strokeWidth="1.8" />
            <text x={165 + i * 180} y={240} textAnchor="middle" className="f-box">Effect {i + 1}</text>
            <text x={165 + i * 180} y={258} textAnchor="middle" className="f-sub">{["P₁ high", "P₂", "P₃ vacuum"][i]}</text>
          </g>
        ))}
        {[0, 1].map((i) => (
          <g key={i}>
            <line x1={220 + i * 180} y1={222} x2={288 + i * 180} y2={222} stroke={C.mag} strokeWidth="2" markerEnd="url(#a12)" />
            <line x1={288 + i * 180} y1={266} x2={220 + i * 180} y2={266} stroke={C.teal} strokeWidth="2" markerEnd="url(#a13)" />
            <circle cx={254 + i * 180} cy={266} r="8" fill={C.paper} stroke={C.teal} strokeWidth="1.8" />
            <text x={254 + i * 180} y={270} textAnchor="middle" className="f-sub">P</text>
          </g>
        ))}
        <line x1={50} y1={222} x2={106} y2={222} stroke={C.rust} strokeWidth="2" markerEnd="url(#a12)" />
        <text x={46} y={218} textAnchor="end" className="f-sub">steam</text>
        <line x1={540} y1={266} x2={472} y2={266} stroke={C.teal} strokeWidth="2" markerEnd="url(#a13)" />
        <text x={548} y={270} className="f-sub">feed</text>
        <line x1={106} y1={266} x2={50} y2={266} stroke={C.teal} strokeWidth="2" markerEnd="url(#a13)" />
        <text x={46} y={284} textAnchor="end" className="f-sub">product</text>
        <text x={254} y={292} textAnchor="middle" className="f-sub">pumps needed: flow is low → high pressure</text>
      </svg>
    ),
  },

  /* ---------- UNIT 6 ---------- */
  crystSol: {
    title: "Solubility curve and the metastable zone",
    cap: "Cooling moves a solution left. Below the solubility curve nothing happens; in the metastable zone existing crystals grow; in the labile zone new nuclei appear spontaneously.",
    svg: (
      <svg viewBox="0 0 700 300">
        <Arrow id="a14" color={C.grn} />
        <line x1={90} y1={248} x2={640} y2={248} stroke={C.ink} strokeWidth="1.6" />
        <line x1={90} y1={248} x2={90} y2={36} stroke={C.ink} strokeWidth="1.6" />
        <path d="M110,232 C 250,214 400,160 620,54" fill="none" stroke={C.grn} strokeWidth="3.2" />
        <path d="M110,190 C 250,170 400,112 596,36" fill="none" stroke={C.mag} strokeWidth="2.4" strokeDasharray="7 4" />
        <path d="M110,232 C 250,214 400,160 620,54 L 620,248 L 110,248 Z" fill={C.grn} opacity="0.07" />
        <path d="M110,190 C 250,170 400,112 596,36 L 620,54 C 400,160 250,214 110,232 Z" fill={C.amb} opacity="0.13" />
        <text x={430} y={214} className="f-lab" fill={C.grn}>undersaturated — nothing happens</text>
        <text x={300} y={146} className="f-lab" fill={C.amb}>metastable zone — growth only</text>
        <text x={230} y={80} className="f-lab" fill={C.mag}>labile zone — spontaneous nucleation</text>
        <line x1={520} y1={100} x2={330} y2={100} stroke={C.ink} strokeWidth="2.2" markerEnd="url(#a14)" />
        <circle cx={520} cy={100} r="6" fill={C.ink} />
        <text x={528} y={96} className="f-sub">hot feed</text>
        <text x={420} y={92} textAnchor="middle" className="f-sub">cooling at constant concentration</text>
        <text x={360} y={280} textAnchor="middle" className="f-lab">temperature →</text>
        <text x={40} y={150} className="f-lab" transform="rotate(-90 40 150)">concentration</text>
      </svg>
    ),
  },
  crystMsmpr: {
    title: "MSMPR population density plot",
    cap: "Plot ln n against crystal size L. A straight line confirms the MSMPR model: the slope gives the growth rate and the intercept gives the nucleation rate.",
    svg: (
      <svg viewBox="0 0 700 280">
        <line x1={110} y1={228} x2={620} y2={228} stroke={C.ink} strokeWidth="1.6" />
        <line x1={110} y1={228} x2={110} y2={40} stroke={C.ink} strokeWidth="1.6" />
        <line x1={110} y1={58} x2={580} y2={210} stroke={C.grn} strokeWidth="3" />
        {[[150, 71], [232, 98], [318, 126], [402, 153], [488, 181], [556, 203]].map((p, i) => (
          <circle key={i} cx={p[0]} cy={p[1]} r="5.5" fill={C.paper} stroke={C.grn} strokeWidth="2.4" />
        ))}
        <circle cx={110} cy={58} r="7" fill={C.mag} />
        <text x={98} y={54} textAnchor="end" className="f-lab" fill={C.mag}>ln n⁰</text>
        <line x1={318} y1={126} x2={450} y2={126} stroke={C.grey} strokeWidth="1.4" strokeDasharray="4 3" />
        <line x1={450} y1={126} x2={450} y2={169} stroke={C.grey} strokeWidth="1.4" strokeDasharray="4 3" />
        <text x={384} y={120} textAnchor="middle" className="f-sub">ΔL</text>
        <text x={462} y={152} className="f-sub">Δ ln n</text>
        <text x={470} y={82} className="f-lab" fill={C.grn}>slope = −1 / (Gτ)</text>
        <text x={470} y={102} className="f-sub">so G = −1 / (slope × τ)</text>
        <text x={365} y={262} textAnchor="middle" className="f-lab">crystal size L (mm)</text>
        <text x={52} y={140} className="f-lab" transform="rotate(-90 52 140)">ln n (population density)</text>
        <text x={140} y={250} className="f-sub">B⁰ = n⁰G          L_a = 3.67 Gτ</text>
      </svg>
    ),
  },
  crystEquip: {
    title: "Draft-tube-baffle vacuum crystalliser",
    cap: "The workhorse for large tonnage. The draft tube circulates magma past the boiling surface; the baffle creates a settling zone where fines are drawn off and dissolved.",
    svg: (
      <svg viewBox="0 0 700 280">
        <Arrow id="a15" color={C.grn} />
        <path d="M230,36 L 470,36 L 470,190 Q 470,244 350,244 Q 230,244 230,190 Z" fill={C.paper} stroke={C.ink} strokeWidth="2.4" />
        <rect x={306} y={92} width={88} height={116} rx="3" fill="#DEF2E7" stroke={C.grn} strokeWidth="2" />
        <text x={350} y={230} textAnchor="middle" className="f-sub">draft tube</text>
        <line x1={350} y1={196} x2={350} y2={120} stroke={C.grn} strokeWidth="2.4" markerEnd="url(#a15)" />
        <path d="M300,110 C 274,140 274,180 300,200" fill="none" stroke={C.grn} strokeWidth="1.8" markerEnd="url(#a15)" />
        <path d="M400,110 C 426,140 426,180 400,200" fill="none" stroke={C.grn} strokeWidth="1.8" markerEnd="url(#a15)" />
        <line x1={350} y1={200} x2={350} y2={222} stroke={C.ink} strokeWidth="3" />
        <ellipse cx={350} cy={212} rx="30" ry="7" fill="none" stroke={C.ink} strokeWidth="2.4" />
        <line x1={262} y1={64} x2={262} y2={168} stroke={C.grey} strokeWidth="2.4" />
        <line x1={438} y1={64} x2={438} y2={168} stroke={C.grey} strokeWidth="2.4" />
        <text x={246} y={186} textAnchor="middle" className="f-sub">baffle</text>
        <line x1={350} y1={34} x2={350} y2={10} stroke={C.mag} strokeWidth="2.4" markerEnd="url(#a15)" />
        <text x={360} y={20} className="f-lab" fill={C.mag}>vapour to vacuum</text>
        <line x1={478} y1={48} x2={520} y2={48} stroke={C.grn} strokeWidth="2" markerEnd="url(#a15)" />
        <text x={528} y={52} className="f-sub">fines removal + dissolving</text>
        <line x1={170} y1={130} x2={226} y2={130} stroke={C.teal} strokeWidth="2.4" markerEnd="url(#a15)" />
        <text x={166} y={126} textAnchor="end" className="f-sub">feed</text>
        <line x1={350} y1={246} x2={350} y2={270} stroke={C.grn} strokeWidth="2.4" markerEnd="url(#a15)" />
        <text x={360} y={266} className="f-sub">product magma</text>
        {[0, 1, 2, 3, 4, 5, 6, 7].map((i) => (
          <rect key={i} x={252 + (i % 4) * 54} y={64 + Math.floor(i / 4) * 96} width="7" height="7" fill={C.grn} opacity="0.6" transform={`rotate(${i * 20} ${255 + (i % 4) * 54} ${67 + Math.floor(i / 4) * 96})`} />
        ))}
        <line x1={230} y1={70} x2={470} y2={70} stroke={C.mag} strokeWidth="1.6" strokeDasharray="5 4" />
        <text x={300} y={62} className="f-sub" fill={C.mag}>boiling surface</text>
      </svg>
    ),
  },
};

function Figure({ id, accent }) {
  const f = FIGS[id];
  if (!f) return null;
  return (
    <figure className="fig" style={{ borderColor: accent }}>
      <figcaption className="fig-top" style={{ background: accent }}>{f.title}</figcaption>
      <div className="fig-body">{f.svg}</div>
      <figcaption className="fig-cap">{f.cap}</figcaption>
    </figure>
  );
}

function StageStaircase({ progress, compact }) {
  const W = 240, H = 150, pad = 22;
  const px = (x) => pad + x * (W - pad * 2);
  const py = (y) => H - pad - y * (H - pad * 2);
  const eq = (x) => Math.pow(Math.max(x, 0), 0.55);

  const curve = useMemo(() => {
    const pts = [];
    for (let i = 0; i <= 40; i++) {
      const x = i / 40;
      pts.push(`${px(x).toFixed(1)},${py(eq(x)).toFixed(1)}`);
    }
    return pts.join(" ");
  }, []);

  const totalSteps = UNITS.length;
  const done = progress * totalSteps;

  const steps = useMemo(() => {
    const segs = [];
    let x = 0.03;
    for (let i = 0; i < totalSteps; i++) {
      const frac = Math.max(0, Math.min(1, done - i));
      if (frac <= 0) break;
      const y = eq(x);
      const vEnd = x + (y - x) * Math.min(1, frac * 2);
      segs.push({ type: "v", x, y0: x, y1: vEnd });
      if (frac > 0.5) {
        const hEnd = x + (y - x) * Math.min(1, (frac - 0.5) * 2);
        segs.push({ type: "h", y, x0: x, x1: hEnd });
      }
      x = y;
      if (x > 0.97) break;
    }
    return segs;
  }, [done]);

  return (
    <svg viewBox={`0 0 ${W} ${H}`} className={"stair " + (compact ? "stair-sm" : "")} role="img"
      aria-label={`Stage construction: ${(progress * 100).toFixed(0)} percent of the course complete`}>
      <rect x={pad} y={pad} width={W - pad * 2} height={H - pad * 2} className="stair-box" />
      {[0.25, 0.5, 0.75].map((g) => (
        <g key={g}>
          <line x1={px(g)} y1={py(0)} x2={px(g)} y2={py(1)} className="stair-grid" />
          <line x1={px(0)} y1={py(g)} x2={px(1)} y2={py(g)} className="stair-grid" />
        </g>
      ))}
      <line x1={px(0)} y1={py(0)} x2={px(1)} y2={py(1)} className="stair-op" />
      <polyline points={curve} className="stair-eq" />
      {steps.map((s, i) =>
        s.type === "v" ? (
          <line key={i} x1={px(s.x)} y1={py(s.y0)} x2={px(s.x)} y2={py(s.y1)} className="stair-step" />
        ) : (
          <line key={i} x1={px(s.x0)} y1={py(s.y)} x2={px(s.x1)} y2={py(s.y)} className="stair-step" />
        )
      )}
      <text x={px(0.5)} y={H - 5} className="stair-lab" textAnchor="middle">operating line → equilibrium</text>
    </svg>
  );
}

/* ============================================================
   SMALL UI PIECES
   ============================================================ */

function Bar({ value, tone = "bot" }) {
  return (
    <div className="bar" role="progressbar" aria-valuenow={Math.round(value * 100)} aria-valuemin={0} aria-valuemax={100}>
      <span className={"bar-fill bar-" + tone} style={{ width: `${Math.max(2, value * 100)}%` }} />
    </div>
  );
}

function Block({ b }) {
  if (b.k === "p") return <p>{b.t}</p>;
  if (b.k === "ul")
    return (
      <ul>
        {b.items.map((it, i) => (
          <li key={i}>{it}</li>
        ))}
      </ul>
    );
  if (b.k === "eq")
    return (
      <div className="eq">
        <code>{b.t}</code>
        {b.note && <em>{b.note}</em>}
      </div>
    );
  if (b.k === "key")
    return (
      <div className="keybox">
        <span className="keybox-tag">Key idea</span>
        <p>{b.t}</p>
      </div>
    );
  if (b.k === "tbl")
    return (
      <div className="tblwrap">
        <table>
          <thead>
            <tr>{b.head.map((h, i) => <th key={i}>{h}</th>)}</tr>
          </thead>
          <tbody>
            {b.rows.map((r, i) => (
              <tr key={i}>{r.map((c, j) => <td key={j}>{c}</td>)}</tr>
            ))}
          </tbody>
        </table>
      </div>
    );
  return null;
}

function Field({ label, value, onChange, unit, step = "any" }) {
  return (
    <label className="field">
      <span>{label}</span>
      <div className="field-in">
        <input type="number" step={step} value={value} onChange={(e) => onChange(e.target.value)} />
        {unit && <i>{unit}</i>}
      </div>
    </label>
  );
}

function Out({ label, value, unit, big }) {
  return (
    <div className={"out" + (big ? " out-big" : "")}>
      <span>{label}</span>
      <strong>
        {value}
        {unit ? <i> {unit}</i> : null}
      </strong>
    </div>
  );
}

const num = (v) => {
  const n = parseFloat(v);
  return isFinite(n) ? n : 0;
};
const fmt = (n, d = 3) => (isFinite(n) ? Number(n.toFixed(d)).toLocaleString() : "—");

/* ============================================================
   TOOLS
   ============================================================ */

function ToolPrinciples({ onUse }) {
  const [sys, setSys] = useState("Solid–liquid");
  const [prop, setProp] = useState("Solubility");
  useEffect(() => { onUse(); }, []);

  const MATRIX = {
    "Solid–solid": {
      Size: ["Screening / sieving", "Air classification"],
      "Magnetic property": ["Magnetic separation"],
      Density: ["Jigging", "Dense-medium separation"],
      Solubility: ["Leaching of one component, then filtration"],
    },
    "Solid–liquid": {
      Size: ["Filtration", "Screening of coarse solids"],
      Density: ["Sedimentation / decantation", "Centrifugation"],
      Solubility: ["Leaching (solid–liquid extraction)", "Crystallisation on cooling"],
      "Boiling point": ["Evaporation", "Drying"],
    },
    "Liquid–liquid": {
      Immiscibility: ["Decantation", "Solvent extraction"],
      Density: ["Gravity settler", "Disc-stack centrifuge"],
      Solubility: ["Solvent extraction with a selective solvent"],
      "Boiling point": ["Distillation"],
    },
    "Liquid–vapour": {
      "Boiling point": ["Evaporation", "Distillation"],
      Solubility: ["Gas absorption"],
    },
  };
  const props = Object.keys(MATRIX[sys]);
  const chosen = MATRIX[sys][props.includes(prop) ? prop : props[0]];

  return (
    <div className="tool">
      <p className="tool-lead">
        Work left to right, the way the course does it: name the interacting system, then the property that
        discriminates the components. The method follows from those two.
      </p>
      <div className="chipset">
        <span className="chipset-lab">1 · Interacting system</span>
        <div className="chips">
          {Object.keys(MATRIX).map((s) => (
            <button key={s} className={"chip" + (s === sys ? " chip-on" : "")} onClick={() => { setSys(s); setProp(Object.keys(MATRIX[s])[0]); }}>{s}</button>
          ))}
        </div>
      </div>
      <div className="chipset">
        <span className="chipset-lab">2 · Property / principle</span>
        <div className="chips">
          {props.map((p) => (
            <button key={p} className={"chip" + (p === prop ? " chip-on" : "")} onClick={() => setProp(p)}>{p}</button>
          ))}
        </div>
      </div>
      <div className="result">
        <span className="chipset-lab">3 · Candidate methods</span>
        <ul className="reslist">
          {chosen.map((m, i) => <li key={i}>{m}</li>)}
        </ul>
        <p className="fineprint">
          Start at the easy end of the hierarchy and only move down it if the simpler method cannot meet the
          specification. Then check product value, cost, quality, feasibility and selectivity before committing.
        </p>
      </div>
    </div>
  );
}

function ToolSLE({ onUse }) {
  const [B, setB] = useState("75");
  const [L0, setL0] = useState("25");
  const [y0, setY0] = useState("0.10");
  const [V2, setV2] = useState("100");
  const [x2, setX2] = useState("0");
  const [N1, setN1] = useState("1.5");
  useEffect(() => { onUse(); }, []);

  const b = num(B), l0 = num(L0), yy0 = num(y0), v2 = num(V2), xx2 = num(x2), n1 = num(N1);
  const M = l0 + v2;
  const solute = l0 * yy0 + v2 * xx2;
  const xAM = M > 0 ? solute / M : 0;
  const L1 = n1 > 0 ? b / n1 : 0;
  const V1 = M - L1;
  const soluteOverflow = V1 * xAM;
  const soluteUnder = L1 * xAM;
  const recovery = solute > 0 ? (soluteOverflow / solute) * 100 : 0;
  const bad = L1 > M;

  return (
    <div className="tool">
      <p className="tool-lead">
        Ideal single stage, vertical tie line. Solution basis throughout: all flows are kg of (A + C), with the
        inert solid B carried separately.
      </p>
      <div className="grid2">
        <Field label="Inert solid B" value={B} onChange={setB} unit="kg" />
        <Field label="Retention N₁" value={N1} onChange={setN1} unit="kg B/kg soln" />
        <Field label="Solution with feed solid L₀" value={L0} onChange={setL0} unit="kg" />
        <Field label="Solute fraction y₀" value={y0} onChange={setY0} />
        <Field label="Solvent stream V₂" value={V2} onChange={setV2} unit="kg" />
        <Field label="Solute fraction x₂" value={x2} onChange={setX2} />
      </div>
      {bad && <p className="warn">Retained solution exceeds the total solution present. Check B and N₁.</p>}
      <div className="outs">
        <Out label="Total solution M" value={fmt(M, 2)} unit="kg" />
        <Out label="Mixing composition x_AM" value={fmt(xAM, 4)} big />
        <Out label="Overflow V₁" value={fmt(V1, 2)} unit="kg" />
        <Out label="x₁ = y₁ (vertical tie line)" value={fmt(xAM, 4)} />
        <Out label="Underflow solution L₁" value={fmt(L1, 2)} unit="kg" />
        <Out label="Solute recovered in overflow" value={fmt(recovery, 1)} unit="%" big />
      </div>
      <p className="fineprint">
        Underflow leaves as {fmt(L1, 2)} kg solution plus {fmt(b, 2)} kg inert solid, carrying {fmt(soluteUnder, 3)} kg
        of solute. Overflow carries {fmt(soluteOverflow, 3)} kg. Try the soybean problem: B = 75, L₀ = 25, y₀ = 0.10,
        V₂ = 100, x₂ = 0, N₁ = 1.5.
      </p>
    </div>
  );
}

function ToolLLE({ onUse }) {
  const [F, setF] = useState("400");
  const [fa, setFa] = useState("0.35");
  const [fc, setFc] = useState("0");
  const [S, setS] = useState("400");
  const [sa, setSa] = useState("0");
  const [sc, setSc] = useState("1");
  useEffect(() => { onUse(); }, []);

  const f = num(F), s = num(S);
  const M = f + s;
  const xAM = M > 0 ? (f * num(fa) + s * num(sa)) / M : 0;
  const xCM = M > 0 ? (f * num(fc) + s * num(sc)) / M : 0;
  const xBM = 1 - xAM - xCM;

  // right-triangle plot: C on x-axis, A on y-axis, B by difference
  const W = 320, H = 300, pad = 34;
  const PX = (c) => pad + c * (W - pad * 2);
  const PY = (a) => H - pad - a * (H - pad * 2);

  const pt = (a, c) => ({ x: PX(c), y: PY(a) });
  const pF = pt(num(fa), num(fc));
  const pS = pt(num(sa), num(sc));
  const pM = pt(xAM, xCM);
  const dist = (p, q) => Math.hypot(p.x - q.x, p.y - q.y);
  const armFM = dist(pF, pM), armSM = dist(pS, pM);

  return (
    <div className="tool">
      <p className="tool-lead">
        Add solvent S to feed F and see where the mixing point M lands. M always sits on the straight line joining
        F and S, and the lever rule fixes it: the amounts are in inverse ratio to the arm lengths.
      </p>
      <div className="lle-wrap">
        <svg viewBox={`0 0 ${W} ${H}`} className="tri" role="img" aria-label="Ternary composition plot with feed, solvent and mixing point">
          <polygon points={`${PX(0)},${PY(0)} ${PX(1)},${PY(0)} ${PX(0)},${PY(1)}`} className="tri-frame" />
          {[0.2, 0.4, 0.6, 0.8].map((g) => (
            <g key={g}>
              <line x1={PX(0)} y1={PY(g)} x2={PX(1 - g)} y2={PY(g)} className="tri-grid" />
              <line x1={PX(g)} y1={PY(0)} x2={PX(g)} y2={PY(1 - g)} className="tri-grid" />
            </g>
          ))}
          <path
            d={`M ${PX(0.02)} ${PY(0.02)} Q ${PX(0.18)} ${PY(0.52)} ${PX(0.5)} ${PY(0.56)} Q ${PX(0.82)} ${PY(0.5)} ${PX(0.97)} ${PY(0.02)}`}
            className="tri-env"
          />
          <line x1={pF.x} y1={pF.y} x2={pS.x} y2={pS.y} className="tri-mix" />
          <circle cx={pF.x} cy={pF.y} r="5" className="pt-f" />
          <circle cx={pS.x} cy={pS.y} r="5" className="pt-s" />
          <circle cx={pM.x} cy={pM.y} r="6" className="pt-m" />
          <text x={pF.x + 8} y={pF.y - 6} className="tri-lab">F</text>
          <text x={pS.x - 16} y={pS.y + 14} className="tri-lab">S</text>
          <text x={pM.x + 8} y={pM.y + 16} className="tri-lab">M</text>
          <text x={PX(0.5)} y={H - 8} className="tri-ax" textAnchor="middle">mass fraction solvent C →</text>
          <text x={12} y={PY(0.5)} className="tri-ax" transform={`rotate(-90 12 ${PY(0.5)})`} textAnchor="middle">mass fraction solute A →</text>
          <text x={PX(0.62)} y={PY(0.62)} className="tri-note">envelope shown schematically</text>
        </svg>
        <div className="lle-inputs">
          <div className="grid2">
            <Field label="Feed F" value={F} onChange={setF} unit="kg" />
            <Field label="Solvent S" value={S} onChange={setS} unit="kg" />
            <Field label="F: solute A" value={fa} onChange={setFa} />
            <Field label="S: solute A" value={sa} onChange={setSa} />
            <Field label="F: solvent C" value={fc} onChange={setFc} />
            <Field label="S: solvent C" value={sc} onChange={setSc} />
          </div>
          <div className="outs">
            <Out label="Mixture M" value={fmt(M, 1)} unit="kg" />
            <Out label="x_AM (solute)" value={fmt(xAM, 4)} big />
            <Out label="x_BM (carrier)" value={fmt(xBM, 4)} />
            <Out label="x_CM (solvent)" value={fmt(xCM, 4)} />
            <Out label="Lever arms FM : SM" value={`${fmt(armFM, 1)} : ${fmt(armSM, 1)}`} />
            <Out label="Check S/F = FM/SM" value={f > 0 ? fmt(s / f, 3) : "—"} />
          </div>
        </div>
      </div>
      <p className="fineprint">
        The envelope drawn here is schematic — for real work read the binodal curve and tie lines from the
        equilibrium data in Appendix A.3. Once M is located, the tie line through it gives the extract and
        raffinate compositions, and the lever rule on that tie line gives their amounts.
      </p>
    </div>
  );
}

function ToolDrying({ onUse }) {
  const [Ls, setLs] = useState("7.5");
  const [A, setA] = useState("0.25");
  const [Rc, setRc] = useState("3.0");
  const [X1, setX1] = useState("0.48");
  const [X2, setX2] = useState("0.25");
  const [Xc, setXc] = useState("0.18");
  useEffect(() => { onUse(); }, []);

  const ls = num(Ls), a = num(A), rc = num(Rc), x1 = num(X1), x2 = num(X2), xc = num(Xc);
  const k = a > 0 && rc > 0 ? ls / (a * rc) : 0;
  const tC = x1 > xc ? k * (x1 - Math.max(x2, xc)) : 0;
  const tF = x2 < xc && x1 > x2 ? k * xc * Math.log(Math.min(x1, xc) / Math.max(x2, 1e-9)) : 0;
  const tTot = tC + tF;

  // curve
  const W = 300, H = 170, pad = 34;
  const xmax = Math.max(x1, xc) * 1.15 || 1;
  const PX = (x) => pad + (x / xmax) * (W - pad * 2);
  const PY = (r) => H - pad - (r / (rc * 1.25 || 1)) * (H - pad * 2);

  return (
    <div className="tool">
      <p className="tool-lead">
        Drying time from a rate-of-drying curve, with a straight falling-rate line through the origin. The
        calculator splits the duty automatically at the critical moisture content.
      </p>
      <div className="lle-wrap">
        <svg viewBox={`0 0 ${W} ${H}`} className="tri" role="img" aria-label="Rate of drying curve showing constant and falling rate periods">
          <line x1={PX(0)} y1={PY(0)} x2={PX(xmax)} y2={PY(0)} className="tri-frame" />
          <line x1={PX(0)} y1={PY(0)} x2={PX(0)} y2={PY(rc * 1.25)} className="tri-frame" />
          <line x1={PX(xc)} y1={PY(rc)} x2={PX(xmax)} y2={PY(rc)} className="dry-const" />
          <line x1={PX(0)} y1={PY(0)} x2={PX(xc)} y2={PY(rc)} className="dry-fall" />
          <line x1={PX(xc)} y1={PY(0)} x2={PX(xc)} y2={PY(rc)} className="dry-xc" />
          <circle cx={PX(x1)} cy={PY(x1 >= xc ? rc : (rc * x1) / (xc || 1))} r="4" className="pt-f" />
          <circle cx={PX(x2)} cy={PY(x2 >= xc ? rc : (rc * x2) / (xc || 1))} r="4" className="pt-s" />
          <text x={PX(xc)} y={PY(0) + 14} className="tri-ax" textAnchor="middle">X_C</text>
          <text x={PX(xmax / 2)} y={H - 6} className="tri-ax" textAnchor="middle">free moisture X →</text>
          <text x={12} y={PY(rc / 2)} className="tri-ax" transform={`rotate(-90 12 ${PY(rc / 2)})`} textAnchor="middle">rate R →</text>
        </svg>
        <div className="lle-inputs">
          <div className="grid2">
            <Field label="Dry solid L_S" value={Ls} onChange={setLs} unit="kg" />
            <Field label="Drying area A" value={A} onChange={setA} unit="m²" />
            <Field label="Constant rate R_C" value={Rc} onChange={setRc} unit="kg/h·m²" />
            <Field label="Critical X_C" value={Xc} onChange={setXc} />
            <Field label="Initial X₁" value={X1} onChange={setX1} />
            <Field label="Final X₂" value={X2} onChange={setX2} />
          </div>
          <div className="outs">
            <Out label="Constant-rate time" value={fmt(tC, 3)} unit="h" />
            <Out label="Falling-rate time" value={fmt(tF, 3)} unit="h" />
            <Out label="Total drying time" value={fmt(tTot, 3)} unit="h" big />
            <Out label="L_S / (A·R_C)" value={fmt(k, 3)} unit="h" />
          </div>
        </div>
      </div>
      <p className="fineprint">
        Constant-rate: t = L_S(X₁ − X₂)/(A·R_C). Falling-rate with a straight line to the origin:
        t = L_S·X_C·ln(X₁/X₂)/(A·R_C). If the real falling-rate curve is not straight, integrate 1/R against X
        graphically instead — this calculator will overestimate or underestimate depending on the curvature.
      </p>
    </div>
  );
}

const STEAM = [
  ["10", "45.8", "2392.8"], ["11.7", "48.9", "2385.0"], ["15", "54.0", "2373.1"],
  ["19.9", "60.0", "2358.5"], ["30", "69.1", "2336.1"], ["40", "75.9", "2319.2"],
  ["50", "81.3", "2305.4"], ["80", "93.5", "2274.1"], ["101.3", "100.0", "2257.0"],
  ["143.3", "110.0", "2230.2"], ["169.1", "115.0", "2216.5"], ["172.4", "115.6", "2215.6"],
  ["198.5", "120.0", "2202.6"], ["205.5", "121.1", "2199.6"],
];

function ToolEvap({ onUse }) {
  const [F, setF] = useState("9072");
  const [xF, setXF] = useState("0.01");
  const [xL, setXL] = useState("0.015");
  const [TF, setTF] = useState("37.8");
  const [T1, setT1] = useState("100");
  const [Ts, setTs] = useState("110");
  const [cp, setCp] = useState("4.14");
  const [lamS, setLamS] = useState("2230");
  const [lamV, setLamV] = useState("2257");
  const [U, setU] = useState("1704");
  useEffect(() => { onUse(); }, []);

  const f = num(F), xf = num(xF), xl = num(xL);
  const L = xl > 0 ? (f * xf) / xl : 0;
  const V = f - L;
  const q = f * num(cp) * (num(T1) - num(TF)) + V * num(lamV); // kJ/h
  const S = num(lamS) > 0 ? q / num(lamS) : 0;
  const econ = S > 0 ? V / S : 0;
  const dT = num(Ts) - num(T1);
  const qW = q / 3600 * 1000; // W
  const A = num(U) > 0 && dT > 0 ? qW / (num(U) * dT) : 0;
  const bad = xl < xf;

  return (
    <div className="tool">
      <p className="tool-lead">
        Single-effect mass and energy balance with no boiling point rise. Take λ values from the steam table
        below — reading them yourself is part of the exercise.
      </p>
      <div className="grid3">
        <Field label="Feed F" value={F} onChange={setF} unit="kg/h" />
        <Field label="x_F" value={xF} onChange={setXF} />
        <Field label="x_L" value={xL} onChange={setXL} />
        <Field label="Feed temp T_F" value={TF} onChange={setTF} unit="°C" />
        <Field label="Boiling temp T₁" value={T1} onChange={setT1} unit="°C" />
        <Field label="Steam temp T_S" value={Ts} onChange={setTs} unit="°C" />
        <Field label="c_p of feed" value={cp} onChange={setCp} unit="kJ/kg·K" />
        <Field label="λ_S (steam)" value={lamS} onChange={setLamS} unit="kJ/kg" />
        <Field label="λ_V (vapour)" value={lamV} onChange={setLamV} unit="kJ/kg" />
        <Field label="U" value={U} onChange={setU} unit="W/m²·K" />
      </div>
      {bad && <p className="warn">Outlet concentration is below the feed concentration — the evaporator would be diluting.</p>}
      <div className="outs">
        <Out label="Product liquid L" value={fmt(L, 1)} unit="kg/h" />
        <Out label="Vapour V" value={fmt(V, 1)} unit="kg/h" big />
        <Out label="Heat duty q" value={fmt(qW / 1000, 1)} unit="kW" />
        <Out label="Steam used S" value={fmt(S, 1)} unit="kg/h" />
        <Out label="Steam economy V/S" value={fmt(econ, 3)} big />
        <Out label="ΔT = T_S − T₁" value={fmt(dT, 1)} unit="°C" />
        <Out label="Area A" value={fmt(A, 1)} unit="m²" big />
      </div>
      <details className="steamtbl">
        <summary>Saturated steam reference</summary>
        <div className="tblwrap">
          <table>
            <thead><tr><th>P (kPa)</th><th>T_sat (°C)</th><th>λ (kJ/kg)</th></tr></thead>
            <tbody>{STEAM.map((r, i) => <tr key={i}>{r.map((c, j) => <td key={j}>{c}</td>)}</tr>)}</tbody>
          </table>
        </div>
      </details>
      <p className="fineprint">
        Check yourself against Example 8.4-1: F = 9072 kg/h, 1.0 → 1.5 wt%, T_F = 37.8 °C, T₁ = 100 °C, steam at
        143.3 kPa (110 °C), U = 1704. You should get V = 3024 kg/h and A ≈ 149 m². For solutions with a boiling
        point rise, enter T₁ as the actual solution boiling point and take λ_V at the saturation temperature of
        the vapour, not at T₁.
      </p>
    </div>
  );
}

function ToolCryst({ onUse }) {
  const [F, setF] = useState("1000");
  const [w, setW] = useState("30");
  const [solMode, setSolMode] = useState("per100");
  const [sol, setSol] = useState("32.45");
  const [evap, setEvap] = useState("5");
  const [mwH, setMwH] = useState("246.5");
  const [mwA, setMwA] = useState("120.4");
  useEffect(() => { onUse(); }, []);

  const f = num(F);
  const S0 = (f * num(w)) / 100;
  const W0 = f - S0;
  const E = (W0 * num(evap)) / 100;
  const sPer100 = solMode === "per100" ? num(sol) : num(sol) < 100 ? (num(sol) / (100 - num(sol))) * 100 : 0;
  const R = num(mwA) > 0 ? num(mwH) / num(mwA) : 1;
  const denom = 1 - (sPer100 / 100) * (R - 1);
  const C = denom !== 0 ? (R * (S0 - (sPer100 / 100) * (W0 - E))) / denom : 0;
  const anhyd = R > 0 ? C / R : 0;
  const waterCryst = C - anhyd;
  const mlWater = W0 - E - waterCryst;
  const mlSolute = S0 - anhyd;
  const yieldPct = S0 > 0 ? (anhyd / S0) * 100 : 0;
  const bad = C < 0 || mlWater < 0;

  return (
    <div className="tool">
      <p className="tool-lead">
        Yield from a cooling crystallisation, allowing for water of crystallisation and for water evaporated
        during cooling. Set MW hydrate = MW anhydrous for an anhydrous salt.
      </p>
      <div className="grid3">
        <Field label="Feed solution" value={F} onChange={setF} unit="kg" />
        <Field label="Solute in feed" value={w} onChange={setW} unit="wt %" />
        <Field label="Water evaporated" value={evap} onChange={setEvap} unit="% of feed water" />
        <Field label="MW hydrate" value={mwH} onChange={setMwH} />
        <Field label="MW anhydrous" value={mwA} onChange={setMwA} />
        <Field label={solMode === "per100" ? "Solubility" : "Solubility"} value={sol} onChange={setSol} unit={solMode === "per100" ? "kg/100 kg water" : "wt % in soln"} />
      </div>
      <div className="chips chips-inline">
        <button className={"chip" + (solMode === "per100" ? " chip-on" : "")} onClick={() => setSolMode("per100")}>kg anhydrous / 100 kg water</button>
        <button className={"chip" + (solMode === "wt" ? " chip-on" : "")} onClick={() => setSolMode("wt")}>wt % anhydrous in solution</button>
      </div>
      {bad && <p className="warn">No crystals form under these conditions — the solution is still below saturation at the final temperature.</p>}
      <div className="outs">
        <Out label="Water in feed W₀" value={fmt(W0, 1)} unit="kg" />
        <Out label="Water evaporated E" value={fmt(E, 1)} unit="kg" />
        <Out label="Solubility used" value={fmt(sPer100, 2)} unit="kg/100 kg water" />
        <Out label="Crystal yield (as crystallised)" value={fmt(Math.max(0, C), 1)} unit="kg" big />
        <Out label="…of which anhydrous solute" value={fmt(Math.max(0, anhyd), 1)} unit="kg" />
        <Out label="…water of crystallisation" value={fmt(Math.max(0, waterCryst), 1)} unit="kg" />
        <Out label="Mother liquor water" value={fmt(Math.max(0, mlWater), 1)} unit="kg" />
        <Out label="Mother liquor solute" value={fmt(Math.max(0, mlSolute), 1)} unit="kg" />
        <Out label="Recovery of solute" value={fmt(Math.max(0, yieldPct), 1)} unit="%" big />
      </div>
      <p className="fineprint">
        Check yourself on 12.11-1: feed 100 kg containing 30.6 kg Ba(NO₃)₂ per 100 kg water is 23.43 wt%; with
        10% of the water evaporated and solubility 8.6 kg/100 kg water (R = 1), the yield is about 17.5 kg. Then
        try MgSO₄·7H₂O with MW 246.5 / 120.4 and solubility 24.5 wt% converted to a per-100-kg-water basis.
      </p>
    </div>
  );
}

const TOOLS = {
  principles: ToolPrinciples,
  sle: ToolSLE,
  lle: ToolLLE,
  drying: ToolDrying,
  evaporation: ToolEvap,
  crystallization: ToolCryst,
};

/* ============================================================
   QUIZ
   ============================================================ */

function Quiz({ unit, record, onScore }) {
  const [order, setOrder] = useState(() => unit.quiz.map((_, i) => i));
  const [i, setI] = useState(0);
  const [picked, setPicked] = useState(null);
  const [answers, setAnswers] = useState([]);
  const [done, setDone] = useState(false);

  const reset = () => {
    const o = unit.quiz.map((_, k) => k);
    for (let k = o.length - 1; k > 0; k--) {
      const j = Math.floor(Math.random() * (k + 1));
      [o[k], o[j]] = [o[j], o[k]];
    }
    setOrder(o); setI(0); setPicked(null); setAnswers([]); setDone(false);
  };
  useEffect(() => { reset(); }, [unit.id]);

  const q = unit.quiz[order[i]];
  const best = (record.units[unit.id] || {}).quizBest || 0;
  const attempts = (record.units[unit.id] || {}).quizAttempts || 0;

  const choose = (idx) => {
    if (picked !== null) return;
    setPicked(idx);
    setAnswers((a) => [...a, { qi: order[i], right: idx === q.c }]);
  };
  const next = () => {
    if (i + 1 < order.length) { setI(i + 1); setPicked(null); }
    else {
      const correct = answers.filter((a) => a.right).length;
      onScore(correct / unit.quiz.length);
      setDone(true);
    }
  };

  if (done) {
    const correct = answers.filter((a) => a.right).length;
    const pct = correct / unit.quiz.length;
    return (
      <div className="quizdone">
        <div className="score">
          <span>{correct} / {unit.quiz.length}</span>
          <em>{Math.round(pct * 100)}%</em>
        </div>
        <p className="tool-lead">
          {pct === 1
            ? "Full marks. Move on to the tutorial problems — they are where this actually gets tested."
            : pct >= 0.7
            ? "Solid. Reread the sections behind the questions you missed, then take it again."
            : "Below the pass mark. Work back through the notes for this unit before retrying — the explanations above tell you which sections."}
        </p>
        <ul className="reviewlist">
          {answers.map((a, k) => (
            <li key={k} className={a.right ? "ok" : "no"}>
              <span>{a.right ? "✓" : "✗"}</span>
              <div>
                <b>{unit.quiz[a.qi].q}</b>
                <p>{unit.quiz[a.qi].e}</p>
              </div>
            </li>
          ))}
        </ul>
        <button className="btn" onClick={reset}>Take it again</button>
      </div>
    );
  }

  return (
    <div className="quiz">
      <div className="quizbar">
        <span className="mono">Question {i + 1} of {order.length}</span>
        <span className="mono dim">Best {Math.round(best * 100)}% · {attempts} {attempts === 1 ? "attempt" : "attempts"}</span>
      </div>
      <Bar value={(i + (picked !== null ? 1 : 0)) / order.length} tone="top" />
      <h4 className="qtext">{q.q}</h4>
      <div className="opts">
        {q.a.map((opt, idx) => {
          let cls = "opt";
          if (picked !== null) {
            if (idx === q.c) cls += " opt-right";
            else if (idx === picked) cls += " opt-wrong";
            else cls += " opt-dim";
          }
          return (
            <button key={idx} className={cls} onClick={() => choose(idx)} disabled={picked !== null}>
              <i className="mono">{String.fromCharCode(65 + idx)}</i>
              <span>{opt}</span>
            </button>
          );
        })}
      </div>
      {picked !== null && (
        <div className={"explain " + (picked === q.c ? "explain-ok" : "explain-no")}>
          <b>{picked === q.c ? "Correct" : "Not quite"}</b>
          <p>{q.e}</p>
          <button className="btn" onClick={next}>{i + 1 < order.length ? "Next question" : "See results"}</button>
        </div>
      )}
    </div>
  );
}

/* ============================================================
   UNIT VIEW
   ============================================================ */

const TABS = [
  { id: "notes", label: "Notes" },
  { id: "tutorial", label: "Tutorial" },
  { id: "quiz", label: "Quiz" },
  { id: "tool", label: "Calculator" },
  { id: "video", label: "Video" },
];

function UnitView({ unit, record, update, videos, solutions }) {
  const [tab, setTab] = useState("notes");
  const [open, setOpen] = useState(unit.notes[0]?.id);
  const [shown, setShown] = useState({});
  useEffect(() => { setTab("notes"); setOpen(unit.notes[0]?.id); setShown({}); }, [unit.id]);

  const r = record.units[unit.id];
  const Tool = TOOLS[unit.tool];

  const toggleNote = (id) => {
    update((rec) => {
      const set = new Set(rec.units[unit.id].notes);
      if (set.has(id)) set.delete(id); else set.add(id);
      rec.units[unit.id].notes = [...set];
      return rec;
    });
  };
  const markTut = (id, val) => {
    update((rec) => {
      rec.units[unit.id].tut[id] = rec.units[unit.id].tut[id] === val ? null : val;
      return rec;
    });
  };
  const onScore = (pct) => {
    update((rec) => {
      const u = rec.units[unit.id];
      u.quizAttempts = (u.quizAttempts || 0) + 1;
      u.quizBest = Math.max(u.quizBest || 0, pct);
      return rec;
    });
  };
  const onToolUse = useCallback(() => {
    update((rec) => { rec.units[unit.id].tool = true; return rec; });
  }, [unit.id]);

  const vids = (videos && videos[unit.id]) || [];

  return (
    <article className="unit">
      <header className="unithead">
        <div>
          <span className="eyebrow mono">Stage {unit.n} · {unit.weeks} · {unit.group}</span>
          <h2>{unit.title}</h2>
          <p className="blurb">{unit.blurb}</p>
        </div>
        <div className="unithead-prog">
          <span className="mono dim">Unit progress</span>
          <strong className="pctbig">{Math.round(unitPct(record, unit) * 100)}%</strong>
          <Bar value={unitPct(record, unit)} />
        </div>
      </header>

      <div className="hero-figure-wrap">
        <Figure id={HERO_FIG[unit.id]} accent={ACCENT[unit.id].a} />
      </div>

      <ul className="outcomes">
        {unit.outcomes.map((o, i) => <li key={i}>{o}</li>)}
      </ul>

      <nav className="tabs" role="tablist">
        {TABS.map((t) => (
          <button key={t.id} role="tab" aria-selected={tab === t.id}
            className={"tab" + (tab === t.id ? " tab-on" : "")} onClick={() => setTab(t.id)}>
            {t.label}
            {t.id === "notes" && <i className="mono">{r.notes.length}/{unit.notes.length}</i>}
            {t.id === "tutorial" && <i className="mono">{Object.values(r.tut).filter(Boolean).length}/{unit.tutorials.length}</i>}
            {t.id === "quiz" && <i className="mono">{Math.round((r.quizBest || 0) * 100)}%</i>}
          </button>
        ))}
      </nav>

      {tab === "notes" && (
        <div className="notes">
          {unit.notes.map((s) => {
            const read = r.notes.includes(s.id);
            const isOpen = open === s.id;
            return (
              <section key={s.id} className={"note" + (isOpen ? " note-open" : "")}>
                <button className="note-head" onClick={() => setOpen(isOpen ? null : s.id)} aria-expanded={isOpen}>
                  <span className={"tick" + (read ? " tick-on" : "")}>{read ? "✓" : ""}</span>
                  <h3>{s.title}</h3>
                  <i className="caret">{isOpen ? "–" : "+"}</i>
                </button>
                {isOpen && (
                  <div className="note-body">
                    {s.body.map((b, i) => <Block key={i} b={b} />)}
                    {SECTION_FIGS[`${unit.id}.${s.id}`] && (
                      <Figure id={SECTION_FIGS[`${unit.id}.${s.id}`]} accent={ACCENT[unit.id].a} />
                    )}
                    <button className={"btn btn-ghost" + (read ? " btn-done" : "")} onClick={() => toggleNote(s.id)}>
                      {read ? "Marked as read" : "Mark as read"}
                    </button>
                  </div>
                )}
              </section>
            );
          })}
        </div>
      )}

      {tab === "tutorial" && (
        <div className="tuts">
          <div className="tutorial-intro">
            <div>
              <span className="eyebrow mono">Attempt → unlock → compare</span>
              <h3>Tutorial learning sequence</h3>
              <p>Try each problem on paper first. Hints are available before you attempt. The worked solution unlocks only after you mark the question as attempted.</p>
            </div>
            <div className="unlock-legend"><span>1</span> Attempt <b>→</b> <span>2</span> Unlock solution <b>→</b> <span>3</span> Mark understood</div>
          </div>
          {unit.tutorials.map((t, i) => {
            const st = r.tut[t.id];
            const attempted = st === "attempted" || st === "understood";
            const skey = `${unit.id}.${t.id}`;
            const solution = (solutions && solutions[skey]) || DEFAULT_SOLUTIONS[skey] || (t.ans ? `Answer: ${t.ans}` : "A worked solution has not been added for this question yet.");
            const hintKey = `hint-${t.id}`;
            const solKey = `sol-${t.id}`;
            return (
              <div key={t.id} className={"tut" + (attempted ? " tut-attempted" : "")}>
                <div className="tut-head">
                  <span className="mono qnum">{t.ref ? t.ref : `Q${i + 1}`}</span>
                  <p>{t.q}</p>
                </div>
                <div className="tut-foot">
                  <div className="tut-actions">
                    {t.hint && (
                      <button className="btn btn-ghost" onClick={() => setShown((x) => ({ ...x, [hintKey]: !x[hintKey] }))}>
                        {shown[hintKey] ? "Hide hint" : "Show hint"}
                      </button>
                    )}
                    <button className={"btn btn-solution" + (!attempted ? " btn-locked" : "")} disabled={!attempted}
                      title={!attempted ? "Mark this question as attempted to unlock the worked solution" : "Open worked solution"}
                      onClick={() => setShown((x) => ({ ...x, [solKey]: !x[solKey] }))}>
                      {!attempted ? "🔒 Solution unlocks after attempt" : shown[solKey] ? "Hide worked solution" : "✓ View worked solution"}
                    </button>
                  </div>
                  <div className="marks">
                    <button className={"mark" + (st === "attempted" ? " mark-on" : "")} onClick={() => markTut(t.id, "attempted")}>Attempted</button>
                    <button className={"mark" + (st === "understood" ? " mark-on mark-good" : "")} onClick={() => markTut(t.id, "understood")}>Understood</button>
                  </div>
                </div>
                {shown[hintKey] && t.hint && <div className="tut-hint"><b>Hint</b><p>{t.hint}</p></div>}
                {attempted && shown[solKey] && (
                  <div className="worked-solution">
                    <div className="solution-head"><span>Worked solution</span><i className="mono">Unlocked after attempt</i></div>
                    <pre>{solution}</pre>
                  </div>
                )}
              </div>
            );
          })}
        </div>
      )}

      {tab === "quiz" && <Quiz unit={unit} record={record} onScore={onScore} />}

      {tab === "tool" && (
        <div>
          <h3 className="toolhead">{unit.toolTitle}</h3>
          {Tool ? <Tool onUse={onToolUse} /> : null}
        </div>
      )}

      {tab === "video" && (
        <div className="videos">
          {vids.length === 0 ? (
            <div className="empty">
              <h4>No video linked for this unit yet</h4>
              <p>Your lecturer adds links from the lecturer view. Until then, work from the notes and the tutorial sheet.</p>
            </div>
          ) : (
            <ul className="vidlist">
              {vids.map((v, i) => (
                <li key={i}>
                  <a href={v.url} target="_blank" rel="noreferrer">{v.title || v.url}</a>
                  <span className="mono dim">{v.url}</span>
                </li>
              ))}
            </ul>
          )}
        </div>
      )}
    </article>
  );
}

/* ============================================================
   LECTURER VIEW
   ============================================================ */

function Lecturer({ videos, setVideos, solutions, setSolutions, onClose }) {
  const [pass, setPass] = useState("");
  const [ok, setOk] = useState(false);
  const [rows, setRows] = useState(null);
  const [sort, setSort] = useState({ k: "overall", dir: -1 });
  const [vidUnit, setVidUnit] = useState(UNITS[0].id);
  const [vidText, setVidText] = useState("");
  const [saved, setSaved] = useState("");
  const [solUnit, setSolUnit] = useState(UNITS[0].id);
  const [solTut, setSolTut] = useState(UNITS[0].tutorials[0]?.id || "");
  const [solText, setSolText] = useState("");
  const [solSaved, setSolSaved] = useState("");

  const load = async () => {
    const keys = await sList("ech3127:student:", true);
    const recs = [];
    for (const k of keys) {
      const v = await sGet(k, true);
      if (!v) continue;
      try { recs.push(JSON.parse(v)); } catch (e) { /* skip */ }
    }
    setRows(recs);
  };

  useEffect(() => {
    if (!ok) return;
    load();
    const cur = (videos[vidUnit] || []).map((v) => `${v.title} | ${v.url}`).join("\n");
    setVidText(cur);
  }, [ok]);

  useEffect(() => {
    if (!ok) return;
    setVidText((videos[vidUnit] || []).map((v) => `${v.title} | ${v.url}`).join("\n"));
  }, [vidUnit, ok]);

  useEffect(() => {
    const u = UNITS.find((x) => x.id === solUnit) || UNITS[0];
    if (!u.tutorials.some((t) => t.id === solTut)) setSolTut(u.tutorials[0]?.id || "");
  }, [solUnit]);

  useEffect(() => {
    if (!ok || !solTut) return;
    const key = `${solUnit}.${solTut}`;
    setSolText((solutions && solutions[key]) || DEFAULT_SOLUTIONS[key] || "");
  }, [solUnit, solTut, ok, solutions]);

  const saveVideos = async () => {
    const list = vidText.split("\n").map((l) => l.trim()).filter(Boolean).map((l) => {
      const [t, u] = l.split("|").map((s) => (s || "").trim());
      return { title: t || u, url: u || t };
    }).filter((v) => /^https?:\/\//i.test(v.url));
    const next = { ...videos, [vidUnit]: list };
    setVideos(next);
    const okSave = await sSet("ech3127:videos", JSON.stringify(next), true);
    setSaved(okSave ? "Links saved for students." : "Could not save — storage unavailable in this session.");
    setTimeout(() => setSaved(""), 3500);
  };

  const saveSolution = async () => {
    if (!solTut) return;
    const key = `${solUnit}.${solTut}`;
    const next = { ...(solutions || {}), [key]: solText };
    setSolutions(next);
    const okSave = await sSet("ech3127:solutions", JSON.stringify(next), true);
    setSolSaved(okSave ? "Worked solution saved. Students will unlock it after attempting this tutorial." : "Could not save the solution in this session.");
    setTimeout(() => setSolSaved(""), 4500);
  };

  if (!ok) {
    return (
      <div className="gate gate-inner">
        <h2>Lecturer view</h2>
        <p>Enter the passphrase to see class progress.</p>
        <input className="in" type="password" value={pass} placeholder="Passphrase"
          onChange={(e) => setPass(e.target.value)}
          onKeyDown={(e) => { if (e.key === "Enter" && pass === LECTURER_PASSPHRASE) setOk(true); }} />
        {pass && pass !== LECTURER_PASSPHRASE && <p className="warn">That passphrase does not match.</p>}
        <div className="gate-row">
          <button className="btn" disabled={pass !== LECTURER_PASSPHRASE} onClick={() => setOk(true)}>Open dashboard</button>
          <button className="btn btn-ghost" onClick={onClose}>Back to the course</button>
        </div>
      </div>
    );
  }

  const enriched = (rows || []).map((r) => {
    const per = {};
    UNITS.forEach((u) => (per[u.id] = unitPct(r, u)));
    return { ...r, per, overall: overallPct(r) };
  });
  const sorted = [...enriched].sort((a, b) => {
    const k = sort.k;
    const av = k === "name" ? a.name : k === "matric" ? a.matric : k === "overall" ? a.overall : k === "updated" ? a.updated : a.per[k];
    const bv = k === "name" ? b.name : k === "matric" ? b.matric : k === "overall" ? b.overall : k === "updated" ? b.updated : b.per[k];
    if (typeof av === "string") return av.localeCompare(bv) * sort.dir * -1;
    return (av - bv) * sort.dir;
  });

  const avg = (id) => (enriched.length ? enriched.reduce((s, r) => s + r.per[id], 0) / enriched.length : 0);
  const quizAvg = (id) => (enriched.length ? enriched.reduce((s, r) => s + ((r.units[id] || {}).quizBest || 0), 0) / enriched.length : 0);
  const weakest = UNITS.slice().sort((a, b) => quizAvg(a.id) - quizAvg(b.id))[0];
  const notStarted = enriched.filter((r) => r.overall < 0.02).length;

  const csv = () => {
    const head = ["Name", "Matric", "Overall %", ...UNITS.map((u) => `${u.short} %`), ...UNITS.map((u) => `${u.short} quiz %`), "Last active"];
    const lines = [head.join(",")];
    sorted.forEach((r) => {
      lines.push([
        `"${r.name}"`, `"${r.matric}"`, Math.round(r.overall * 100),
        ...UNITS.map((u) => Math.round(r.per[u.id] * 100)),
        ...UNITS.map((u) => Math.round(((r.units[u.id] || {}).quizBest || 0) * 100)),
        new Date(r.updated).toISOString().slice(0, 10),
      ].join(","));
    });
    const blob = new Blob([lines.join("\n")], { type: "text/csv" });
    const a = document.createElement("a");
    a.href = URL.createObjectURL(blob);
    a.download = "ech3127-progress.csv";
    a.click();
  };

  const th = (k, label) => (
    <th className="sortable" onClick={() => setSort((s) => ({ k, dir: s.k === k ? -s.dir : -1 }))}>
      {label}{sort.k === k ? (sort.dir === -1 ? " ▾" : " ▴") : ""}
    </th>
  );

  return (
    <div className="lect">
      <header className="lecthead">
        <div>
          <span className="eyebrow mono">Lecturer view</span>
          <h2>Class progress</h2>
        </div>
        <div className="lectbtns">
          <button className="btn btn-ghost" onClick={load}>Refresh</button>
          <button className="btn btn-ghost" onClick={csv} disabled={!enriched.length}>Download CSV</button>
          <button className="btn" onClick={onClose}>Back to the course</button>
        </div>
      </header>

      {rows === null ? (
        <p className="tool-lead">Loading records…</p>
      ) : enriched.length === 0 ? (
        <div className="empty">
          <h4>No student records yet</h4>
          <p>Records appear here as soon as students open the studio and enter their name and matric number.</p>
        </div>
      ) : (
        <>
          <div className="statrow">
            <div className="stat"><span>Students active</span><strong>{enriched.length}</strong></div>
            <div className="stat"><span>Class average</span><strong>{Math.round((enriched.reduce((s, r) => s + r.overall, 0) / enriched.length) * 100)}%</strong></div>
            <div className="stat"><span>Not started</span><strong>{notStarted}</strong></div>
            <div className="stat stat-wide"><span>Lowest quiz average</span><strong>{weakest.short} · {Math.round(quizAvg(weakest.id) * 100)}%</strong></div>
          </div>

          <div className="unitavgs">
            {UNITS.map((u) => (
              <div key={u.id} className="unitavg">
                <span className="mono">{u.n}. {u.short}</span>
                <Bar value={avg(u.id)} tone={avg(u.id) < 0.4 ? "warn" : "bot"} />
                <i className="mono">{Math.round(avg(u.id) * 100)}%</i>
              </div>
            ))}
          </div>

          <div className="tblwrap tblwrap-scroll">
            <table className="lecttbl">
              <thead>
                <tr>
                  {th("name", "Name")}
                  {th("matric", "Matric")}
                  {th("overall", "Overall")}
                  {UNITS.map((u) => th(u.id, u.short))}
                  {th("updated", "Last active")}
                </tr>
              </thead>
              <tbody>
                {sorted.map((r) => (
                  <tr key={r.matric}>
                    <td>{r.name}</td>
                    <td className="mono">{r.matric}</td>
                    <td className="mono strong">{Math.round(r.overall * 100)}%</td>
                    {UNITS.map((u) => {
                      const v = r.per[u.id];
                      return <td key={u.id} className={"mono cell" + (v < 0.3 ? " cell-low" : v > 0.8 ? " cell-hi" : "")}>{Math.round(v * 100)}</td>;
                    })}
                    <td className="mono dim">{new Date(r.updated).toLocaleDateString()}</td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        </>
      )}

      <section className="vidadmin">
        <h3>Video links</h3>
        <p className="tool-lead">One link per line, written as <span className="mono">Title | https://…</span>. These appear in the Video tab of the unit you choose.</p>
        <div className="chips chips-inline">
          {UNITS.map((u) => (
            <button key={u.id} className={"chip" + (vidUnit === u.id ? " chip-on" : "")} onClick={() => setVidUnit(u.id)}>{u.n}. {u.short}</button>
          ))}
        </div>
        <textarea className="ta" rows={5} value={vidText} onChange={(e) => setVidText(e.target.value)}
          placeholder={"Countercurrent leaching walkthrough | https://youtu.be/..."} />
        <div className="gate-row">
          <button className="btn" onClick={saveVideos}>Save links</button>
          {saved && <span className="mono dim">{saved}</span>}
        </div>
      </section>

      <section className="solution-admin">
        <div className="admin-title-row">
          <div><span className="eyebrow mono">Facilitator tool</span><h3>Tutorial Solution Manager</h3></div>
          <span className="solution-rule">🔒 Students see solutions only after “Attempted”</span>
        </div>
        <p className="tool-lead">Select a unit and tutorial, then add or edit the worked solution. You can paste equations, steps, assumptions and final answers as plain text.</p>
        <div className="solution-picker">
          <label className="field"><span>Unit</span><select className="select" value={solUnit} onChange={(e)=>setSolUnit(e.target.value)}>{UNITS.map(u=><option key={u.id} value={u.id}>{u.n}. {u.title}</option>)}</select></label>
          <label className="field"><span>Tutorial</span><select className="select" value={solTut} onChange={(e)=>setSolTut(e.target.value)}>{(UNITS.find(u=>u.id===solUnit)?.tutorials || []).map((t,i)=><option key={t.id} value={t.id}>{t.ref || `Q${i+1}`} · {t.q.slice(0,70)}{t.q.length>70?'…':''}</option>)}</select></label>
        </div>
        <textarea className="ta solution-ta" rows={12} value={solText} onChange={(e)=>setSolText(e.target.value)} placeholder="Enter the worked solution here…" />
        <div className="gate-row"><button className="btn" onClick={saveSolution}>Save worked solution</button><button className="btn btn-ghost" onClick={()=>{const k=`${solUnit}.${solTut}`;setSolText(DEFAULT_SOLUTIONS[k]||'')}}>Restore starter solution</button>{solSaved&&<span className="mono dim">{solSaved}</span>}</div>
      </section>

      <p className="fineprint">
        Students identify themselves by typing a name and matric number — there is no password check, so this is
        suitable for formative monitoring, not for graded assessment. Records are stored in a shared space that
        the lecturer view can read, so keep confidential information out of it.
      </p>
    </div>
  );
}

/* ============================================================
   APP
   ============================================================ */

function App() {
  const [me, setMe] = useState(null);
  const [record, setRecord] = useState(null);
  const [active, setActive] = useState(UNITS[0].id);
  const [view, setView] = useState("landing");
  const [name, setName] = useState("");
  const [matric, setMatric] = useState("");
  const [videos, setVideos] = useState({});
  const [solutions, setSolutions] = useState({});
  const [booting, setBooting] = useState(true);
  const [navOpen, setNavOpen] = useState(false);
  const saveTimer = useRef(null);

  useEffect(() => {
    (async () => {
      const v = await sGet("ech3127:videos", true);
      if (v) { try { setVideos(JSON.parse(v)); } catch (e) {} }
      const sol = await sGet("ech3127:solutions", true);
      if (sol) { try { setSolutions(JSON.parse(sol)); } catch (e) {} }
      const raw = await sGet("ech3127:me", false);
      if (raw) {
        try {
          const m = JSON.parse(raw);
          const rec = await sGet("ech3127:student:" + m.matric, true);
          setMe(m);
          setRecord(rec ? migrate(JSON.parse(rec), m) : blankRecord(m.name, m.matric));
        } catch (e) {}
      }
      setBooting(false);
    })();
  }, []);

  function migrate(rec, m) {
    const base = blankRecord(rec.name || m.name, rec.matric || m.matric);
    UNITS.forEach((u) => {
      if (rec.units && rec.units[u.id]) base.units[u.id] = { ...base.units[u.id], ...rec.units[u.id] };
    });
    base.created = rec.created || Date.now();
    return base;
  }

  const persist = (rec) => {
    if (saveTimer.current) clearTimeout(saveTimer.current);
    saveTimer.current = setTimeout(() => {
      sSet("ech3127:student:" + rec.matric, JSON.stringify(rec), true);
    }, 1200);
  };

  const update = (fn) => {
    setRecord((prev) => {
      const copy = JSON.parse(JSON.stringify(prev));
      const next = fn(copy);
      next.updated = Date.now();
      persist(next);
      return next;
    });
  };

  const start = async () => {
    const n = name.trim(), mt = matric.trim().toUpperCase();
    if (!n || !mt) return;
    const m = { name: n, matric: mt };
    await sSet("ech3127:me", JSON.stringify(m), false);
    const existing = await sGet("ech3127:student:" + mt, true);
    const rec = existing ? migrate(JSON.parse(existing), m) : blankRecord(n, mt);
    await sSet("ech3127:student:" + mt, JSON.stringify(rec), true);
    setMe(m);
    setRecord(rec);
    setView("course");
  };

  const signOut = async () => {
    await sSet("ech3127:me", "", false);
    setMe(null); setRecord(null); setName(""); setMatric(""); setView("landing");
  };

  const goHome = () => setView("landing");
  const openStudio = () => { if (me && record) setView("course"); };

  const unit = UNITS.find((u) => u.id === active) || UNITS[0];

  return (
    <div className="app">
      <style>{CSS}</style>

      {booting ? (
        <div className="gate"><p className="mono dim">Loading the learning studio…</p></div>
      ) : view === "lecturer" ? (
        <div className="facilitator-shell">
          <div className="globalbar">
            <button className="navbrand" onClick={goHome}>← Home</button>
            <div><b>Facilitator Dashboard</b><span>ECH3127 · monitor learning progress</span></div>
          </div>
          <div className="wrap"><Lecturer videos={videos} setVideos={setVideos} solutions={solutions} setSolutions={setSolutions} onClose={goHome} /></div>
        </div>
      ) : view === "landing" ? (
        <div className="landing">
          <div className="landing-top">
            <span className="eyebrow mono">{COURSE.code} · Universiti Putra Malaysia</span>
            <button className="fac-btn" onClick={() => setView("lecturer")}>Facilitator Dashboard →</button>
          </div>
          <div className="landing-grid">
            <section className="landing-hero">
              <span className="hero-kicker">Interactive Learning Studio</span>
              <h1>{COURSE.title}</h1>
              <p>Explore principles, visual process diagrams, guided tutorials, self-marking quizzes and engineering calculators across six separation-process units.</p>
              <div className="unit-pills">{UNITS.map(u => <span key={u.id} style={{borderColor:ACCENT[u.id].a, color:ACCENT[u.id].a}}>{u.n}. {u.short}</span>)}</div>
              <StageStaircase progress={me && record ? overallPct(record) : 0} />
            </section>
            <section className="entry-card">
              {me && record ? (
                <>
                  <span className="eyebrow mono">Welcome back</span>
                  <h2>{record.name}</h2>
                  <p className="entry-matric mono">{record.matric}</p>
                  <div className="resume-progress"><strong>{Math.round(overallPct(record)*100)}%</strong><span>overall progress</span><Bar value={overallPct(record)} /></div>
                  <button className="btn btn-lg" onClick={openStudio}>Continue learning studio</button>
                  <button className="btn btn-ghost btn-lg" onClick={signOut}>Use a different student identity</button>
                </>
              ) : (
                <>
                  <span className="eyebrow mono">Student access</span>
                  <h2>Enter the studio</h2>
                  <p>Your progress is saved on this browser.</p>
                  <label className="in-lab">Name<input className="in" value={name} onChange={(e) => setName(e.target.value)} placeholder="As it appears on the class list" /></label>
                  <label className="in-lab">Matric number<input className="in" value={matric} onChange={(e) => setMatric(e.target.value)} placeholder="e.g. 214321" onKeyDown={(e) => e.key === "Enter" && start()} /></label>
                  <button className="btn btn-lg" onClick={start} disabled={!name.trim() || !matric.trim()}>Open learning studio</button>
                </>
              )}
              <div className="fac-card-mini">
                <b>Teaching this course?</b>
                <p>Open the facilitator dashboard to view class progress, quiz performance and video links.</p>
                <button className="linkbtn stronglink" onClick={() => setView("lecturer")}>Open facilitator dashboard</button>
              </div>
            </section>
          </div>
        </div>
      ) : !me || !record ? (
        <div className="gate"><button className="btn" onClick={goHome}>Return to home</button></div>
      ) : (
        <div className="shell">
          <aside className={"rail" + (navOpen ? " rail-open" : "")}>
            <div className="brand">
              <span className="mono code">{COURSE.code}</span>
              <h1>Physical<br />Separation<br />Processes</h1>
              <p className="mono dim tiny">{COURSE.instructor}</p>
              <div className="rail-primary-actions">
                <button className="homebtn" onClick={goHome}>⌂ Home</button>
                <button className="dashbtn" onClick={() => setView("lecturer")}>▦ Facilitator</button>
              </div>
            </div>

            <div className="cascade">
              {UNITS.map((u, i) => {
                const p = unitPct(record, u);
                return (
                  <button key={u.id} className={"stagebtn" + (u.id === active ? " stagebtn-on" : "")}
                    style={u.id === active ? {borderLeftColor:ACCENT[u.id].a, background:ACCENT[u.id].b} : {}}
                    onClick={() => { setActive(u.id); setNavOpen(false); }}>
                    <span className="stagenum mono" style={u.id === active ? {background:ACCENT[u.id].a,borderColor:ACCENT[u.id].a} : {}}>{u.n}</span>
                    <span className="stagetxt">
                      <b>{u.short}</b>
                      <i className="mono">{u.weeks}</i>
                      <Bar value={p} tone={u.id === active ? "top" : "bot"} />
                    </span>
                    <span className="stagepct mono">{Math.round(p * 100)}</span>
                    {i < UNITS.length - 1 && <span className="connector" />}
                  </button>
                );
              })}
            </div>

            <div className="railfoot">
              <StageStaircase progress={overallPct(record)} compact />
              <div className="whoami"><b>{record.name}</b><span className="mono dim">{record.matric} · {Math.round(overallPct(record) * 100)}% complete</span></div>
              <div className="railbtns"><button className="linkbtn" onClick={goHome}>Home</button><button className="linkbtn" onClick={signOut}>Sign out</button></div>
            </div>
          </aside>

          <main className="main" style={{'--unit-accent':ACCENT[unit.id].a,'--unit-soft':ACCENT[unit.id].b}}>
            <div className="mobile-topbar"><button className="menubtn" onClick={() => setNavOpen((o) => !o)}>{navOpen ? "Close" : "Units"}</button><button className="menubtn menu-home" onClick={goHome}>Home</button><button className="menubtn menu-fac" onClick={() => setView("lecturer")}>Facilitator</button></div>
            <UnitView unit={unit} record={record} update={update} videos={videos} solutions={solutions} />
            <footer className="foot"><span className="mono dim">{COURSE.assessment} · {COURSE.classes}</span><span className="mono dim">{COURSE.outcomes.length} course outcomes · {UNITS.reduce((sum, u) => sum + u.quiz.length, 0)} quiz questions</span></footer>
          </main>
        </div>
      )}
    </div>
  );
}

/* ============================================================
   STYLES
   ============================================================ */

const CSS = `
@import url('https://fonts.googleapis.com/css2?family=IBM+Plex+Mono:wght@400;500&family=IBM+Plex+Sans+Condensed:wght@600;700&family=IBM+Plex+Sans:wght@400;500;600&display=swap');

.app{
  --paper:#F4F7FB; --grid:#E2EAF1; --surface:#FFFFFF;
  --ink:#10243A; --ink2:#36536B; --ink3:#71889A;
  --top:#F59E0B; --top-soft:#FFF1C7;
  --bot:#087F8C; --bot-soft:#DDF6F7;
  --bad:#A3382F; --bad-soft:#F7E4E1;
  --line:#C9D4DB;
  --disp:"IBM Plex Sans Condensed",-apple-system,Segoe UI,sans-serif;
  --body:"IBM Plex Sans",-apple-system,Segoe UI,sans-serif;
  --mono:"IBM Plex Mono",ui-monospace,Menlo,monospace;
  font-family:var(--body); color:var(--ink); background:var(--paper);
  background-image:linear-gradient(var(--grid) 1px,transparent 1px),linear-gradient(90deg,var(--grid) 1px,transparent 1px);
  background-size:28px 28px; min-height:100vh; line-height:1.55; font-size:17px;
  -webkit-font-smoothing:antialiased;
}
.app *{box-sizing:border-box}
.app h1,.app h2,.app h3,.app h4{font-family:var(--disp); font-weight:700; letter-spacing:-.01em; margin:0}
.mono{font-family:var(--mono); font-size:.76rem; letter-spacing:.02em}
.dim{color:var(--ink3)}
.tiny{font-size:.68rem}
.eyebrow{text-transform:uppercase; letter-spacing:.12em; color:var(--bot); font-weight:500}
.strong{font-weight:600}
.app button{font-family:inherit; cursor:pointer}
.app button:focus-visible,.app input:focus-visible,.app textarea:focus-visible{outline:2px solid var(--bot); outline-offset:2px}

/* gate */
.gate{min-height:100vh; display:grid; place-items:center; padding:24px}
.gatecard{background:var(--surface); border:1px solid var(--line); max-width:430px; width:100%; padding:30px; box-shadow:0 1px 0 var(--line),0 18px 40px -28px rgba(19,33,43,.4)}
.gatecard h1{font-size:2rem; line-height:1.05; margin:8px 0 10px}
.gate-sub{color:var(--ink2); font-size:.92rem; margin:0 0 6px}
.gate-inner{min-height:auto; padding:40px 0}
.in-lab{display:block; margin:14px 0 0; font-size:.82rem; font-weight:600; color:var(--ink2)}
.in{display:block; width:100%; margin-top:5px; padding:10px 12px; border:1px solid var(--line); background:var(--paper); font-family:var(--body); font-size:.95rem; color:var(--ink)}
.gate-row{display:flex; gap:10px; align-items:center; flex-wrap:wrap; margin-top:14px}

/* buttons */
.btn{background:var(--bot); color:#fff; border:1px solid var(--bot); padding:9px 16px; font-size:.85rem; font-weight:600; letter-spacing:.01em; transition:background .15s}
.btn:hover:not(:disabled){background:#0B5462}
.btn:disabled{opacity:.4; cursor:not-allowed}
.btn-lg{width:100%; margin-top:18px; padding:12px}
.btn-ghost{background:transparent; color:var(--bot); border-color:var(--line)}
.btn-ghost:hover:not(:disabled){background:var(--bot-soft)}
.btn-done{color:var(--ink3); border-color:var(--line); background:var(--paper)}
.linkbtn{background:none; border:none; color:var(--ink3); font-size:.76rem; font-family:var(--mono); text-decoration:underline; text-underline-offset:3px; padding:4px 0}
.linkbtn:hover{color:var(--bot)}
.fineprint{font-size:.76rem; color:var(--ink3); line-height:1.5; margin:14px 0 0}
.warn{background:var(--bad-soft); border-left:3px solid var(--bad); padding:8px 12px; font-size:.83rem; color:var(--bad); margin:12px 0}

/* staircase */
.stair{width:100%; height:auto; display:block; margin:16px 0; background:var(--surface); border:1px solid var(--line)}
.stair-sm{margin:0 0 12px}
.stair-box{fill:none; stroke:var(--line); stroke-width:1}
.stair-grid{stroke:var(--grid); stroke-width:1}
.stair-op{stroke:var(--ink3); stroke-width:1.2; stroke-dasharray:3 3}
.stair-eq{fill:none; stroke:var(--bot); stroke-width:1.6}
.stair-step{stroke:var(--top); stroke-width:2.4; stroke-linecap:square}
.stair-lab{font-family:var(--mono); font-size:7px; fill:var(--ink3)}

/* shell */
.shell{display:grid; grid-template-columns:270px 1fr; min-height:100vh; align-items:start}
.wrap{max-width:1140px; margin:0 auto; padding:24px}
.rail{position:sticky; top:0; height:100vh; overflow-y:auto; background:var(--surface); border-right:1px solid var(--line); padding:24px 18px; display:flex; flex-direction:column; gap:22px}
.brand .code{display:inline-block; background:var(--ink); color:var(--paper); padding:3px 7px; letter-spacing:.1em}
.brand h1{font-size:1.5rem; line-height:1.02; margin:10px 0 6px; letter-spacing:-.02em}
.cascade{display:flex; flex-direction:column; gap:2px; flex:1}
.stagebtn{position:relative; display:grid; grid-template-columns:26px 1fr auto; gap:10px; align-items:center; text-align:left; background:none; border:none; border-left:2px solid var(--line); padding:9px 8px 9px 12px; transition:background .15s}
.stagebtn:hover{background:var(--paper)}
.stagebtn-on{background:var(--bot-soft); border-left-color:var(--bot)}
.stagenum{width:22px; height:22px; display:grid; place-items:center; border:1px solid var(--line); color:var(--ink2); background:var(--surface)}
.stagebtn-on .stagenum{background:var(--bot); color:#fff; border-color:var(--bot)}
.stagetxt{display:block; min-width:0}
.stagetxt b{display:block; font-family:var(--disp); font-size:.95rem}
.stagetxt i{display:block; font-style:normal; color:var(--ink3); margin-bottom:4px}
.stagepct{color:var(--ink3); font-variant-numeric:tabular-nums}
.stagebtn-on .stagepct{color:var(--bot); font-weight:500}
.railfoot{border-top:1px solid var(--line); padding-top:14px}
.whoami b{font-family:var(--disp); display:block; font-size:.95rem}
.whoami span{display:block; margin-top:2px}
.railbtns{display:flex; gap:14px; margin-top:10px}
.menubtn{display:none}

/* bars */
.bar{height:4px; background:var(--grid); overflow:hidden}
.bar-fill{display:block; height:100%; transition:width .45s cubic-bezier(.2,.8,.3,1)}
.bar-bot{background:var(--bot)}
.bar-top{background:var(--top)}
.bar-warn{background:var(--bad)}

/* main */
.main{padding:30px 34px 40px; max-width:900px}
.unithead{display:flex; justify-content:space-between; gap:28px; align-items:flex-start; flex-wrap:wrap}
.unithead h2{font-size:2.1rem; line-height:1.05; margin:6px 0 8px; letter-spacing:-.025em}
.blurb{color:var(--ink2); max-width:52ch; margin:0}
.unithead-prog{min-width:150px}
.pctbig{display:block; font-family:var(--disp); font-size:1.9rem; line-height:1; margin:2px 0 6px; color:var(--bot)}
.outcomes{list-style:none; padding:0; margin:22px 0 0; display:grid; gap:6px; border-top:1px solid var(--line); padding-top:16px}
.outcomes li{position:relative; padding-left:18px; font-size:.86rem; color:var(--ink2)}
.outcomes li::before{content:"→"; position:absolute; left:0; color:var(--top); font-family:var(--mono)}

.tabs{display:flex; gap:0; margin:24px 0 20px; border-bottom:1px solid var(--line); flex-wrap:wrap}
.tab{background:none; border:none; border-bottom:2px solid transparent; padding:9px 14px 9px 0; margin-right:16px; font-family:var(--disp); font-size:.98rem; font-weight:600; color:var(--ink3); display:flex; align-items:baseline; gap:7px}
.tab:hover{color:var(--ink)}
.tab-on{color:var(--ink); border-bottom-color:var(--top)}
.tab i{font-style:normal; color:var(--ink3); font-weight:400}
.tab-on i{color:var(--top)}

/* notes */
.note{background:var(--surface); border:1px solid var(--line); margin-bottom:8px}
.note-open{border-color:var(--bot)}
.note-head{width:100%; display:grid; grid-template-columns:22px 1fr 22px; gap:12px; align-items:center; background:none; border:none; padding:13px 16px; text-align:left}
.note-head h3{font-size:1.02rem; font-weight:600}
.tick{width:18px; height:18px; border:1px solid var(--line); display:grid; place-items:center; font-size:.7rem; color:transparent}
.tick-on{background:var(--bot); border-color:var(--bot); color:#fff}
.caret{font-style:normal; font-family:var(--mono); color:var(--ink3); text-align:right}
.note-body{padding:0 16px 18px 50px; border-top:1px solid var(--grid)}
.note-body p{margin:12px 0; color:var(--ink2)}
.note-body ul{margin:12px 0; padding-left:18px}
.note-body li{margin:5px 0; color:var(--ink2)}
.eq{background:var(--paper); border-left:3px solid var(--bot); padding:10px 14px; margin:14px 0}
.eq code{font-family:var(--mono); font-size:.86rem; color:var(--ink); display:block}
.eq em{display:block; font-style:normal; font-family:var(--mono); font-size:.72rem; color:var(--ink3); margin-top:4px}
.keybox{background:var(--top-soft); border-left:3px solid var(--top); padding:12px 14px; margin:16px 0}
.keybox-tag{font-family:var(--mono); font-size:.68rem; text-transform:uppercase; letter-spacing:.12em; color:#8A6209}
.keybox p{margin:5px 0 0; color:#4A3A0C}
.tblwrap{overflow-x:auto; margin:14px 0}
.tblwrap table{border-collapse:collapse; width:100%; font-size:.83rem}
.tblwrap th{text-align:left; font-family:var(--disp); border-bottom:1.5px solid var(--ink); padding:7px 10px 7px 0; white-space:nowrap}
.tblwrap td{border-bottom:1px solid var(--grid); padding:7px 10px 7px 0; color:var(--ink2); vertical-align:top}

/* tutorials */
.tuts{display:grid; gap:10px}
.tut{background:var(--surface); border:1px solid var(--line); padding:14px 16px}
.tut-head{display:grid; grid-template-columns:auto 1fr; gap:14px; align-items:start}
.qnum{background:var(--ink); color:var(--paper); padding:3px 7px; white-space:nowrap}
.tut-head p{margin:0; color:var(--ink2); font-size:.9rem}
.tut-foot{display:flex; justify-content:space-between; gap:10px; margin-top:12px; flex-wrap:wrap; align-items:center}
.marks{display:flex; gap:6px}
.mark{background:var(--paper); border:1px solid var(--line); color:var(--ink3); padding:5px 11px; font-size:.76rem; font-family:var(--mono)}
.mark-on{background:var(--bot-soft); border-color:var(--bot); color:var(--bot)}
.mark-good{background:var(--top-soft); border-color:var(--top); color:#8A6209}
.tut-hint{margin-top:12px; padding:11px 14px; background:var(--paper); border-left:3px solid var(--top)}
.tut-hint p{margin:0 0 6px; font-size:.85rem; color:var(--ink2)}
.ansline{color:var(--bot)}

/* quiz */
.quiz,.quizdone{background:var(--surface); border:1px solid var(--line); padding:22px}
.quizbar{display:flex; justify-content:space-between; margin-bottom:8px}
.qtext{font-size:1.15rem; line-height:1.35; margin:18px 0 16px}
.opts{display:grid; gap:7px}
.opt{display:grid; grid-template-columns:24px 1fr; gap:12px; align-items:start; text-align:left; background:var(--paper); border:1px solid var(--line); padding:11px 14px; font-size:.9rem; color:var(--ink); transition:border-color .12s,background .12s}
.opt:hover:not(:disabled){border-color:var(--bot); background:var(--bot-soft)}
.opt i{font-style:normal; color:var(--ink3)}
.opt-right{background:var(--bot-soft); border-color:var(--bot)}
.opt-wrong{background:var(--bad-soft); border-color:var(--bad)}
.opt-dim{opacity:.45}
.explain{margin-top:16px; padding:14px 16px; border-left:3px solid var(--bot); background:var(--paper)}
.explain-no{border-left-color:var(--bad)}
.explain b{font-family:var(--disp)}
.explain p{margin:6px 0 12px; font-size:.88rem; color:var(--ink2)}
.score{display:flex; align-items:baseline; gap:14px; border-bottom:1px solid var(--line); padding-bottom:12px}
.score span{font-family:var(--disp); font-size:2.4rem; line-height:1}
.score em{font-style:normal; font-family:var(--mono); color:var(--bot); font-size:1rem}
.reviewlist{list-style:none; padding:0; margin:16px 0}
.reviewlist li{display:grid; grid-template-columns:20px 1fr; gap:12px; padding:11px 0; border-bottom:1px solid var(--grid)}
.reviewlist span{font-family:var(--mono)}
.reviewlist .ok span{color:var(--bot)}
.reviewlist .no span{color:var(--bad)}
.reviewlist b{font-size:.88rem; font-weight:600}
.reviewlist p{margin:4px 0 0; font-size:.82rem; color:var(--ink2)}

/* tools */
.toolhead{font-size:1.25rem; margin-bottom:12px}
.tool{background:var(--surface); border:1px solid var(--line); padding:20px}
.tool-lead{color:var(--ink2); font-size:.88rem; margin:0 0 16px; max-width:62ch}
.grid2{display:grid; grid-template-columns:repeat(2,1fr); gap:12px}
.grid3{display:grid; grid-template-columns:repeat(3,1fr); gap:12px}
.field span{display:block; font-size:.75rem; font-weight:600; color:var(--ink2); margin-bottom:4px}
.field-in{display:flex; align-items:center; border:1px solid var(--line); background:var(--paper)}
.field-in input{flex:1; min-width:0; border:none; background:none; padding:8px 10px; font-family:var(--mono); font-size:.86rem; color:var(--ink)}
.field-in i{font-style:normal; font-family:var(--mono); font-size:.7rem; color:var(--ink3); padding-right:9px; white-space:nowrap}
.outs{display:grid; grid-template-columns:repeat(auto-fit,minmax(150px,1fr)); gap:1px; background:var(--line); border:1px solid var(--line); margin-top:18px}
.out{background:var(--surface); padding:11px 13px}
.out span{display:block; font-size:.72rem; color:var(--ink3); margin-bottom:3px}
.out strong{font-family:var(--mono); font-size:1rem; font-weight:500}
.out i{font-style:normal; font-size:.72rem; color:var(--ink3)}
.out-big{background:var(--bot-soft)}
.out-big strong{color:var(--bot); font-size:1.2rem}
.chipset{margin-bottom:14px}
.chipset-lab{display:block; font-family:var(--mono); font-size:.7rem; text-transform:uppercase; letter-spacing:.1em; color:var(--ink3); margin-bottom:7px}
.chips{display:flex; flex-wrap:wrap; gap:6px}
.chips-inline{margin:10px 0}
.chip{background:var(--paper); border:1px solid var(--line); padding:6px 12px; font-size:.8rem; color:var(--ink2)}
.chip:hover{border-color:var(--bot)}
.chip-on{background:var(--ink); border-color:var(--ink); color:var(--paper)}
.result{border-top:1px solid var(--line); padding-top:14px}
.reslist{list-style:none; padding:0; margin:8px 0 0}
.reslist li{padding:9px 13px; background:var(--top-soft); border-left:3px solid var(--top); margin-bottom:5px; font-size:.9rem}
.lle-wrap{display:grid; grid-template-columns:320px 1fr; gap:22px; align-items:start}
.tri{width:100%; height:auto; background:var(--paper); border:1px solid var(--line)}
.tri-frame{fill:none; stroke:var(--ink2); stroke-width:1.2}
.tri-grid{stroke:var(--grid); stroke-width:1}
.tri-env{fill:none; stroke:var(--ink3); stroke-width:1.2; stroke-dasharray:4 3}
.tri-mix{stroke:var(--ink2); stroke-width:1; stroke-dasharray:2 2}
.pt-f{fill:var(--bot)}
.pt-s{fill:var(--top)}
.pt-m{fill:var(--bad)}
.tri-lab{font-family:var(--disp); font-size:11px; fill:var(--ink)}
.tri-ax{font-family:var(--mono); font-size:8px; fill:var(--ink3)}
.tri-note{font-family:var(--mono); font-size:7px; fill:var(--ink3)}
.dry-const{stroke:var(--bot); stroke-width:2}
.dry-fall{stroke:var(--top); stroke-width:2}
.dry-xc{stroke:var(--ink3); stroke-width:1; stroke-dasharray:3 3}
.steamtbl{margin-top:16px; border-top:1px solid var(--line); padding-top:10px}
.steamtbl summary{font-family:var(--mono); font-size:.78rem; color:var(--bot); cursor:pointer}

/* videos + empty */
.empty{background:var(--surface); border:1px dashed var(--line); padding:28px; text-align:center}
.empty h4{font-size:1.05rem; margin-bottom:6px}
.empty p{color:var(--ink3); font-size:.87rem; margin:0}
.vidlist{list-style:none; padding:0; margin:0; display:grid; gap:8px}
.vidlist li{background:var(--surface); border:1px solid var(--line); padding:12px 15px}
.vidlist a{font-family:var(--disp); font-weight:600; color:var(--bot); text-decoration:none; display:block}
.vidlist a:hover{text-decoration:underline}
.vidlist span{display:block; margin-top:3px; word-break:break-all}

/* lecturer */
.lect{background:var(--surface); border:1px solid var(--line); padding:26px}
.lecthead{display:flex; justify-content:space-between; align-items:flex-start; gap:16px; flex-wrap:wrap; border-bottom:1px solid var(--line); padding-bottom:16px; margin-bottom:20px}
.lecthead h2{font-size:1.7rem; margin-top:4px}
.lectbtns{display:flex; gap:8px; flex-wrap:wrap}
.statrow{display:grid; grid-template-columns:repeat(auto-fit,minmax(130px,1fr)); gap:1px; background:var(--line); border:1px solid var(--line); margin-bottom:20px}
.stat{background:var(--surface); padding:13px 15px}
.stat span{display:block; font-size:.72rem; color:var(--ink3)}
.stat strong{font-family:var(--disp); font-size:1.5rem}
.stat-wide strong{font-size:1.15rem; color:var(--bad)}
.unitavgs{display:grid; gap:7px; margin-bottom:22px}
.unitavg{display:grid; grid-template-columns:130px 1fr 40px; gap:12px; align-items:center}
.unitavg i{font-style:normal; text-align:right; color:var(--ink3)}
.tblwrap-scroll{max-height:420px; overflow:auto}
.lecttbl th{position:sticky; top:0; background:var(--surface); z-index:1}
.sortable{cursor:pointer; user-select:none}
.sortable:hover{color:var(--bot)}
.cell{text-align:right; padding-right:14px !important}
.cell-low{color:var(--bad)}
.cell-hi{color:var(--bot)}
.vidadmin{border-top:1px solid var(--line); margin-top:26px; padding-top:20px}
.vidadmin h3{font-size:1.15rem; margin-bottom:8px}
.ta{width:100%; border:1px solid var(--line); background:var(--paper); padding:11px 13px; font-family:var(--mono); font-size:.82rem; color:var(--ink); resize:vertical}

.foot{display:flex; justify-content:space-between; gap:16px; flex-wrap:wrap; border-top:1px solid var(--line); margin-top:36px; padding-top:14px}

@media (max-width:900px){
  .shell{grid-template-columns:1fr}
  .rail{position:static; height:auto; border-right:none; border-bottom:1px solid var(--line); display:none}
  .rail-open{display:flex}
  .menubtn{display:inline-block; background:var(--ink); color:var(--paper); border:none; padding:8px 16px; font-family:var(--mono); font-size:.78rem; margin-bottom:18px}
  .main{padding:20px 18px 34px}
  .unithead h2{font-size:1.6rem}
  .grid3,.grid2{grid-template-columns:1fr 1fr}
  .lle-wrap{grid-template-columns:1fr}
  .wrap{padding:14px}
  .lect{padding:18px}
}
@media (prefers-reduced-motion:reduce){
  .app *{transition:none !important; animation:none !important}
}


.f-head{font-family:var(--disp);font-size:14px;font-weight:700;fill:#173247}.f-box{font-family:var(--disp);font-size:12px;font-weight:700;fill:#173247}.f-sub{font-family:var(--body);font-size:10px;fill:#607586}.f-lab{font-family:var(--mono);font-size:10px;font-weight:600;fill:#29465E}
.solution-admin{border-top:4px solid #6D4AC4;margin-top:26px;padding:22px;background:linear-gradient(135deg,#FBF9FF,#F2FBFC);border-radius:0 0 14px 14px}.admin-title-row{display:flex;justify-content:space-between;gap:16px;align-items:center;margin-bottom:8px}.admin-title-row h3{font-size:1.35rem}.solution-rule{font-size:.76rem;background:#F0EAFE;color:#5F3DB0;border:1px solid #D9CDF7;border-radius:999px;padding:6px 10px;font-weight:700}.solution-picker{display:grid;grid-template-columns:1fr 1.6fr;gap:12px;margin:14px 0}.select{width:100%;padding:9px 10px;border:1px solid var(--line);background:#fff;color:var(--ink);font-family:var(--body);font-size:.82rem}.solution-ta{background:#fff;min-height:240px}.solution-admin .gate-row{align-items:center}
/* vibrant facilitator + visual learning upgrades */
.landing{min-height:100vh;padding:28px 5vw 48px;background:radial-gradient(circle at 85% 10%,#DFF7FF 0,transparent 26%),radial-gradient(circle at 8% 82%,#FFF0C9 0,transparent 28%),linear-gradient(135deg,#F8FBFF,#F4F6FF)}
.landing-top{max-width:1180px;margin:0 auto 26px;display:flex;justify-content:space-between;gap:18px;align-items:center}
.fac-btn{border:none;background:linear-gradient(135deg,#6D4AC4,#0F7B8A);color:#fff;padding:11px 18px;border-radius:999px;font-weight:700;box-shadow:0 8px 24px rgba(57,64,142,.18)}
.landing-grid{max-width:1180px;margin:auto;display:grid;grid-template-columns:minmax(0,1.45fr) minmax(330px,.7fr);gap:28px;align-items:start}
.landing-hero{padding:36px 38px;background:rgba(255,255,255,.9);border:1px solid #D8E3EC;border-radius:24px;box-shadow:0 24px 70px -45px rgba(22,50,76,.45)}
.hero-kicker{display:inline-block;background:linear-gradient(90deg,#6D4AC4,#0F7B8A);color:white;border-radius:999px;padding:6px 12px;font-family:var(--mono);font-size:.72rem;text-transform:uppercase;letter-spacing:.08em}
.landing-hero h1{font-size:3.35rem;line-height:.98;margin:18px 0 14px;max-width:12ch;color:#132B45}
.landing-hero>p{font-size:1.05rem;color:var(--ink2);max-width:62ch}
.unit-pills{display:flex;flex-wrap:wrap;gap:8px;margin:20px 0}.unit-pills span{background:#fff;border:1.5px solid;padding:6px 10px;border-radius:999px;font-family:var(--mono);font-size:.73rem;font-weight:600}
.entry-card{background:#fff;border:1px solid #D8E3EC;border-radius:20px;padding:28px;box-shadow:0 20px 55px -38px rgba(22,50,76,.5)}.entry-card h2{font-size:1.8rem;margin:5px 0}.entry-card>p{color:var(--ink2)}
.entry-matric{font-size:.9rem!important}.resume-progress{margin:18px 0;padding:16px;border-radius:14px;background:linear-gradient(135deg,#E7F7FA,#FFF5D8)}.resume-progress strong{display:block;font-size:2rem;font-family:var(--disp);color:#087F8C}.resume-progress span{display:block;color:var(--ink3);margin-bottom:8px}
.fac-card-mini{margin-top:24px;padding-top:18px;border-top:1px solid var(--line)}.fac-card-mini p{font-size:.84rem;color:var(--ink3);margin:4px 0 8px}.stronglink{font-weight:700;color:#6D4AC4}
.globalbar{position:sticky;top:0;z-index:20;background:linear-gradient(90deg,#132B45,#0F7B8A);color:#fff;padding:12px 24px;display:flex;align-items:center;gap:18px;box-shadow:0 4px 16px rgba(0,0,0,.12)}.globalbar div{display:flex;flex-direction:column}.globalbar span{font-size:.75rem;opacity:.75}.navbrand{background:#fff;color:#153048;border:none;border-radius:999px;padding:7px 13px;font-weight:700}
.rail-primary-actions{display:grid;grid-template-columns:1fr 1fr;gap:7px;margin-top:14px}.homebtn,.dashbtn{border:0;padding:8px 9px;border-radius:8px;font-size:.72rem;font-weight:700}.homebtn{background:#EFF5FA;color:#29465E}.dashbtn{background:linear-gradient(135deg,#6D4AC4,#0F7B8A);color:#fff}
.hero-figure-wrap{margin:20px 0 10px}.hero-figure-wrap .fig{box-shadow:0 15px 30px -25px rgba(15,55,74,.45)}
.fig{background:#fff;border:2px solid;border-radius:16px;overflow:hidden;margin:18px 0}.fig-top{padding:9px 14px!important;color:#fff!important;font-family:var(--disp);font-size:1rem;font-weight:700}.fig-body{padding:10px 12px;background:linear-gradient(180deg,#fff,#FAFCFF)}.fig-body svg{width:100%;height:auto;display:block}.fig-cap{padding:9px 14px 12px;color:var(--ink2);font-size:.78rem;border-top:1px solid var(--grid)}
.unithead{background:linear-gradient(135deg,var(--unit-soft),#fff 70%);border-left:6px solid var(--unit-accent);padding:20px 22px;border-radius:14px}.unithead .eyebrow{color:var(--unit-accent)}.pctbig{color:var(--unit-accent)!important}.tab-on{border-bottom-color:var(--unit-accent)!important;color:var(--unit-accent)!important}.note-open{border-color:var(--unit-accent)!important;box-shadow:0 8px 22px -20px var(--unit-accent)}
.tutorial-intro{display:grid;grid-template-columns:1fr auto;gap:18px;padding:18px 20px;background:linear-gradient(135deg,#EAF9FC,#FFF1D0);border:1px solid #CAE5E9;border-radius:14px;margin-bottom:14px}.tutorial-intro h3{font-size:1.25rem;margin:3px 0}.tutorial-intro p{margin:0;color:var(--ink2)}.unlock-legend{align-self:center;white-space:nowrap;font-family:var(--mono);font-size:.73rem;color:var(--ink2)}.unlock-legend span{display:inline-grid;place-items:center;width:23px;height:23px;border-radius:50%;background:#0F7B8A;color:#fff;font-weight:700}.unlock-legend b{padding:0 4px;color:#C08A14}
.tut-attempted{border-left:4px solid #0F7B8A}.tut-actions{display:flex;gap:7px;flex-wrap:wrap}.btn-solution{background:linear-gradient(135deg,#6D4AC4,#0F7B8A);border-color:transparent;color:#fff}.btn-locked{background:#EEF1F4!important;color:#8695A1!important;border-color:#D8E0E6!important}.worked-solution{margin-top:14px;border:1px solid #BFDDE2;background:#F7FCFD;border-radius:10px;overflow:hidden}.solution-head{display:flex;justify-content:space-between;gap:12px;background:#0F7B8A;color:white;padding:9px 12px}.solution-head span{font-family:var(--disp);font-weight:700}.solution-head i{font-style:normal;opacity:.78}.worked-solution pre{white-space:pre-wrap;font-family:var(--body);font-size:.88rem;line-height:1.65;margin:0;padding:16px;color:#24455B}
.mobile-topbar{display:flex;gap:8px;margin-bottom:18px}.menu-home{background:#355B72!important}.menu-fac{background:#6D4AC4!important}
.lect{border-radius:16px;box-shadow:0 20px 50px -42px rgba(20,50,80,.7)}.statrow{border-radius:10px;overflow:hidden}.stat:nth-child(1){background:#E9F7FF}.stat:nth-child(2){background:#E9F9F1}.stat:nth-child(3){background:#FFF4D8}.stat:nth-child(4){background:#F6EAFE}.unitavg{padding:7px 9px;border-radius:8px;background:#F8FAFC}
@media(max-width:900px){.landing-grid{grid-template-columns:1fr}.landing-hero h1{font-size:2.5rem}.landing-hero{padding:26px 22px}.landing-top{align-items:flex-start}.tutorial-intro{grid-template-columns:1fr}.unlock-legend{white-space:normal}.rail-primary-actions{grid-template-columns:1fr 1fr}.mobile-topbar{display:flex}}
`;

const root = ReactDOM.createRoot(document.getElementById("root"));
root.render(<App />);

</script>
</body>
</html>
