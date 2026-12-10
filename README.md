## Hi, I'm Bruno

I'm a software developer and systems engineer from Santa Fe, Argentina. I lead a development team at Flowing Code and work mostly with Java, Spring Boot and Vaadin on business systems, and lately on features that use language models.

<p>
  <a href="mailto:brunoagretti@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" height="28" align="absmiddle" alt="Email"></a> <a href="mailto:brunoagretti@gmail.com">brunoagretti@gmail.com</a>
  &nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/brunoagretti"><img src="https://skillicons.dev/icons?i=linkedin" height="28" align="absmiddle" alt="LinkedIn"></a> <a href="https://www.linkedin.com/in/brunoagretti">LinkedIn</a>
</p>

Most of that work lives in private client repositories, so the cards below describe it in general terms.

### What I work on

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>ERP modernization</h4>
      <p>Legacy Struts screens move to Vaadin one program at a time while both keep running. I built the base classes of the new UI (layout, generic CRUD, grids, report views), now behind about 150 screens, and the bridge that lets old and new screens open each other and exchange data.</p>
      <p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/Vaadin-00B4F0?style=flat-square&logo=vaadin&logoColor=white" alt="Vaadin"> <img src="https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="Hibernate"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"></p>
      <sub>My part: base UI classes and the Struts-Vaadin bridge · Private client project</sub>
    </td>
    <td width="50%" valign="top">
      <h4>Reporting engine</h4>
      <p>A generic engine for the same ERP. Users choose and configure columns, add calculated ones such as running totals or variations, and switch between grid, control-break, calendar, dashboard and pivot views, with drill-down.</p>
      <p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Vaadin-00B4F0?style=flat-square&logo=vaadin&logoColor=white" alt="Vaadin"> <img src="https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="Hibernate"></p>
      <sub>My part: core engine, calculated columns and views · Private client project</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Data migrations</h4>
      <p>Importers that run as a simulation first, report progress and can roll back a whole run. They move data from the legacy system; the accounting migrator was checked against it on 227 entries and 19 error cases.</p>
      <p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring"> <img src="https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white" alt="Hibernate"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"></p>
      <sub>My part: the importer base and the migrators built on it, the recent ones with coding agents · Private client project</sub>
    </td>
    <td width="50%" valign="top">
      <h4>Production troubleshooting</h4>
      <p>Out-of-memory crashes traced with heap dumps, race conditions in shared services and slow screens profiled with VisualVM. In one memory case, peak retained memory went from almost 4 GB to about 1 GB in a local measurement.</p>
      <p><img src="https://img.shields.io/badge/JVM-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="JVM"> <img src="https://img.shields.io/badge/VisualVM-555555?style=flat-square" alt="VisualVM"> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL"> <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright"></p>
      <sub>My part: diagnosis and fixes · Private client projects</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>AI features in business apps</h4>
      <p>LLM assistants for Vaadin apps with RAG over pgvector, an assistant inside an ERP that answers through MCP with each user's permissions, and an LLM-as-a-judge module that scores AI ticket analyses against how each ticket was actually solved.</p>
      <p><img src="https://img.shields.io/badge/LangChain4j-1C3C3C?style=flat-square" alt="LangChain4j"> <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector"> <img src="https://img.shields.io/badge/Ollama-555555?style=flat-square&logo=ollama&logoColor=white" alt="Ollama"> <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square" alt="OpenAI API"> <img src="https://img.shields.io/badge/MCP-555555?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"></p>
      <sub>My part: RAG and prompt fixes, an MCP proof of concept with the team, the evaluation module end to end</sub>
    </td>
    <td width="50%" valign="top">
      <h4>Reusable modules</h4>
      <p>Spring Boot and Vaadin modules that plug into business apps: security, users and permissions, AI chat and more. I coordinate their releases, with an automated API compatibility check.</p>
      <p><img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java"> <img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white" alt="Spring Boot"> <img src="https://img.shields.io/badge/Vaadin-00B4F0?style=flat-square&logo=vaadin&logoColor=white" alt="Vaadin"> <img src="https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven"> <img src="https://img.shields.io/badge/japicmp-555555?style=flat-square" alt="japicmp"></p>
      <sub>My part: security base, host app, releases · <a href="https://github.com/AppJars">AppJars</a></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>Leading a team</h4>
      <p>Planning and estimation, client communication, code review and onboarding. I set up the onboarding for the ERP project and took six developers through it; it ends when they can build a CRUD screen on their own.</p>
      <sub>Development Team Lead at Flowing Code since 2023</sub>
    </td>
    <td width="50%" valign="top">
      <h4>Working with coding agents</h4>
      <p>I write the spec and the test plan first, then implement with Claude Code or Codex and review the result. I also build internal skills and plugins for releases, documentation and demo checks.</p>
      <p><img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code"> <img src="https://img.shields.io/badge/Codex-555555?style=flat-square" alt="Codex"> <img src="https://img.shields.io/badge/MCP-555555?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP"></p>
      <sub>Daily work and team tooling</sub>
    </td>
  </tr>
</table>

### Stack

<table>
  <tr>
    <td><b>Backend</b></td>
    <td><img align="absmiddle" src="https://skillicons.dev/icons?i=java,spring,hibernate,maven" alt="Java, Spring, Hibernate, Maven"> <code>Vaadin</code></td>
  </tr>
  <tr>
    <td><b>Data</b></td>
    <td><img align="absmiddle" src="https://skillicons.dev/icons?i=postgres,mysql" alt="PostgreSQL, MySQL"> <code>pgvector</code></td>
  </tr>
  <tr>
    <td><b>AI</b></td>
    <td><code>LangChain4j</code> <code>Ollama</code> <code>OpenAI API</code> <code>MCP</code> <code>Claude Code</code> <code>Codex</code></td>
  </tr>
  <tr>
    <td><b>Delivery</b></td>
    <td><img align="absmiddle" src="https://skillicons.dev/icons?i=docker,githubactions,nginx,linux" alt="Docker, GitHub Actions, Nginx, Linux"> <code>JUnit</code> <code>Playwright</code></td>
  </tr>
</table>
