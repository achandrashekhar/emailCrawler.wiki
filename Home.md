Welcome to the emailCrawler wiki!

I built this project to keep a track of how much I am Spending on Uber. (A lot, in my case!) 
I basically crawled my email INBOX folder to read all Receipts sent by Uber, parsed the content of the email, store the time stamp and the price I paid for the trip in a Database (I've used MySQL). 

To crawl my email INBOX folder, I used the JavaMail API. 
To render the HTML pages from my servlets, I used Apache Velocity, a java based framework.
I used Java Servlets for the REST API. 

EmailCrawlers such as this can have a wide variety of applications, you could find out how much you spend on Amazon, how much you are spending on GoogleExpress, basically, for anything that would generate a receipt sent on your email!

(In order for this project to work, if you are receiving receipts on your Gmail, you need to turn off less secure apps access in your Google security settings.)  