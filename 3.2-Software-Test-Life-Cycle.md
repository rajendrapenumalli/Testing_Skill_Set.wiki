### The 6 key phases of the STLC:
* **Requirements phase**
* **Test Planning phase**
* **Test case design and development phase**
  * Test Data 
  * Functional Test Cases
  * System Test Cases
* **Test Environment set up phase**
* Smote/Sanity Test
* If Smoke or sanity Passes then Proceed to Next phase
  else
  Reject the build
* **Test Execution phase**
  * Based on Entry criteria defined in Test Plan
* **Closure phase**
  * Based on Exit criteria defined in Test Plan

All the above phrases for a very first build

Later builds process will be a little different:
* if Build-2(nth build) with only bug fixes then
    * Smoke Test
    * If Smoke or sanity Passes 
       * Then proceed for retesting of previously reported bugs then
       * Then regression around the Bug fixes
    * Else Reject the Build and stop Test execution
* if Build-2(nth build) with some additional features and  bug fixes then
    * Update the Test Suite with New test cases for additional features added in Build-2
    * Smoke Test
    * If Smoke or sanity Passes 
       * Then proceed for retesting of previously reported bugs then
       * Then regression around the Bug fixes
       * Full testing on new features
    * else if  Smoke or sanity Fails,Reject the Build and stop Test execution
 
 
 


