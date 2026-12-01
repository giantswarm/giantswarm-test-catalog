[![CircleCI](https://dl.circleci.com/status-badge/img/gh/giantswarm/swarmshop/tree/main.svg?style=svg)](https://dl.circleci.com/status-badge/redirect/gh/giantswarm/swarmshop/tree/main)

# SwarmShop

A demo web shop for Giant Swarm swag, used to show coding agents on the Agent Platform: ask an agent for a change, it opens and merges a pull request, and the release pipeline rolls it out to <https://swarmshop.gazelle.awsprod.gigantic.io>.

Nothing is charged, nothing is shipped.

Run it locally:

```sh
python3 -m http.server -d site 8080
```

Notes for agents and contributors: [AGENTS.md](AGENTS.md).
