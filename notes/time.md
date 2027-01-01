[Akila Udara](https://github.com/it23372726) / Engineering notes

# What did the system know at the time?

My first employee profile design stored only the current assignment. When officers explained that they needed a full career history, I saw a flaw. Overwriting an assignment on every transfer would make it impossible to reconstruct an earlier staffing report.

Later, while building a market replay tool, I had to choose a different timestamp to answer a similar question.

## Staffing reports use the effective date

Imagine an officer transfers out on 1 July. A report for 30 June should still count them in their previous department, even if someone generates it in August.

The [staffing service](https://github.com/it23372726/NWP-Eng-Dep-HR-Cadre-management-System/blob/ab8636920129ca2078a0069a0d2f94e49770c174/hrms/src/main/java/com/nwpengdep/hrms/service/report/CadreHistoricalStateService.java#L19-L67) filters out deleted actions and actions after the report date. It processes the remaining events in date order, using the record ID to break ties. A separate [workplace history test](https://github.com/it23372726/NWP-Eng-Dep-HR-Cadre-management-System/blob/ab8636920129ca2078a0069a0d2f94e49770c174/hrms/src/test/java/com/nwpengdep/hrms/service/report/EmployeeWorkplaceHistoryServiceTest.java#L61-L94) checks where the old posting ends and the new one starts.

## Market replay uses the availability time

A 15-minute candle labelled 09:00 closes at 09:15. Reading its final high at 09:03 would give the experiment twelve minutes of future information.

Here’s a [test from the replay engine](https://github.com/it23372726/Research_POC/blob/7c28f3e237c83b0455c3abd2396efda5f8f7587c/backend/tests/test_replay_developing.py#L35-L44) with the clock shifted to 09:00. These are synthetic prices.

| Minute starting | Price | At 09:03 |
| --- | ---: | --- |
| 09:00 | 200 | No trades |
| 09:01 | 100 | First traded price |
| 09:02 | 120 | Highest traded price so far |
| 09:03 | 999 | Minute still open |

The developing candle should open at **100** and show a high of **120**. The **999** makes a leak obvious. The [replay code](https://github.com/it23372726/Research_POC/blob/7c28f3e237c83b0455c3abd2396efda5f8f7587c/backend/src/research_poc/market_data/replay.py#L8-L36) rebuilds the preview from closed minutes and keeps it separate from completed candles.

## Why the distinction matters

A backdated correction can legitimately change a historical staffing report. A model evaluated at an earlier decision time cannot use a correction that arrived later. One useful check is to change a future observation and verify that the earlier model inputs stay the same.
