## Overview
This wiki  will cover the high-level architecture for the [Contributary website project](https://www.contributary.community/), focusing on how the services are deployed and organized.

For information on the particular stacks used for developing the front and backend, see the [Onboarding Guide](Onboarding-Guide.md).

## Infrastructure
The Contributary website will be hosted in [Amazon Web Services](https://aws.amazon.com/) (AWS), utilizing a number of its most popular and practical services to manage the application's overall operations.

### AWS Services
* [Route 53](https://aws.amazon.com/route53/) - Managed Domain Name System (DNS) and hosted zone service, the main entry point into the production environment
* [CloudFront](https://aws.amazon.com/cloudfront/) - Content Delivery Network (CDN) service
* [Simple Storage Service (S3)](https://aws.amazon.com/s3/) - Object (file) storage for hosting the frontend (leveraging S3's [capabilities to act as a webhost](http://docs.aws.amazon.com/AmazonS3/latest/dev/WebsiteHosting.html)) and data fetched from external services 
* [API Gateway](https://aws.amazon.com/api-gateway/) - Service to manage "entry points" / endpoints to the backend APIs
* [Elastic Cloud Compute (EC2)](https://aws.amazon.com/ec2/) - Virtualized servers in the cloud that can scale as needed
* [Lambda](https://aws.amazon.com/lambda/) - "Functions" as a service, providing the capability to execute specific code only when needed, without having to provision a server

### Network Diagram
![Contributary Network Diagram](images/network-diagram.png)

### Development Environment
The development environment will comprise of two principal services, [GitHub](https://github.com/) and [CircleCI](https://circleci.com/).

#### GitHub
GitHub (the site you're on right now!) has many beneficial services in addition to code hosting that can be used for project management and facilitating collaboration and contributions.  Issue Tracker, Wiki, Release Notes and code reviews are just a few of the key features the Providence Geeks website will use.  More details will be available in each project's Contributing Guidelines.  For an overview of some of the GitHub features that will be used, check out this [deck](https://drive.google.com/file/d/0B1BL9JdkrgT8SkwwS1B5OUYwNU0/view?usp=sharing)!

#### CircleCI
Continuous Integration (CI) is the practice of continually building a project on each commit or merge into a specific branch (like _master_).  Best practice is to additionally have all code reviews (pull requests) be built using a CI server, that will checkout the PR's branch and run the project's build against it.

CircleCI is a managed CI service that aims to make setting up CI easy.  Projects will use a [YAML](https://en.wikipedia.org/wiki/YAML) file to version control the build configuration including the build environment (Operating System, build runtime, installing dependencies) and the build steps to execute (linting, packaging, unit testing, etc).

CircleCI will also be used to deploy code into S3 and EC2 for continuous delivery.  For more information on this, see the [Release Management](/Release-Management.md) documentation.

### Production Environment
Referencing the above network diagram, this is the general flow of data starting from the top
1.  User loads the website URL [https://www.contributary.community](https://www.contributary.community)
1.  DNS will route the request to Route 53
1.  Route 53 will forward the request to CloudFront (prod distribution)
1.  CloudFront will route requests one of two ways:
** Requests for static assets will route to a bucket (_www.pvdgeeks.org_) in S3 hosting the static assets deployed from CircleCI
** Requests to _api/*_ will be routed to API Gateway _production_ staging.

#### S3 will be responsible for:
1.  Hosting the frontend web application's built / bundled static assets (HTML, CSS, JS, etc), acting as the origin server for CloudFront
1.  Hosting data pulled out of external services (stored as `.json` files)

#### API Gateway will be responsible for:
1.  Routing specific API Requests to the appropriate micro service based on a domain responsibility, e.g. _/api/events_

API Gateway is setup with two stages, one as a stage environment, and one for the production environment.  In this way, new endpoints can be tested in stage before they are made public in production.

#### EC2 will be responsible for:
1.  Serving as a reverse proxy to the GitHub API, available as _/api/github/_

> It might make sense to front this by a memcache server

#### Lambda will be responsible for two things:
1. Executing on a [cron](https://en.wikipedia.org/wiki/Cron) to fetch latest topology data from the repository dedicated repository in GitHub and put it in S3
1. Acting as an endpoint (_/api/topology_) for API Gateway to return data put into S3

### Staging Environment
Staging will essentially be a second UI / frontend environment running on top of the same production infrastucture and services.  Referencing the network diagram:
1.  User loads the website domain URL [https://stage.contributary.community](https://stage.contributary.community)
1.  DNS will route the request to Route 53
1.  Route 53 will forward the request to CloudFront (stage distribution)
1.  CloudFront will route requests one of two ways:
** Requests for static assets will route to a bucket (_stage.contributary.community_) in S3 hosting the static assets deployed from CircleCI
** Requests to _api/*_ will be routed to API Gateway _stage_ staging.

## Frontend Webapp
The frontend webapp will be a simple static site intended to interact with backend APIs to get data to populate components with data to drive the user search expoerience.  For more information of the actual features of the frontend webapp, please see the [Application Design](https://github.com/ProvidenceGeeks/website-docs/wiki/Application-Design)

* Language: JavaScript (ES2015+)
* Library / Framework: [Create Evergreen App](https://github.com/ProjectEvergreen/create-evergreen-app)
* Build Tool: [webpack](webpack.js.org)

## Backend API(s) / Lmabda
The backend API(s) will be responsible for managing access to data needed for client browsers and devices, using a RESTful URL scheme.  The intent is for clients to interact with these APIs only, instead of having to access external data sources directly.  For more information on the APIs available and how they work and how to use them, please see the [API Design](API-Design.md) docs.

* Language: JavaScript
* Library / Framework: [Express](https://expressjs.com/) 
* Build Tool: [Docker](https://www.docker.com/)

### External Services
External services will be responsible for being the primary data sources for the services managed by API Gateway.

#### GitHub (website / topology repo)
To start, the data topology (language / project selection) will live as a JSON object in GitHub at this [repo](https://github.com/ContributaryCommunity/topology).  It will periodically get pulled into S3 so that it can be consumed by the frontend via API Gateway -> Lambda.

#### GitHub (API)
The [GitHub API](https://developer.github.com/v3/) will be used to facilitate searching of repositories and issues in real time for users.  The frontend won't interact with the API directly, it will be reverse proxied through a NodeJS server that will contain the needed credentials and business logic for commuincating with the GitHub API.