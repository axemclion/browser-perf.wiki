The following metrics are measured. The tool is modular and other custom metrics can be added. 

> [Work in progress, filling this up now]

### GpuBenchmarkingRenderingStats

This data is obtained using the [GpuBenchmarkingRenderingStats](https://github.com/axemclion/browser-perf/blob/master/lib/metrics/GpuBenchmarkingRenderingStats.js) metric. It picks up the raw data that is obtained from `window.chrome.gpuBenchmarking.renderingStats()` function which is available when chrome is launched with `--enable-gpu-benchmarking` and `--enable-thread-composting` command line switches. 
Some of these metrics may change when the properties of the the `renderingStats()` function may change. 

*These metrics are only available for Chrome*

Name | Unit | Description
-----|----- | -------------
numImplThreadScrolls | ms| 
totalPixelsPainted | ms| 
solidColorTilesAnalyzed | ms| 
numMissingTiles | ms| 
numLayersDrawn | ms| 
globalTextureUploadCount | count| 
totalPixelsRecorded | ms| 
totalDeferredImageCacheHitCount | count| 
totalPixelsRasterized | ms| 
textureUploadCount | count| 
totalPaintTimeInSeconds | seconds| 
totalTextureUploadTimeInSeconds | seconds| 
totalRasterizeTimeInSeconds | seconds| 
totalDeferredImageDecodeCount | count| 
totalRecordTimeInSeconds | seconds| 
totalRasterizeTimeForNowBinsOnPendingTree | ms| 
bestRasterizeTimeInSeconds | seconds| 
globalTotalProcessingCommandsTimeInSeconds | seconds| 
totalProcessingCommandsTimeInSeconds | seconds| 
totalTilesAnalyzed | ms| 
totalCommitTimeInSeconds | seconds| 
numMainThreadScrolls | ms| 
totalImageGatheringCount | count| 
totalDeferredImageDecodeTimeInSeconds | seconds| 
totalImageGatheringTimeInSeconds | seconds| 
globalTotalTextureUploadTimeInSeconds | seconds| 
totalCommitCount | count| 

###  RafBenchmarkingRenderingStats 
Name | Unit | 
-----|----- |
droppedFrameCount | count | 
numFramesSentToScreen | count | 
numAnimationFrames | count | 

###  RuntimePerfMetrics
Name | Unit | 
-----|----- |
Layers | count | 
PaintedArea_total | sq pixels | 
PaintedArea_avg | sq pixels | 
NodePerLayout_avg | count | 
ExpensivePaints | count | 
GCInsideAnimation | count | 
ExpensiveEventHandlers	 count


### NavTimingMetrics
These are calculated from [window.performance.timing](http://www.html5rocks.com/en/tutorials/webperformance/basics/) API in [NavTimingMetrics](https://github.com/axemclion/browser-perf/blob/master/lib/metrics/NavTimingMetrics.js). For more information about each metric, please the [W3C Specification](http://www.w3.org/TR/navigation-timing/#sec-navigation-timing-interface)

Name | Unit |
-----|:----:|
fetchStart | ms | 
domainLookupStart |  ms | 
domainLookupEnd | ms | 
connectStart | ms | 
connectEnd | ms | 
requestStart | ms | 
responseStart | ms | 
domLoading | ms | 
domInteractive | ms | 
domContentLoadedEventStart | ms | 
domContentLoadedEventEnd | ms | 
domComplete | ms | 
loadEventStart | ms | 
loadEventEnd | ms | 
