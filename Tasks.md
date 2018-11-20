# Continuous list of tasks

This page includes list of tasks:
* New
* In-progress
* Done

## Suggested workflow

1. Tasks are styled as Markdown bullets with sub-bullets for description/details
2. Task must have an assigned person (or at least a person doing it is known to the group)
3. Only new tasks are unassigned
4. Done tasks titles are ~~crossed out~~
5. Anyone can add a new task
6. To maintain readability, new tasks are placed **above** old ones
7. (Optional) Good in-progress tasks have an open issue
8. (Optional) Task can be replaced by issue (labeled `enhancement` or similar; with assignee)

## List of tasks (continuously updated part below)

* [Must have] Verify all input data types are correct (likely need to reconcile within a team). Examples:
  - Should capacity/weight be `double` or `int`?
  - Is demand `int`?
  - What units are used for time (and what type)

* [Must have] Implement Solution class
  - Solution class should represent 1+ routes
  - Two solutions should be comparable (via objective function value)

* [Must have] Implement Objective Function computation
  - Computes objective value for given Solution

* [Must have] Implement `CsvParser::save_output()`
  - Depends on Solution class implementation
  - Output in csv format: contains objective function value and all routes

* [Must have] Implement (at least, basic) checks that constraints are satisfied
  - Vehicle number constraint: routes number <= vehicle number
  - All customers served: routes contain all customer indices
  - (Basic/Advanced) Time windows constraints: hard time windows, soft time windows
  - (Advanced) Capacity/weight constraints
  - ...

* [Optional] Add instance generator OR format-to-csv converter
  - Instance generator (python?): generates `.csv` file with input data from **parameters**
  - Format-to-csv converter (python?): converts existing (any well-known) test instances format to `.csv`

* [Must have] Add basic cross-platform test
  - Depends (partially) on instance generator
  - Find small ("valid") test instance and convert it to `.csv` format
  - Add python(?) script to run `vrp_solver` on a small instance (< 10 sec)
  - Manual run should be sufficient for now (ideal is a CI builder e.g. [Travis](https://travis-ci.com/))
  - Extremely important going forward: pre-commit verification that new code didn't break existing stuff (regression)

* [Must have] Add performance (with regards to objective function) tests
  - Depends (partially) on instance generator
  - Find several different test instances and convert them to `.csv` format
  - Add python(?) script to run `vrp_solver` on multiple instances (of different sizes)
  - Manual run should be sufficient for now (ideal is a CI builder e.g. [Travis](https://travis-ci.com/))
  - Important going forward: can test whether new heuristics improve **our** "best-known" solutions