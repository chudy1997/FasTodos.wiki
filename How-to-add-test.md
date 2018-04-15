To add new test:  
* Create function without arguments, which returns Promise (resolve('success') if test passed and reject(err) if failed).  
* Add name of this function to const 'tests' which you can find on bottom of the page.

Example:  
`function newTest(){`  
    `return new Promise((resolve, reject) => {`  
        `setup() // e.g. x = 1, y = 2`  
        `try{`  
            `assert.equals(x, y);`  
            `resolve('success');`  
        `}`  
        `catch(err){`  
            `reject(err);`  
        `}`  
    `});`  
`}`  

`const tests = [...someTests, newTest];`  