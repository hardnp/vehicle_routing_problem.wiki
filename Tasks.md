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

* Verify all input data types are correct (likely need to reconcile within a team). Examples:
  - Should capacity/weight be `double` or `int`?
  - Is demand `int`?
  - What units are used for time (and what type)

* Implement Solution class
  - Solution class should represent 1+ routes
  - Two solutions should be comparable (via objective function value)

* Implement Objective Function computation
  - Computes objective value for given Solution

* Implement `CsvParser::save_output()`
  - Depends on Solution class implementation
  - Output in csv format: contains objective function value and all routes

* Implement (at least, basic) checks that constraints are satisfied
  - Vehicle number constraint: routes number <= vehicle number
  - All customers served: routes contain all customer indices
  - (Basic/Advanced) Time windows constraints: hard time windows, soft time windows
  - (Advanced) Capacity/weight constraints
  - ...