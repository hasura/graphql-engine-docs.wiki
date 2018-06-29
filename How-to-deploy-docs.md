**To deploy docs**

* Merge and push your changes to a branch called **release-x** or **stg-release-x** where **x** is the platform version for which docs are to be deployed (eg: **release-1.0**). 

   All the **release-x** branches will be deployed together on production and all **stg-release-x** branches will be deployed together on staging.
* Clone https://github.com/hasura/hasura.io & go to `hasura.io/docs-graphql`.
* Update the timestamp value inside:
  * For Staging: `Dockerfile`
  * For Production: `Dockerfile_prod`
* Commit and push the above change.
* (_One time thing_) Add a remote to deploy to by:
  * For Staging: `git remote add hasura-stg-docs-graphql ssh://hasura@docs-graphql.hasura-stg.hasura-app.io/~/git/docs-graphql/`
  * For Production: `git remote add hasura-prod-docs-graphql ssh://hasura@docs-graphql.hasura.io/~/git/docs-graphql/`
* (_One time thing_) Get your public key added to hasura-stg or hasura-prod cluster to allow pushing
* Deploy all **release-x** / **stg-release-x** type branches by: 
  * For Staging: `git push hasura-stg-docs-graphql master` (**Note:** Force push using `-f` might be needed)
  * For Production: `git push hasura-prod-docs-graphql master` (**Note:** Force push using `-f` is **not** ok)
  * Note: during the docs build step, look for Warnings (like broken internal links) and fix them if needed.  
