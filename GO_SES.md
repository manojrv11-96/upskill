# Go Interview Preparation Guide

## 1. Arrays and Slices Difference

### Arrays
- **Fixed size**: Size is part of the type definition
- **Value type**: Arrays are copied when passed to functions
- **Stack allocated**: Arrays are typically stored on the stack
- **Syntax**: `[size]Type`

```go
var arr [5]int           // Array of 5 integers
arr := [3]string{"a", "b", "c"}  // Array with initialization
```

### Slices
- **Dynamic size**: Can grow and shrink at runtime
- **Reference type**: Slices are backed by an underlying array
- **Passed by reference**: More efficient for function parameters
- **Syntax**: `[]Type` (no size)

```go
var slice []int          // Nil slice
slice := []int{1, 2, 3}  // Slice literal
slice := make([]int, 5, 10)  // Capacity 10, length 5
```

### Key Differences

| Feature | Array | Slice |
|---------|-------|-------|
| Size | Fixed | Dynamic |
| Pass Type | Pass by Value (entire array copied) | Pass by Value (only header - 24 bytes) |
| Copying | Full copy (expensive!) | Shallow copy of header only (cheap!) |
| Function parameter | Less efficient | More efficient |
| Memory allocation | Stack | Heap (underlying array) |
| Comparison | Can use `==` | Cannot use `==` |
| Data Modification | Changes don't affect caller | Changes DO affect caller (pointer to same data) |
| Resize in function | Doesn't affect caller | Doesn't affect caller's slice (but does affect data) |

### Slice Structure (Internal)
```go
type SliceHeader struct {
    Data uintptr     // Pointer to array
    Len  int         // Current length
    Cap  int         // Capacity
}
```

### Real-world Example
```go
// ARRAYS - Passed by VALUE (entire array copied)
func modifyArray(arr [5]int) {
    arr[0] = 999  // Only modifies the COPY
}

func main() {
    original := [5]int{1, 2, 3, 4, 5}
    modifyArray(original)
    fmt.Println(original)  // [1 2 3 4 5] - UNCHANGED!
}

// SLICES - Header passed by value, but points to SAME underlying array
func modifySlice(slice []int) {
    slice[0] = 999  // Modifies the SHARED underlying array
    slice = append(slice, 100)  // Doesn't affect caller's slice
}

func main() {
    original := []int{1, 2, 3, 4, 5}
    modifySlice(original)
    fmt.Println(original)  // [999 2 3 4 5] - CHANGED! (but not appended)
}

// Why this matters:
func processData(arr [10]int) {}      // Copies entire array (10*8=80 bytes on 64-bit)
func processData(slice []int) {}      // Copies only header (24 bytes on 64-bit)
                                       // Header = pointer (8) + len (8) + cap (8)

// Slices are preferred for:
// - Variable-length data
// - Function parameters (efficient)
// - Collections that grow/shrink
```

---

## 2. Defer Function and Real-world Use Cases

### What is Defer?
- Defers the execution of a function until the surrounding function returns
- Executes in LIFO (Last In, First Out) order
- Useful for cleanup operations

### Syntax
```go
defer function()

func example() {
    defer fmt.Println("3")
    defer fmt.Println("2")
    fmt.Println("1")
}
// Output: 1, 2, 3
```

### Real-world Use Cases

#### 1. File Handling
```go
func readFile(filename string) ([]byte, error) {
    file, err := os.Open(filename)
    if err != nil {
        return nil, err
    }
    defer file.Close()  // Guarantees closure
    
    return ioutil.ReadAll(file)
}
```

#### 2. Database Connections
```go
func queryDatabase() {
    db, err := sql.Open("mysql", "user:password@/dbname")
    if err != nil {
        log.Fatal(err)
    }
    defer db.Close()
    
    // Perform database operations
}
```

#### 3. Mutex Locks
```go
func criticalSection(m *sync.Mutex) {
    m.Lock()
    defer m.Unlock()  // Ensures unlock even if panic occurs
    
    // Protected code
}
```

#### 4. HTTP Client
```go
func makeRequest(url string) {
    resp, err := http.Get(url)
    if err != nil {
        log.Fatal(err)
    }
    defer resp.Body.Close()  // Cleanup resources
    
    body, _ := ioutil.ReadAll(resp.Body)
}
```

#### 5. Recovery from Panics
```go
func safeFunction() {
    defer func() {
        if r := recover(); r != nil {
            fmt.Println("Recovered from panic:", r)
        }
    }()
    
    // Potentially panicking code
    panic("something went wrong")
}
```

#### 6. Logging and Tracing
```go
func traceFunction(name string) func() {
    fmt.Println("Entering", name)
    return func() {
        fmt.Println("Exiting", name)
    }
}

func example() {
    defer traceFunction("example")()
    // Do work
}
```

### Important Points
- Defer executes even if function returns early or panics
- Arguments to deferred functions are evaluated immediately
- Deferred functions can modify named return values

---

## 3. Goroutines: What They Are and How They Differ from Threads

### What is a Goroutine?
- Lightweight concurrent execution managed by the Go runtime
- Thousands or millions can run simultaneously
- Multiplexed onto OS threads (M:N scheduling)
- Green threads or user-level threads

### Goroutines vs Threads

| Aspect | Goroutines | OS Threads |
|--------|-----------|-----------|
| Creation | Lightweight (KB) | Heavy (MB) |
| Count | Millions possible | Limited (thousands) |
| Scheduling | Go runtime | OS kernel |
| Context switch | Fast | Expensive |
| Synchronization | Channels | Mutex/locks |
| Memory | Efficient | High overhead |
| CPU usage | Efficient | More overhead |

### Creating Goroutines
```go
go functionName()

// Example
func main() {
    go printNumbers()
    go printLetters()
    time.Sleep(2 * time.Second)  // Wait for goroutines
}
```

### Goroutine Execution Model
```
┌─────────────────────────────────────┐
│     Go Runtime (Scheduler)          │
├─────────────────────────────────────┤
│  P (Processor)  P  P  ...          │
│  ├─ G (Goroutine)                  │
│  ├─ G                              │
│  └─ G                              │
└─────────────────────────────────────┘
     ↓        ↓       ↓
┌──────┐┌──────┐┌──────┐
│  M   ││  M   ││  M   │  (OS Threads)
└──────┘└──────┘└──────┘
```

### Key Differences Explained

#### Thread Example (Heavy)
```go
// OS Thread - Each requires ~1-2 MB
for i := 0; i < 10000; i++ {
    go thread.Start(work)  // Expensive!
}
```

#### Goroutine Example (Lightweight)
```go
// Goroutine - Each requires ~2 KB
for i := 0; i < 10000; i++ {
    go work()  // Efficient!
}
```

### Real-world Benefit
```go
// Server handling 100,000 concurrent connections
func handleConnections() {
    for {
        conn, _ := listener.Accept()
        go handleClient(conn)  // Creates goroutine, not thread
    }
}
// With OS threads: Would crash (not enough memory)
// With goroutines: Handles easily
```

---

## 4. Communication Between Goroutines

### Method 1: Channels
**Safest and most recommended**

#### Unbuffered Channels
```go
func main() {
    ch := make(chan string)
    
    go func() {
        ch <- "Hello"  // Send
    }()
    
    message := <-ch  // Receive
    fmt.Println(message)  // Hello
}
```

#### Buffered Channels
```go
ch := make(chan int, 5)  // Buffer size 5

ch <- 1
ch <- 2
// No goroutine needed, buffer holds values
```

#### Bidirectional Communication
```go
func worker(ch chan string) {
    message := <-ch
    fmt.Println("Received:", message)
    ch <- "Done"
}

func main() {
    ch := make(chan string)
    go worker(ch)
    
    ch <- "Start"
    response := <-ch
    fmt.Println(response)
}
```

### Method 2: WaitGroup
**For synchronization without data exchange**

```go
func main() {
    var wg sync.WaitGroup
    
    wg.Add(3)
    
    go func() {
        defer wg.Done()
        fmt.Println("Task 1")
    }()
    
    go func() {
        defer wg.Done()
        fmt.Println("Task 2")
    }()
    
    go func() {
        defer wg.Done()
        fmt.Println("Task 3")
    }()
    
    wg.Wait()  // Wait for all to complete
}
```

### Method 3: Mutex (Shared Memory)
**Less preferred, but sometimes necessary**

```go
type Counter struct {
    mu    sync.Mutex
    value int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()
    c.value++
}
```

### Method 4: Select Statement
**Multiplexing multiple channels**

```go
func main() {
    ch1 := make(chan string)
    ch2 := make(chan string)
    
    go func() {
        time.Sleep(1 * time.Second)
        ch1 <- "one"
    }()
    
    go func() {
        time.Sleep(2 * time.Second)
        ch2 <- "two"
    }()
    
    for i := 0; i < 2; i++ {
        select {
        case msg1 := <-ch1:
            fmt.Println("Received:", msg1)
        case msg2 := <-ch2:
            fmt.Println("Received:", msg2)
        }
    }
}
```

### Best Practices
- Use channels for communication (CSP model)
- Use WaitGroup for synchronization
- Avoid shared memory with mutexes when possible
- "Share memory by communicating, don't communicate by sharing memory"

---

## 5. Context Package in Go

### What is Context?
- Carries deadlines, cancellation signals, and request-scoped values
- Used to manage goroutine lifecycle
- Essential for timeouts, cancellation, and graceful shutdown

### Types of Context

#### 1. Background Context
```go
ctx := context.Background()
// Root context, never cancelled
```

#### 2. TODO Context
```go
ctx := context.TODO()
// Placeholder when unclear which context to use
```

#### 3. WithCancel
```go
ctx, cancel := context.WithCancel(context.Background())
defer cancel()

go func() {
    select {
    case <-ctx.Done():
        fmt.Println("Cancelled")
    }
}()

// Cancel from outside
cancel()
```

#### 4. WithTimeout
```go
ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
defer cancel()

select {
case <-ctx.Done():
    fmt.Println("Timeout or cancelled:", ctx.Err())
case <-time.After(3*time.Second):
    fmt.Println("Work completed")
}
```

#### 5. WithDeadline
```go
deadline := time.Now().Add(10 * time.Second)
ctx, cancel := context.WithDeadline(context.Background(), deadline)
defer cancel()
```

#### 6. WithValue
```go
type key string
const userKey key = "user"

ctx := context.WithValue(context.Background(), userKey, "john")
user := ctx.Value(userKey)  // "john"
```

### Real-world HTTP Example
```go
func fetchData(ctx context.Context, url string) ([]byte, error) {
    req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
    
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()
    
    return ioutil.ReadAll(resp.Body)
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    
    data, err := fetchData(ctx, "https://example.com/api")
    if err != nil {
        fmt.Println("Failed:", err)
    }
}
```

### Key Rules
1. Context should be first parameter in functions
2. Don't store Context in structs
3. Pass context explicitly through call chain
4. Check `ctx.Done()` regularly
5. Use `ctx.Err()` to determine cancellation reason

---

## 6. Receiver Functions in Go

### What are Receiver Functions?
- Methods that have a receiver between `func` keyword and method name
- Receiver can be value or pointer
- Enables OOP-style programming in Go

### Syntax
```go
func (receiver Type) MethodName() ReturnType {
    // Method body
}
```

### Value Receiver
```go
type Circle struct {
    radius float64
}

// Value receiver - operates on copy
func (c Circle) Area() float64 {
    return math.Pi * c.radius * c.radius
}

func (c Circle) Circumference() float64 {
    return 2 * math.Pi * c.radius
}

func main() {
    circle := Circle{radius: 5}
    fmt.Println(circle.Area())         // 78.54
    fmt.Println(circle.Circumference()) // 31.42
}
```

### Pointer Receiver
```go
type Account struct {
    balance float64
}

// Pointer receiver - modifies original
func (a *Account) Deposit(amount float64) {
    a.balance += amount
}

func (a *Account) Withdraw(amount float64) error {
    if amount > a.balance {
        return errors.New("insufficient funds")
    }
    a.balance -= amount
    return nil
}

func main() {
    acc := &Account{balance: 100}
    acc.Deposit(50)
    fmt.Println(acc.balance)  // 150
}
```

### Value vs Pointer Receiver

| Aspect | Value Receiver | Pointer Receiver |
|--------|---|---|
| Modification | No (works on copy) | Yes (modifies original) |
| Memory | Copied | Not copied |
| Use Case | Reads only | Reads and writes |
| Nil Receiver | Not possible | Possible |

### Important Rules
```go
// If you define pointer receivers, Go allows calling on values too
type User struct {
    name string
}

func (u *User) SetName(name string) {
    u.name = name
}

var u User
u.SetName("John")  // Go automatically converts to &u
```

### Real-world Example
```go
type Database struct {
    conn *sql.DB
}

// Pointer receiver - needs to modify/use connection
func (db *Database) Query(sql string) (*sql.Rows, error) {
    return db.conn.Query(sql)
}

func (db *Database) Close() error {
    return db.conn.Close()
}

// Value receiver - read-only data
func (db Database) Stats() string {
    return "Database connection info"
}
```

---

## 7. Polymorphism in Go

### How Go Implements Polymorphism
- Through **interfaces**, not class inheritance
- Implicit interface implementation
- Composition over inheritance

### Interface-based Polymorphism
```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type FileReader struct {
    filename string
}

// Implement Reader for FileReader
func (f *FileReader) Read(p []byte) (n int, err error) {
    // Implementation
    return len(p), nil
}

type NetworkReader struct {
    url string
}

// Implement Reader for NetworkReader
func (n *NetworkReader) Read(p []byte) (n int, err error) {
    // Different implementation
    return len(p), nil
}

// Polymorphic function
func ProcessReader(r Reader) {
    data := make([]byte, 1024)
    r.Read(data)
}

func main() {
    file := &FileReader{filename: "data.txt"}
    network := &NetworkReader{url: "https://example.com"}
    
    ProcessReader(file)      // Works with FileReader
    ProcessReader(network)   // Works with NetworkReader
}
```

### Real-world Example: Payment Processing
```go
type PaymentProcessor interface {
    Process(amount float64) error
    Refund(amount float64) error
}

type CreditCard struct {
    cardNumber string
}

func (cc *CreditCard) Process(amount float64) error {
    fmt.Printf("Processing $%.2f with credit card\n", amount)
    return nil
}

func (cc *CreditCard) Refund(amount float64) error {
    fmt.Printf("Refunding $%.2f to credit card\n", amount)
    return nil
}

type PayPal struct {
    email string
}

func (p *PayPal) Process(amount float64) error {
    fmt.Printf("Processing $%.2f with PayPal\n", amount)
    return nil
}

func (p *PayPal) Refund(amount float64) error {
    fmt.Printf("Refunding $%.2f via PayPal\n", amount)
    return nil
}

// Polymorphic function
func ProcessPayment(processor PaymentProcessor, amount float64) error {
    return processor.Process(amount)
}

func main() {
    cc := &CreditCard{cardNumber: "1234-5678"}
    paypal := &PayPal{email: "user@example.com"}
    
    ProcessPayment(cc, 100)      // Uses CreditCard implementation
    ProcessPayment(paypal, 50)   // Uses PayPal implementation
}
```

### Interface Composition
```go
type Reader interface {
    Read(p []byte) (n int, err error)
}

type Closer interface {
    Close() error
}

type ReadCloser interface {
    Reader
    Closer
}

type File struct {
    name string
}

func (f *File) Read(p []byte) (n int, err error) {
    return len(p), nil
}

func (f *File) Close() error {
    return nil
}

// File now implements ReadCloser implicitly
```

---

## 8. Direct Instance of Inheritance in Go

### Go Does NOT Have Inheritance
- No `class` keyword
- No `extends` or `inherits` keywords
- Uses **composition and embedding** instead

### Embedding (Composition)
```go
type Animal struct {
    name string
    age  int
}

func (a *Animal) Eat() {
    fmt.Println(a.name, "is eating")
}

// Dog "inherits" from Animal through embedding
type Dog struct {
    Animal  // Embedded field (composition)
    breed   string
}

func (d *Dog) Bark() {
    fmt.Println(d.name, "is barking")
}

func main() {
    dog := &Dog{
        Animal: Animal{name: "Buddy", age: 5},
        breed:  "Golden Retriever",
    }
    
    // Can access Animal methods
    dog.Eat()   // "Buddy is eating"
    dog.Bark()  // "Buddy is barking"
}
```

### Method Overriding (Shadowing)
```go
type Animal struct {
    name string
}

func (a *Animal) Speak() {
    fmt.Println(a.name, "makes a sound")
}

type Cat struct {
    Animal
}

// Override/Shadow the Speak method
func (c *Cat) Speak() {
    fmt.Println(c.name, "meows")
}

func main() {
    cat := &Cat{Animal: Animal{name: "Whiskers"}}
    cat.Speak()           // "Whiskers meows"
    cat.Animal.Speak()    // "Whiskers makes a sound"
}
```

### Why Composition Over Inheritance?

```go
// ❌ Bad (if Go had inheritance)
// class Dog extends Animal { }

// ✅ Good (Go way - Composition)
type Dog struct {
    Animal
    breed string
}

// Benefits:
// - Flexible (can embed multiple types)
// - Explicit (clear what behavior comes from where)
// - No tight coupling
// - Easier to test and maintain
```

### Multiple Composition
```go
type Swimmer interface {
    Swim()
}

type Bird struct {
    name string
}

func (b *Bird) Fly() {
    fmt.Println(b.name, "is flying")
}

type Duck struct {
    Bird
}

func (d *Duck) Swim() {
    fmt.Println(d.name, "is swimming")
}

func main() {
    duck := &Duck{Bird: Bird{name: "Donald"}}
    duck.Fly()    // From Bird
    duck.Swim()   // From Duck
}
```

---

## 9. How Goroutines are Used in Your API

### API Server with Goroutines
```go
func main() {
    router := http.NewServeMux()
    
    // Each request is handled in a separate goroutine
    router.HandleFunc("/users", handleUsers)
    router.HandleFunc("/posts", handlePosts)
    router.HandleFunc("/comments", handleComments)
    
    server := &http.Server{
        Addr:    ":8080",
        Handler: router,
    }
    
    // Graceful shutdown
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGTERM, syscall.SIGINT)
    
    go func() {
        <-sigChan
        server.Shutdown(context.Background())
    }()
    
    server.ListenAndServe()
}

func handleUsers(w http.ResponseWriter, r *http.Request) {
    // This runs in its own goroutine automatically
    // Can use goroutines for parallel operations
    
    usersChan := make(chan []User)
    go fetchUsersFromDB(usersChan)
    
    users := <-usersChan
    json.NewEncoder(w).Encode(users)
}
```

### Concurrent Database Queries
```go
func handleDashboard(w http.ResponseWriter, r *http.Request) {
    ctx, cancel := context.WithTimeout(r.Context(), 5*time.Second)
    defer cancel()
    
    usersChan := make(chan *User)
    postsChan := make(chan []Post)
    errorChan := make(chan error, 2)
    
    // Fetch in parallel
    go func() {
        user, err := fetchUser(ctx)
        if err != nil {
            errorChan <- err
            return
        }
        usersChan <- user
    }()
    
    go func() {
        posts, err := fetchPosts(ctx)
        if err != nil {
            errorChan <- err
            return
        }
        postsChan <- posts
    }()
    
    // Collect results
    dashboard := Dashboard{}
    for i := 0; i < 2; i++ {
        select {
        case user := <-usersChan:
            dashboard.User = user
        case posts := <-postsChan:
            dashboard.Posts = posts
        case err := <-errorChan:
            http.Error(w, err.Error(), 500)
            return
        case <-ctx.Done():
            http.Error(w, "Timeout", 408)
            return
        }
    }
    
    json.NewEncoder(w).Encode(dashboard)
}
```

### Worker Pool Pattern
```go
type Job struct {
    ID    int
    Data  interface{}
}

type Worker struct {
    id   int
    jobs chan Job
}

func (w *Worker) Work() {
    for job := range w.jobs {
        fmt.Printf("Worker %d processing job %d\n", w.id, job.ID)
        // Process job
    }
}

func main() {
    numWorkers := 5
    jobs := make(chan Job, 100)
    
    // Create worker pool
    for i := 0; i < numWorkers; i++ {
        worker := &Worker{id: i, jobs: jobs}
        go worker.Work()
    }
    
    // Submit jobs from HTTP requests
    http.HandleFunc("/submit", func(w http.ResponseWriter, r *http.Request) {
        job := Job{ID: rand.Intn(1000), Data: r.FormValue("data")}
        jobs <- job
        w.WriteHeader(http.StatusAccepted)
    })
    
    http.ListenAndServe(":8080", nil)
}
```

---

## 10. Go Architecture Designs

### 1. Hexagonal Architecture (Ports & Adapters)
```
┌─────────────────────────────────────┐
│    External Systems/UI              │
└────────────┬────────────────────────┘
             │
        ┌────▼─────┐
        │ Adapters  │
        │ (HTTP,DB) │
        └────┬─────┘
             │
    ┌────────▼──────────┐
    │  Business Logic   │
    │   (Use Cases)     │
    └────────┬──────────┘
             │
        ┌────▼─────┐
        │ Ports    │
        │ (Interfaces)
        └──────────┘
```

**Example:**
```go
// Domain
type User struct {
    ID   int
    Name string
}

// Port (Interface)
type UserRepository interface {
    Save(ctx context.Context, user *User) error
    FindByID(ctx context.Context, id int) (*User, error)
}

// Adapter (Implementation)
type MySQLUserRepository struct {
    db *sql.DB
}

func (r *MySQLUserRepository) Save(ctx context.Context, user *User) error {
    _, err := r.db.ExecContext(ctx, "INSERT INTO users...", user.ID, user.Name)
    return err
}

// Use Case
type CreateUserUseCase struct {
    repo UserRepository
}

func (uc *CreateUserUseCase) Execute(ctx context.Context, name string) (*User, error) {
    user := &User{Name: name}
    err := uc.repo.Save(ctx, user)
    return user, err
}
```

### 2. Clean Architecture
```
┌──────────────────────────────────────────┐
│   Presentation/Handlers                  │
│   (HTTP, gRPC, CLI)                      │
└──────────┬───────────────────────────────┘
           │
┌──────────▼────────────────────────────────┐
│   Use Cases/Application                   │
│   (Business Logic Orchestration)          │
└──────────┬───────────────────────────────┘
           │
┌──────────▼────────────────────────────────┐
│   Entities/Domain                         │
│   (Core Business Rules)                   │
└──────────┬───────────────────────────────┘
           │
┌──────────▼────────────────────────────────┐
│   Frameworks & Drivers                    │
│   (DB, Cache, External APIs)              │
└──────────────────────────────────────────┘
```

### 3. Layered Architecture
```
┌─────────────────────────┐
│   HTTP Handlers         │
├─────────────────────────┤
│   Service Layer         │
│   (Business Logic)      │
├─────────────────────────┤
│   Repository Layer      │
│   (Data Access)         │
├─────────────────────────┤
│   Database Driver       │
└─────────────────────────┘
```

**Example:**
```go
// Handler Layer
func (h *UserHandler) CreateUser(w http.ResponseWriter, r *http.Request) {
    var req CreateUserRequest
    json.NewDecoder(r.Body).Decode(&req)
    
    user, err := h.service.CreateUser(r.Context(), req.Name)
    json.NewEncoder(w).Encode(user)
}

// Service Layer
type UserService struct {
    repo UserRepository
}

func (s *UserService) CreateUser(ctx context.Context, name string) (*User, error) {
    user := &User{Name: name}
    return user, s.repo.Save(ctx, user)
}

// Repository Layer
type UserRepository struct {
    db *sql.DB
}

func (r *UserRepository) Save(ctx context.Context, user *User) error {
    _, err := r.db.ExecContext(ctx, "INSERT INTO users...", user.Name)
    return err
}
```

### 4. Microservices Architecture
```
┌──────────────┐
│   API        │
│   Gateway    │
└──────┬───────┘
       │
   ┌───┴────┬──────────┬──────────┐
   │        │          │          │
┌──▼──┐ ┌──▼──┐ ┌──▼──┐ ┌──▼──┐
│User │ │Post │ │Auth │ │Order│
│Svc  │ │Svc  │ │Svc  │ │Svc  │
└──┬──┘ └──┬──┘ └──┬──┘ └──┬──┘
   │       │      │       │
   └───┬───┴──┬───┴───┬───┘
       │      │       │
    ┌──▼─┐ ┌─▼──┐ ┌──▼─┐
    │DB1 │ │DB2 │ │DB3 │
    └────┘ └────┘ └────┘
```

### 5. MVC (Model-View-Controller)
```go
// Model
type Product struct {
    ID    int
    Name  string
    Price float64
}

// Controller
func (c *ProductController) GetProduct(w http.ResponseWriter, r *http.Request) {
    id := r.URL.Query().Get("id")
    product, err := c.model.GetByID(id)
    c.view.RenderJSON(w, product)
}

// View
type JSONView struct{}

func (v *JSONView) RenderJSON(w http.ResponseWriter, data interface{}) {
    json.NewEncoder(w).Encode(data)
}
```

---

## 11. Handling Multiple Unused/Open API Connections in Goroutines

### Problem
Multiple goroutines opening connections but not properly closing them leads to:
- Resource leaks
- File descriptor exhaustion
- Memory leaks

### Solution 1: Connection Pooling
```go
type ConnectionPool struct {
    mu          sync.Mutex
    connections chan *Connection
    factory     func() (*Connection, error)
    maxSize     int
    size        int
}

func NewConnectionPool(maxSize int, factory func() (*Connection, error)) *ConnectionPool {
    return &ConnectionPool{
        connections: make(chan *Connection, maxSize),
        factory:     factory,
        maxSize:     maxSize,
    }
}

func (cp *ConnectionPool) Get(ctx context.Context) (*Connection, error) {
    cp.mu.Lock()
    if cp.size < cp.maxSize {
        cp.size++
        cp.mu.Unlock()
        
        conn, err := cp.factory()
        if err != nil {
            cp.mu.Lock()
            cp.size--
            cp.mu.Unlock()
            return nil, err
        }
        return conn, nil
    }
    cp.mu.Unlock()
    
    select {
    case conn := <-cp.connections:
        return conn, nil
    case <-ctx.Done():
        return nil, ctx.Err()
    }
}

func (cp *ConnectionPool) Return(conn *Connection) {
    select {
    case cp.connections <- conn:
    default:
        cp.mu.Lock()
        cp.size--
        cp.mu.Unlock()
        conn.Close()
    }
}
```

### Solution 2: Defer and Context
```go
func makeAPICall(ctx context.Context, url string) ([]byte, error) {
    req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
    resp, err := http.DefaultClient.Do(req)
    if err != nil {
        return nil, err
    }
    defer resp.Body.Close()  // Ensures closure
    
    return ioutil.ReadAll(resp.Body)
}

func main() {
    ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
    defer cancel()
    
    urls := []string{"https://api1.com", "https://api2.com", "https://api3.com"}
    resultsChan := make(chan []byte, len(urls))
    
    for _, url := range urls {
        go func(u string) {
            data, err := makeAPICall(ctx, u)
            if err == nil {
                resultsChan <- data
            }
        }(url)
    }
    
    // Collect results
    for i := 0; i < len(urls); i++ {
        select {
        case result := <-resultsChan:
            fmt.Println("Got:", len(result), "bytes")
        case <-ctx.Done():
            return
        }
    }
}
```

### Solution 3: Semaphore for Concurrency Control
```go
type Semaphore struct {
    semaChan chan struct{}
}

func NewSemaphore(maxConcurrent int) *Semaphore {
    return &Semaphore{
        semaChan: make(chan struct{}, maxConcurrent),
    }
}

func (s *Semaphore) Acquire() {
    s.semaChan <- struct{}{}
}

func (s *Semaphore) Release() {
    <-s.semaChan
}

func main() {
    sem := NewSemaphore(5)  // Max 5 concurrent connections
    
    for i := 0; i < 100; i++ {
        go func(id int) {
            sem.Acquire()
            defer sem.Release()
            
            // Make API call (only 5 at a time)
            resp, _ := http.Get("https://api.example.com")
            defer resp.Body.Close()
        }(i)
    }
}
```

### Solution 4: WaitGroup with Proper Cleanup
```go
func main() {
    var wg sync.WaitGroup
    
    // Semaphore to limit concurrent goroutines
    sem := make(chan struct{}, 10)
    
    for i := 0; i < 100; i++ {
        wg.Add(1)
        
        go func(id int) {
            defer wg.Done()
            
            sem <- struct{}{}        // Acquire
            defer func() { <-sem }() // Release
            
            // Make connection
            resp, err := http.Get("https://api.example.com")
            if err != nil {
                log.Printf("Error in goroutine %d: %v", id, err)
                return
            }
            defer resp.Body.Close()
            
            // Process response
            body, _ := ioutil.ReadAll(resp.Body)
            fmt.Printf("Goroutine %d got %d bytes\n", id, len(body))
        }(i)
    }
    
    wg.Wait()
    fmt.Println("All connections closed")
}
```

---

## 12. Simple Program: Writing to and Reading from Channel

### Basic Channel Example
```go
package main

import (
    "fmt"
)

func main() {
    // Create channel
    ch := make(chan string)
    
    // Writer goroutine
    go func() {
        ch <- "Hello"
        ch <- "World"
        close(ch)  // Important: signal no more data
    }()
    
    // Reader goroutine
    for message := range ch {
        fmt.Println("Received:", message)
    }
    
    fmt.Println("Done")
}
// Output:
// Received: Hello
// Received: World
// Done
```

### Buffered Channel with Timeout
```go
package main

import (
    "fmt"
    "time"
)

func main() {
    // Buffered channel (capacity 3)
    ch := make(chan int, 3)
    
    // Writers
    go func() {
        for i := 1; i <= 5; i++ {
            fmt.Printf("Sending: %d\n", i)
            ch <- i
            time.Sleep(500 * time.Millisecond)
        }
        close(ch)
    }()
    
    // Readers with timeout
    for {
        select {
        case num, ok := <-ch:
            if !ok {
                fmt.Println("Channel closed")
                return
            }
            fmt.Printf("Received: %d\n", num)
        case <-time.After(2 * time.Second):
            fmt.Println("Timeout!")
        }
    }
}
```

### Bidirectional Communication
```go
package main

import (
    "fmt"
)

func pinger(ping chan string, pong chan string) {
    for i := 0; i < 3; i++ {
        fmt.Println("Ping")
        ping <- "ping"
        <-pong
    }
}

func ponger(ping chan string, pong chan string) {
    for i := 0; i < 3; i++ {
        <-ping
        fmt.Println("Pong")
        pong <- "pong"
    }
}

func main() {
    ping := make(chan string)
    pong := make(chan string)
    
    go pinger(ping, pong)
    go ponger(ping, pong)
    
    // Wait for goroutines (simple wait)
    time.Sleep(1 * time.Second)
}
// Output:
// Ping
// Pong
// Ping
// Pong
// Ping
// Pong
```

### Fan-Out, Fan-In Pattern
```go
package main

import (
    "fmt"
)

func fanOut(in chan int, out1, out2 chan int) {
    for {
        select {
        case val := <-in:
            out1 <- val
            out2 <- val
        }
    }
}

func process1(in chan int, out chan string) {
    for val := range in {
        out <- fmt.Sprintf("Process1: %d", val)
    }
}

func process2(in chan int, out chan string) {
    for val := range in {
        out <- fmt.Sprintf("Process2: %d", val)
    }
}

func fanIn(in1, in2 chan string) chan string {
    out := make(chan string)
    go func() {
        for {
            select {
            case val := <-in1:
                out <- val
            case val := <-in2:
                out <- val
            }
        }
    }()
    return out
}

func main() {
    input := make(chan int)
    results := make(chan string)
    
    go func() {
        for i := 1; i <= 5; i++ {
            input <- i
        }
        close(input)
    }()
    
    go results <- fanIn(
        process1(fanOut(input, ...)),
        process2(fanOut(input, ...)),
    )
    
    for result := range results {
        fmt.Println(result)
    }
}
```

---

## 13. Graceful Exit and Handling Hanging Goroutines

### Problem
Goroutines that don't respond to cancellation signals and prevent clean shutdown

### Solution 1: Context-based Cancellation
```go
package main

import (
    "context"
    "fmt"
    "os"
    "os/signal"
    "sync"
    "syscall"
    "time"
)

func worker(ctx context.Context, id int, wg *sync.WaitGroup) {
    defer wg.Done()
    
    for {
        select {
        case <-ctx.Done():
            fmt.Printf("Worker %d shutting down\n", id)
            return
        case <-time.After(1 * time.Second):
            fmt.Printf("Worker %d working...\n", id)
        }
    }
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    var wg sync.WaitGroup
    
    // Start workers
    numWorkers := 5
    for i := 0; i < numWorkers; i++ {
        wg.Add(1)
        go worker(ctx, i, &wg)
    }
    
    // Handle signals
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGTERM, syscall.SIGINT)
    
    <-sigChan
    fmt.Println("Shutting down...")
    
    cancel()  // Cancel all goroutines
    wg.Wait() // Wait for all to finish
    
    fmt.Println("Shutdown complete")
}
```

### Solution 2: Timeout with Force Shutdown
```go
func gracefulShutdown(cancel context.CancelFunc, wg *sync.WaitGroup, timeout time.Duration) {
    done := make(chan struct{})
    
    go func() {
        wg.Wait()
        close(done)
    }()
    
    select {
    case <-done:
        fmt.Println("Graceful shutdown successful")
    case <-time.After(timeout):
        fmt.Printf("Timeout after %v, forcing shutdown\n", timeout)
    }
    
    cancel()
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    var wg sync.WaitGroup
    
    // Start goroutines
    for i := 0; i < 10; i++ {
        wg.Add(1)
        go worker(ctx, i, &wg)
    }
    
    // Wait for shutdown signal
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGTERM, syscall.SIGINT)
    
    <-sigChan
    gracefulShutdown(cancel, &wg, 5*time.Second)
}
```

### Solution 3: Cleanup Channel
```go
func worker(ctx context.Context, id int, cleanup chan struct{}) {
    defer func() {
        cleanup <- struct{}{}  // Signal cleanup complete
    }()
    
    for {
        select {
        case <-ctx.Done():
            fmt.Printf("Worker %d cleaning up...\n", id)
            // Perform cleanup
            time.Sleep(1 * time.Second)
            return
        case <-time.After(1 * time.Second):
            fmt.Printf("Worker %d working\n", id)
        }
    }
}

func main() {
    ctx, cancel := context.WithCancel(context.Background())
    cleanup := make(chan struct{}, 10)
    
    // Start workers
    for i := 0; i < 10; i++ {
        go worker(ctx, i, cleanup)
    }
    
    // Wait for shutdown
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGTERM)
    <-sigChan
    
    cancel()
    
    // Wait for all workers to cleanup
    for i := 0; i < 10; i++ {
        <-cleanup
    }
    
    fmt.Println("All workers cleaned up")
}
```

### Solution 4: HTTP Server Graceful Shutdown
```go
func main() {
    server := &http.Server{
        Addr:    ":8080",
        Handler: http.HandlerFunc(handler),
    }
    
    // Start server in goroutine
    go func() {
        fmt.Println("Server starting...")
        if err := server.ListenAndServe(); err != nil && err != http.ErrServerClosed {
            log.Fatal(err)
        }
    }()
    
    // Wait for shutdown signal
    sigChan := make(chan os.Signal, 1)
    signal.Notify(sigChan, syscall.SIGTERM, syscall.SIGINT)
    <-sigChan
    
    // Graceful shutdown with timeout
    ctx, cancel := context.WithTimeout(context.Background(), 10*time.Second)
    defer cancel()
    
    fmt.Println("Server shutting down...")
    if err := server.Shutdown(ctx); err != nil {
        log.Fatalf("Server forced to shutdown: %v", err)
    }
    
    fmt.Println("Server exited")
}

func handler(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    w.Write([]byte("OK"))
}
```

---

## 14. Mutex Locks in Go

### What is Mutex?
- Mutual Exclusion Lock
- Ensures only one goroutine accesses shared resource at a time
- Prevents race conditions

### Basic Mutex Usage
```go
package main

import (
    "fmt"
    "sync"
)

type Counter struct {
    mu    sync.Mutex
    value int
}

func (c *Counter) Increment() {
    c.mu.Lock()
    defer c.mu.Unlock()  // Always unlock
    
    c.value++
}

func (c *Counter) Value() int {
    c.mu.Lock()
    defer c.mu.Unlock()
    
    return c.value
}

func main() {
    counter := &Counter{}
    
    for i := 0; i < 100; i++ {
        go counter.Increment()
    }
    
    // Allow goroutines to finish
    time.Sleep(1 * time.Second)
    
    fmt.Println("Final value:", counter.Value())  // Should be 100
}
```

### Race Condition Example
```go
// ❌ WRONG - Race condition
var value int

func increment() {
    value++  // Not atomic! Read-modify-write has race condition
}

// ✅ CORRECT - With Mutex
var mu sync.Mutex
var value int

func increment() {
    mu.Lock()
    value++
    mu.Unlock()
}
```

### RWMutex (Read-Write Mutex)
**Better when you have many readers and few writers**

```go
type Cache struct {
    mu    sync.RWMutex
    data  map[string]string
}

func (c *Cache) Get(key string) string {
    c.mu.RLock()  // Read lock (multiple readers allowed)
    defer c.mu.RUnlock()
    
    return c.data[key]
}

func (c *Cache) Set(key, value string) {
    c.mu.Lock()   // Write lock (exclusive)
    defer c.mu.Unlock()
    
    c.data[key] = value
}

func main() {
    cache := &Cache{data: make(map[string]string)}
    
    // Multiple readers (concurrent)
    for i := 0; i < 100; i++ {
        go func() {
            fmt.Println(cache.Get("key"))
        }()
    }
    
    // Single writer (exclusive)
    cache.Set("key", "value")
}
```

### Common Mutex Patterns

#### Pattern 1: Protect Data Structure
```go
type User struct {
    mu   sync.Mutex
    name string
    age  int
}

func (u *User) Update(name string, age int) {
    u.mu.Lock()
    defer u.mu.Unlock()
    
    u.name = name
    u.age = age
}
```

#### Pattern 2: Protected Slice
```go
type SafeSlice struct {
    mu    sync.Mutex
    items []string
}

func (s *SafeSlice) Append(item string) {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    s.items = append(s.items, item)
}

func (s *SafeSlice) Get(index int) string {
    s.mu.Lock()
    defer s.mu.Unlock()
    
    if index < len(s.items) {
        return s.items[index]
    }
    return ""
}
```

#### Pattern 3: Protected Channel-like Behavior
```go
type Queue struct {
    mu    sync.Mutex
    items []interface{}
}

func (q *Queue) Push(item interface{}) {
    q.mu.Lock()
    defer q.mu.Unlock()
    
    q.items = append(q.items, item)
}

func (q *Queue) Pop() interface{} {
    q.mu.Lock()
    defer q.mu.Unlock()
    
    if len(q.items) == 0 {
        return nil
    }
    
    item := q.items[0]
    q.items = q.items[1:]
    return item
}
```

### Mutex vs Channels

| Use Case | Mutex | Channel |
|----------|-------|---------|
| Shared variable | Yes | No |
| Data passing | No | Yes |
| Synchronization | Simple | Complex |
| Complexity | Lower | Higher |
| Performance | Better | Slower |

```go
// Use Mutex for
var count int
var mu sync.Mutex

func incrementCount() {
    mu.Lock()
    count++
    mu.Unlock()
}

// Use Channels for
ch := make(chan int)
go func() {
    ch <- 1  // Send
}()
result := <-ch  // Receive
```

### Detecting Race Conditions
```bash
# Run with race detector
go run -race main.go
go test -race ./...
```

### Deadlock Prevention
```go
// ❌ DEADLOCK - Lock acquired in wrong order
func transfer(a, b *Account, amount int) {
    a.mu.Lock()
    b.mu.Lock()
    defer b.mu.Unlock()
    defer a.mu.Unlock()
    
    // Deadlock if multiple goroutines call transfer with different order
}

// ✅ CORRECT - Consistent lock order
func transfer(a, b *Account, amount int) {
    // Lock accounts in consistent order (e.g., by ID)
    if a.ID < b.ID {
        a.mu.Lock()
        defer a.mu.Unlock()
        b.mu.Lock()
        defer b.mu.Unlock()
    } else {
        b.mu.Lock()
        defer b.mu.Unlock()
        a.mu.Lock()
        defer a.mu.Unlock()
    }
}
```

---

## Summary & Key Takeaways

### Arrays & Slices
- Use slices for dynamic collections
- Slices are more efficient for function parameters

### Defer
- Perfect for cleanup operations
- Executes in LIFO order
- Use with file handles, locks, and HTTP responses

### Goroutines
- Lightweight compared to OS threads
- Great for concurrent I/O operations
- Thousands to millions can run efficiently

### Channels
- Primary tool for goroutine communication
- Prefer channels over shared memory with mutexes
- Use select for multiplexing

### Context
- Essential for cancellation and timeouts
- Pass as first parameter in functions
- Use WithTimeout for API calls

### Receivers
- Enable OOP-style methods in Go
- Pointer receivers for modification, value receivers for reads

### Polymorphism
- Achieved through interfaces
- Implicit satisfaction (no "implements" keyword)
- More flexible than inheritance

### No Inheritance
- Use composition and embedding instead
- More maintainable and flexible

### Goroutines in APIs
- Each HTTP request in separate goroutine automatically
- Use context for timeouts and cancellation
- Implement worker pools for controlled concurrency

### Architecture
- Choose based on project scale and complexity
- Hexagonal, clean, or layered for most projects
- Microservices for large, distributed systems

### Connection Management
- Use connection pools
- Always defer Close() for resources
- Limit concurrent operations with semaphores

### Graceful Shutdown
- Use context cancellation
- Implement timeouts
- Wait for goroutines with WaitGroup

### Mutex
- Use for shared variable protection
- Prefer channels for goroutine communication
- Use RWMutex for read-heavy workloads
- Run tests with `-race` flag

---

## Practice Exercises

1. Write a concurrent web scraper using goroutines and channels
2. Implement a thread-safe cache using RWMutex
3. Build a worker pool pattern
4. Create a graceful HTTP server with proper shutdown
5. Implement fan-out/fan-in pattern with channels
6. Write tests with `-race` flag to detect race conditions
7. Build an API client with context timeouts
8. Implement a simple pub/sub system using channels

---

Good luck with your interviews!
