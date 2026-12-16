# Architecture diagrams (the architecture style)

How every architecture, topology and traffic-flow diagram in a Fortinet deck is drawn. The look
follows Fortinet's current cloud reference architecture decks: calm white zone frames with a
coloured outline and a large soft shadow, round halo nodes for everything that is not a Fortinet
product, saturated gradient boxes for the Fortinet control points, a few thick and clearly labelled
connections, numbered steps on the traffic path and a flow strip that spells the path out hop by hop.

**When it applies.** Whenever a slide shows where things are and how traffic moves: target and
as-is architectures, cloud landing zones, hub and spoke, SD-WAN and SASE topologies, segmentation,
OT levels, HA designs, traffic flows, PoC test topologies, site blueprints. It also applies when the
user asks for a single diagram without mentioning a deck ("zeichne mir die Architektur", "ein
Netzwerkdiagramm", "Topologie", "Traffic Flow"): the deliverable is then a one-slide or few-slide
.pptx in this style, plus a PNG of the slide when an image is asked for. The older diagram look
(tint zone panel with flat `gbox` rows and thin lines) is no longer used for new diagrams.

**How it is built.** `ArchDeck` (ftnt_arch.py, the code block "Helper library, part 3" at the end of
this file) is a subclass of `ModernDeck`. A deck that contains at least one diagram is built with
`ArchDeck` for the whole deck: every other pattern of the house style works unchanged. Write part 1
and part 2 from SKILL.md first, then part 3 from this file (the first Python block below), then
`from ftnt_arch import *` and `d = ArchDeck(template, icon_cache="icon_cache")`. All hard rules of
SKILL.md stay in force (template, title geometry, Arial, palette, punctuation, notes, no sources, no
takeaway band, verified product claims).

## The grammar

Every diagram is composed from eight element classes. Do not invent a ninth: if something does not
fit, it is a node or a card.

| Element | Helper | What it stands for | Look |
|---|---|---|---|
| Zone frame | `zone` | A place or a trust boundary: cloud region, VPC or vNet, account or subscription, site, data centre, plant, the internet, the management plane | White rounded container, 2.25 pt accent outline, large soft shadow, name 12 pt bold in the accent at the top. `fill="tint"`: light accent fill for the untrusted (red) or trusted (green) side. `dash=True`: dashed frame without shadow for availability zones, planned or optional scope. `kicker`: 8 pt upper-case tag top left (provider, platform, region) |
| Halo node | `node` | One object that is not a Fortinet control point: users, branches, workloads, VPCs, native gateways and hubs, devices, threat actors | Light halo disc `DDE3EC`, white disc with a 2.25 pt silver ring, icon in the middle, name 10.5 pt bold below, optional grey sub line 9 pt. `ring=RED` marks a threat, `ring=<accent>` membership |
| Hub | `hub` | The one centre of a hub-and-spoke picture | Tinted halo, white disc with a 3 pt accent ring, large icon, name in the accent and sub line inside the ring |
| Product box | `pbox`, `gbox` | A Fortinet product that inspects, connects or controls: FortiGate, FortiGate VM, FortiSASE, FortiWeb. **The only saturated elements of a diagram** | Rounded box, vertical gradient from `LITE[accent]` to `DARK[accent]`, large shadow, coloured icon in a white disc, white name and sub line. `pbox`: disc on top, text centred, optional tint pills for its functions. `gbox`: disc left, text right, for rows under 1 in |
| Card | `card` | Destinations, services and explanations: data centre, branch sites, partners, management products in a control-plane zone, the steps of a procedure | White rounded card with the large shadow, icon left, name 11.5 pt bold, grey sub line 9.5 pt. `bar=<accent>`: 0.09 in colour bar on the edge. `ring=<accent>`: icon in a ringed disc |
| Segment box, lane, pills | `tbox`, `lane`, `tags`, `status` | Structure inside a zone: subnets, VLANs, VRFs (`tbox`), levels or tiers as rows (`lane`), small attribute rows such as Prod / Test / Dev (`tags`), a state on a corner (`status`) | `tbox`: tinted box with a 1.25 pt accent outline, name in the tint text colour, prefix or ID in grey. `lane`: tinted band with a rotated label tab. `tags`: tint pills. `status`: gradient pill, 9 pt bold white |
| Connections | `link`, `path`, `barrow`, `step` | Who is attached to what, and which way traffic runs | See "Connections" below |
| Explanation rows | `flow_strip`, `legend` | The traffic path hop by hop, or the meaning of colours and line styles | `flow_strip`: white bar with shadow, scenario name left, hop chips with small gradient arrows between them; the control point is a tinted chip with its name in the accent. `legend`: one row of samples, 9 pt grey |

### Connections

One line style per meaning, the same on every slide of the deck:

| Meaning | Call | Look |
|---|---|---|
| Attached to, belongs to | `link(s, x1, y1, x2, y2)` | 1.5 pt silver, no arrowhead |
| Traffic | `link(..., color=RED, w=FLOW, arrow="end")`, `arrow="both"`; with corners: `path(s, [(x, y), ...], RED)` | 2.25 pt accent, triangle arrowhead, round caps; elbows instead of diagonals inside a zone |
| Backbone, peering, trunk | `link(..., color=BLUE, w=TRUNK, alpha=40000)` | 7 pt, 40 % opaque |
| Named connection type (hub and spoke) | `link(..., color=<accent>, dots=True, label="Peering")` | 3 pt line in the light accent, dark end dots, gradient label pill on the middle |
| Planned, optional, attack | `dash=True` (attack: `color=RED, w=BOLD, dash=True, arrow="end"`) | dashed |
| Flow between two zones or boxes | `barrow(s, x, y, w, h, color, label, kind)` | Gradient block arrow in the gap, light tail to dark tip, optional 9 pt bold white label (SD-WAN, IPsec, Logs, Mgmt). `kind`: right, left, both, down, up, updown |
| Order of a path | `step(s, cx, cy, n)` | 0.28 in accent disc with a white outline and a white number; the same numbers reappear on the hop chips of the flow strip |

### Design tokens (the helpers apply them, do not hand-roll)

| Token | Value |
|---|---|
| Diagram shadow (`ARCH_SHADOW`) | blur 0.32 in, 0.12 in straight down, 22 % black: zones, product boxes, cards, flow strips |
| Gradient of product boxes | vertical (90 degrees), `LITE[accent]` to `DARK[accent]`; block arrows and label pills horizontal, light tail to dark tip; status pills as every accent chip of the house style |
| `LITE` top stops | red `EE5B50`, blue `5AA0F0`, purple `A985E0`, teal `4FD8DE`, green `5CC795`, yellow `FFD35C`, grey `8F9295` |
| Neutrals | node halo `DDE3EC`, node ring Fabric Silver `A2B2C8`, hop chip `F4F6FA` with a `C9CED6` border |
| Line weights | `THIN` 1.5 pt, `FLOW` 2.25 pt, `BOLD` 3 pt, `TRUNK` 7 pt; zone outline 2.25 pt (dashed zones 1.5 pt) |
| Corner radii | zones up to 0.26 in, product boxes 10 % of the short side (0.1 to 0.3 in), cards 0.08 to 0.13 in, pills fully rounded |
| Type (Arial) | zone name 12 bold; product box name 11 bold (13 from 2.4 in width), sub 9; node name 10.5 bold, sub 9; card name 11.5 bold, sub 9.5; hub name 12 bold; hop chip 9.5 bold and 8.5; arrow labels, pills, tags 9 bold; kicker 8 bold upper case. Nothing under 8.5 pt except the kicker |

## Composition rules

1. **One question per diagram.** Decide what the slide answers (where is the control point, how does
   this flow get inspected, what connects to the hub) and leave out what does not help. The answer is
   the slide title, the explanation the subtitle. Two questions are two slides on the same layout.
2. **Two to four zones across the full content width.** Read left to right from the user or untrusted
   side to the protected side, or top to bottom from the internet to the workloads. The control or
   management plane is its own zone on the right edge. Zones have equal heights and share one top line.
3. **Fortinet control points are the only saturated elements.** Product boxes carry the gradient;
   everything else stays white, silver or tinted. One large box per control point, at most about four
   saturated boxes per slide (a small `gbox` repeated per lane counts as one). The eye must find the
   FortiGate first.
4. **Bold name plus one grey line.** Every element has a name of one to three words and at most one
   sub line (role, prefix, count). No sentences inside the diagram: explanations go into the subtitle,
   the flow strip, a card column beside the diagram or the notes.
5. **Few, straight connections.** Thin silver for attachment, an accent arrow for the traffic that the
   slide is about. If more than about eight lines are needed, the diagram shows too much: group the
   objects into one node with a count ("Branches, 40 sites") or split the slide. No crossing lines; if
   two must cross, restructure the layout.
6. **Arrows live in gaps.** Leave 0.9 to 1.2 in between two zones or boxes for a labelled block arrow
   and 0.45 to 0.6 in for an unlabelled one. Nothing else goes into that gap.
7. **A traffic flow is told twice.** Number the path in the diagram with `step` badges (five at most)
   and repeat the path as a `flow_strip` under the diagram with the same numbers on the hop chips. One
   strip per scenario, three strips at most; strips on one slide share a grid (same `slots` and
   `label_w`).
8. **Colour is meaning** (table below), identical on every slide of the deck. The ring of a node, the
   bar of a card and the colour of a link tie an element to its zone or to its connection type.
9. **Air.** 0.18 to 0.25 in between a zone outline and its content, 0.2 to 0.3 in between zones without
   an arrow. The title band of a zone (0.45 in) stays free: no node, box or line under the zone name
   (if a trunk has to pass there, use `align="l"` for the name or move the trunk).
10. **Before and after use the same layout.** Left "today" in grey, right "with Fortinet" in the
    accent, or two flow strips ("Without FortiGate" in GREY, "With FortiGate" in RED).
11. **The slide ends with the diagram, a flow strip or a legend row.** No takeaway band. A legend only
    lists line styles and colours that occur on the slide.

**Deliberately not part of the style** (seen in some decks, but against the hard rules): an icon
tile left of the slide title (title geometry is never touched), frames or arrows in off-palette
colours such as navy or a provider's brand colour, gradients that run from one accent into another,
radial glows behind hubs, 3D or isometric shapes, and sentences of body text inside a diagram.

### Colour semantics

| Accent | Zones and elements |
|---|---|
| RED | FortiGate and every other inspection point (product boxes), the inspected traffic path, the untrusted side (tinted zone, `fill="tint"`), threats (`ring=RED`, dashed arrow) |
| BLUE | Cloud regions and providers, VPCs and vNets, routing and peering arrows |
| PURPLE | The transit or WAN hub, overlays (SD-WAN and IPsec arrows), FortiSASE, step badges |
| TEAL | Management, logging, control plane, security or shared-services account, the return path |
| GREEN | Trusted side, allowed traffic, FortiGuard, internet breakout, the lowest OT level |
| GREY | Corporate and on-prem places, underlay, neutral things, the "today" state |
| YELLOW | A special or separate scope, always with dark text |

### Layout recipes (all six are in the worked example at the end)

1. **Overview, zones left to right.** Corporate zone with two or three nodes, a block arrow, the cloud
   or site zones with one `pbox` each next to the native hub node, a control-plane zone with three
   cards on the right, one flow strip below. Zone height 3.9 to 4.0 in plus the strip.
2. **Traffic path.** Two mirrored zones, small nodes in a row (0.5 in), the `pbox`, the hub node
   below it, the path as red (to the FortiGate) and teal (back) elbows with numbered steps, a labelled
   block arrow between the zones, two flow strips. Zone height 3.35 in plus two strips.
3. **Hub and spoke.** `hub` (2.0 to 2.2 in) in the middle of the slide, three cards per side with an
   accent bar on the outer edge and a ringed icon, `link(dots=True, label=...)` from each card edge to
   the hub rim, optionally a row of numbered step cards below.
4. **Control point with its functions.** One zone with nodes and thin links on the left, a large
   `pbox` (about 3 x 4 in) with tint pills for its functions, labelled block arrows in a 1.35 in gap,
   a column of destination cards on the right.
5. **Levels and lanes.** A zone per trust area, `lane` rows inside the middle zone (IT / DMZ,
   operations, control; or web, app, data), cards per lane, a small red `gbox` per lane on the same x,
   a red link behind them, a legend row.
6. **Nested zones.** Outer zone = network, dashed inner zones = availability zones or sites, `tbox`
   per segment with its prefix, a `gbox` for the FortiGate, card columns left and right, "without" and
   "with" flow strips. Draw the outer zone first.

### Geometry that works (inches, content area 12.4 x 5.2 in below a title with subtitle)

| Element | Size |
|---|---|
| Diagram block | starts at `top` or `top + 0.05`; 3.35 to 4.0 in high with flow strips, up to 4.75 in without |
| Zone | content starts 0.45 in below the top edge (returned by `zone`); side zones 1.95 to 2.9 in wide |
| Node | 0.5 in in rows of four or more (label 9.5 pt, `label_w=0.6 in`), 0.8 to 1.0 in standard, 1.1 in for a native hub; pitch between stacked nodes: diameter plus 0.4 in, plus 0.7 in when they have a sub line |
| Hub | 1.8 to 2.2 in |
| Product box | small 1.6 x 1.45; with pills about 2.95 x 4.15; `gbox` rows 0.68 to 0.9 high with `isz` 0.44 to 0.46 |
| Card | 0.98 to 1.0 high in columns (pitch 1.13 to 1.25), 0.68 for step cards; destination cards with a ringed icon 3.15 wide |
| Block arrow | labelled 1.0 to 1.15 x 0.38; unlabelled 0.38 to 0.52 x 0.28 to 0.4; vertical 0.34 x 0.41; about 0.5 in plus 0.085 in per character of the label |
| Step badge | 0.28 on paths, 0.34 on card corners, placed just beside the line or on the corner, never on an icon |
| Flow strip | 0.68 high, 0.16 to 0.2 below the diagram, 0.1 between strips; up to seven hops across the full width |
| Legend | one row of 0.22, 0.18 below the diagram |

## Icons in diagrams

- **Fortinet products always use the Fortinet library icon** (`FortiGate`, `FortiGate-VM`,
  `FortiManager`, `FortiAnalyzer`, `FortiSASE Cloud`, `FortiWeb`, ...), coloured, in the white disc of
  the product box. Never a provider icon or a generic box for a Fortinet product.
- **Everything else uses a generic Fortinet library icon by function.** IDs that proved right in
  diagrams (checked on a contact sheet): `Router` (transit hub, gateway, virtual router),
  `Cloud-Workload` (VPC, vNet, workload network), `Cloud` (internet, a cloud), `Server-Load-Balancing`
  (load balancer), `Kubernetes`, `Container`, `Serverless`, `DNS`, `API`, `Data-Center` (data centre,
  database), `Data-Center-Rack` (servers), `Hard-Drive` (storage), `LDAP-AD-Server` (directory),
  `Identity-Access`, `Multi-User`, `Branch-Office`, `Enterprise`, `Partnerships`, `Botnet` (threat),
  `Secure-SD-WAN`, `IPsec-VPN`, `High-Availability`, `Segmentation`, `Monitoring`, `PLC`, `HMI`,
  `Desktop`. Assign them once per deck (`HUB, NET = "Router", "Cloud-Workload"`) so the same thing
  always has the same icon.
- **Native cloud services may use the provider's official architecture icon** (the one exception to
  the icons.fortinet.com rule, limited to architecture diagrams): `d.icon()`, `node`, `hub`, `card`,
  `tbox` and the hop chips accept the path of an `.svg` or `.png` file instead of a library ID. Only
  files from the provider's official icon set (AWS Architecture Icons, Azure architecture icons,
  Google Cloud icons), supplied by the user or downloaded from the provider's own icon page, used
  unchanged (not recoloured, cropped, redrawn or combined) and for that provider's service only. Read
  the usage terms on the download page before the first use; the icon sets are not bundled with this
  skill and are never committed to a repository with the deck. When no official file is available,
  use the generic Fortinet icons above and name the service in the label ("Transit hub", "VPC"); do
  not take provider icons from image searches, screenshots or third-party icon sites. Say in the chat
  reply which provider icons were used and where they came from.
- Do not mix both styles for the same kind of object on one slide: either every native hub is a
  provider icon or none is.

## Call order and z-order

- `zone` and `lane` send their shapes behind everything else, so they can be called at any time.
  Nested zones: outer zone first, then the inner ones.
- Then `link` and `path` (lines end at node centres and at box edges, the shapes drawn afterwards
  cover the ends), then `node`, `hub`, `pbox`, `gbox`, `card`, `tbox`, then `step`, `barrow`,
  `status`, `tags`, last `flow_strip` and `legend`.
- `node`, `hub` and `step` take centre coordinates (links run from centre to centre), everything else
  the top-left corner. `I(inches)` converts to EMU. `cols()` and `rows()` from ftnt_deck.py split a
  width or height into equal parts.
- A link that has to end on the rim of a disc and stay visible (hub and spoke) ends at
  `cx +/- 0.43 * d` instead of the centre.

## Helper reference (`ArchDeck`)

| Call | Returns / notes |
|---|---|
| `zone(s, x, y, w, h, title=None, color=BLUE, fill=WHITE, kicker=None, dash=False, shade=None, align="ctr", title_size=12)` | y where content starts. `fill="tint"` for a tinted zone. With `align="l"` do not also set a kicker |
| `lane(s, x, y, w, h, label, color=GREEN)` | x where content starts (0.42 in right of the lane's left edge) |
| `node(s, cx, cy, d, icon, label=None, sub=None, ring=SILVER, halo=HALO, label_w=None, size=10.5, icon_ratio=0.56)` | y of the lower rim. `halo=None`: plain ring icon |
| `hub(s, cx, cy, d, icon, title=None, sub=None, color=PURPLE)` | text inside the ring needs d of 1.8 in or more |
| `pbox(s, x, y, w, h, color, icon, title, sub=None, pills=None, title_size=None)` | `icon` may be a list (two discs). Under 1 in height it falls back to `gbox` |
| `gbox(s, x, y, w, h, color, icon, t1, t2, icons=1, isz=502920, dark_text=False)` | horizontal product box in the diagram look |
| `card(s, x, y, w, h, icon, title, sub=None, bar=None, side="l", ring=None, title_size=11.5)` | `side="r"` puts the bar on the right edge |
| `tbox(s, x, y, w, h, title, sub=None, color=BLUE, icon=None)` | segment box; larger ones can carry nodes or cards on top |
| `tags(s, x, y, labels, color=BLUE, w=None, h=None, gap=None, size=9)` | x after the last pill |
| `status(s, x, y, text, color=RED, w=None, h=None)` | gradient pill, one or two words |
| `link(s, x1, y1, x2, y2, color=SILVER, w=THIN, arrow=None, dash=False, dots=False, label=None, alpha=None)` | `arrow`: "end", "start", "both". `alpha` in 1/1000 %, 40000 = 40 % |
| `path(s, pts, color=RED, w=FLOW, arrow="end", dash=False, alpha=None)` | polyline of straight segments |
| `barrow(s, x, y, w, h, color=BLUE, label=None, kind="right", size=9)` | labels only on horizontal arrows of 0.36 in height or more |
| `step(s, cx, cy, n, color=PURPLE, d=None)` | default diameter 0.28 in |
| `flow_strip(s, y, title, sub, hops, slots=None, h=None, x0=LEFT, width=CONTENT_W, label_w=None, color=BLUE, align="ctr")` | y below the strip. hops: `(icon, name, sub[, accent[, step]])` |
| `legend(s, y, items, x=LEFT, size=9)` | items: `(label, accent, "line" / "dash" / "arrow" / "box")` |
| `icon(s, icon_id_or_file, x, y, size)` | library ID or provider icon file |

## QA for diagram slides (in addition to the checklist in SKILL.md)

- Render and look at every diagram slide at 110 dpi or more. A diagram is never delivered unseen.
- The Fortinet control point is the first thing the eye lands on; nothing else is saturated.
- No line runs through a label, an icon or a zone name; no line ends in empty space; arrowheads are
  visible (not hidden under the box they point to: end the line at the box edge).
- Every label fits on one line (two for long German words), nothing touches a zone outline, node
  labels do not collide with their neighbours (widen the pitch or set `label_w`).
- Step numbers in the diagram and on the flow strip match; strips on one slide are aligned.
- Colours follow the semantics table on every slide; the legend lists only what the slide shows.
- Icons mean what the label says; provider icons are official, unchanged and consistent.
- `lint` is clean, `validate.py --original <template>` passes.

## Lessons learned

- A zone is white and opaque: a line drawn before it would vanish, which is why `zone` and `lane`
  move themselves to the back. Boxes and nodes do not: draw the links before them.
- Diagonal links only between a card edge and a hub rim. Inside a zone use `path` elbows; a diagonal
  through a row of nodes always hits a label.
- A hop name of more than about 14 characters wraps in a seven-hop strip: shorten the name and move
  the detail to the hop's sub line.
- Strips with different hop counts line up only with the same `slots` and `label_w`; `align="l"`
  starts the shorter one at the left of the grid.
- A zone name under a node or behind a trunk line is unreadable: keep the 0.45 in title band free.
- Labelled block arrows need their gap planned from the start; squeezing one into 0.5 in afterwards
  costs a full re-layout.
- Tinted zones (`fill="tint"`) are for the untrusted or trusted side only. Tinting every zone brings
  back the flat look this style replaces.
- Private example prefixes on slides come from the RFC 1918 ranges, public ones from the RFC 5737
  documentation ranges, unless the user gives real ones.

## Helper library, part 3 (write this block to ftnt_arch.py)

Needs `ftnt_deck.py` and `ftnt_modern.py` (SKILL.md, parts 1 and 2) in the same directory.

```python
"""ftnt_arch.py - architecture diagram layer of the Fortinet house style (references/architecture-diagrams.md).

Zone frames, halo nodes, hubs, vertical gradient product boxes, diagram cards, links with end dots and
label pills, labelled block arrows, step badges, flow strips, lanes and a legend, on top of ModernDeck.
Geometry in EMU (I(inches) converts). node, hub and step take centre coordinates, because links run
from centre to centre; everything else takes the top-left corner."""
import os
from ftnt_modern import *
from ftnt_deck import PALETTE

# lighter top stops: diagram fills run top to bottom from LITE[accent] to DARK[accent]
LITE = {RED: "EE5B50", BLUE: "5AA0F0", PURPLE: "A985E0", TEAL: "4FD8DE", GREEN: "5CC795",
        YELLOW: "FFD35C", GREY: "8F9295", SILVER: "C9CED6", INK: "565656"}
HALO, HOP, HOP_LINE = "DDE3EC", "F4F6FA", "C9CED6"      # node halo, neutral hop chip and its border
PALETTE.update(list(LITE.values()) + [HALO, HOP, HOP_LINE])
ARCH_SHADOW = dict(blur=292608, dist=109728, alpha=22000, size=100000)   # 0.32 in blur, 0.12 in down
THIN, FLOW, BOLD, TRUNK = 19050, 28575, 38100, 88900    # line weights: 1.5, 2.25, 3 and 7 pt
ARROWS = {"right": MSO_SHAPE.RIGHT_ARROW, "left": MSO_SHAPE.LEFT_ARROW, "both": MSO_SHAPE.LEFT_RIGHT_ARROW,
          "down": MSO_SHAPE.DOWN_ARROW, "up": MSO_SHAPE.UP_ARROW, "updown": MSO_SHAPE.UP_DOWN_ARROW}


def I(inches):
    return int(inches * 914400)


def on_white(color):
    """Accent as a text colour on white or on a light tint."""
    return BODY_GREY if color in (GREY, SILVER, INK) else ON_LIGHT.get(color, color)


def _ln(shape, color, w, dash=False, head=False, tail=False, alpha=None):
    """Line styling python-pptx has no API for: round caps, dash, arrowheads, transparency."""
    shape.line.color.rgb, shape.line.width = rgb(color), Emu(w)
    ln = shape.line._get_or_add_ln()
    ln.set("cap", "rnd")
    if alpha:
        etree.SubElement(ln.find(qn("a:solidFill"))[0], qn("a:alpha")).set("val", str(alpha))
    if dash:                                    # schema order: fill, prstDash, join, headEnd, tailEnd
        etree.SubElement(ln, qn("a:prstDash")).set("val", "dash")
    etree.SubElement(ln, qn("a:round"))
    for tag, on in (("a:headEnd", head), ("a:tailEnd", tail)):
        if on:
            etree.SubElement(ln, qn(tag)).set("type", "triangle")
    return shape


class ArchDeck(ModernDeck):
    """ModernDeck plus the architecture diagram vocabulary. Use it for the whole deck."""

    # ---------------------------------------------------------------- icons
    def icon(self, slide, icon_id, x, y, size, white=False, px=512):
        """Fortinet library icon by ID, or a provider icon file (svg or png from the official AWS, Azure
        or Google Cloud icon pack) for a native cloud service. Files are fitted into the square, unchanged."""
        if not (icon_id.lower().endswith((".svg", ".png")) and os.path.exists(icon_id)):
            return super().icon(slide, icon_id, x, y, size, white, px)
        from PIL import Image
        stem, png = os.path.splitext(os.path.basename(icon_id))[0], icon_id
        if icon_id.lower().endswith(".svg"):
            import cairosvg
            png = os.path.join(self.icons.dir, f"ext-{stem}-{px}.png")
            if not os.path.exists(png):
                cairosvg.svg2png(url=icon_id, write_to=png, output_width=px)
        pw, ph = Image.open(png).size
        k = min(size / pw, size / ph)
        w, h = int(pw * k), int(ph * k)
        pic = slide.shapes.add_picture(png, Emu(x + (size - w) // 2), Emu(y + (size - h) // 2), Emu(w), Emu(h))
        pic.name = f"Icon ext {stem}"
        pic._element.find(qn("p:nvPicPr")).find(qn("p:cNvPr")).set("descr", os.path.basename(icon_id))
        return pic

    # ---------------------------------------------------------------- containers
    @staticmethod
    def _backdrop(slide, *shapes):
        """Send zone and lane shapes behind every other shape, after the zones that already exist, so a
        zone never covers a link, node or box, whatever the call order. Nested zones: outer one first."""
        tree, own = slide.shapes._spTree, [sh._element for sh in shapes]
        anchor = None
        for el in tree:
            nv = el.find(".//" + qn("p:cNvPr"))
            if el not in own and nv is not None and (nv.get("name", "").startswith(("Zone ", "Lane "))
                                                     or el.find(".//" + qn("p:ph")) is not None):
                anchor = el
        for el in own:
            tree.remove(el)
            if anchor is None:
                tree.insert(2, el)                  # right after nvGrpSpPr and grpSpPr
            else:
                anchor.addnext(el)
            anchor = el

    def zone(self, slide, x, y, w, h, title=None, color=BLUE, fill=WHITE, kicker=None, dash=False, shade=None,
             align="ctr", title_size=12):
        """Zone frame: white container with a 2.25 pt accent outline, a large soft shadow and the zone
        name in the accent colour at the top. fill="tint" gives a light accent fill (untrusted or trusted
        zones). dash=True is a dashed frame without shadow (availability zone, planned or optional scope).
        kicker: small upper-case tag top left (provider or platform). Returns the y where content starts."""
        sh = FortiDeck.rounded(self, slide, x, y, w, h, LIGHT_END[TINT[color]] if fill == "tint" else fill,
                               color, min(I(0.26), int(min(w, h) * 0.12)))
        _ln(sh, color, THIN if dash else FLOW, dash=dash)
        if shade or (shade is None and not dash):
            shadow(sh, **ARCH_SHADOW)
        sh.name, parts = f"Zone {title or kicker or 'frame'}", [sh]
        if kicker:
            parts.append(self.text(slide, x + I(0.16), y + I(0.08), I(1.4), I(0.22), kicker.upper(), size=8,
                                   bold=True, color=on_white(color), anchor="ctr", insets=(0, 0)))
        if title:
            parts.append(self.text(slide, x + I(0.16), y + I(0.07), w - I(0.32), I(0.32), title, size=title_size,
                                   bold=True, color=on_white(color), align=align, anchor="ctr", insets=(0, 0)))
        for t in parts[1:]:
            t.name = "Zone label"
        self._backdrop(slide, *parts)
        return y + (I(0.45) if title else I(0.16))

    def lane(self, slide, x, y, w, h, label, color=GREEN):
        """Tinted row inside a zone with a rotated label tab on the left (one lane per VPC, VLAN, Purdue
        level or security zone). Returns the x where content starts."""
        band = FortiDeck.rounded(self, slide, x, y, w, h, LIGHT_END[TINT[color]], TINT[color], I(0.07))
        band.name = f"Lane {label}"
        tab = FortiDeck.rounded(self, slide, x, y, I(0.3), h, TINT[color], None, I(0.07))
        self.shape_text(tab, label, size=8.5, color=TINT_TEXT[color], insets=(0, 0))
        tab.text_frame._txBody.find(qn("a:bodyPr")).set("vert", "vert270")
        tab.name = "Lane label"
        self._backdrop(slide, band, tab)
        return x + I(0.42)

    # ---------------------------------------------------------------- nodes
    def node(self, slide, cx, cy, d, icon, label=None, sub=None, ring=SILVER, halo=HALO, label_w=None, size=10.5,
             icon_ratio=0.56):
        """Halo node for everything that is not a Fortinet control point (users, sites, workloads, native
        cloud services, devices): light halo disc, white disc with a 2.25 pt ring, icon, label underneath.
        ring=RED marks a threat, ring=<accent> a member of that zone. halo=None gives a plain ring icon."""
        di = int(d * 0.82) if halo else d
        if halo:
            FortiDeck.circle(self, slide, cx - d // 2, cy - d // 2, d, halo)
        FortiDeck.circle(self, slide, cx - di // 2, cy - di // 2, di, WHITE, ring, FLOW)
        isz = int(di * icon_ratio)
        self.icon(slide, icon, cx - isz // 2, cy - isz // 2, isz)
        if label:
            lw = label_w or max(int(d * 1.9), I(1.1))
            paras = [[(label, {"size": size, "bold": True})]]
            if sub:
                paras.append([(sub, {"size": 9, "color": BODY_GREY})])
            self.text(slide, cx - lw // 2, cy + d // 2 + I(0.04), lw, I(0.42 if sub else 0.24), paras, align="ctr",
                      insets=(0, 0))
        return cy + d // 2

    def hub(self, slide, cx, cy, d, icon, title=None, sub=None, color=PURPLE):
        """Central hub of a hub-and-spoke diagram: tinted halo, white disc with a 3 pt accent ring, large
        icon, name and sub line inside the ring (d of 1.8 in or more) or no text at all."""
        FortiDeck.circle(self, slide, cx - d // 2, cy - d // 2, d, TINT[color])
        di = int(d * 0.86)
        FortiDeck.circle(self, slide, cx - di // 2, cy - di // 2, di, WHITE, color, BOLD)
        isz = int(di * (0.42 if title else 0.56))
        self.icon(slide, icon, cx - isz // 2, cy - (int(di * 0.34) if title else isz // 2), isz)
        if title:
            paras = [[(title, {"size": 12, "bold": True, "color": on_white(color)})]]
            if sub:
                paras.append([(sub, {"size": 9, "color": BODY_GREY})])
            self.text(slide, cx - int(di * 0.42), cy + int(di * 0.1), int(di * 0.84), int(di * 0.3), paras,
                      align="ctr", anchor="ctr", insets=(0, 0))

    def step(self, slide, cx, cy, n, color=PURPLE, d=None):
        """Numbered step badge on a traffic path: accent disc with a white outline. Use the same numbers
        in the flow strip under the diagram."""
        d = d or I(0.28)
        c = self.circle(slide, cx - d // 2, cy - d // 2, d, color, WHITE, 15875)
        self.shape_text(c, str(n), size=10 if d < I(0.34) else 11, color=INK if color == YELLOW else WHITE,
                        insets=(0, 0))
        c.text_frame.word_wrap = False
        return c

    # ---------------------------------------------------------------- boxes and cards
    def _gfill(self, sh, color):
        grad(sh, LITE.get(color, color), DARK[color], 5400000)
        return shadow(sh, **ARCH_SHADOW)

    def pbox(self, slide, x, y, w, h, color, icon, title, sub=None, pills=None, title_size=None):
        """Product box, the Fortinet control point of a diagram: vertical gradient box, coloured icon in
        a white disc centred at the top (a list gives several discs), white name and sub line centred
        below, optional tint pills for its functions at the bottom. Boxes under 1 in high fall back to
        the horizontal layout (gbox)."""
        icons = list(icon) if isinstance(icon, (list, tuple)) else [icon]
        if h < I(1.0):
            return self.gbox(slide, x, y, w, h, color, icons, title, sub or "", icons=len(icons),
                             isz=min(I(0.5), h - I(0.16)))
        self._gfill(FortiDeck.rounded(self, slide, x, y, w, h, color, None,
                                      max(I(0.1), min(I(0.3), int(min(w, h) * 0.1)))), color)
        d = min(I(0.72), max(I(0.42), int(min(w, h) * 0.39)))
        top, gap = y + max(I(0.14), int(d * 0.3)), int(d * 0.18)
        bx = x + (w - len(icons) * d - (len(icons) - 1) * gap) // 2
        for k, ic in enumerate(icons):
            FortiDeck.circle(self, slide, bx + k * (d + gap), top, d, WHITE)
            isz = int(d * 0.7)
            self.icon(slide, ic, bx + k * (d + gap) + (d - isz) // 2, top + (d - isz) // 2, isz)
        tcol, ty = (INK if color == YELLOW else WHITE), top + d + I(0.1)
        paras = [[(title, {"size": title_size or (13 if w >= I(2.4) else 11), "bold": True, "color": tcol})]]
        if sub:
            paras.append([(sub, {"size": 9, "color": tcol})])
        self.text(slide, x + I(0.06), ty, w - I(0.12), I(0.5), paras, align="ctr", insets=(0, 0))
        if pills:
            ph = min(I(0.4), int((y + h - I(0.25) - (ty + I(0.6))) / (len(pills) * 1.4)))
            pg = int(ph * 0.4)
            py = y + h - I(0.25) - len(pills) * ph - (len(pills) - 1) * pg
            for k, p in enumerate(pills):
                self.chip(slide, x + I(0.22), py + k * (ph + pg), w - I(0.44), ph, p, TINT[color], TINT_TEXT[color],
                          size=10, radius=ph // 2)
        return ty + I(0.5)

    def gbox(self, slide, x, y, w, h, color, icon, t1, t2, icons=1, isz=502920, dark_text=False):
        """Horizontal product box (icon discs left, text right) in the diagram look: vertical gradient,
        diagram shadow, white sub line."""
        n0 = len(slide.shapes)
        super().gbox(slide, x, y, w, h, color, icon, t1, t2, icons, isz, dark_text or color == YELLOW)
        self._gfill(slide.shapes[n0], color)
        if not (dark_text or color == YELLOW):
            for r in list(slide.shapes)[-1].text_frame.paragraphs[-1].runs:
                r.font.color.rgb = rgb(WHITE)

    def card(self, slide, x, y, w, h, icon, title, sub=None, bar=None, side="l", ring=None, title_size=11.5):
        """White diagram card for destinations, sites, services and functions: soft shadow, icon left,
        bold name and grey sub line. bar=<accent> adds the 0.09 in colour bar on the left or right edge
        (side="r"), ring=<accent> puts the icon into a ringed disc."""
        r = max(I(0.08), min(I(0.13), int(min(w, h) * 0.12)))
        shadow(FortiDeck.rounded(self, slide, x, y, w, h, WHITE, None, r), **ARCH_SHADOW)
        bw = I(0.09) if bar else 0
        if bar:
            FortiDeck.rect(self, slide, x if side == "l" else x + w - bw, y, bw, h, bar)
        ix = x + I(0.16) + (bw if side == "l" else 0)
        if ring:
            d = min(I(0.68), h - I(0.28))
            self.node(slide, ix + d // 2, y + h // 2, d, icon, ring=ring, halo=None, icon_ratio=0.6)
        else:
            d = min(I(0.46), h - I(0.24))
            self.icon(slide, icon, ix, y + (h - d) // 2, d)
        tx = ix + d + I(0.13)
        paras = [[(title, {"size": title_size, "bold": True})]]
        if sub:
            paras.append([(sub, {"size": 9.5, "color": BODY_GREY})])
        self.text(slide, tx, y + I(0.04), x + w - tx - I(0.1) - (bw if side == "r" else 0), h - I(0.08), paras,
                  anchor="ctr", insets=(0, 0))

    def tbox(self, slide, x, y, w, h, title, sub=None, color=BLUE, icon=None):
        """Tinted segment box inside a zone (subnet, VLAN, VRF, security zone): light accent fill with a
        1.25 pt accent outline, name in the accent text colour, grey sub line (prefix, VLAN ID), optional
        icon on a white tile on the left. Put nodes or cards on top of larger ones."""
        sh = FortiDeck.rounded(self, slide, x, y, w, h, LIGHT_END[TINT[color]], color, I(0.08))
        _ln(sh, color, 15875)
        tx = x + I(0.12)
        if icon:
            t = min(I(0.56), h - I(0.2))
            FortiDeck.rounded(self, slide, tx, y + (h - t) // 2, t, t, WHITE, None, I(0.07))
            self.icon(slide, icon, tx + int(t * 0.14), y + (h - t) // 2 + int(t * 0.14), t - 2 * int(t * 0.14))
            tx += t + I(0.12)
        paras = [[(title, {"size": 10.5, "bold": True, "color": TINT_TEXT[color]})]]
        if sub:
            paras.append([(sub, {"size": 9, "color": BODY_GREY})])
        self.text(slide, tx, y + I(0.06), x + w - tx - I(0.08), I(0.42) if not icon else h - I(0.12), paras,
                  anchor="ctr" if icon else "t", insets=(0, 0))
        return sh

    def tags(self, slide, x, y, labels, color=BLUE, w=None, h=None, gap=None, size=9):
        """Row of tint pills (Prod / Test / Dev, VLANs, protocols). Returns the x after the last pill."""
        h, gap = h or I(0.26), gap or I(0.05)
        for lab in labels:
            ww = w or I(0.075) * len(lab) + I(0.24)
            self.chip(slide, x, y, ww, h, lab, TINT[color], TINT_TEXT[color], size=size, radius=h // 2)
            x += ww + gap
        return x

    def status(self, slide, x, y, text, color=RED, w=None, h=None):
        """Gradient status pill on the corner of a card or zone (EXPOSED, INSPECTED, PREVIEW)."""
        h = h or I(0.26)
        w = w or I(0.08) * len(text) + I(0.3)
        return self.chip(slide, x, y, w, h, text, color, INK if color == YELLOW else WHITE, size=9, radius=h // 2)

    # ---------------------------------------------------------------- connections (draw them before the boxes)
    def link(self, slide, x1, y1, x2, y2, color=SILVER, w=THIN, arrow=None, dash=False, dots=False, label=None,
             alpha=None):
        """Straight connection. Default: thin silver attachment line. Traffic: color=<accent>, w=FLOW,
        arrow="end" or "both". Trunk between hubs: w=TRUNK. dots=True: 3 pt accent line with end dots, the
        named connection of a hub-and-spoke diagram; label puts a gradient pill on the middle of the line."""
        c = slide.shapes.add_connector(MSO_CONNECTOR.STRAIGHT, Emu(x1), Emu(y1), Emu(x2), Emu(y2))
        _ln(c, LITE.get(color, color) if dots else color, BOLD if dots and w == THIN else w, dash,
            head=arrow in ("start", "both"), tail=arrow in ("end", "both"), alpha=alpha)
        if dots:
            for px, py in ((x1, y1), (x2, y2)):
                FortiDeck.circle(self, slide, px - I(0.07), py - I(0.07), I(0.14), DARK.get(color, color))
        if label:
            pw, ph = max(I(0.9), I(0.085) * len(label) + I(0.4)), I(0.3)
            mx, my = (x1 + x2) // 2, (y1 + y2) // 2
            p = FortiDeck.rounded(self, slide, mx - pw // 2, my - ph // 2, pw, ph, color, None, ph // 2)
            grad(p, LITE.get(color, color), DARK.get(color, color), 0)
            self.shape_text(p, label, size=9, color=INK if color == YELLOW else WHITE, insets=(0, 0))
        return c

    def path(self, slide, pts, color=RED, w=FLOW, arrow="end", dash=False, alpha=None):
        """Traffic path along straight segments, [(x, y), ...]: elbows instead of diagonals inside zones.
        Arrowhead on the last segment ("end"), on both ends ("both") or none (None)."""
        for k in range(len(pts) - 1):
            a = ("start" if k == 0 and arrow == "both" else None, "end" if k == len(pts) - 2 and arrow else None)
            self.link(slide, *pts[k], *pts[k + 1], color=color, w=w, dash=dash, alpha=alpha,
                      arrow="both" if all(a) else a[0] or a[1])

    def barrow(self, slide, x, y, w, h, color=BLUE, label=None, kind="right", size=9):
        """Block arrow in the gap between two zones or boxes, gradient from the tail to the darker tip.
        kind: right, left, both, down, up, updown. A label (SD-WAN, IPsec, Mgmt, Logs) needs a horizontal
        arrow of 0.36 in height or more and about 0.5 in plus 0.085 in per character in length."""
        sh = slide.shapes.add_shape(ARROWS[kind], Emu(x), Emu(y), Emu(w), Emu(h))
        self._style(sh, color, None)
        c1, c2 = LITE.get(color, color), DARK.get(color, color)
        vertical = kind in ("down", "up", "updown")
        grad(sh, *((c2, c1) if kind in ("left", "up") else (c1, c2)), 5400000 if vertical else 0)
        if label:
            self.shape_text(sh, label, size=size, color=INK if color == YELLOW else WHITE, insets=(0, 0))
            sh.text_frame.word_wrap = False
        return sh

    # ---------------------------------------------------------------- explanation rows
    def flow_strip(self, slide, y, title, sub, hops, slots=None, h=None, x0=LEFT, width=CONTENT_W, label_w=None,
                   color=BLUE, align="ctr"):
        """Traffic flow as a row of hop chips under the diagram: white bar with a soft shadow, scenario
        name left, then one chip per hop with small gradient arrows between them.
        hops: [(icon, name, sub)] or (icon, name, sub, accent) or (icon, name, sub, accent, step).
        accent marks the control point (tinted chip, name in the accent, accent arrow into it); step puts
        the numbered badge of the diagram on the chip. Several strips on one slide share a grid when
        they get the same slots (hop count of the longest strip) and the same label_w (default: fitted to
        the title, 1.15 in or more); align="l" starts the hops at the left of the grid instead of centring
        them. color: accent of the scenario name (GREY for "without", RED for "with"). Returns the y below."""
        h, label_w = h or I(0.68), label_w or max(I(1.15), int(I(0.098) * len(title)) + I(0.12))
        shadow(FortiDeck.rounded(self, slide, x0, y, width, h, WHITE, None, int(h * 0.3)), **ARCH_SHADOW)
        paras = [[(title, {"size": 11, "bold": True, "color": TINT_TEXT[color]})]]
        if sub:
            paras.append([(sub, {"size": 9, "color": BODY_GREY})])
        self.text(slide, x0 + I(0.16), y, label_w, h, paras, anchor="ctr", insets=(0, 0))
        n, slot = slots or len(hops), I(0.28)
        avail = width - label_w - I(0.34)
        cw = min(I(1.55), int((avail - (n - 1) * slot) / n))
        ch, cy = h - I(0.18), y + I(0.09)
        used = (n if align == "l" else len(hops)) * (cw + slot) - slot
        x = x0 + label_w + I(0.2) + (avail - used) // 2
        for k, hop in enumerate(hops):
            ic, name, hsub, acc, num = (tuple(hop) + (None, None))[:5]
            if k:
                a = I(0.2)
                self.barrow(slide, x - slot + (slot - a) // 2, cy + (ch - a) // 2, a, a, acc or BLUE)
            chip = FortiDeck.rounded(self, slide, x, cy, cw, ch, LIGHT_END[TINT[acc]] if acc else HOP,
                                     TINT[acc] if acc else HOP_LINE, I(0.1))
            chip.name = f"Hop {name}"
            isz = min(I(0.3), ch - I(0.16))
            self.icon(slide, ic, x + I(0.07), cy + (ch - isz) // 2, isz)
            hp = [[(name, {"size": 9.5, "bold": True, "color": on_white(acc) if acc else BLACK})]]
            if hsub:
                hp.append([(hsub, {"size": 8.5, "color": BODY_GREY})])
            self.text(slide, x + isz + I(0.12), cy, cw - isz - I(0.14), ch, hp, anchor="ctr", insets=(0, 0))
            if num is not None:
                self.step(slide, x + I(0.02), cy + I(0.02), num, d=I(0.26))
            x += cw + slot
        return y + h

    def legend(self, slide, y, items, x=LEFT, size=9):
        """Legend row with samples. items: [(label, accent, style)], style: line, dash, arrow or box."""
        for label, color, style in items:
            if style == "box":
                grad(FortiDeck.rounded(self, slide, x, y + I(0.03), I(0.34), I(0.16), color, None, I(0.04)),
                     LITE.get(color, color), DARK[color], 5400000)
            else:
                self.link(slide, x, y + I(0.11), x + I(0.34), y + I(0.11), color=color, w=FLOW, dash=style == "dash",
                          arrow="end" if style == "arrow" else None)
            tw = I(0.075) * len(label) + I(0.2)
            self.text(slide, x + I(0.42), y, tw, I(0.22), label, size=size, color=BODY_GREY, anchor="ctr",
                      insets=(0, 0))
            x += I(0.42) + tw + I(0.2)
        return x
```

## Worked example (tested: builds, `lint` returns no warnings, `validate.py` passes, every slide rendered and checked)

Six diagram slides, one per layout recipe above. Copy the slide that is closest to what is asked and
change the content; keep the proportions. A real deck adds the title slide, agenda, sections and
closing slide as in SKILL.md.

```python
from ftnt_arch import *
d = ArchDeck("<skill dir>/assets/FTNT_PPT_16x9_Light_Template.pptx", icon_cache="icon_cache")
HUB, NET = "Router", "Cloud-Workload"      # or files from the provider's official icon pack, see "Icons"

# 1 overview: zones left to right, the FortiGate boxes are the only saturated elements, flow strip below
s, top = d.content("One inspection layer per region", "FortiGate VMs behind the transit hub of every cloud region, one control plane")
y0, zh = top + I(0.05), I(3.95)
zy = d.zone(s, LEFT, y0, I(1.95), zh, "Corporate", GREY)
d.node(s, LEFT + I(0.975), zy + I(0.7), I(1.0), "Multi-User", "Users", "Office and remote")
d.node(s, LEFT + I(0.975), zy + I(2.4), I(1.0), "Branch-Office", "Branches", "SD-WAN sites")
d.barrow(s, LEFT + I(2.03), y0 + I(2.4), I(0.52), I(0.4), GREEN, kind="both")
bx, bw = LEFT + I(2.61), I(6.65)
d.zone(s, bx, y0, bw, I(0.85), None, RED, fill="tint")
d.icon(s, "Cloud", bx + I(0.25), y0 + I(0.17), I(0.5))
d.text(s, bx + I(0.9), y0 + I(0.12), I(1.6), I(0.6), [[("Internet", {"size": 13, "bold": True, "color": RED})],
                                                       [("Untrusted", {"size": 10, "color": BODY_GREY})]], anchor="ctr", insets=(0, 0))
d.chip(s, bx + I(2.3), y0 + I(0.2), I(2.0), I(0.45), "Inbound: IPS, reputation", TINT[RED], TINT_TEXT[RED], size=9.5, radius=I(0.1))
d.chip(s, bx + I(4.45), y0 + I(0.2), I(2.0), I(0.45), "Outbound: web filter, SNAT", TINT[GREEN], TINT_TEXT[GREEN], size=9.5, radius=I(0.1))
ry, rw, rh = y0 + I(1.3), I(3.2), I(2.65)
hubs = [(bx + I(2.72), ry + I(1.17)), (bx + bw - I(2.72), ry + I(1.17))]
for k, name in enumerate(["Cloud Region A", "Cloud Region B"]):
    d.zone(s, bx + k * (bw - rw), ry, rw, rh, name, BLUE, kicker="cloud")
d.link(s, *hubs[0], *hubs[1], color=BLUE, w=TRUNK, alpha=40000)          # after the zones, before the nodes
for k, (hx, hy) in enumerate(hubs):
    zx = bx + k * (bw - rw)
    px = zx + I(0.2) if k == 0 else zx + rw - I(1.8)
    d.barrow(s, zx + rw // 2 - I(0.17), y0 + I(0.87), I(0.34), I(0.41), RED, kind="updown")
    d.pbox(s, px, ry + I(0.45), I(1.6), I(1.45), RED, "FortiGate-VM", "FortiGate VMs", "Inspection VPC")
    d.barrow(s, px + I(1.65) if k == 0 else px - I(0.43), hy - I(0.14), I(0.38), I(0.28), RED, kind="both")
    d.node(s, hx, hy, I(0.8), HUB)
    d.tags(s, px, ry + I(2.1), ["Prod", "Test", "Dev"], BLUE)
d.status(s, bx + bw // 2 - I(0.55), hubs[0][1] + I(0.5), "Hub peering", BLUE, w=I(1.1))
cx = bx + bw + I(0.25)
zy = d.zone(s, cx, y0, RIGHT - cx, zh, "Control plane", TEAL)
for k, (ic, t, b) in enumerate([("FortiManager", "FortiManager", "Central policy"), ("FortiAnalyzer", "FortiAnalyzer", "Logs and analytics"),
                                ("FortiGuard-Labs", "FortiGuard", "Threat intelligence")]):
    d.card(s, cx + I(0.18), zy + I(0.05) + k * I(1.13), RIGHT - cx - I(0.36), I(0.98), ic, t, b)
d.flow_strip(s, y0 + zh + I(0.2), "Egress", "Every region", [(NET, "Workload", "Spoke network"), (HUB, "Transit hub", "Default route"),
             ("FortiGate-VM", "FortiGate VM", "Inspects, SNAT", RED), ("Cloud", "Internet", "Allowed only")])
d.notes(s, "Every region has the same building block: a transit hub and a FortiGate pair in an inspection network. "
           "All traffic that leaves a spoke network passes the FortiGate. Policy and logs come from one control plane.")

# 2 traffic paths: elbow paths with numbered steps, the same numbers in the flow strips
s, top = d.content("Segmentation in the same and in another region", "Every flow between two networks passes a FortiGate")
y0, zw, zh = top + I(0.05), I(5.55), I(3.35)
for k, zx in enumerate([LEFT, RIGHT - zw]):
    m = 1 if k == 0 else -1                                              # the second region is mirrored
    px = zx + I(3.6) if k == 0 else zx + I(0.35)
    hx, hy = px + I(0.8), y0 + I(2.55)
    vx = zx + I(0.55) if k == 0 else zx + zw - I(2.35)
    d.zone(s, zx, y0, zw, zh, f"Cloud Region {'AB'[k]}", BLUE)
    d.path(s, [(vx + I(0.6), y0 + I(1.5)), (vx + I(0.6), hy + I(0.1)), (hx - m * I(0.45), hy + I(0.1))], RED, w=25400)
    d.path(s, [(hx - m * I(0.45), hy - I(0.1)), (vx + I(1.8), hy - I(0.1)), (vx + I(1.8), y0 + I(1.5))], TEAL, w=25400)
    d.link(s, hx, y0 + I(1.9), hx, hy - I(0.42), color=RED, w=FLOW, arrow="both")
    for j in range(4):
        d.node(s, vx + j * I(0.6), y0 + I(0.85), I(0.5), NET, f"VPC {j + 1}", size=9.5, label_w=I(0.6))
    d.pbox(s, px, y0 + I(0.45), I(1.6), I(1.4), RED, "FortiGate-VM", "FortiGate VM", "Inspection VPC")
    d.text(s, hx + I(0.08), y0 + I(1.98), I(0.9), I(0.2), "Inspect", size=10, bold=True, color=RED, insets=(0, 0))
    d.node(s, hx, hy, I(0.84), HUB, "Transit hub")
    for n, sx in ((1, vx + I(0.77)), (2, px + I(0.1)), (3, vx + I(1.97))):
        d.step(s, sx, y0 + (I(0.5) if n == 2 else I(0.62)), n)
x1, x2 = LEFT + I(4.86), RIGHT - zw + I(0.69)
d.barrow(s, x1, y0 + I(2.36), x2 - x1, I(0.38), BLUE, "Hub peering", kind="both")
FG = lambda region, n=2: ("FortiGate-VM", "FortiGate VM", region, RED, n)
yy = d.flow_strip(s, y0 + zh + I(0.16), "Scenario 1", "Same region", [(NET, "VPC 2", "Region A", None, 1), (HUB, "Transit hub", "Region A"),
                  FG("Region A"), (HUB, "Transit hub", "Region A"), (NET, "VPC 4", "Region A", None, 3)], slots=7)
d.flow_strip(s, yy + I(0.1), "Scenario 2", "Other region", [(NET, "VPC 2", "Region A", None, 1), (HUB, "Transit hub", "Region A"),
             FG("Region A"), ("Secure-SD-WAN", "Peering", "A to B"), FG("Region B"), (HUB, "Transit hub", "Region B"),
             (NET, "VPC 4", "Region B", None, 3)], slots=7)
d.notes(s, "Traffic between two networks of the same region is sent to the FortiGate by the hub and comes back inspected. "
           "Between regions it is inspected on both sides.")

# 3 hub and spoke: hub in the centre, cards with accent bars, named links with end dots
s, top = d.content("The transit hub connects every network", "One hub per region for cloud networks, data centres, branches and remote users")
hc, cw, ch = (SLIDE_W // 2, top + I(2.0)), I(3.15), I(1.0)
ys = [top + I(0.15), top + I(1.5), top + I(2.85)]
left = [(NET, "Spoke networks", "Dev, test, prod", GREEN, "Attachment"), ("FortiGate-VM", "FortiGate SD-WAN", "GRE tunnels with BGP", BLUE, "Connect"),
        ("Secure-SD-WAN", "Other cloud region", "Hub to hub, static routes", PURPLE, "Peering")]
right = [("Data-Center", "Data centre", "Private line", BLUE, "Private link"), ("Branch-Office", "Branches", "IPsec site to site", GREY, "VPN"),
         ("FortiSASE Cloud", "FortiSASE", "Remote users", TEAL, "Private access")]
for side, items in ((-1, left), (1, right)):
    for k, (ic, t, b, c, lab) in enumerate(items):                       # links first
        d.link(s, LEFT + cw if side < 0 else RIGHT - cw, ys[k] + ch // 2, hc[0] + side * I(0.95), hc[1] + (k - 1) * I(0.55),
               color=c, dots=True, label=lab)
    for k, (ic, t, b, c, lab) in enumerate(items):
        d.card(s, LEFT if side < 0 else RIGHT - cw, ys[k], cw, ch, ic, t, b, bar=c, side="l" if side < 0 else "r", ring=c)
d.hub(s, *hc, I(2.2), HUB, "Transit hub", "One per cloud region", PURPLE)
for (x, w), (n, ic, t, b, c) in zip(cols(3, gap=I(0.3)), [(1, "IPsec-VPN", "Attach", "Each network or site joins the hub", BLUE),
                                                           (2, "Router", "Associate", "Outbound: route table for its traffic", TEAL),
                                                           (3, "Monitoring", "Propagate", "Inbound: the hub learns the prefix", PURPLE)]):
    d.card(s, x, top + I(4.3), w, I(0.68), ic, t, b)
    d.step(s, x, top + I(4.3), n, c, d=I(0.34))
    if n < 3:
        d.barrow(s, x + w + I(0.06), top + I(4.54), I(0.18), I(0.2), c)
d.notes(s, "The hub is the only place where networks meet, so it is the place to steer traffic to the FortiGate.")

# 4 one control point with its functions: large product box with pills, labelled block arrows, destination cards
s, top = d.content("SD-WAN from the cloud to any site", "FortiOS SD-WAN links the cloud networks to every IPsec site")
y0, zw, zh = top + I(0.05), I(7.2), I(4.75)
hx, hy, ny = LEFT + I(2.35), y0 + I(2.2), [y0 + I(0.95), y0 + I(2.3), y0 + I(3.65)]
d.zone(s, LEFT, y0, zw, zh, "Cloud Region", BLUE)
for yy in ny:
    d.link(s, LEFT + I(0.75), yy, hx, hy)
for yy, name in zip(ny, ["Prod VPC", "Dev VPC", "Shared VPC"]):
    d.node(s, LEFT + I(0.75), yy, I(0.94), NET, name)
d.node(s, hx, hy, I(1.1), HUB, "Transit hub")
d.barrow(s, LEFT + I(3.0), hy - I(0.2), I(1.0), I(0.39), BLUE, "Control", kind="both")
d.pbox(s, LEFT + I(4.05), y0 + I(0.4), I(2.95), I(4.15), RED, "FortiGate-VM", "FortiGate VM", "SD-WAN hub",
       pills=["SD-WAN", "IPsec", "BGP, OSPF", "SLA health checks"])
cx = LEFT + zw + I(1.35)
for (ry, rh), (ic, t, b, lab) in zip(rows(4, y0 + I(0.1), zh - I(0.2), gap=I(0.2)), [
        ("Data-Center", "On-prem data centre", "IPsec over the private line", "SD-WAN"), ("Branch-Office", "Branch sites", "IPsec over internet", "IPsec"),
        ("Cloud", "Other clouds", "FortiGate to FortiGate", "SD-WAN"), ("Partnerships", "Partners", "IPsec, policy controlled", "IPsec")]):
    d.barrow(s, LEFT + zw + I(0.1), ry + rh // 2 - I(0.19), I(1.15), I(0.38), PURPLE, lab, kind="both")
    d.card(s, cx, ry, RIGHT - cx, rh, ic, t, b)
d.notes(s, "The FortiGate VM in the cloud is a full SD-WAN hub, so every site reaches the cloud networks over its best path.")

# 5 on-prem: lanes for levels, segment boxes, horizontal product boxes, legend
s, top = d.content("Plant network: segmentation by level", "A FortiGate between every level, one policy from IT to OT")
y0, zh = top + I(0.05), I(4.35)
zx, zw = LEFT + I(2.85), I(6.0)
fx = zx + I(4.0)
d.zone(s, LEFT, y0, I(2.3), zh, "Internet, untrusted", RED, fill="tint")
d.node(s, LEFT + I(1.15), y0 + I(1.1), I(0.95), "Botnet", "Botnets", ring=RED)
d.node(s, LEFT + I(1.15), y0 + I(2.75), I(0.95), "Partnerships", "Partners", "Remote maintenance")
d.barrow(s, LEFT + I(2.36), y0 + I(1.95), I(0.42), I(0.36), RED)
cy = d.zone(s, zx, y0, zw, zh, "Plant", GREY, kicker="site")
d.link(s, fx + I(0.9), cy + I(0.3), fx + I(0.9), y0 + zh - I(0.45), color=RED, w=FLOW, arrow="both")
for (ly, lh), (name, c, items) in zip(rows(3, cy, zh - I(0.6), gap=I(0.12)), [
        ("IT / DMZ", BLUE, [("Data-Center", "Jump host"), ("FortiAnalyzer", "Historian")]),
        ("Operations", TEAL, [("HMI", "SCADA"), ("Desktop", "Eng. station")]),
        ("Control", GREEN, [("PLC", "PLC line 1"), ("PLC", "PLC line 2")])]):
    lx = d.lane(s, zx + I(0.15), ly, zw - I(0.3), lh, name, c)
    for j, (ic, t) in enumerate(items):
        d.card(s, lx + j * I(1.7), ly + I(0.17), I(1.6), lh - I(0.34), ic, t, title_size=10.5)
    d.gbox(s, fx, ly + I(0.17), I(1.8), lh - I(0.34), RED, "FortiGate", "FortiGate", "Segmentation", isz=I(0.46))
rx = zx + zw + I(0.95)
d.barrow(s, zx + zw + I(0.08), y0 + I(1.95), I(0.8), I(0.38), TEAL, "Logs")
zy = d.zone(s, rx, y0, RIGHT - rx, zh, "Operations centre", TEAL)
for k, (ic, t, b) in enumerate([("FortiManager", "FortiManager", "Policy"), ("FortiAnalyzer", "FortiAnalyzer", "Logs"),
                                ("FortiSIEM", "FortiSIEM", "Detection")]):
    d.card(s, rx + I(0.18), zy + I(0.05) + k * I(1.22), RIGHT - rx - I(0.36), I(1.0), ic, t, b)
d.legend(s, y0 + zh + I(0.18), [("Inspected traffic", RED, "arrow"), ("Logging", TEAL, "arrow"), ("FortiGate", RED, "box")])
d.notes(s, "Each level is a segment of its own. Traffic between levels passes a FortiGate, logs go to the operations centre.")
# 6 nested zones: a network with dashed availability zones, segment boxes, before and after as flow strips
s, top = d.content("Inspection network in two availability zones", "One FortiGate VM per zone, the same segments in both")
y0, zx, zw, zh = top, LEFT + I(3.4), I(5.9), I(3.5)
d.zone(s, zx, y0, zw, zh, "Inspection network 10.0.0.0/20", BLUE, kicker="region a")
d.status(s, zx + zw - I(1.05), y0 + I(0.1), "2 zones", BLUE)
for k in range(2):
    ax = zx + I(0.2) + k * I(2.85)
    ay = d.zone(s, ax, y0 + I(0.5), I(2.65), zh - I(0.7), f"Zone {'ab'[k]}", BLUE, dash=True, title_size=10)   # outer zone first
    d.tbox(s, ax + I(0.15), ay - I(0.05), I(2.35), I(0.68), "Public segment", f"10.0.{k}.0/24", RED, icon="Cloud")
    d.gbox(s, ax + I(0.15), ay + I(0.73), I(2.35), I(0.68), RED, "FortiGate-VM", "FortiGate VM", "Inspects every flow", isz=I(0.44))
    d.tbox(s, ax + I(0.15), ay + I(1.51), I(2.35), I(0.68), "Transit segment", f"10.0.{k + 8}.0/24", PURPLE, icon="Router")
rx = zx + zw + I(0.3)
for k, (lft, rgt, c) in enumerate([(("Segmentation", "Segments", "One set per zone"), ("High-Availability", "Active-active", "Both zones carry traffic"), BLUE),
                                   (("Router", "Route tables", "Next hop: FortiGate"), ("FortiManager", "One policy", "Same rules in both zones"), PURPLE),
                                   (("Server-Load-Balancing", "Load balancer", "Spreads the flows"), ("FortiAnalyzer", "One log view", "Every flow, both zones"), TEAL)]):
    d.card(s, LEFT, y0 + k * I(1.25), I(3.1), I(1.0), *lft, bar=c)
    d.card(s, rx, y0 + k * I(1.25), RIGHT - rx, I(1.0), *rgt, bar=c, side="r")
GRID = dict(slots=4, label_w=I(1.8))                                    # one grid for both strips
yy = d.flow_strip(s, y0 + zh + I(0.15), "Without FortiGate", "Security groups only", [("Cloud", "Internet", "Any source"),
                  ("Server-Load-Balancing", "Load balancer", "Security groups"), ("Cloud-Workload", "Application", "Directly exposed")],
                  color=GREY, align="l", **GRID)
d.flow_strip(s, yy + I(0.1), "With FortiGate", "Bump in the wire", [("Cloud", "Internet", "Any source"),
             ("FortiGate-VM", "FortiGate VM", "Inspects, allows", RED), ("Server-Load-Balancing", "Load balancer", "Unchanged"),
             ("Cloud-Workload", "Application", "Clean traffic")], color=RED, **GRID)
d.notes(s, "Both availability zones have the same segments and one FortiGate VM each, so a zone can fail without a policy change.")
d.save("architecture_example.pptx")
print(lint("architecture_example.pptx"))
```
