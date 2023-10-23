## **Virtual Machine**
Our frontend and backend servers run on a single Google Cloud Virtual Machine.   
To view the VM and its status, visit our Project (**upheld-dragon-400416**)  
in a Google Cloud Console Session. 
  
> Navigate to Compute Engine > Virtual Machines > VM Instances  
  
![image](https://github.com/nsandlin1/CapStone/assets/90470892/9b258386-2428-411a-bb6c-329b56769ea0)

> Click on the highlighted name of our VM (__aware__) to see its configurations:

![image](https://github.com/nsandlin1/CapStone/assets/90470892/5929cf8e-6cb3-4fc7-965c-37e2cc536799)
### Connect to VM via SSH
Enter the following in a Google Cloud Console Terminal session:
> gcloud compute ssh --zone "us-south1-a" "aware" --project "upheld-dragon-400416"

### Dependencies
To manage all dependencies for our project:
1. SSH into VM using external IP
2. Clone this repository on the VM
3. run pip install -r requirements.txt in the backend folder
4. run npm install in the AWARE folder within the react_frontend folder

## Virtual Private Cloud Network
Basic Virtual Private Cloud (VPC) network is used to redirect traffic  
to our VM's external IP address. To view our VPC network,  
navigate to VPC Network within a Google Cloud Console session.  

## **Domain Name Services**
Our domain (https://notunaware.org) was reserved through Google Cloud Domains.  
Our domain name servers and HTTPS certificates are managed by Cloudflare Services.  
### HTTPS Certificates
Our domain is covered with a Cloudflare Edge Certificate, which enforces encryption on all  
 traffic between end-users and our Cloudflare name servers.

## **Frontend Server**
To run our Frontend Server on the VM:
1. SSH into the VM (see above)
2. Navigate to the frontend server code:  
> cd into /CapStone/CapStone/react_frontend/AWARE
3. Run the frontend server:
> sudo npm run dev -- --host --port 80    

**Note:** The above command runs the server on port 80 and exposes the server to the network.

## **Backend Server**
To run our Backend Server on the VM:
1. SSH into the VM (see above)
2. Navigate to the backend server code:  
> cd into /CapStone/CapStone/backend  
3. Run our update script to update the database:  
> update.sh      
4. Run our backend server:    
> python3 wsgi.py -i

**Note:** The -i argument tells the backend server to instantiate the database.