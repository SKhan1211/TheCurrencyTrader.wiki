# MVP List

TheCurrencyTrader is a platform containing all of the essential tools an FX trader needs during their trading session

### **1. User Account Credentials & Management**
* Users can sign-up for an account
* Users have the ability to login and logout
* Validation errors will be shown where needed on all account management pages
* Certain pages cannot be accessed when not logged in, such as the trade journal management page

### **2. Live Chart Displaying Real-Time FX Market Prices**
* Incorporate Fixer.io web API for live prices as JSON
* A decision will be made regarding whether I should create my own price charts or use the TradingView - Technical Analysis Charts library
* Technical analysis tools will be available to analyze the chart
* Users and non-users will be allowed to interact with the price charts

### **3. FX News and Calendar Page**
* Incorporate API's or web scraper's to get real-time geopolitical news and fundamental calendar event data
* News and calendar events will be as accurate as possible
* Half of the page will consist of an FX calendar and the other half will be a news feed
* Users and non-users can access the data

### **4. Documenting of Trades with Comments / Media**
* Users that are signed in can document their current and past trades in a trade journal type widget
* Users can also add comments for their trades
* The document page will also support uploading of photos with AWS S3 used to store images

### **5. User Chat and Collaboration**
* Signed-in users can chat amongst other in a live chatroom 
* Chatrooms will be pair-based or commodity-based
* Users can also direct message each other
* Socket.io will be employed in order to allow WebSocket communication between clients and the server

### **6. Production README**
* Production README will be clear, concise, and documentating every integral step of the platform
* It will include a Table of Contents to allow for easier referencing
* It will also have images of the web app and pictures of code that solved important challenges

### **7. Live Hosting on Heroku**
* Web app will be initially hosted on a free-tier of Heroku
* Eventually, decisions will be made on how to proceed for cloud hosting

### **8. Dockerizing the App**
* TheCurrencyTrader will be put on Dockerhub for easier deployment on any machine
* Image will be built as 1.0 when fully ready for production release
* Both Dockerfile and docker-compose files will be created