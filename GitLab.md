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