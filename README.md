# Group Order Split

## About

Checks if a shared student order has 2 to 6 people and at least 100 SAR, splits delivery equally, and puts the order on hold if the total drops below 100 SAR.

## How to use it

1. Check if the group order is allowed with `can_create(people, total_sar)`.

2. Split the cost for each person with `person_share(items_sar, delivery_sar, people)`.

3. If someone leaves, check `order_status(total_sar)` to see if the order is ready or on hold.

## How to add a change

1. Create a new branch from main with your name.

2. Commit your changes and open a pull request using the template.

3. Get the pull request reviewed, then merge it into main.

## Team

- Abdulrahman Altaleb (@aaaia4455) - Product Owner

- Abdulrahman Altaleb (@aaaia4455) - Software Developer

- Abdulrahman Altaleb (@aaaia4455) - QA Tester

- Abdulrahman Altaleb (@aaaia4455) - QA Engineer
