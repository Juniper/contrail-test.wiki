Users could manually populate tempest.conf and run the below selected tests or choose to auto-populate tempest.conf using the below steps 

#pre-test setup.
    
    git clone https://github.com/Juniper/tempest
    cd tempest

    sudo apt-get update
    sudo apt-get install git python2.7-dev libxml2 libxml2-dev libxslt-dev python-pip
    pip install virtualenv
    easy_install lxml
    easy_install junitxml
    python setup.py install

    export TEMPEST_DIR=<path of checked out tempest code> 
    export WORKSPACE=TEMPEST_DIR
    export KEYSTONE_SERVICE_HOST=<IP of keystone 
    export PUBLIC_NETWORK_NAME="public_net"
    export PUBLIC_NETWORK_SUBNET="10.204.219.200/29"
    export HTTP_IMAGE_PATH="http://10.204.216.51/images/cirros/cirros-0.3.1-x86_64-uec.tar.gz"
    KEYSTONE_SERVICE_HOST_USER="root"
    KEYSTONE_SERVICE_HOST_PASSWORD="c0ntrail123"
    
    export TENANT_ISOLATION=true
    cd $TEMPEST_DIR
    source /etc/contrail/openstackrc
    rm -f $WORKSPACE/result.xml
    
#run tempest
    bash -x $WORKSPACE/run_contrail_tempest.sh -p -V -r $WORKSPACE/result.xml -t -- tempest.api.network.test_networks tempest.api.network.test_routers tempest.api.network.test_ports.PortsTestJSON tempest.api.network.test_ports.PortsTestXML tempest.scenario.test_network_advanced_server_ops tempest.scenario.test_network_basic_ops tempest.api.network.test_security_groups tempest.api.network.test_floating_ips tempest.api.network.test_security_groups_negative tempest.api.network.test_extra_dhcp_options  tempest.api.network.test_networks_negative tempest.api.network.test_routers_negative tempest.api.compute.servers.test_attach_interfaces tempest.api.compute.servers.test_server_metadata tempest.api.compute.servers.test_server_addresses tempest.api.compute.servers.test_server_addresses_negative tempest.api.compute.servers.test_multiple_create

Junit style test-results will be stored in $WORKSPACE/result.xml for post-analysis by tools like Jenkins

### Note
Router extra-route tests, filtering by router-id, multiple IPs on the same port, and updating enable-snat option in router-gateway are not supported