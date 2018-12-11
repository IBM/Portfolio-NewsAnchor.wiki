Welcome to the Portfolio-NewsAnchor wiki!

Short Name  
  
Watch live news for market changes which could affect your investments
  
Short Description  
  
Build a web app integrated with investment portfolio to watch live news in real time to capture clips of potential events which could affect your investments.
  
Offering Type 
 
Fintech – Emerging Technologies 
  
Description  
  
For a stock broker on a trading floor, or an indie investor buying and selling shares of companies, its essential to keep an eye on the news for companies pertinent to you, to make informed decisions on trades. Imagine if an application has the ability to watch news for you and record clips important to you. This application showcases just that, by monitoring multiple live news streams in real time, for news potentially important to you based on your investment portfolio.
  
Authors 
 
Ashutosh Nath Agarwal, Rob Seidman
  
Code 
 
https://github.com/ash7594/Portfolio-NewsAnchor
 
Overview 
 
If you've ever set foot on a trading floor, you'd know there's almost always several TVs tuned to CNBC, Fox Business, Bloomberg News - essentially business news. The trading floor is anything but a quiet place making it all but impossible for traders to hear any of the content coming from those channels barring catastrophic breaking news. Breaking news also tends to be about large, visible companies; smaller company news may have larger impacts on individual fund managers or equity researchers than these large news stories but may go undetected as they are shorter news segments or buried in broader stories.

In this code pattern, we will create a web application which takes an investment portfolio of a user as input, and monitors multiple live news streams in real time to identify if tickers in the portfolio are talked about in the media. If such an event is discovered in the news, the application will begin recording the content of the stream till the news anchors move on to another subject. These clips are then sent back to the user so they can watch these clips in their own time, and prepare for potential market changes that would affect their portfolio.
This code pattern is for developers looking to integrate with the investment portfolio services and use it to monitor live video feed. When the reader has completed this code pattern, they will understand how to:
•	Create a Flask web application which is integrated with the investment portfolio service.
•	Monitor live video feed in real time using python
•	Use OpenCV and Tesseract-OCR to perform character recognition of frames of a video feed.
•	Use Web Sockets for real time streaming of data between the server and client application
  
Architecture  
 
 
  
Flow  
  
1.	The user sends their investment portfolio to the investment portfolio service
2.	The user selects multiple News feeds for the application to monitor
3.	The name of the portfolio and news feeds are sent to the server
4.	The server pulls the portfolio of the user from the investment portfolio service
5.	The server then spawns a process for each feed to monitor them in parallel
6.	Each process spawns two threads:
a.	One to start and stop recording the clip once the process identifies an interesting clip for the user based on the portfolio
b.	The other to send the clip extracted through an error detect sequence to fix any encoding issues with the clip.
7.	The processes continuously send the clips to be stored in a repository
8.	The user gets the clips on the client side through a socket connection to the server


Blog

 --- Rob Seidman 
There’s a lot of news out there that could potentially affect your investments. The amount of content published seems to grow exponentially as time goes on, spanning across traditional and modern mediums; news articles, twitter feeds, opinion and analyst blogs, and other forms of written text inundate anyone attempting to understand potential risks coming down the road or find opportunities amongst the noise. So you can imagine someone working on the trading floor of a financial institution - say a trader or a portfolio manager - using their several monitors to attempt to curate precious gems of value out of this torrent of information amongst the shouting of deal making and negotiating.  With all this chaos and noise, ask yourself: Is anyone paying any attention to the TV screens mounted to the walls?

 

Video is the oft-overlooked medium of content when it comes to financial services. It’s time consuming to watch as you can’t just “control+f” and find the part of the content relevant to you, and it’s certainly more difficult to watch multiple videos at once. If you wanted to keep tabs on video content, you’d have to appoint someone to sit in front of a video and take notes, and press record when they start talking about one of the companies you’re interested in hearing about. Today, we present an alternative approach.

In this code pattern, we demonstrate how you can deploy an application to monitor as many video streams as you want and search the audio and visuals of the stream for mentions of companies that you care about, based on the holdings stored in your Investment Portfolio, in real time. Once found, the application records only the bit deemed interesting and notifies you. It’s like having your own customized news desk with Watson as your News Anchor with a target demographic of one: you.
As this was a workflow that wasn’t really possible (or at least economically feasible) before, we think it could have a few interesting applications for the financial services industry:

-	Institutional portfolio managers and equity researchers can keep tabs on a broader set of content, no longer having to omit video from the sources used to divine risks and opportunities for the companies.
-	Wealth managers can use this to determine which of their clients might be affected by various news and can preemptively reach out with a point of view.
-	Individuals can use this to set alerts and receive automated notifications when their favorite TV personas discuss investments they care about.

Links 
 


