# hugolify-theme-jobs-statutes

The status of a job offer (lawyer, partner, counsel…), picked among the statuses of the team: the `jobs_statutes` taxonomy, its pages under `/jobs/statutes/`, and a filter on the jobs page. The job page tells Google for Jobs about it (`occupationalCategory`).

## Install

Edit `config/_default/module.yaml` to install the `hugolify-theme-jobs-statutes` module:

```yml
imports:
  - path: github.com/hugolify/hugolify-theme-jobs-statutes/v2
  - path: github.com/hugolify/hugolify-theme-jobs/v2 # required
  - path: github.com/hugolify/hugolify-theme-persons-statutes/v2 # required
  - path: github.com/hugolify/hugolify-theme/v2 # required
```

## Documentation

https://www.hugolify.io/docs/

## Licensing

Hugolify is free for personal or commercial projects (MIT license)
