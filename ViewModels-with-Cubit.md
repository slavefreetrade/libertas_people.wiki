View Models are representations of the state of a feature, without it being connected to the actual UI code. I have used Cubit in this app, but you could also use Bloc, RiverPod, Change Notifiers, the list goes on and on. 

Basically the View Models help keep UI code clean and only responsible for displaying views and accepting user interaction. 

Some simple states can be managed with Statefuly widgets.

Cubit and Bloc are basically the same thing. If you see Bloc anywhere, just know that it Bloc widgets work with Cubits. 

There is a HomeScreenCubit and Survey Cubit. They both manage the state for their respective feature.
