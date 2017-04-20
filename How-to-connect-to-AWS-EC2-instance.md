1. use ssh-add command to add primary key onlineplanting.pem to ssh identity list on your local machine
```
ssh-add onlineplanting.pem
```
if error Could not open a connection to your authentication agent. occured, issue below command before ssh-add
```
eval `ssh-agent -s`
```
2. use below command to connect to EC2 instance, if the instance public IP is 34.208.241.145
```
ssh ubuntu@34.208.241.145
```
or, you can also use public DNS to connect
```
ssh ubuntu@ec2-34-208-241-145.us-west-2.compute.amazonaws.com
```