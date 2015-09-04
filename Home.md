# Network Service Configuration Stack (NSCS)

Network Services Configuration Stack (NSCS) is a mechanism to collect all the network related information of Compute Nodes attached to OpenStack Controller and sync the same to Openflow controller.

Installing NSCS modules in OpenStack Controller

This section lists and explains the detailed steps for integrating NSCS with OpenStack.

Note you are installing in seperate machine other than Openstack Machine
* apt-get install ubuntu-cloud-keyring
* echo "deb http://ubuntu-cloud.archive.canonical.com/ubuntu" \
  "trusty-updates/kilo main" > /etc/apt/sources.list.d/cloudarchive-kilo.list 
* apt-get update
* apt-get install mariadb-server python-mysqldb pyhton-pip git python-dev

Database configuration 
Create crd mysql database and Keystone based User, Service and End point for NSCS.

mysql -u root –p <<EOF
CREATE DATABASE crd;
GRANT ALL PRIVILEGES ON crd.* TO 'crdUser'@'localhost' \
  IDENTIFIED BY ‘crdPass';
GRANT ALL PRIVILEGES ON crd.* TO 'crdUser'@'%' \
  IDENTIFIED BY 'crdPass';
EOF

Create the service entity and API endpoint

* keystone user-create --name=crd --pass=CRD_PASS --email=crd@example.com
* keystone user-role-add --user=crd --tenant=service --role=admin
* keystone service-create --name=crd --type=crd --description="Freescale NSCS"
* keystone endpoint-create --service-id $(keystone service-list | awk '/ crd / {print $2}') --publicurl http://controller:9797 --adminurl http://controller:9797 --internalurl http://controller:9797

git clone https://github.com/Open-SFC/nscs.git
cd nscs
python setup.py build
python setup.py install
pip install -r requirements.txt

Now, we have the NSCS core API installed.

1. Edit ‘/usr/local/etc/crd/nscs.conf’:

* Replace ‘OPENSTACK_CONTROLLER_IP’ with OpenStack Management IP.
* Replace ‘OPENSTACK_NETWORKNODE_MANAGEMENT_IP’ with OpenStack Network Node Management IP
* Replace ‘OPENSTACK_NETWORKNODE_DATA_IP’ with OpenStack Network Node Data IP
2. Edit /usr/local/etc/crd/api-paste.ini:
* Replace ‘OPENSTACK_CONTROLLER_IP’ with OpenStack Management IP.

Starting NSCS Server:
* nscs-server --config-file /usr/local/etc/crd/nscs.conf