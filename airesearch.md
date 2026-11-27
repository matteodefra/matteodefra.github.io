+++
title = "Agentic AI"
rss = "Manuscripts developed with AI"
image = "/assets/icon.jpeg"
+++

# Agentic AI

AI tools are now strong enough to help with research. Here I list manuscripts
that I develop with them. Each entry has a short description, and links to code
and manuscript.

~~~
<div class="card-list">

    <div class="card">
    <span class="tag wip">In preparation</span><span class="tag">quant-ph</span>
    <div class="card-title">Peaks reveal structure: a sharp purity–fidelity bound and exact sampling for third-level phase circuits</div>
    <div class="card-meta">Manuscript in preparation for <i>Quantum</i> · 2026</div>
    <p class="card-text">
        Peaked quantum circuits are a proposed route to verifiable quantum advantage.
        But the structure that makes a circuit peaked may also make it easy to simulate
        on a classical computer. This work studies that conflict for circuits made of
        Clifford gates and one diagonal third-level Clifford gate (products of T,
        controlled-S and CCZ). The main tool is a symmetric trilinear form over F₂,
        taken from the phase polynomial of the diagonal gate.
    </p>
    <p class="card-text">
        Results: (1) a sharp purity–fidelity bound with exponent 3, while general
        pure states only give exponent 4; (2) an algorithm that finds a subspace
        where the form vanishes, in polynomial expected time; (3) exact classical
        sampling in polynomial space under several conditions; (4) limits: the method
        handles a logarithmic number of extra CCZ gates, and fails for degree-four
        phases. Numerical tests (n ≤ 5, and n = 128 for recovery) agree with the theorems.
    </p>
    <div class="card-links">
        <a href="https://github.com/matteodefra/multipeaked">Code</a>
    </div>
    </div>

</div>
~~~