# Welcome to the Pipeline

```yaml
version: 0.2
phases:
  install:
    commands:
      - npm install -g @angular/cli
  pre_build:
    commands:
      - echo Installing source NPM dependencies...
      - npm install
  build:
    commands:
      - echo Build started on `date`
      - ng build --prod
  post_build:
    commands:
      - aws s3 sync dist s3://displayingdata
      - echo Build completed on `date`
artifacts:
  files:
    - '**/*'
  discard-paths: yes
  base-directory: 'dist'
```