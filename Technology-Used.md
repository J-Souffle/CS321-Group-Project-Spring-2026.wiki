## Tools Used:
**[React](https://react.dev/)** - library

**[Material UI](http://mui.com/material-ui/getting-started/)** - add-on library, mainly for styling and UI elements

**[Supabase](https://supabase.com/docs/guides/getting-started/quickstarts/reactjs)** - database framework

**[Next.js](http://nextjs.org/docs)** - full-stack framework

**[Node.js](https://nodejs.org/en/about)** - runtime environment

## How they were used:

Our project uses Next.js as the front-end full-stack framework, with the addition of Material UI library for styling and adding user interface components.  We also used Supabase for the implementation of our database, and github to manage our project.

Next.js uses React components to build the application project, and provides a development server that updates with any change made to the code.  It relies on node.js for the runtime environment and additional packages.  Material UI provides an additional library that makes it easier to implement User Interface elements within the application.  Supabase was used to implement a database, adding the ability for our application to save, retrieve, and update specified data. 

## Design Patterns:
In terms of design patterns, we used the Singleton Design Pattern, in which multiple components use the same instance of a certain component.  This was mainly used for the client component, where different data components would use the same instance of the client  to access the database. 

An iterator design pattern was also used, especially when displaying data from the database onto the application screen for the user to view. A built in function was used where each item in the list is accessed, and may be called or modified. It functions similarly as a for-each loop using a Java iterator. 

A facade design pattern also was useful when implementing actions pertaining to the database. Needed database libraries were obtained and a client component was defined.  It helps process the data and prevent repeating code. 

We tried following the Layered Software Architecture Model by designing our React components so that they are in files based on what layer they pertain to.  For example, components pertaining to the database were separated into a user-data file, while components that govern how information is displayed were separated into a components file.  
