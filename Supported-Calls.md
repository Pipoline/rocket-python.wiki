Rocket-Python supports certain calls from the [Rocketchat API](https://rocket.chat/docs/developer-guides/rest-api/).


Documentation below assumes you have initialized an API object with proper settings:

```python
from rocketchat.api import RocketChatAPI

api = RocketChatAPI(settings=my_settings_dict)
```


### List of Public Rooms

```python

rooms = api.get_public_rooms()
```


### Send a message

```python
api.send_message('123212', 'Test message')
```