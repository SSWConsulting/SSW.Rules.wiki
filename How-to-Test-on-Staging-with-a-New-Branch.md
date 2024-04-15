## Overview

Testing new changes in a staging environment before deploying to production is crucial for maintaining software quality. This guide provides step-by-step instructions on how to test on a staging server using a new branch within the SSW.Rules framework.

## Steps for Testing on Staging


### Step 1: Selecting a Branch

<img width="1457" alt="image" src="https://github.com/SSWConsulting/SSW.Rules/assets/57518417/00c6f2a7-7ca5-4b14-a477-21e3dd9db440">

**Figure: Click on "Run Pipeline"**

<img width="1449" alt="image" src="https://github.com/SSWConsulting/SSW.Rules/assets/57518417/245484ba-e871-484d-9d8d-37dacbf7a750">

**Figure: Change Branch to latest release (In this case is 119) or whatever code branch you want to test against**


### Step 2: Modify Pipeline Settings (optional)

<img width="1463" alt="image" src="https://github.com/SSWConsulting/SSW.Rules/assets/57518417/e4820138-8999-448a-955e-e9db2319eb22">

**Figure: Here you can change branch the content branch + disable caching**

NOTE: If you are testing a content issue. Disable `GATSBY_CACHE` by setting it to `FALSE` from `TRUE` and change the `CONTENT_BRANCH` to the content branch you wish to test