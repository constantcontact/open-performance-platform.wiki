
## URL Report Routing
To create reports from a URL, use the following syntax:

    # The hash in the URL starts the reporting syntax
    || will separate reports
    | will separate report parameters
    : will separate a report parameter's key value pair
 
### Examples:
Loading a simple report by id:

    http://opp.mycompany.com/dev/#717

Loading a report with a name and an id:

    http://opp.mycompany.com/dev/#id:717|name:Craig's Report

Loading a grouped report by regex and with a name:

    http://opp.mycompany.com/dev/#name:MyApp's Report|group:test_name=Regression.*&test_sub_name=visitor

_tip: anything after "group:" becomes regex criteria for the test.  You can add additional fields to perform a regex on by adding an &.  The UI has a group report builder that will enable you to add as many fields as you want to build a unique group report._

Loading multiple reports:

    http://opp.mycompany.com/dev/#717||id:710|name:Craig's Report||name:MyApp's Report|group:test_name=Regression.*
The above URL will open 3 tabs with different reports 

## SLAs

SLAs (Service Level Agreements) are highly configurable.  
You can set SLAs on the following:
Min, max, avg, percentiles, calls count, throughput, and more…
You can also set thresholds like:
Margin of Error
Standard Deviation - automatic detection for test validity
 
Continuous Integration process

The continuous integration process is fairly simple.  Below is the flow for calling a test composition in Soasta CloudTest.

 
There is a job builder in Jenkins that makes a call to CouchDB which stores the JSON data for all the jobs.

Once the jobs are built, they will be located here:
https://p2-qajenkins101.ad.prodcc.net/jenkins/view/%20CachedViews/view/Performance/view/Performance%20Load%20Tests/
 

 
Each job has a ton of configuration.  Below is a sample CloudTest job in Jenkins.

 
 
Cloud Test Configurations
Test Name
Vuser Count
Run Duration
Environment
Ramp Vuser Start
Ramp Vuser End
Ramp Vuser Delay
Test Metadata
Test Sub Name
App Under Test
App Version
Test Description
Comments
Test Tool
Test Tool Version
Road Runner Configurations
Test Data Type
SLA Group Id
