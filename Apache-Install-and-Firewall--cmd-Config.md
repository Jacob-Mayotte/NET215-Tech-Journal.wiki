Apache install: 
To install  i ran both lines of code which were: 
1st Line: sudo yum update httpd
2nd Line: sudo yum install httpd


Firewall Config: 
Then for firewall I ran the following lines: 
1st Line: sudo firewall-cmd --permanent --add-service=http

2nd Line:sudo firewall-cmd --permanent --add-service=https (THERE IS AN S HERE AT THE END)

3rd Line: sudo firewall-cmd --reload

