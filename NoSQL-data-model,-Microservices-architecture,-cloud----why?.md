The question that triggered this research and the idea of ffeeddoo was "How can we improve the speed of our product catalog?". 

First a bit of background to get the context. Back in 2012, while working at Zitec, we started a B2B platform for NOD a Romanian electronics distributor. Under the lead of Ionut Voda, in a team of two developers, one qa and a designer, we managed to ship the MVP in about 6 months. We used a PHP on a Microsoft stack (Windows Server, IIS, SQL Server). It was a challenging project and for sure all of us learned a lot from it. By the end of 2012 I took the lead of the project doing maintenance and small improvements. Since then it was in continuous development.

Fast forward to 2016, I was having lunch with Ovidiu, CTO at NOD and Silviu Chiran, founding partner at Koding Technology. Ovidiu presented his challenge of improving the speed of the product catalog. I took it as a spare time research and after a few weeks I came back with a response challenging the caching system, the architecture and the database model.

This lead me to digging deeper into the problem so I've noticed that most of the e-commerce platforms are based on an SQL Data Model, are built as a monolithic application, and are not designed API first. 

So this is the challenge. How to build a product catalog based on today's need of commerce: omnichanel, multidevice, big data and cloud technology?


