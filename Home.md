# Purpose  
Extract detailed response time information from a web browser and save in a database
# Precon  
* Install MySQL  
* Install MySQL Workbench  
* Add new schema "framewalker"  
* In %PROGRAMDATA%\MySQL\MySQL Server X.x\my.ini, remove STRICT_TRANS_TABLES and restart MySQL servcie  
* pip install selenium  
* download webdriver for your browser  
* pip install framewalker  

# Use like this:  


`import Timings`  
`import DB`  
`from selenium import webdriver`  

`driver = webdriver.Ie()`  
`DB.init(_schemaName='framewalker', _host='127.0.0.1', _port=3306, _user='dbuser', _password='password')`  
`Timings.init(driver, _product='SystemVerification', _release='1.1', _comment='test', _verbosity=3, _waitForLoadedTimeOut=60,_waitForLoadedInsterval=3, _resourceFilter=None, _frameFilter=None)`


`driver.get('www.systemverification.com')`  
`Timings.report('SV')`  

# Result  
Database with five tables:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;testrun  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;transaction  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;frame  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;/\  
timing&nbsp;&nbsp;resource  
