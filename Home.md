Welcome to the danique wiki!

**# Features:**
***
 * - Prioritized task execution
 * - Concurrency control
 * - Timeout handling
 * - Automatic retries
 * - Pause/resume functionality
 * - Sequential mode
 * - Stop-on-error option
 * - JSON input/output support
 * - Performance optimizations
 * - Comprehensive error handling
 * - Event hooks
 * - Concurrency Enhancement
 * - Graceful Shutdown Support
 * - TypeScript Support (via JSDoc)
 * - Memory Management
 * - Task Persistence
 * - Task Progress Tracking
 * - Task Dependencies
 * - Rate Limiting
 * - Task Cancellation

**# Getting Started:**
***
_**Installing DaniQue**_
***
DaniQue  can be installed through the following methods
   1.  _Using the node package manager - npm_
            npm install danique
   2. _Using cdn links - jsdelivr_
           [https://cdn.jsdelivr.net/gh/naabatechs/danique@1.6/danique.min.js](https://cdn.jsdelivr.net/gh/naabatechs/danique@1.6/danique.min.js)
   3. Linking directly to the danique.js
           <script src="path/to/danique.js"></script>

_**Using DaniQue**_
***
/**
         * Examples demonstrating how to use DANIQUE
         */

        // Example 1: Basic usage
        function basicExample() {
            // Create a queue with default settings (concurrency: 1)
            const queue = new DANIQUE();
            
            // Add simple tasks
            queue.add(() => {
                logger.info("Task 1 executed");
                return "Task 1 result";
            }).then(result => {
                logger.success(`Task completed with result: ${result}`);
            });
            
            queue.add(() => {
                logger.info("Task 2 executed");
                return "Task 2 result";
            });
        }
***

// Example 2: Concurrent execution
        function concurrencyExample() {
            // Create a queue that runs 3 tasks at once
            const queue = new DANIQUE({ concurrency: 3 });
            
            // Add 10 tasks that simulate different execution times
            for (let i = 1; i <= 10; i++) {
                queue.add(() => {
                    const delay = Math.random() * 1000;
                    logger.info(`Task ${i} started (will take ${delay.toFixed(0)}ms)`);
                    
                    return new Promise(resolve => {
                        setTimeout(() => {
                            logger.info(`Task ${i} completed`);
                            resolve(`Result from task ${i}`);
                        }, delay);
                    });
                });
            }
        }
***

// Example 3: Priority queue
        function priorityExample() {
            const queue = new DANIQUE();
            
            // Add tasks with different priorities
            queue.add(() => logger.info("Low priority task"), { priority: 1 });
            queue.add(() => logger.info("Medium priority task"), { priority: 5 });
            queue.add(() => logger.info("High priority task"), { priority: 10 });
            
            // The high priority task will execute first, then medium, then low
        }
***

// Example 4: Timeouts and retries
        function timeoutAndRetryExample() {
            const queue = new DANIQUE();
            
            // Task with a 500ms timeout and 2 retries
            queue.add(() => {
                logger.info("Starting long-running task");
                
                return new Promise(resolve => {
                    // This task takes 1000ms, which exceeds the timeout
                    setTimeout(() => {
                        logger.info("Task completed (but too late)");
                        resolve("Too late");
                    }, 1000);
                });
            }, { 
                timeout: 500,
                retries: 2
            }).catch(err => {
                logger.error(`Task failed after retries: ${err.message}`);
            });
        }
***

// Example 5: Sequential processing
        function sequentialExample() {
            // Create a queue that guarantees sequential execution
            const queue = new DANIQUE({ 
                sequential: true,
                // Alternatively: concurrency: 1
            });
            
            // Add tasks that depend on the results of previous tasks
            let counter = 0;
            
            queue.add(() => {
                logger.info("First task increments counter");
                counter += 10;
                return counter;
            }).then(result => {
                logger.info(`Counter is now ${result}`);
            });
            
            queue.add(() => {
                logger.info("Second task doubles counter");
                counter *= 2;
                return counter;
            }).then(result => {
                logger.info(`Counter is now ${result}`);
            });
            
            queue.add(() => {
                logger.info("Third task adds 5 to counter");
                counter += 5;
                return counter;
            }).then(result => {
                logger.info(`Final counter value: ${result}`);
            });
        }
***

// Example 6: Stop on error
        function stopOnErrorExample() {
            const queue = new DANIQUE({ 
                stopOnError: true,
                concurrency: 3
            });
            
            // Add some tasks, where the second one will fail
            queue.add(() => logger.info("Task 1 executed successfully"));
            
            queue.add(() => {
                logger.info("Task 2 will fail");
                throw new Error("Simulated failure");
            });
            
            queue.add(() => logger.info("Task 3 will not run because stopOnError is true"));
            queue.add(() => logger.info("Task 4 will not run because stopOnError is true"));
        }
***

// Example 7: JSON input/output
        function jsonExample() {
            const queue = new DANIQUE();
            
            // Task that accepts and returns JSON
            queue.add(
                (user) => {
                    logger.info(`Processing user: ${user.name}`);
                    
                    // Add a calculated field
                    user.fullName = `${user.name} ${user.lastName}`;
                    user.status = "active";
                    
                    return user;
                }, 
                { 
                    jsonInput: true,
                    jsonOutput: true,
                    args: ['{"name":"John","lastName":"Doe","age":30}']
                }
            ).then(result => {
                const user = JSON.parse(result);
                logger.success(`User processed, full name: ${user.fullName}`);
            });
        }
***

// Example 8: Event hooks
        function eventHooksExample() {
            const queue = new DANIQUE({
                concurrency: 2,
                onTaskStart: (task) => {
                    logger.info(`Starting task with ID: ${String(task.id)}`);
                },
                onTaskSuccess: (result, task) => {
                    logger.success(`Task completed successfully: ${result}`);
                },
                onTaskError: (error, task) => {
                    logger.error(`Task failed: ${error.message}`);
                },
                onQueueEmpty: () => {
                    logger.info("Queue is now empty!");
                }
            });
            
            // Add some tasks
            queue.add(() => "Task 1 result");
            queue.add(() => { throw new Error("Task 2 failed"); });
            queue.add(() => "Task 3 result");
        }
***

// Example 9: Adding multiple tasks
        function addMultipleExample() {
            const queue = new DANIQUE({ concurrency: 3 });
            
            const tasks = [
                () => "Result 1",
                () => "Result 2",
                { 
                    task: () => "Priority task", 
                    priority: 10 
                },
                { 
                    task: (x, y) => x + y, 
                    args: [5, 10] 
                }
            ];
            
            queue.addAll(tasks, { timeout: 5000 })
                .then(results => {
                    logger.success(`All tasks completed with results: ${results.join(', ')}`);
                })
                .catch(err => {
                    logger.error(`At least one task failed: ${err.message}`);
                });
        }
***

// Example 10: Practical real-world use case
        function realWorldExample() {
            const queue = new DANIQUE({
                concurrency: 5,
                defaultTimeout: 10000,
                defaultRetries: 1
            });
            
            // Simulate API requests
            function apiRequest(endpoint, data) {
                return new Promise((resolve, reject) => {
                    logger.info(`Making API request to ${endpoint}`);
                    
                    // Simulate network request with a 20% chance of failure
                    setTimeout(() => {
                        if (Math.random() < 0.2) {
                            reject(new Error(`API request to ${endpoint} failed`));
                        } else {
                            resolve({ success: true, data: data, endpoint });
                        }
                    }, 300 + Math.random() * 700);
                });
            }
            
            // Process a list of users
            const users = [
                { id: 1, name: "Alice" },
                { id: 2, name: "Bob" },
                { id: 3, name: "Charlie" },
                { id: 4, name: "Dave" },
                { id: 5, name: "Eve" }
            ];
            
            // Add tasks to update each user
            users.forEach(user => {
                queue.add(() => {
                return apiRequest('/users/update', user)
                    .then(response => {
                    logger.success(`Updated user ${user.name}`);
                    return response;
                    });
                });
            });
            
            // Add a final task that depends on all updates being complete
            queue.add(() => {
                return apiRequest('/cache/invalidate', { section: 'users' })
                .then(() => {
                    logger.success('Cache invalidated');
                });
            });
        }
***

        // Run the examples
        // Uncomment the one you want to try:
        // basicExample();
        // concurrencyExample();
        // priorityExample();
        // timeoutAndRetryExample();
        // sequentialExample();
        // stopOnErrorExample();
        // jsonExample();
        // eventHooksExample();
        // addMultipleExample();
        // realWorldExample();
There is so much more to do with DaniQue. You decide.