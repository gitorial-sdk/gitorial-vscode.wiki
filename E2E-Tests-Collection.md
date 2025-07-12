A collection of all the e2e (easy to forget) tests which need to be performed before each release
(unfortunately right now manually)

### Overwrite State on Clone
1. Clone Repo
2. Move a few steps forth
3. Delete repo
4. Clone it again

**Expectation**
Should again start from step 1

### Un-Toggle Solution
1. Show Solution
2. Move on step

**Expectation**
Should automatically hide the solution

### Clone
Clone and prompt for auto open

### Save State
1. Open Tutorial (at step x)
2. Move forward to step x+1
3. Close Tutorial
4. Open Tutorial

**Expectation**
Should be at step x+1

### Webview Restoration
1. Open Tutorial
2. Close Webview
3. Click to open Tutorial again locally

**Expectation**
Should restore Webview