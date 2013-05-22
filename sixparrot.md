# Overview

"sixparrot" is an experimental branch in the repository.

The idea behind the experiment is to take the idea that Rakudo Perl 6 is parrot's primary target, and remove anything that isn't explicitly helping that goal.

# Current status

Test Summary Report
-------------------
t/pmc/integer.t                           (Wstat: 0 Tests: 140 Failed: 1)
  Failed test:  129
Files=444, Tests=13638, 117 wallclock secs ( 4.82 usr  1.48 sys + 256.31 cusr 80.29 csys = 342.90 CPU)

# Potential work

* Eliminate tge/pge/nqp-rx  (These are only used by parrot internally, not by Rakudo itself)

# Don't touch

* keep winxed
