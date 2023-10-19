#1 . GS인증 페이지 접근<br/>
```
driver.get("http://sw.tta.or.kr/@controlby/login.jsp")
```




#2. 로그인<br/>
```
driver.find_element(By.NAME, 'id').send_keys('') 
driver.find_element(By.NAME, 'pw').send_keys('') 
driver.find_element(By.XPATH, '//*[@id="boxLogin"]/input').click() 
time.sleep(1) 
driver.find_element(By.XPATH,'//*[@id="box-menu"]/ul/li[2]/dl/dd[1]/a').click() 
time.sleep(1)
```
![자동 로그인](https://github.com/pjun97/gsfinder/assets/148047176/6f692996-bccd-4961-baa5-48ec463227ea)