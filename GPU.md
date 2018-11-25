_How to use GPU estimators_

[[Demos]] > GPU

JIDT now ships with GPU implementations for the KSG estimators (for mutual information and conditional mutual information, and measures using these such as transfer entropy and active information storage).

In order to use these, there are three steps to follow:
1. Install CUDA toolkit;
2. Make the JIDT GPU estimator library;
3. Call the JIDT GPU estimators from your code.

These are outlined in the following:

## Install CUDA toolkit

Before making or using the JIDT GPU estimators, you need to have the NVIDIA CUDA toolkit installed. This may be packaged for your platform, e.g. the `nvidia-cuda-toolkit` package on ubuntu, or else obtained from [NVIDIA](https://developer.nvidia.com/cuda-toolkit)

## Make JIDT GPU library

On each platform you install JIDT and wish to run the GPU estimators, you should build the JIDT GPU library, by running `ant gpu`. You can test this with `ant gputest`

## Call the JIDT GPU estimators

In order to use the JIDT GPU estimators, you simply set the property `"USE_GPU"` to `true` on the KSG estimator that you want to run in GPU mode rather than in CPU. That's all!

There are several ways to see the code for this in more detail:
1. Simple Java demos: see the `Example10GPUBenchmark.java` in the `demos/java/infodynamics/demos` folder; you can run this with `demos/java/example10GPUBenchmark.sh` and then `plotExample10BenchmarkResults.sh`
1. Unit tests: see the three JUnit tests `GPUCondMutualInfoTester.java`, `GPUMutualInfoTester.sh` and `GPUPerformanceTester.sh` in the folder `java/unittests/infodynamics/measures/continuous/kraskov`; you can run these with `ant gputest` from the top level folder
1. [[AutoAnalyser]]: For any of the relevant KSG estimators, set the property `"USE_GPU"` to `true` using the drop-down property menus; generate the code in your language of choice (Java, Matlab or Python) and then run the generated code in that language.