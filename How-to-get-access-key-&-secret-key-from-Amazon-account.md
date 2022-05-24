1. login to the Amazon account with your username & password

![image](https://user-images.githubusercontent.com/37587365/169981082-c7d515f4-e216-4ebf-a017-402c85a48e1c.png)

2. Click on the top right menu and then on "Security credentials"
![image](https://user-images.githubusercontent.com/37587365/169978487-68213584-958d-494b-bb5e-907fe28f8980.png)

3. Under "Access keys" section click on "Create access key" button. This will download excell file with the credentials (to be used in S3 Browser, for example)
![image](https://user-images.githubusercontent.com/37587365/169979003-6a121379-4774-4e3b-9fea-b7e456d7e209.png)

4. In order to connect with your Windows user to the EKS environment from Linux terminal, you should edit your ~/.aws/credentials on your local machine (usually under C:\Users\yossid\.aws\credentials), for example:
```TXT
[default]
aws_access_key_id=XXXXXXX
aws_secret_access_key=XXXXXXX

[dev-account]
aws_access_key_id=XXXXXXX
aws_secret_access_key=XXXXXXX
```

5. In order to be able to work with aws cli against the new account, run the next command line from ???:
```TXT
export AWS_PROFILE=dev-account
```
You can try "aws s3 ls" to verify that everything is correct.

To go back to the current AWS account, please  run:
```TXT
export AWS_PROFILE=default
```

