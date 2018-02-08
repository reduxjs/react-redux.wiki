The deployment process is currently a mixture of automated and manual steps.

## Back up Staging/Production
* Click **build now** on the [Staging Jenkins job](https://jenkins.babylontech.co.uk/job/marketing_get_staging_db/)
* Click **build now** on the [Production Jenkins job](https://jenkins.babylontech.co.uk/job/marketing_get_staging_db/)

## Deploy git changes to an environment

**If you want to deploy template changes (changes made in git)**
1. Visit https://jenkins.babylontech.co.uk/job/marketing_git_pull/build?delay=0sec
2. Select a git branch to deploy e.g. **develop**
3. Select an environment to deploy e.g. **staging-marketing**

## Where will the site be deployed
* https://staging.babylonhealth.com
* https://www.babylonhealth.com

## Deploying to production?
1. Have you backed staging and production up?
2. Have you checked the versions of craft on both staging and production? They have to match.
3. Have you informed devop’s about the deploy?
4. You have to swap chatbot url on staging before pushing to prod
5. You have to swap domain url before pushing to prod
6. To deploy to production make sure you https://jenkins.babylontech.co.uk/job/marketing_deploy_staging_to_prod/
7. You have to swap chatbot url on staging back to qa env
8. You have to swap domain url back to staging
