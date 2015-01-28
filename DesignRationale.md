# Rationale, Assumptions and Tradeoffs

Some design decisions in TrueLink might seem puzzling. Here we attempt to explain them.

Feel free to ask more questions via e-mail or in the issues!

#### Q: Why JavaScript?  
A: There are 2 truly cross-platform languages out there, plain C and JavaScript. And while JavaScript is an awful language, writing in C in 2014 is even worse. We avoid a lot of traps by using TypeScript, which helps with static type checking, too.  
At some point, we'll probably switch to generating JS for some more sane language though.

#### Q: But I heard browser cryptography is insecure!  
A: Indeed, it is. We will release desktop/mobile apps to improve this situation. Also, don't forget about accessibility - it's very important to be able to quickly get new members onboard. Just remember to convert them to proper apps when possible.

Q: ...  
A: ...