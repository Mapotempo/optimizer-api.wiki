Relations allow to define constraints explicitly between activities and/or vehicles.
Those could be of the following types:
  * **same_route** : force missions to be served within the same route.
  * **order** : force services to be served within the same route in a specific order, but allow to insert others missions between
  * **sequence** : force services to be served in a specific order, excluding others missions to be performed between
  * **meetup** : ensure that some missions are performed at the same time by multiple vehicles.
  * **maximum_duration_lapse** : Define a maximum in route duration between two activities.
  * **minimum_day_lapse** : Define a minimum number of unworked days between two worked days. For instance, if you what one visit per week, you should use a minimum lapse of 7.
  If the first service is assigned on a Monday then, with this minimum lapse, the solver will try to keep all these service\'s visits on Mondays.
  * **maximum_day_lapse** : Define a maximum number of unworked days between two worked days.
  * **force_end** : The linked activities are the only which can be set as last of a route. (Only one relation of this kind is considered)
  * **force_first** : The linked activities are the only which can be set as first of a route. (Only one relation of this kind is considered)
  * **never_first** : The linked activities can\'t be set as first of a vehicle.
  * **vehicle_group_duration** : The sum of linked vehicles duration should not exceed lapse over whole period.
Some relations need to be extended over all period. Parameter **periodicity** allows to express recurrence of the relation over the period.

```json
  "relations": [{
    "id": "sequence_1",
    "type": "sequence",
    "linked_ids": ["service_1", "service_3", "service_2"],
    "lapse": null
  }, {
    "id": "group_duration",
    "type": "vehicle_group_duration",
    "linked_vehicle_ids": ["vehicle_1", "vehicle_2"],
    "lapse": 3
  }, {
    "id": "group_duration",
    "type": "vehicle_group_duration_on_weeks",
    "linked_vehicle_ids": ["vehicle_1", "vehicle_2"],
    "lapse": 3,
    "periodicity": 2
  }]
```
