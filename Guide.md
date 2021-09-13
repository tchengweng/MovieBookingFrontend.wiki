# Installation
For local testing  
Visual Studio Code: https://code.visualstudio.com/   
React.js setup: https://reactjs.org/docs/create-a-new-react-app.html#create-react-app 

# Frontend Application
Application developed using React.Js and Visual Studio Code.  

## React.js
React.js was chosen for its ease of use and setup process.  
Initial React.js project created using [create-react-app].  

### React.js dependencies used
Project language: JavaScript
| Dependency | Uses |
| ------ | ------ |
| [React-Router] | Library for routing in React |
| [React-Slick] | React Carousel component |

## Page Layout
There are 3 main pages managed by React-Router.
| Dependency | Link format | Uses |
| ------ | ------ | ------ |
| AllMovies | /AllMovies | Displays all movies and screenings details |
| Screenings | /AllMovies/:screeningId | Display screening details and allow the user to select seats |
| Reserve | /Reserve | Display the user seat selection and form to key in the user's personal info. |

### AllMovies Page
Pulls relevant information from the backend and displays it using MovieSldier and MovieDetails React components.  

MovieSldier component makes use of [React-Slick] to display a carousel-style selector.  

MovieDetails displays all the screenings of the movie selected on the MovieSldier component.  
MovieDetails allows the user to select which screening to reserve tickets.

### Screenings Page
Pulls relevant information from the backend using the "screeningId" key on the /AllMovies/:screeningId link.  
Return to AllMovies page if "screeningId" is invalid.  

The screenings page allows users to select seats to reserve using MovieSeatSelector component.  
Users will not be able to select seats that are reserved by others.  

After one or more seats are selected, users will be able to advance to the reserve page via a "Reserve" button.  
Information about seats selected, screening details, and movie details are saved using **React Context** (SeatContextProvider.js).  

### Reserve page
Pulls relevant information from **React Context**.  
Return to AllMovies page if context information is invalid or incomplete.  

Users can fill in their names and email on the page.  
The "submit" button will be active only after the users have filled in their names and email.  

A POST request will be sent to the backend and the response will be displayed on the page.  
Possible Response Message
| Message|
| ------ |
| Seats successfully reserved, check your email for more details. |
| One or more seats are taken! Select other seats. |
| Failed to process request! |

## Reserve seat policy
Movie seats are reserved on a first come first serve basis. 

Reserve requests are handled by the backend (SpringBoot and MongoDB Altas Database).  
Data inconsistency is prevented by MongoDB atomic operations.  

# Heroku
The project was uploaded to Heroku via [Heroku Github integration].  

[Heroku]: <https://heroku.com/>
[React.js]: <https://reactjs.org/>
[Spring Boot]: <https://spring.io/>
[MongoDB]: <https://www.mongodb.com/>
[IntelliJ IDEA]: <https://www.jetbrains.com/idea/>
[wiki]: <https://github.com/tchengweng/MovieBookingFrontend/wiki>
[create-react-app]: <https://github.com/facebook/create-react-app>
[React-Router]: <https://reactrouter.com/>
[React-Slick]: <https://react-slick.neostack.com/>
[Heroku Github integration]:<https://devcenter.heroku.com/articles/github-integration>