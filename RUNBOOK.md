# Score utility
Python 3.10+; standard library only. Run from project root.
Run: python app.py
Existing checks: python checks.py
Regression: python regression_check.py (complete expected-value skeleton first)
TODO: Record actual problem, cause, fix, commands and one testing limit.
Problem:
A small Python utility totals dummy student scores. First student is correct, but later totals wrongly include earlier scores. Cause:
total=0 is in outer loop so the second student score is wrong (too big)
Fix:
Replaced total=0 from outer loop to inner loop
Commands:
$ python app.py 
$ python checks.py
$ python regression_check.py