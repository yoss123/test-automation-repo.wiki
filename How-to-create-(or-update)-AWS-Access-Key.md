1. Sign in to the AWS Console (usually the one related to the company you're working for
2. Press on your username and choose the Security credentials tab.<br>
![image](https://user-images.githubusercontent.com/37587365/164269488-eff6949f-d58c-44bc-8eba-4c237d4272aa.png)
3. Press on Create access key and then choose Download .csv file to save the access key ID and secret access key to a .csv file on your computer. Store the file in a secure location. You will not have access to the secret access key again after this closes. After you have downloaded the .csv file, choose Close.
![image](https://user-images.githubusercontent.com/37587365/164269571-d90084d6-c9f2-4820-b541-0d40cecca9a8.png)
4. Update all applications and tools to use the new access key (for example, S3)
5. Choose Make inactive to deactivate the first access key.
6. Use only the new access key to confirm that your applications are working. Any applications and tools that still use the original access key will stop working at this point because they no longer have access to AWS resources.
7. After you wait some period of time to ensure that all applications and tools have been updated, you can delete the first access key:
    Locate the access key to delete and choose its X button at the far right of the row. Enter the access key ID to confirm the deletion and then choose Delete.