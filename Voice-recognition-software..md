# Overview

To play the game the use the microphone module to select the next square to attack. On our wiki there are 2 voice recognition codes, one in **sprint 2 -&gt; Voice Recognition Module** and one in **sprint 3 -&gt; Voice Recognition,** but the final design implements the code from sprint 2 due to its better responsiveness. One of the main challenges was connecting the python code to the website.

## Python-website connection

To connect the 2, a javascript file will create a python child process which will reply with the position as spoken into the microphone. The code of the javascript file can be found below. The result from the python is then checked to see if an error occurred with the voice recognition and if not the result is processed to change from the letter-number format to a number-number format.

```javascript
const spawner = require('child_process').spawn;

console.log('Start python code');

const python_process = spawner('python',['-u','./OldVoiceRecog.py']); //old voice recognition (is faster)


python_process.stdout.on('data', (data)=>{
    
    result = data.toString().trim(); //since python is sending the following string "error\n"
    if(result === "error"){
        console.log("Problem with postion");
    }
    else{
        console.log("Old output: ", result);
        //split the string in 2
        const letter = result.charAt(0).toUpperCase();
        const rest = result.slice(1);
    
        //find nur of letter
        const letters = "ABCDEFGHIJ";
        const index = letters.indexOf(letter);
        const nrEquivalent = index + 1; //index starts at 0
        const newResult = nrEquivalent.toString() + rest;
    
        console.log("New output: ", newResult);
    }
    

});
```