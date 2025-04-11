In an effort to try and improve productivity of unit tests, I have attempted to have an AI agent write the code followed by my careful review of the code.  This blog docuemnts this AI experience:

* First thing to note, I am using copolit in git hub to write the code.  I tried having the public version of CHATGPT write the code, but it would nto do it without creating an account.  github copilot had no such restriction.  

* My first attempts using github copilot were not great, as the agent could not understand the path to the code file on git hub. I changed the agent from 03-mini to chtgpt4o and it worked.

* The first code file the agent built was full of "mock" code, which abstracted a lot of the tests by creating dummy classes and passing variables.  The code ran fine with no changes, but the code was not doing the kind of in depth test I wanted on the code. Specifically, I wanted the functions which were calling data to call actual data.  The mock code tested a very restricted definition of test, it was testing the narrowest definition of the purpose of the function.  In my case, I wanted the test to do actual calls to things like system variables or the system registery, to test those were working correctly.  If the system calls had changed and broke my code, I wanted that caught, mock code was going to abstract from that.  More importantly, my code uses external modules to access FORTRAN arrays, I want to know if those external modules are working, without having to run all their tests to. 

* As a result of the above, instructed the AI assistant to not use mock, patch or majic. The assistant knew what I was asking and gave me my first bit of code that actually looks closer to what I wanted it to do.
