<img src="./kolkata.svg" width="100%" alt="Purna Chandra Saren, software engineer. A yellow taxi crosses Howrah Bridge at dusk as a ferry passes below.">

<h2 align="center">Backend engineering · Distributed systems · Applied ML</h2>

I’m a software engineer at **Finarb**. I build APIs with Python, FastAPI and PostgreSQL, connect them to React interfaces, and use LangGraph for AI workflows.

## Selected projects

What happens when twenty people try to reserve the last three items? I built **LastUnit** to explore questions like this. Two parts of it now run independently as **OrderFlow** and **PredictOps**.

| Project | What to look for | Read the test |
| :--- | :--- | :--- |
| [**LastUnit**](https://github.com/purna-dev/lastunit) | [PostgreSQL row locks](https://github.com/purna-dev/lastunit/blob/66ee828e7d9b7516ddf0b9d139b59e9ed41d3691/flashreserve/api.py#L67-L104) keep concurrent buyers from reserving the same unit. A retry returns the original receipt. | [20 buyers, 3 units](https://github.com/purna-dev/lastunit/blob/66ee828e7d9b7516ddf0b9d139b59e9ed41d3691/tests/test_system.py#L37-L63) |
| [**OrderFlow**](https://github.com/purna-dev/orderflow) | A [checkout worker](https://github.com/purna-dev/orderflow/blob/47872b2d353b5d4a180e307452bce1f01b1ae0db/orderflow/saga.py#L110-L144) retries a simulated payment after a lost reply without charging the order twice. | [Lost reply and refund](https://github.com/purna-dev/orderflow/blob/47872b2d353b5d4a180e307452bce1f01b1ae0db/tests/test_orderflow.py#L54-L96) |
| [**PredictOps**](https://github.com/purna-dev/predictops) | A [model registry](https://github.com/purna-dev/predictops/blob/e1c9c3e6183878f7ec85e4948dea4b2d6d2b2ec0/predictops/model.py#L172-L246) reuses a delivery-delay model when a spreadsheet’s rows are rearranged. A stale preview blocks training after a rollback. | [Snapshot comparison](https://github.com/purna-dev/predictops/blob/e1c9c3e6183878f7ec85e4948dea4b2d6d2b2ec0/tests/test_predictops.py#L81-L130) |

[Walk through the six test scenarios on my portfolio →](https://purna-dev.github.io/#projects)

## Merged contributions

- [SQL Rewrite Scorecard #22](https://github.com/zuhalsicim/sql-rewrite-scorecard/pull/22) · Fixed a SQL rewrite check that could add an extra result when a nested query referenced a column from a left join.
- [amux #4](https://github.com/study8677/amux/pull/4) · Kept an unfinished log line from pushing a complete event out of the reader’s results.
- [Cloud Control Plane #12](https://github.com/arvenugopal/cloud-control-plane/pull/12) · Added an MCP tool that groups non-compliant resource IDs by owner and cloud in one query.

## Technologies I've worked with

<table width="100%">
  <tr>
    <td width="400" valign="top">
      <h4>Backend</h4>
      <p><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/python/python-original.svg" width="22" height="22" alt="" title="Python" align="absmiddle">&nbsp;Python&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/fastapi/fastapi-original.svg" width="22" height="22" alt="" title="FastAPI" align="absmiddle">&nbsp;FastAPI</p>
      <p><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/nodejs/nodejs-original.svg" width="22" height="22" alt="" title="Node.js" align="absmiddle">&nbsp;Node.js&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://cdn.simpleicons.org/express/64748B" width="22" height="22" alt="" title="Express" align="absmiddle">&nbsp;Express</p>
    </td>
    <td width="400" valign="top">
      <h4>Frontend</h4>
      <p><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/react/react-original.svg" width="22" height="22" alt="" title="React" align="absmiddle">&nbsp;React&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/typescript/typescript-original.svg" width="22" height="22" alt="" title="TypeScript" align="absmiddle">&nbsp;TypeScript</p>
      <p><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/javascript/javascript-original.svg" width="22" height="22" alt="" title="JavaScript" align="absmiddle">&nbsp;JavaScript</p>
    </td>
  </tr>
  <tr>
    <td width="400" valign="top">
      <h4>AI &amp; LLM Workflows</h4>
      <p><img src="https://cdn.simpleicons.org/langchain/5D8C88" width="22" height="22" alt="" title="LangChain" align="absmiddle">&nbsp;LangChain</p>
      <p><img src="https://cdn.simpleicons.org/langgraph/5D8C88" width="22" height="22" alt="" title="LangGraph" align="absmiddle">&nbsp;LangGraph</p>
    </td>
    <td width="400" valign="top">
      <h4>Databases</h4>
      <p><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/postgresql/postgresql-original.svg" width="22" height="22" alt="" title="PostgreSQL" align="absmiddle">&nbsp;PostgreSQL&nbsp;&nbsp;<code>SQL</code></p>
      <p><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/mongodb/mongodb-original.svg" width="22" height="22" alt="" title="MongoDB" align="absmiddle">&nbsp;MongoDB</p>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <h4>Development Tools</h4>
      <p><img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.17.0/icons/git/git-original.svg" width="22" height="22" alt="" title="Git" align="absmiddle">&nbsp;Git&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://cdn.simpleicons.org/github/64748B" width="22" height="22" alt="" title="GitHub" align="absmiddle">&nbsp;GitHub</p>
    </td>
  </tr>
</table>

<p align="center">
  <a href="https://purna-dev.github.io/">Portfolio</a>
  &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/purna-chandra-saren-0376b0392/">LinkedIn</a>
  &nbsp; · &nbsp;
  <a href="https://github.com/purna-dev?tab=repositories">All repositories</a>
</p>
