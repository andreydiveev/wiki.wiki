Install GitLab CE (Omnibus):
```sh
# Deps
apt-get update
apt-get install -y curl openssh-server ca-certificates tzdata perl
apt install -y postfix

# Add repo
curl -fsSL https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh | bash

# Install
EXTERNAL_URL="https://gitlab.example.com" apt-get install gitlab-ce
```

Package Registry (.gitlab-ci.yml):
```yml
stages:
  - deploy

deploy:
  stage: deploy
  when: manual
  tags:
    - dev
  script:
    - echo $CI_JOB_TOKEN
    - echo $CI_COMMIT_TAG
    - echo $CI_API_V4_URL
    - echo $CI_PROJECT_ID
    - 'curl --header "Job-Token: $CI_JOB_TOKEN" --data tag=$CI_COMMIT_TAG "${CI_API_V4_URL}/projects/$CI_PROJECT_ID/packages/composer"'

```