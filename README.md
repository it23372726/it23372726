<picture>
  <source media="(max-width: 920px)" srcset="./assets/akila-mobile.svg">
  <img src="./assets/akila.svg" width="100%" alt="Akila Udara — Software engineering and applied ML research. The chart shows 28 simulated paths from CryptoRisk Lab.">
</picture>

[Email](mailto:akilaudara.p@gmail.com) · [LinkedIn](https://www.linkedin.com/in/akila-udara-3943a0363/) · [Try CryptoRisk Lab](https://it23372726.github.io/cryptorisk-lab/)

I’m a **Computer Science undergraduate at SLIIT** in Sri Lanka. I build full-stack applications and study multi-task learning for financial time series.

## Selected work

<p align="center">
  <a href="https://github.com/it23372726/NWP-Eng-Dep-HR-Cadre-management-System"><picture><source media="(max-width: 930px)" srcset="./assets/projects/hr-small.webp"><img src="./assets/projects/hr.webp" width="48%" alt="HR and staffing system — Spring Boot and React dashboard with sample data"></picture></a> &nbsp;<a href="https://it23372726.github.io/cryptorisk-lab/#simulation"><picture><source media="(max-width: 930px)" srcset="./assets/projects/lab-small.webp"><img src="./assets/projects/lab.webp" width="48%" alt="Run a Monte Carlo simulation in CryptoRisk Lab"></picture></a>
</p>
<p align="center">
  <a href="https://github.com/it23372726/Research_POC/tree/experiment/smc-structure"><picture><source media="(max-width: 930px)" srcset="./assets/projects/ml-small.webp"><img src="./assets/projects/ml.webp" width="48%" alt="Multi-task learning research — conceptual diagram of three tasks sharing a model. Open the market replay project."></picture></a> &nbsp;<a href="https://github.com/it23372726/nwp-gov"><picture><source media="(max-width: 930px)" srcset="./assets/projects/chat-small.webp"><img src="./assets/projects/chat.webp" width="48%" alt="Public services chatbot in Sinhala, Tamil and English"></picture></a>
</p>

## Technologies

<picture>
  <source media="(max-width: 1000px)" srcset="./assets/tools-mobile.svg">
  <img src="./assets/tools.svg" width="100%" alt="Java, Spring, React, TypeScript, C#, .NET, PHP, Kotlin, Python, NumPy, pandas, Jupyter, MySQL, Docker, Git and Blender">
</picture>

## Software engineering

During my internship at the **North Western Provincial Council**, I built tools for staff and residents.

**[HR and staffing](https://github.com/it23372726/NWP-Eng-Dep-HR-Cadre-management-System)** · A transfer in July shouldn’t change a staffing report for June. I built a [history service](https://github.com/it23372726/NWP-Eng-Dep-HR-Cadre-management-System/blob/main/hrms/src/main/java/com/nwpengdep/hrms/service/report/CadreHistoricalStateService.java) that reconstructs past staffing from appointments, promotions and transfers.

**[Public services chatbot](https://github.com/it23372726/nwp-gov)** · I developed the chatbot and wrote its [knowledge base](https://github.com/it23372726/nwp-gov/blob/main/chatbot-knowledge.php). Residents can explore **126 topics across 14 departments** in Sinhala, Tamil and English.

<details>
<summary>Procurement reports and GIS deployment</summary>

- **Procurement** · I built a Spring Boot and React editor that keeps reusable report templates separate from each evaluation’s bids, prices and decisions.
- **GIS** · I deployed GeoServer on OpenShift and set up shared storage so the uploader and map server could use the same raster files.

</details>

## Applied ML research

**When does learning one task make a model worse at another?**

My final-year research explores **negative transfer** across three rule-based Bitcoin trading strategies. Does learning from trend-following trades help or hurt a model when it evaluates a reversal trade?

I built a [market replay tool](https://github.com/it23372726/Research_POC/tree/experiment/smc-structure) in Python and TypeScript to reconstruct what was known at each decision.

<details>
<summary>How I test the models</summary>

I train logistic regression and decision tree models on earlier periods and test them on later ones. The replay lets me check whether each input was available at the time of the decision.

[What staffing reports and market replay have in common](notes/time.md)

</details>

### [CryptoRisk Lab](https://github.com/it23372726/cryptorisk-lab)

My dashboard compares five models of Bitcoin downside risk. The replay shows **28 of 10,000 paths** from the Markov simulation. The gold line traces the actual closing prices over the next 30 days.

<p>
  <a href="https://it23372726.github.io/cryptorisk-lab/#simulation"><picture><source media="(prefers-reduced-motion: reduce) and (max-width: 930px)" srcset="./assets/replay-still-mobile.svg"><source media="(prefers-reduced-motion: reduce)" srcset="./assets/replay-still.svg"><source media="(max-width: 930px)" srcset="./assets/replay-mobile.svg"><img src="./assets/replay.svg" width="100%" alt="BTC/USDT from December 2024 to January 2025. Of 10,000 simulations, 19.74% ended at least 10% lower. The observed return from December 31 to January 30 was +11.91%. Open the interactive simulation."></picture></a>
</p>

[Run the simulation](https://it23372726.github.io/cryptorisk-lab/#simulation) · [Explore the backtest](https://it23372726.github.io/cryptorisk-lab/#validation) · [Read the notebook](https://github.com/it23372726/cryptorisk-lab/blob/main/notebook/cryptorisk-lab.ipynb)

<details>
<summary>Replay settings and backtest findings</summary>

The simulation starts at the 31 December 2024 close of 93,576 USDT. With seed 42, a calm initial regime and a 1× volatility multiplier, 1,974 of 10,000 simulations ended at least 10% lower. The actual 30 January 2025 close was 104,722.94 USDT.

One outcome tells us little about the quality of a probability estimate. In a separate [2026 retrospective test](https://github.com/it23372726/cryptorisk-lab/blob/main/research/phase3_2026/results/FINDINGS.md), neither GARCH nor adaptive GBM significantly improved on the constant-volatility baseline for this 30-day loss threshold.

</details>

## Creative coding

I use Python in Blender to build cities and animate traffic and characters. These four frames follow a crew working on a canal.

<img src="./assets/projects/city.webp" width="100%" alt="Four frames from my Blender animation showing a canal town, a work platform, two crew members and a clock.">

**More projects** &nbsp; [SkillLink](https://github.com/it23372726/SkillLink) · Peer tutoring &nbsp; / &nbsp; [Momentum](https://github.com/it23372726/Momentum) · Personal finance &nbsp; / &nbsp; [FormLang](https://github.com/it23372726/Formlang/tree/main/formlang_project) · Form compiler
