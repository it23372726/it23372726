<picture>
  <source media="(max-width: 920px)" srcset="./assets/akila-mobile.svg">
  <img src="./assets/akila.svg" width="100%" alt="Akila Udara — Software engineering and applied ML research. The chart shows 28 simulated paths from CryptoRisk Lab.">
</picture>

[Email](mailto:akilaudara.p@gmail.com) · [LinkedIn](https://www.linkedin.com/in/akila-udara-3943a0363/) · [CryptoRisk Lab](https://it23372726.github.io/cryptorisk-lab/)

I’m a **Computer Science undergraduate at SLIIT** in Sri Lanka. I build full-stack applications and study multi-task learning for financial time series.

## Software engineering

I built these tools during my internship at the **North Western Provincial Council**.

**[HR and staffing system](https://github.com/it23372726/NWP-Eng-Dep-HR-Cadre-management-System)** &nbsp; `Java` `Spring Boot` `React` `MySQL`<br>A transfer in July shouldn’t change a staffing report for June. I built a [history service](https://github.com/it23372726/NWP-Eng-Dep-HR-Cadre-management-System/blob/main/hrms/src/main/java/com/nwpengdep/hrms/service/report/CadreHistoricalStateService.java) that reconstructs staffing on a given date from appointments, promotions and transfers.

**[Public services chatbot](https://github.com/it23372726/nwp-gov)** &nbsp; `PHP` `JavaScript`<br>I developed the chatbot and wrote its [knowledge base](https://github.com/it23372726/nwp-gov/blob/main/chatbot-knowledge.php). Residents can browse **126 topics across 14 departments** in Sinhala, Tamil and English.

**Procurement reports** &nbsp; `Spring Boot` `React`<br>I built an editor that keeps reusable templates separate from each evaluation’s bids, prices and decisions.

**GIS deployment** &nbsp; `OpenShift` `GeoServer` `PostGIS`<br>I deployed GeoServer and set up shared storage so the uploader and map server could use the same raster files.

## Applied ML research

**When does learning one task make a model worse at another?**

My final-year research explores **negative transfer** across three rule-based Bitcoin trading strategies. For example, does learning from trend-following trades help a model estimate how a reversal trade will turn out?

I built a [market replay tool](https://github.com/it23372726/Research_POC/tree/experiment/smc-structure) in Python and TypeScript to reconstruct the data available at each decision. I train logistic regression and decision tree models on earlier periods and test them on later ones.

[What staffing reports and market replay have in common](notes/time.md)

### [CryptoRisk Lab](https://github.com/it23372726/cryptorisk-lab)

My Monte Carlo dashboard compares five models of Bitcoin downside risk. The banner shows 28 paths from its Markov simulation.

In a [2026 retrospective test](https://github.com/it23372726/cryptorisk-lab/blob/main/research/phase3_2026/results/FINDINGS.md), neither GARCH nor adaptive GBM significantly improved on the constant-volatility baseline when estimating the chance of a 10% or greater loss over 30 days.

[Run the simulation](https://it23372726.github.io/cryptorisk-lab/#simulation) · [Explore the backtest](https://it23372726.github.io/cryptorisk-lab/#validation) · [Read the notebook](https://github.com/it23372726/cryptorisk-lab/blob/main/notebook/cryptorisk-lab.ipynb)

## More projects

- **[SkillLink](https://github.com/it23372726/SkillLink)** · Peer tutoring and session scheduling with ASP.NET Core and React.
- **[Momentum](https://github.com/it23372726/Momentum)** · A Kotlin and Firebase app for tracking irregular income and savings goals.
- **[FormLang](https://github.com/it23372726/Formlang/tree/main/formlang_project)** · A small language that compiles form definitions into HTML using Flex and Bison.

I also use Python in Blender to build cities and animate traffic and characters.
