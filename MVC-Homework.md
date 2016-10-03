Welcome to the MVChw wiki!
index.jsp에서 loginform.jsp와 registerform.jsp중 넘어갈 웹페이지를 선택합니다.
registerform.jsp에서 입력한 id,password,name,gender,email에 대한 값은 DoRegister.java에서
5개의 정보를 가진채로 HashMap에 저장이됩니다.
loginform.jsp에서는 입력한 id, password값이 DoLogin.java에서 CustomerService.java의 login함수를 통해
HashMap에 아이디와 패스워드정보가 일치하는 내용이 메모리상에 있는지 확인하고
있다면 loginsuccess.jsp를 통해 그 사람에 대한 정보가 웹페이지에서 출력됩니다.