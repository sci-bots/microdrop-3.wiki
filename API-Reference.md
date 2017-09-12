<br/>

## Device Model

The Device Model loads SVG files containing polygons with information regarding the devices electrodes and channels embedded. 

### Device Model Subscriptions

| Method      | Type    | Payload Body                          | Subscription                             |
| ----------- | ------- | ------------------------------------- | ---------------------------------------- |
| load-device | trigger | `name: str, file: str, __head__: obj` | `microdrop/trigger/device-model/load-device` |
| device      | put     | `DmfDevice`                           | `microdrop/put/device-model/device`      |


### Device Model Broadcasts


| Topic  |      Receiver      | Type  | Payload Body | Broadcast                                |
| ------ | :----------------: | ----- | ------------ | ---------------------------------------- |
| device | device-info-plugin | put   | `DmfDevice`  | `microdrop/put/device-info-plugin/device` |
| device |        *         | state | `DmfDevice`  | `microdrop/device-model/state/device`    |

<br/>

## Electrodes Model

The Electrodes Model controls the on/off state of the devices electrodes/channels

### Electrodes Model Subscriptions

| Method            | Type  | Payload Body                             | Subscription                             |
| ----------------- | ----- | ---------------------------------------- | ---------------------------------------- |
| electrode-options | put   | `channels: obj, electrode_states: obj, __head__: obj` | `microdrop/put/electrodes-model/electrode-options` |
| electrode-state   | put   | `electrode_states: obj,__head__: obj`    | `microdrop/put/electrodes-model/electrode-state` |
| electrode-states  | put   | `electrode_states: obj, __head__: obj`   | `microdrop/put/electrodes-model/electrode-states` |
| device-model      | state | `DmfDevice`                              | `microdrop/device-model/state/device`    |

### Electrodes Model Broadcasts


| Topic      | Receiver | Type  | Payload Body                           | Broadcast                                |
| ---------- | :------: | ----- | -------------------------------------- | ---------------------------------------- |
| electrodes |   *    | state | `electrode_states: obj, __head__: obj` | `microdrop/electrodes-model/state/electrodes` |
| channels   |   *    | state | `channels: obj, __head__: obj`         | `microdrop/electrodes-model/state/channels` |

<br/>


## Protocol Model

### Protocol Model Subscriptions

| Method                  | Type    | Payload Body                             | Subscription                             |
| ----------------------- | ------- | ---------------------------------------- | ---------------------------------------- |
| protocols               | state   | `...array, __head__: obj `               | `protocol-model/state/protocols`         |
| electrodes              | state   | ` electrode_states: obj, __head__: obj`  | `electrodes-model/state/electrodes`      |
| channels                | state   | `channels: obj,__head__: obj`            | `electrodes-model/state/channels`        |
| device                  | state   | `DmfDevice`                              | `device-model/state/device`              |
| route-options           | put     | `...object, __head__: obj`               | `put/protocol-model/route-options`       |
| step-number             | put     | `stepNumber: obj, __head__: obj`         | `put/protocol-model/step-number`         |
| request-protocol-export | notify  | `__head__: obj`                          | `notify/protocol-model/request-protocol-export` |
| update-schema           | signal  | `...object, __head__: obj`               | `{sender}/signal/update-schema`          |
| new-protocol            | trigger | `__head__: obj`                          | `trigger/protocol-model/new-protocol`    |
| save-protocol           | trigger | `name: obj, __head__: obj`               | `trigger/protocol-model/save-protocol`   |
| change-protocol         | trigger | `name: obj, __head__: obj`               | `trigger/protocol-model/change-protocol` |
| delete-protocol         | trigger | `protocol.name: obj, __head__: obj `     | `trigger/protocol-model/delete-protocol` |
| upload-protocol         | trigger | `protocol: obj, __head__: obj`           | `trigger/protocol-model/upload-protocol` |
| update-step             | trigger | `data.key: str, data.val: str, data.stepNumber: int, __head__: obj ` | `trigger/protocol-model/update-step`     |
| delete-step             | trigger | `stepNumber: int, __head__: obj`         | `trigger/protocol-model/delete-step`     |
| insert-step             | trigger | `stepNumber: int, __head__: obj`         | `trigger/protocol-model/insert-step`     |

### Protocol Model Broadcasts

| Topic              |     Receiver     |  Type   | Payload Body                     | Broadcast                                |
| ------------------ | :--------------: | :-----: | :------------------------------- | :--------------------------------------- |
| send-protocol      |  experiment-ui   | trigger | `protocol: str, __head__: obj`   | `trigger/experiment-ui/send-protocol`    |
| protocol-skeleton  |       *        |  state  | `channels: obj, __head__: obj`   | `electrodes-model/state/channels`        |
| protocol-skeletons |       *        |  state  | `...obj, __head__: obj`          | `protocol-model/state/protocol-skeletons` |
| protocols          |       *        |  state  | `...arr, __head__: obj`          | `protocol-model/state/protocols`         |
| schema             |       *        |  state  | `...obj, __head__: obj`          | `protocol-model/state/schema`            |
| step-number        |       *        |  state  | `stepNumber: int, __head__: obj` | `protocol-model/state/step-number`       |
| steps              |       *        |  state  | `...obj, __head__: obj`          | `protocol-model/state/steps`             |
| route-options      |   routes-model   |   put   | `...obj, __head__: obj`          | `put/routes-model/route-options`         |
| electrode-options  | electrodes-model |   put   | `...obj, __head__: obj`          | `put/electrodes-model/electrode-options` |
| device             |   device-model   |   put   | `...obj, __head__: obj`          | `put/device-model/device`                |

<br />


## Routes Model

### Routes Model Subscriptions

| Method            | Type  | Payload Body                             | Subscription                             |
| ----------------- | ----- | ---------------------------------------- | ---------------------------------------- |
| device-model      | state | `DmfDevice`                              | `device-model/state/device`              |
| electrode-options | put   | `channels: obj` `electrode_states: obj, __head__: obj` | `put/electrodes-model/electrode-options` |

### Routes Model Broadcasts

| Topic                  |                Receiver                | Type | Payload Body                             | Broadcast                               |
| ---------------------- | :------------------------------------: | ---- | ---------------------------------------- | --------------------------------------- |
| route-options          |             protocol-model             | put  | `drop_routes: obj` `repeat_duration_seconds: number` `route_repeats: int` `transition_duration_ms: int` `trail_length: int` `__head__: obj` | `put/{receiver}/route-options`          |
| routes                 | ui-controller, droplet_planning_plugin | put  | `...obj` `__head__: obj`                 | `put/{receiver}/routes`                 |
| route-repeats          |        droplet_planning_plugin         | put  | `routeRepeats: int` `__head__: obj`      | `put/{receiver}/route-repeats`          |
| repeat-duration-s      |        droplet_planning_plugin         | put  | `repeatDurationSeconds: number` `__head__: obj` | `put/{receiver}/repeat-duration-s`      |
| trail-length           |        droplet_planning_plugin         | put  | `trailLength: int` `__head__: obj`       | `put/{receiver}/trail-length`           |
| transition-duration-ms |        droplet_planning_plugin         | put  | `transitionDurationMilliseconds: int` `__head__: obj` | `put/{receiver}/transition-duration-ms` |

