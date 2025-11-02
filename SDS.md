<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Kenakata — Software Design Specification (SDS)</title>
  <style>
    :root{--bg:#0f1724;--card:#0b1220;--muted:#9aa4b2;--accent:#60a5fa}
    body{font-family:Inter,ui-sans-serif,system-ui,Segoe UI,Roboto,'Helvetica Neue',Arial;line-height:1.5;background:#f6f8fb;color:#0b1724;margin:0;padding:2rem}
    .wrap{max-width:900px;margin:0 auto}
    header{display:flex;gap:1rem;align-items:center}
    h1{margin:.2rem 0;font-size:1.6rem}
    p.lead{color:var(--muted);margin-top:0}
    .card{background:#fff;border-radius:10px;padding:1.1rem;margin-top:1rem;box-shadow:0 6px 18px rgba(23,30,46,0.06)}
    .grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
    .full{grid-column:1/-1}
    ul{margin:0;padding-left:1.25rem}
    .deliverable{border-left:3px solid var(--accent);padding:0.6rem 0.9rem;border-radius:6px;background:linear-gradient(180deg,rgba(96,165,250,0.03),transparent)}
    code{background:#eef2ff;padding:.15rem .4rem;border-radius:6px;font-family:monospace}
    .toc{font-size:.95rem}
    .note{font-size:.9rem;color:#6b7280}
    footer{margin-top:1.25rem;color:var(--muted);font-size:.9rem}
    @media (max-width:720px){.grid{grid-template-columns:1fr}}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div>
        <h1>Kenakata — Software Design Specification (SDS)</h1>
        <p class="lead">A clear, practical blueprint that turns requirements into a working design for the Kenakata e‑commerce platform.</p>
      </div>
    </header>

    <article class="card">
      <section>
        <h2>✨ What is SDS?</h2>
        <p>The <strong>Software Design Specification (SDS)</strong> is a formal blueprint that transforms software requirements into practical solutions. It captures the architecture, components, behavior, and user interface design for your entire system, ensuring everyone on the team understands how the software will be built, integrated, and operated.</p>
      </section>

      <section style="margin-top:1rem">
        <h2>How SDS Works</h2>
        <p>SDS guides developers and stakeholders from concept to implementation. It uses diagrams, models, structure charts, and interface descriptions to show how each part fits together. This document helps avoid misunderstandings, enables collaboration, and maintains development quality and consistency.</p>
      </section>

      <section style="margin-top:1rem">
        <h2>🚀 SDS Core Deliverables</h2>
        <p class="note">The SDS for <strong>Kenakata</strong> covers four essential design artifacts. Each artifact includes both a short description and suggested contents you should include on the wiki page.</p>

        <div class="grid" style="margin-top:0.75rem">
          <div class="deliverable">
            <h3>Use Case Diagram</h3>
            <p>How users interact with features and the system's boundaries.</p>
            <ul>
              <li>Actors (Customer, Seller, Admin, Payment Gateway)</li>
              <li>Primary use cases (Browse Catalog, Place Order, Manage Inventory, Process Refund)</li>
              <li>Diagram image or PlantUML source</li>
            </ul>
          </div>

          <div class="deliverable">
            <h3>Extended Use Case Diagram</h3>
            <p>Details for every user action, including complex scenarios, extensions, and workflows.</p>
            <ul>
              <li>Preconditions and postconditions for each use case</li>
              <li>Alternative flows (payment failure, out-of-stock, cancelled order)</li>
              <li>Sequence steps and extension points</li>
            </ul>
          </div>

          <div class="deliverable">
            <h3>Class Diagram (Implementation Level)</h3>
            <p>Shows the system's classes, relationships, data flows, and business logic.</p>
            <ul>
              <li>Domain classes (Product, Order, User, Cart, Payment, Shipment)</li>
              <li>Relationships (associations, aggregations, compositions)</li>
              <li>Attributes and primary methods for each class</li>
              <li>UML or PlantUML snippet for maintainers</li>
            </ul>
          </div>

          <div class="deliverable">
            <h3>UI Features Diagram</h3>
            <p>Wireframes and visual layouts for all major user-facing features.</p>
            <ul>
              <li>Home / Catalog listing / Product detail / Checkout / Seller dashboard</li>
              <li>Accessibility notes, responsive breakpoints, and interaction patterns</li>
              <li>Links to Figma frames or embedded image placeholders</li>
            </ul>
          </div>
        </div>

        <div class="full" style="margin-top:1rem">
          <h3>Suggested Wiki Structure</h3>
          <ol>
            <li>Overview (what SDS is &amp; objective)</li>
            <li>How SDS works (approach &amp; tools)</li>
            <li>Core deliverables (pages for each artifact)</li>
            <li>Appendices (data models, APIs, sequence diagrams, PlantUML sources)</li>
          </ol>
        </div>

        <div class="full" style="margin-top:0.75rem">
          <h3>Tips for maintaining the SDS on GitHub Wiki</h3>
          <ul>
            <li>Keep diagrams as separate image files or PlantUML text so they can be updated easily.</li>
            <li>Version sections with dates and authorship for auditability.</li>
            <li>Link each deliverable to design tickets or PRs that implement it.</li>
            <li>Use code blocks for sample JSON schemas, API endpoints, or PlantUML snippets. Example: <code>plantuml
!startuml
User -> Site: Browse Products
@enduml</code></li>
          </ul>
        </div>

        <div class="full" style="margin-top:1rem">
          <h3>Ready-to-use placeholders</h3>
          <p class="note">Below are suggestions you can paste into separate wiki pages for each deliverable. Replace placeholders with real diagrams and class details when available.</p>
        </div>

      </section>

      <footer>
        <div>Generated for <strong>Kenakata</strong> — use this HTML as a starting template for your GitHub Wiki. Update images and PlantUML sources as your design evolves.</div>
      </footer>

    </article>
  </div>
</body>
</html>
