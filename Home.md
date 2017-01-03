Welcome to the emailCrawler wiki!

I built this project to keep a track of how much I am Spending on Uber. (A lot, in my case!) 
I basically crawled my email INBOX folder to read all Receipts sent by Uber, parsed the content of the email, store the time stamp and the price I paid for the trip in a Database (I've used MySQL). 

To crawl my email INBOX folder, I used the JavaMail API. 
To render the HTML pages from my servlets, I used Apache Velocity, a java based framework.
I used Java Servlets for the REST API. 

(In order for this project to work, if you are receiving receipts on your Gmail, you need to turn off less secure apps access.)  