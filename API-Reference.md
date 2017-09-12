## Device Model

The Device Model loads SVG files containing polygons with information regarding the devices electrodes and channels embedded. 

**Subscriptions**

| Plugin      | Method      | Type    | Payload Body         | Subscription                             |
| ----------- | ----------- | ------- | -------------------- | ---------------------------------------- |
| DeviceModel | load-device | trigger | `name: str, file: str` | `microdrop/trigger/device-model/load-device` |
| DeviceModel | device      | put     | `DmfDevice` | `microdrop/put/device-model/device`        |

**Broadcasts**


| Plugin      | Topic  | Receiver           | Type  | Payload Body | Broadcast                                |
| ----------- | ------ | :----------------: | ----- | ------------ | ---------------------------------------- |
| DeviceModel | device | device-info-plugin | put   | `DmfDevice`  | `microdrop/put/device-info-plugin/device` |
| DeviceModel | device | all                | state | `DmfDevice`  | `microdrop/device-model/state/device`    |

## Electrodes Model

The Electrodes Model controls the on/off state of the devices electrodes/channels

**Subscriptions**

| Method            | Type  | Payload Body                             | Subscription                             |
| ----------------- | ----- | ---------------------------------------- | ---------------------------------------- |
| electrode-options | put   | `channels: obj, electrode_states: obj, __head__: obj` | `microdrop/put/electrodes-model/electrode-options` |
| electrode-state   | put   | `electrode_states: obj,__head__: obj`    | `microdrop/put/electrodes-model/electrode-state` |
| electrode-states  | put   | `electrode_states: obj, __head__: obj`   | `microdrop/put/electrodes-model/electrode-states` |
| device-model      | state | `DmfDevice`                              | `microdrop/device-model/state/device`    |

