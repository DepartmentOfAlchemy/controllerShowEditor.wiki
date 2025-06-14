# Show Files
Each show is defined in a show file.

    {
      "show":{
        "name":"name of the show",
        "scenes":[
          {
            "name":"ambient",
            "type":"ambient",
            "audio":"000.wav"
          },
          {
            "name":"Scene 1",
            "type":"triggerable",
            "audio":"001.wav",
            "triggers":[
              {
                "controller":{
                  "id":"device01",
                  "input":1
                }
              }
            ]
          }
        ],
        "devices":[
          {
            "type":"controller",
            "name":"ProtoPropDuo",
            "id":"device0",
            "inputs":[
              {
                "position":1,
                "type":"digital"
              }
            ],
            "outputs":[
              {
                "position":1,
                "type":"variable"
              },
              {
                "position":2,
                "type":"variable"
              }
            ]
          }
        ]
      }
    }

## Scenes
A scene defines the details about a section of the show. The scene configuration will define how it is triggered. Typically a controller input triggers a scene.

# Channel Functions
Each channel will have functions that are applied to the timeline. Each function will have a start time and duration. The resolution of the output corresponds to 44 cells per second. 

## Digital
A digital output will correspond to the value 0 (off) or 255 (on). These are typically used for pneumatic solenoids. There can be some calculated functions like strobing with a defined frequency that will plot the corresponding value across the function duration.

## Analog
An analog output will allow a variable output between 0 to 255. These are typically used for dimmable lighting. There can be some calculated functions like candle flicker, lightning flashing, or power shorts. One future option could be to support mouth movement or automatic lightning flashes based on audio analysis.

## RGB
This function will use 3 channels to support analog output between 0 to 255 for representing red, green, and blue values. This are typically used for "dumb" 12V RGB pixel strips.

# Controllers
Controllers have a collection of inputs and outputs. They can execute shows. Each controller will represent one DMX universe of 512 channels.

## Outputs
Each controller configuration will define how many outputs it supports. Each output will correspond to DMX channel 1 through the maximum output. For instance, if there are 4 outputs they will correspond to channel 1, 2, 3, and 4.

## Inputs
A typical input triggers a show scene. Each controller configuration will define how many inputs it supports.

## DMX
The basic design of the editor and the Department of Alchemy controllers is based on DMX. Each channel from 1 to 510 will be editable.

One future option is to allow a controller to be a DMX device and receive DMX commands being sent from the Controller Show Editor. Since each output is assigned a DMX channel it would be straight forward to support this. To support triggering a scene a channel will be defined to trigger a scene. A scene will correspond to the channel value. While the channel value is `0` the ambient scene will run. While the channel value is `1` scene 1 will execute. The audio files will be written on the SD card installed locally in the controller. This controller mode could be operated by any DMX controller.


