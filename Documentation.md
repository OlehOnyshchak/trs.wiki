## Run function
### Syntax
	bool TRSManager::Run(
	  _In_z_         char*             Path,
	  _In_opt_z_     char*             Name,
	  _In_opt_z_     char*             Tag,
	  _In_opt_       unsigned          ThreadsAmount     =       10,
	  _In_opt_       ReportManager*	   Reporter          =       NULL);
### Parameters
**Path [**_in, zero-terminated_**]**

The path to the tests’ root directory to be executed.

**Name [**_in, optional, zero-terminated_**]**

The name of tests to be executed. Can be NULL in which case all tests from the root directory will be executed.

**Tag [**_in, optional, zero-terminated_**]**

The tag of tests to be executed. Can be NULL in which case all tests from the root directory will be executed.

**ThreadsAmount  [**_in_, optional**]**

Positive integer indicating the amount of tests which will be executed concurrently. By default is assigned to 10.

**Reporter [**_in, optional_**]**

A pointer to the ReportManager instance or to the object inherited from it. When using ReportManager instance, you must create reporters inherited from TRSReport class and use addReporter member-function of the ReportManager Class. Can be NULL in which case output will not be made. By default is assigned to NULL.

### Returned value

If the function succeeds, the return value is nonzero. If the function fails, the return value is zero

### Remarks

Function runs tests from the root directory and from all its subdirectories. If **Path** and/or **Name** is specified, it runs only the subset of those tests which has the same path and/or name. Otherwise it runs all tests. 

If test is waiting for other test’s execution, it will not be executed until waited test is done or an error occurred while starting it. But _WaitFor_ value is taking into account only if the waited test is in the same subset, which is generated accordingly to the **Path** and **Name** parameters.
	
Each test is executing no more than _MaxTime_ value. If test’s execution time exceeds this time, the test is stopped and treated as “failed” with “Timeout” description. When test has “Timeout” result, all waiting tests on it will be executed.

The amount of concurred executed tests from the same _TestSuit_ can not exceed _MaxThread_ value. If _MaxThread_ is not mentioned, the _TRSManager_ will threat this _TestSuit_ as one, which _MaxThread_ value is equal to the **ThreadsAmount** parameter.

It is guarantee that each test in a _TestSuite_ is executed correspondent to its priority. That is, the test with the highest priority will be run first. But when the test with higher priority is _WaitFor_ a test with lower priority, the latter will be executed firstly. 

Tests with _Disable_ attribute setted to “true” are ignored by a _TRSManager_.
