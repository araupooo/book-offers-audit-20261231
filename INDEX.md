# Index
| Case | Claim | Log |
|---|---|---|
| taker_pair | taker gets/pays | logs/run.log:2 |
| limit_ledger | limit/ledger | logs/run.log:3 |
| quality_order | quality | logs/run.log:4 |
| funded_amounts | funded | logs/run.log:5 |
| owner_sequence | owner/sequence | logs/run.log:6 |
| empty_book | empty | logs/run.log:7 |
ALL_CHECKS_PASSED logs/run.log:8 Rerun python3 check_book_offers.py; sha256sum -c MANIFEST.sha256
