# Show Files
Each show is defined in a show file.

    {
      "show":{
        "name":"name of the show",
        "scenes":[
          {
            "name":"name of the scene"
          }
        ]
      }
    }

## Scenes
Each scene defines details about the current. The order that scenes are represented in the `scenes` array in the `show` object i significant. The first scene is index 0; the **ambient** scene. Each subsequent scene is a triggered scene corresponding the controller's input definition. The scene at index 1 corresponds to the controller's input #1.