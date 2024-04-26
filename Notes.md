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
A scene defines the details about a section of the show.
