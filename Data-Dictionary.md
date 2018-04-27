# Data Dictionary

## Bid Cycle

The bid cycle model represents an individual bidding cycle

| field | date type | null? | description | notes |
|-------|-----------|-------|-------------|-------|
| name | string | False | The name of the bid cycle | |
| cycle_start_date | datetime | True | The start date for the bid cycle | |
| cycle_deadline_date | datetime | True | The deadline date for the bid cycle | |
| cycle_end_date | datetime | True | The end date for the bid cycle | |
| active | bool | n/a | Whether this bidcycle is active or not | default=False |