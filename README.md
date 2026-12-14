OBJECTIVE



My third task is to scan my own PC for common vulnerabilities



the tool i used is Nessus Essentials



as per the hints and mini guide



i downloaded Nessus Essentials from the official website and installed it on my laptop



Opened https://localhost:8834 in my browser and completed the setup



Found my laptop IP address using ipconfig



Created a new scan using Basic Network Scan and gave my laptop IP as the target



Started the scan and waited around 16 minutes for it to finish



Checked the scan results and saw 25 finding groups and 32 open ports



tried researching about them and learned that most findings marked as INFO are just normal details about my system and not real vulnerabilities . further checking is needed to find the actual risks



Identified some findings from the scan like



SSL (Multiple Issues) - showed up as MIXED with Medium severity , which happens when local SSL certificates are not properly trusted

Open Port Found (port 7181) - showed up as INFO meaning a local app is using that port , which is not a problem unless that app is unsafe

HTTP , SMB and MySQL - showed up as INFO showing normal Windows services and software running on my PC



Took screenshots of the results and made a report for the findings









CONCLUSION :



&#x09;    As i gone through this task i learned how to use Nessus Essentials to scan my PC , how to check different severity levels like Medium and Info , and how to know which findings are real risks and which ones are just normal system info

