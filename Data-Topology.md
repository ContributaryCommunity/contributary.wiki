Conributary is based on a custom [topology](https://github.com/ContributaryCommunity/topology) (JSON object) created to help the UI stitch together repositories and issues for given GitHub projects.

Essentially, the topology is heirachical based on
```shell
- language: it all starts with a programming language

  - projects: array of projects (orgs, users) which is right now a static list

    - repostiories: array or repos, this can be a wildcard (`*`), which will be fetched from GitHub (or as a static list)
      
      - issues: array of issues from a repo, and not part of the topology here as issues will always be fetched from GitHub
```

Here a small example:
```json
{
  "language": {
    "javascript": {
      "label": "JavaScript",
      "projects": [{
        "name": "ProjectEvergreen",
        "type": "org",
        "repositories": ["*"]
      }, {
        "name": "thescientist13",
        "type": "user",
        "repositories": [{
          "name": "github-dashboard"
        }]
      }]
    },
    "php": {
      "label": "PHP",
      "projects": [{
        "name": "composer",
        "type": "org",
        "repositories": ["*"]
      }]
    },
    "etc": {
    }
  }
}
```