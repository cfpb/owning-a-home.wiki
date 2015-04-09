Job Name | Purpose | Run Frequency | Current Owners/ Documenter
---|---|---|---|---
OaH-build-bdd-security-tests |  Security testing for OaH | Included in OaH-dev-frontend-build-flow | OAH devs / @sgorobet
OaH-build-API-bdd-security-tests | Security testing for Rate Checker API | Included in OaH-dev-frontend-build-flow | OAH devs /
OaH-build-insurance-bdd-security-tests | Security testing for Mortgage Insurance API | | OAH devs
OaH-build-load-tests | Load tests for OaH pages | Runs on nightly schedule at 3 AM | OAH devs / @vczosek 
OaH-build-pdf-load-tests | Load test for PDF generation (Closing Checklist and Closing Form)  | Runs on nightly schedule at 5 AM | OAH devs / @moka 
OaH-build.cf.gov-API-tests | Tests for Rate Checker API | Runs on nightly schedule at 10 PM | OAH devs / @farmanc
OaH-nightly-browser-test-setup | This job preps the virtual env for the browser tests, installs components from requirements.txt | This should only have to run once | OAH devs / @farmanc
OaH-build.cf.gov-browser-tests | Runs all browser tests except the one tagged as email_signup and prod_only | Runs on nightly schedule at 10 PM | OAH devs 
OaH-build.cf.gov-browser-tests-parameterized | runs tagged Behave browser tests manually for troubleshooting purposes on build server | Manually triggered | OAH devs
OaH-build.cf.gov-smoke-tests | runs Behave browser tests on build server, but only tests tagged smoke tests, and ignores production environment jobs | Included in OaH-dev-frontend-build-flow | OAH devs
OaH-build.cf.gov-unit-tests | Job retired | | @muchniki  
OaH-dev-backend-build-flow | | | | @sgorobet 
OaH-dev-backend-build-master | | | | @sgorobet 
OaH-dev-backend-deploy-master | | | | @sgorobet 
OaH-dev-frontend-build-flow | FLOW builds and deploys the front end jobs to build.consumerfinance.gov | polls for changes to the repo every 2 minutes | @davisd | @farmanc
OaH-dev-frontend-build-master | builds front end, running frontendbuild.sh and setting rate checker API urls | whenever OaH-dev-frontend-build-flow runs | @davisd | @farmanc
OaH-dev-frontend-deploy-master | copies code from the frontend-build-master /dist to build.concumserfinance.gov | OaH-dev-frontend-build-flow | @davisd | @farmanc 
OaH-dev-load-nightly-data | Job to run the script to grab daily rates data from S3 and load them to the database on build | Run Tuesday - Saturday at 7AM | @sgorobet  | @moka 
OaH-dev-load-nightly-data-scheduler | A scheduler to run OaH-dev-load-nightly-data, but why do we need to do this if OaH-dev-load-nightly-data is already scheduled to run on its own? @sgorobet ? | | @sgorobet | @moka  
OaH-build-frontend-build-master | obsolete | whenever OaH-dev-frontend-build-flow runs | @davisd | @farmanc 