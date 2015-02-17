1.2.2
- When ChromeTracingMetrics was moved to pick up metrics from performance logs, it was double counting browser render process. This was a MAJOR fix in this release, and now gives more accurate frame rates. 

1.0.0
- Removed GpuBenchmarkingProbe.js
- [Breaking Change] Metrics are now simple numbers. More details are available using the docs API
- [Breaking Change] NavTimingMetrics and ChromeTimelineMetrics renamed