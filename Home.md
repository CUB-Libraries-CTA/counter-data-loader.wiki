The COUNTER Data Loader runs in an AWS EC2 instance with a mounted volume containing database data along with input spreadsheets are stored.  

The COUNTER Data Loader EC2 instance can be paused when not in use and restarted when needed.  Therefore these setup instructions are only needed when a completely new EC2 instance is created for use by the Counter Data Loader.  All other times, the Data Loader EC2 instance will only need to be paused and restarted.

##  Instructions on how to bring up and setup a new Data Loader AWS EC2
1. Create a new instance

   Using the AWS console, in the EC2 dashboard, start a new instance with the following settings:
   * Instance Type: **_t2-xlarge_**
   * Key Pair: **_cubl-counter-pem_** or create a new key pair
   * Security Group: **_cubl-ssh-sg_** this allows us to ssh into the server from VPN only
   * Root Volume: **increase to _10GB_**

2. Attach and mount the data volume

   When the instance has finished coming up, attach the volume containing our Data Loader data via the AWS console.
   To mount the attached volume, run the following on the server, replacing _/dev/xvdf_ with your attached volume location:

   ```
   mkdir data
   sudo mount /dev/xvdf /data
   ```

3. Setup access to test RDS cluster
    
    Inorder for this new EC2 to access the test RDS cluster, add the EC2's private IPV4 to the inbound rules for the security group that governs the RDS.
    * In AWS Console, goto the RDS section.
    * Find and goto the security group that governs the RDS we are interested in.
    * Edit the inbound rules of the specific security group to add the EC2's IP.

4. Install mysql
   
   Install the same version of mysql that is currently running on our RDS.

   Community downloads are available at: https://dev.mysql.com/downloads/repo/yum/
   ```
   sudo yum update
   sudo rpm -Uvh https://dev.mysql.com/get/mysql57-community-release-el7-11.noarch.rpm
   sudo rpm --import https://repo.mysql.com/RPM-GPG-KEY-mysql-2022
   sudo yum install mysql-community-server
   sudo systemctl enable mysqld 
   sudo systemctl start mysqld
   ```
   Setup mysql server with some initial security settings:
   ```
   sudo mysql_secure_installation
   ```
   Choosing the following:
   * Enter new root password
   * Remove anonymous user
   * Disallow root login remotely
   * Remove test DB
   * Reload privilege tables

   You will need to configure mysql to use the data dir on the mounted volume.