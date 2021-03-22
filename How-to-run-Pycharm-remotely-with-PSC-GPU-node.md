## 1. Log in PSC. 
Command: \
ssh USERNAME@br011.bridges2.psc.edu

Note: \
You need to specify the node name, e.g., br011. The account you should use is your PSC account, not your XSEDE account that uses port 2222. 

Example: \
![image](https://user-images.githubusercontent.com/8482358/112038950-d5a90800-8b19-11eb-9a2c-d45bc2423ec2.png)

## 2. Interact with a GPU node on bridges2
Command: \
interact -A asc170022p -p GPU-small --gres=gpu:1 -N 1 -t 08:00:00

Note: \
Write down the GPU node name (e.g., v001).

Example: \
![image](https://user-images.githubusercontent.com/8482358/112039127-0f7a0e80-8b1a-11eb-9f0b-46fbe3ae32ec.png)

## 3. Build the first SSH tunnel.
Open a new terminal window and type in the command: \
ssh -L localhost:9996:localhost:9995 USERNAMEe@br011.bridges2.psc.edu

Note:
Again, you need to use your PSC account password.

Example:
![image](https://user-images.githubusercontent.com/8482358/112039445-6d0e5b00-8b1a-11eb-8541-80b4fa878694.png)

## 4. Build the second SSH tunnel.
Command: \
ssh -L localhost:9995:localhost:22 dgpu001 

## 5. Configure PyCharm
1. Open PyCharm, go to the 'Preference' menu and select 'Python Interpreter'. Click on the gear icon to 'Add' a new interpreter. 

![image](https://user-images.githubusercontent.com/8482358/79357111-92a7e300-7f0d-11ea-85e2-822543be310c.png)

2. Select 'SSH Interpreter' from the menu on the left, choose 'New server configuration'. 
* Host: localhost 
* Port 9996 (this should be the same as the first port used in Step 3) 
* Username: PSC username 

![image](https://user-images.githubusercontent.com/8482358/79357934-a273f700-7f0e-11ea-92bf-dd2f176d3693.png)

3. Enter your PSC password. 

![image](https://user-images.githubusercontent.com/8482358/79358868-cbe15280-7f0f-11ea-99fa-03ae31c8dd2a.png)

4. Choose a Python interpreter installed on PSC. 
![image](https://user-images.githubusercontent.com/8482358/79359271-6346a580-7f10-11ea-956f-2372f993efbc.png)

## 6. Setup a remote project folder.
You can also configure a path mapping from your local project folder to a remote project folder on PSC. These two folders will be automatically synced. 

![image](https://user-images.githubusercontent.com/8482358/79360107-7443e680-7f11-11ea-8d0d-937cefb8fab4.png)