## 1. Log in PSC. 
Command: \
ssh USERNAME@pghbio.bridges.psc.edu

Note: \
The account you should use is your PSC account, not your XSEDE account that uses port 2222. 

Example: \
![image](https://user-images.githubusercontent.com/8482358/79353217-c59ba800-7f08-11ea-8545-a1c364c9aed1.png)

## 2. Interact with a GPU node on PSC
Command: \
interact -A bi561ip -p DBMI-GPU --gres=gpu:p100:1 -N 1 -t 08:00:00

Note: \
Write down the GPU node name (e.g., dgpu001).

Example: \
![image](https://user-images.githubusercontent.com/8482358/79354287-35f6f900-7f0a-11ea-9748-45f1fdd573b0.png)

## 3. Build the first SSH tunnel.
Command: \
ssh -L localhost:9996:localhost:9995 USERNAME@pghbio.bridges.psc.edu

Note:
Again, you need to use your PSC account password.

Example:
![image](https://user-images.githubusercontent.com/8482358/79356373-dea65800-7f0c-11ea-86af-5a1bc9f4e828.png)

## 4. Build the second SSH tunnel.
Command: \
ssh -L localhost:9995:localhost:22 dgpu001 

## 5. Configure PyCharm
1. Open PyCharm, go to the 'Preference' menu and select 'Python Interpreter'. Click on the gear icon to 'Add' a new interpreter. 
Example:
![image](https://user-images.githubusercontent.com/8482358/79357111-92a7e300-7f0d-11ea-85e2-822543be310c.png)

2. Select 'SSH Interpreter' from the menu on the left, choose 'New server configuration'. 
![image](https://user-images.githubusercontent.com/8482358/79357421-ff22e200-7f0d-11ea-9104-afa1798632c3.png)
Note: \
Use the same GPU node name as in Step 2.

Example:
![image](https://user-images.githubusercontent.com/8482358/79355393-95a1d400-7f0b-11ea-9340-99f253ed3108.png)


## 1. Interacting with a GPU node in PSC

'''
interact -A bi561ip -p DBMI-GPU --gres=gpu:titan-xp:1 -t 8:00:00
'''

Assume we get a GPU location at dgpu003

## 2. Building a double tunnel from the local machine to the remote GPU nodes

Open another terminal on your local machine and do the following:

'''
ssh -L localhost:9996:localhost:9995 username@pghbio.bridges.psc.edu
'''

‘’‘
ssh -L localhost:9995:localhost:22 dgpu003
’‘’

## 3. Setting Pycharm

For macos, go to the Preferences:Project: Project Interpreter: 

Click the 'gear' icon and then 'add ...'

In the left menu bar choose 'SSH Interpreter' and then choose the 'New server configuration'.
Host: localhost; 
Port 9996 (this should be the same as the first port used in Step 3.)
Username: PSC username.

Example:
![image](https://user-images.githubusercontent.com/8482358/79357934-a273f700-7f0e-11ea-92bf-dd2f176d3693.png)

Then go to the following pop window type your psc password.

Done!

Be careful when you configure the remote projection folder and the local folder dir.
