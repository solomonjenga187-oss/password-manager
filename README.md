# password-manager
a short and simple form of a password manager which saves and records the users passwords
[password manager.py](https://github.com/user-attachments/files/36997653/password.manager.py)
from cryptography.fernet import fernet

master_pwd = input("what is the master password? ")
#key 
def write_key():
    key = fernet.generate_key()
    with open('key.key', 'wb') as key_file:
        key_file.write(key)

def view():
    with open ('passwords.txt', 'r') as f:
        for line in f.readlines():
            data = line.rstrip()
            user,passw = data.split("|")
            print("user: ", user,"password: ", passw)


def add():
    name = input("account name: ")
    pwd = input("password: ")

    with open('passwords.txt','a') as f:
        f.write(name + "|" + pwd + '\n')

while True:
    mode = input("Would you like to add a new password or view existing ones(view,add)? press 'q' to quit. ")
    if mode == "q":
        break
    if mode =="view":
        view()
    elif mode == "add":
        add()
    else:
        print("Invalid mode!")
        continue
