# GitLab CI/CD Essentials
## 1. Pipeline structure

  `stages`                **Order**               Defines the sequence of
                                                  pipeline stages.

  `stage`                 **Assign**              Assigns a job to a stage.

  `default`               **Inherit**             Sets job configuration
                                                  inherited by jobs unless
                                                  overridden.

  `workflow`              **Control**             Controls whether a
                                                  pipeline is created.

  `spec`                  **Define**              Defines the specification
                                                  for a CI/CD component or
                                                  input-enabled
                                                  configuration.

  `inputs`                **Parameterize**        Declares configurable
                                                  inputs for a
                                                  component/configuration.

  `---`                   **Separate**            Separates the `spec`
                                                  header from the main
                                                  pipeline configuration.
  --------------------------------------------------------------------------

### Example: stages and default

``` yaml
stages:
  - build
  - test
  - deploy

default:
  image: alpine:latest
  tags:
    - docker-executor

build-job:
  stage: build
  script:
    - echo "Building"
```

### Example: inputs

``` yaml
spec:
  inputs:
    environment:
      default: staging
---
deploy-job:
  stage: deploy
  script:
    - echo "Deploying to $[[ inputs.environment ]]"
```

**Remember:** Inputs are interpolated into the configuration using
`$[[ inputs.name ]]`. CI/CD variables are generally environment
variables available to jobs at runtime.

------------------------------------------------------------------------

## 2. Jobs and commands

  `script`                **Execute**             Contains the main
                                                  commands executed by a
                                                  job.

  `before_script`         **Prepare**             Runs commands before
                                                  the job's `script`.

  `after_script`          **Cleanup**             Runs commands after the
                                                  main job script.

  `image`                 **Environment**         Selects the container
                                                  image used to run a
                                                  job.

  `services`              **Support**             Starts additional
                                                  service containers
                                                  needed by a job.

  `tags`                  **Select**              Selects runners that
                                                  have matching tags.

  `variables`             **Configure**           Defines CI/CD
                                                  variables.

  `timeout`               **Limit**               Sets the maximum time a
                                                  job can run.

  `retry`                 **Repeat**              Retries a job when it
                                                  fails under the
                                                  configured conditions.

  `allow_failure`         **Relax**               Allows a job to fail
                                                  without necessarily
                                                  failing the pipeline.

  `when`                  **Schedule**            Controls when a job is
                                                  run, such as on success
                                                  or manually.
  -----------------------------------------------------------------------

### Example: a basic job

``` yaml
test-job:
  stage: test
  image: python:3.12
  tags:
    - docker-executor
  before_script:
    - python --version
  script:
    - pip install -r requirements.txt
    - pytest
  after_script:
    - echo "Test job finished"
```

### Runner tags vs GitLab tags

``` yaml
tags:
  - docker-executor
```

This does **not** create a Docker executor. It asks GitLab to choose a
runner registered with the `docker-executor` tag. The runner's
`executor = "docker"` setting is configured separately in `config.toml`.

------------------------------------------------------------------------

## 3. Variables and expressions

  Global `variables`      **Share**               Makes variables available
                                                  to jobs by default.

  Job-level `variables`   **Override**            Defines or overrides
                                                  variables for one job.

  Predefined variables    **Provide**             GitLab supplies values
                                                  such as branch, commit,
                                                  and registry information.

  `$[[ inputs.x ]]`       **Interpolate**         Inserts a declared input
                                                  value into configuration.

  `$[[ matrix.X ]]`       **Match**               Refers to a matrix value
                                                  in supported matrix
                                                  expressions, such as
                                                  `needs:parallel:matrix`.

  `rules:if`              **Evaluate**            Evaluates an expression to
                                                  decide whether a job is
                                                  included or how it runs.
  --------------------------------------------------------------------------

### Example: global and job-level variables

``` yaml
variables:
  PROJECT_NAME: "sample-project"

build-job:
  stage: build
  variables:
    JOB_NAME: "compile"
  script:
    - echo "$JOB_NAME - $PROJECT_NAME"
```

### Useful predefined variables

```
$CI_COMMIT_BRANCH Branch name for a branch pipeline. 
$CI_COMMIT_REF_NAME Branch or tag name. 
$CI_COMMIT_REF_SLUG URL-safe branch/tag name. 
$CI_COMMIT_SHORT_SHA Short commit SHA. 
$CI_COMMIT_SHA Full commit SHA. 
$CI_PIPELINE_SOURCE What triggered the pipeline.
$CI_REGISTRY GitLab Container Registry address. 
$CI_REGISTRY_IMAGE Project's registry image path. 
$CI_REGISTRY_USER Registry username for the job. 
$CI_REGISTRY_PASSWORD Registry password/token for the job.
```
### Example: image tag from predefined variables

``` yaml
variables:
  IMAGE_TAG: "$CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG-$CI_COMMIT_SHORT_SHA"
```

------------------------------------------------------------------------

## 4. Artifacts and cache

  `artifacts`             **Preserve**            Saves job outputs so
                                                  they can be downloaded
                                                  or passed to later
                                                  jobs.

  `artifacts:paths`       **Collect**             Lists files/directories
                                                  to save.

  `artifacts:expire_in`   **Expire**              Sets how long artifacts
                                                  are retained.

  `artifacts:when`        **Condition**           Controls when artifacts
                                                  are uploaded
                                                  (`on_success`,
                                                  `on_failure`, or
                                                  `always`).

  `artifacts:name`        **Name**                Sets the artifact
                                                  archive name.

  `artifacts:exclude`     **Omit**                Excludes matching files
                                                  from artifact
                                                  collection.

  `cache`                 **Reuse**               Reuses files between
                                                  jobs/pipelines to speed
                                                  up work.

  `cache:paths`           **Store**               Lists paths to cache.

  `cache:key`             **Identify**            Defines the cache
                                                  identity.
  -----------------------------------------------------------------------

### Example: save a compiled JAR

``` yaml
java-compile:
  stage: build
  script:
    - mvn clean package
  artifacts:
    paths:
      - target/*.jar
    expire_in: 1 hour
```


## 5. Job execution dependencies
  `needs`                 **Schedule**            Defines job
                                                  dependencies and
                                                  enables DAG/early
                                                  execution.

  `needs:artifacts`       **Download**            Controls whether
                                                  artifacts are
                                                  downloaded from a
                                                  needed job.

  `dependencies`          **Filter**              Selects artifacts to
                                                  download from
                                                  earlier-stage jobs;
                                                  does not change stage
                                                  ordering.
  -----------------------------------------------------------------------

### Example: `needs`

``` yaml
test-job:
  stage: test
  needs:
    - job: build-job
      artifacts: true
  script:
    - ./run-tests.sh
```

The test job can start as soon as `build-job` completes, without waiting
for every job in the previous stage.

### Example: `dependencies`

``` yaml
test-job:
  stage: test
  dependencies:
    - build-job
  script:
    - ls target/
```

This selects artifacts from `build-job`. It does not allow the job to
bypass normal stage ordering.

**Important:** Do not combine `needs` and `dependencies` in the same
job. Use `needs` when you need DAG scheduling and can also control
artifact downloads with `needs:artifacts`.


## 6. Conditional execution: `rules`, `only`, and `except`
  `rules`                 **Decide**              Evaluates rules in
                                                  order to determine
                                                  whether/how a job runs.

  `rules:if`              **Compare**             Evaluates a condition
                                                  using variables and
                                                  supported expressions.

  `rules:changes`         **Detect**              Checks whether
                                                  specified files
                                                  changed.

  `rules:exists`          **Check**               Checks whether
                                                  specified files exist
                                                  in the repository.

  `only`                  **Include**             Legacy keyword that
                                                  limits where a job
                                                  runs.

  `except`                **Exclude**             Legacy keyword that
                                                  prevents a job from
                                                  running in specified
                                                  cases.
  -----------------------------------------------------------------------

### Example: run only on `main`

``` yaml
deploy-job:
  stage: deploy
  script:
    - echo "Deploying"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

### Example: run when a service changes

``` yaml
test-account:
  stage: test
  script:
    - echo "Testing account service"
  rules:
    - changes:
        - account-service/**/*
```

### Example: manual deployment

``` yaml
deploy-production:
  stage: deploy
  script:
    - echo "Deploying to production"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
      when: manual
```

**Remember:** - Rules are evaluated from top to bottom; the first
matching rule is used. - If no rule matches, the job is not added to the
pipeline. - `only` and `except` are legacy; prefer `rules`. - Avoid
mixing `rules` with `only`/`except` in the same job.


## 7. Parallel jobs and matrix

  `parallel`              **Replicate**           Runs multiple instances
                                                  of a job.

  `parallel:matrix`       **Expand**              Creates job instances for
                                                  combinations of variable
                                                  values.

  Matrix context          **Identify**            Represents the variable
                                                  values assigned to a
                                                  particular matrix job
                                                  instance.

  Matrix expressions      **Match**               Match corresponding
                                                  matrix instances in
                                                  supported
                                                  `needs:parallel:matrix`
                                                  configurations.


### Example: matrix builds

``` yaml
test:
  stage: test
  parallel:
    matrix:
      - PYTHON_VERSION: ["3.11", "3.12"]
        DATABASE: ["postgres", "mysql"]
  image: "python:$PYTHON_VERSION"
  script:
    - echo "Testing with Python $PYTHON_VERSION and $DATABASE"
```

This creates four job instances:

1.  Python 3.11 + PostgreSQL
2.  Python 3.11 + MySQL
3.  Python 3.12 + PostgreSQL
4.  Python 3.12 + MySQL

### Matrix expressions in `needs`

``` yaml
build:
  stage: build
  parallel:
    matrix:
      - SERVICE: ["account", "transaction"]

test:
  stage: test
  parallel:
    matrix:
      - SERVICE: ["account", "transaction"]
  needs:
    - job: build
      parallel:
        matrix:
          - SERVICE: ['$[[ matrix.SERVICE ]]']
  script:
    - echo "Testing $SERVICE"
```

This connects each test instance to the matching build instance.


## 8. Reusing configuration: `include` and `extends`

  `include`               **Import**              Imports CI
                                                  configuration from
                                                  another file, project,
                                                  URL, or template.

  `include:local`         **Local**               Includes a file from
                                                  the same repository.

  `include:project`       **External**            Includes a file from
                                                  another GitLab project.

  `include:remote`        **URL**                 Includes a
                                                  configuration file from
                                                  a remote URL.

  `include:template`      **Template**            Includes a
                                                  GitLab-provided CI
                                                  template.

  `extends`               **Inherit**             Reuses configuration
                                                  from another job, often
                                                  a hidden job.

### Example: include local files

``` yaml
include:
  - local: "ci/build.yml"
  - local: "ci/test.yml"
  - local: "ci/deploy.yml"

stages:
  - build
  - test
  - deploy
```

**Important:** Included jobs become part of the same pipeline. Their
execution order is determined by `stages`, `needs`, and other job
configuration---not by the order of the `include` entries.

### Example: extends

``` yaml
.base-job:
  image: alpine:latest
  before_script:
    - echo "Preparing"

test-job:
  extends: .base-job
  stage: test
  script:
    - echo "Testing"
```

**Difference:** `include` imports configuration files; `extends`
inherits job configuration.

## 9. Pipeline triggers and sources

  Push                    **Commit**              A push to a branch or
                                                  tag starts a pipeline.

  Merge request           **Review**              A merge request event
                                                  starts a pipeline.

  Web                     **Manual**              A user starts a
                                                  pipeline from the
                                                  GitLab UI.

  Schedule                **Timed**               A scheduled pipeline
                                                  runs at configured
                                                  times.

  API                     **Programmatic**        An API request creates
                                                  a pipeline.

  Trigger token           **External**            A trigger-token request
                                                  starts a pipeline.

  Parent-child            **Delegate**            A parent pipeline
                                                  starts a child
                                                  pipeline.

  Multi-project           **Coordinate**          One project triggers a
                                                  downstream pipeline in
                                                  another project.
  -----------------------------------------------------------------------

### Common `CI_PIPELINE_SOURCE` values

  Pipeline event             Value
  -------------------------- -----------------------
  Branch/tag push            `push`
  Merge request              `merge_request_event`
  GitLab UI                  `web`
  Schedule                   `schedule`
  Pipelines API              `api`
  Trigger token              `trigger`
  Multi-project downstream   `pipeline`
  Child pipeline             `parent_pipeline`

### Example: run only for merge requests

``` yaml
mr-check:
  stage: test
  script:
    - echo "Checking merge request"
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
```

### Example: trigger a child pipeline

``` yaml
child-pipeline:
  stage: test
  trigger:
    include:
      - local: child-pipeline.yml
```

### Example: trigger another project

``` yaml
downstream:
  stage: deploy
  trigger:
    project: my-group/deployment-project
    branch: main
```


## 11. Maven + Docker pipeline example

This combines the concepts above: stages, runner tags, job images,
artifacts, variables, services, and DinD.

``` yaml
stages:
  - build
  - package
  - deploy

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=.m2/repository"
  IMAGE_TAG: "$CI_REGISTRY_IMAGE:$CI_COMMIT_REF_SLUG-$CI_COMMIT_SHORT_SHA"

java-compile:
  stage: build
  tags:
    - docker-executor
  image: maven:3.9.9-eclipse-temurin-17
  script:
    - mvn clean package
  artifacts:
    paths:
      - target/*.jar
    expire_in: 1 hour

docker-build-image:
  stage: package
  tags:
    - docker-executor
  image: docker:27.5.1-cli
  services:
    - name: docker:27.5.1-dind
      alias: docker
  variables:
    DOCKER_HOST: "tcp://docker:2375"
    DOCKER_TLS_CERTDIR: ""
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
  script:
    - docker build -t "$IMAGE_TAG" .
    - docker push "$IMAGE_TAG"
```

The JAR is saved as an artifact by `java-compile` and downloaded by the
later-stage Docker job by default. The Dockerfile must copy that JAR
into the image.



## Official documentation

-   [GitLab CI/CD YAML syntax
    reference](https://docs.gitlab.com/ci/yaml/)
-   [GitLab CI/CD variables](https://docs.gitlab.com/ci/variables/)
-   [Job artifacts](https://docs.gitlab.com/ci/jobs/job_artifacts/)
-   [Job rules](https://docs.gitlab.com/ci/jobs/job_rules/)
-   [Needs and dependencies](https://docs.gitlab.com/ci/yaml/#needs)
-   [Parallel matrix
    jobs](https://docs.gitlab.com/ci/jobs/job_control/#parallelize-large-jobs)
-   [Matrix
    expressions](https://docs.gitlab.com/ci/yaml/matrix_expressions/)
-   [Pipeline triggers](https://docs.gitlab.com/ci/triggers/)
-   [Downstream
    pipelines](https://docs.gitlab.com/ci/pipelines/downstream_pipelines/)
-   [Docker-in-Docker](https://docs.gitlab.com/ci/docker/using_docker_build/)
