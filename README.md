<div align="center">

# Hi there, I'm Agniv 👋

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2563EB&center=true&vCenter=true&width=600&lines=CS+%40+UT+Austin;Building+with+Python+%26+Machine+Learning;NLP+%7C+Systems+Programming+%7C+Software+Dev;Currently+seeking+Summer+2027+SWE+Internships" alt="Typing SVG" />
</a>

</div>

---

### 🚀 About Me

- 🔭 Currently exploring NLP, machine learning, and systems programming
- 🧠 Background in competitive math & programming (USACO Silver, 3x AIME Qualifier, Codeforces Specialist)
- 🎯 Looking for **Summer 2027 software engineering internships**
- 📫 Reach me at **agnivnevada12@gmail.com** | [LinkedIn](https://linkedin.com/in/agnivs24)

---

### 🛠️ Featured Projects

<details>
<summary><b>🎵 Song Mood Explorer</b> — click to expand</summary>
<br>

Built a mood-based song recommender in Python combining transformer-embedding semantic search over lyrics with sentiment analysis.
Implemented RAG explanations through the Anthropic API, grounded in retrieved lyric excerpts and match scores.
Developed a weighted ridge regression ranker over 32 features and interaction terms, raising top-5 NDCG from 0.62 to 0.84 on a
simulated-listener benchmark.
Trained a Keras Wide & Deep ranker, reaching 0.86 top-5 NDCG and 72% top-5 precision on the simulated-listener benchmark.

**Stack:** Python · RAG · Semantic Search · Keras · scikit-learn · NLP

[View Repo →](https://github.com/agnivsarkar1124/song-mood-explorer)

</details>

<details>
<summary><b>♟️ Algorithmic Chess Engine</b> — click to expand</summary>
<br>

Desktop chess app with real-time human vs. computer gameplay, full FIDE rule validation, and a custom position-evaluation heuristic scoring material advantage, board control, and king safety across 20+ parameters.

**Stack:** Java · Swing · Object-Oriented Design

[View Repo →](https://github.com/agnivsarkar1124/ChessEngine)

<details>
  <summary><b>Hawkes Order Book Simulator</b> - click to expand</summary>
  • Engineered a price-time priority limit order book simulator in Python (~25K trades/sec) using a heap-indexed matching engine with lazy cancellation, verified via 17 unit tests and a 30K-operation invariant fuzz test.
• Modeled order flow via a bivariate Hawkes process with jump-diffusion news shocks and inventory-skewed market makers, reproducing fat-tailed returns (mean excess kurtosis 6.3) and volatility clustering (0.24 lag-1 ACF of |r|) across 10 seeds while keeping midprice within 1.6 ticks of fundamental value.
• Quantified queue-priority execution risk across ~4,000 passive probe orders per simulation: fill probability dropped from 98% (front of queue) to 88% (back of queue), while median time-to-fill increased from 3 to 25 steps.

**Stack:**  Python · Matplotlib · Stochastic Processes · Market Microstructure
</details>

</details>

<details>
<summary><b>🚶 Walk Forecast : Campus Shade Routing </b> — click to expand</summary>
<br>

• Segmented tree canopy from 4-band aerial imagery using a PyTorch U-Net trained on lidar-derived labels, reaching 0.756 IoU on held-out
campus tiles against 0.609 for an NDVI baseline.
• Built shade-aware pedestrian routing by casting sun-position rays against 18,500 building footprints and a 2 m canopy height grid, then
running Dijkstra over a 681 km OpenStreetMap walkway graph.
• Built a from-scratch comfort model with hand-derived backpropagation, Adam, and L2 regularization, cutting mean absolute rating
error from 22.1 to 8.2 points against a mean-prediction baseline on 20 synthetic ratings.
• Implemented per-user model selection via 5-fold cross-validation between the network and a parametric curve with a learned temperature
peak and asymmetric falloff.

**Stack:** JavaScript · PyTorch · Computer Vision

[View Repo →](https://github.com/agnivsarkar1124/walk-forecast)

</details>

<details>
<summary><b> US Open Match Analytics Engine</b> - click to expand</summary>
• Built a LangGraph agent that answers natural-language match queries through API retrieval, correctly identifying players in all 50 test
queries, including misspelled names.
• Built a logistic regression and gradient boosting ensemble over 13 leakage-free features from 45K ATP matches, reaching 69.3% accuracy
vs. 67.7% for an Elo baseline on 381 held-out matches.
• Implemented a grounding check that validates every reported statistic against API data and regenerates failed reports, yielding 94%
fully verified reports over 50 queries.
• Designed a serving layer with Redis caching and PostgreSQL model persistence: 0.19 ms median cached response (vs. 8.4 ms uncached)
and 0.1 s cold starts.

**Stack:** Python · LangChain · LangGraph · scikit-learn · FastAPI · Redis · PostgreSQL
[View Repo →](https://github.com/agnivsarkar1124/us-open-ml-pipeline)
</details>

---

### 🧰 Tech Stack

<div align="center">
<img src="https://skillicons.dev/icons?i=python,java,c,cpp,js,sql,git,linux&theme=dark" />
</div>

---

### 📊 GitHub Stats

<div align="center">
<img height="165" src="https://github-readme-stats.vercel.app/api?username=agnivsarkar1124&show_icons=true&theme=tokyonight&hide_border=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=agnivsarkar1124&layout=compact&theme=tokyonight&hide_border=true" />
</div>

<div align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=agnivsarkar1124&theme=tokyonight&hide_border=true" />
</div>

---

### 🏆 Achievements

- 3x AIME Qualifier
- USACO Silver
- Codeforces Specialist (Peak 1579)
- UIL State Gold, Mathematics
- 2nd Place, Lockheed Martin CodeQuest (2025)

---

<div align="center">

### 🐍 Contribution Snake

<img src="https://raw.githubusercontent.com/agnivsarkar1124/agnivsarkar1124/output/github-contribution-grid-snake.svg" alt="snake" />

<sub>(Powered by a GitHub Action — see setup notes below)</sub>

</div>

---

<div align="center">
<sub>Thanks for stopping by! Feel free to explore my repos or connect on <a href="https://linkedin.com/in/agnivs24">LinkedIn</a>.</sub>
</div>
