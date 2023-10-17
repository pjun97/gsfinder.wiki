#1 . GS인증 페이지 접근
driver.get("http://sw.tta.or.kr/@controlby/login.jsp")




#2. 로그인
driver.find_element(By.NAME, 'id').send_keys('') 
driver.find_element(By.NAME, 'pw').send_keys('')
driver.find_element(By.XPATH, '//*[@id="boxLogin"]/input').click()
time.sleep(1)
driver.find_element(By.XPATH,'//*[@id="box-menu"]/ul/li[2]/dl/dd[1]/a').click()
time.sleep(1)

### 보안을 위해, 실제 ID, PW 는 제외하고 업로드 하였습니다. 