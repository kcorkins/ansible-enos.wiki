- When using enos_command to capture output of "show tech-support" from a switch, I get failure.
- enos_command.py uses the following to send commands to the switch;

```
#Send the CLi command
    output = output + cnos.waitForDeviceResponse(cliCommand +"\n","(config)#", 2, remote_conn)
```

this is a call to a function in cnos.py. The function looks like;

```
def waitForDeviceResponse(command, prompt, timeout, obj):
    obj.settimeout(int(timeout))
    obj.send(command)
    flag = False
    retVal = ""
    while (flag == False):
        time.sleep(1)
        try:
            buff = obj.recv(9999)
            retVal = retVal+buff
            #debugOutput(retVal)
            gotit = buff.find(prompt)
            if(gotit != -1):
                flag = True
        except:
            retVal = retVal + "\n Error-101"
            flag = True
    return retVal;
```
- The logic is; 
  - send **command** - in our case it's *show tech*  
  - look for the **prompt** to return  *(conf)#*
  - you should see the prompt in **timout** seconds - in our case; 2 seconds
  - and we're talking to **obj** - in our case; *remote_conn* the switch

## Results  
```
TASK [Save copy of "show Tech-Support"] ************************************************************************************
fatal: [172.70.70.20]: FAILED! => {"changed": false, "failed": true, "msg": "Device returned an Error. Please check Results for more         information"}
```
- I'm not sure what the failure is. 
- I look at the results file. I don't see the entire show tech file. It has about 6000 lines
  - When I run it from the ssh console, the file is about 14,000+ lines long.
- Are we overrunning the buffer?  
- Are we exceeding the timeout? 
  - show tech takes awhile to run, especially if there are multiple pages of log files

## Potential fix  
- what if I extend the timeout value in the call from enos_command.py?  
  - will that force all commands to take longer?  
  - I increased it to 5, I got 6100 lines  


# Check for Error code  
```
def checkOutputForError(output):
    retVal = ""
    index = output.lower().find("error")
    startIndex = index+6
    if(index == -1):
        index = output.lower().find("invalid")
        startIndex = index+8
        if(index == -1):
            index = output.lower().find("incorrect")
            startIndex = index+9
            if(index == -1):
                index = output.lower().find("failure")
                startIndex = index+8
                if(index == -1):
                    return None
    
    endIndex = startIndex+3
    errorCode = output[startIndex:endIndex]
    result = errorCode.isdigit()
    if(result != True):
        return "Device returned an Error. Please check Results for more information"

    errorFile = "dictionary/ErrorCodes.lvo"
    with open(errorFile, 'r') as f:
        for line in f:
            if('=' in line):
                data = line.split('=')
                if(data[0].strip() == errorCode):
                    errorString = data[1].strip()
                    return errorString
    return "Error Code Not Found"
```