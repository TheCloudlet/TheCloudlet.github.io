+++
title = "Polymorphism Down to C: Intent, Dispatch, and .text Bloat"
author = ["Yi-Ping Pan (Cloudlet)"]
description = "Cutting std::visit .text size by 84% at the same runtime, and mapping the same three C dispatch patterns across C++, MLIR, Rust, and Haskell."
date = 2026-12-31
draft = false
[taxonomies]
  tags = ["polymorphism", "cpp", "templates", "mlir", "rust", "haskell"]
  categories = ["systems-programming"]
[extra]
  toc = true
  static_thumbnail = "images/2026-12-31-polymorphism-down-to-c.jpg"
+++

## Using Polymorphism Without Really Understanding It {#using-polymorphism-without-really-understanding-it}

For years I used polymorphism patterns wherever a C++ codebase called for them:
`virtual` methods, CRTP (Curiously Recurring Template Pattern, `Base<Derived>`
static dispatch), `isa<>` in LLVM/MLIR, overloaded helpers, templates, and
`std::variant`. I copied each idiom from surrounding code without being able to
explain how the mechanisms related or when one choice turned expensive.

I started digging into polymorphism because of a real problem. During a
systematic instruction-cache analysis, I found a few patterns that bloated
`.text`, and adding more types only made `.text` grow faster. I already knew the
fix by gut feeling, but before recommending a pattern to others, I wanted to be
sure I actually understood how to structure a codebase that keeps both speed and
small code size.

It took me over two weeks of after-work hours reading papers and PL (Programming
Language) books I had never read before, and going through different programming
languages I have fun with to see how other people think about and handle this
problem. (It was interesting to discover how each language bakes its syntax to
steer users through its designer's decisions.)

I eventually solved this in my own way, reducing a two-variant `std::visit`
example's executable `.text` by 84% (6.43× smaller) at the same runtime. TL;DR:
first categorize the code's semantic intent using Cardelli and Wegner's 1985
paper, then pick one of three dispatch mechanisms using a C-level decision tree,
and finally pull the common core out from the type-specific edges. Feel free to
email me if you have a better approach; I am always happy to learn more.


## Three Steps: Intent, Dispatch, and Extracting the Common Core {#three-steps-intent-dispatch-and-extracting-the-common-core}


### Step 1: Semantic intent (Cardelli and Wegner, 1985) {#step-1-semantic-intent--cardelli-and-wegner-1985}

Before picking `template`, `virtual`, or `switch`, I classify what the code does
across types. Otherwise the language's default syntax decides, such as reaching
for `template` or `virtual` when a boundary conversion into one type is enough.

In 1985, Luca Cardelli and Peter Wegner[^fn:1] split polymorphism into two
semantic halves and four leaves. **Universal** polymorphism applies one uniform
rule across an open-ended set of types: **Parametric** polymorphism runs the same
algorithm without inspecting the type parameter, while **Inclusion** polymorphism
lets subtypes share one supertype interface. **Ad-hoc** polymorphism covers a
finite set of types that need different behavior: **Overloading** binds one name
to separate implementations per type, while **Coercion** converts mismatched
inputs at the boundary so one monomorphic function can accept them.

<figure style="margin:2rem 0">
<div style="overflow-x:auto;-webkit-overflow-scrolling:touch">
<svg viewBox="0 0 680 264" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Cardelli and Wegner 1985 polymorphism taxonomy tree with pure academic definitions and four distinct color shades" style="width:100%;min-width:600px;height:auto;display:block">
<style>
  .fc-root { fill: #f6f3ec; stroke: #7a4a20; stroke-width: 1.6; }
  .fc-u { fill: #e7f5ee; stroke: #1f6b48; stroke-width: 1.5; }
  .fc-a { fill: #fff1e6; stroke: #c2410c; stroke-width: 1.5; }
  .fc-param { fill: #dcf3e6; stroke: #166534; stroke-width: 1.4; }
  .fc-incl { fill: #d8f3f0; stroke: #0f766e; stroke-width: 1.4; }
  .fc-over { fill: #fbd9c5; stroke: #c2410c; stroke-width: 1.4; }
  .fc-coer { fill: #ffebd0; stroke: #d97706; stroke-width: 1.4; }
  .fc-ln { stroke: #8f8472; stroke-width: 1.4; fill: none; }
  .fc-main { font: 600 13px Georgia, serif; fill: #1b1b1b; text-anchor: middle; }
  .fc-tp-u { font: 600 13px Georgia, serif; fill: #1f6b48; text-anchor: middle; }
  .fc-tp-a { font: 600 13px Georgia, serif; fill: #c2410c; text-anchor: middle; }
  .fc-hd-param { font: 600 13px Georgia, serif; fill: #14532d; text-anchor: middle; }
  .fc-hd-incl { font: 600 13px Georgia, serif; fill: #115e59; text-anchor: middle; }
  .fc-hd-over { font: 600 13px Georgia, serif; fill: #9a3412; text-anchor: middle; }
  .fc-hd-coer { font: 600 13px Georgia, serif; fill: #b45309; text-anchor: middle; }
  .fc-c-param { font: 600 10px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .fc-c-incl { font: 600 10px ui-monospace, Menlo, monospace; fill: #115e59; text-anchor: middle; }
  .fc-c-over { font: 600 10px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .fc-c-coer { font: 600 10px ui-monospace, Menlo, monospace; fill: #b45309; text-anchor: middle; }
  .fc-note { font: 10px Georgia, serif; fill: #444; text-anchor: middle; }
  :root:not(.switch) .article-body .fc-root { fill: #262016; stroke: #dbb078; }
  :root:not(.switch) .article-body .fc-u { fill: #143322; stroke: #4ade80; }
  :root:not(.switch) .article-body .fc-a { fill: #3b1d12; stroke: #fb923c; }
  :root:not(.switch) .article-body .fc-param { fill: #143322; stroke: #4ade80; }
  :root:not(.switch) .article-body .fc-incl { fill: #113130; stroke: #2dd4bf; }
  :root:not(.switch) .article-body .fc-over { fill: #3b1d12; stroke: #fb923c; }
  :root:not(.switch) .article-body .fc-coer { fill: #3b260c; stroke: #f59e0b; }
  :root:not(.switch) .article-body .fc-ln { stroke: #9f9686; }
  :root:not(.switch) .article-body .fc-main { fill: #e8e3d6; }
  :root:not(.switch) .article-body .fc-tp-u, :root:not(.switch) .article-body .fc-hd-param, :root:not(.switch) .article-body .fc-c-param { fill: #86efac; }
  :root:not(.switch) .article-body .fc-hd-incl, :root:not(.switch) .article-body .fc-c-incl { fill: #99f6e4; }
  :root:not(.switch) .article-body .fc-tp-a, :root:not(.switch) .article-body .fc-hd-over, :root:not(.switch) .article-body .fc-c-over { fill: #fdba74; }
  :root:not(.switch) .article-body .fc-hd-coer, :root:not(.switch) .article-body .fc-c-coer { fill: #fcd34d; }
  :root:not(.switch) .article-body .fc-note { fill: #b9b2a0; }
  @media (prefers-color-scheme: dark) {
    :root:not(.switch) .fc-root { fill: #262016; stroke: #dbb078; }
    :root:not(.switch) .fc-u { fill: #143322; stroke: #4ade80; }
    :root:not(.switch) .fc-a { fill: #3b1d12; stroke: #fb923c; }
    :root:not(.switch) .fc-param { fill: #143322; stroke: #4ade80; }
    :root:not(.switch) .fc-incl { fill: #113130; stroke: #2dd4bf; }
    :root:not(.switch) .fc-over { fill: #3b1d12; stroke: #fb923c; }
    :root:not(.switch) .fc-coer { fill: #3b260c; stroke: #f59e0b; }
    :root:not(.switch) .fc-ln { stroke: #9f9686; }
    :root:not(.switch) .fc-main { fill: #e8e3d6; }
    :root:not(.switch) .fc-tp-u, :root:not(.switch) .fc-hd-param, :root:not(.switch) .fc-c-param { fill: #86efac; }
    :root:not(.switch) .fc-hd-incl, :root:not(.switch) .fc-c-incl { fill: #99f6e4; }
    :root:not(.switch) .fc-tp-a, :root:not(.switch) .fc-hd-over, :root:not(.switch) .fc-c-over { fill: #fdba74; }
    :root:not(.switch) .fc-hd-coer, :root:not(.switch) .fc-c-coer { fill: #fcd34d; }
    :root:not(.switch) .fc-note { fill: #b9b2a0; }
  }
</style>
<rect class="fc-root" x="245" y="14" width="190" height="42" rx="6"/>
<text class="fc-main" x="340" y="40">Polymorphism</text>
<path class="fc-ln" d="M340,56 L340,74 L170,74 L170,92"/>
<path class="fc-ln" d="M340,56 L340,74 L510,74 L510,92"/>
<rect class="fc-u" x="55" y="92" width="230" height="52" rx="6"/>
<text class="fc-tp-u" x="170" y="114">Universal</text>
<text class="fc-note" x="170" y="132">Uniform rule · open-ended types</text>
<rect class="fc-a" x="395" y="92" width="230" height="52" rx="6"/>
<text class="fc-tp-a" x="510" y="114">Ad-hoc</text>
<text class="fc-note" x="510" y="132">Type-specific · finite set</text>
<path class="fc-ln" d="M170,144 L170,164 L90,164 L90,184"/>
<path class="fc-ln" d="M170,144 L170,164 L252,164 L252,184"/>
<path class="fc-ln" d="M510,144 L510,164 L428,164 L428,184"/>
<path class="fc-ln" d="M510,144 L510,164 L590,164 L590,184"/>
<rect class="fc-param" x="14" y="184" width="152" height="66" rx="6"/>
<text class="fc-hd-param" x="90" y="207">Parametric</text>
<text class="fc-c-param" x="90" y="226">Type-blind algorithm</text>
<text class="fc-note" x="90" y="242">Never inspects T</text>
<rect class="fc-incl" x="176" y="184" width="152" height="66" rx="6"/>
<text class="fc-hd-incl" x="252" y="207">Inclusion</text>
<text class="fc-c-incl" x="252" y="226">Subtyping</text>
<text class="fc-note" x="252" y="242">Subtypes share supertype</text>
<rect class="fc-over" x="352" y="184" width="152" height="66" rx="6"/>
<text class="fc-hd-over" x="428" y="207">Overloading</text>
<text class="fc-c-over" x="428" y="226">Same name, separate code</text>
<text class="fc-note" x="428" y="242">Different bodies per type</text>
<rect class="fc-coer" x="514" y="184" width="152" height="66" rx="6"/>
<text class="fc-hd-coer" x="590" y="207">Coercion</text>
<text class="fc-c-coer" x="590" y="226">Boundary conversion</text>
<text class="fc-note" x="590" y="242">Adapts input to one type</text>
</svg>
</div>
<figcaption style="font-size:0.9rem;opacity:0.75;margin-top:0.6rem">Figure 1: Cardelli and Wegner's (1985) semantic taxonomy, orthogonal to the physical dispatch and code-generation choices in Figures 4 and 5.</figcaption>
</figure>

I used another way to guide my learning. Picture a real multi-leg parcel
shipping flow before any C++ syntax enters the picture: a parcel arrives at a
postal counter (`post`), staff calculate `price` (after converting any foreign
charge into domestic currency), attach a tracking `tag` (`label`), and send it
to `sort`. From there, the parcel follows one of three variable-length hop
chains that all begin and end on a truck: `truck → airplane → … → airplane →
truck` (air hub transfers), `truck → ship → … → ship → truck` (port transfers),
or `truck → … → truck` (ground hubs). Every arrow between consecutive legs
represents a hub or port transfer (`handoff`). All three chains rejoin at
`collect`, move to `received`, and trigger `notify`.

<figure style="margin:2rem 0">
<div style="overflow-x:auto;-webkit-overflow-scrolling:touch">
<svg viewBox="0 0 720 316" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Connected fork-join multi-hop parcel shipping flow color-coded to match Figure 1: vertical top-left feed from warm-orange Coercion (foreign to domestic) down into forest-green settle and price; horizontal spine from post through price, tag, and Teal Green sort inside the ShippingLeg frame across three Burnt Orange truck-to-truck hop chains; rejoining at forest-green collect, received, and notify" style="width:100%;min-width:600px;height:auto;display:block">
<style>
  .f2-param { fill: #dcf3e6; stroke: #166534; stroke-width: 1.5; }
  .f2-incl { fill: #d8f3f0; stroke: #0f766e; stroke-width: 1.5; }
  .f2-incl-frame { fill: rgba(216, 243, 240, 0.24); stroke: #0f766e; stroke-width: 1.3; stroke-dasharray: 5 3; }
  .f2-over { fill: #fbd9c5; stroke: #c2410c; stroke-width: 1.5; }
  .f2-coer { fill: #ffebd0; stroke: #d97706; stroke-width: 1.5; }
  .f2-ln { stroke: #6f6556; stroke-width: 1.4; fill: none; marker-end: url(#arr-f2); }
  .f2-arr { fill: #6f6556; }
  .f2-hd-param { font: 600 11.5px Georgia, serif; fill: #14532d; text-anchor: middle; }
  .f2-cd-param { font: 9.5px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .f2-cd-param-sm { font: 8.5px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .f2-cd-incl { font: 9.5px ui-monospace, Menlo, monospace; fill: #115e59; text-anchor: middle; }
  .f2-cd-over { font: 9.5px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .f2-cd-coer { font: 9.5px ui-monospace, Menlo, monospace; fill: #b45309; text-anchor: middle; }
  .f2-dots { font: 700 13px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .f2-lbl-param { font: 700 8.5px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .f2-lbl-incl { font: 700 8.5px ui-monospace, Menlo, monospace; fill: #115e59; text-anchor: middle; }
  .f2-lbl-over { font: 700 8.5px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .f2-lbl-coer { font: 700 8.5px ui-monospace, Menlo, monospace; fill: #b45309; text-anchor: middle; }
  .f2-lbl-coer-l { font: 700 8.5px ui-monospace, Menlo, monospace; fill: #b45309; text-anchor: start; }
  .f2-ann { font: 10px Georgia, serif; fill: #5b554a; text-anchor: middle; }
  .f2-leg-txt { font: 9.5px ui-monospace, Menlo, monospace; fill: #444; text-anchor: start; }
  :root:not(.switch) .article-body .f2-param { fill: #143322; stroke: #4ade80; }
  :root:not(.switch) .article-body .f2-incl { fill: #113130; stroke: #2dd4bf; }
  :root:not(.switch) .article-body .f2-incl-frame { fill: rgba(17, 49, 48, 0.35); stroke: #2dd4bf; }
  :root:not(.switch) .article-body .f2-over { fill: #3b1d12; stroke: #fb923c; }
  :root:not(.switch) .article-body .f2-coer { fill: #3b260c; stroke: #f59e0b; }
  :root:not(.switch) .article-body .f2-ln { stroke: #b9b2a0; }
  :root:not(.switch) .article-body .f2-arr { fill: #b9b2a0; }
  :root:not(.switch) .article-body .f2-hd-param, :root:not(.switch) .article-body .f2-cd-param, :root:not(.switch) .article-body .f2-cd-param-sm, :root:not(.switch) .article-body .f2-lbl-param { fill: #86efac; }
  :root:not(.switch) .article-body .f2-cd-incl, :root:not(.switch) .article-body .f2-lbl-incl { fill: #99f6e4; }
  :root:not(.switch) .article-body .f2-cd-over, :root:not(.switch) .article-body .f2-lbl-over, :root:not(.switch) .article-body .f2-dots { fill: #fdba74; }
  :root:not(.switch) .article-body .f2-cd-coer, :root:not(.switch) .article-body .f2-lbl-coer, :root:not(.switch) .article-body .f2-lbl-coer-l { fill: #fcd34d; }
  :root:not(.switch) .article-body .f2-ann, :root:not(.switch) .article-body .f2-leg-txt { fill: #b2aa99; }
  @media (prefers-color-scheme: dark) {
    :root:not(.switch) .f2-param { fill: #143322; stroke: #4ade80; }
    :root:not(.switch) .f2-incl { fill: #113130; stroke: #2dd4bf; }
    :root:not(.switch) .f2-incl-frame { fill: rgba(17, 49, 48, 0.35); stroke: #2dd4bf; }
    :root:not(.switch) .f2-over { fill: #3b1d12; stroke: #fb923c; }
    :root:not(.switch) .f2-coer { fill: #3b260c; stroke: #f59e0b; }
    :root:not(.switch) .f2-ln { stroke: #b9b2a0; }
    :root:not(.switch) .f2-arr { fill: #b9b2a0; }
    :root:not(.switch) .f2-hd-param, :root:not(.switch) .f2-cd-param, :root:not(.switch) .f2-cd-param-sm, :root:not(.switch) .f2-lbl-param { fill: #86efac; }
    :root:not(.switch) .f2-cd-incl, :root:not(.switch) .f2-lbl-incl { fill: #99f6e4; }
    :root:not(.switch) .f2-cd-over, :root:not(.switch) .f2-lbl-over, :root:not(.switch) .f2-dots { fill: #fdba74; }
    :root:not(.switch) .f2-cd-coer, :root:not(.switch) .f2-lbl-coer, :root:not(.switch) .f2-lbl-coer-l { fill: #fcd34d; }
    :root:not(.switch) .f2-ann, :root:not(.switch) .f2-leg-txt { fill: #b2aa99; }
  }
</style>
<defs>
  <marker id="arr-f2" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
    <path class="f2-arr" d="M0,1 L7,4 L0,7 z"/>
  </marker>
</defs>
<rect class="f2-coer" x="14" y="18" width="128" height="28" rx="5"/>
<text class="f2-cd-coer" x="78" y="36">foreign -&gt; domestic</text>
<text class="f2-lbl-coer-l" x="150" y="35">Coercion</text>
<path class="f2-ln" d="M78,46 L78,70"/>
<rect class="f2-param" x="44" y="72" width="68" height="26" rx="5"/>
<text class="f2-cd-param" x="78" y="89">settle</text>
<path class="f2-ln" d="M78,98 L78,128"/>
<rect class="f2-incl-frame" x="188" y="74" width="414" height="162" rx="8"/>
<text class="f2-lbl-incl" x="395" y="250">Inclusion: ShippingLeg (from -&gt; to)</text>
<text class="f2-ann" x="20" y="152">post</text>
<path class="f2-ln" d="M36,148 L50,148"/>
<rect class="f2-param" x="52" y="130" width="52" height="36" rx="5"/>
<text class="f2-cd-param" x="78" y="152">price</text>
<path class="f2-ln" d="M104,148 L118,148"/>
<rect class="f2-param" x="120" y="130" width="52" height="36" rx="5"/>
<text class="f2-cd-param" x="146" y="145">tag</text>
<text class="f2-cd-param-sm" x="146" y="159">label</text>
<text class="f2-lbl-param" x="112" y="184">Parametric</text>
<path class="f2-ln" d="M172,148 L194,148"/>
<rect class="f2-incl" x="196" y="130" width="42" height="36" rx="5"/>
<text class="f2-cd-incl" x="217" y="152">sort</text>
<path class="f2-ln" d="M238,140 C250,140 250,99 260,99"/>
<rect class="f2-over" x="262" y="84" width="50" height="30" rx="5"/>
<text class="f2-cd-over" x="287" y="103">truck</text>
<path class="f2-ln" d="M312,99 L328,99"/>
<rect class="f2-over" x="330" y="84" width="62" height="30" rx="5"/>
<text class="f2-cd-over" x="361" y="103">airplane</text>
<path class="f2-ln" d="M392,99 L408,99"/>
<text class="f2-dots" x="424" y="103">...</text>
<path class="f2-ln" d="M440,99 L454,99"/>
<rect class="f2-over" x="456" y="84" width="62" height="30" rx="5"/>
<text class="f2-cd-over" x="487" y="103">airplane</text>
<path class="f2-ln" d="M518,99 L534,99"/>
<rect class="f2-over" x="536" y="84" width="50" height="30" rx="5"/>
<text class="f2-cd-over" x="561" y="103">truck</text>
<path class="f2-ln" d="M586,99 C600,99 604,134 616,140"/>
<path class="f2-ln" d="M238,149 L260,149"/>
<rect class="f2-over" x="262" y="134" width="50" height="30" rx="5"/>
<text class="f2-cd-over" x="287" y="153">truck</text>
<path class="f2-ln" d="M312,149 L328,149"/>
<rect class="f2-over" x="330" y="134" width="62" height="30" rx="5"/>
<text class="f2-cd-over" x="361" y="153">ship</text>
<path class="f2-ln" d="M392,149 L408,149"/>
<text class="f2-dots" x="424" y="153">...</text>
<path class="f2-ln" d="M440,149 L454,149"/>
<rect class="f2-over" x="456" y="134" width="62" height="30" rx="5"/>
<text class="f2-cd-over" x="487" y="153">ship</text>
<path class="f2-ln" d="M518,149 L534,149"/>
<rect class="f2-over" x="536" y="134" width="50" height="30" rx="5"/>
<text class="f2-cd-over" x="561" y="153">truck</text>
<path class="f2-ln" d="M586,149 L616,149"/>
<path class="f2-ln" d="M238,158 C250,158 250,197 260,197"/>
<rect class="f2-over" x="262" y="182" width="50" height="30" rx="5"/>
<text class="f2-cd-over" x="287" y="201">truck</text>
<path class="f2-ln" d="M312,197 L408,197"/>
<text class="f2-dots" x="424" y="201">...</text>
<path class="f2-ln" d="M440,197 L534,197"/>
<rect class="f2-over" x="536" y="182" width="50" height="30" rx="5"/>
<text class="f2-cd-over" x="561" y="201">truck</text>
<path class="f2-ln" d="M586,197 C600,197 604,162 616,156"/>
<text class="f2-lbl-over" x="424" y="227">Overloading: transport &amp; handoff(from, to)</text>
<rect class="f2-param" x="618" y="126" width="86" height="44" rx="6"/>
<text class="f2-hd-param" x="661" y="152">collect</text>
<path class="f2-ln" d="M661,170 L661,188"/>
<rect class="f2-param" x="618" y="190" width="86" height="30" rx="5"/>
<text class="f2-cd-param" x="661" y="209">received</text>
<path class="f2-ln" d="M661,220 L661,238"/>
<rect class="f2-param" x="618" y="240" width="86" height="30" rx="5"/>
<text class="f2-cd-param" x="661" y="259">notify</text>
<text class="f2-lbl-param" x="661" y="282">Parametric</text>
<rect class="f2-param" x="64" y="296" width="11" height="11" rx="2"/>
<text class="f2-leg-txt" x="80" y="305">Parametric (Universal)</text>
<rect class="f2-incl" x="224" y="296" width="11" height="11" rx="2"/>
<text class="f2-leg-txt" x="240" y="305">Inclusion (Universal)</text>
<rect class="f2-over" x="384" y="296" width="11" height="11" rx="2"/>
<text class="f2-leg-txt" x="400" y="305">Overloading (Ad-hoc)</text>
<rect class="f2-coer" x="542" y="296" width="11" height="11" rx="2"/>
<text class="f2-leg-txt" x="558" y="305">Coercion (Ad-hoc)</text>
</svg>
</div>
<figcaption style="font-size:0.9rem;opacity:0.75;margin-top:0.6rem">Figure 2: Multi-hop parcel flow color-coded to Figure 1, showing all four semantic intents inside one system.</figcaption>
</figure>

**Parametric** work stays type-blind. Attaching `tag` (`label`) and running
`collect` → `received` → `notify` never open the parcel; `price` likewise runs
one multiply-and-sum loop over uniform leg records (distance, duration, and
unit rate) without inspecting the vehicle type.

**Inclusion** defines the shared routing interface. The teal `ShippingLeg` frame
wraps `truck`, `airplane`, and `ship` behind one supertype with common `from` →
`to` operations so `sort` and the route runner schedule legs without branching
on concrete vehicles.

**Overloading** covers the type-specific transit operations over that fixed set
of carriers: the orange boxes inside `ShippingLeg` execute separate logic per
vehicle or carrier pair, such as pairwise hub `handoff(from, to)`.

**Coercion** handles foreign billing at the boundary. Outsourced carriers bill in
foreign currencies, so `foreign → domestic` converts every amount into
`DomesticMoney` for the single-type `settle` step before feeding domestic totals
into `price`.

The reason to categorize and color the flow first is to keep the system simple
and stupid: `.text` bloat happens when a whole path gets duplicated per type,
copying steps that never changed. Even inside the orange **Overloading** boxes,
shared steps sit next to type-specific ones:

<figure style="margin:2rem 0">
<div style="overflow-x:auto;-webkit-overflow-scrolling:touch">
<svg viewBox="0 0 760 256" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Zooming inside the orange Overloading legs (flight, sea, truck): rewrap and both scan_barcode steps are shared green logic, while only the container parameter (AirULD, container, tray) and the three separate load(), transit(), and offload() boxes inside the dashed frame cannot be shared" style="width:100%;min-width:600px;height:auto;display:block">
<style>
  .f3z-param { fill: #dcf3e6; stroke: #166534; stroke-width: 1.4; }
  .f3z-over { fill: #fbd9c5; stroke: #c2410c; stroke-width: 1.5; }
  .f3z-pill { fill: #fbd9c5; stroke: #c2410c; stroke-width: 1.1; }
  .f3z-frame { fill: rgba(251, 217, 197, 0.22); stroke: #c2410c; stroke-width: 1.3; stroke-dasharray: 5 3; }
  .f3z-ln { stroke: #6f6556; stroke-width: 1.4; fill: none; marker-end: url(#arr-f3z); }
  .f3z-arr { fill: #6f6556; }
  .f3z-title { font: 600 12.5px Georgia, serif; fill: #1b1b1b; text-anchor: middle; }
  .f3z-row { font: 600 10.5px ui-monospace, Menlo, monospace; fill: #5b554a; text-anchor: middle; }
  .f3z-cd-g { font: 600 10px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .f3z-sub-g { font: 9px ui-monospace, Menlo, monospace; fill: #166534; text-anchor: middle; }
  .f3z-cd-o { font: 600 10px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .f3z-pill-t { font: 600 9px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .f3z-sum-g { font: 700 8.8px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; letter-spacing: 0.04em; }
  .f3z-sum-o { font: 700 8.8px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; letter-spacing: 0.04em; }
  .f3z-leg { font: 9.5px ui-monospace, Menlo, monospace; fill: #444; text-anchor: start; }
  :root:not(.switch) .article-body .f3z-param { fill: #143322; stroke: #4ade80; }
  :root:not(.switch) .article-body .f3z-over { fill: #3b1d12; stroke: #fb923c; }
  :root:not(.switch) .article-body .f3z-pill { fill: #3b1d12; stroke: #fb923c; }
  :root:not(.switch) .article-body .f3z-frame { fill: rgba(59, 29, 18, 0.35); stroke: #fb923c; }
  :root:not(.switch) .article-body .f3z-ln { stroke: #b9b2a0; }
  :root:not(.switch) .article-body .f3z-arr { fill: #b9b2a0; }
  :root:not(.switch) .article-body .f3z-title { fill: #e8e3d6; }
  :root:not(.switch) .article-body .f3z-row, :root:not(.switch) .article-body .f3z-leg { fill: #b2aa99; }
  :root:not(.switch) .article-body .f3z-cd-g, :root:not(.switch) .article-body .f3z-sub-g, :root:not(.switch) .article-body .f3z-sum-g { fill: #86efac; }
  :root:not(.switch) .article-body .f3z-cd-o, :root:not(.switch) .article-body .f3z-pill-t, :root:not(.switch) .article-body .f3z-sum-o { fill: #fdba74; }
  @media (prefers-color-scheme: dark) {
    :root:not(.switch) .f3z-param { fill: #143322; stroke: #4ade80; }
    :root:not(.switch) .f3z-over { fill: #3b1d12; stroke: #fb923c; }
    :root:not(.switch) .f3z-pill { fill: #3b1d12; stroke: #fb923c; }
    :root:not(.switch) .f3z-frame { fill: rgba(59, 29, 18, 0.35); stroke: #fb923c; }
    :root:not(.switch) .f3z-ln { stroke: #b9b2a0; }
    :root:not(.switch) .f3z-arr { fill: #b9b2a0; }
    :root:not(.switch) .f3z-title { fill: #e8e3d6; }
    :root:not(.switch) .f3z-row, :root:not(.switch) .f3z-leg { fill: #b2aa99; }
    :root:not(.switch) .f3z-cd-g, :root:not(.switch) .f3z-sub-g, :root:not(.switch) .f3z-sum-g { fill: #86efac; }
    :root:not(.switch) .f3z-cd-o, :root:not(.switch) .f3z-pill-t, :root:not(.switch) .f3z-sum-o { fill: #fdba74; }
  }
</style>
<defs>
  <marker id="arr-f3z" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="5.5" markerHeight="5.5" orient="auto">
    <path class="f3z-arr" d="M0,1 L7,4 L0,7 z"/>
  </marker>
</defs>
<text class="f3z-title" x="380" y="18">Zooming inside the orange Overloading legs</text>
<rect class="f3z-frame" x="316" y="28" width="300" height="164" rx="7"/>
<text class="f3z-row" x="28" y="61">flight</text>
<rect class="f3z-param" x="56" y="36" width="122" height="42" rx="5"/>
<text class="f3z-cd-g" x="117" y="52">rewrap</text>
<rect class="f3z-pill" x="72" y="57" width="90" height="16" rx="3"/>
<text class="f3z-pill-t" x="117" y="68">AirULD</text>
<path class="f3z-ln" d="M178,57 L192,57"/>
<rect class="f3z-param" x="194" y="36" width="106" height="42" rx="5"/>
<text class="f3z-cd-g" x="247" y="54">scan_barcode</text>
<text class="f3z-sub-g" x="247" y="68">(depart)</text>
<path class="f3z-ln" d="M300,57 L324,57"/>
<rect class="f3z-over" x="326" y="36" width="70" height="42" rx="5"/>
<text class="f3z-cd-o" x="361" y="61">load()</text>
<path class="f3z-ln" d="M396,57 L412,57"/>
<rect class="f3z-over" x="414" y="36" width="90" height="42" rx="5"/>
<text class="f3z-cd-o" x="459" y="61">flight()</text>
<path class="f3z-ln" d="M504,57 L520,57"/>
<rect class="f3z-over" x="522" y="36" width="84" height="42" rx="5"/>
<text class="f3z-cd-o" x="564" y="61">offload()</text>
<path class="f3z-ln" d="M606,57 L630,57"/>
<rect class="f3z-param" x="632" y="36" width="112" height="42" rx="5"/>
<text class="f3z-cd-g" x="688" y="54">scan_barcode</text>
<text class="f3z-sub-g" x="688" y="68">(arrive)</text>
<text class="f3z-row" x="28" y="115">sea</text>
<rect class="f3z-param" x="56" y="90" width="122" height="42" rx="5"/>
<text class="f3z-cd-g" x="117" y="106">rewrap</text>
<rect class="f3z-pill" x="72" y="111" width="90" height="16" rx="3"/>
<text class="f3z-pill-t" x="117" y="122">container</text>
<path class="f3z-ln" d="M178,111 L192,111"/>
<rect class="f3z-param" x="194" y="90" width="106" height="42" rx="5"/>
<text class="f3z-cd-g" x="247" y="108">scan_barcode</text>
<text class="f3z-sub-g" x="247" y="122">(depart)</text>
<path class="f3z-ln" d="M300,111 L324,111"/>
<rect class="f3z-over" x="326" y="90" width="70" height="42" rx="5"/>
<text class="f3z-cd-o" x="361" y="115">load()</text>
<path class="f3z-ln" d="M396,111 L412,111"/>
<rect class="f3z-over" x="414" y="90" width="90" height="42" rx="5"/>
<text class="f3z-cd-o" x="459" y="115">ship()</text>
<path class="f3z-ln" d="M504,111 L520,111"/>
<rect class="f3z-over" x="522" y="90" width="84" height="42" rx="5"/>
<text class="f3z-cd-o" x="564" y="115">offload()</text>
<path class="f3z-ln" d="M606,111 L630,111"/>
<rect class="f3z-param" x="632" y="90" width="112" height="42" rx="5"/>
<text class="f3z-cd-g" x="688" y="108">scan_barcode</text>
<text class="f3z-sub-g" x="688" y="122">(arrive)</text>
<text class="f3z-row" x="28" y="169">truck</text>
<rect class="f3z-param" x="56" y="144" width="122" height="42" rx="5"/>
<text class="f3z-cd-g" x="117" y="160">rewrap</text>
<rect class="f3z-pill" x="72" y="165" width="90" height="16" rx="3"/>
<text class="f3z-pill-t" x="117" y="176">tray</text>
<path class="f3z-ln" d="M178,165 L192,165"/>
<rect class="f3z-param" x="194" y="144" width="106" height="42" rx="5"/>
<text class="f3z-cd-g" x="247" y="162">scan_barcode</text>
<text class="f3z-sub-g" x="247" y="176">(depart)</text>
<path class="f3z-ln" d="M300,165 L324,165"/>
<rect class="f3z-over" x="326" y="144" width="70" height="42" rx="5"/>
<text class="f3z-cd-o" x="361" y="169">load()</text>
<path class="f3z-ln" d="M396,165 L412,165"/>
<rect class="f3z-over" x="414" y="144" width="90" height="42" rx="5"/>
<text class="f3z-cd-o" x="459" y="169">truck()</text>
<path class="f3z-ln" d="M504,165 L520,165"/>
<rect class="f3z-over" x="522" y="144" width="84" height="42" rx="5"/>
<text class="f3z-cd-o" x="564" y="169">offload()</text>
<path class="f3z-ln" d="M606,165 L630,165"/>
<rect class="f3z-param" x="632" y="144" width="112" height="42" rx="5"/>
<text class="f3z-cd-g" x="688" y="162">scan_barcode</text>
<text class="f3z-sub-g" x="688" y="176">(arrive)</text>
<text class="f3z-sum-g" x="117" y="210">SHARED + param</text>
<text class="f3z-sum-g" x="247" y="210">SHARED</text>
<text class="f3z-sum-o" x="466" y="210">CANNOT BE SHARED</text>
<text class="f3z-sum-g" x="688" y="210">SHARED</text>
<rect class="f3z-param" x="166" y="232" width="11" height="11" rx="2"/>
<text class="f3z-leg" x="182" y="241">Shared logic (pull out once)</text>
<rect class="f3z-over" x="412" y="232" width="11" height="11" rx="2"/>
<text class="f3z-leg" x="428" y="241">Type-specific (cannot be shared)</text>
</svg>
</div>
<figcaption style="font-size:0.9rem;opacity:0.75;margin-top:0.6rem">Figure 3: Zooming inside the orange Overloading legs shows that the container parameter and the load -&gt; transit -&gt; offload block cannot be shared, while rewrap and both barcode scans are shared.</figcaption>
</figure>

Coloring the flow exposes two numbers for deciding whether it is worth splitting
a path: the green-vs-orange `.text` ratio (such as 90% shared vs. 10%
type-specific) and how many independent dimensions multiply as types grow
(`O(N)` vs. `O(N^2)` or `O(N^3)`). Cardelli and Wegner's taxonomy covers
**semantic intent** only, not code generation. An unconstrained C++ template is
semantically **Parametric** even when the compiler emits `N` copies into `.text`
(while constrained or specialized templates cross into ad-hoc behavior).


### Step 2: Dispatch timing (pure C's three buckets) {#step-2-dispatch-timing--pure-c-s-three-buckets}

To cut through language syntax, I dropped back to pure C. C has no hidden
runtime: every load, branch, and indirect call sits in the source, which is also
why OS and FFI boundaries meet at the C ABI.[^fn:2]

I split dispatch along two cuts: compile time versus runtime, and at runtime,
whether the type set is **closed** (all types are fixed up front, so adding an
operation requires one new function while adding a type touches every `switch`)
or an **open** set (new types plug in without editing callers, while adding an
operation updates every type's table).

(Goodbye to PL labels like "monomorphization", "dictionary-passing",
"parametricity", "existential types", "type erasure", "algebraic data types",
and "bounded quantification": for this step, just C.)

-   **Compile-time (`#define` / `_Generic`):** a macro duplicates the body per type,
    or C11 `_Generic` picks a typed function statically. I reach for this for
    statically known **Parametric** or **Overloading** paths: direct calls, zero
    indirect jumps, larger `.text`.
-   **Runtime, closed set (`enum` + `union` / tagged pointer):** an integer tag sits
    beside overlapping payload bytes and a `switch` picks the branch. I use this
    for **Overloading** over a fixed set such as four scalar types or compiler AST
    nodes, with flat memory and no heap allocation.
-   **Runtime, open set (`void *` + `Ops *`):** a data pointer paired with a static
    table of function pointers, such as Linux `struct file_operations`. This is
    where Step 1's **Inclusion** (`ShippingLeg`) lands: new types plug in without
    editing callers, at the cost of one indirect call.

**Coercion** sits outside all three buckets: it converts mismatched inputs into
one type at the boundary, so the core behind it needs no dispatch at all.

<figure style="margin:2rem 0">
<div style="overflow-x:auto;-webkit-overflow-scrolling:touch">
<svg viewBox="0 0 680 234" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Pure C dispatch timing tree splitting Compile-time specialization (#define and _Generic) from Runtime dispatch (closed tagged value vs. open ops table of function pointers)" style="width:100%;min-width:600px;height:auto;display:block">
<style>
  .fd-root { fill: #f6f3ec; stroke: #7a4a20; stroke-width: 1.6; }
  .fd-ct { fill: #fbd9c5; stroke: #c2410c; stroke-width: 1.5; }
  .fd-rt { fill: #d8f3f0; stroke: #0f766e; stroke-width: 1.5; }
  .fd-tag { fill: #dcf3e6; stroke: #166534; stroke-width: 1.4; }
  .fd-dict { fill: #ffebd0; stroke: #d97706; stroke-width: 1.4; }
  .fd-ln { stroke: #7a6d59; stroke-width: 1.4; fill: none; }
  .fd-main { font: 600 12.5px Georgia, serif; fill: #1b1b1b; text-anchor: middle; }
  .fd-hd-ct { font: 600 12px Georgia, serif; fill: #9a3412; text-anchor: middle; }
  .fd-hd-rt { font: 600 12px Georgia, serif; fill: #115e59; text-anchor: middle; }
  .fd-hd-tag { font: 600 12px Georgia, serif; fill: #14532d; text-anchor: middle; }
  .fd-hd-dict { font: 600 12px Georgia, serif; fill: #b45309; text-anchor: middle; }
  .fd-cd-ct { font: 600 10px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .fd-cd-tag { font: 600 10px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .fd-cd-dict { font: 600 10px ui-monospace, Menlo, monospace; fill: #b45309; text-anchor: middle; }
  .fd-note { font: 10px Georgia, serif; fill: #444; text-anchor: middle; }
  :root:not(.switch) .article-body .fd-root { fill: #262016; stroke: #dbb078; }
  :root:not(.switch) .article-body .fd-ct { fill: #3b1d12; stroke: #fb923c; }
  :root:not(.switch) .article-body .fd-rt { fill: #113130; stroke: #2dd4bf; }
  :root:not(.switch) .article-body .fd-tag { fill: #143322; stroke: #4ade80; }
  :root:not(.switch) .article-body .fd-dict { fill: #3b260c; stroke: #f59e0b; }
  :root:not(.switch) .article-body .fd-ln { stroke: #9f9686; }
  :root:not(.switch) .article-body .fd-main { fill: #e8e3d6; }
  :root:not(.switch) .article-body .fd-hd-ct, :root:not(.switch) .article-body .fd-cd-ct { fill: #fdba74; }
  :root:not(.switch) .article-body .fd-hd-rt { fill: #99f6e4; }
  :root:not(.switch) .article-body .fd-hd-tag, :root:not(.switch) .article-body .fd-cd-tag { fill: #86efac; }
  :root:not(.switch) .article-body .fd-hd-dict, :root:not(.switch) .article-body .fd-cd-dict { fill: #fcd34d; }
  :root:not(.switch) .article-body .fd-note { fill: #b9b2a0; }
  @media (prefers-color-scheme: dark) {
    :root:not(.switch) .fd-root { fill: #262016; stroke: #dbb078; }
    :root:not(.switch) .fd-ct { fill: #3b1d12; stroke: #fb923c; }
    :root:not(.switch) .fd-rt { fill: #113130; stroke: #2dd4bf; }
    :root:not(.switch) .fd-tag { fill: #143322; stroke: #4ade80; }
    :root:not(.switch) .fd-dict { fill: #3b260c; stroke: #f59e0b; }
    :root:not(.switch) .fd-ln { stroke: #9f9686; }
    :root:not(.switch) .fd-main { fill: #e8e3d6; }
    :root:not(.switch) .fd-hd-ct, :root:not(.switch) .fd-cd-ct { fill: #fdba74; }
    :root:not(.switch) .fd-hd-rt { fill: #99f6e4; }
    :root:not(.switch) .fd-hd-tag, :root:not(.switch) .fd-cd-tag { fill: #86efac; }
    :root:not(.switch) .fd-hd-dict, :root:not(.switch) .fd-cd-dict { fill: #fcd34d; }
    :root:not(.switch) .fd-note { fill: #b9b2a0; }
  }
</style>
<rect class="fd-root" x="230" y="12" width="220" height="40" rx="6"/>
<text class="fd-main" x="340" y="37">Dispatch Timing (Pure C)</text>
<path class="fd-ln" d="M340,52 L340,68 L128,68 L128,84"/>
<path class="fd-ln" d="M340,52 L340,68 L474,68 L474,84"/>
<rect class="fd-ct" x="24" y="84" width="208" height="44" rx="6"/>
<text class="fd-hd-ct" x="128" y="103">Compile-time</text>
<text class="fd-note" x="128" y="120">Code specialization</text>
<rect class="fd-rt" x="364" y="84" width="220" height="44" rx="6"/>
<text class="fd-hd-rt" x="474" y="103">Runtime</text>
<text class="fd-note" x="474" y="120">Single entry, dynamic branch</text>
<path class="fd-ln" d="M128,128 L128,154"/>
<path class="fd-ln" d="M474,128 L474,141 L362,141 L362,154"/>
<path class="fd-ln" d="M474,128 L474,141 L570,141 L570,154"/>
<rect class="fd-ct" x="24" y="154" width="208" height="64" rx="6"/>
<text class="fd-hd-ct" x="128" y="176">Copy / Static Select</text>
<text class="fd-cd-ct" x="128" y="194">#define / _Generic</text>
<text class="fd-note" x="128" y="210">Zero indirect jumps · clones .text</text>
<rect class="fd-tag" x="266" y="154" width="192" height="64" rx="6"/>
<text class="fd-hd-tag" x="362" y="176">Tagged Value (Closed)</text>
<text class="fd-cd-tag" x="362" y="194">enum+union / tagged ptr</text>
<text class="fd-note" x="362" y="210">Flat memory · fixed set</text>
<rect class="fd-dict" x="474" y="154" width="192" height="64" rx="6"/>
<text class="fd-hd-dict" x="570" y="176">Ops Table (Open)</text>
<text class="fd-cd-dict" x="570" y="194">void * + Ops * table</text>
<text class="fd-note" x="570" y="210">Extensible · 1 indirect call</text>
</svg>
</div>
<figcaption style="font-size:0.9rem;opacity:0.75;margin-top:0.6rem">Figure 4: Pure C's three dispatch buckets split by timing (compile-time vs. runtime) and type set (closed tag vs. open ops table).</figcaption>
</figure>

Figure 4's closed and open buckets are mechanical rewrites of each other.
Replacing function pointers with an `enum` tag and a `switch` is
defunctionalization,[^fn:3] trading open extensibility for a flat layout. Doing
the reverse trades a flat layout for extensibility. If the payload is an aligned
pointer, the tag can pack into its unused low bits instead of a separate field,
as in [Emacs Internal #03: Tagged Union, Tagged
Pointer, and Poor Man's Inheritance](@/technical/emacs/emacs-03.md).

```c
/* 1. Compile-time: _Generic picks a typed function (or #define clones the body) */
#define LOAD(p, i) _Generic((p), int8_t *: load_i8, float *: load_f32)((p), (i))

/* 2. Closed tagged union: flat tag + payload, fixed type set */
struct TaggedBuf {
  enum { TAG_I8, TAG_F32 } tag;
  union { int8_t *i8; float *f32; };
};
/* call: switch (buf.tag) { case TAG_I8: ... case TAG_F32: ... } */

/* 3. Open ops table: 16 B handle { data*, ops* }, open to new types */
struct BufOps { double (*load)(const void *data, size_t i); };
struct AnyBuf { const void *data; const struct BufOps *ops; };
/* call: buf.ops->load(buf.data, i); */
```


### Step 3: Where to cut (1 body vs. N copies) {#step-3-where-to-cut--1-body-vs-dot-n-copies}

Take `cast(src, dst)` across four runtime-selected scalar types (`int8_t`,
`int16_t`, `int32_t`, and `float`), applying a shared piecewise scale, bias,
and clamp transform to each element. Because the type set is fixed and chosen
at runtime, it lands in Step 2's closed tagged bucket. Code generation then
falls at one of three points:

-   **One compiled body (all shared):** one loop checks `src` and `dst` types on
    every element inside the inner loop. `.text` holds a single function, but
    per-element branching slows execution and blocks vectorization.
-   **Full specialization (`N^k` copies for `k` polymorphic parameters):** the
    compiler emits a dedicated inlined
    loop for every `(Src, Dst)` pair (`4 × 4 = 16` loops). Inner loops run
    straight-line instructions, but the identical middle transform is copied 16
    times.
-   **Middle ground (split at the edges):** move type switches outside the inner
    loop. Load a 64-element chunk from `src` into a 512 B stack buffer (`double
      tmp[64]`), run one compiled numeric core across all 64 values, then store the
    chunk to `dst`. Each `switch` runs once per 64 elements instead of per
    element, keeping `.text` at `O(N)` while inner-loop speed stays close to
    full specialization.

<figure style="margin:2rem 0">
<div style="overflow-x:auto;-webkit-overflow-scrolling:touch">
<svg viewBox="0 0 680 240" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Spectrum from 1 compiled body (small .text, higher runtime cost) through Middle Ground (split load, shared core, store) to N or N^k specialized copies (fastest direct code, bloating .text), with opposing trade-off wedges" style="width:100%;min-width:600px;height:auto;display:block">
<style>
  .f1-end-l { fill: #dcf3e6; stroke: #166534; stroke-width: 1.5; }
  .f1-mid { fill: #f6f3ec; stroke: #7a4a20; stroke-width: 1.8; }
  .f1-end-r { fill: #fbd9c5; stroke: #c2410c; stroke-width: 1.5; }
  .f1-bar { stroke: #7a6d59; stroke-width: 2; }
  .f1-hd { font: 600 12px Georgia, serif; fill: #1b1b1b; text-anchor: middle; }
  .f1-hd-g { font: 600 12px Georgia, serif; fill: #14532d; text-anchor: middle; }
  .f1-hd-r { font: 600 12px Georgia, serif; fill: #9a3412; text-anchor: middle; }
  .f1-cd { font: 10px ui-monospace, Menlo, monospace; fill: #1b1b1b; text-anchor: middle; }
  .f1-cd-g { font: 10px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .f1-cd-r { font: 10px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .f1-note { font: 10px Georgia, serif; fill: #444; text-anchor: middle; }
  .f1-tg-g { font: 600 9.5px ui-monospace, Menlo, monospace; fill: #166534; text-anchor: middle; }
  .f1-tg-b { font: 600 9.5px ui-monospace, Menlo, monospace; fill: #7a4a20; text-anchor: middle; }
  .f1-tg-r { font: 600 9.5px ui-monospace, Menlo, monospace; fill: #c2410c; text-anchor: middle; }
  .f1-w-hdr { font: 700 8.5px ui-monospace, Menlo, monospace; fill: #5b554a; text-anchor: middle; letter-spacing: 0.06em; }
  .f1-w-g-l { font: 600 9.5px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: end; }
  .f1-w-g-r { font: 600 9.5px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: start; }
  .f1-w-r-l { font: 600 9.5px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: end; }
  .f1-w-r-r { font: 600 9.5px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: start; }
  .f1-stop-g { stop-color: #166534; stop-opacity: 0.72; }
  .f1-stop-r { stop-color: #c2410c; stop-opacity: 0.78; }
  :root:not(.switch) .article-body .f1-end-l { fill: #143322; stroke: #4ade80; }
  :root:not(.switch) .article-body .f1-mid { fill: #262016; stroke: #dbb078; }
  :root:not(.switch) .article-body .f1-end-r { fill: #3b1d12; stroke: #fb923c; }
  :root:not(.switch) .article-body .f1-bar { stroke: #b9b2a0; }
  :root:not(.switch) .article-body .f1-hd, :root:not(.switch) .article-body .f1-cd { fill: #e8e3d6; }
  :root:not(.switch) .article-body .f1-hd-g, :root:not(.switch) .article-body .f1-cd-g, :root:not(.switch) .article-body .f1-tg-g, :root:not(.switch) .article-body .f1-w-g-l, :root:not(.switch) .article-body .f1-w-g-r { fill: #86efac; }
  :root:not(.switch) .article-body .f1-hd-r, :root:not(.switch) .article-body .f1-cd-r, :root:not(.switch) .article-body .f1-tg-r, :root:not(.switch) .article-body .f1-w-r-l, :root:not(.switch) .article-body .f1-w-r-r { fill: #fdba74; }
  :root:not(.switch) .article-body .f1-note, :root:not(.switch) .article-body .f1-w-hdr { fill: #b9b2a0; }
  :root:not(.switch) .article-body .f1-tg-b { fill: #dbb078; }
  :root:not(.switch) .article-body .f1-stop-g { stop-color: #4ade80; stop-opacity: 0.72; }
  :root:not(.switch) .article-body .f1-stop-r { stop-color: #fb923c; stop-opacity: 0.78; }
  @media (prefers-color-scheme: dark) {
    :root:not(.switch) .f1-end-l { fill: #143322; stroke: #4ade80; }
    :root:not(.switch) .f1-mid { fill: #262016; stroke: #dbb078; }
    :root:not(.switch) .f1-end-r { fill: #3b1d12; stroke: #fb923c; }
    :root:not(.switch) .f1-bar { stroke: #b9b2a0; }
    :root:not(.switch) .f1-hd, :root:not(.switch) .f1-cd { fill: #e8e3d6; }
    :root:not(.switch) .f1-hd-g, :root:not(.switch) .f1-cd-g, :root:not(.switch) .f1-tg-g, :root:not(.switch) .f1-w-g-l, :root:not(.switch) .f1-w-g-r { fill: #86efac; }
    :root:not(.switch) .f1-hd-r, :root:not(.switch) .f1-cd-r, :root:not(.switch) .f1-tg-r, :root:not(.switch) .f1-w-r-l, :root:not(.switch) .f1-w-r-r { fill: #fdba74; }
    :root:not(.switch) .f1-note, :root:not(.switch) .f1-w-hdr { fill: #b9b2a0; }
    :root:not(.switch) .f1-tg-b { fill: #dbb078; }
    :root:not(.switch) .f1-stop-g { stop-color: #4ade80; stop-opacity: 0.72; }
    :root:not(.switch) .f1-stop-r { stop-color: #fb923c; stop-opacity: 0.78; }
  }
</style>
<defs>
  <linearGradient id="f1-grad-size" x1="0%" y1="0%" x2="100%" y2="0%">
    <stop offset="0%" class="f1-stop-g"/>
    <stop offset="100%" class="f1-stop-r"/>
  </linearGradient>
  <linearGradient id="f1-grad-time" x1="0%" y1="0%" x2="100%" y2="0%">
    <stop offset="0%" class="f1-stop-r"/>
    <stop offset="100%" class="f1-stop-g"/>
  </linearGradient>
</defs>
<line class="f1-bar" x1="36" y1="26" x2="644" y2="26"/>
<text class="f1-tg-g" x="108" y="18">1 BODY (ALL SHARED)</text>
<text class="f1-tg-b" x="340" y="18">MIDDLE GROUND (SPLIT &amp; REUSE)</text>
<text class="f1-tg-r" x="572" y="18">N / N^k COPIES (FULL SPECIALIZATION)</text>
<rect class="f1-end-l" x="18" y="40" width="178" height="114" rx="6"/>
<text class="f1-hd-g" x="107" y="66">One Compiled Body</text>
<text class="f1-cd-g" x="107" y="90">switch per element</text>
<text class="f1-note" x="107" y="114">Small .text (1 function)</text>
<text class="f1-note" x="107" y="132">Higher runtime overhead</text>
<rect class="f1-mid" x="216" y="40" width="248" height="114" rx="6"/>
<text class="f1-hd" x="340" y="66">Split at the Edges</text>
<text class="f1-cd" x="340" y="90">load switch -&gt; 1 shared core</text>
<text class="f1-cd" x="340" y="106">-&gt; store switch</text>
<text class="f1-note" x="340" y="128">Small .text; nearly as fast</text>
<text class="f1-note" x="340" y="142">when amortized per chunk.</text>
<rect class="f1-end-r" x="484" y="40" width="178" height="114" rx="6"/>
<text class="f1-hd-r" x="573" y="66">Full Specialization</text>
<text class="f1-cd-r" x="573" y="90">cast&lt;Src, Dst&gt;</text>
<text class="f1-cd-r" x="573" y="106">add&lt;A, B, Out&gt;</text>
<text class="f1-note" x="573" y="128">Fastest (direct, inlined)</text>
<text class="f1-note" x="573" y="142">Bloating .text (N^k copies)</text>
<text class="f1-w-hdr" x="340" y="170">CODE SIZE (.TEXT)</text>
<text class="f1-w-g-l" x="172" y="185">Small .text</text>
<polygon points="180,181 500,174 500,190 180,183" fill="url(#f1-grad-size)"/>
<text class="f1-w-r-r" x="508" y="185">Bloating .text (N / N^k)</text>
<text class="f1-w-hdr" x="340" y="206">RUNTIME OVERHEAD</text>
<text class="f1-w-r-l" x="172" y="221">Higher runtime cost</text>
<polygon points="180,210 500,217 500,219 180,226" fill="url(#f1-grad-time)"/>
<text class="f1-w-g-r" x="508" y="221">Fastest (direct / inline)</text>
</svg>
</div>
<figcaption style="font-size:0.9rem;opacity:0.75;margin-top:0.6rem">Figure 5: Code generation trade-offs: code size grows toward full specialization while runtime overhead drops.</figcaption>
</figure>

Two factors decide whether a split pays off. First is the
shared-vs-type-specific ratio: if roughly 90% of a function is shared and 10%
varies by type, pulling out the shared core removes almost all duplicated
`.text`. If 90% is type-specific and 10% is shared, splitting adds staging
overhead for almost no size gain. Keep separate specialized paths instead.

Second is scaling as types or operations grow (`O(N)` vs. `O(N^2)` / `O(N^3)`).
With one polymorphic dimension (`k = 1`), adding a type grows code size linearly
(`O(N)`), which rarely justifies splitting unless each body is large and mostly
shared. With two or three independent dimensions (`k = 2` → `O(N^2)`, `k = 3` →
`O(N^3)`), code size multiplies quadratically or cubically, and splitting pulls
growth back to `O(N)`.

| Parameters (`k`) | Buffer operation (`N = 4` types)                | Full specialization (`N^k`)           | Split edges + 1 core (`O(N)`)                 |
|------------------|-------------------------------------------------|---------------------------------------|-----------------------------------------------|
| `k = 1`          | `add_one(x)` (`x[i] += 1`)                      | `4^1 = 4` copies                      | Splitting rarely pays off at 4 tiny loops     |
| `k = 2`          | `cast(src, dst)` (1 in + 1 out)                 | `4^2 = 16` copies                     | `load` (4) + 1 core + `store` (4)             |
| `k = 3`          | mixed-precision `add(a, b, out)` (2 in + 1 out) | `4^3 = 64` copies (at `N = 8`, `512`) | `load(a)` + `load(b)` + 1 core + `store(out)` |


## `std::visit`: Why It Blows Up, Fix, and Measured Results {#std-visit-why-it-blows-up-fix-and-measured-results}

In C++, `std::variant` represents Step 2's closed tagged bucket. Passing two
variants to `std::visit` turns `cast`'s shared transform into 16 copies:

1.  Each `Buf` variant holds four pointer alternatives (`int8_t *`, `int16_t *`,
    `int32_t *`, `float *`), so passing both `src` and `dst` creates `4 × 4 = 16`
    runtime combinations.
2.  Even though `std::variant` already stores its active type as a compact
    integer (`index()`), `std::visit` lifts both runtime indices back into
    compile-time template arguments `(Src, Dst)` to invoke the generic lambda
    `[=](auto *a, auto *c)`.
3.  To dispatch across all 16 pairs at runtime, `libstdc++` emits a 4×4
    function-pointer matrix (`_S_vtable`, 128 B) pointing to 16 `__visit_invoke`
    thunks (752 B). Each thunk calls a distinct compiled copy of `cast_loop<Src,
       Dst>` (16 loops totaling 6,848 B), duplicating the shared transform 16 times.
4.  A third 4-type variant expands that matrix to `4^3 = 64` copies (`8^3 = 512`
    at eight types).

Instead of passing both variants into `std::visit`, unpack `src` and `dst`
independently with two 4-case switches around one shared `double tmp[64]` core:

```cpp
using Buf = std::variant<int8_t *, int16_t *, int32_t *, float *>;

// Shared per-element body: piecewise scale/bias/clamp in double, then store Dst
template <class Src, class Dst>
void cast_loop(const Src *src, Dst *dst, size_t n,
               double s, double b, double lo, double hi) {
  for (size_t i = 0; i < n; ++i) {
    double y = apply_transform(static_cast<double>(src[i]), s, b, lo, hi);
    dst[i] = clamp_store<Dst>(y);
  }
}

// Trap: N = 4, k = 2 -> 16 full copies of cast_loop<Src, Dst>
void cast_fat(Buf src, Buf dst, size_t n,
              double s, double b, double lo, double hi) {
  std::visit([=](auto *a, auto *c) {
    cast_loop(a, c, n, s, b, lo, hi);
  }, src, dst);
}

// Fix: 4-case load -> 1 lossless f64 core -> 4-case store (O(N): 2N + 1)
void load_to_f64(Buf src, size_t off, size_t cnt, double *tmp) {
  switch (src.index()) {
    case 0: copy_in(std::get<int8_t  *>(src) + off, cnt, tmp); break;
    case 1: copy_in(std::get<int16_t *>(src) + off, cnt, tmp); break;
    case 2: copy_in(std::get<int32_t *>(src) + off, cnt, tmp); break;
    case 3: copy_in(std::get<float   *>(src) + off, cnt, tmp); break;
  }
} // store_from_f64 mirrors this switch on dst.index()

void cast_split(Buf src, Buf dst, size_t n,
                double s, double b, double lo, double hi) {
  double tmp[64]; // 512 B stack scratchpad (L1-sized on x86-64)
  for (size_t off = 0; off < n; off += 64) {
    size_t cnt = std::min<size_t>(64, n - off);
    load_to_f64(src, off, cnt, tmp);
    // 1 compiled function: piecewise scale, bias, clamp
    process_f64_core(tmp, cnt, s, b, lo, hi);
    store_from_f64(tmp, dst, off, cnt);
  }
}
```

<figure style="margin:2rem 0">
<div style="overflow-x:auto;-webkit-overflow-scrolling:touch">
<svg viewBox="0 0 680 232" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Comparison of std::visit(cast, src, dst) expanding into a 4x4 _S_vtable and 16 cloned loops O(N^k) versus load_to_f64, one process_f64_core, and store_from_f64 O(N)" style="width:100%;min-width:600px;height:auto;display:block">
<style>
  .f5-box-o { fill: #fbd9c5; stroke: #c2410c; stroke-width: 1.5; }
  .f5-cell-o { fill: #fff8f3; stroke: #c2410c; stroke-width: 1.0; }
  .f5-box-g { fill: #dcf3e6; stroke: #166534; stroke-width: 1.6; }
  .f5-ln-o { stroke: #c2410c; stroke-width: 1.5; fill: none; marker-end: url(#arr-f4g); }
  .f5-ln-g { stroke: #166534; stroke-width: 1.5; fill: none; marker-end: url(#arr-f5); }
  .f5-title { font: 600 12.2px Georgia, serif; fill: #1b1b1b; text-anchor: middle; }
  .f5-sub { font: 10px Georgia, serif; fill: #444; text-anchor: middle; }
  .f5-lbl { font: 9.2px ui-monospace, Menlo, monospace; fill: #1b1b1b; text-anchor: middle; }
  .f5-lbl-o { font: 600 9px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .f5-lbl-g { font: 600 9px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .f5-tg-o { font: 600 10px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; }
  .f5-tg-g { font: 600 10px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; }
  .f5-tag-o { font: 700 8px ui-monospace, Menlo, monospace; fill: #9a3412; text-anchor: middle; letter-spacing: 0.04em; }
  .f5-tag-g { font: 700 8px ui-monospace, Menlo, monospace; fill: #14532d; text-anchor: middle; letter-spacing: 0.04em; }
  .f5-arr-o { fill: #c2410c; }
  .f5-arr-g { fill: #166534; }
  :root:not(.switch) .article-body .f5-box-o { fill: #3b1d12; stroke: #fb923c; }
  :root:not(.switch) .article-body .f5-cell-o { fill: #26160f; stroke: #fb923c; }
  :root:not(.switch) .article-body .f5-box-g { fill: #143322; stroke: #4ade80; }
  :root:not(.switch) .article-body .f5-ln-o { stroke: #fb923c; }
  :root:not(.switch) .article-body .f5-ln-g { stroke: #4ade80; }
  :root:not(.switch) .article-body .f5-arr-o { fill: #fb923c; }
  :root:not(.switch) .article-body .f5-arr-g { fill: #4ade80; }
  :root:not(.switch) .article-body .f5-title, :root:not(.switch) .article-body .f5-lbl { fill: #e8e3d6; }
  :root:not(.switch) .article-body .f5-sub { fill: #b9b2a0; }
  :root:not(.switch) .article-body .f5-lbl-o, :root:not(.switch) .article-body .f5-tg-o, :root:not(.switch) .article-body .f5-tag-o { fill: #fdba74; }
  :root:not(.switch) .article-body .f5-lbl-g, :root:not(.switch) .article-body .f5-tg-g, :root:not(.switch) .article-body .f5-tag-g { fill: #86efac; }
  @media (prefers-color-scheme: dark) {
    :root:not(.switch) .f5-box-o { fill: #3b1d12; stroke: #fb923c; }
    :root:not(.switch) .f5-cell-o { fill: #26160f; stroke: #fb923c; }
    :root:not(.switch) .f5-box-g { fill: #143322; stroke: #4ade80; }
    :root:not(.switch) .f5-ln-o { stroke: #fb923c; }
    :root:not(.switch) .f5-ln-g { stroke: #4ade80; }
    :root:not(.switch) .f5-arr-o { fill: #fb923c; }
    :root:not(.switch) .f5-arr-g { fill: #4ade80; }
    :root:not(.switch) .f5-title, :root:not(.switch) .f5-lbl { fill: #e8e3d6; }
    :root:not(.switch) .f5-sub { fill: #b9b2a0; }
    :root:not(.switch) .f5-lbl-o, :root:not(.switch) .f5-tg-o, :root:not(.switch) .f5-tag-o { fill: #fdba74; }
    :root:not(.switch) .f5-lbl-g, :root:not(.switch) .f5-tg-g, :root:not(.switch) .f5-tag-g { fill: #86efac; }
  }
</style>
<defs>
  <marker id="arr-f4g" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="6" markerHeight="6" orient="auto">
    <path class="f5-arr-o" d="M0,1 L7,4 L0,7 z"/>
  </marker>
  <marker id="arr-f5" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="6" markerHeight="6" orient="auto">
    <path class="f5-arr-g" d="M0,1 L7,4 L0,7 z"/>
  </marker>
</defs>
<text class="f5-title" x="170" y="22">Trap: std::visit(cast, src, dst)</text>
<text class="f5-sub" x="170" y="38">N = 4, k = 2 -&gt; 4x4 table, 16 full loops</text>
<rect class="f5-box-o" x="20" y="54" width="128" height="128" rx="5"/>
<text class="f5-tg-o" x="84" y="71">_S_vtable (4x4)</text>
<rect class="f5-cell-o" x="30" y="80" width="24" height="20" rx="2"/><text class="f5-lbl" x="42" y="94">0,0</text>
<rect class="f5-cell-o" x="58" y="80" width="24" height="20" rx="2"/><text class="f5-lbl" x="70" y="94">0,1</text>
<rect class="f5-cell-o" x="86" y="80" width="24" height="20" rx="2"/><text class="f5-lbl" x="98" y="94">0,2</text>
<rect class="f5-cell-o" x="114" y="80" width="24" height="20" rx="2"/><text class="f5-lbl" x="126" y="94">0,3</text>
<rect class="f5-cell-o" x="30" y="104" width="24" height="20" rx="2"/><text class="f5-lbl" x="42" y="118">1,0</text>
<rect class="f5-cell-o" x="58" y="104" width="24" height="20" rx="2"/><text class="f5-lbl" x="70" y="118">1,1</text>
<rect class="f5-cell-o" x="86" y="104" width="24" height="20" rx="2"/><text class="f5-lbl" x="98" y="118">1,2</text>
<rect class="f5-cell-o" x="114" y="104" width="24" height="20" rx="2"/><text class="f5-lbl" x="126" y="118">1,3</text>
<rect class="f5-cell-o" x="30" y="128" width="24" height="20" rx="2"/><text class="f5-lbl" x="42" y="142">2,0</text>
<rect class="f5-cell-o" x="58" y="128" width="24" height="20" rx="2"/><text class="f5-lbl" x="70" y="142">2,1</text>
<rect class="f5-cell-o" x="86" y="128" width="24" height="20" rx="2"/><text class="f5-lbl" x="98" y="142">2,2</text>
<rect class="f5-cell-o" x="114" y="128" width="24" height="20" rx="2"/><text class="f5-lbl" x="126" y="142">2,3</text>
<rect class="f5-cell-o" x="30" y="152" width="24" height="20" rx="2"/><text class="f5-lbl" x="42" y="166">3,0</text>
<rect class="f5-cell-o" x="58" y="152" width="24" height="20" rx="2"/><text class="f5-lbl" x="70" y="166">3,1</text>
<rect class="f5-cell-o" x="86" y="152" width="24" height="20" rx="2"/><text class="f5-lbl" x="98" y="166">3,2</text>
<rect class="f5-cell-o" x="114" y="152" width="24" height="20" rx="2"/><text class="f5-lbl" x="126" y="166">3,3</text>
<path class="f5-ln-o" d="M148,118 L176,118"/>
<rect class="f5-box-o" x="188" y="66" width="130" height="112" rx="5"/>
<rect class="f5-box-o" x="184" y="62" width="130" height="112" rx="5"/>
<rect class="f5-box-o" x="180" y="58" width="130" height="112" rx="5"/>
<text class="f5-tg-o" x="245" y="88">16 cloned loops</text>
<text class="f5-lbl" x="245" y="114">cast_loop&lt;Src, Dst&gt;</text>
<text class="f5-sub" x="245" y="138">Shared math copied</text>
<text class="f5-sub" x="245" y="154">into every pair</text>
<text class="f5-tg-o" x="170" y="210">O(N^k)  (N = 8, k = 3 -&gt; 512)</text>
<line x1="340" y1="14" x2="340" y2="220" stroke="#999" stroke-dasharray="4 4" stroke-width="1"/>
<text class="f5-title" x="510" y="22">Fix: split edges + 1 f64 core</text>
<text class="f5-sub" x="510" y="38">Separate switches around 512 B f64[64]</text>
<rect class="f5-box-o" x="354" y="72" width="88" height="88" rx="5"/>
<text class="f5-tag-o" x="398" y="96">EDGE</text>
<text class="f5-lbl-o" x="398" y="120">load_to_f64</text>
<text class="f5-sub" x="398" y="139">4 cases</text>
<path class="f5-ln-g" d="M442,116 L456,116"/>
<rect class="f5-box-g" x="458" y="64" width="104" height="104" rx="5"/>
<text class="f5-tag-g" x="510" y="90">REUSED CORE</text>
<text class="f5-lbl-g" x="510" y="116">process_f64_core</text>
<text class="f5-sub" x="510" y="136">1 shared loop</text>
<text class="f5-sub" x="510" y="152">(512 B stack buf)</text>
<path class="f5-ln-g" d="M562,116 L576,116"/>
<rect class="f5-box-o" x="578" y="72" width="88" height="88" rx="5"/>
<text class="f5-tag-o" x="622" y="96">EDGE</text>
<text class="f5-lbl-o" x="622" y="120">store_from_f64</text>
<text class="f5-sub" x="622" y="139">4 cases</text>
<text class="f5-tg-g" x="510" y="210">O(N)  (2N + 1; switch per 64 items)</text>
</svg>
</div>
<figcaption style="font-size:0.9rem;opacity:0.75;margin-top:0.6rem">Figure 6: Passing two variants into <code>std::visit</code> emits 16 full loops (<code>O(N^k)</code>); splitting <code>load_to_f64</code> and <code>store_from_f64</code> around one <code>double</code> core keeps code growth at <code>O(N)</code>.</figcaption>
</figure>

| Path (standalone synthetic benchmark, `g++ 13.3 -O2`) | Symbols | `.text` + table | Median runtime (16M elems) |
|-------------------------------------------------------|---------|-----------------|----------------------------|
| `cast_fat` (`std::visit`, 16 loops)                   | 34      | 7,858 B         | 72.14 ms (4.51 ns/elem)    |
| `cast_split` (`load → f64 core → store`)              | 4       | 1,203 B         | 70.13 ms (4.38 ns/elem)    |

`cast_fat` totals 7,858 B across 34 symbols: 7,730 B of `.text` (16 `cast_loop`
instantiations at 6,848 B, 16 `__visit_invoke` thunks at 752 B, and `cast_fat`
at 130 B) plus 128 B for `_S_vtable` in read-only data. `cast_split` totals
1,203 B of `.text` across 4 symbols: `load_to_f64` (257 B), `process_f64_core`
(336 B), `store_from_f64` (357 B), and `cast_split` (253 B). Executable `.text`
drops by 84% (6.43× smaller, or 6.53× including `_S_vtable`) and median runtime
stays within noise
(0.97×): each `switch` runs once per 64 elements over the 512 B stack buffer.

Built with `g++ 13.3.0 -std=c++20 -O2` on Linux x86-64 (Intel Core i7-10700 @
2.90 GHz), marking `cast_loop`, `cast_fat`, `load_to_f64`, `process_f64_core`,
`store_from_f64`, and `cast_split` with `[[gnu::noinline]]` so symbol sizes
remain separable in `nm -C -S`. Runtime is the median of 7 trials after 2 warmup
runs; each trial executes all 16 `(Src, Dst)` pairs across 1,000,000 elements
(16M elements per trial) with a `volatile` sink preventing dead-code
elimination, and `memcmp` verifies all 16 outputs match bit-for-bit.

The equal runtime is expected here. Even `cast_fat`'s 7.7 KB of `.text` fits
inside the i7-10700's 32 KB L1 instruction cache, and each pair runs its own
small loop for 1,000,000 elements, so this benchmark isolates the `.text`
reduction without instruction-cache pressure. Any runtime payoff would have to
come from a tighter instruction-cache budget, or from many kernels competing for
the same cache; this benchmark does not measure either case.

`std::variant` itself adds no per-object pointer, and `std::visit`'s lambda
boilerplate[^fn:4] is what C++ proposals P1371 and P2688 aim to replace with
native pattern matching.


## A Side-Study Across Languages I Use and Like {#a-side-study-across-languages-i-use-and-like}

Once polymorphism reduces to Figure 4's three C buckets, the same mental model
carries across languages. I mapped the ones I actually use onto those three
buckets: C from embedded systems, C++ and MLIR at work, small open-source tools
in Rust, and Haskell from personal practice. Every language lowers to the same
three mechanisms; each just pushes you toward a different default.


### C++ and LLVM/MLIR {#c-plus-plus-and-llvm-mlir}

I have no complaint about what C++ can do: it supports all three buckets and
delivers fast, type-safe code. The friction is naming and defaults. Its OOP
heritage steers people toward `virtual`, which hides an 8-byte `vptr` inside
every object. For most code that cost does not matter. When performance and
memory layout do matter, the extra pointer per object and the two-hop lookup
(`obj -> vptr -> vtable[i]`) hurt. Moving dispatch to compile time inside class
syntax then brings in CRTP (`Base<Derived>`), SFINAE, and C++20 concepts. Those
names look intimidating until you map the three C buckets first and translate
them back into C++; even so, the idioms overlap enough that I still pause when
naming them aloud.

```cpp
// 1. Compile-time (CRTP): static dispatch, 0 B overhead, clones .text per Derived
template <class Derived> struct BufBase {
  double load(size_t i) const {
    return static_cast<const Derived *>(this)->loadImpl(i);
  }
};

// 2. Runtime, open (virtual): hides 8 B vptr inside every object
struct VirtualBuf { virtual double load(size_t i) const = 0; };

// 3. Runtime, closed (std::variant): flat tag + union, fixed type set
using Buf = std::variant<int8_t *, float *>;

// MLIR's open handle: 16 B fat pointer { data*, ops* }, no vptr on IR node
struct BufInterface { const void *data; const BufConcept *ops; };
```

Across millions of IR nodes, upstream
[LLVM/MLIR](https://mlir.llvm.org/docs/Interfaces/) drops intrusive `vptr` and
standard C++ RTTI and rebuilds all three C buckets explicitly (sizes below are
on 64-bit ABIs): 8-byte CRTP handles for compile-time dispatch, 16-byte fat
pointers (`OpInterface`) that avoid a per-node `vptr` and cut one pointer hop,
and custom RTTI (`isa<T>`, `dyn_cast<T>`) backed by closed integer IDs
(`Value::getValueID()`) in LLVM IR or open `TypeID` tags in MLIR so external
dialects stay extensible:

| Pure C (Figure 4)                                 | Standard C++                             | LLVM/MLIR workaround                                                                                     | Trade-off                                                                      |
|---------------------------------------------------|------------------------------------------|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| **Compile-time**: `#define` / `_Generic`          | `template` / CRTP (`Base<Derived>`)      | 8 B CRTP handle (`Op<T>` wrapping one `Operation *`)                                                     | Direct call, zero jump; duplicates `.text` if body is heavy                    |
| **Runtime (ops table)**: `void * + Ops *`         | `virtual` (hidden 8 B `vptr` per object) | 16 B fat pointer (`OpInterface` = `{ Operation *, Concept * }`, extended externally via `ExternalModel`) | No `vptr` per node, one less hop; external dialect methods via `ExternalModel` |
| **Runtime (tagged)**: `enum + union` / tagged ptr | `std::variant`                           | Custom RTTI (`isa<T>`, `dyn_cast<T>`): closed `ValueID` in LLVM IR; open `TypeID` in MLIR                | Flat tag check, no C++ RTTI; MLIR stays open via `TypeID`                      |


### Rust: static trait, dynamic trait, and pattern matching {#rust-static-trait-dynamic-trait-and-pattern-matching}

By contrast, I find Rust's design more intuitive because it maps Figure 4's
three buckets directly onto language syntax:

-   **Static trait** (`impl BufOps` or `<T: BufOps>`): compiles one copy per
    concrete type. Standard-library helpers such as `std::fs::read<P:
      AsRef<Path>>` keep this thin by forwarding immediately into one non-generic
    function taking `&Path`.
-   **Dynamic trait** (`&dyn BufOps` or `Box<dyn BufOps>`): a 16-byte fat pointer
    pairing data and function-table pointers, leaving the object itself free of
    any hidden `vptr`.
-   **Pattern matching** (`enum` with exhaustive `match`): a flat closed tag where
    `break` and `continue` target enclosing loops directly. Its size is the
    discriminant tag, alignment padding, and the largest payload.

<!--listend-->

```rust
trait BufOps { fn load(&self, i: usize) -> f64; }

// 1. Compile-time: compiles one copy per concrete T
fn read_static(b: &impl BufOps, i: usize) -> f64 { b.load(i) }

// 2. Runtime, open: 16 B fat pointer { data*, vtable* }, no vptr in T
fn read_dyn(b: &dyn BufOps, i: usize) -> f64 { b.load(i) }

// 3. Runtime, closed: flat tagged union + exhaustive match
enum Buf<'a> { I8(&'a [i8]), F32(&'a [f32]) }
fn read_closed(b: Buf<'_>, i: usize) -> f64 {
    match b {
        Buf::I8(s)  => s[i] as f64,
        Buf::F32(s) => s[i] as f64,
    }
}
```


### Haskell {#haskell}

Haskell flips the workflow. For most code, I do not have to choose between
compile-time and runtime dispatch up front: I write type classes and pattern
matching, and GHC generates the plumbing. A type-class constraint (`scale ::
Buffer a => a -> Int -> Double`) lowers by default to Wadler and Blott's hidden
dictionary argument (`$dBuffer`).[^fn:5] Under `-O`, GHC already specializes
some local call sites; when a hot path still goes through a dictionary at
runtime, adding a `SPECIALIZE` pragma (paired with `INLINABLE` across modules)
clones a specialized copy without changing the function body.

```haskell
-- Open by default: GHC passes a hidden dictionary ($dBuffer) at runtime
class Buffer a where
  load :: a -> Int -> Double

scale :: Buffer a => a -> Int -> Double
scale buf i = load buf i * 2.0

-- Opt into compile-time specialization (add INLINABLE across modules)
{-# SPECIALIZE scale :: I8Buf -> Int -> Double #-}

-- Closed tagged data + exhaustive pattern match
data Buf = I8 I8Buf | F32 F32Buf
readClosed :: Buf -> Int -> Double
readClosed buf i = case buf of
  I8  b -> load b i
  F32 b -> load b i
```

One compiled function can handle any type by default because values are boxed
behind uniform pointers (8 B on 64-bit) under garbage collection, before
optimizations such as worker/wrapper unboxing kick in. Languages with unboxed,
variably sized values (C++ and Rust) must instead clone code per type or pass
runtime size, copy, and destroy hooks such as Swift's Value Witness
Table.[^fn:6] Haskell's cost is GC, pointer chasing, and lazy thunks.


### Across the four languages {#across-the-four-languages}

<figure style="margin:2rem 0">
<div style="overflow-x:auto;-webkit-overflow-scrolling:touch">
<svg viewBox="0 0 680 226" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Memory layout comparison of intrusive C++ virtual vptr, 16-byte non-intrusive fat pointer used by C, MLIR, and Rust, and hidden dictionary plus uniform boxed pointer used by Haskell/GHC" style="width:100%;min-width:600px;height:auto;display:block">
<style>
  .f4-box-r { fill: #fdf0ed; stroke: #8a3b2b; stroke-width: 1.5; }
  .f4-box-g { fill: #edf7f2; stroke: #1f6b48; stroke-width: 1.5; }
  .f4-box-c { fill: #f6f3ec; stroke: #7a4a20; stroke-width: 1.5; }
  .f4-cell { fill: #fdfcf9; stroke: #7a6d59; stroke-width: 1.1; }
  .f4-hi { fill: #d7efe2; stroke: #1f6b48; stroke-width: 1.4; }
  .f4-ln { stroke: #7a6d59; stroke-width: 1.4; fill: none; marker-end: url(#arr-f4r); }
  .f4-arr { fill: #7a6d59; }
  .f4-title { font: 600 12px Georgia, serif; fill: #1b1b1b; text-anchor: middle; }
  .f4-sub { font: 10px Georgia, serif; fill: #444; text-anchor: middle; }
  .f4-lbl { font: 10px ui-monospace, Menlo, monospace; fill: #1b1b1b; text-anchor: middle; }
  .f4-tg-r { font: 600 10px ui-monospace, Menlo, monospace; fill: #8a3b2b; text-anchor: middle; }
  .f4-tg-g { font: 600 10px ui-monospace, Menlo, monospace; fill: #1f6b48; text-anchor: middle; }
  .f4-tg-b { font: 600 10px ui-monospace, Menlo, monospace; fill: #7a4a20; text-anchor: middle; }
  :root:not(.switch) .article-body .f4-box-r { fill: #33201b; stroke: #e0a184; }
  :root:not(.switch) .article-body .f4-box-g { fill: #182920; stroke: #7fd4aa; }
  :root:not(.switch) .article-body .f4-box-c { fill: #262016; stroke: #dbb078; }
  :root:not(.switch) .article-body .f4-cell { fill: #1e1b14; stroke: #b9b2a0; }
  :root:not(.switch) .article-body .f4-hi { fill: #234232; stroke: #7fd4aa; }
  :root:not(.switch) .article-body .f4-ln { stroke: #b9b2a0; }
  :root:not(.switch) .article-body .f4-arr { fill: #b9b2a0; }
  :root:not(.switch) .article-body .f4-title, :root:not(.switch) .article-body .f4-lbl { fill: #e8e3d6; }
  :root:not(.switch) .article-body .f4-sub { fill: #b9b2a0; }
  :root:not(.switch) .article-body .f4-tg-r { fill: #e0a184; }
  :root:not(.switch) .article-body .f4-tg-g { fill: #7fd4aa; }
  :root:not(.switch) .article-body .f4-tg-b { fill: #dbb078; }
  @media (prefers-color-scheme: dark) {
    :root:not(.switch) .f4-box-r { fill: #33201b; stroke: #e0a184; }
    :root:not(.switch) .f4-box-g { fill: #182920; stroke: #7fd4aa; }
    :root:not(.switch) .f4-box-c { fill: #262016; stroke: #dbb078; }
    :root:not(.switch) .f4-cell { fill: #1e1b14; stroke: #b9b2a0; }
    :root:not(.switch) .f4-hi { fill: #234232; stroke: #7fd4aa; }
    :root:not(.switch) .f4-ln { stroke: #b9b2a0; }
    :root:not(.switch) .f4-arr { fill: #b9b2a0; }
    :root:not(.switch) .f4-title, :root:not(.switch) .f4-lbl { fill: #e8e3d6; }
    :root:not(.switch) .f4-sub { fill: #b9b2a0; }
    :root:not(.switch) .f4-tg-r { fill: #e0a184; }
    :root:not(.switch) .f4-tg-g { fill: #7fd4aa; }
    :root:not(.switch) .f4-tg-b { fill: #dbb078; }
  }
</style>
<defs>
  <marker id="arr-f4r" viewBox="0 0 8 8" refX="7" refY="4" markerWidth="6" markerHeight="6" orient="auto">
    <path class="f4-arr" d="M0,1 L7,4 L0,7 z"/>
  </marker>
</defs>
<text class="f4-title" x="108" y="22">Intrusive virtual (C++)</text>
<rect class="f4-box-r" x="20" y="38" width="176" height="62" rx="5"/>
<text class="f4-tg-r" x="108" y="55">Buffer object (+8 B)</text>
<rect class="f4-cell" x="30" y="62" width="70" height="28" rx="3"/>
<text class="f4-lbl" x="65" y="80">vptr (8 B)</text>
<rect class="f4-cell" x="106" y="62" width="80" height="28" rx="3"/>
<text class="f4-lbl" x="146" y="80">fields</text>
<path class="f4-ln" d="M65,90 L65,124"/>
<rect class="f4-cell" x="26" y="126" width="164" height="50" rx="3"/>
<text class="f4-tg-r" x="108" y="145">vtable (fixed in class)</text>
<text class="f4-lbl" x="108" y="164">load(), store()</text>
<text class="f4-sub" x="108" y="198">obj -&gt; vptr -&gt; vtable[i]</text>
<text class="f4-sub" x="108" y="213">Hidden 8 B per object</text>
<text class="f4-title" x="340" y="22">Fat Pointer (C / MLIR / Rust)</text>
<rect class="f4-box-c" x="244" y="38" width="192" height="54" rx="5"/>
<text class="f4-tg-b" x="340" y="54">Handle (16 B)</text>
<rect class="f4-cell" x="254" y="60" width="82" height="24" rx="3"/>
<text class="f4-lbl" x="295" y="76">data* (8 B)</text>
<rect class="f4-cell" x="344" y="60" width="82" height="24" rx="3"/>
<text class="f4-lbl" x="385" y="76">ops* (8 B)</text>
<path class="f4-ln" d="M295,84 L295,124"/>
<path class="f4-ln" d="M385,84 L385,124"/>
<rect class="f4-cell" x="244" y="126" width="94" height="50" rx="3"/>
<text class="f4-tg-b" x="291" y="146">Payload</text>
<text class="f4-lbl" x="291" y="164">(no vptr)</text>
<rect class="f4-cell" x="346" y="126" width="90" height="50" rx="3"/>
<text class="f4-tg-b" x="391" y="146">Concept/vtbl</text>
<text class="f4-lbl" x="391" y="164">load, store</text>
<text class="f4-sub" x="340" y="198">ops -&gt; fn(data) (1 less hop)</text>
<text class="f4-sub" x="340" y="213">ExternalModel / impl Trait for T</text>
<text class="f4-title" x="572" y="22">Dict + Boxed (Haskell)</text>
<rect class="f4-box-g" x="476" y="38" width="188" height="54" rx="5"/>
<text class="f4-tg-g" x="570" y="54">Call args (16 B)</text>
<rect class="f4-cell" x="486" y="60" width="80" height="24" rx="3"/>
<text class="f4-lbl" x="526" y="75" style="font-size:8.2px">$dBuffer* (8 B)</text>
<rect class="f4-cell" x="574" y="60" width="80" height="24" rx="3"/>
<text class="f4-lbl" x="614" y="76">val* (8 B)</text>
<path class="f4-ln" d="M526,84 L526,124"/>
<path class="f4-ln" d="M614,84 L614,124"/>
<rect class="f4-cell" x="476" y="126" width="88" height="50" rx="3"/>
<text class="f4-tg-g" x="520" y="146">Dict</text>
<text class="f4-lbl" x="520" y="164">load</text>
<rect class="f4-cell" x="572" y="126" width="92" height="50" rx="3"/>
<text class="f4-tg-g" x="618" y="146">Heap value</text>
<text class="f4-lbl" x="618" y="164">boxed (GC)</text>
<text class="f4-sub" x="570" y="198">1 body by default (unspecialized)</text>
<text class="f4-sub" x="570" y="213">GC + thunks (or -O / SPECIALIZE)</text>
</svg>
</div>
<figcaption style="font-size:0.9rem;opacity:0.75;margin-top:0.6rem">Figure 7: Open-dispatch memory layouts on 64-bit ABIs across C++, MLIR, Rust, and Haskell.</figcaption>
</figure>

| Language          | Default values  | Compile-time copy      | Open table              | Closed tag                | Primary trade-off                |
|-------------------|-----------------|------------------------|-------------------------|---------------------------|----------------------------------|
| **C**             | Unboxed, strict | `#define` / `_Generic` | `void * + Ops *`        | `enum + union + switch`   | Universal ABI; manual safety     |
| **C++ / MLIR**    | Unboxed, strict | `template` / thin CRTP | `virtual` / `Concept *` | `std::variant` / kind tag | Full control; overlapping idioms |
| **Rust**          | Unboxed, strict | `impl Trait`           | `&dyn Trait` (16 B)     | `enum + match`            | Explicit defaults; `dyn` rules   |
| **Haskell (GHC)** | Boxed, lazy     | `SPECIALIZE`           | `$dBuffer` dict         | Tagged data + `case`      | Compiler plumbing; GC + thunks   |

Looking across these four languages made me comfortable talking about and
designing polymorphism without tying my thinking to one language's syntax.
Whether a language keeps values unboxed like C, C++, and Rust or boxes them
behind GC pointers like Haskell, it still lands on the same three C buckets and
memory layouts; only the defaults change.


## When Not to Split, and What I Do in C++ Now {#when-not-to-split-and-what-i-do-in-c-plus-plus-now}

The `cast_split` measurement is one point in the design space. Here are four
cases where splitting does not pay off:

-   **Small `k = 1` and small `N`:** four tiny loops such as `add_one` barely touch
    `.text`, so adding a chunk buffer only adds code.
-   **Hardware-specialized kernels:** when `int8_t` uses integer dot-product
    instructions (VNNI/DP4A) and `float` uses vector FMA, promoting to `double`
    disables the native fast path (and on embedded targets with software-emulated
    `double` or a tight stack budget, a 512 B `double` scratchpad is a
    non-starter).
-   **Single-instruction inner loops:** if the shared core is just one multiply or
    copy, the staging buffer read/write dominates runtime.
-   **No lossless common intermediate type:** for example, `int64_t` exceeds
    `double`'s 53-bit significand and needs its own integer path.

In C++, my default for multi-type code is a thin template wrapper (a function
template or CRTP `Base<Derived>`) that forwards straight into one non-template
function:

```cpp
// Compiles once into .text (takes plain runtime values, not template types)
void run_core(const void *data, size_t n, DType tag, double scale);

// Thin wrapper: turns compile-time T into a runtime tag, then calls run_core
template <class T>
void run(const T *data, size_t n, double scale) {
  run_core(data, n, dtype_of<T>(), scale);
}
```

The wrapper disappears on inlining; `run_core` compiles once into `.text`.
Putting the body inside `Base<Derived>` instead clones it once per `Derived`;
moving it to a non-template base class or free function stops the cloning.
Running `sizeof` and `nm -C` on the object file verifies the layout, any hidden
`vptr`, and whether an `N^k` table slipped in.

I am always glad to compare notes on compilers, MLIR, or how other languages
implement dispatch. Corrections, counterexamples, and measurements from other
hardware are especially welcome by email.

---

<br>

**Footnotes**

[^fn:1]: Luca Cardelli and Peter Wegner (1985), _On Understanding Types, Data Abstraction, and Polymorphism_, ACM Computing Surveys (§1–3).
[^fn:2]: Aria Beingessner (2022), _C Isn't A Programming Language Anymore_.
[^fn:3]: Olivier Danvy and Lasse R. Nielsen (2001), _Defunctionalization at Work_, PPDP '01.
[^fn:4]: Matt Kline (2017), [`std::visit` is everything wrong with modern C++](https://bitbashing.io/std-visit.html), Bit Bashing.
[^fn:5]: Philip Wadler and Stephen Blott (1989), _How to make ad-hoc polymorphism less ad hoc_, POPL '89.
[^fn:6]: Slava Pestov, _Compiling Swift Generics_.
