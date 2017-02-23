[TOC]

OPP Load is used for performance trending and analysis of load tests.  It was developed to be tool agnostic but currently has specific APIs that will import data from jMeter and Soasta CloudTest.  Using the API you can load data from any source you want.

**Built with the following in mind:**

* Load Testing Tool Agnostic
* Automated Trending and Analysis
* 100% API Driven
* CD Pipeline Ready
* Built-in Data Aggregation for Percentile Calculations
* Interactive Charts
* SLAs

![OPP Load Test Trend List](https://raw.githubusercontent.com/constantcontact/open-performance-platform/master/_wiki/images/opp-load-test-run-dashboard.png)

## Test Run List and Trending
When first loading OPP Load, you arrive at the searchable and filterable grid of all recent test runs.  By default, all Load Test runs are auto trended.  Auto trending allows you to see how each test run compares to the previous run of that specific test.  The auto trending uses configurable trend rules like only trending by similar load tests that match the test name, application, environment, and vuser count.  These trend rules can be changed in the API settings file. See API settings for more details.

![OPP Test Run Trending](https://raw.githubusercontent.com/constantcontact/open-performance-platform/master/_wiki/images/opp-load-test-trend.png)

Searching for a test:
To search for a test just enter some info about the test in the filter box and hit enter.

Viewing a report:
To view a detailed report, check the checkbox on the test row you want and click the View Report button.

## Load Test Details Report

![Load Test Details Report](https://raw.githubusercontent.com/constantcontact/open-performance-platform/master/_wiki/images/opp-load-test-report-whole.png)

The Load Test Details report consists of 5 sections.

1.  SLAs
2.  Load Test Run Info
3.  Load Test Transaction Summary
4.  Load Test Metrics vs Time charts
5.  Load Test Trending Charts (Current Run vs Previous Runs)

### 1. SLAs

![Load Test SLAs](https://raw.githubusercontent.com/constantcontact/open-performance-platform/master/_wiki/images/opp-load-test-slas.png)

SLAs are a critical part of load testing.  They can drive whether your tests pass or fail.

In OPP, you can set SLAs for Min, Max, Median, Avg, 75th and 90th Percentile.  You can also set a margin of error on each one to allow a little flexibility.  

#### Adding SLAs
When you first run a test you won't have any SLAs.  You can just click the SLAs drop down and click the "Import Missing SLAs" button.  This will detect all transactions from your test run and display them in the SLAs grid.  

#### Setting/Modifying SLAs
You can modify your SLAs by simply entering a number for a specific transaction in the grid.  Once you are done entering in your SLAs click the Save All button.  An SLA Group ID will be generated for you and appear.  You can then add that SLA ID to your meta data for future test runs so that test always uses those SLAs.  See CI/CD integration.
_Tip: You can use the API to reaggregate data for that test run to properly apply SLAs to the current test run or previous test runs._

#### Margin of Error %
You can set a margin of error for each one of your SLAs.  The margin of error provides some flexibility for your SLAs.  For example, if you have an SLA of 500ms but your test produced a result of 525ms, you may not want the test to fail.  Instead setting a margin of error of 10% on that SLA will show a warning up to 550ms giving you a threshold range of an additional 50ms before your test fails.

### 2. Test Run Info

The load test run info section shows you information about your test like the name, description, number of vusers, duration, and a link to your CloudTest results if you ran your test through there.

There is also a pop-out panel on left side that will show additional test metadata.

### 3. Load Test Transaction Summary

![Load Test Details Report Transaction Summary](https://raw.githubusercontent.com/constantcontact/open-performance-platform/master/_wiki/images/opp-load-test-report-summary.png)

The Load Test Report Summary section shows all the aggregated data for transactions from your test and how they performed.  If you set SLAs for your transactions, they will be reflected here.  Green is pass, orange is warning, and red is failed.  If you hover over the color you should see a message describing why it passed, failed, or had a warning.  There is also an auto detection for standard deviation.  A standard deviation of less than 1/2 the mean is considered a pass, greater than 1/2 the mean but below the mean is a warning, and greater than the mean is a failure.

### 4. Load Test Metrics vs Time charts

![Load Test Metrics vs Time charts](https://raw.githubusercontent.com/constantcontact/open-performance-platform/master/_wiki/images/opp-load-test-report-current-run-charts.png)

The next section is two charts that will chart the raw test metrics over time for your test.  By selecting the drop down you can select and chart anything from min to max to errors to nth Percentile.  You can also drag with your mouse to zoom use the zoom out to return to the default view.

_TIP: You can use the pop-out icon in the top right corner of the panel to maximize these charts for better viewing._ 

### 5. Load Test Trending Charts (Current Run vs Previous Runs)

![Load Test Details Report Load Test Trending Charts](https://raw.githubusercontent.com/constantcontact/open-performance-platform/master/_wiki/images/opp-load-test-report-trend-charts.png)

The final section of the report shows a fixed group of charts that show how your test compared to other tests over time.  You can double click on any data point here to drill into the on that specific date.

_TIP: Click the gear icon in the panel header bar to view a table view of the data._

# MISC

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
