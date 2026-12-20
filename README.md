# Hi, I’m Purna

I’m a software engineer at **Finarb** in Kolkata. I work across the stack, from PostgreSQL queries and FastAPI endpoints to the React components that display the results.

Lately I’ve been using LangChain and LangGraph to build workflows that process data and generate dashboards.

## A detail from my code

If you select **Python** and **React** in a job search, should you see roles that mention either skill or only roles that require both?

In my [job listings API](https://github.com/purna-dev/Job-listing), a match on either skill is enough. The [search controller](https://github.com/purna-dev/Job-listing/blob/main/controller/jobs.js) splits the filter into a list and uses MongoDB’s `$in` operator. Switching to `$all` would narrow the results to jobs that list both.

## More projects

| Project | What to explore |
| --- | --- |
| [Fairbook](https://github.com/purna-dev/fairbook---one-stop-paper-trading-platform.) | A React and TypeScript market terminal. The [guide](https://github.com/purna-dev/fairbook---one-stop-paper-trading-platform./blob/main/docs/COMPLETE_GUIDE.md) walks through simulated trades and how the browser keeps track of a portfolio. |
| [Customer behaviour analysis](https://github.com/purna-dev/Customer_Behaviour_Analysis) | A [Python notebook](https://github.com/purna-dev/Customer_Behaviour_Analysis/blob/main/customer_behaviour.ipynb), SQL analysis and a Power BI dashboard for exploring shopping patterns. |
| [Institute LMS](https://github.com/purna-dev/lms_system-one-stop-slution-for-managing-you-institute) | A browser-based school management demo. The [service modules](https://github.com/purna-dev/lms_system-one-stop-slution-for-managing-you-institute/tree/main/src/services) separate attendance, scheduling and payments. |

[Connect with me on LinkedIn](https://www.linkedin.com/in/purna-chandra-saren-0376b0392/)
