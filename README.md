<img src="./kolkata.svg" width="100%" alt="Purna Chandra Saren, software engineer in Kolkata. A yellow taxi crosses Howrah Bridge at dusk as a ferry passes below.">

<p align="center">
  <samp>
    <a href="https://www.linkedin.com/in/purna-chandra-saren-0376b0392/">LinkedIn</a> &nbsp; / &nbsp;
    <a href="https://github.com/purna-dev?tab=repositories">All repositories</a> &nbsp; / &nbsp;
    <a href="https://github.com/purna-dev/purna-dev/blob/main/kolkata.svg?plain=1">How the header works</a>
  </samp>
</p>

My work at **Finarb** often starts with a PostgreSQL query and ends with a chart in React. In between, I build APIs in Python with FastAPI.

Lately I’ve been using LangChain and LangGraph to automate data processing and dashboard generation.

### Inside the code

**[Job listings API](https://github.com/purna-dev/Job-listing)** &nbsp; `Node.js` `Express` `MongoDB`  
A job board backend for posting openings and finding them by title and skill.

<details>
<summary>If I select Python and React, does a job need both skills?</summary>

A job that lists either skill will appear. The [search controller](https://github.com/purna-dev/Job-listing/blob/main/controller/jobs.js) splits the comma-separated filter into a list and passes it to MongoDB.

```js
skills: { $in: skillsArr }
```

Changing `$in` to `$all` would make the same search return only jobs that list both skills.

</details>

**[Fairbook](https://github.com/purna-dev/fairbook---one-stop-paper-trading-platform.)** &nbsp; `React` `TypeScript` `Zustand`  
A browser-based market terminal for following prices, building a watchlist and practising trades with virtual money.

<details>
<summary>What changes when I switch from dollars to rupees?</summary>

The paper trading ledger stays in USD. The [useMoney hook](https://github.com/purna-dev/fairbook---one-stop-paper-trading-platform./blob/main/src/hooks/useMoney.ts) reads the currency preference and exchange rate, then formats each value for display. Switching back leaves every simulated trade intact.

[Read the currency notes](https://github.com/purna-dev/fairbook---one-stop-paper-trading-platform./blob/main/docs/COMPLETE_GUIDE.md#8-how-money--currency-work)

</details>

### More projects

- [Customer behaviour analysis](https://github.com/purna-dev/Customer_Behaviour_Analysis) · Exploring shopping patterns with [Python](https://github.com/purna-dev/Customer_Behaviour_Analysis/blob/main/customer_behaviour.ipynb), SQL and Power BI.
- [Institute LMS](https://github.com/purna-dev/lms_system-one-stop-slution-for-managing-you-institute) · A school management demo with separate [services](https://github.com/purna-dev/lms_system-one-stop-slution-for-managing-you-institute/tree/main/src/services) for attendance, scheduling and payments.
