Please test your python install environment with this basic example. If this doesn't work, the script won't work.

```python
# module dependencies
import signal
from selenium import webdriver
from selenium.webdriver.common.desired_capabilities import DesiredCapabilities

user_agent = 'Mozilla/5.0 (Windows NT 10.0; WOW64; Trident/7.0; rv:11.0) like Gecko'

# phantomjs configuration
dcap = dict(DesiredCapabilities.PHANTOMJS)
dcap['phantomjs.page.settings.userAgent'] = ( user_agent )
dcap['phantomjs.page.settings.loadImages'] = ( 'false' )
dcap['phantomjs.page.settings.clearMemoryCaches'] = ('true')
dcap['phantomjs.page.settings.resourceTimeout'] = ( 20*1000 )
dcap['acceptSslCerts'] = ( True )
dcap['applicationCacheEnabled'] = ( False )
dcap['handlesAlerts'] = ( False )
dcap['phantomjs.page.customHeaders'] = ( { 'Connection': 'keep-alive', 'Accept-Encoding': 'gzip, deflate, sdch' } )

# phantomjs driver
driver = webdriver.PhantomJS(desired_capabilities=dcap,service_args=['--disk-cache=false','--ignore-ssl-errors=false','--ssl-protocol=TLSv1.2'])

print("{} version is {}, {} version is {}".format(driver.capabilities["browserName"],driver.capabilities["version"],driver.capabilities["driverName"],driver.capabilities["driverVersion"]))

# GET
driver.get('http://www.google.com/search?q=fubar&safe=active')

# print page links
for link in [ div.find_element_by_tag_name('a').get_attribute('href') for div in driver.find_elements_by_css_selector('div.g') if div.find_element_by_tag_name('a').get_attribute('href') is not None ]:
    print(link)

# clear cookies and memory
try:
    driver.delete_all_cookies()
    driver.execute_script('window.localStorage.clear();')
    driver.execute_script('window.sessionStorage.clear();')
except Exception as e:
    print(e)

# clean up
try:
    driver.close()
except Exception as e:
    print(e)
driver.service.process.send_signal(signal.SIGTERM)
driver.quit()
del driver
```