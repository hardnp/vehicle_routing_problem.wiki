# VRP solving library API Design

This page presents high-level API (Application Programming Interface) design of the library and shows major aspects of working with the library.

## Basic components

Basic components of the library are:
* [Input/output module (`csv_parser.h`)](#io-module)
* Data classes (`Problem`, `Customer`, `Vehicle`)
    * These remain simple with little to no functionality (think about them as of `C`-style structures)
    * One more feature of such classes is that they're invariant to the search of optimal solution
    * However, some of the instances of data classes can be compared with each other (e.g. `vehicle1` is better (">") than `vehicle2` if `vehicle1`'s `capacity` and `weight` is "better". Of course, there should be a way to define "better" for `capacity` **and** `weight`)
* [Initial solution construction module](#initial-solution)
    * Constructs `Solution` instance from `Problem` via one of several initial solution heuristics
* [Optimal solution construction module](#optimal-solution)
    * Constructs optimal `Solution` from initial heuristics result

## API proposal

### I/O module

Simple APIs should exist for I/O interactions. Current design uses `CSV` format as a base I/O format of the library. APIs:
* `CsvParser(string file_path, char delimiter)` - parser's constructor with file path to input file
* `Problem load_input()` - loads input csv specified in the constructor to memory into `Problem` instance
* `void save_output(Problem prob, Solution sln)` - saves output csv with optimal solution to disk

### Initial solution

Initial solution expects that input data is stored in memory (`Problem` instance). A good design of the initial solutions provides **several back-ends (implementations)**, one of which is used for construction.

Presumably, the API should be a factory method of some kind of at least abstract the user from implementation's specifics. APIs:
* `Solution construct_initial_solution(Problem prob, string heuristics)` - constructs initial solution with specified heuristics from `Problem` instance

### Optimal solution

Optimal solution construction, similarly to initial solution, may be implemented with different (meta-)heuristics and approaches.

It makes sense in future to be able to switch between implementations (during separate solver runs) to benchmark which heuristics work better with used test instances. APIs:
* `Solution construct_optimal_solution(Problem prob, Solution baseline, string heuristics)` - constructs optimal solution with specified heuristics from `Problem` instance given baseline `Solution` instance

## Application side usage

Keeping the above in mind, the overall usage of the library (from the application side) looks like this:

~~~c++
// int main(int argc, char* argv[]) {
CsvParser io(file_path);
Problem p = io.load_input();
Solution s = construct_initial_solution(p, s);
s = construct_optimal_solution(p, s);
io.save_output(p, s);
// }
~~~