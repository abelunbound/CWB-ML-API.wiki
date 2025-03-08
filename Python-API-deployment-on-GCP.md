## 1. Verify installation

Ensure You Have:
✅ A Google Cloud project
✅ Billing enabled on your project
✅ Cloud Functions API enabled

<img width="793" alt="Screenshot 2025-03-08 at 14 04 38" src="https://github.com/user-attachments/assets/ec8abeac-7c8c-48cc-9b35-b10276054657" />

## 2. Folder structure and dependencies
Folder should contain .gcloudignore and requirements.txt

<img width="773" alt="Screenshot 2025-03-08 at 14 08 57" src="https://github.com/user-attachments/assets/25d014b9-ff99-43a8-a47e-a06dccfa08b8" />

Ensure the following libraries are in requirements.txt 

<img width="767" alt="Screenshot 2025-03-08 at 14 09 42" src="https://github.com/user-attachments/assets/96d2355d-4265-4cd3-a08f-9e321c941465" />

## 3. Define your function like this 

<img width="766" alt="Screenshot 2025-03-08 at 14 09 14" src="https://github.com/user-attachments/assets/dabf9106-ca07-4f48-b34e-3300901f6e0d" />

## 4. Deploy your function
(Note default location GCP uses is main.py - 

`gcloud functions deploy [function_name] --entry-point=[function_name_in_your_python_file] --runtime=python310 --trigger-http --allow-unauthenticated`

(sample usage)

`gcloud functions deploy cwb-sum-test --entry-point=cwb_sum_test --runtime=python310 --trigger-http --allow-unauthenticated`

If successful, you should see a message that looks like this
<img width="1316" alt="Screenshot 2025-03-08 at 14 15 46" src="https://github.com/user-attachments/assets/82d843b8-09cd-4166-a044-0811ba3f37b0" />


## 4.a. If your function has any dependencies
add `-- source .` to the command if you have other dependencies for your python file

## 5. Visit logs if you have any error to see why it is not deploying

<img width="1680" alt="Screenshot 2025-03-08 at 14 38 04" src="https://github.com/user-attachments/assets/0112b574-df71-4d2c-8305-82110b6c8bb4" />



## 4. Test deployment -  see sample file below


<img width="1133" alt="Screenshot 2025-03-08 at 14 32 59" src="https://github.com/user-attachments/assets/6de28e6a-e29a-4e3f-87de-a188429d24fc" />

