#1 . GS인증 페이지 접근<br/>
```
driver.get("http://sw.tta.or.kr/@controlby/login.jsp")
```
<br/>



#2. 로그인<br/>
```
driver.find_element(By.NAME, 'id').send_keys('') <br/>
driver.find_element(By.NAME, 'pw').send_keys('') <br/>
driver.find_element(By.XPATH, '//*[@id="boxLogin"]/input').click() <br/>
time.sleep(1) <br/>
driver.find_element(By.XPATH,'//*[@id="box-menu"]/ul/li[2]/dl/dd[1]/a').click() <br/>
time.sleep(1)
```
