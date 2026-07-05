# Vault Commands
1. openssl rand -base64 32 > .vault.txt -> To create password
# To get options
- ansible-vault
# For Encrypting the inventory file
- ansible-vault encrypt inventory.ini --vault-password-file .vault.txt
# OR
# For Entering password in Terminal 
- ansible-vault encrypt inventory.ini --ask-vault-pass -> ask password
# For Decrypting the inventory file
- ansible-vault decrypt inventory.ini --vault-password-file .vault.txt
# For Editing the inventory file
- ansible-vault edit inventory.ini --vault-password-file .vault.txt
# For Viewing the inventory file
- ansible-vault view inventory.ini --vault-password-file .vault.txt

# Roles
- to create a role 
1. ansible-galaxy role init httpd
2. ansible-galaxy import atharvsalunke2005-cell Ansible_roles --token <token>
3. ansible-galaxy role install atharvsalunke2005-cell.Ansible_roles