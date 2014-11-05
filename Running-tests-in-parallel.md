### Branch
Please clone the test code from 
```
https://github.com/bhushana/contrail-test
```
To run tests , we have a shell script as below.
We need to go to the target machine and run the following command

``` 
cd contrail-test; ./run_tests.sh -s -m -U
```
Before above we need to run fab setup_test_env from 

https://github.com/bhushana/contrail-fabric-utils/

Also please add the images before running tests in parallel.Parallel download of images may give some trouble

```
fab add_basic_images
```

run_tests.sh options

``` 
root@nodea11:~/home/sandipd/testr_bhushana_fork/contrail-test# ./run_tests.sh --help
Usage: ./run_tests.sh [OPTION]...
Run Contrail test suite

  * -V, --virtual-env        Always use virtualenv.  Install automatically if not present
*   -N, --no-virtual-env     Don't use virtualenv.  Run tests in local environment
*   -n, --no-site-packages   Isolate the virtualenv from the global Python environment
*   -f, --force              Force a clean re-build of the virtual environment. Useful when dependencies have been added.
*   -u, --update             Update the virtual environment with any newer package versions
*   -U, --upload             Upload test logs
*   -s, --sanity             Only run sanity tests
*   -t, --serial             Run testr serially
*   -C, --config             Config file location
*   -h, --help               Print this usage message
*   -d, --debug              Run tests with testtools instead of testr. This allows you to use PDB
*   -l, --logging            Enable logging
*   -L, --logging-config     Logging config file location.  Default is logging.conf
*   -r, --result-xml         Path of Junitxml report to be generated
*   -m, --send-mail          Send the report at the end
*   -F, --features           Only run tests from features listed
*   -T, --tags               Only run tests taged with tags
*   -- [TESTROPTIONS]        After the first '--' you can pass arbitrary arguments to tester
```
Test logs will be saved at contrail-tests/logs directory.
There will be multiple logs directory , one log file per test class ran

We can run sanity,ci_sanity,quick_sanity with fab as well.
```
git clone https://github.com/bhushana/contrail-fabric-utils/

fab run_sanity:sanity
fab run_sanity:ci_sanity
fab run_sanity:quick_sanity
```
These will run tests in parallel

To run tests in sequential from this repo,go to the target machine and run the follwoing
```
cd contrail-test; ./run_tests.sh -s -m -U -t
```
To run tests from a particular directory

```
cd contrail-test; ./run_tests.sh -F '<test_directory_name>'
For example
cd contrail-test; ./run_tests.sh -F 'vm_regression'
```
The above command will run only tests from 'vm_regression' in scripts/serial_scripts folder

The results of the tests will also be stored in contrail-test/result.xml 