# Group Order Split

## About

Group Order Split checks whether a shared online-store order between 2 and 6 friends meets the 100 SAR minimum, splits delivery fees equally, and places the order on hold if someone drops out and the total falls below 100 SAR.

## How to use it

1. Enter the number of people (2 to 6) and the total order amount (at least 100 SAR) to check if a group order can be created with `can_create(people, total_sar)`.

2. Calculate each member's payment using `person_share(items_sar, delivery_sar, people)` to add their items plus an equal share of delivery.

3. Check `order_status(total_sar)` whenever a member pulls out to see whether the order stays `"ready"` (100 SAR or more) or switches to `"on_hold"` (below 100 SAR).


## Running the tests

Install `pytest` and run the test suite from the repository root:

```bash
pip install pytest
pytest -v
```

## How to add a change

1. Open an issue describing the task or bug, then create a new branch from `main` named after the task and your name (for example, `fix-order-status-abdulrahman`).

2. Make small commits with clear messages explaining what changed, and open a pull request using the repository template with `Closes #<issue>` when fixing an issue.

3. Address all review comments (`Must fix`, `Suggestion`, `Question`), verify `pytest` passes, and merge into `main` only after review.

## Project structure

- `rules.py` — Business rules for group order creation, delivery fee splitting, and hold status.

- `test_rules.py` — Automated `pytest` suite containing `LIMIT_CASES` (`TC1`–`TC2`) and `SPECIAL_CASES` (`TC3`–`TC4`).

- `.github/pull_request_template.md` — Pull request checklist used for every change to `main`.

## Team

- **Abdulrahman Altaleb (`@aaaia4455`)** — Product Owner (Problem statement, requirements, user stories, README)

- **Abdulrahman Altaleb (`@aaaia4455`)** — Software Developer (Module design, bug fix, release `v1.0.0`)

- **Abdulrahman Altaleb (`@aaaia4455`)** — QA Tester (Bug discovery, bug issue `#3`)

- **Abdulrahman Altaleb (`@aaaia4455`)** — QA Engineer (Boundary test cases `TC1`–`TC4`, re-testing with `pytest`)

*Individual Final Project Submission — Section 202, Technical Gifted High School (ثانوية الموهوبين التقنية - بنين - الرياض).*
