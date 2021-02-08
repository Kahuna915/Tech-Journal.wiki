### Creating a User with a password
    > In configure mode run:
        > set system login user noah authentication plaintext-password *password*
### Creating key-pair on sec350.cyber.local
    > In the putty session, run:
        > ssh-kkeygen -t rsa -C "noah"
        > The "noah" is the name of the user you are making the key for
        > Enter a passphrase, when the key is all ready to go. 
        > scp id_rsa.pub (the public key that you created) by running:
        > scp id_rsa.pub noah@10.0.17.143:/home/noah
### Loading the key on vyOS
    > On the fw01-noahstiles on the account the key is for run:
        > loadkey noah id_rsa.pub 
        > id_rsa.pub is the public key, you can name this anything when you created the key. 
        > Then Commit and save!
        > Then ssh into fw01 and it will ask for the passphrase!