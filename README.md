:root {
  --bg: #0d1117;
  --panel: #161b22;
  --border: #30363d;
  --text: #e6edf3;
  --muted: #8b949e;
  --accent: #3fb950;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  background-color: var(--bg);
  background-image:
    radial-gradient(circle at 20% 0%, rgba(63, 185, 80, 0.18), transparent 45%),
    radial-gradient(circle at 85% 100%, rgba(56, 139, 253, 0.15), transparent 45%),
    linear-gradient(rgba(255, 255, 255, 0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.03) 1px, transparent 1px);
  background-size: auto, auto, 32px 32px, 32px 32px;
  background-attachment: fixed;
  min-height: 100vh;
  color: var(--text);
  font-family: "Segoe UI", system-ui, sans-serif;
  line-height: 1.6;
}

.hero {
  text-align: center;
  padding: 4rem 1rem 2rem;
}

.prompt {
  font-family: "Consolas", "Courier New", monospace;
  color: var(--accent);
  margin-bottom: 0.5rem;
}

.hero h1 {
  font-size: 2.6rem;
}

.subtitle {
  color: var(--muted);
  margin-top: 0.5rem;
}

main {
  max-width: 900px;
  margin: 0 auto;
  padding: 2rem 1rem;
}

main h2 {
  font-size: 1.6rem;
  margin-bottom: 1.5rem;
  border-bottom: 2px solid var(--accent);
  display: inline-block;
  padding-bottom: 0.2rem;
}

.cards {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 1rem;
}

.card {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 1.2rem;
  transition: transform 0.2s, border-color 0.2s;
}

.card:hover {
  transform: translateY(-4px);
  border-color: var(--accent);
}

.card h3 {
  color: var(--accent);
  margin-bottom: 0.6rem;
}

.card ul {
  list-style: none;
}

.card li::before {
  content: "› ";
  color: var(--muted);
}

footer {
  text-align: center;
  color: var(--muted);
  padding: 2rem 1rem;
  font-size: 0.9rem;
}
