Additional neutron API support is added from R1.10 onwards. 

To run tests for these : 
 
    git clone https://github.com/bhushana/contrail-test
    git checkout test_parallelism

 
Note : test_parallelism branch will be merged to master and R1.10 branches of Juniper contrail-test repo asap

Refer sanity_params.ini.sample and sanity_testbed.json.sample to create sanity_params.ini and sanity_testbed.json
 

    cd contrail-test
    export OS_TEST_PATH=./scripts/neutron
    ./run_tests -t

Optionally(-m option), the html report generated can be e-mailed 

For any help, send a mail to vjoshi@juniper.net or ask-contrail@juniper.net

