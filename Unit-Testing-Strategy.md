Motivations: 

* Testing the front-end code for new web-elements & assertions
* Integration testing with browser for newly created web-elements
* Improves code stability/reliability 
* Used as a gate for front-end checkins 
* used as a gate for CI/CD pipeline
* Helps to isolate the issues at integration level etc..


**Testing NodeJs vs Testing Front-end**

When developing a NodeJs application, testing it can be quite straight forward, in the sense that you simply need to to interact one thing: your Javascript modules.
This is fairly easy to do if your test runner or framework is also written in NodeJs - all you have got to do is require() the necessary modules in, anything from an individual function to the entire application, and run your tests against them.
It is not quite so simple with front-end Javascript, because there is an additional thing that you have to deal with: the browser.
It does not suffice to point your test runner or framework at your Javascript modules and expect them to run. Inevitably, they’ll need access to window, document, a DOMElement of some variety, or any number of other things that only a browser would give you access to.

**Browser-based Test Runners**

The solution to the problem above is to use test runners which have browser capabilities. That is, the test runner is able to start and stop browsers that are installed on the local system (or even on remote ones), and run test cases within the browser while they are open.
This way, you can test your front-end Javascript code in an actual browser environment.
In any type of software testing, there are two paradigms: there are unit tests, and there are integration tests. Different browser-based test runners lend themselves more naturally to each of these paradigms

***TO-DO**
Please feel free to add any number of runners/assertion packages like chai,.. etc based on your wish!!!
There are limitless ways to incorporate your favorites along with this one. 
