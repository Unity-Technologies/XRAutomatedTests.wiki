The Unity Performance Benchmark project contains a set of tests that use the [Unity Performance Test Extension](https://github.com/Unity-Technologies/PerformanceBenchmarkReporter/wiki/Unity-Performance-Testing-Extension) and that can be run using the [Unity Test Runner](https://docs.unity3d.com/Manual/testing-editortestsrunner.html).

## What You'll Need
Here are the tools you'll need to start running the Unity Performance Benchmark tests.

**1. Unity Installation** version 2018.1 or forward is supportd by the Unity Performance Test Extension.

**2. Performance Benchmark Tests** written in the  <a href="https://docs.unity3d.com/Manual/testing-editortestsrunner.html">Unity Test Runner</a> framework using the [Unity Performance Testing Extension](https://github.com/Unity-Technologies/PerformanceBenchmarkReporter/wiki/Unity-Performance-Testing-Extension) package. 
 
**3. Unity Performance Benchmark Reporter**  The [Unity Performance Benchmark Reporter](https://github.com/Unity-Technologies/PerformanceBenchmarkReporter/wiki/Home) enables the comparison of performance metric baselines and subsequent performance metrics (as generated using the Unity Test Runner with the Unity Performance Testing Extension) in an html report utilizing graphical visualizations.


These Performance Benchmark tests are designed to be run from the command line using the Unity executable where a set of command line arguments are passed to tell the Unity Test Runner where to write the test results .xml file, where to to find the project, as well as the configuration you want to run the tests in. 

Here are some command line examples:

>`Unity.exe -runTests -batchmode -projectPath C:\<whereEverYouDownloadedTo>\XRAutomatedTests-2018.2_0.1.1-Preview\PerformanceTests\UnityPerformanceBenchmark -testResults <YourLocation>\results\2018.2.2f1.xml -logfile <YourLocation>\UnityLog.txt -testPlatform StandaloneWindows64 -buildTarget StandaloneWindows64 -playergraphicsapi=Direct3D11 -mtRendering=false -graphicsJobs=false`

Unity test runner parameters:
-runTests      : Run tests from given project
-batchmode     : Run tests in batchmode without Editor GUI
-projectPath   : Path to project with tests
-testResults   : Path to output xml file. Saved in NUnit test result xml format with embebed performance test metrics for each test.
-testPlatform  : Platform to run tests with. [https://docs.unity3d.com/ScriptReference/BuildTarget.html]

XRAutomatedTests parameters:
-playergraphicsapi : Graphics API. [https://docs.unity3d.com/ScriptReference/Rendering.GraphicsDeviceType.html]
-mtRendering       : Enable multithreaded rendering. [true, false]
-graphicsJobs      : Enable graphics. [true, false]

Commandline to generate benchmark report:

dotnet UnityPerformanceBenchmarkReporter.dll --baselinexmlsource=c:\core\bencmarktest\results\2018.2.0b11.xml --testresultsxmlsource=C:\core\bencmarktest\results\2018.2.0f1.xml --testresultsxmlsource=C:\core\bencmarktest\results\2018.2.0f2.xml  --testresultsxmlsource=C:\core\bencmarktest\results\2018.2.3f1.xml --testresultsxmlsource=C:\core\bencmarktest\results\2018.2.3f1.xml

Reporter parameters:
      --testresultsxmlsource=VALUE
                             REQUIRED - Path to a test result XML filename or
                               directory. Directories are searched resursively.
                               You can repeat this option with multiple result
                               file or directory paths.
      --baselinexmlsource[=VALUE]
                             OPTIONAL - Path to a baseline XML filename or
                               directory. Directories are searched resursively.
                               You can repeat this option with multiple
                               baseline file or directory paths.
      --reportdirpath[=VALUE]
                             OPTIONAL - Path to directory where the
                               UnityPerformanceBenchmark report will be written.
                                Default is current working directory.
      --sigfig[=VALUE]       OPTIONAL - Specify the number of significant
                               figures to use when collecting and calculating
                               thresholds and failures for non-integer based
                               metrics (from the profiler, Camer.Render CPU
                               time in milliseconds, for example). This value
                               must be an integer >= 0.