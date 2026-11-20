# Summary

ACM AI's signature competition events require a lot of infrastructure. We have a Kaggle-style leaderboard and a portal where participants sign up and submit their model/code/predictions. Please refer to the documentation on this wiki for how we have our infrastructure set up!

Importantly, this is separate from any competition team work, like the eval server and any other software needed to run the comp. When developing for the competition, make sure you work with our existing API and website!

```mermaid
flowchart TB
    subgraph ours [Ours]
        site[Site<br/>ai.acmucsd.com] --> api[API<br/>api.ai.acmucsd.com]
        api --> db[(MongoDB)]
        api --> s3[(S3<br/>submission files)]
    end
    subgraph comp [Comp team's]
        eval[Eval server]
    end
    api -->|scores submissions| eval
```

See:
 - [Competitions Portal](https://github.com/acmucsd/acm-ai-site/wiki/Competitions-Portal)
 - [Connecting an Eval Server](https://github.com/acmucsd/acm-ai-site/wiki/Connecting-an-Eval-Server)
 - [Adding a Competition](https://github.com/acmucsd/acm-ai-site/wiki/Adding-a-Competition)
 - [Running a Competition](https://github.com/acmucsd/acm-ai-site/wiki/Running-a-Competition)
