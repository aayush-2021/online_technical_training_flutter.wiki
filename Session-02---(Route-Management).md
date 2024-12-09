
1. Navigator API
   - The `Navigator` API in Flutter is used to manage a stack of routes in the app.

   Navigation Methods:
   - push
     - Adds a new route onto the stack.
     - Example:
    
      `Navigator.push(
         context,
         MaterialPageRoute(builder: (context) => SecondPage()),
       );`
       
   -  pop
     - Removes the top route from the stack.
     - Example:
             `Navigator.pop(context);`
       
   -  pushReplacement
     - Replaces the current route with a new one.
     - Example:
       
      ` Navigator.pushReplacement(`
         `context,`
         `MaterialPageRoute(builder: (context) => SecondPage()),`
       `);`
       
   -  pushAndRemoveUntil
     - Pushes a new route and removes all previous routes until a condition is met.
     
   -  popUntil
     - Pops routes until a specific condition is met.
     - Example:
 
       `Navigator.popUntil(context, ModalRoute.withName('/home'));`
      

2. GoRouter 
   - The `GoRouter` provides a declarative way to define app routes and handle navigation.
   - Why GoRouter?
     - Simplifies navigation by providing a central routing configuration.
     - Supports deep linking for better integration with web and mobile apps.
     - Enables dynamic and conditional routing.

   Benefits of GoRouter:
   - Declarative routing for better maintainability.
   - Deep linking and parameterized routes.
   - Easy to manage navigation state.

   Basic Structure of Router Class Using GoRouter:
   import 'package:go_router/go_router.dart';
   import 'package:flutter/material.dart';

   final GoRouter router = GoRouter(
     routes: <GoRoute>[
       GoRoute(
         path: '/',
         builder: (BuildContext context, GoRouterState state) {
           return HomePage();
         },
       ),
       GoRoute(
         path: '/details',
         builder: (BuildContext context, GoRouterState state) {
           return DetailsPage();
         },
       ),
     ],
   );
   


