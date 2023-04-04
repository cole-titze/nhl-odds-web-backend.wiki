# Overview
This is a part of a larger project found [here](https://github.com/cole-titze/releases/wiki/NHL-Game-Predicting-Project).
The premise of this program is to take game odds and statistics and return them to the frontend. The frontend will then display the information.

# Architecture Diagram
<img width="531" alt="image" src="https://user-images.githubusercontent.com/95884122/229657391-444ec1a0-d66f-4a08-899c-2d931abcd84e.png">

This is the overall execution architecture of the program. WebApi has the endpoints that call into the business logic. The business logic layer calls to the data access layer to grab the team and game statistics. Finally, the WebApi layer converts these objects into view models for the frontend to consume. The entities are the objects shared by the layers.