---
name: Pablo Antonio Rodriguez Rubio
header:
  - text: |
      <span style="font-size: 1.2em; font-weight: bold;"> Developer Advocate ▪️ Software Engineer </span>
---

<p class="resume-contact">
  <span class="iconify" data-icon="flat-color-icons:phone"></span> +32 476062894 |
  <a href="mailto:pabloantoniorodriguezrubio@gmail.com"><span class="iconify" data-icon="fluent-color:mail-16"></span> pabloantoniorodriguezrubio@gmail.com</a> |
  <a href="https://pablodevrel.com"><span class="iconify" data-icon="flat-color-icons:globe"></span> pablodevrel.com</a>
</p>

Software developer with 10+ years of software engineering experience. I help customers adopt APIs and technical products through discovery, integration support, documentation, training, and technical content.

## Work Experience

**Software Engineer**
  ~ N-SIDE
  ~ 2021 - 2026

*API platform*
- **Customer discovery:** Worked directly with customers and their technical users to learn what they needed to send to and pull from the platform, and how they were doing it by hand in the UI.
- **API design and implementation:** Designed and built around 50 endpoints for those integrations, and documented them with OpenAPI specs.
- **Adoption and support:** Guided customers through integration with screencasts and hands-on help, and responded to technical questions and feature requests.
- **Documentation and training:** Wrote the external API docs, produced video tutorials, and trained consultants and customers. Repetitive "how do I do this" and "this is not working" questions dropped by about 80% over six months.
- **Result:** Turned one client's proof of concept into an API adopted by 11 accounts: 5 at launch and 6 more after it could support different customers' needs.

*Supply App*
- **Product:** The SaaS pharma companies use to plan and manage the drug supply for their clinical trials.
- **Full-stack development:** Built and maintained the SaaS pharma companies use to plan and manage the drug supply for their clinical trials: demand, stock, shipments and expiry. Scala on the backend, Scala.js in the browser.
- **Deployment:** Ran the application on AWS and set up automated builds and releases with GitLab CI and Argo.

**Software Engineer**
  ~ Noesis Solutions
  ~ 2017 - 2021

*id8, cloud-native platform for engineering simulation*
- **Product:** id8 is Noesis' web platform for engineering simulation. Engineers connect the simulation software they already use, automate long chains of runs, and compare design variants in dashboards instead of setting each run up by hand. I worked on the team that moved these workflows from desktop tools to the browser.
- **Data visualization:** Built complex dashboards almost from scratch with Java Web Toolkit (JWt), so engineers could explore and compare result sets with hundreds of thousands of data points.
- **Knowledge sharing:** Wrote internal documentation on data sources, database extraction logic and charting mechanics, which onboarded other developers and sped up later dashboard work.

**Software Engineer (Research & Development)**
  ~ Universidad de Granada (DECSAI)
  ~ 2015 - 2017

- Joined the Department of Computer Science and Artificial Intelligence and developed a fuzzy model to enhance user profiles in microblogging sites using deep relations.

## 🤖 AI Experience

*AI chat-to-SQL assistant (N-SIDE)*
- **Origin:** Consultants kept asking developers for data extracts from a legacy database, and each request meant writing SQL by hand and exporting the result to Excel.
- **What I built:** Proposed, designed and built an internal assistant where a consultant describes the extraction in plain language and gets the SQL, the result and an Excel download. It runs read-only against a non-production copy, and the consultant checks the result before it reaches a client.
- **How it works:** Vanna.ai and Python, with retrieval over the database schemas, plain-language documentation of the legacy model, and question-to-SQL pairs from requests we had already delivered. The LLM is a swappable connector: API, Amazon Bedrock for data residency, or self-hosted open weights.
- **Evaluation and result:** Set the success criteria before building (8 of 10 typical consultant questions answered correctly) and measured against them. Developer work on extraction requests dropped by about 90%; the hard cases went from writing SQL from scratch to reviewing one generated query.

*API docs agent (N-SIDE)*
- Built an agent that reads the API code, compares it with the external documentation, and reports drift: missing endpoints, deprecated query parameters, undocumented payload options, broken examples. It proposes the fixes as pull requests, and a human reviews and merges.

*My development workflow*
- **Agentic coding:** Work in OpenCode & Codex every day, with custom skills for repeated workflows, AGENTS.md files that give the agent repo-specific rules, and subagents for parallel research.
- **MCP:** Connect MCP servers for GitHub, browser automation, Postman and model benchmarks to the same setup.
- **Content production:** Uses AI for research, fact-checking, screen capture and video editing.


\newpage

## Education

**Universidad de Granada**
  ~ Granada, Spain

B.Eng. in Computer Engineering
  ~ 2010 - 2015
- **Final-year project:** Developed a complete real-time bus tracking system, including hybrid mobile applications for Android and iOS and supporting backend infrastructure.

## Personal Projects: [pablodevrel.com](https://pablodevrel.com)

[~P1]: **Your API needs a ❤️ Best Friend Forever ❤️** *Technical video*
    - Explained the difference between an API gateway and a BFF, and where product logic belongs. [🎥 Video](https://www.youtube.com/watch?v=d8GkpmMJqsI)

[~P2]: **Tabnas: How to define a grammar** *Technical writing*
    - Wrote an executable ABNF grammar for the Abaqus/CalculiX `.inp` format, with validation and JSON export. [<span class="iconify" data-icon="ph:dev-to-logo-fill"></span> dev.to](https://dev.to/pablodevrel/tabnas-how-to-define-a-grammar-243i)

[~P3]: **Amelu: Vercel doesn't have built-in email?** *Video and article*
    - Step-by-step guide to professional email for a Vercel-hosted domain using Amelu's free tier. [<span class="iconify" data-icon="logos:linkedin"></span> Short](https://www.linkedin.com/posts/pablo-antonio-rodriguez-rubio_vercel-email-devrel-ugcPost-7496207571498905600-7t-N/) | [<span class="iconify" data-icon="ph:dev-to-logo-fill"></span> dev.to](https://dev.to/pablodevrel/so-vercel-doesnt-have-built-in-email-2dpd)

[~P4]: **PearNote: real-time sync without a backend** *Demo*
    - Built a collaborative sticky notes app where two phones sync peer-to-peer through [Holepunch](https://holepunch.to/). [🎥 Video](https://www.youtube.com/watch?v=B8783WSrCjI) | [GitHub](https://github.com/pablorotten/PearNote)

[~P5]: **Pridianum: WWII interactive map** *Video demo*
    - Made a video demo telling a story through an interactive WWII map. [🌐 Website](https://pridianum.xyz/) | [<span class="iconify" data-icon="skill-icons:instagram"></span> Reel](https://www.instagram.com/reel/DZN5QjpuKfZ/)

[~P6]: **Beyond the Bytecode: OWASP UnCrackable L1** *Technical video*
    - Step-by-step guide to bypassing root detection and decrypting AES-256 secrets in Android apps. [🎥 Video](https://www.youtube.com/watch?v=mUKR67VA0Lg) | [GitHub](https://github.com/pablorotten/GuardSquare-devrel-project)

[~P7]: **Movie Kombat** *Full-stack app & Promo video*
    - Movie bracket app in React and TypeScript, using the TMDB API for search and streaming availability. [GitHub](https://github.com/pablorotten/movie-kombat) | [Live app](https://moviekombat.app/) | [🎥 Video](https://youtube.com/shorts/OPYjPb3ffrs?feature=share)

[~P8]: **Technical documentation** *Learning resources*
    - React, Scala and Hibernate guides published on GitHub. [React](https://github.com/pablorotten/vite-react-tailwind) | [Scala](https://github.com/pablorotten/rock-the-jvm-scala-beginners) | [Hibernate](https://github.com/pablorotten/hibernate-course)

## Skills

**Technical Stack:** 
<span class="iconify" data-icon="logos:scala"></span> Scala
<span class="iconify" data-icon="devicon:akka"></span> Akka
<span class="iconify" data-icon="logos:java"></span> Java
<span class="iconify" data-icon="vscode-icons:file-type-js-official"></span> JavaScript / TypeScript
<span class="iconify" data-icon="logos:react"></span> React
<span class="iconify" data-icon="logos:aws"></span> AWS
<span class="iconify" data-icon="logos:gitlab"></span> CI/CD

**AI workflow:** 
<span class="iconify" data-icon="simple-icons:openai"></span> ChatGPT & Codex
<span class="iconify" data-icon="lucide:terminal"></span> OpenCode
<span class="iconify" data-icon="lucide:bot"></span> Agentic development
<span class="iconify" data-icon="simple-icons:modelcontextprotocol"></span> MCP

**Content & Creative:** 
<span class="iconify" data-icon="hugeicons:capcut-rectangle"></span> CapCut
<span class="iconify" data-icon="simple-icons:obsstudio"></span> OBS Studio
<span class="iconify" data-icon="thesvg-color:remotion"></span> Remotion
<span class="iconify" data-icon="simple-icons:affinity"></span> Affinity

**Languages:** 
<span class="iconify" data-icon="openmoji:flag-spain"></span> Spanish (Native)
<span class="iconify" data-icon="openmoji:flag-united-kingdom"></span> English (Full Professional)
<span class="iconify" data-icon="openmoji:flag-france"></span> French (Professional)
<span class="iconify" data-icon="openmoji:flag-netherlands"></span> Dutch (Elementary)
