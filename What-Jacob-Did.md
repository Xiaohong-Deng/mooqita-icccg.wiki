Jacob is the one who contributed the very first ActionCable involved feature to this project, which is the game-waiting-room feature. The control flow with AC involved is more complicated than what typically happens in Rails applications.

## The Control Flow for game-waiting-room

The control flow is initiated by clikcing the button **Play Game**, sending a http request. Next I will explain each component the control is passed through along the way, until it hits the very first page in the gaming cycle.

### game_waiting_room_controller.rb

By default, no index method means render `index.html.erb`. `authenticate_user!` is a method provided by `devise`

### view/game_waiting_room/index.html.erb

In this file, there is just one piece of javascript code. Its duty is to call the subscription function to let the user to subscribe **GameWaitingRoomChannel**. The subscription function is in a javascript file in side asset pipeline folders. This cause the js file to be loaded on every page. So if we directly subscribe there, we are letting authenticated users subscribe to **GameWaitingRoomChannel** on every page in the app. The action of subscribing is calling `App.cable.subscriptions.create` which create a subscription instance.

###