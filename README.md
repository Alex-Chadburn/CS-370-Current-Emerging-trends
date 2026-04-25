# CS-370-Current-Emerging-trends

## Briefly explain the work that you did on this project: What code were you given? What code did you create yourself?

For this project, most of the code was given, however I still had to use a few tweaks to get it up and running such as changing the os environment's visible cuda core count to -1 to force CPU usage. Most of the work however is done under the #TODO section and starts at the # start here. This code is mostly responsible for connecting the other parts of the model together and getting a cohesive epoch/episode count going to train the model and output progress.

## What do computer scientists do and why does it matter?

As a computer scientist, what we do varies a lot, sometimes we write out programs to help with personal utility issues, sometimes we apply knowledge and mathematics to solve for specific answers (I.E, you could use simple python to solve given repetitive calculus problems), we make applications, and sometimes we connect pipes. I do not agree with computer science being mostly about connecting point A to point B though it may be efficient for pumping out applications fast, it has its risks. There are quite a few projects that have given me a new perspective on math and how it is incorporated into even community projects. 

[One such community project](https://github.com/Ninjabrain1/Ninjabrain-Bot/blob/main/triangulation.pdf)



## How do I approach a problem as a computer scientist?
This depends on the scale of the problem, and how much I know about the environment i am working in, for a problem in C++, I know a good amount about the language and I have seen common pitfalls, I would look at the problem, break it down to smaller parts, then code those parts and put together the end product. This almost always works in practice, I mean how could it not given the type of hardware most people run in this day-and-age. But there are definitely problems, and also in general you should try to make your code optimal by avoiding certain pitfalls. For example in the above community project Baye's theorem is briefly mentioned, it isn't for joy and whimsy, it is a constraint based on how tractable the problem given was, and how fast it needed to be. Something done in this specific project was pre-compiling the training step to make sure subsequent epochs and episodes are done without any additional overhead. 

## What are my ethical responsibilities to the end user and the organization?

Firstly, to ensure that my software works reliably, that it runs smoothly and is optimized, that the end-user's data isn't collected/misused, and to properly handle security by having the software reviewed along with the dependencies. To an organization, writing maintainable, understandable code is important, following the industry's standards and best practices, and representing the organization ethically by only deploying code that is up-to-par. 
