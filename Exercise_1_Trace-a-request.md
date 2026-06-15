STEP 1 - Take an address apart
Given http://localhost:8080/api/games, name each piece: which part is the
protocol, which is the machine, and which is the program (the port). Then explain what
127.0.0.1 has to do with localhost.

<u>**ANSWER:**</u>
The Protocol : http

The Machine: localhost

The Program/Port: 8080/api/games



STEP 2 - Follow a name to a number
You type google. com into a browser. In your own words, list the steps that turn that
name into a request reaching the right machine, and say exactly where DNS fits in.
Which everyday thing plays the role of "the contact list"?

<u>**ANSWER:**</u>

Domain Name System (DNS) helps look up the numbers for that IP address then hands it back and so a REAL request is sent to the IP to be used.

if you scroll through contact liust in your phone you see there name only but behind the scene is their number to that exact phone number.




STEP 3 - Why two numbers, not one
A request that carried only an IP address (no port) would reach the right machine but
not the right program. Using the apartment-building analogy, explain why a complete
address needs both. Then name the two ports you'll use this week and what listens on
each.

<u>**ANSWER:**</u>
The Reason it needs two number is becasue the port number will help identify which program on the machine the request is for 

Ports: 8080 

Port: 3306

the IP will get us to the right place but the port number will choose the right program



STEP 4 - Predict an error
Your app is already running on port 8080, and you start a second copy. Predict what
happens and why, using what you learned about binding and listening.
