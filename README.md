# aoc-cmake-templates
CMake templates used to generate projects for Advent of Code puzzles.

Used as the `Templates/` submodule of a year repo; `Tools/GenerateDayMac.sh` copies/configures these into each `DayNN/` folder:

- `BootstrapCMakeLists.txt.in` configures the source templates (`main.cxx.in`, `day.cxx.in`, `day.h.in`, `unitTest.cxx.in`).
- `CMakeLists.txt.in` becomes the day's `CMakeLists.txt` (C++20, `-Wall -Wextra` / `/W4`, defaults to `RelWithDebInfo` for single-config generators).

Each day implements `std::string solvea(const std::vector<std::string>& input)` and `solveb(...)` in its namespace (`AocDayNN`); the stubs return `"---"`.
The input is read from `DayNN/DayNN.txt` in place via the `AOC_INPUT_FILE` compile definition (no copy step), so the executable runs from any working directory. Pass a path as the first argument to use a different file. A missing input does not break the build: the runner prints an error and the answer tests are skipped.
