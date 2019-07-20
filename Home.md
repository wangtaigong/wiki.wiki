#### 添加SSH
---
- $ ssh-keygen -t rsa -b 4096 -C "youaremynet@163.com"
- $ eval $(ssh-agent -s)
- $ ssh-add ~/.ssh/id_rsa
- $ clip < ~/.ssh/id_rsa.pub