# Prompt — rebuild the "Security Platform Build Progress" slide (exact)

**Model:** Claude Sonnet 4.6. **Requirement:** Code execution / file creation must be enabled (this runs Node and renders the slide).

Paste everything below the line into a new chat. It contains the exact build script plus a short "what to edit to update progress" guide, so the output matches the current slide every time.

---

You have a Linux container with Node. Build a single 16:9 PowerPoint slide by running the script at the bottom **exactly as written** (it's the source of truth for the design), then verify and deliver it. Steps:

1. Ensure packages are available: `pptxgenjs`, `react`, `react-dom`, `react-icons`, `sharp`. If missing, `npm install` them (set `NODE_PATH` to the global root if installed globally).
2. Save the script as `build.js` and run it with Node. It writes `Security_Platform_Progress.pptx`. Change the `writeFile` path to your output directory if needed.
3. **QA the render before delivering:** convert the pptx to PDF (LibreOffice headless) and rasterize page 1 to an image, then view it. Confirm: month ruler reads APR→AUG with visible cell dividers; dashed guides drop through the bar at each month boundary; phase segments are proportional (Phase 1 widest, Phases 2–3 narrow, Phases 4–5 month-long); Phase 3 is the amber half-filled (50%) segment and the amber-bordered card; nothing overflows or overlaps. Fix and re-render if anything is off.
4. Present the `.pptx` file.

## What to edit to update progress (only these)

- **Which phase is active / done:** in the `segs` array change each phase's `status` (`"complete"` | `"active"` | `"planned"`). Exactly one is `"active"`; set its `pct` (e.g. `0.5` = 50%). Mirror the same statuses in the `phases` array (cards).
- **Stat chip count:** the `"2"` in the stat-chip text run = number of completed phases.
- **Active badge percentage:** the `active` label in `badgeMeta` (`"In Progress · 50%"`).
- **Dates / schedule (only if the calendar changes):** the timeline is to-scale. `TOTAL` = total days from kickoff to final completion. Each `segs` entry's `d0`/`d1` are day-offsets from kickoff (day 0). Current mapping: kickoff Apr 20 = 0, May 31 = 41, Jun 15 = 56, Jun 30 = 71, Jul 31 = 102, Aug 31 = 133 (= `TOTAL`). `monthBounds` are day-offsets of the 1st of each interior month (May 1 = 11, Jun 1 = 42, Jul 1 = 72, Aug 1 = 103); `months[].c` is the mid-day of each month's visible span (for centering labels). Also update the header kickoff text, the `Apr 20` / `Aug 31` anchors, and the month labels if the range changes.
- **Phase wording:** `phases[].title` and `phases[].desc`. Icons are in the `phaseIcons` array (react-icons/fa).

Everything else (palette, fonts, layout, ruler, guides, badges) is fixed — leave it.

## Build script

```javascript
const pptxgen = require("pptxgenjs");
const React = require("react");
const ReactDOMServer = require("react-dom/server");
const sharp = require("sharp");
const {
  FaServer, FaLayerGroup, FaPlug, FaBrain, FaRobot, FaCheck
} = require("react-icons/fa");

// ---------- palette (Clean & Light / boardroom) ----------
const WHITE   = "FFFFFF";
const INK     = "0F172A"; // titles, near-black slate
const SLATE   = "475569"; // body text
const MUTED   = "94A3B8"; // captions / planned
const BORDER  = "E2E8F0"; // card borders, track base
const TRACK_GRAY = "CBD5E1";
const CARD_PLAN = "F8FAFC"; // recessed planned card

const GREEN       = "059669"; // complete
const GREEN_BG    = "D1FAE5";
const GREEN_TXT   = "065F46";
const AMBER       = "F59E0B"; // active (sharp accent)
const AMBER_BG    = "FEF3C7";
const AMBER_TXT   = "92400E";
const PLAN_BG     = "F1F5F9";
const PLAN_TXT    = "64748B";

async function iconPng(IconComponent, color, size = 256) {
  const svg = ReactDOMServer.renderToStaticMarkup(
    React.createElement(IconComponent, { color, size: String(size) })
  );
  const buf = await sharp(Buffer.from(svg)).png().toBuffer();
  return "image/png;base64," + buf.toString("base64");
}

const makeShadow = (angle = 90, blur = 9, offset = 3, opacity = 0.22) =>
  ({ type: "outer", color: "64748B", blur, offset, angle, opacity });

(async () => {
  const pres = new pptxgen();
  pres.layout = "LAYOUT_WIDE"; // 13.3 x 7.5
  pres.author = "Bilal Dar";
  pres.title = "Security Platform — Build Progress";

  const slide = pres.addSlide();
  slide.background = { color: WHITE };

  // ---------- icons ----------
  const phaseIcons = [
    await iconPng(FaServer, "#" + GREEN),
    await iconPng(FaLayerGroup, "#" + GREEN),
    await iconPng(FaPlug, "#" + AMBER),  // active phase
    await iconPng(FaBrain, "#" + MUTED),
    await iconPng(FaRobot, "#" + MUTED),
  ];
  const checkGreen = await iconPng(FaCheck, "#" + GREEN_TXT);

  // ---------- header ----------
  slide.addText("BUILD PROGRESS  ·  KICKOFF APR 20, 2026", {
    x: 0.6, y: 0.42, w: 9, h: 0.3, margin: 0,
    fontSize: 12, bold: true, color: SLATE, charSpacing: 3, fontFace: "Calibri",
  });
  slide.addText("Security Platform — Build Roadmap", {
    x: 0.6, y: 0.74, w: 9.2, h: 0.62, margin: 0,
    fontSize: 34, bold: true, color: INK, fontFace: "Cambria",
  });

  // progress stat chip (top right)
  slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
    x: 10.55, y: 0.5, w: 2.15, h: 0.92, rectRadius: 0.1,
    fill: { color: WHITE }, line: { color: BORDER, width: 1 },
    shadow: makeShadow(90, 8, 3, 0.2),
  });
  slide.addText(
    [
      { text: "2", options: { fontSize: 30, bold: true, color: GREEN } },
      { text: " / 5", options: { fontSize: 18, bold: true, color: MUTED } },
    ],
    { x: 10.55, y: 0.56, w: 2.15, h: 0.46, align: "center", valign: "middle", margin: 0 }
  );
  slide.addText("PHASES COMPLETE", {
    x: 10.55, y: 1.02, w: 2.15, h: 0.3, align: "center", margin: 0,
    fontSize: 9.5, bold: true, color: MUTED, charSpacing: 2, fontFace: "Calibri",
  });

  // ---------- layout geometry ----------
  const LEFT = 0.6, USABLE = 12.1, GAP = 0.28, N = 5;
  const cardW = (USABLE - GAP * (N - 1)) / N;
  const step = cardW + GAP;
  const xs = Array.from({ length: N }, (_, i) => LEFT + i * step);

  const CARD_Y = 2.86;
  const CARD_H = 4.10;

  // ========== TO-SCALE MONTH TIMELINE ==========
  const AX_L = LEFT, AX_W = USABLE, TOTAL = 133; // Apr 20 -> Aug 31 = 133 days
  const dayX = (d) => AX_L + (d / TOTAL) * AX_W;

  const BAR_Y = 2.04, BAR_H = 0.36, segGap = 0.04;
  const RULER_Y = 1.54, RULER_H = 0.32;
  const monthBounds = [11, 42, 72, 103]; // May 1, Jun 1, Jul 1, Aug 1

  // month ruler band
  slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
    x: AX_L, y: RULER_Y, w: AX_W, h: RULER_H, rectRadius: 0.04,
    fill: { color: "F1F5F9" }, line: { color: BORDER, width: 1 },
  });
  // month cell dividers
  monthBounds.forEach((d) => {
    slide.addShape(pres.shapes.LINE, {
      x: dayX(d), y: RULER_Y, w: 0, h: RULER_H, line: { color: TRACK_GRAY, width: 1 },
    });
  });
  // month labels (centered in each cell)
  const months = [
    { label: "APR", c: 5.5 }, { label: "MAY", c: 26.5 }, { label: "JUN", c: 57 },
    { label: "JUL", c: 87.5 }, { label: "AUG", c: 118 },
  ];
  months.forEach((m) => {
    slide.addText(m.label, {
      x: dayX(m.c) - 0.7, y: RULER_Y, w: 1.4, h: RULER_H, margin: 0, align: "center", valign: "middle",
      fontSize: 10.5, bold: true, color: SLATE, charSpacing: 2, fontFace: "Calibri",
    });
  });

  // phase segments (proportional to real dates)
  const segs = [
    { n: 1, d0: 0,   d1: 41,  status: "complete" },
    { n: 2, d0: 41,  d1: 56,  status: "complete" },
    { n: 3, d0: 56,  d1: 71,  status: "active", pct: 0.5 },
    { n: 4, d0: 71,  d1: 102, status: "planned" },
    { n: 5, d0: 102, d1: 133, status: "planned" },
  ];
  segs.forEach((s, i) => {
    const x0 = dayX(s.d0) + (i === 0 ? 0 : segGap / 2);
    const x1 = dayX(s.d1) - (i === segs.length - 1 ? 0 : segGap / 2);
    const w = x1 - x0;
    if (s.status === "complete") {
      slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
        x: x0, y: BAR_Y, w, h: BAR_H, rectRadius: 0.05,
        fill: { color: GREEN }, line: { type: "none" },
      });
    } else if (s.status === "active") {
      slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
        x: x0, y: BAR_Y, w, h: BAR_H, rectRadius: 0.05,
        fill: { color: AMBER_BG }, line: { type: "none" },
      });
      slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
        x: x0, y: BAR_Y, w: w * s.pct, h: BAR_H, rectRadius: 0.05,
        fill: { color: AMBER }, line: { type: "none" },
      });
    } else {
      slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
        x: x0, y: BAR_Y, w, h: BAR_H, rectRadius: 0.05,
        fill: { color: "EEF2F7" }, line: { color: BORDER, width: 1 },
      });
    }
    // phase number inside segment
    slide.addText(String(s.n), {
      x: x0, y: BAR_Y, w, h: BAR_H, margin: 0, align: "center", valign: "middle",
      fontSize: 13, bold: true, fontFace: "Cambria",
      color: s.status === "complete" ? WHITE : s.status === "active" ? AMBER_TXT : SLATE,
    });
  });

  // month boundary guides through the bar (drawn on top so visible on segments)
  monthBounds.forEach((d) => {
    slide.addShape(pres.shapes.LINE, {
      x: dayX(d), y: RULER_Y + RULER_H,
      w: 0, h: (BAR_Y + BAR_H + 0.06) - (RULER_Y + RULER_H),
      line: { color: MUTED, width: 0.75, dashType: "dash" },
    });
  });

  // start / end date anchors
  slide.addText("Apr 20", {
    x: AX_L, y: BAR_Y + BAR_H + 0.12, w: 1.4, h: 0.24, margin: 0, align: "left", valign: "middle",
    fontSize: 10, bold: true, color: SLATE, fontFace: "Calibri",
  });
  slide.addText("Aug 31", {
    x: AX_L + AX_W - 1.4, y: BAR_Y + BAR_H + 0.12, w: 1.4, h: 0.24, margin: 0, align: "right", valign: "middle",
    fontSize: 10, bold: true, color: SLATE, fontFace: "Calibri",
  });

  // ---------- phase data ----------
  const phases = [
    { tag: "PHASE 1", title: "Infrastructure",
      desc: "AKS cluster provisioned and all platform applications deployed to private infrastructure.",
      status: "complete" },
    { tag: "PHASE 2", title: "Shared Foundations",
      desc: "Shared artifacts, authentication service, and design system built and standardized.",
      status: "complete" },
    { tag: "PHASE 3", title: "Apps & Integrations",
      desc: "Applications, dashboards, and integrations being wired up and brought online.",
      status: "active" },
    { tag: "PHASE 4", title: "AI Intelligence Layer",
      desc: "Stand up AI intelligence infrastructure and the components that run on it.",
      status: "planned" },
    { tag: "PHASE 5", title: "Agentic Operations",
      desc: "Agentic, multi-agent workflows with autonomous security monitoring and alerting.",
      status: "planned" },
  ];

  const badgeMeta = {
    complete: { label: "Complete", fill: GREEN_BG, txt: GREEN_TXT, check: true },
    active:   { label: "In Progress · 50%", fill: AMBER_BG, txt: AMBER_TXT, check: false },
    planned:  { label: "Planned", fill: PLAN_BG, txt: PLAN_TXT, check: false, border: BORDER },
  };

  phases.forEach((p, i) => {
    const x = xs[i];
    const cardFill = p.status === "planned" ? CARD_PLAN : WHITE;

    // card
    slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
      x, y: CARD_Y, w: cardW, h: CARD_H, rectRadius: 0.1,
      fill: { color: cardFill },
      line: p.status === "active"
        ? { color: AMBER, width: 1.5 }
        : { color: BORDER, width: 1 },
      shadow: makeShadow(90, p.status === "active" ? 12 : 9, p.status === "active" ? 4 : 3, p.status === "active" ? 0.26 : 0.18),
    });

    const pad = 0.2;
    const ix = x + pad, iw = cardW - pad * 2;

    // phase icon
    slide.addImage({ data: phaseIcons[i], x: ix, y: CARD_Y + 0.28, w: 0.4, h: 0.4 });

    // phase tag
    slide.addText(p.tag, {
      x: ix + 0.52, y: CARD_Y + 0.30, w: iw - 0.52, h: 0.34, margin: 0, valign: "middle",
      fontSize: 11, bold: true, charSpacing: 2, fontFace: "Calibri",
      color: p.status === "active" ? AMBER_TXT : (p.status === "complete" ? GREEN : MUTED),
    });

    // title
    slide.addText(p.title, {
      x: ix, y: CARD_Y + 0.86, w: iw, h: 0.78, margin: 0, valign: "top",
      fontSize: 16.5, bold: true, color: p.status === "planned" ? SLATE : INK, fontFace: "Cambria",
    });

    // description
    slide.addText(p.desc, {
      x: ix, y: CARD_Y + 1.74, w: iw, h: 1.4, margin: 0, valign: "top",
      fontSize: 11.5, color: p.status === "planned" ? MUTED : SLATE,
      fontFace: "Calibri", lineSpacingMultiple: 1.08,
    });

    // status badge
    const bm = badgeMeta[p.status];
    const badgeW = bm.check ? 1.42 : (p.status === "active" ? 1.62 : 1.32);
    const badgeY = CARD_Y + CARD_H - 0.6;
    slide.addShape(pres.shapes.ROUNDED_RECTANGLE, {
      x: ix, y: badgeY, w: badgeW, h: 0.4, rectRadius: 0.2,
      fill: { color: bm.fill },
      line: bm.border ? { color: bm.border, width: 1 } : { type: "none" },
    });
    if (bm.check) {
      slide.addImage({ data: checkGreen, x: ix + 0.18, y: badgeY + 0.11, w: 0.18, h: 0.18 });
      slide.addText(bm.label, {
        x: ix + 0.4, y: badgeY, w: badgeW - 0.4, h: 0.4, margin: 0, valign: "middle",
        fontSize: 11, bold: true, color: bm.txt, fontFace: "Calibri",
      });
    } else {
      slide.addText(bm.label, {
        x: ix, y: badgeY, w: badgeW, h: 0.4, margin: 0, align: "center", valign: "middle",
        fontSize: 11, bold: true, color: bm.txt, fontFace: "Calibri",
      });
    }
  });

  await pres.writeFile({ fileName: "Security_Platform_Progress.pptx" });
  console.log("written");
})();
```
