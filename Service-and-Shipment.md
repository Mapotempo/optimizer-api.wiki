### Service
Describe more specifically the activities to be performed.
Services are single [activities](https://github.com/Mapotempo/optimizer-api/wiki/Activity) which are self-sufficient.
```json
  "services": [{
    "id": "visit",
    "type": "service",
    "activity": {
      "point_id": "visit-point-1",
      "timewindows": [{
        "start": 3600,
        "end": 4800
      }],
      "duration": 2100.0
    }
  }
```

### Shipment
Shipments are a couple of indivisible [activities](https://github.com/Mapotempo/optimizer-api/wiki/Activity), the __pickup__ is the action which must take-off a package and the __delivery__ the action which deliver this particular package.
__pickup__ and __delivery__ are build following the __[activity](https://github.com/Mapotempo/optimizer-api/wiki/Activity)__ model
```json
  "shipments": [{
    "id": "shipment",
    "pickup": {
      "point_id": "visit-point-1",
      "timewindows": [{
        "start": 3600,
        "end": 4800
      }]
    },
    "delivery": {
      "point_id": "visit-point-2",
      "duration": 2100.0
    }
  }]
```

### Pickup or Delivery
Services can be set with a __pickup__ or a __delivery__ type which inform the solver about the activity to perform. The __pickup__ allows a reload action within the route, the __delivery__ allows to drop off resources.
```json
  "services": [{
    "id": "visit-pickup",
    "type": "pickup",
    "activity": {
      "point_id": "visit-point-1",
      "timewindows": [{
        "start": 3600,
        "end": 4800
      }],
      "duration": 2100.0
    },
    "quantities": [{
      "unit_id": "unit-Kg",
      "value": 8
    }]
  }, {
    "id": "visit-delivery",
    "type": "delivery",
    "activity": {
      "point_id": "visit-point-2",
      "timewindows": [{
        "start": 3600,
        "end": 4800
      }],
      "duration": 2100.0
    },
    "quantities": [{
      "unit_id": "unit-Kg",
      "value": 6
    }]
  }]
```