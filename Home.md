
Week by week tasks
==================

[Next weeks](next_weeks.md)
[Past weeks](past_weeks.md)


List of tasks for 3 months proposed by T. (19th Apr)
======================================================

- [ ] implement features we wanted in torflow in sbws instead (1 week)
  - [ ] bwauth code needs to be smarter about failed circuits https://trac.torproject.org/projects/tor/ticket/16559
  - [ ] assign the 10-second client timeout as the time for failed circuits?

  - [ ] at least publish failure rates https://trac.torproject.org/projects/tor/ticket/7281

  - [ ] Understand how accurate the bandwidth authority estimates are https://trac.torproject.org/projects/tor/ticket/7177
- [ ] integration tests (1 week)
- [ ] a practice transition in the test network (1 week, but split up)
  - [ ] set up torflow
  - [ ] set up sbws

  - [ ] compare and switch
- [ ] work little-t tor needs (3 weeks)
  - [ ] report version of bwscanners in votes https://trac.torproject.org/projects/tor/ticket/3723
  - [ ] stop relays reporting zero observed bandwidths https://trac.torproject.org/projects/tor/ticket/24250
  - [ ] relays should regularly do a larger bandwidth self-test https://trac.torproject.org/projects/tor/ticket/22453
  - [ ] bandwidth testing circuits should use guards sometimes https://trac.torproject.org/projects/tor/ticket/19009
  - [ ] report bandwidth more often on test networks https://trac.torproject.org/projects/tor/ticket/17036

  - [ ] report bandwidth less often on large, public relays https://trac.torproject.org/projects/tor/ticket/24104
- [ ] non-essential tickets like https://github.com/pastly/simple-bw-scanner/77 and https://github.com/pastly/simple-bw-scanner/48 (2 weeks) - [ ] if time and motivation
  - [ ] Have sbws client launch tor itself https://github.com/pastly/simple-bw-scanner/77
  - [ ] Evaluate using [not threads, but twisted instead (probably)] https://github.com/pastly/simple-bw-scanner/48

Task ideas (18th Apr)
=====================

- [ ] on sbws code:  
  - [ ] find more bugs/fix them
  - [ ] more unit tests
  - [ ] integration tests
  - [ ] maybe add/change documentation
  - [ ] check deployments in testnet (dirauths, sbws client, sbws helpers, sbws servers)

- [ ] analyze results from testnet:  
  - [ ] pastly have already some, we might need to try different setups:
  - [ ] see what happen running client with several helpers
  - [ ] see what happen with dirauths starting to use the results from the client
  - [ ] see what else we might need to implement/change

- [ ] help replacing torflow in "real" net  
  - [ ] we might need to fix/change something else, and that nothing breaks
  - [ ] deploy helpers and servers in CDNs, see how results change?

- [ ] l-tor might need to be changed to change weights in consensus?
- [ ] other advanced feaures  
  - [ ] change l-tor so that new relays send measurements of their bandwidth when they get deployed?
  - [ ] change l-tor so that slow relays send measurements about faster relays?
  - [ ] is it peerflow-like something we would like to integrate and get in production to?

Mentoring dates
==================

May 14 Coding officially begins!

June 11 Phase 1 evaluations June 15 Phase 1 Evaluation deadline

July 9 Phase 2 evaluations July 13 Phase 2 Evaluation deadline

August 6 final work product and final evaluation August 14 Mentor evaluation August 21 Mentor evaluation deadline

