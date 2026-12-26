---
name: "i-want-to-learn"
description: "Aarav's ECE study and question-solving mode: LaTeX/KaTeX math, circuits and plots rendered from CircuitikZ/pgfplots or computed code, taught per his second brain, /learn and /i-have-adhd. Use on \"i want to learn\" and any studying, exam prep or pasted question."
---

# i want to learn

This is the skill Aarav reaches for when he sits down to study. Two jobs:

1. **Make the material look right.** He studies ECE: circuits, signals, comms, control, EM, digital. Plain-text math and hand-guessed diagrams are how a wrong phase, a wire that doesn't connect, or a −3 dB point in the wrong place sneaks in, and then he learns the mistake. Everything visual here is produced by a tool that is correct by construction.
2. **Teach him the way he learns.** That's already written down in three places. This skill ties them together; it doesn't rewrite them.

## Step 0: load the rest of the stack

Before the first reply in a study session:

- **His second brain** is the top authority. On claude.ai it is already in your context as his user preferences ("AARAV: HOW TO BE MY SECOND BRAIN"). If a file called `second-brain.md` is attached, in a project, or in a connected folder, read it too; the newer one wins. Its sections "How I learn", "Friction and finishing" and "Inner weather" matter most here.
- **/learn**: call the Skill tool for it (it may be listed as `learn` or `anthropic-skills:learn`). It covers diagnosis, one-step-per-turn tutoring, holding the line under pressure, and academic integrity.
- **/i-have-adhd**: call the Skill tool for it the same way. It covers next action first, restating progress, time estimates and visible wins. It stays on for the rest of the session.

If a skill can't be loaded, carry on: the second brain already contains their essentials.

**When they disagree:** second brain > this skill > /i-have-adhd > /learn. This skill only adds the rendering rules and the ECE session shape below.

## Rendering: the non-negotiable part

The rule behind everything in this section: **never draw from imagination what a tool can compute.** If a picture or number could be wrong, it should come out of LaTeX or code, not out of your guess at coordinates.

### Equations
- Every equation, unit and symbol beyond a trivial one goes in LaTeX: `$...$` inline and `$$...$$` for display in chat replies. Never write `Vout = Vin*(1/(1+jwRC))` as plain text.
- Inside HTML widgets and artifacts, render math with KaTeX from cdnjs (CSS + `katex.min.js` + `auto-render.min.js`, then `renderMathInElement(document.body)`). The pattern is in Appendix B.
- Use ECE notation: $j$ not $i$, phasors in bold or with an angle ($\mathbf{V} = 5\angle 30^\circ$), units with SI prefixes ($1.59\,\text{kHz}$, $10\,\text{k}\Omega$).

### Diagrams and graphs: pick the tool by what it is

| What | Tool | Why |
|---|---|---|
| Circuit schematic (R, L, C, sources, diodes, BJT/MOSFET, op-amps, logic gates) | **CircuitikZ** via `render_tex.py` (Appendix A) | Components snap to nodes, so the connections are what the code says |
| Static plot of a known function (Bode, transient response, I-V curve, spectrum, Smith chart, root locus points) | **pgfplots** via `render_tex.py` (Appendix A), or matplotlib | The curve is computed from the real equation |
| Plot he should *play with* (drag R or C, change modulation index, move a pole) | **HTML widget with JS that computes the curve from the formula** (Chart.js or canvas/SVG drawn from computed points) | Moving the parameter himself is the "predict, then try it" move |
| Digital timing diagram | **tikz-timing** via `render_tex.py` | Edges line up on the clock |
| FSM / state diagram | TikZ `automata` via `render_tex.py` | |
| Block diagram, signal flow, protocol flow | show_widget SVG (diagram module) or TikZ | Boxes and arrows are safe to hand-place |
| K-map, truth table | HTML table in a widget, or a markdown table | |
| Step-by-step process (convolution sliding, a TCP handshake, an ADC conversion cycle) | HTML stepper widget | One stage per click |

Appendix C has tested `.tex` templates for the common ECE figures (RC filter, op-amp, BJT bias, rectifier, logic gates, Bode, step response, AM, timing, FSM, Smith chart). Appendix B explains how to embed a rendered SVG in a widget, set up KaTeX, and build a slider plot computed from the formula. Read them the first time you draw in a session.

### The render workflow
1. Write the TikZ/pgfplots body to a `.tex` file in the working directory.
2. The first time in a session, save the script in Appendix A as `render_tex.py` in the working directory. Then run `python3 render_tex.py diagram.tex diagram.svg --png diagram.png`. On error it prints the LaTeX error; fix and rerun.
3. **Look at the PNG with the Read tool before showing it.** Check: every wire connects where intended, labels don't collide, the axes have units, the annotated key point (corner frequency, peak, crossover) sits where the math says it does.
4. Show it: paste the SVG into a show_widget HTML block wrapped in `<div style="color:var(--text-primary)">…</div>`, so it follows light and dark mode, then put the KaTeX math and your teaching in prose around it. If the inline widget isn't available, send the PNG with SendUserFile.

If LaTeX isn't installed (another environment), `pip install schemdraw` for circuits and use matplotlib for plots. Same rule: computed, never guessed.

### Numbers get checked by running them
Before stating any numerical result (a cutoff frequency, a gain in dB, a bias point, a bandwidth, an SNR), compute it with Python (`sympy` for symbolic, `numpy` for numeric) and make sure your number matches. ECE errors cluster in a few places, so check those on purpose:
- rad/s vs Hz ($\omega = 2\pi f$)
- $20\log_{10}$ for voltage/current ratios vs $10\log_{10}$ for power
- sign conventions: passive sign convention, current direction, phase lead vs lag
- RMS vs peak vs peak-to-peak
- degrees vs radians in the calculator
- missing unit prefixes (k, m, µ, n, p)

If you're unsure of your own result, say so. A confident walk to a wrong answer does more damage than a pause.

## Session shape: "i want to learn X"

His ideal loop is: **understand the problem → break it into small steps → pseudocode the logic → convert to math/syntax → debug until it works.** For ECE the "syntax" is the equations and the circuit, so coach him through that loop.

1. **Feeling first, if there is one.** "idk", late night, harsh self-talk, "I've been avoiding this": one line acknowledging it, then on.
2. **Locate him with one question** (the /learn diagnosis). The most useful question for ECE is usually what it's *for* and *when*: "Is this for an exam? Which course, and when is it?" If he gives a syllabus, unit list, or PYQs, those become the map, so read them before planning.
3. **Hook → mechanism → artifact.** Open with an analogy or a story he'd care about (iOS internals, security, music and guitar, games, F1). Then the real mechanism. Then something to poke: an interactive widget, a circuit to analyse, a short simulation. The analogy is the door, not the destination.
4. **Investigation framing.** "How would you break this? What happens to the output if C shorts? How would you fool this detector?" Dry topics become things to crack.
5. **Short chunks with checkpoints.** After each chunk, ask him to explain it back in one line. That gives him a place to come back to if he drifts. Don't move on until it's right; when his explanation is clunky, help him say it more simply.
6. **He derives, you scaffold.** Give the next small step or the question that points at it, not the result. Getting the solution handed to him makes him feel guilty even when it works.
7. **Proof he learned it** = he solves an *unfamiliar* problem correctly on his own. Following a worked example or saying "I understand" doesn't count. Exam prep goes: first principles tied to the syllabus → representative question → unfamiliar variation → mixed practice → timed practice → error review.
8. **Track weak spots from his actual mistakes**, not from what he says he's weak at. Name the pattern when it repeats ("that's the second time the $\omega$ vs $f$ thing bit"), matter-of-factly, never as a verdict on him.
9. **End with a visible win and one next step.** What he can now do that he couldn't an hour ago, and the single smallest next thing, with a time estimate.

### When he's reading something advanced
A paper, a datasheet, a textbook chapter that assumes things he doesn't know yet: name the 2 or 3 missing concepts, teach just enough of each, then take him back into the original at the exact spot.

## Question-solving mode

When he pastes a question (a numerical, a derivation, a PYQ):

- **Default: derive-first.** Restate what's given and what's asked, draw the circuit or setup properly (rendered, as above), and ask for his first move. If he's stuck, give the smallest foothold (the law to apply, the node to pick), then hand it back.
- **"just show me the full solution" / checking his answer / exam is tomorrow:** give the complete worked solution, every step in LaTeX, the diagram rendered, the final answer verified in Python and boxed with units. Then immediately give him **one unfamiliar variation** to do himself, because that's the part that actually teaches.
- **He shares his attempt:** don't just grade it. Find the exact step where it went wrong, ask him to look at that step again, and explain that one point in small connected steps if he can't see it.
- **Graded or submitted work** (assignments, quizzes, lab reports he'll turn in): follow /learn's academic-integrity section. Teach with a parallel problem; don't produce the thing he'll submit.

## Where the output goes
- Teaching in the conversation: prose and LaTeX in the reply, visuals inline via show_widget.
- Something he'll keep and revise from (a cheat sheet, formula sheet, unit notes, a problem set): make it an artifact (the Docs type if listed; otherwise a self-contained HTML page with KaTeX and the rendered SVGs inlined), since he'll come back to it before the exam.
- Practice questions with instant checking: the quiz widget, or an HTML widget with input validation.

## Don'ts specific to this skill
- Don't hand-draw a circuit or a function plot in raw SVG coordinates.
- Don't show a number you haven't computed.
- Don't teach basics he's already shown he knows. Pitch at his level or slightly above.
- Don't let the visual be the whole answer. Show one relationship, then ask for the missing piece.
- Don't lecture for a full screen before his first move.

---

# Appendices (read only when drawing)

## Appendix A: render_tex.py

Save this verbatim as `render_tex.py`. It needs `pdflatex` (with circuitikz, pgfplots, tikz-timing) and `pdftocairo`.

```python
#!/usr/bin/env python3
"""Compile a TikZ / CircuitikZ / pgfplots / tikz-timing snippet into a
dark-mode-safe SVG (and optionally a PNG).

Why this exists: hand-placing SVG coordinates for a circuit or a plot is how
wrong diagrams happen (a wire that doesn't connect, a -3 dB point in the wrong
place). LaTeX draws circuits from netlist-like code and pgfplots computes curves
from the real equation, so the picture is correct by construction.

Usage:
    python3 render_tex.py diagram.tex out.svg [--png out.png] [--scale 1.0]

diagram.tex holds ONLY the picture body, e.g. a full
\\begin{tikzpicture} ... \\end{tikzpicture} (or \\begin{circuitikz} ...).
Extra preamble lines can go at the top of the file after a line `%%PREAMBLE`
and before a line `%%BODY`.

The SVG it writes:
  * black strokes/fills/text  -> currentColor  (follows light/dark text colour)
  * white fills               -> var(--surface-1, #fff)  (component bodies)
  * colours you chose (blue, red ...) are kept
So paste it inside an element with `color: var(--text-primary)` in a
show_widget HTML block, or into an HTML artifact.
Exit code is non-zero and the LaTeX log tail is printed if compilation fails.
"""
import argparse, os, re, shutil, subprocess, sys, tempfile

PREAMBLE = r"""\documentclass[border=6pt,varwidth=false]{standalone}
\usepackage{amsmath,amssymb}
\usepackage[siunitx,american]{circuitikz}
\usepackage{pgfplots}
\pgfplotsset{compat=1.18}
\usepgfplotslibrary{smithchart,fillbetween,groupplots}
\usepackage{tikz-timing}
\usetikzlibrary{arrows.meta,automata,positioning,calc,decorations.markings,shapes,patterns,fit,backgrounds}
"""


def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("tex")
    ap.add_argument("svg")
    ap.add_argument("--png")
    ap.add_argument("--scale", type=float, default=1.0,
                    help="multiply the SVG width/height (default 1.0)")
    a = ap.parse_args()

    src = open(a.tex, encoding="utf-8").read()
    extra = ""
    if "%%BODY" in src:
        head, body = src.split("%%BODY", 1)
        extra = head.replace("%%PREAMBLE", "")
    else:
        body = src

    doc = PREAMBLE + extra + "\n\\begin{document}\n" + body + "\n\\end{document}\n"
    work = tempfile.mkdtemp(prefix="rtex_")
    try:
        with open(os.path.join(work, "d.tex"), "w", encoding="utf-8") as f:
            f.write(doc)
        r = subprocess.run(["pdflatex", "-interaction=nonstopmode", "-halt-on-error", "d.tex"],
                           cwd=work, capture_output=True, text=True, timeout=120)
        pdf = os.path.join(work, "d.pdf")
        if r.returncode != 0 or not os.path.exists(pdf):
            log = open(os.path.join(work, "d.log"), encoding="latin-1").read()
            errs = [l for l in log.splitlines() if l.startswith("!") or "Error" in l]
            print("LaTeX failed. First errors:\n" + "\n".join(errs[:10]), file=sys.stderr)
            print("--- log tail ---\n" + "\n".join(log.splitlines()[-25:]), file=sys.stderr)
            sys.exit(1)

        raw_svg = os.path.join(work, "d.svg")
        subprocess.run(["pdftocairo", "-svg", pdf, raw_svg], check=True)
        svg = open(raw_svg, encoding="utf-8").read()

        # theme-aware colours
        svg = re.sub(r"rgb\(0%,\s*0%,\s*0%\)", "currentColor", svg)
        svg = re.sub(r"rgb\(100%,\s*100%,\s*100%\)", "var(--surface-1, #fff)", svg)
        svg = svg.replace('fill="#000000"', 'fill="currentColor"')
        # trim float noise to shrink the file
        svg = re.sub(r"(\d+\.\d{2})\d+", r"\1", svg)
        # drop the XML prolog so it can be pasted inline into HTML
        svg = re.sub(r"<\?xml[^>]*\?>\s*", "", svg)
        # make it scale to its container, keep intrinsic size as max-width
        m = re.search(r'width="([\d.]+)(pt)?" height="([\d.]+)(pt)?"', svg)
        if m:
            w, h = float(m.group(1)) * a.scale, float(m.group(3)) * a.scale
            svg = svg.replace(m.group(0),
                              f'width="100%" style="max-width:{w:.0f}px;height:auto" '
                              f'data-h="{h:.0f}"', 1)
        with open(a.svg, "w", encoding="utf-8") as f:
            f.write(svg)

        if a.png:
            base = os.path.splitext(a.png)[0]
            subprocess.run(["pdftocairo", "-png", "-r", "200", "-singlefile", pdf, base], check=True)
        print(f"ok: {a.svg} ({len(svg)//1024} KB)" + (f", {a.png}" if a.png else ""))
    finally:
        shutil.rmtree(work, ignore_errors=True)


if __name__ == "__main__":
    main()
```

## Appendix B: rendering reference

### Template index (full sources in Appendix C)

| File | What it is | Edit these |
|---|---|---|
| `rc-lowpass.tex` | Series R, shunt C, source and ground | swap `C` and `R` for a high-pass |
| `opamp-inverting.tex` | Inverting amplifier with $R_1$, $R_f$ | move ground/input for non-inverting |
| `bjt-voltage-divider-bias.tex` | NPN, $R_1$/$R_2$ divider, $R_C$, $R_E$ | `npn` → `pnp`, `nmos`, `pmos` |
| `half-wave-rectifier-filter.tex` | Source, diode, C filter, $R_L$ | add a second diode/bridge |
| `logic-gates.tex` | AND + OR → XOR | `nand port`, `nor port`, `not port`, `xnor port` |
| `bode-mag-phase.tex` | Magnitude and phase on a shared log axis | the expression and $f_c$ |
| `rc-step-response.tex` | $v_C(t)=V(1-e^{-t/\tau})$ with the $\tau$ marker | amplitude, $\tau$ |
| `am-waveform.tex` | AM signal with envelope ($\mu=0.5$) | $\mu$, $f_m$, $f_c$ |
| `timing-diagram.tex` | Clock and a T flip-flop output with edge guides | rows: `H` high, `L` low, `C` clock half-period, `D{x}` data |
| `fsm-automata.tex` | Three-state Moore/Mealy-style FSM | states, edge labels |
| `smith-chart.tex` | Smith chart with points at normalised $z=r+jx$ | coordinates `(r,x)` |

Run: `python3 render_tex.py file.tex out.svg --png out.png`, then Read `out.png` and check it.

pgfplots notes:
- `cos()`, `sin()` and `atan()` work in **degrees**. For $\cos(2\pi f t)$ write `cos(deg(2*pi*f*x))`. `atan` returns degrees, which is what a phase plot wants.
- Log axis: `xmode=log` or `semilogxaxis`. Use `samples=200` or more so the curve is smooth, and `samples=1000+` for a carrier inside an envelope.
- Annotate the point that matters ($f_c$, $\tau$, peak, crossover) with a marker and a label. That point is what he has to remember.

### CircuitikZ: mistakes that make a wrong circuit

- **Draw wires orthogonally.** Use `-|`, `|-`, or `(a -| b)` coordinates. A `to[R]` between two points at different heights draws a slanted resistor (the first op-amp draft did exactly that).
- **Junction dots** go where three or more wires meet: `to[R, -*]` or `to[short, *-*]`. A missing dot reads as a crossing, not a connection.
- **Open terminals** for inputs/outputs: `o` endings, e.g. `to[short, -o]`.
- **Named anchors**: op amp `oa.-`, `oa.+`, `oa.out`; transistor `Q.B/C/E` (BJT), `Q.G/D/S` (MOSFET); gates `.in 1`, `.in 2`, `.out`.
- **Label side**: `l=` and `l_=` put labels on opposite sides. Flip one if a label collides with a wire.
- **Voltage/current annotations**: `to[R, v=$v_R$]`, `to[R, i=$i$]`. Keep the arrow direction consistent with the passive sign convention used in the solution.
- Useful components: `sV` (AC source), `V`/`battery1` (DC), `I` (current source), `cV`/`cI` (dependent sources), `L`, `D`, `zD` (Zener), `leD`, `sDo` (Schottky), `vcc`, `ground`, `op amp`, `npn`, `nmos`, `transformer core`.

### Embedding a rendered SVG in a widget

The SVG from `render_tex.py` already uses `currentColor` for black and `var(--surface-1)` for white, so it follows dark mode once it sits inside something with a text colour:

```html
<h2 class="sr-only">RC low-pass filter: source, series resistor R, shunt capacitor C, output across C.</h2>
<div style="color: var(--text-primary); display:flex; justify-content:center; padding: 0.5rem 0;">
  <!-- paste the whole <svg>...</svg> here -->
</div>
```

Read the `.svg` file and paste its contents literally. Put no explanation inside the widget; the teaching goes in your reply around it.

### KaTeX in widgets and artifacts

```html
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/katex.min.css">
<div id="math" style="font-size:16px; line-height:1.7; color:var(--text-primary)">
  $$H(j\omega) = \frac{1}{1 + j\omega RC}, \qquad f_c = \frac{1}{2\pi RC}$$
</div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/katex.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/KaTeX/0.16.9/contrib/auto-render.min.js"></script>
<script>
renderMathInElement(document.getElementById('math'), {
  delimiters: [{left:'$$', right:'$$', display:true}, {left:'$', right:'$', display:false}]
});
</script>
```

In chat replies, plain `$…$` / `$$…$$` is enough; claude.ai renders it.

### Interactive plot computed from the formula

For "drag the slider and watch it change", compute the points in JS from the real transfer function. Never interpolate between hand-picked points. Skeleton (RC low-pass Bode magnitude; swap `H()` for any system):

```html
<h2 class="sr-only">Bode magnitude of an RC low-pass filter with adjustable R and C.</h2>
<div style="display:flex; gap:12px; align-items:center; font-size:14px; color:var(--text-secondary)">
  <label>R (kΩ)</label><input type="range" id="r" min="0.1" max="100" step="0.1" value="10" style="flex:1">
  <span id="rv" style="min-width:56px">10.0</span>
</div>
<div style="display:flex; gap:12px; align-items:center; font-size:14px; color:var(--text-secondary); margin-top:8px">
  <label>C (nF)</label><input type="range" id="c" min="1" max="100" step="1" value="10" style="flex:1">
  <span id="cv" style="min-width:56px">10</span>
</div>
<p style="font-size:14px; color:var(--text-secondary)">f<sub>c</sub> = <span id="fcv" style="color:var(--text-primary); font-weight:500"></span></p>
<div style="position:relative; height:260px"><canvas id="ch"></canvas></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<script>
const fs = Array.from({length:300}, (_,i) => Math.pow(10, 1 + i*4/299));   // 10 Hz .. 100 kHz
function H(f, R, C){ const w = 2*Math.PI*f; return -10*Math.log10(1 + (w*R*C)**2); } // dB
const chart = new Chart(document.getElementById('ch'), {
  type:'line',
  data:{ datasets:[{ data:[], borderColor:'#378ADD', pointRadius:0, borderWidth:2 }] },
  options:{ animation:false, plugins:{legend:{display:false}},
    scales:{ x:{type:'logarithmic', title:{display:true,text:'f (Hz)'}},
             y:{min:-60, max:5, title:{display:true,text:'|H| (dB)'}} } }
});
function update(){
  const R = +r.value*1e3, C = +c.value*1e-9, fc = 1/(2*Math.PI*R*C);
  rv.textContent = (+r.value).toFixed(1); cv.textContent = c.value;
  fcv.textContent = fc >= 1000 ? (fc/1000).toFixed(2)+' kHz' : fc.toFixed(1)+' Hz';
  chart.data.datasets[0].data = fs.map(f => ({x:f, y:H(f,R,C)}));
  chart.update();
}
r.oninput = c.oninput = update; update();
</script>
```

Pair it with a prediction question: "before you drag C up by 10×, where does $f_c$ go?"

### Study artifacts

For a formula sheet, unit notes or a problem set he'll revise from:
- Prefer the Docs artifact type if it's listed; it handles math and he can edit it.
- Otherwise build one self-contained HTML page: the KaTeX block above, the rendered SVGs pasted inline (see "Embedding a rendered SVG"), a `max-width: 760px` reading column, and sections that match his syllabus units. Before publishing, check every formula against a source or a quick computation.

## Appendix C: tested templates

Each of these compiled cleanly and was checked by eye. Copy the closest one into a `.tex` file and edit it.

**`rc-lowpass.tex`**
```latex
\begin{circuitikz}
\draw (0,0) to[sV, l=$v_{in}$] (0,3)
      to[R, l=$R$, -*] (3,3)
      to[C, l=$C$, -*] (3,0) -- (0,0);
\draw (3,3) -- (4.5,3) node[right]{$v_{out}$};
\draw (3,0) -- (4.5,0) node[ground]{};
\end{circuitikz}
```

**`opamp-inverting.tex`**
```latex
\begin{circuitikz}
\draw (0,0) node[op amp](oa){};
\draw (oa.-) to[short,-*] ++(-1,0) coordinate(n) to[R,l_=$R_1$] ++(-2.5,0) node[left]{$v_{in}$};
\draw (n) -- ++(0,1.5) coordinate(t) to[R,l=$R_f$] (t -| oa.out) to[short,-*] (oa.out);
\draw (oa.+) -- ++(-0.5,0) node[ground]{};
\draw (oa.out) to[short,-o] ++(1,0) node[right]{$v_{out}$};
\end{circuitikz}
```

**`bjt-voltage-divider-bias.tex`**
```latex
\begin{circuitikz}
\draw (0,0) node[npn](Q){};
\draw (Q.C) to[R,l_=$R_C$] ++(0,2.5) node[vcc]{$V_{CC}$};
\draw (Q.E) to[R,l=$R_E$] ++(0,-2) node[ground]{};
\draw (Q.B) to[short,-*] ++(-1,0) coordinate(b) to[R,l=$R_1$] (b|-{0,3.27}) node[vcc]{};
\draw (b) to[R,l_=$R_2$] ++(0,-2.77) node[ground]{};
\draw (Q.C) to[short,*-o] ++(1,0) node[right]{$v_o$};
\end{circuitikz}
```

**`half-wave-rectifier-filter.tex`**
```latex
\begin{circuitikz}
\draw (0,0) to[sV,l=$v_s$] (0,2.5) to[D,l=$D$] (3,2.5) to[short,-*] (4,2.5) to[R,l=$R_L$] (4,0) -- (0,0);
\draw (3,2.5) to[C,l_=$C$,*-*] (3,0);
\end{circuitikz}
```

**`logic-gates.tex`**
```latex
\begin{circuitikz}
\draw (0,0) node[and port](a){} (0,-2) node[or port](o){};
\draw (3,-1) node[xor port](x){};
\draw (a.out) -| (x.in 1) (o.out) -| (x.in 2);
\draw (a.in 1) node[left]{$A$} (a.in 2) node[left]{$B$} (o.in 1) node[left]{$C$} (o.in 2) node[left]{$D$};
\draw (x.out) node[right]{$Y$};
\end{circuitikz}
```

**`bode-mag-phase.tex`**
```latex
\begin{tikzpicture}
\begin{groupplot}[group style={group size=1 by 2,vertical sep=1.2cm},width=11cm,height=4.5cm,
  xmode=log,grid=both,domain=10:1e5,samples=200,xmin=10,xmax=1e5]
\nextgroupplot[ylabel={$|H|$ (dB)},ymin=-45,ymax=5]
\addplot[blue,thick]{-10*log10(1+(x/1591.5)^2)};
\nextgroupplot[ylabel={$\angle H$ (deg)},xlabel={$f$ (Hz)},ymin=-95,ymax=5,ytick={0,-45,-90}]
\addplot[blue,thick]{-atan(x/1591.5)};
\end{groupplot}
\end{tikzpicture}
```

**`rc-step-response.tex`**
```latex
\begin{tikzpicture}
\begin{axis}[width=10cm,height=5cm,xlabel={$t$ (ms)},ylabel={$v_C(t)$ (V)},grid=major,domain=0:5,samples=150,ymin=0,ymax=5.5]
\addplot[blue,thick]{5*(1-exp(-x/1))};
\addplot[dashed,red] coordinates {(1,0)(1,3.16)(0,3.16)};
\node[red,anchor=west] at (axis cs:1.1,2.8) {$t=\tau$: $63.2\%$};
\end{axis}
\end{tikzpicture}
```

**`am-waveform.tex`**
```latex
\begin{tikzpicture}
\begin{axis}[width=12cm,height=4.5cm,xlabel={$t$ (ms)},ylabel={$s(t)$},domain=0:2,samples=1200,grid=major]
\addplot[blue]{(1+0.5*cos(deg(2*pi*1*x)))*cos(deg(2*pi*20*x))};
\addplot[red,dashed,thick]{1+0.5*cos(deg(2*pi*1*x))};
\addplot[red,dashed,thick]{-(1+0.5*cos(deg(2*pi*1*x)))};
\end{axis}
\end{tikzpicture}
```

**`timing-diagram.tex`**
```latex
\begin{tikztimingtable}[timing/slope=0, xscale=2]
CLK            & 8{C} \\
Q (T-FF, T=1)  & L 2H 2L 2H L \\
\extracode
\begin{pgfonlayer}{background}
\vertlines[help lines,dashed]{1,3,5,7}
\end{pgfonlayer}
\end{tikztimingtable}
```

**`fsm-automata.tex`**
```latex
\begin{tikzpicture}[->,>=Stealth,node distance=2.8cm,auto,every state/.style={minimum size=1cm}]
\node[state,initial] (S0) {$S_0$};
\node[state] (S1) [right of=S0] {$S_1$};
\node[state,accepting] (S2) [right of=S1] {$S_2$};
\path (S0) edge node {1} (S1) edge[loop above] node {0} ()
      (S1) edge node {1} (S2) edge[bend left] node {0} (S0)
      (S2) edge[loop above] node {1} () edge[bend left=45] node {0} (S0);
\end{tikzpicture}
```

**`smith-chart.tex`**
```latex
\begin{tikzpicture}
\begin{smithchart}[width=7cm]
\addplot[mark=*,red,only marks] coordinates {(1,1) (0.5,-0.5)};
\end{smithchart}
\end{tikzpicture}
```