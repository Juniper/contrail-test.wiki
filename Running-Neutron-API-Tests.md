Additional neutron API support is added from R1.10 onwards. 

To run tests for these : 
 
    git clone https://github.com/bhushana/contrail-test
    git checkout master

 
Note : test_parallelism branch will be merged to master and R1.10 branches of Juniper contrail-test repo asap

Refer sanity_params.ini.sample and sanity_testbed.json.sample to create sanity_params.ini and sanity_testbed.json
 

    cd contrail-test
    export OS_TEST_PATH=./scripts/neutron
    ./run_tests -t

To run a specific test : 
    ./run_tests.sh  -- test_routers.TestRouters.test_basic_router_behavior

Optionally(-m option), the html report generated can be e-mailed 

To discover and run scripts using testtools or subunit independently, 

    cd contrail-test
    export PYTHONPATH=$PATH:$PWD/scripts:$PWD/fixtures
    export TEST_CONFIG_FILE=sanity_params.ini
    python -m testtools.run discover -s scripts/neutron/ -l

For any help, send a mail to vjoshi@juniper.net or ask-contrail@juniper.net

