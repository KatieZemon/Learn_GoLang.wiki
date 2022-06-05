GoLang for Beginners: https://www.youtube.com/watch?v=yyUHQIec83I
## Why Go?
- Infrastructure where apps are deployed changed in the last few years.  We now deploy to cloud where infra is scalable, dynamic, more capacity.
- Apps can now take advantage of this with multithreading (run tasks in parallel) to improve application speed.
- Concurrency issues needs to be handled by developers. Go was designed to make writing multithreading concurrent applications to take advantage of the new performant infrastructure much easier.  The main use case is writing applications that need to be very performant and would run on the modern, scaled, distributed servers typically on a cloud platform.

## Language characteristics
- Simplicity of syntax of python + speed and efficiency of C++
- Go is used on the back end side of apps like microservices of web apps or database services
- Many cloud technologies are written in go: Docker, K8s, Hashicorp Vault
- Simple syntax: easy to learn, read & write code.
- Fast build time, start up and run time
- Requires fewer resources like CPU and RAM to run
- Compiles into a single binary and you can run it on any OS


## Go Syntax and Core Concepts
- go mod init booking-app // generates go.mod file which describes project and version of go
- All code must belong in a package
- Need to define a starting point for the program. ie Need to define a main function:  
```
func main() { 
  fmt.Print("Hello World:)
}
```
- Variables and Constants: 
```
const conferenceName = "Go Conference" // Can use the value but can't change it. Go knows this is a variable type string
var conferenceTickets = 50 // Go knows this is a variable type integer.
fmt.Println("Welcome to", conferenceName, "booking application")
fmt.Printf("Wecome to %v booking application. We have %v tickets.\n", conferenceName, conferenceTickets) // Printf to print format data
```
- Variable data types: Strings, Integers, floating point type, 
```
var userName string // we don't know the value but we can define the type
var userTickets int // we don't know value but we can define type
fmt.Printf("userName is %T\n") // prints "string"
```
  - int can be different types  (uint8, uint16, uint32,...), 
```
conferenceName := "Go Conference" // Init and define value
```
## Scan to receive user input
```
var userName string
fmt.Println("Enter your first name: ")
`mt.Scan(&userName)
```
- Above code scans user input and saves the result as username
- &username: must use & (a pointer).  Pointer is a variable that points to the mem address that contains the value. When we pass it in as a pointer, the program will wait for user to insert value before moving forward.


## Arrays
```
var bookings = [50]string{} // Empty array. // Array type is a combination of the size (50) and the type of the elements it will contain (string)
var bookings2 = [50]string{"Nana", "Nicole", "Peter"} // Can initialize the array with stuff

bookings[0] = firstName + " " + lastName

//Print the array
fmt.Printf("The whole array: %v\n", bookings) //[Nana Janashia           ]
fmt.Printf("The first value: %v\n", bookings[0]) //Nana Janashia
fmt.Printf("Array type: %T\n", bookings) // [50]string
fmt.Printf("Array length: %v\n", len(bookings)) // 50
```

## Slices
- An abstraction of an array. It has a dynamic size.
```
var bookings []string
bookings = append(bookings, "Nana Janashia")
fmt.Printf("The whole slice: %v\n", bookings) // [Nana Janashia]
fmt.Printf("The first value: %v\n", bookings[0]) // Nana Janashia
fmt.Printf("Slice type: %T\n", bookings) // []string
fmt.Printf("Slice length: %v\n", len(bookings)) // 1


var bookings = []string{} // Alternative syntax for creating a slice:
bookings := []string {} // another alternative syntax

fmt.Println("All the bookings: %v\n", bookings) //Prints the full list 

```

## Loops
- Only have for loops with different types.
```
for {
 ... // Will continuously run until the full list is filled
}

// The above loop is the same as:
for true {
  ...
}


// You want for loop to run only as long as a specific condition is true
for remainingList > 0 {
 ...
} 
```

- For Each Loop
```
bookings = ["Nana lastname", "Tom Lastname", "Nicole Smith"]
firstNames := []string{}
for _, booking := range bookings { //Rather than "index", we don't use it so we use  underscore to indicate we're not using that variable
  var names = strings.Fields(booking) // convert the string into an array
  var firstName = names[0] // Grab the first word and store it
  firstNames = append(firstNames, firstName)
}
fmt.Printf("The first names: %v\n", firstNames

```

## If Else Statements
```
if remainingTickets == 0 {
  ...
}

// Alternatively
noTicketsRemaining := remainingTickets == 0
if noTicketsRemaining {
  ...
}

// If Else
if someVal {
  ...
} else if someVal {
  ...
} else {
  ...
}
  
```
## Switch Statement
```
city := "London"

switch city {
  case "New York":
  case "Singapore":
  case "London", "Hong Kong":
  default:
    fmt.Print("No valid city selected")
}
```
## More Functions
- isValidEmail := strings.Contains(email, "@")

## Functions in Go
```
func greetUsers(confName string, confTickets int)(string, string, string){ //second set of params is output values
  fmt.Printf("Welcome to %v booking application/n", confName)
  return "hello", "goodbye", "hi" //you can return multiple values in go
}

func main {
  myVal1, myVal2, myVal3 := greetUsers(conferenceName, numberOfTickets)
}
```
## Package level variables
- Instead of defining variables inside of main you can define them outside of main so that they're accessible to all functions
```
var conferenceName = "myName"

func main() {
... // You can use conferenceName here or in any function. The variable name must match what is defined outside of scope of main
}
```
- Bad practice to define variables globally like this.  You should ideally use local variables

## Packages
- You can split your code into multiple files (multiple packages).  Example, create "helper.go" file and store common functions there.
```
import {
   "fmt"
   "strings"
   "booking-app/helper"
}
```

## Maps
- Unique keys to values
```
// Create an empty map
var userData = make(map[string]string)
userData["firstName"] = firstName
userData["lastName"] = lastName
userData["email"] = email
userData["numberOfTickets"] = strconv.FormatUint(uint64(userTickets), 10) // take number and format it into a string

// Now bookings can be an empty slice of maps
var bookings = make([]map[string]string,0) // Initializing a list of maps whose initial size is 0
```

## Struct
```

type UserData struct { // we are creating a custom type called UserData
  firstName string
  lastName string
  email string
  numberOfTickets uint
}


var userData = UserData {
  firstName: firstName,
  lastName: lastName,
  email: email,
  numberOfTickets: numberOfTickets
}

var bookings = make([]UserData, 0) //bookings is now a list of structs. Initial size is 0
firstNames = append(firstNames, booking.firstName) // Can access firstName from the booking object
```

## Concurrency
```
import {
   "fmt",
   "time"
}

func sendTicket(userTickets uint, firstName string, lastName string, email string) {
  time.Sleep(10* time.Second) //Blocks application
  var ticket = fmt.Sprintf("%v tickets for %v %v", userTickets, firstName, lastName)
  fmt.Println("Sending ticket:\n %v \nto email address %v\n", ticket, email)
}
```

- When the sendTicket function is being executed, the application is blocked. This is not ideal if we have multiple users using the app. We need concurrency
- Benefit of Go is concurrency is easy to implement

```
bookTicket()
go sendTicket() //Go keyword - start a new subroutine so that we don't have to wait for bookTicket() to complete
```
- When the main thread is done, the application thread is done.  We can tell the main thread to wait for all threads to complete
```
var wg = sync.WaitGroup{}

func main() {
  bookTicket()
  wg.Add(1)
  go sendTicket()
  ...
  wg.Wait() // waits until all threads are done
}

func sendTicket() {
  wg.Done() // Says I'm done executing, you don't have to wait for me anymore  
}
```
- Add is increasing the number of counters counting threads to wait for. Done is decreasing that number
- You can implement concurrency in Java and other languages, but problem with that is the code is more complex and more overhead for initial configuration.  Takes longer to spin up new thread and it allocates more memory.
- Why is it different? Go spins up a "Green thread" which is an abstraction of an actual thread. IT is a Go Routine.  In Go we are interacting with high level Go routines rather than low level operating system threads. It is cheaper to create (light weight and less memory). Less overhead. That means you can use tens of thousands of threads fast which in other languages, it is not possible to do without  affecting the performance of the application.


