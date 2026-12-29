# Development fork

Based on [introlab/rtabmap at d9af94e189bb](https://github.com/introlab/rtabmap/tree/d9af94e189bb6b66ace541aed1c9898f058a6cf1).
The original default branch preserves the upstream baseline. This branch contains local changes. Upstream license, attribution and notice files continue to apply.

## Changes

- Upstream GitHub workflows and related automation settings have been removed from this branch.
- CMake rejects OpenCV configurations detected as nonfree by the upstream check. FetchContent defaults to disconnected mode. OpenGV, g2o, tests and performance tests default off. Start with an empty build directory. Review optional backends, datasets, third-party code and model terms before enabling them.

## Before building

Use an isolated environment with outbound access blocked until code, dependencies and assets have been reviewed. Check the diff before incorporating upstream updates. Keep license files and notices when redistributing. These changes reduce automatic activity and do not establish a security or commercial license clearance. Upstream build and test instructions may assume features disabled here.
